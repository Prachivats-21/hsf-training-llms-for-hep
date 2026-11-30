[![HSF Training Center][training-center-badge]][hsf-training-center]
[![Upcoming Events][schools-badge]][schools]
[![Twitter Follow][twitter-badge]][twitter]

<!-- ALL-CONTRIBUTORS-BADGE:START - Do not remove or modify this section -->
<!-- ALL-CONTRIBUTORS-BADGE:END -->

[![pre-commit.ci status](https://results.pre-commit.ci/badge/github/hsf-training/hsf-training-llms-for-hep/main.svg)](https://results.pre-commit.ci/latest/github/hsf-training/hsf-training-llms-for-hep/main)
[![deploy-book](https://github.com/hsf-training/hsf-training-llms-for-hep/actions/workflows/deploy.yml/badge.svg)](https://github.com/hsf-training/hsf-training-llms-for-hep/actions/workflows/deploy.yml)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24691645.svg)](https://doi.org/10.5281/zenodo.24691645)

# Large Language Models for HEP and Nuclear Physics

> **Note**
> Click [here](https://hsf-training.github.io/hsf-training-llms-for-hep/) for the training website!


An introduction to Large Language Models (LLMs) and its application on software development for HEP and Nuclear Physics

## 📅 Past events and videos

* 🎥 [Fixme Sample event Dec 1 - 13, 2022](https://indico.cern.ch/)

Emoji key: 🎥 (full video recordings available), ⛏️ (hackathon)

## 🤗 Contributing

We welcome all contributions to improve the lesson! Maintainers will do their best to help you if you have any
questions, concerns, or experience any difficulties along the way.

If you make non-trivial changes (i.e., more than fixing a simple typo), you are eligible to be added to the [HSF Training Community page][hsf-training-community],
as well as to the list of contributors [below](#contributors-).

We'd like to ask you to familiarize yourself with our [Contribution Guide](CONTRIBUTING.md) and have a look at
the [Jupyter Book documentation][jupyter-book] on proper formatting and how to render the lesson locally.

Quick summary of how to get a local preview: Install the requirements (you also need
[Node.js][nodejs] 18 or newer, which [Jupyter Book 2][jupyter-book] uses under the hood)
and start the live-reloading preview server:

```bash
pip install -r requirements.txt
cd book
jupyter book start --execute
```

Then open the URL printed in the terminal.
To produce the static site that gets deployed, run

```bash
cd book
jupyter book build --execute --html --strict
```

and open `book/_build/html/index.html` in your browser.

Before committing anything, we also ask you to install the [pre-commit][pre-commit] hooks of this repository:

```bash
pip3 install pre-commit
pre-commit install
```

Please see the current list of [issues][issues] for ideas for contributing to this
repository. For making your contribution, we use the GitHub flow, which is
nicely explained in the chapter [Contributing to a Project][progit] in Pro Git
by Scott Chacon.
Look for the tag ![good_first_issue][gfi-badge], which marks particularly simple issues to get you started.

## 💖 Authors

<!-- If we have a primary author/maintainer, who kicked off the whole lessen etc, he should get a dedicated shoutout here -->

Thanks goes to these wonderful people ([emoji key][allcontrib-emoji-key]) who contributed to
the content of the lesson:

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->

<!-- ALL-CONTRIBUTORS-LIST:END -->

Even more people contributed to the framework, but they are too many to list!
Instead, all regular contributors are listed on our [HSF Training Community page][hsf-training-community].


[jupyter-book]: https://jupyterbook.org/
[nodejs]: https://nodejs.org/
[pre-commit]: https://pre-commit.com/
[hsf-training-community]: https://hepsoftwarefoundation.org/training/community
[hsf-training-center]: https://hepsoftwarefoundation.org/training/curriculum.html
[training-center-badge]: https://img.shields.io/badge/HSF%20Training%20Center-browse-ff69b4
[schools]: https://hepsoftwarefoundation.org/Schools/events.html
[issues]: https://github.com/hsf-training/hsf-training-llms-for-hep/issues
[progit]: http://git-scm.com/book/en/v2/GitHub-Contributing-to-a-Project
[allcontrib-emoji-key]: https://allcontributors.org/en/reference/emoji-key/
[gfi-badge]: https://img.shields.io/badge/-good%20first%20issue-gold.svg
[schools-badge]: https://img.shields.io/badge/upcoming%20events-browse-ff69b4
[twitter-badge]: https://img.shields.io/twitter/follow/hsftraining?style=social
[twitter]: https://twitter.com/hsftraining
