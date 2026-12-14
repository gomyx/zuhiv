# zuhiv guide

I wrote zuhiv after the third time wildcard depth in TLS certificates broke a release; it is one Python file.

```sh
python -m zuhiv sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N certificates |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
