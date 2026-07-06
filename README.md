# Sphinx Stack testing

An internal repository for various testing/QA experiments and benchmarks for [Sphinx Stack](https://github.com/canonical/sphinx-stack) functionality. Unrelated to the [standard documentation build tests](https://github.com/canonical/sphinx-stack/blob/main/.github/workflows/test-sphinx-stack.yml).

This is kept in a separate repo to not interfere with the default Sphinx Stack template, and because I'm not exactly sure what all of this even is yet but I needed somewhere to put it.

## Repository structure

The **`main`** branch is a copy of the Sphinx Stack with the addition of a general canary page that renders example structures of all (relevant) default extensions of the Sphinx Stack. It's a work in progress, and currently relies on visual verification.

Branches with the prefix **`scenario/`** will be simulations of documentation projects with different types of complexity. These don't exist yet, but plans include scenarios like:
* `scenario/custom-html-css`
* `scenario/custom-ci`
* `scenario/custom-requirements`
* `scenario/java`
* `scenario/custom-build`



