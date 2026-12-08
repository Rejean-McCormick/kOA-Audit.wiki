# Ecosystem diagnostic bridge — 0.22.0

GitHub Audit and Diagnostic du kOA Digital Ecosystem remain separate engines. The latter checks inter-repository relationships, APIs, events, contracts and E2E paths; Audit imports normalized campaign metadata only. It does not rerun tests, start applications, certify E2E or change maturity.

## Import a completed campaign

Windows: **Outils avancés → Diagnostic écosystème → Importer ZIP / summary.json** or campaign folder. Accepted inputs include a `latest.zip` containing `latest/summary.json` and `latest/levels/Nxx/result.json`.

```powershell
py -3 -m koa_audit ecosystem-diag-import --input "C:\path\latest.zip"
py -3 -m koa_audit ecosystem-diag-status
```

The default local directory is `%LOCALAPPDATA%\kOA-GitHub-Audit\ecosystem-diag\records\`. Reimporting identical content does not overwrite the record; a conflicting digest for the same `run_id` is refused. `--out` is available for a private JSON outside `docs/`.

## Retained and excluded

Schema `levelupdiag.campaign-summary.v2`, source family, run ID, UTC dates, declared verdicts, bounded aggregate counts and SHA-256 digests. Individual provided level results are checked for consistency. Absolute source paths, endpoints, correlation IDs, trace payloads, free-form findings and secrets are excluded. A digest is not an independent author signature or Git HEAD verification.

49 Audit inventory entries, 53 diagnostic declared identifiers and 55 observed repositories in the historical November 20 campaign are separate scopes. No inventory or certification is modified automatically. Bridge records are **excluded from GitHub Pages** and public exports.

See [[Evidence-and-Publishing-0.22]].

## Snapshot sources

- `docs/ECOSYSTEM_DIAG_BRIDGE.md`
- `koa_audit/ecosystem_diag.py`
- `tests/test_ecosystem_diag_import.py`
- `pyproject.toml`
