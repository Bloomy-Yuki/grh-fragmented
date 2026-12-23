# Where this repository comes from

This is a copy of the `grh/` folder (the readable edition) of
<https://github.com/lsernau/grh-lean> at commit `72fead102f663d5c7a407964a13dc0cf9d977207`.
Copyright 2026 Anthropic, PBC, Apache License 2.0. See `LICENSE`, `NOTICE` and `ATTRIBUTION.md`.

## Changes made here

- Every `.lean` file has extra comment lines of the form `-- frag:3f9a1c2e`. No other line was
  changed. `frag.py strip` removes them and restores the original bytes.
- `fragments/` was added: review pages generated with the fragment-skill from
  <https://github.com/Bloomy-Yuki/frag-meant>. Start at [`fragments/README.md`](fragments/README.md).
- `.github/workflows/pages.yml` was added. It publishes `fragments/frag-graph.html`, a 3D graph of
  the pages, at <https://bloomy-yuki.github.io/grh-fragmented/>.
- This file was added. All other files, including `README.md`, are unchanged from the original.

## Contributors to the fragment pages

- [@Bloomy-Yuki](https://github.com/Bloomy-Yuki)
- Claude (Anthropic), through [Claude Code](https://claude.com/claude-code): wrote the explanations

The proof itself is not theirs: `README.md` and `ATTRIBUTION.md` give its authors.

## Status of the explanations

The explanations, scores and LaTeX in `fragments/` were written by AI models and have not been
reviewed by a person. A page counts as reviewed only when its frontmatter says
`reviewed_by_human: true`. Lean was not run here, so nothing in `fragments/` is evidence that the
proof compiles.
