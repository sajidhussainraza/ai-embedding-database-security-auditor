<p align="center">
  <img src="assets/banner.svg" alt="AI Embedding Database Security Auditor banner" width="1280">
</p>

<h1 align="center">AI Embedding Database Security Auditor</h1>

<p align="center"><strong>Audit declared embedding and vector-database security: tenant isolation, access control, embedding inversion risk, poisoned vectors, backup encryption and query logging. Dependency-free Python CLI.</strong></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-blue.svg" alt="Python 3.10 or newer">
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen.svg" alt="No dependencies">
</p>

## Why this exists

Embeddings remember. Protect the vector store like the data it came from. This tool turns a declared vector store posture into a scored,
ranked fix list a reviewer can gate in CI, instead of a spreadsheet nobody
re-reads. Domain: AI security.

> Only assess systems you own or have permission to assess. This tool only
> reads a JSON file you declare: it never connects to a live system, probes
> a host, or touches the network, and has no network code at all. All
> shipped samples are synthetic.

## Quick start

```bash
python3 ai_embedding_database_security_auditor.py examples/sample-hardened.json
python3 ai_embedding_database_security_auditor.py examples/sample-exposed.json --format json
python3 ai_embedding_database_security_auditor.py examples/sample-critical.json --format csv --output report.csv
python3 ai_embedding_database_security_auditor.py examples/sample-exposed.json --fail-below 75
```

Exit codes: 0 on success, 1 when `--fail-below` trips, 2 on usage, file or
validation errors. Expected outputs for every sample are shipped beside the
inputs in `examples/` as `-output.txt`, `-output.json` and `-output.csv`.

## Input format

```json
{
  "organization": "Example Organization",
  "vector_stores": [
    {"id": "vector-store-1", "criticality": "critical",
     "tenant_isolation_enforced": true, "access_control_applied": false}
  ]
}
```

Each vector store declares the controls below as true/false (missing counts
as false). `criticality` is one of critical, high, medium, low and weights
that item in the overall score.

## Checks

| Key | Severity | Weight | Finding when absent |
|---|---|---:|---|
| `tenant_isolation_enforced` | critical | 20 | Tenant isolation not enforced |
| `access_control_applied` | critical | 18 | Access control not applied |
| `inversion_risk_assessed` | high | 14 | Embedding inversion not assessed |
| `poisoned_vectors_checked` | high | 12 | Poisoned vectors not checked |
| `query_logging_enabled` | high | 12 | Query logging not enabled |
| `backups_encrypted` | medium | 10 | Vector backups not encrypted |
| `deletion_propagates` | medium | 8 | Deletion does not propagate |
| `index_owner_named` | low | 6 | No index owner named |

## Scoring

Per item: earned weight / 100. Overall: criticality-weighted average.
Grades A (90+) to F (below 40); verdicts HARDENED, SUPERVISED, EXPOSED,
UNGUARDED, CRITICAL. See `docs/scoring.md`.

## Tests

```bash
python3 -m unittest discover -s tests
```

## Author

Sajid Hussain Raza, Co-founder and Director, Cyber Legends, Lahore.
https://cyberlegends.org

## License

MIT. See `LICENSE`.
