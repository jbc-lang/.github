# jBC Language

An unofficial reference guide and an experimental compiler for jBC, the
MultiValue BASIC dialect used in jBASE and Temenos T24. Its grammar has been tested
against the T24 R07, R10, R12, R13 and R19 source corpora.

- **Read the guide** at [jbc-lang.org](https://jbc-lang.org/). The
  [jbc-language repository](https://github.com/jbc-lang/jbc-language) contains
  the guide’s source, grammar, and function catalogue.
- **Run jBC in your browser** with the [jBC Playground](https://online.jbc-lang.org/),
  which has terminal support for programs that position the cursor.
- **Try the native compiler** with [jbcc](https://github.com/jbc-lang/jbcc), an
  MIT-licensed jBC-to-C compiler with runnable examples. Runtime support
  is still in progress.
- **Edit jBC in VS Code** with the [jBC extension](https://marketplace.visualstudio.com/items?itemName=alexander-demin.jbc-vscode).
  It highlights jBC programs (`.b`) and T24 `TESTCASE` sources (`.tut`).
  [Source code](https://github.com/jbc-lang/jbc-vscode).
- **Write jBC with a coding agent** using the
  [jBC skills](https://github.com/jbc-lang/jbc-skills) for Claude Code, Codex
  and other agents. One answers from the guide; the other writes jBC, runs it
  with jbcc and checks the output. Install them with
  `npx skills add jbc-lang/jbc-skills`.

## jbcc is on PyPI

[jbcc 0.18.0](https://pypi.org/project/jbcc/0.18.0/) is available on PyPI. It
translates every Temenos program, subroutine and function in the T24 R07,
R10, R12 and R13 corpora to C99, and 39,669 of the 39,675 units of the
componentised R19 corpus, with component calls checked against their
declarations. Its runtime is checked against jBASE TAFC with 127 probe
programs, covering the language T24 uses most. Run this example from any directory with uv and
a C99 compiler.

```sh
printf '%s\n' 'CRT "Hello, jBC!"' > hello.b
uvx jbcc --run hello.b
```
