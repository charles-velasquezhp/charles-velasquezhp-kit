# charles-velasquezhp-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m charles_velasquezhp_kit.cli --help
```

```python
from charles_velasquezhp_kit.core import CharlesVelasquezhpTool

tool = CharlesVelasquezhpTool()
print(tool)
```

## Layout

```
charles_velasquezhp_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 charles-velasquezhp
