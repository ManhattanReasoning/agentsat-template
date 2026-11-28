# Public benchmark (PorcoBench v2, 70 instances)

The public set used by the AgentSAT beta and alpha round. The held-out final set is not here.

| File | Contents |
| --- | --- |
| `v2/public/manifest.csv` | The 70 instances: sizes, tiers, known results, download URLs and checksums |
| `v2/answers.alpha.json` | Expected `sat` / `unsat` label per instance |
| `v2/public/baseline.original.csv` | Capped Kissat and MiniSat CPU runs on these instances |
| `v2/split-policy.json` | How the benchmark was split |
| `v2/public/SHA256SUMS` | Checksums of the published packet |

See [the methodology](../docs/methodology.md) for what the labels do and do not certify. Source licenses are mixed; see the `license_status` column.

## Verify

`SHA256SUMS` also lists packet files that are not copied here, so ignore the missing ones:

```sh
cd benchmark/v2/public && shasum -a 256 -c --ignore-missing SHA256SUMS
```

## Download the instances

The CNF files are not stored in this repository. This fetches them from the Global Benchmark Database into `cnf/` and checks each one (run it from the repository root):

```python
import csv, hashlib, pathlib, urllib.request

for row in csv.DictReader(open("benchmark/v2/public/manifest.csv")):
    path = pathlib.Path(row["file"])
    if not path.exists():
        data = urllib.request.urlopen(row["url"], timeout=60).read()
        assert hashlib.sha256(data).hexdigest() == row["compressed_sha256"], row["id"]
        path.parent.mkdir(parents=True, exist_ok=True)
        path.write_bytes(data)
```
