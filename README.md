# Italian Grammar Reference

[Read the book online](https://joshrotenberg.com/italian-grammar-reference/)
· [Deployment status](https://github.com/joshrotenberg/italian-grammar-reference/actions/workflows/pages.yml)

A compact field manual for learners who know enough Italian to have forgotten
some Italian.

Use it for questions that recur from A2 onward: how agreement works,
which past tense fits, where a pronoun goes, whether a verb takes `a` or `di`,
what `ne` replaces, and why a subordinate clause needs the subjunctive.

A [CILS B1 Cittadinanza section](src/cils-b1/README.md) maps the exam syllabus to
the chapters and adds writing and speaking practice.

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

The book is still growing. See the roadmap for planned topics.

Every push to `main` is built, tested, and published to GitHub Pages by the
repository's Pages workflow. Pull requests run the same build and test steps
without deploying.
