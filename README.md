BPM Library: ReadKey
====================

Read single keys and escape sequences from the keyboard, and turn arrow keys, function keys and other special keys into tokens such as `ARROW_UP` or `F1`. Uses [bpm](https://github.com/bpm-rocks/bpm) for packaging; it has no dependencies.

    #!/usr/bin/env bash
    . bpm
    bpm::include readkey

    echo "Press keys, q to quit."

    while readkey::code key; do
        case "$key" in
            q) break ;;
            ARROW_UP) echo "Up" ;;
            *) echo "You pressed $key" ;;
        esac
    done

See [`example/read-loop`](example/read-loop) for a script that shows the code for each key you press.


Installation
============

Add to your `bpm.ini` file the following dependency.

    [dependencies]
    readkey=^2.0.0

Run `bpm install` to add the library. Finally, use it in your scripts.

    #!/usr/bin/env bash
    . bpm
    bpm::include readkey

Programs that use it can be built into one file with `bpm bundle`. Without bpm, copy `libreadkey` next to your script and source it. With [bpkg](https://github.com/bpkg/bpkg), `bpkg install bpm-rocks/readkey`.


Requirements
============

* Bash 3.2 or newer. Bash 3 and 4.0 have no `read -N`, so they use `read -n`; see the notes below.
* bpm 2.x (`bpm=>=2.0.0 <3.0.0` in `bpm.ini`). bpm 1.x installs readkey 1.x.
* No dependencies and no external commands. Loading the library only picks the functions that suit the running Bash.


Notes
=====

This library does not use the [assign](https://github.com/bpm-rocks/assign) library. Because of this design choice, do not mix this code and variables that start with `__readkey__*`. This choice was made specifically to boost the speed. It is beneficial to have really fast response times when reading characters from the terminal. This is not a preferred practice; using assign is far safer.

The destination for every function must be a plain variable name, such as `key`. Array elements like `keys[0]` are refused (the function returns failure without reading anything) because the subscript would be evaluated when the value is assigned.

Input is read from stdin, so you can also pipe or redirect data into these functions. The library does not change terminal settings; `read -s` hides each character while it is read. If your script changes settings with `stty`, restore them in a trap, as [`example/read-loop`](example/read-loop) does.

Bash 3 has no decimal timeouts, so `readkey::fast()` waits up to one second there. Pressing Escape by itself is reported about a second later. Bash 3 also reads bytes instead of characters, so a multibyte character, such as `é` in UTF-8, is returned one byte per call. Bash 4 and newer read whole characters according to the current locale.


API
===


`readkey::char()`
-----------------

Reads a single character from the keyboard.

* $1 - Variable name that will be assigned a value when a character is read.

Returns success if a character was read.


`readkey::fast()`
-----------------

Reads a single character from the keyboard, but with a short timeout. Used to get subsequent characters in an escape sequence.

* $1 - Variable name that will be assigned a value when a character is read.

Returns success if a character was read.


`readkey::sequence()`
---------------------

Reads a single character sequence from the keyboard. When an escape sequence is encountered, the follow-up characters are also read.

* $1 - Variable name that will be assigned the sequence.

Returns success if a character was read. At the end of the input, the variable is set to an empty string and failure is returned.


`readkey::code()`
-----------------

Reads a single character sequence from the keyboard. When a known sequence is encountered, a token is returned instead. Tokens are returned for simple things like `ENTER`, `TAB`, and `ESCAPE`. When arrow keys, function keys, and other special keys are used, they send escape sequences and those are also returned using tokens like `ARROW_LEFT`, `KEYPAD_F1` and `PAGE_UP`. Sometimes modifiers can also be detected, as is the case with `F14+CONTROL` and `BACKSPACE+SHIFT`.

* $1 - Variable name that will be assigned a single character or a token.
* $2 - If set to a non-empty value, the complex codes will be returned. Otherwise, the codes are simplified.

Returns success if a character was read. At the end of the input, the variable is set to an empty string and failure is returned.

Escape sequences that are not recognized are returned as `UNKNOWN-ESCAPE-SEQUENCE:` followed by the raw sequence exactly as it was read, including the leading escape character, in both simple and complex modes. For instance, `$'\x1b[99~'` is returned as `$'UNKNOWN-ESCAPE-SEQUENCE:\x1b[99~'` and Alt+x (`$'\x1bx'`) as `$'UNKNOWN-ESCAPE-SEQUENCE:\x1bx'`. Single characters and known sequences are never given this prefix.

**Changed in 1.1.0:** earlier versions returned unknown escape sequences unchanged (for example, `$'\x1b[99~'` itself) because of a bug in the pattern that was meant to match them. If your script looks for raw escape sequences from `readkey::code`, check for the `UNKNOWN-ESCAPE-SEQUENCE:` prefix instead, or use `readkey::sequence()` to get the raw sequence.

A simpler version will remove the modifier keys from the right, any `KEYPAD_` notation from the left and even map some codes to typical characters.

| Complex Code           | Simple Code |
|------------------------|-------------|
| ARROW_UP+SHIFT         | ARROW_UP    |
| F1+APPLICATION         | F1          |
| KEYPAD_ENTER           | ENTER       |
| KEYPAD_ADD+APPLICATION | +           |

Examples

    # Read a single character
    if readkey::code typed; then
        # Something was typed.
        # $typed can be a token or a single letter.
        echo "You typed: $typed"
    fi

    # Read a complex code
    if readkey::code typed x; then
        echo "You typed: $typed"
    fi


Upgrading from 1.x
==================

The functions and their results are the same as in 1.1.0 (unknown escape sequences are returned as `UNKNOWN-ESCAPE-SEQUENCE:` tokens). Version 2.0.0 is packaged for bpm 2:

* It needs bpm 2.0.0 or newer (`bpm=>=2.0.0 <3.0.0`). Install bpm 2 and depend on `readkey=^2.0.0`.
* Sourcing `libreadkey` directly works as before; it never loaded bpm.


License
=======

This project is placed under an [MIT License](LICENSE.md).
