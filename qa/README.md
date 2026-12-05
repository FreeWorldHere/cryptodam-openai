# Conformance examples

The files under `hailey-contracts/` are fixed examples that this package is checked against. Each one lists phrases that the Hailey reading skill must keep, in English and in Korean, and says that the packaged ZIP must carry the same skill text as this repository.

They are data, not instructions. Nothing here runs when the package is installed, and the examples are not part of the ZIP.

To check the package and one example from this checkout:

```sh
python3 scripts/package.py --check
python3 - <<'PY'
import json
from pathlib import Path
guide = Path("skills/hailey-reading-analysis/SKILL.md").read_text(encoding="utf-8")
for path in sorted(Path("qa/hailey-contracts").glob("*.json")):
    fixture = json.loads(path.read_text(encoding="utf-8"))
    assert all(phrase in guide for phrase in fixture["required_phrases"]), path.name
print("ok")
PY
```

An example's file name is the SHA-256 of its public inputs: the connector revision it was written for and its own content.
