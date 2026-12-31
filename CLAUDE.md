# blood-transfuse

An opt-in GitHub Action that upgrades a Blood project to the newest compiler release and
opens one tested pull request. The engine is a command-line program written in Blood; the
Action only downloads its prebuilt binary and runs it.

## Rules for the code
- Everything is written in Blood. The only exceptions are the Action's YAML, `dev/` and tiny
  shell steps inside the YAML.
- This repository is pinned to one Blood version (`package.blood` and
  `dev/Dockerfile`). Users get a prebuilt binary, so a new Blood release can't break it.
- Blood and Clang aren't installed on this machine. Use `dev/blood check`, `dev/blood lint`,
  `dev/blood test`, `dev/blood build --release -o blood-transfuse`. It runs them in Docker.
- Blood is new and you weren't trained on it. Before writing any, read
  `dev/blood --sh 'cat /opt/blood/share/skill/SKILL.md'` and the topics of `dev/blood guide` you
  need (language, effects, ownership, testing, traps). Look up APIs in
  `/opt/blood/share/skill/std.sig` and `pkg.sig` in the container; never guess them.
- Prefer std and first-party `source: .Blood` packages. No community packages.
- Blood's TLS is unaudited: download with the system `curl`, over HTTPS only. Use the system
  `git` too. Hash with `std.crypto`.
- Keep decisions (versions, sorting failures, PR text) in pure functions, and reach processes,
  files, environment and clock through services, so tests can replace them.
- Tests need no network and no other compiler. Run processes from an argument list, never
  through a shell, always with a timeout, and stop the whole process group on timeout.

## Rules for agents
- Never run, build, check or test other people's Blood projects. Real-project trials are done
  separately. Don't install Blood or Clang on this machine.
- symdex may not know Blood. If it returns nothing for `.blood` files, read them with Read.
- Don't open issues, PRs or comments on any repository but this one. Keep it private.

## What a run does
0. The action first runs `blood-transfuse preflight`, in a step of its own before any project code. Only for
   `GITHUB_EVENT_NAME=schedule`, it finds both versions as step 1 does and looks up the bot's branch and pull requests. When the
   pull request for this upgrade was closed unmerged (`Declined` in `plan_pull`), or the open one has the key of this run, it writes
   results with the status `unchanged`, and the upgrade is skipped. The key (`run_key`) is a SHA-256 of the commit, both versions, this
   program's version, the project folder and the `verify` commands. The report has one only when everything was judged (`all_judged`,
   `DepsStep.judged`), and `publish` puts it in a hidden comment before the marker. A missing or different key alone is no reason
   for `publish` to write. When anything fails, the full run goes ahead. Else a last line `to: X.Y.Z` hands the version on to the upgrade.
1. Read the `toolchain: "X.Y.Z"` pin from `workspace.blood` or `package.blood`. With no pin,
   the caller must pass `--from`. Find the latest stable release of `anomalyco/blood`. Stop
   successfully, changing nothing, if the project is already on it.
2. Download both compilers (`blood-X.Y.Z-linux-x86_64.tar.gz` or `-linux-arm64`) and check them
   against the release's `SHA256SUMS.txt`. Refuse on a mismatch. Refuse unsafe archive members.
   Only the `curl` calls overlap (`Runner.run_all`). When one fails, nothing is installed. Checks, unpacking and installing
   go one compiler after the other. Commands that run project code never overlap: they use `Runner.run`.
3. Baseline with the old compiler: `blood pkg fetch`, `blood check`, `blood test`. If the fetch failed
   or a command stopped at loading packages, there is no baseline: later failures are "not judged".
   If the fetch only failed on the ref pins in package.lock, the old compiler's `blood pkg update` and a second fetch
   run first, in the baseline's copy only and within the time of the first fetch. They are not in `commands`;
   `lock_renewed` in the report says it.
   Then the project's own commands (`--verify`, the input `verify`), if any: one per line, in order, from the project's
   folder. They are split into words without a shell, and what a shell would treat specially is wrong usage. A first word
   `blood` is the compiler being tested, and its folder is first on `PATH` for scripts. Otherwise they get the environment,
   HOME and `--timeout` of the `blood` commands. After one that does not pass, the rest are not run (`could_not_run`).
4. With the new compiler, in this order: `blood pkg update`, `blood pkg fetch`,
   `blood rewrite --to NEW --from OLD --apply --allow-dirty`, `blood lint --fix`.
   Between the rewrite and `lint --fix`: check, add missing dependency entries, `blood pkg update`, again
   until nothing is missing, nothing could be added, 5 rounds, or the time of one command (`--timeout`)
   is used up by the whole step. Its runs are not in `commands`.
5. `blood check`, `blood test` and the project's own commands again. The patch is read before this, so nothing that they
   write is in it. The report calls each one `verify: ` and its line, and compares it as a whole command. Sort failures into new, already failing and fixed. What failed
   before and now stops at loading packages is "not judged".
   A timeout or a tool that could not run is "not judged", never a pass.
6. Write a patch, a JSON report and a PR body. The status is `up_to_date`, `clean`, `clean_with_advice` or
   `needs_work`. The `notes` of `blood rewrite` are advice: grouped by symbol and message, and never a reason for
   `needs_work`. `blocked*`, `skipped*`, `deferred`, a held pin, files left out of the patch, refused dependency
   entries and anything unclear are manual work, and mean `needs_work`. With advice it is never plain `clean`.
   The PR body shows how long commands took, from `duration_ms`, and links the release notes, built only from parsed versions.
   Times differ in every run, so a changed time alone is never news: `publish` decides by the commit and the marker, not the text.
7. The program's last line on stdout is `status: ` and the status. `action.yml` passes on only the words that it lists, as its
   output `status`, and appends `pr_body.md` to the run's page. The workflows skip `publish` for `up_to_date` and `unchanged`;
   without a status it runs. A new status goes in `Status`, `status_word`, `status_text`, `status_of`, `pr_body`, `parse_report` and
   `read_results` (they refuse a report whose status doesn't fit its contents), `publish_results`, `state_line`, `HELP`, `action.yml`
   (the list and the description of the output), the README, and, when there is nothing to publish, the `if` of both workflows.

## Facts about Blood (0.0.26)
- Set `BLOOD_TOOLCHAIN=local` and `BLOOD_TOOLCHAIN_AUTO=0`, so the compiler that was started is
  the one that runs. Without it, a new compiler refuses pins below its minimum.
- `blood pkg update` goes before `blood rewrite`: stale lock refs make the rewrite fail.
- With an empty HOME, `blood check` and `blood test` can stop at package.lock before looking at the
  code. `blood pkg fetch` downloads the packages. Without a package.lock it exits with 1 and
  "pkg: manifest missing: package.lock", which is fine. In a member of a workspace it names the lock
  file of the workspace's root, such as "../package.lock".
- `blood rewrite --to` bumps the `toolchain:` pin itself, but holds it if a step was deferred or
  skipped. `--apply` needs a clean Git tree unless `--allow-dirty` is given.
- `blood rewrite` does not run on Windows. Blood needs Clang 16+ on Linux.
- `blood --json check --all-errors` lists `undeclared_dep` errors in `diagnostics`, one error per element.
- `blood --json pkg info NAME` says whether a package is a workspace member and its folder, from the
  workspace root even when it runs in a member. `package.lock` is at that root too.
  `blood --json pkg search` prints the catalog of Blood's own packages without a network.
- `blood pkg update` refuses entries that lack needed powers (exit 3 with `authority_required`, or 1)
  and then changes nothing. Only `blood check` refuses dependency cycles between members.
- Official guide: `docs/guide/upgrading.md` in `anomalyco/blood`.

## Security
- A project's code and tests are untrusted. Every `blood` command gets a minimal environment
  with no tokens and a separate HOME.
- The engine never adds `caps`, `allow_ffi`, `allow_callbacks`, `ffi` or a `Grant` to a project.
- The job that runs project code has a read-only token. In `action.yml` only the preflight step gets it, before
  any project code runs. The workflow's checkout step uses it too, and must keep `persist-credentials: false`.
  A separate job, which never runs project code, receives only the patch and report
  and opens the PR.
- Treat the patch, the report and compiler output as untrusted in the publishing job: refuse
  paths outside the project, under `.git` or `.github`, and symlinks. Text put in a PR body
  must not break out of its code block or mention people.
- Never merge a PR. Never push to the default branch. Only push the bot's own branch.
