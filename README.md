# Explainers

## Visual explainers

- 2026-12-09 · [CDI registry import](https://claude.ai/artifact/BDkWVVmnW42dDqTXcw1pPF) · registry import: pod pull, node pull with a server sidecar (up to v1.66) and with an image volume (PR #4237, v1.67+), talk path Background → Before: server sidecar → After: image volume → Why it matters (field data; beyond CDI: OpenShift bug OCPBUGS-127118, Azure Linux test backport, Red Hat and Microsoft partnership) → Thanks, then Pod pull, Compare all three, API reference · checked on containerized-data-importer d333d8a (PR #4237 merged, same tree as f3d1caf; in v1.67.0 via #4378) and c1ec771 (main before it), and kubevirt de139ae for the Background · source: `visual/2026-12-09-node-pull-image-volume.html`

## Stories
