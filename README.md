# toolchains

Part of **quirq infra** ("qq"), quirq-ai's CI/CD system for repos in any language. This repo builds
the toolchains every qq build uses, publishes them, pins them by digest, and promotes them from
staging by reviewed pull request.

**Chromium counterpart:** CIPD packages built by 3pp, and clang's upload-then-promote flow. A
toolchain is built once by CI, stored by content digest, and a build refers to it only by that
digest, never by a moving version.

## How it works (v0)

- **Transport.** OCI artifacts on `ghcr.io/quirq-ai/toolchains/<name>`, addressed by digest (plan
  decision D6). v0 has no containers, so each artifact is one tarball layer that `qq sync`
  unpacks without a container runtime. Linux x86_64 only.
- **Staging.** A change to a toolchain's spec is built in CI and pushed with a `staging-…` tag.
- **Promotion.** A reviewed PR moves the staged digest into `promoted.toml`. That file is what the
  roller reads to update pins in product repos.
- **Reproducibility (V1-TCH-01).** `build`'s `reproduce` job builds every toolchain a second time,
  on another runner, and compares the digests (`qqtc reproduce`). A toolchain whose spec sets
  `[build] deterministic = true` fails the check unless both builds are the same bytes; for the
  others the result and the entries that differ (`qqtc diff`) are reported in the run summary, so
  one can be shown reproducible before it is declared. Builds run with `SOURCE_DATE_EPOCH` set to
  the pack time, in a fixed work path. Node and Python are declared deterministic, and `publish`
  needs `reproduce`, so a declared toolchain that does not reproduce is never staged.

## Adding or moving a toolchain

1. Edit `toolchains/<name>/toolchain.toml` (version, source URL and sha256) and its `build.sh`.
   Open a PR. The `build` check builds it, smoke-tests it, and builds its pinned consumer repos.
2. When it lands, `build` on `main` stages it as `ghcr.io/quirq-ai/toolchains/<name>:staging-…`
   and prints a ready-made record in the run summary. Staging happens before the consumer builds
   run, so a staged digest is promotable only if that run's `consumers` job is green.
3. Promote it in its own PR: `python tools/qqtc.py promote <name> --record staged.json`, which
   rewrites `promoted.toml` in its one canonical form (hand edits are refused). That PR may change
   only `promoted.toml` and `README.md`. The `promotion-gate` check pulls the digest, checks that
   a staging build of a commit on `main` produced exactly those bytes, and re-runs the smoke tests
   and consumer builds on them. It runs main's `qqtc`, `gate.py` and specs, never the PR's (the
   workflow file that picks them is the PR's, see the caveat under "Needs suraj"), and judges
   what will actually merge. On every PR it also refuses workflows that could fake it:
   another check named `promotion-gate`, changed gate triggers, or a token that can write checks
   or statuses (`tools/gate.py`). A reviewer approves; then it merges through the merge queue,
   where the gate runs again. The check is advisory until the toolchains ruleset requires it.
   gate #25 adds it to that ruleset; it becomes required when gate's settings are next applied,
   which has not happened yet.
4. The toolchain roller (quirq-ai/rollers, V0-ROL-01) reads `promoted.toml` and opens pin-update
   PRs in product repos.

Plan and all v0 items: [quirq-ai/infra-config](https://github.com/quirq-ai/infra-config),
`docs/plan.md` and `docs/v0.md`.

## v0 status

| Item | What | PR | State |
|---|---|---|---|
| V0-TCH-01 | Python toolchain (CPython 3.14.8) | #2, #5 | Built by CI, promoted by digest; xo-space's suite passes on it in CI (1713 collected; an independent run on 3.14.8 got 1705 passed, 8 skipped) and its route parity check passes. xo-space's `infra/repo.toml` now pins this digest. |
| V0-TCH-02 | Node.js 24.21.0 LTS and pnpm 11.28.2 | #3, #5 | Built and promoted by digest; innernet installs, typechecks and builds with it in CI, and innernet's `infra/repo.toml` now pins this digest. |
| V0-TCH-03 | Staging and promotion | #4, #5 | Promotion PR #5 passed the promotion gate and landed. gate's apply at 6610664 turned on this repo's ruleset and merge queue (V0-ORG-03); no promotion has landed through the queue since, and `promotion-gate` is not a required check yet. |
| V1-TCH-01 | Reproducibility check | this PR | Node 24.21.0 rebuilt in a cloud session gave `sha256:8c0ab89a…2d01`, the same bytes as the promoted digest CI built in October, and CI's second-runner rebuild must match. Python 3.14.8 matched on two CI runners (`sha256:4d7def37…d34e`, run 52376359381) once builds use a fixed work path, so it is declared deterministic too, as revision 2 (its bytes differ from the promoted revision 1, built in a random path). Products keep revision 1 until 3.14.8-r2 is promoted. |

Promoted pins live in [`promoted.toml`](promoted.toml); the roller (V0-ROL-01) reads them from there.

**Needs suraj (org admin):**
- `ghcr.io/quirq-ai/toolchains/python` and `ghcr.io/quirq-ai/toolchains/node` are public: an
  anonymous pull of each promoted digest works. New packages start private, so every new toolchain
  added here adds a package that must be made public in its settings, under "Change visibility",
  before `qq sync`, recipes and product-repo CI can pull it.
- The toolchains ruleset from quirq-ai/gate (V0-ORG-03) is applied as of gate 6610664: required
  code-owner review (stale approvals are dismissed on each push), `ci` required, and a merge queue
  that merges one PR per group. gate #25 adds `promotion-gate` to the required checks; it takes
  effect at the next run of gate's apply. On GitHub Free there is no org-required workflow, so the
  `promotion-gate` workflow file comes from the PR: a PR that edits it can change which tools
  judge it, and only your code-owner review of `.github/` stops that, so read any change to it
  line by line. The workflow rules in `gate.py` cannot close every way to fake the check: anyone
  with write access can push a branch, with no PR and no review, whose workflow has
  `checks: write` and posts a green `promotion-gate` check on any commit, or post a status with a
  token. So the roller must re-verify each pin rather than trust `promoted.toml` alone.

## Changing when the gate runs

The gate runs on PRs into `main`, in the merge queue and on push to `main`. Those triggers are
pinned in `GATE_TRIGGERS` in `tools/gate.py`, and the gate judges every PR with main's copy of it.
So a PR that changes the triggers in `.github/workflows/promotion-gate.yml` and `GATE_TRIGGERS`
together is refused on the PR and again in the queue, by design. Once `promotion-gate` is a
required check, such a PR cannot merge through the gate. It needs an owner, outside the gate:
suraj takes `promotion-gate` out of the toolchains ruleset's required checks, merges the PR, and
puts the check back. Every other PR, including changes to the gate's code that keep its
triggers, goes through the gate as usual.

## Working here

See [AGENTS.md](AGENTS.md). Run the checks with `python -m pytest`.
