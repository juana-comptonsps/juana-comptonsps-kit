# juana-comptonsps-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m juana_comptonsps_kit.cli --help
```

```python
from juana_comptonsps_kit.core import JuanaComptonspsTool

tool = JuanaComptonspsTool()
print(tool)
```

## Layout

```
juana_comptonsps_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 juana-comptonsps
