# TLDR installation notes
```bash
git clone git@github.com:DUNE-DAQ/drunc.git
cd drunc
source ~np04daq/bin/web_proxy.sh
pip install -e .[dev]
pre-commit install
pre-commit run --all-files
source ~np04daq/bin/web_proxy.sh -u
```
You need to set the web proxy to enable installation of the developer only dependencies, and unset it only after running so the tooling gets installed.

# how to install `drunc` as a developer on an `np04` machine

When installing as a developer, you should install as follows
```bash
pip install -e .[dev]
```
the `[dev]` installs the `[dev]` dependencies declared in the `pyproject.toml`, this will import all the tools configured with `pre-commit`

## `pre-commit`
Defines CI style toolkit that runs locally when you `git commit`. To make use of the hooks, after installing, you should run
```bash
source ~np04daq/bin/web_proxy.sh
pip install -e .[dev]
pre-commit install
pre-commit run --all-files
source ~np04daq/bin/web_proxy.sh -u
```
This will install the `pre-commit` hooks every time you run git commit, and will block the commit before all the hooks pass successfully. The following tools are used in the hooks

### Ruff
Ruff is a linter that checks against the rules we have configured in the `pyproject.toml`. The hook will flag any places that the code is not compliant with the selected rules. Ruff can also fix some of your code with
```bash
ruff check . --fix
```
Where the linter will fix everything that is simple to do so. You will be able to see what was changed when you check your `git status` and `git diff`. 