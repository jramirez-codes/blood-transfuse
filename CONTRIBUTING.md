# Contributing

Bug reports, reports of projects that didn't upgrade well, and pull requests are welcome. Report security problems
[privately](SECURITY.md).

## Build and test

You need Docker on x86_64 or arm64, and nothing else: `dev/blood` runs the pinned Blood compiler in a container. The first
run builds the image, which downloads the compiler.

```sh
dev/blood check
dev/blood lint
dev/blood test
dev/blood build --release -o blood-transfuse
```

CI runs the same four commands on every pull request, and checks the workflow files with actionlint.

- `dev/blood test -k NAME` runs only the tests that match a name.
- `dev/blood guide list` lists the compiler's own guides, and `dev/blood guide TOPIC` shows one. Blood is a new language, so
  look things up instead of guessing.
- `dev/blood --sh 'COMMAND'` runs a shell command in the container.

## Layout

| Path | What it is |
|---|---|
| `main.blood` | the program's start and exit status |
| `src/` | the program; tests are in the `*_tests.blood` files |
| `src/engine.blood` | the upgrade: the first job |
| `src/preflight.blood` | the look before the first job's upgrade: whether a scheduled run would only repeat one |
| `src/publish.blood` | the pull request: the second job |
| `action.yml`, `publish/action.yml` | the two actions, which download the program and run it |
| `examples/` | the workflow that users copy |
| `dev/` | the container with the pinned compiler |

Everything except the action and workflow files and `dev/` is written in Blood. Please keep it that way, and use only the
standard library and Blood's own packages.

[CLAUDE.md](CLAUDE.md) has the full rules for the code, what a run does step by step, and known facts about Blood. It is
written for AI agents, but holds for people too.

## A good pull request

- It does one thing, and says what changes for users and why.
- It has tests for new behavior and for fixed bugs. Tests need no network and no other compiler.
- The four commands above pass.
- It updates the README when an option, an input or a limit changes.
- It says what you did not test.
- It keeps the [security design](SECURITY.md): project code only in the read-only job, results untrusted in the other one, no
  powers granted. If it touches one of these, say so.
