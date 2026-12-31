<p align="center">
  <img src="docs/assets/hero.svg" width="100%" alt="blood-transfuse. A new Blood version ships, your project gets a tested upgrade PR, you review it and you merge it.">
</p>

<p align="center">
  <a href="https://github.com/jramirez-codes/blood-transfuse/actions/workflows/ci.yml"><img src="https://github.com/jramirez-codes/blood-transfuse/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI status"></a>
  <a href="https://blood-lang.org"><img src="https://img.shields.io/badge/written_in-Blood_0.0.28-dc1f3a?style=flat-square&labelColor=0a0a0a" alt="Written in Blood 0.0.28"></a>
  <a href="https://hol.org/registry/blood-lang/awesome-blood-transfuse/trust?utm_source=hol_marketplace&amp;utm_medium=blood_badge&amp;utm_campaign=blood&amp;utm_content=awesome-blood-transfuse&amp;utm_term=awesome_blood"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fhol.org%2Fapi%2Fregistry%2Fbadges%2Fblood%2Fawesome-blood-transfuse" alt="HOL Blood scan"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-dc1f3a?style=flat-square&labelColor=0a0a0a" alt="MIT license"></a>
</p>

**blood-transfuse** upgrades your [Blood](https://blood-lang.org) project when a new compiler version ships. It applies
the official migrations, tests the project before and after, and shows which failures are new.

> [!NOTE]
> **Early days.** Blood is pre-alpha and these are its first releases. Read [what to expect](#what-to-expect) before you set it up.

## How it works

<p align="center">
  <img src="docs/assets/steps.svg" width="100%" alt="Five steps: spot a new release, check and test your version, upgrade, compare the failures, open one pull request.">
</p>

1. **Spot.** Compares your `toolchain:` pin with the latest Blood release. If they match, it stops.
2. **Baseline.** Runs `blood pkg fetch`, `blood check` and `blood test` on the version you use now.
   If that version refuses the refs in `package.lock`, it renews the file for this step only, and the results say so.
   Then it runs [your own commands](#your-own-commands), if you gave any.
3. **Upgrade.** Runs `blood pkg update`, `blood pkg fetch`, `blood rewrite --to` and `blood lint --fix` with the new version.
   Between the rewrite and the lint fixes, it adds the dependency entries that the new compiler finds missing to
   `package.blood`.
4. **Compare.** Checks and tests again, runs your own commands again, then sorts failures into new, already there, fixed and not judged. If the old
   version could not load the packages, nothing can be compared: failures are not judged, and the results say why.
5. **PR.** Opens one pull request with the changes, what is left to do by hand, and the compiler's advice.

It works on a copy, so your checkout is never changed. It never merges anything.

<img src="docs/assets/pulse.svg" width="100%" alt="">

An independent community project, not part of Blood. Written in Blood, much of it by AI agents.

## What to expect

It does the mechanical part of an upgrade and lists the rest. Expect to finish the work yourself.

We tried it on eight public projects, going from Blood 0.0.21–0.0.25 to 0.0.26:

- One passed `blood check` and all its tests with nothing left to do by hand, only advice from the compiler to read. The
  others needed more work.
- We tried adding missing dependency entries on the four projects that needed it. `blood check` then passed on two. The other
  two still failed, in part because some packages need powers, which the bot never grants.

So the first pull request will probably be a draft. It shows the checks and tests before and after, the new failures and
what is left to do by hand, and links the release notes and Blood's upgrade guide. Read all of its changes before you merge,
also when everything passes: it knows only what the compiler and your tests say.

**Advice is not unfinished work.** `blood rewrite` also notes what changed in the new version where your project may use it.
Most of these notes need no change, so they don't make the pull request a draft. When check and tests pass and there is
advice, the pull request is ready and says so near the top. Read the advice: behaviour can change without a failing test.

If it left something that it could have done, [tell us](https://github.com/jramirez-codes/blood-transfuse/issues/new/choose).

## Set it up

> [!IMPORTANT]
> It takes two actions in two jobs. The snippet that GitHub Marketplace suggests has only the first one, which opens no pull
> request: start from the example in step 1.

Your project needs a `toolchain:` pin in `package.blood` or `workspace.blood`, such as `toolchain: "0.0.25"`. Without one, see
[below](#without-a-toolchain-pin).

1. Copy [`examples/blood-transfuse.yml`](examples/blood-transfuse.yml) to `.github/workflows/blood-transfuse.yml` on your
   default branch.
2. In the repository's **Settings → Actions → General → Workflow permissions**, turn on **Allow GitHub Actions to create
   and approve pull requests**. An organization can lock this setting.
3. If your project needs system libraries or tools to build or test, install them in a step of the `upgrade` job, before the
   blood-transfuse step.
4. Start it once by hand under **Actions → Blood upgrade → Run workflow**, or wait for the daily run.

When there is a newer Blood version, it pushes the branch `blood-transfuse/upgrade` and opens one pull request, or updates
the open one. The pull request is a draft while something needs work. The run's page shows the text of the pull request, also when
there is nothing to publish, and the full results are in its artifacts. As long as
neither the upgrade, its result nor your default branch changes, it leaves the pull request as you left it. The times in it are
then those of the run that wrote it.

**A daily run that would only repeat itself is skipped**: it downloads no compilers and runs none of your code. That is so after
you closed the pull request to refuse the upgrade, and while it is open and nothing that decides its content has changed: your
default branch, both Blood versions, the version of blood-transfuse, `project` and `verify`. The run's page says why and names
the pull request. A run that you start under **Actions → Blood upgrade → Run workflow** always does everything. **Re-run jobs** on
a scheduled run doesn't: that still counts as scheduled. A scheduled run also does everything when the last result was not
complete, such as after a timeout or a failed download of packages, or when it can't look up the pull request.
After such an incomplete result, scheduled runs stay full ones until the pull request is next updated, even when a later run is
complete but finds nothing new to write.

- **To refuse an upgrade**, close its pull request and keep the branch. The next Blood version gets a new pull request.
- **To get a new pull request** for the same version, delete the branch `blood-transfuse/upgrade`. The next run starts over.
  To go on with the closed one, reopen it.

**Two jobs, two sets of permissions.** An upgrade runs your project's code and tests, and those can come from anywhere.

| Job | Runs your code | Permissions |
|---|---|---|
| `upgrade` | yes | `contents: read`, and `pull-requests: read` to see if a scheduled run can be skipped |
| `publish` | never | `contents: write` for its branch, `pull-requests: write` for the pull request |

In `upgrade`, blood-transfuse gives the token only to its step that looks up the pull request, before any of your code runs. In a
private repository that takes `pull-requests: read`. Without it, every scheduled run just does everything. The checkout step uses
the token too, but doesn't keep it, because the example sets `persist-credentials: false`.

`publish` gets only the patch and the report, and trusts neither. It refuses the whole patch if a file in it is outside the
project, in `.git` or `.github`, a link or a submodule.

**Already set it up?** Your workflow file is your own copy, so it doesn't change with a new version. To skip the `publish` job when
the project is up to date, copy the new [example](examples/blood-transfuse.yml) again and put your own changes back. It adds
`outputs` to the `upgrade` job and an `if` to `publish`. It takes release 0.4.0 or newer: with an older one there is no status,
and `publish` runs each time, as before. The new example also gives `upgrade` the permission `pull-requests: read`, and skips
`publish` after a run that was skipped itself. No run is skipped for an open pull request from an older version until the
pull request is updated.

**Your other workflows wait for you.** For a pull request made with the default token, GitHub creates the `pull_request` runs
but holds them until someone with write access clicks **Approve workflows to run**. Workflows for pushes and other events
don't start at all. To avoid both, pass `publish` the token of a GitHub App or a fine-grained personal access token with write
access to contents and pull requests. Save it under **Settings → Secrets and variables → Actions**, here as
`BLOOD_TRANSFUSE_TOKEN`:

```yaml
      - uses: jramirez-codes/blood-transfuse/publish@v0.4.0
        with:
          results: ${{ runner.temp }}/results
          token: ${{ secrets.BLOOD_TRANSFUSE_TOKEN }}
```

**If the project is in a subfolder**, give both actions the same `project`:

```yaml
      - uses: jramirez-codes/blood-transfuse@v0.4.0
        id: engine
        with:
          project: my/project
      # and in the publish job
      - uses: jramirez-codes/blood-transfuse/publish@v0.4.0
        with:
          project: my/project
          results: ${{ runner.temp }}/results
```

#### Your own commands

`blood check` and `blood test` don't see everything: an optimized build or a probe against the built program can still fail.
Give the first action your own commands with `verify`, one per line:

```yaml
      - uses: jramirez-codes/blood-transfuse@v0.4.0
        id: engine
        with:
          verify: |
            blood build myapp.main --opt 3 --lto thin -o target/myapp
            python3 tools/security_probe.py ./target/myapp
```

They run in order from the project's folder, after `blood check` and `blood test`, once before and once after the upgrade. Their
failures are sorted like the others. `blood` is the compiler being tested, also in a script that they start.

- **When one doesn't pass, the later ones are not run**, because they may need what it makes. After the upgrade they count as not
  judged. So does a command that times out or can't be started. A new failure or one that is not judged makes the pull request
  a draft, and so does one that also failed before, as with `blood check`.
- **No shell runs them.** Spaces separate words, and `'single'` or `"double"` quotes keep them in a word. An open quote, and
  characters that a shell would treat specially, such as `|`, `>`, `&`, `$`, `*` or `#`, are refused outside single quotes (most
  of them are fine in double quotes, but not `$`, `` ` ``, `\` and `!`). For more, put a script in your repository and name it here, such as `./tools/verify.sh`.
- **Files they write never end up in the pull request.**
- **Put no secrets in them.** The commands, and the output of one that fails, are shown in the pull request and the results.
- They get the same small environment without tokens as the `blood` commands, and run only in the read-only `upgrade` job, never
  in `publish`.
- Each one adds up to 2 times `timeout` to the job: raise the job's `timeout-minutes` [to match](#time-limits).

#### Without a toolchain pin

Tell the first action which version you use now, with `from: "0.0.26"` under its `with:`. Raise it yourself after each
upgrade. A pin saves you that.

#### Inputs

| Input | Action | Default |
|---|---|---|
| `project` | both, with the same value | the root of the repository |
| `from`, `to` | engine | the pin, and the latest stable release |
| `timeout` | engine | 900 seconds for each `blood` or `verify` command |
| `verify` | engine | none: [your own commands](#your-own-commands), one per line |
| `token` | engine | the workflow's own token. It only reads the bot's branch and pull requests, so never give it one that can write |
| `results` | publish | none, it is required |
| `token` | publish | the workflow's own token |

#### Outputs

The first action has two outputs:

| Output | Value |
|---|---|
| `results` | the folder with the results |
| `status` | the [status](#run-it): `up_to_date`, `clean`, `clean_with_advice`, `needs_work` or `unchanged`. Empty when it is not known |

The example skips `publish` only for `up_to_date` and `unchanged`. With an empty status it runs, and checks the results itself as always.

#### Time limits

An upgrade runs 9 `blood` commands, each with this limit. Adding missing dependency entries takes more runs, which together
get the time of one command. That is at most 10 times `timeout`, or 150 minutes by default, and the `upgrade` job's
`timeout-minutes: 160` leaves 10 for the rest. Renewing a stale `package.lock` for the baseline shares the time of the first
`blood pkg fetch`, so it adds nothing. Each `verify` command runs twice, so it adds up to 2 times `timeout`, or 30 minutes by
default: with two of them, set `timeout-minutes: 220`. With a higher `timeout`, also raise `timeout-minutes`: a job that GitHub stops
leaves no report.

To choose a `timeout`, start from the times in the pull request, or `duration_ms` in `report.json`, and set it to several times
the longest one. Some runs are listed in neither, and need that room: adding missing dependency entries takes several checks
and updates, which together must fit in one `timeout`, or the remaining entries are left to do by hand. Renewing a stale
`package.lock` must fit in one `timeout` together with the first `blood pkg fetch`, whose time is only in `report.json`.

### Limits

- One project per repository, on github.com, and only from the default branch.
- Linux runners on x86_64 or arm64 with Ubuntu 24.04 or newer. GitHub's own have all it needs. A self-hosted one needs `git`,
  `curl` and Clang 16 or newer for `upgrade`, and `git`, `curl`, `gh` and `prlimit` for `publish`. `upgrade` also uses `gh` to see
  if a scheduled run can be skipped: without it, the full run goes ahead.
- If your repository or organization only allows chosen actions, allow `jramirez-codes/blood-transfuse**@*` and
  `actions/*`.
- Submodules are empty in the copy that it upgrades, so a project that needs them to build can't be judged.
- If someone else adds commits to `blood-transfuse/upgrade`, it leaves the branch alone. Merge the pull request or delete the
  branch to get the next one.
- If your default branch changes during a run, that run publishes nothing. The next one does.
- It doesn't go back to an older Blood version than its last pull request was for. To do that on purpose, delete the branch
  `blood-transfuse/upgrade` first.
- Where GitHub doesn't support drafts, the pull request only says that it needs work.
- When GitHub refuses to turn a pull request into a draft for another reason, the text says that it needs work, and each run
  tries again. When GitHub gives no answer, nothing is pushed.
- Without changes there is no pull request, even when something needs work: the run's page says what.
- An open pull request stays as it is when the project is already up to date or the new patch is empty.
- `publish` only accepts a patch in the form that the engine writes, with one entry for each file and without copies or
  renames. A moved file is one deleted and one new file.
- It refuses patches with a file name that isn't UTF-8 or has a backslash or a control character, with more than 10,000 files,
  or with binary changes that declare more than 256 MiB unpacked, where the old and the new version of a file both count.
- Each `git apply` in `publish` may use 2 GiB of memory for its data. A patch that needs more is refused. The limit is set with
  `prlimit` from util-linux, which Ubuntu has; without it nothing is published.
- In public repositories, GitHub switches off scheduled workflows after 60 days without activity. You can turn them on again
  under **Actions**.
- It never merges, and never pushes to another branch.

## Run it

You need Linux on x86_64 or arm64, `git`, `curl` and Clang 16 or newer. Download the program and check it.
On arm64, set `arch=arm64`:

```sh
arch=x86_64
releases=https://github.com/jramirez-codes/blood-transfuse/releases
version=$(curl -fsSL -o /dev/null -w '%{url_effective}' $releases/latest | sed 's|.*/v||')
file=blood-transfuse-$version-linux-$arch
curl -fL -O "$releases/download/v$version/$file" -O "$releases/download/v$version/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt && install -D "$file" ~/.local/bin/blood-transfuse
```

Then, in a Git checkout without uncommitted changes, with `~/.local/bin` on your `PATH`:

```sh
blood-transfuse [PROJECT_DIR] [--from X.Y.Z] [--to X.Y.Z] [--out DIR] [--timeout SECONDS] [--toolchains DIR] [--no-add-deps] [--verify COMMANDS]
```

It upgrades a temporary copy of the committed project and never changes your checkout. It writes three files to `--out`
(default `.blood-transfuse`):

- `changes.patch`: apply it with `git apply` from the root of the repository. It is empty when nothing had to change, and
  `git apply` refuses an empty patch.
- `report.json`: every command (except the extra runs that add missing dependency entries or renew a stale `package.lock`),
  which failures are new, already there, fixed or not judged, what is left to do by hand (`manual_work`) and the compiler's
  advice (`advice`). Advice is grouped by symbol and message, with a count and the first 5 places. It lists at most 500 items,
  and `advice_left_out` says how many more there were. `lock_renewed` says that the baseline used a renewed `package.lock`, so
  it can differ from what is committed. Your own commands are listed as `verify: ` and their line.
- `pr_body.md`: the same for people, as a pull request text.

| Option | Default |
|---|---|
| `PROJECT_DIR` | the current folder; it can be a subfolder of the repository |
| `--from` | the `toolchain:` pin in `workspace.blood` or `package.blood` |
| `--to` | the latest stable release |
| `--timeout` | 900 seconds for each `blood` or `--verify` command |
| `--toolchains` | a temporary folder; name one to keep the downloaded compilers |
| `--no-add-deps` | off: missing dependency entries are added |
| `--verify` | none: [your own commands](#your-own-commands), one per line in one value |

Each run first removes the results of the last one. It stops if `--out` has files with these names that it may not have
written itself, or that Git tracks.

It exits with 0 when it finished, 1 when it failed itself and 2 for wrong usage. When it finished, `status` in `report.json`
is one of these, and the last line it prints is `status: ` and the same word:

| Status | Meaning | Pull request |
|---|---|---|
| `up_to_date` | there is no newer version | none |
| `clean` | every step worked, check, tests and your own commands pass, nothing is left to do | ready |
| `clean_with_advice` | the same, and there is advice to read | ready |
| `needs_work` | something failed, was not judged or is left to do by hand | draft |
| `unchanged` | only from `preflight`: nothing was run, because it would repeat an upgrade that is published or was refused | stays as it is |

The project's code and tests run on your machine, without your environment variables but not in a sandbox.
`blood-transfuse publish [PROJECT_DIR] [--results DIR]` is the second job's command. `blood-transfuse preflight`, with the options
of an upgrade, is what finds out if a scheduled run can be skipped. See `blood-transfuse --help`.

It downloads the old and the new compiler at the same time. If one download fails, it installs neither.
A compiler that is already in the `--toolchains` folder is used without checking it again. The project's code runs as the
same user and could have changed it, so don't keep that folder between projects you don't trust.

### Programs it starts

blood-transfuse has to start other programs. Each is started from an argument list, never through a shell, and with a time limit:

| Program | For |
|---|---|
| `blood` | the old and the new compiler, which also build and run your project's tests |
| [your own commands](#your-own-commands) | only what you give with `verify` |
| `git` | the copy of your project, the patch and the bot's branch |
| `curl` | finding and downloading Blood releases, over HTTPS only |
| `gh` | the bot's pull request, only in `preflight` and `publish` |
| `prlimit` | the memory limit of `git apply`, only in `publish` |
| `chmod` | making its own temporary folder deletable |

### Missing dependency entries

Blood 0.0.26 refuses references to packages that `package.blood` doesn't list. The step adds `Dep { name: "x" }` for a
member of the workspace and `Dep { name: "x", source: .Blood }` for one of Blood's own packages, to `deps`, or to
`test_deps` when only tests use the package, and leaves the rest of the file as it is. It never adds powers such as
`caps` or `allow_ffi`, and never changes an existing entry. What needs powers, is another kind of package, or is refused
by the compiler is undone and listed as work left to do by hand. `added_deps` in `report.json` and the pull request text
list every added entry. When the project is one member of a workspace, only `package.blood` files in its own folder are
edited. `--no-add-deps` turns the step off.

## Develop

You need Docker. `dev/blood test` runs the tests with the pinned compiler. See [CONTRIBUTING.md](CONTRIBUTING.md) for the rest, and
[SECURITY.md](SECURITY.md) to report a security problem.

This repository upgrades itself with [its own workflow](.github/workflows/blood-transfuse.yml), which builds the program from
the checkout, so that each run also tests the code on `main`. The bot can raise the pin in `package.blood`, but not the version and the two
checksums in `dev/Dockerfile`: change those by hand in the same pull request, or CI still tests with the old compiler.

A tag `v*` makes a release with binaries for both architectures. First raise the version in `package.blood`,
`main.blood`, `examples/blood-transfuse.yml` and the setup above. The release stops when one of them doesn't match the tag.

## License

[MIT](LICENSE)

<sub>The artwork is original. Its lettering uses Anton and IBM Plex Mono (SIL Open Font License).</sub>
