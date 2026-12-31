# song-kunwchv-kit

Summarize numeric CSV columns (n / min / max / mean).

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m song_kunwchv_kit.cli --help
```

```python
from song_kunwchv_kit.core import SongKunwchvTool

tool = SongKunwchvTool()
print(tool)
```

## Layout

```
song_kunwchv_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 song-kunwchv
