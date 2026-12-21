# coderalbagne-kit

Validate JSON files and print a normalized form.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m coderalbagne_kit.cli --help
```

```python
from coderalbagne_kit.core import CoderalbagneTool

tool = CoderalbagneTool()
print(tool)
```

## Layout

```
coderalbagne_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 coderalbagne
