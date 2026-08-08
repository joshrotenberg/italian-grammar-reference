# Italian Grammar Reference

[Read the book online](https://joshrotenberg.com/italian-grammar-reference/)
· [Deployment status](https://github.com/joshrotenberg/italian-grammar-reference/actions/workflows/pages.yml)

A no-nonsense field manual for learners who know enough Italian to have
forgotten some Italian.

This is not a linear course. It is a compact, cross-linked reference for the
questions that recur from A2 onward: how agreement works, which past tense fits, where a pronoun
goes, whether a verb takes `a` or `di`, what `ne` is replacing, and why a
subordinate clause needs the subjunctive.

## Read locally

```sh
mdbook serve --open
```

Run the checks with:

```sh
mdbook build
mdbook test
mdbook-lint --config .mdbook-lint.toml
```

The first edition is under active construction. The current chapters establish
the editorial format and cover several high-frequency trouble spots; the
roadmap lives in the book itself.

Every push to `main` is built, tested, and published to GitHub Pages by the
repository's Pages workflow. Pull requests run the same build and test steps
without deploying.
