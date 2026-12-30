<p align="center"><img src=".github/header.svg" alt="blood-console: Raw mode, terminal size and keys, on Windows and Linux" width="100%"></p>

# blood-console

[![CI](https://github.com/msalexms/blood-console/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/msalexms/blood-console/actions/workflows/test.yml) [![Release](https://img.shields.io/github/v/release/msalexms/blood-console?color=d3202f)](https://github.com/msalexms/blood-console/releases) ![Blood 0.0.26](https://img.shields.io/badge/Blood-0.0.26-d3202f) ![Platforms: Windows and Linux](https://img.shields.io/badge/platforms-Windows%20%7C%20Linux-grey) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-grey)](LICENSE)
[![BloodPkg](https://bloodpkg.org/badge/msalexms/blood-console.svg)](https://bloodpkg.org/pkg/msalexms/blood-console/)

**The terminal your program runs in, for Blood.**

Raw mode, the size of the terminal and what is typed, read with a time limit so that a program can do other things between keys. The same code works on Windows and Linux, and it depends on no other library.

Requires Blood 0.0.26. With Blood 0.0.23, use [`v0.1.2`](https://github.com/msalexms/blood-console/tree/v0.1.2); with Blood 0.0.19, [`v0.1.1`](https://github.com/msalexms/blood-console/tree/v0.1.1). Blood is pre-alpha, so expect this library to change with it.

## Features

- Raw mode: keys arrive as they are typed, unechoed, Ctrl+C included.
- Keys arrive as UTF-8 and VT escape sequences on both systems.
- `read` waits at most the milliseconds you give it.
- Terminal size, with 80 by 24 as the fallback.
- Tells whether input and output are a terminal, a file or a pipe.
- `leave` puts the terminal back as it was.

## Install

In your `package.blood`:

```blood
deps: [
    Dep { name: "console", source: .Git { url: "https://github.com/msalexms/blood-console", tag: "v0.1.3" }, caps: [.Stdio, .Tty], allow_ffi: true }
]
```

Then run `blood pkg lock`. `provide` `ConsoleSys` in `main`, and name it in the `needs` of the functions that use it.

## Quick start

This shows the bytes of each key until you press `q`:

```blood
namespace app


pub fn main() -> u8 {
    provide { std.sys.Host, console.ConsoleSys } {
        let c = console.Console.enter()
        let (cols, rows) = c.size()
        say("$cols by $rows. Press keys, and q to end.\r\n")
        let keys = std.bytes.Bytes.new()
        loop {
            keys.clear()
            if !c.read(100, mut keys) { break }
            let end: bool = false
            for b in keys.view_of() {
                say("$b ")
                if b == 113 { end = true }
            }
            if end { break }
        }
        say("\r\n")
        c.leave()
    }
    0
}

fn say(text: str) needs { std.sys.Stdio } {
    let _ = try { std.sys.Stdio.write_out(std.bytes.of_str(text))?; true } catch { _ => false }
}
```

## API

| Item | What it is |
| --- | --- |
| `Console.enter()` | Opens the terminal in raw mode |
| `Console.look()` | Opens it leaving the keys as they are: to ask for a line, or only to know the size |
| `c.leave()` | Puts everything back; call it before the program ends |
| `c.size()` | Columns and rows, or 80 by 24 when the output isn't a terminal |
| `c.read(ms, mut bytes)` | Waits up to `ms` and adds what was typed to `bytes`; false when there is no more |
| `c.input_is_terminal`, `c.output_is_terminal` | Fields: false for a file or a pipe |
| `ConsoleSys` | The Windows foreign calls; `provide` it on every system |

Ask for `size` again now and then: there is no event when the window changes.

## Platforms

| System | How |
| --- | --- |
| Windows | The console functions of Win32. Keys arrive as UTF-8 and VT sequences, and the output takes both. |
| Linux | `termios` through Blood's `std.sys.Tty`, and `poll`. The terminal already speaks UTF-8 and VT. |

It should work on macOS as on Linux, but nobody has tried it. CI runs the tests on Linux.

In raw mode on Linux `\n` only goes down a line: write `\r\n`, which is right everywhere.

## Limits

- It gives bytes, not named keys: an arrow is `ESC [ A`.
- On Windows, `read` from a pipe or a file waits as long as it takes, whatever time you give it.
- If the program ends without `leave`, the terminal stays in raw mode; `reset` fixes it on Linux.
- The mouse stays with the terminal until your program writes `ESC [ ? 1000 h` and the like; then its
  clicks come among the keys as escape sequences.

## Development

```sh
blood test
```

## Related

- [blood-termstream](https://github.com/msalexms/blood-termstream): strip escape sequences from a terminal stream and keep its scrollback.
- [blood-winshells](https://github.com/msalexms/blood-winshells): find the shells installed on the computer.
- [blood-edit](https://github.com/msalexms/blood-edit): a full-screen terminal text editor written in Blood.

## Licence

MIT, see [LICENSE](LICENSE).
