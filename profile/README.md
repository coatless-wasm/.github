# R and Python in the Browser

Welcome to [@coatless](https://github.com/coatless) and contributors' projects for running R and Python in the browser.
Each one turns a folder of scripts, data files and a list of packages into a static website where the code runs on the visitor's own computer, through [webR](https://docs.r-wasm.org/webr/latest/) or [Pyodide](https://pyodide.org). Nothing runs on a server, so any static host will do.

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/coatless-wasm/.github/main/profile/org-dark.svg"><img src="https://raw.githubusercontent.com/coatless-wasm/.github/main/profile/org-light.svg" alt="You write a folder with R or Python files, data and a list of packages. webrarian builds the R folder and pyodidarian builds the Python one, each into _site/, one static folder with the page, the workspace and your files. Readers open it from any static host and get live R or Python in their browser, with an editor, a console, their files and plots, and nothing to install." width="100%"/></picture>

## Projects

Each project is maintained in its own repository.

| Project | Language | Purpose |
|---------|----------|---------|
| [webrarian](https://github.com/coatless-wasm/webrarian) | R | Builds a site from R scripts, data files and packages. Read the [documentation](https://coatless-wasm.github.io/webrarian/) or try the [live demo](https://coatless-wasm.github.io/webrarian/demo/). |
| [pyodidarian](https://github.com/coatless-wasm/pyodidarian) | Python | The Python counterpart of webrarian, with the same function names. Read the [documentation](https://coatless-wasm.github.io/pyodidarian/), try the [live demo](https://coatless-wasm.github.io/pyodidarian/demo/) or install it from [PyPI](https://pypi.org/project/pyodidarian/). |
| exlibris | TypeScript | The workspace every site opens in the browser: an editor, a console, a files panel and a plot pane. webrarian and pyodidarian each carry a prebuilt copy. Not public yet. |

## Installation

webrarian installs from GitHub:

```r
# install.packages("pak")
pak::pak("coatless-wasm/webrarian")
```

Then build a first site and preview it:

```r
library(webrarian)
catalog("my-site")
acquire_package("dplyr", path = "my-site")
bind("my-site")
reading_room("my-site")
```

pyodidarian installs from PyPI:

```sh
pip install pyodidarian
```

Its commands have the same names:

```sh
pyodidarian catalog my-site
cd my-site
pyodidarian acquire-package seaborn
pyodidarian bind
pyodidarian reading-room
```

## Requirements

We assume at least the following is available:

- R (>= 4.4) for webrarian, or Python (>= 3.11) for pyodidarian
- A current web browser, to open a site
- Docker, only for webrarian to compile local and GitHub packages (prebuilt packages need none)
- Additional dependencies specified in each repository

## Contact

For questions, suggestions, or issues:

- Open an issue in the relevant repository
- Report a security problem privately, as the [security policy](https://github.com/coatless-wasm/.github/blob/main/SECURITY.md) describes
- Contact [@coatless](https://github.com/coatless) directly through [social media](https://thecoatlessprofessor.com/)

## License

webrarian and pyodidarian are licensed under AGPL-3, and the sites they generate are yours to license as you choose (see webrarian's [`LICENSE.note`](https://github.com/coatless-wasm/webrarian/blob/main/LICENSE.note) and pyodidarian's [`EXCEPTION.md`](https://github.com/coatless-wasm/pyodidarian/blob/main/EXCEPTION.md)).

## Acknowledgments

We thank all contributors who have helped improve and maintain these projects. Special thanks to the [webR](https://github.com/r-wasm/webr) and [Pyodide](https://github.com/pyodide/pyodide) teams, whose work brings R and Python to the browser, and to the R and Python communities for their continued support and inspiration.

---

*This organization is maintained by [@coatless](https://github.com/coatless). For more information about other projects, visit [thecoatlessprofessor.com](https://thecoatlessprofessor.com).*
