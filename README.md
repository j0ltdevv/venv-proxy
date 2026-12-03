# venv-proxy

[![Tests](https://github.com/j0ltdevv/venv-proxy/actions/workflows/test.yml/badge.svg)](https://github.com/j0ltdevv/venv-proxy/actions/workflows/test.yml)
[![PyPI](https://img.shields.io/pypi/v/venv-proxy.svg)](https://pypi.org/project/venv-proxy/)
[![Python](https://img.shields.io/pypi/pyversions/venv-proxy.svg)](https://pypi.org/project/venv-proxy/)
[![License](https://img.shields.io/pypi/l/venv-proxy.svg)](https://github.com/j0ltdevv/venv-proxy/blob/main/LICENSE)
[![Downloads](https://static.pepy.tech/badge/venv-proxy)](https://pepy.tech/project/venv-proxy)

Transparent shims so `python`, `python3`, `pip`, and `pip3` always resolve to the nearest `.venv` without running `source .venv/bin/activate`.

## Demo

Without `venv-proxy` (points to system Python):
[![asciicast](https://asciinema.org/a/giRJiVkZEUVAGxu3.svg)](https://asciinema.org/a/giRJiVkZEUVAGxu3)

With `venv-proxy` (points to `.venv` automatically):
[![asciicast](https://asciinema.org/a/WbkVorR0pe8TlS2r.svg)](https://asciinema.org/a/WbkVorR0pe8TlS2r)

## Why

Forgetting `source .venv/bin/activate` pollutes the global Python environment or breaks scripts. Coding agents (Claude Code, Cursor, Copilot) hit the same issue because they run non-interactive shell commands without activating virtualenvs (see [anthropics/claude-code#9368](https://github.com/anthropics/claude-code/issues/9368)).

## How It Works

`venv-proxy` places lightweight shims for `python`, `python3`, `pip`, and `pip3` at the front of `PATH`. When invoked, each shim:

1. Walks up from the current working directory
2. Finds the nearest `.venv/bin/` directory
3. Replaces itself via `os.execv()` with the matching binary
4. Falls back to system Python if no `.venv` exists

```
my-project/
├── .venv/
│   └── bin/
│       ├── python
│       └── pip
├── src/
│   └── main.py
└── tests/
    └── test_main.py
```

## Install

```bash
pip install venv-proxy
venv-proxy install

# Add to your shell profile if needed:
export PATH="$HOME/.local/bin:$PATH"
```

## Usage

```bash
cd my-project
pip install requests   # installs into .venv
python main.py         # runs with .venv/bin/python
```

## Commands

```bash
venv-proxy install     # install shims into ~/.local/bin
venv-proxy uninstall   # remove shims
venv-proxy status      # show which venv would be used from CWD
venv-proxy doctor      # diagnose PATH and shim issues
```

## Debug Mode

```bash
VENV_PROXY_DEBUG=1 python script.py
# venv-proxy: using /home/user/my-project/.venv/bin/python
```

## FAQ

- **Does it work with `uv`?** Yes. Any `.venv/bin/python` works (venv, virtualenv, uv, poetry).
- **What if there is no `.venv`?** It falls back to system Python.
- **Any runtime overhead?** Negligible; `os.execv()` replaces the process in place without spawning a wrapper subprocess.
- **Does it work in CI?** Yes, as long as `~/.local/bin` is on `PATH`.
- **Windows?** Linux and macOS only for now.

## Requirements

- Python 3.9+
- Linux or macOS

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT
