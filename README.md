<div align="center">

<h1>Depyore</h1>

**Bring old code back to life.**

Restore the Python and Node.js dependencies a project had on the day it worked.

[Website](https://uniqueoss.com) · [Releases](https://github.com/uniqueopensource/depyore/releases) · [Issues](https://github.com/uniqueopensource/depyore/issues)

[![Tests](https://github.com/uniqueopensource/depyore/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/uniqueopensource/depyore/actions/workflows/test.yml)
[![PyPI version](https://img.shields.io/pypi/v/depyore?logo=pypi&logoColor=white&label=PyPI&color=3775A9)](https://pypi.org/project/depyore/)
[![Docker pulls](https://img.shields.io/docker/pulls/uniqueoss/depyore?logo=docker&logoColor=white&label=docker%20pulls&color=2496ED)](https://hub.docker.com/r/uniqueoss/depyore)
[![GitHub stars](https://img.shields.io/github/stars/uniqueopensource/depyore?logo=github&label=stars&color=F5B301)](https://github.com/uniqueopensource/depyore/stargazers)
[![License](https://img.shields.io/badge/license-MIT-2EA44F)](LICENSE)

</div>

**Windows (PowerShell)**

```powershell
irm https://raw.githubusercontent.com/uniqueopensource/depyore/main/install.ps1 | iex
```

**Windows (Command Prompt)**

```bat
powershell -ExecutionPolicy ByPass -c "irm https://raw.githubusercontent.com/uniqueopensource/depyore/main/install.ps1 | iex"
```

**macOS and Linux (Terminal)**

```sh
curl -fsSL https://raw.githubusercontent.com/uniqueopensource/depyore/main/install.sh | sh
```

Works on a computer without Node.js or Python. Everything it needs comes along. Run it again any time to update.

Then run it. If the command is not found, open a new terminal window first.

```sh
depyore scan .
```

Depyore reads a checkout, finds clues about its original runtime, and asks uv or npm to rebuild its dependencies. It writes a separate environment and a JSON report. Free under MIT. No AI key.

## Try a recovery

Install Python 3.11+ and uv. For Node projects, also install Node.js and npm.

```sh
pip install depyore
depyore scan .
depyore restore . --date 2021-12-31 --verify check.py
```

From a checkout of this repository, try either included example:

```sh
depyore restore examples/python --date 2021-12-31 --verify check.py
depyore restore examples/node --date 2021-12-31 --verify check.cjs
```

| Stage | What you get |
| --- | --- |
| Scan | Latest Git commit date affecting the directory, runtime hints from .python-version, pyproject.toml, .nvmrc or package.json, and undeclared import candidates. Use --date for a known working date. |
| Restore | uv resolves wheels uploaded by the end of that UTC date. npm uses the existing lockfile when present, otherwise resolves by date. Every run gets its own .depyore directory. |
| Verify | A test script you select runs against the recovered dependencies. The report records whether it ran and passed. Run only trusted projects and tests. These environments share your account permissions. |
| Investigate | Run a passing Python baseline, then replace one direct or transitive pin per trial and rerun the same test. A failure identifies a candidate regression for that test. |
| Audit | Add --audit to query OSV for the recovered package names and versions. The advisory IDs are stored in report.json. An empty response only covers known advisories. |

```sh
depyore investigate examples/python --date 2021-12-31 --verify check.py --try-pin colorama==0.4.6
```

The report compares the versions visible to the scanning Python interpreter or installed in the source project's node_modules with recovered versions. Missing import candidates require review before adding them to a manifest. Python module names can differ from package names. Python projects need PEP 508 dependencies in requirements.txt or project.dependencies. Editable installs, requirements-file options, source-only Python releases, npm workspaces and native install scripts are outside this release. A failed check exits nonzero and retains its run directory for inspection. Repeated runs leave earlier results available.

Python recovery requests the declared interpreter from uv, or uses the current interpreter if no hint exists. Node recovery reads numeric major, minor or patch hints from .nvmrc or engines.node. If the installed runtime differs, it requests a dated Node binary from npm and runs the verification script with it. Complex engine ranges use the installed Node and npm engine validation. A Git date is a clue, and later maintenance commits can make an explicit date more accurate.

## Run with Docker

The image brings Python, uv, Node.js and npm. From the project you want to recover:

```sh
docker run --rm -v "${PWD}:/project" uniqueoss/depyore:0.1.0 scan .
```

The command is the same in Bash, zsh and PowerShell.

## Node CLI

With uv installed, `npx depyore scan .` launches the same version of the Python engine via uvx. The npm package is a lightweight launcher.

## GitHub Action

```yaml
steps:
  - uses: actions/checkout@v4
    with:
      fetch-depth: 0
  - uses: uniqueopensource/depyore@v0.1.0
    with:
      path: .
```

The action scans the checkout without running project code. Run the restore and investigate commands on trusted projects in your own environment.

## Related tools

For a current Node project that needs a quick setup check, try [Project Ready](https://github.com/uniqueopensource/project-ready). For an old `.ipynb` that needs diagnosis before you rebuild its environment, start with [Notebook Doctor](https://github.com/uniqueopensource/notebookdoctor).

<!-- CONTRIBUTORS:START -->
<h2>Contributors <a href="https://github.com/uniqueopensource/depyore/graphs/contributors"><img src="https://raw.githubusercontent.com/uniqueopensource/depyore/main/.github/contributors/count.svg" alt="3" height="20" align="top"/></a></h2>
<p>
  <a href="https://github.com/KPhanindraReddy" title="KPhanindraReddy"><img src="https://raw.githubusercontent.com/uniqueopensource/depyore/main/.github/contributors/kphanindrareddy.svg" width="40" height="40" alt="KPhanindraReddy"/></a>
  <a href="https://github.com/claude" title="claude"><img src="https://raw.githubusercontent.com/uniqueopensource/depyore/main/.github/contributors/claude.svg" width="40" height="40" alt="claude"/></a>
  <a href="https://github.com/durgeshmatam" title="durgeshmatam"><img src="https://raw.githubusercontent.com/uniqueopensource/depyore/main/.github/contributors/durgeshmatam.svg" width="40" height="40" alt="durgeshmatam"/></a>
</p>
<!-- CONTRIBUTORS:END -->
