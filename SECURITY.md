# Security

## Report a problem

Please report it privately, not in an issue: open the repository's **Security** tab and choose **Report a vulnerability**.
Only the maintainers and the people they add can read the report.

Say which version you used, what an attacker could do, and how to reproduce it. Leave out tokens and private code.

For problems in the Blood compiler itself, go to [its own repository](https://github.com/anomalyco/blood).

## How it is built

An upgrade runs a project's code and tests, and those can come from anywhere. The design assumes that they are hostile.

- **Project code runs only in the `upgrade` job.** With the example workflow, that job's token can only read the repository.
  Each `blood` command, and each command of the `verify` setting, gets a small fixed environment without tokens, and its own home folder. This is not a sandbox: the
  code can use the network and whatever else the runner's user can reach.
- **The step that runs project code never gets a token.** Two earlier steps of the `upgrade` job use the job's token, before any
  project code runs. `actions/checkout` fetches the repository with it, and with `persist-credentials: false` doesn't keep it on
  disk. Within blood-transfuse, only the step that looks up the bot's branch and pull requests gets it, to skip a scheduled run
  that would only repeat itself. In private repositories that takes `pull-requests: read`.
- **The `publish` job never runs project code and doesn't trust the results.** It gets the patch and the report, checks both,
  and refuses the whole patch if a file in it is outside the project, in `.git` or `.github`, a link or a submodule. It also
  refuses a report whose status says more than its contents, such as `clean` with failures or work left to do. The
  key in the report that lets later runs be skipped is only checked for its form: a forged one can at most cause a skip. The job's
  token can write, but it only pushes the branch `blood-transfuse/upgrade` and never merges.
- **It never grants powers.** When it adds missing dependency entries, it never adds `caps`, `allow_ffi` or the like. What
  needs them is left for you.
- **Downloads are checked.** Compilers and the program itself come over HTTPS and must match the release's
  `SHA256SUMS.txt`. That finds a damaged or swapped file, not a release that was itself tampered with.
- **It uses unaudited cryptography for SHA-256 only.** Blood's `std.crypto` has not been audited. It is used to compare a
  downloaded compiler with the release's public checksum, and to make the key that lets a repeated scheduled run be skipped.
  It protects no secrets. HTTPS is left to the system's `curl`, `git` and `gh`.
- **Programs are started without a shell**, from an argument list and with a time limit. The README
  [lists them](README.md#programs-it-starts).

These checks limit where a patch can write, not what it says. Hostile project code could still change the patch or the
report, so read the pull request before you merge it, also when it says that everything passes.

On your own machine, `blood-transfuse` runs the project's code as your user. Only use it there with projects you trust.
