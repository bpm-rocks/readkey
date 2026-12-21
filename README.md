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
    readkey=^2.1.0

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


Recognised keys
===============

Sequences are shown with `CSI` for `ESC [` and `SS3` for `ESC O`. The simple code is the complex code without the `KEYPAD_` prefix and without modifiers, unless another character is shown.

| Complex code | Simple code | Sequences |
|--------------|-------------|-----------|
| `ARROW_UP`, `ARROW_DOWN`, `ARROW_RIGHT`, `ARROW_LEFT` | | `CSI A` to `CSI D`; `SS3 A` to `SS3 D` add `+APPLICATION` |
| `HOME` | | `CSI H`, `CSI 1 ~` (VT220 Find); `SS3 H` adds `+APPLICATION` |
| `END` | | `CSI F`, `CSI U`, `CSI 4 ~` (VT220 Select); `SS3 F` adds `+APPLICATION` |
| `INSERT`, `DELETE` | | `CSI 2 ~` (VT220 Insert Here), `CSI 3 ~` (VT220 Remove) |
| `PAGE_UP`, `PAGE_DOWN` | | `CSI 5 ~` (VT220 Prev Screen), `CSI S`; `CSI 6 ~` (Next Screen), `CSI T` |
| `TAB+SHIFT` | `TAB` | `CSI Z` |
| `F1` to `F5` | | `CSI 11 ~` to `CSI 15 ~` |
| `F6` to `F20` | | `CSI 17 ~` to `CSI 34 ~` (VT220; `F15` is Help, `CSI 28 ~`, and `F16` is Do, `CSI 29 ~`) |
| `KEYPAD_F1` to `KEYPAD_F4` | `F1` to `F4` | `SS3 P` to `SS3 S` (PF1 to PF4) |
| `KEYPAD_0+APPLICATION` to `KEYPAD_9+APPLICATION` | `0` to `9` | `SS3 p` to `SS3 y` |
| `KEYPAD_MULTIPLY`, `KEYPAD_ADD`, `KEYPAD_COMMA`, `KEYPAD_SUBTRACT`, `KEYPAD_DECIMAL`, `KEYPAD_DIVIDE`, `KEYPAD_EQUAL`, each `+APPLICATION` | `*` `+` `,` `-` `.` `/` `=` | `SS3 j`, `k`, `l`, `m`, `n`, `o`, `X` |
| `KEYPAD_ENTER+APPLICATION`, `KEYPAD_TAB+APPLICATION` | `ENTER`, `TAB` | `SS3 M`, `SS3 I` |
| `KEYPAD_SPACE+APPLICATION` | a space | `SS3` followed by a space |
| `KEYPAD_BEGIN` (keypad 5 with Num Lock off) | `BEGIN` | `CSI E`, `CSI G`; `SS3 E` adds `+APPLICATION` |
| `KEYPAD_HOME`, `KEYPAD_END` | `HOME`, `END` | `CSI 7 ~`, `CSI 8 ~` |
| `ESCAPE`, `ENTER`, `TAB`, `BACKSPACE`, `BACKSPACE+SHIFT` | | Escape alone, `\n` or `\r`, `\t`, `\x08`, `\x7f` |

Modifiers are added in alphabetical order: `+ALT`, `+APPLICATION`, `+CONTROL`, `+SHIFT`, as in `ARROW_UP+CONTROL+SHIFT`. They come from:

* xterm parameters, for every key above that has a `CSI 1 ~` to `CSI 34 ~`, `CSI A` to `CSI H` or `SS3 P` to `SS3 S` form: `CSI n ; m ~`, `CSI 1 ; m X` and the older `SS3 m P` to `SS3 m S`. `m` is 2 `SHIFT`, 3 `ALT`, 4 `ALT+SHIFT`, 5 `CONTROL`, 6 `CONTROL+SHIFT`, 7 `ALT+CONTROL` or 8 `ALT+CONTROL+SHIFT`. For example, Ctrl+Delete is `CSI 3 ; 5 ~`, `DELETE+CONTROL`. Meta (9 and up) is not decoded; `CSI 1 ; 9 H` and `CSI 1 ; 9 F` are `HOME+ALT` and `END+ALT` as in 1.x.
* rxvt: `$` (`SHIFT`), `^` (`CONTROL`) or `@` (`CONTROL+SHIFT`) in place of `~` (only `^` for F1 to F10), `CSI a` to `CSI d` (`+SHIFT`), `SS3 a` to `SS3 d` (`+CONTROL`), and an extra escape before the arrow keys and `CSI 1 ~` to `CSI 6 ~` (`+ALT`).
* `+APPLICATION` marks a key sent in application mode.

Which terminals send what: VT100 and VT220 send `SS3 P` to `SS3 S` for PF1 to PF4, and xterm and most terminals send them for F1 to F4. The `CSI n ~` codes for the editing keys and F6 to F20 come from the VT220 and nearly every terminal; `CSI 11 ~` to `CSI 15 ~` (F1 to F5) come from rxvt, PuTTY and old xterm. `CSI G` is keypad 5 on the Linux console. Modifier parameters come from xterm and terminals that copy it (VTE, Konsole, iTerm2, kitty, Windows Terminal and others).

Only 7-bit sequences are recognised. A VT220 set to send 8-bit controls uses the single bytes `0x9b` for `CSI` and `0x8f` for `SS3`; these are returned as they are, because the same bytes occur inside UTF-8 characters when Bash 3 or the C locale reads bytes (`ě` is `0xc4 0x9b`).


Application keypad mode
-----------------------

The numeric keypad sends digits and symbols until a program turns on application keypad mode (DECKPAM). Then VT100 and VT220 terminals, and others that emulate them, send `SS3` codes such as `KEYPAD_7+APPLICATION`. Many PC terminals still send digits while Num Lock is on. Turn the mode off (DECKPNM) before exiting.

    printf '\033='    # Application keypad mode on
    printf '\033>'    # Back to numeric keypad mode

Application cursor key mode (`printf '\033[?1h'`, off with `printf '\033[?1l'`) makes the arrow keys, Home and End send `SS3` codes, which add `+APPLICATION`. `tput smkx` and `tput rmkx` usually turn both modes on and off.


Upgrading from 1.x
==================

The functions and their results are the same as in 1.1.0 (unknown escape sequences are returned as `UNKNOWN-ESCAPE-SEQUENCE:` tokens). Version 2.0.0 is packaged for bpm 2:

* It needs bpm 2.0.0 or newer (`bpm=>=2.0.0 <3.0.0`). Install bpm 2 and depend on `readkey=^2.0.0`.
* Sourcing `libreadkey` directly works as before; it never loaded bpm.


Changes in 2.1.0
================

More keys are recognised; see [Recognised keys](#recognised-keys). Keys with xterm modifier parameters, such as `CSI 3 ; 5 ~`, `CSI 1 ; 3 A` and `CSI 15 ; 5 ~`, the application-mode `SS3 H`, `SS3 F`, `SS3 X`, `SS3 I`, `SS3 E` and `SS3` space, and `CSI E` and `CSI G` now return tokens instead of `UNKNOWN-ESCAPE-SEQUENCE:` tokens. Every code returned by 2.0.0 is unchanged.

License
=======

This project is placed under an [MIT License](LICENSE.md).
