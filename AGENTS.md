<!-- Generated: 2026-06-15 | Updated: 2026-06-15 -->

# uEmacs/PK 4.0

## Purpose
A small, portable, full-screen text editor in C, based on MicroEMACS 3.9e
(Dave G. Conroy / Daniel M. Lawrence), enhanced by Petri H. Kutvonen.
The whole editor is a single flat directory of C sources plus shared
headers — there are no subdirectories. It builds to one binary, `em`,
linked against a curses/termcap library. Design priorities are small
size and portability across UNIX, legacy PC/MS-DOS, and VAX/VMS, with
later additions for UTF-8 and ISO-Latin-1 text. See `README` for the
project history and the original copying policy.

## Build, Run, Test
- Build: `make` (produces `em`). Platform `DEFINES` are auto-selected in
  the `Makefile` for Linux / FreeBSD / Darwin via `uname -s`.
- Link library: `-lcurses` by default; switch to `-ltermcap`/`-ltermlib`
  in the `Makefile` for BSD-style systems.
- Install: `make install` (copies `em`, `emacs.hlp`, `emacs.rc` to
  `BINDIR`/`LIBDIR`).
- Static analysis: `make sparse` (sparse), `make lint` (lint), `make tags`
  (ctags).
- There is no automated test suite. Verify changes by building cleanly
  with `-Wall -Wstrict-prototypes` and exercising the editor manually.
- `make depend` / `make source` rewrite the dependency block and the
  `SRC`/`OBJ`/`HDR` lists in the `Makefile` — see the "DO NOT ADD OR
  MODIFY" markers.

## Headers (shared, included almost everywhere)

| File | Description |
|------|-------------|
| `estruct.h` | Master config + core data structures: per-platform compile flags, the `line`, `buffer`, `window`, and `terminal` structs, and key/mode constants. The most-included header. |
| `edef.h` | Global variable *definitions/declarations*; `main.c` defines `maindef` so these become real storage there and `extern` elsewhere. |
| `efunc.h` | Prototypes for editor commands and helpers, plus the name-to-function table type. |
| `evar.h` | Environment/user variable table (`$tab`, `$scroll`, etc.) used by the macro language in `eval.c`. |
| `ebind.h` | Default keymap: the built-in key-binding table included by `main.c`. |
| `epath.h` | OS-dependent search paths/names for help and init files. |
| `version.h` | `PROGRAM_NAME` and version string. |
| `line.h` | Line structure accessors/macros used by `line.c`. |
| `utf8.h` | UTF-8 encode/decode interface. |
| `util.h` | Small utility prototypes. |
| `usage.h` | Embedded usage/help text declarations. |
| `wrapper.h` | Wrappers around libc calls. |

## Source Files (by area)

### Driver & dispatch
| File | Description |
|------|-------------|
| `main.c` | Entry point, command-line parsing, the main keyboard command loop, and signal/emergency-exit handling. |
| `names.c` | The command name table mapping editor command names to C functions. |
| `globals.c` | Definitions of uninitialized/initialized global state (search match vars, etc.). |
| `version.c` | Version string. |
| `usage.c` | `--help`/usage text. |

### Editing core (buffers, lines, regions, words)
| File | Description |
|------|-------------|
| `buffer.c` | Buffer creation, switching, listing, and bookkeeping. |
| `line.c` | Line allocation and the low-level insert/delete/kill primitives. |
| `region.c` | Operations on the region between mark and point (copy, kill, case). |
| `word.c` | Word-wise movement, deletion, and paragraph justification. |
| `basic.c` | Cursor motion commands (by char/line/page, beginning/end). |
| `random.c` | Miscellaneous commands: tabs, case, open/close lines, indenting, etc. |

### Search, eval, exec
| File | Description |
|------|-------------|
| `search.c` | Forward/backward search and replace, regex/magic matching. |
| `isearch.c` | Incremental search. |
| `eval.c` | Macro-language expression evaluation; environment/user variables. |
| `exec.c` | Macro execution: `execute-file`, stores, loops, conditionals. |
| `bind.c` | Key binding/unbinding, keymap queries, help on bindings. |

### Display & windows
| File | Description |
|------|-------------|
| `display.c` | Screen update / redraw engine (vile-derived scrolling algorithm); largest source file. |
| `window.c` | Window split/delete/resize and window-to-buffer association. |

### I/O, files, system
| File | Description |
|------|-------------|
| `file.c` | High-level file commands: read, write, find, save, view. |
| `fileio.c` | Low-level file read/write primitives. |
| `input.c` | Keyboard input, prompting on the message line, name completion. |
| `termio.c` | Raw terminal I/O setup/teardown (UNIX/POSIX/VMS/MSDOS). |
| `spawn.c` | Subshell / shell-command spawning and pipe-to-buffer. |
| `posix.c` | POSIX termios terminal driver. |
| `crypt.c` | The simple buffer encryption/decryption feature. |
| `lock.c` | High-level advisory file-locking commands. |
| `pklock.c` | The actual lock-file mechanism (BSD-style advisory locking). |
| `utf8.c` | UTF-8 encode/decode implementation. |
| `wrapper.c` | Safe libc wrappers. |

### Terminal back-ends (one is selected at compile time via `estruct.h`)
| File | Description |
|------|-------------|
| `tcap.c` | termcap/terminfo (curses) driver — the usual UNIX choice. |
| `ansi.c` | ANSI-escape terminal driver. |
| `vt52.c` | VT52 terminal driver. |
| `vmsvt.c` | VMS terminal driver. |
| `ibmpc.c` | IBM-PC / MS-DOS console driver. |

## Runtime / support files
| File | Description |
|------|-------------|
| `emacs.rc` | Default startup macro file (installed as `.emacsrc`). |
| `emacs.hlp` | Help text shown inside the editor. |
| `emacs.ps` / `readme.39e` | Reference manual (PostScript) and the MicroEMACS 3.9e readme. |
| `shell.cmd` | MS-DOS shell helper. |
| `UTF-8-demo.txt` | Sample UTF-8 file for exercising the UTF-8 paths. |

## For AI Agents

### Working In This Directory
- This is **legacy portable C** (pre-ANSI in spirit, K&R-era idioms). Match
  the existing style exactly: tabs for indentation, `struct buffer *`-style
  names, terse comments. Do not modernize, reformat, or "tidy" code you are
  not changing.
- Compile-time configuration lives in `estruct.h` via `#if`/`#define`
  feature flags (`UNIX`, `VMS`, `MSDOS`, `PKCODE`, `BSD`, `USG`, etc.).
  Behaviour differs per platform — a change guarded by one flag may need a
  matching change under another.
- Globals are pervasive and are *defined* in `edef.h`/`globals.c` (real
  storage only in `main.c` via `maindef`) and used `extern` elsewhere. When
  adding a global, declare it in the right header, not ad hoc.
- Adding a command: implement the function, add its prototype to `efunc.h`,
  register its name in `names.c`, and add a default binding in `ebind.h`.
- Adding source/header files: update `SRC`/`OBJ`/`HDR` and the dependency
  block in the `Makefile` (or regenerate with `make source` / `make
  depend`), staying inside the `DO NOT ADD OR MODIFY` markers.
- Watch integer widths and overflow on line/length math — recent commits
  specifically hardened `llength()`/allocation sizes and the Unicode range
  (`0..0x10ffff`); keep those invariants.

### Testing Requirements
- No unit tests exist. The bar is: builds with `make` under
  `-Wall -Wstrict-prototypes` with no new warnings, and the affected
  command works when driven by hand (UTF-8 edits against `UTF-8-demo.txt`
  are a good smoke test for display/encoding changes).

### Common Patterns
- Editor commands share the signature `int cmd(int f, int n)` where `f` is
  the "flag given" indicator and `n` the numeric repeat argument; they
  return `TRUE`/`FALSE`/`ABORT`.
- Status reporting goes through the message line (`mlwrite`, `mlerase`),
  not `stdout`.
- Terminal output goes through the `term` dispatch struct, never directly —
  this is what keeps the back-ends (`tcap.c`, `ansi.c`, …) swappable.

## Dependencies

### External
- A curses/termcap library at link time (`-lcurses`, `-ltermcap`, or
  `-ltermlib`).
- Standard C library and POSIX termios on UNIX-like systems.
- No third-party libraries, no package manager — plain `make` + a C
  compiler (defaults to `gcc`).

### Git/commit note for this repo
- Commits in this checkout go through `zagi`: every `git commit` must
  include both `-m "<message>"` and `--prompt "<what was asked>"`
  (space-separated form). See the user's global tooling rules.

<!-- MANUAL: Any manually added notes below this line are preserved on regeneration -->
