# hermes-agent-windows freeze (windows-freeze-20261203)

This repository is a **verified public freeze** (reference snapshot) of
[zapabob/hermes-agent-windows](https://github.com/zapabob/hermes-agent-windows)
at commit `e03553f99955bdd6539cff0ffd93c4b2e1919dd1`. It is **not** a maintained development line, **not** an
auto-update target, and not the repository used for normal operation. Normal
operation and future work continue in the source repository and on upstream
[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent).

## What is published

- One root commit tagged `windows-freeze-20261203` whose tree equals the source tree at the
  frozen commit, minus one excluded directory (see below).
- A docs commit on `main` adding `FREEZE_MANIFEST.yaml` and `THIRD_PARTY_NOTICES` and
  replacing the source `README.md` with this freeze documentation; the frozen source
  README remains reachable via the freeze tag.
- The frozen commit is the shallow (depth-1) view of the source repository.
  Deep history exists only in a private preservation area and is not published.

## Exclusions and residue

- `docs/windows/selective-security-20261003/` is excluded from the published
  tree (decision PD-1: local machine-owner username residue inside
  security-review documents; the content is preserved privately).
- Some tracked files contain the machine-owner username in path examples.
  This residue is accepted as non-secret and is recorded in
  `FREEZE_MANIFEST.yaml`.
- The published tree SHA differs from the source tree SHA because of the
  exclusion; the freeze root commit has no parents, so excluded content is not
  reachable from any published ref.

## Submodules and licenses

Submodule gitlink SHAs are recorded as in the frozen tree (20 entries);
submodule content is not vendored here. Note: `plugins/artex` exists only in the
source index (staged, never committed at the frozen commit) and is absent from the
frozen tree, so a fresh clone will not create it. Third-party licenses, including
submodule licenses verified at their pinned commits, are listed in
`THIRD_PARTY_NOTICES`. The root license (MIT) is preserved unchanged.

## Secret scanning

The published tree was re-scanned with the same pattern set as the source-tree
scan before the first push. The scan is pattern-based and is not proof of the
absence of all secret forms; results are recorded in the freeze manifest.