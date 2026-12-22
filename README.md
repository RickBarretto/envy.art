<h1 align="center"><i>isolate ❛<b>envy</b>❜</i></h1>

<p align="center">
    <i>A clean workspace for every test.</i>
    <br><br><br>
    <img src="./docs/arturo-light-mode.png#gh-light-mode-only" alt="Arturo logo" width="20" />
    <img src="./docs/arturo-dark-mode.png#gh-dark-mode-only" alt="Arturo logo" width="20" />
    <br>
    <b>~ CODE IS ART ~</b>
    <br><br>
</p>

<p align="center">
    <a href="https://arturo-lang.io/"><img src="https://img.shields.io/badge/Arturo-v0.11.1-000000?style=flat&amp;colorA=000000&amp;colorB=000000" alt="Arturo v0.11.1" /></a>
    &nbsp;
    <a href="#why-ffi"><img src="https://img.shields.io/badge/FFI-required-000000?style=flat&amp;colorA=000000&amp;colorB=000000" alt="FFI required" /></a>
    &nbsp;
    <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-000000?style=flat&amp;colorA=000000&amp;colorB=000000" alt="MIT license" /></a>
    &nbsp;
    <a href="https://github.com/RickBarretto/envy.art/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/RickBarretto/envy.art/ci.yml?style=flat&amp;colorA=000000&amp;colorB=000000" alt="CI status" /></a>
</p>

Run Arturo code and command-line programs in temporary workspaces. Seed files,
capture stdout and stderr separately, and give slow tests a deadline.

~~~~ arturo
import {envy}!

envy\environment.files: #[input: "Hello, World!"] [
    discard script [write upper read "input" "output"]

    result: script.timeout: 2000 [print read "output"]
    ensure -> result\ok?
    ensure -> result\stdout = "HELLO, WORLD!\n"
    prints result\stdout
]
~~~~

> [!IMPORTANT]
> Requires **Arturo v0.11.1 or later** with FFI enabled. envy calls the OS
> directly on Linux, macOS, and 64-bit Windows.

[At a glance](#at-a-glance) · [Installation](#installation) ·
[Quick start](#quick-start) · [Run a process](#run-a-process) ·
[Share a workspace](#share-a-workspace) · [Use with Unitt](#use-with-unitt) ·
[Why FFI?](#why-ffi) ·
[Documentation](#documentation)


At a glance
-----------

Each `script` call starts a fresh Arturo process. Files written by one call
stay in the shared workspace for the next.

~~~~ mermaid
flowchart LR
    A["Create workspace with input fixture"] --> B["Process 1 writes output"]
    B --> C["Process 2 reads output"]
    C --> D["Remove workspace"]
~~~~

A single `envy\isolate` call also gets its own temporary workspace.


Installation
------------

The package name is `envy`. Once it is available in the Arturo package
registry, install it with the package manager.

~~~~ sh
arturo -p install envy
~~~~


Quick start
-----------

Pass a block to run inline Arturo code, or pass a filename to run a script.
The default import puts both operations under the `envy` module.

~~~~ arturo
import {envy}!

result: envy\isolate [print "Hello, World!"]

ensure -> result\exitCode = 0
ensure -> result\stdout = "Hello, World!\n"
ensure -> result\stderr = ""
~~~~


Run a process
-------------

For a file beside your test, pass `relative "cli.art"`. A plain relative
path is looked up in the workspace first, then in the parent process’s
working directory.

~~~~ arturo
result: envy\isolate
    .args: ["--format" "json"]
    .env: #[APP_ENV: "test"]
    .stdin: "Hello!"
    .timeout: 2000
    relative "cli.art"

result: envy\isolate.binary.args: ["--version"] sys\binary
ensure -> result\ok?
~~~~

| Option | Use |
| --- | --- |
| `.args:` | Pass a block of argument strings in order. |
| `.env:` | Add or override child environment variables with string values. |
| `.stdin:` | Send text verbatim. The child receives EOF after the text, or immediately by default. |
| `.in:` | Use a workspace dictionary or an existing directory path. The caller owns an existing directory. |
| `.timeout:` | Set a deadline in milliseconds. By default there is no deadline. |
| `.binary:` | Choose an alternative Arturo executable. Use the bare `.binary` flag to run the target as an external program. |

| Result field | Meaning |
| --- | --- |
| `code`, `exitCode` | The same process exit status. A missing executable returns 127. |
| `ok?`, `failed?` | Whether the exit status is zero or nonzero. |
| `stdout`, `stderr` | Captured output, including trailing newlines. Windows CRLF line endings are converted to LF. |
| `duration` | Elapsed time in milliseconds. |
| `timedOut?` | Whether envy stopped the process group at the deadline. A timeout returns 124 and preserves output already written. |

An executable name without a path uses the child’s `PATH` or the
platform’s default executable search path.


Share a workspace
-----------------

Use `envy\environment` when several commands need the same files.
Inside its block, `script` runs a child in that workspace. The default
binding exposes its path as `environment\dir` and its variables as
`environment\vars`.

| Option | Use |
| --- | --- |
| `.with: 'workspace` | Bind the workspace dictionary to a different name inside the block. |
| `.env:` | Set default child environment variables. An individual run can override them. |
| `.files:` | Write UTF-8 text fixtures at relative paths and create their parent directories. |
| `.inherit:` | Copy selected host variables, such as `['PATH]`. Values from `.env:` take precedence. |
| `.keep` | Leave the directory on disk for debugging. |

The workspace is removed when the block finishes or raises an Arturo error.
The block’s final value is returned when present. To keep a workspace and get
its path, use `saved: envy\environment.keep [environment\dir]`.

> [!NOTE]
> Children get a temporary `HOME` by default, plus `USERPROFILE` on Windows.
> They retain the test runner’s OS permissions. Use envy with trusted test commands.


Use with Unitt
--------------

Add the optional plugin to [Unitt]’s `config.art` to use the bare
`environment` and `isolate` words in specs.

~~~~ arturo
plugins: ["envy/unitt"]
~~~~

Pass `dir` from `scratch` or `lifetime.each.scratch` to `.in:`. Unitt
owns the directory and handles cleanup.

~~~~ arturo
describe "CLI" [
    it "returns its version" [
        scratch [
            write {print "1.0.0"} join.path @[dir "cli.art"]
            result: isolate.in: dir.args: ["--version"] "cli.art"

            assert -> result\exitCode = 0
            assert -> result\stdout = "1.0.0\n"
        ]
    ]
]
~~~~

> [!TIP]
> To try the plugin from this checkout with Unitt 4, use
> `plugins: ["./src/unitt.art"]`.


Why FFI?
--------

Arturo v0.11.1’s [`execute`][execute] runs commands through a shell and combines
stdout and stderr. It has no options for feeding stdin or setting the child’s
working directory and environment. [`do.async.isolated`][isolated-task] starts
a fresh Arturo interpreter with inherited streams.

envy uses Arturo’s foreign function interface (FFI) to set up those controls
through the OS. The [Unix backend][unix-backend] uses process groups, and the
[Windows backend][windows-backend] uses Job Objects, so a timeout can stop
descendants too. Both backends create temporary paths exclusively so envy can
clean up the paths it owns.

Fixture setup, result handling, and the Unitt plugin use ordinary Arturo.


Documentation
-------------

- [Runnable workspace example][example] (`arturo example.art` from this checkout)
- [Process and workspace specs][specs] and [Unitt scratch examples][scratch] (`unitt` from this checkout)

[Unitt]: https://github.com/RickBarretto/unitt
[example]: ./example.art
[specs]: ./specs/environment.spec.art
[scratch]: ./specs/scratch.spec.art
[execute]: https://arturo-lang.io/documentation/library/system/execute/
[isolated-task]: https://github.com/arturo-lang/arturo/blob/v0.11.1/src/helpers/parallelism.nim
[unix-backend]: ./src/inner/posix.art
[windows-backend]: ./src/inner/windows.art
