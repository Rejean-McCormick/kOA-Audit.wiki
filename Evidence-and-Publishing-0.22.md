# Evidence recognition and dated publishing — 0.22.0

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The passive diagnostic bridge imports completed v5 LevelUpDiag evidence without running tests/apps; it stores redacted local observations and does not alter certification or security maturity. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


The dashboard separates three meanings: **✓ Validé** (specific source-backed checked control), **Présent dans le code** (source-attributed implementation observation), **À vérifier** (not yet verified, not a failure). A test filename is not a passing test. The 53 security practices receive no automatic per-control pass without specific linked evidence. A Security Gate suite result is not 53 certifications.

47 supplied snapshots support the Modules & files inventory and functional specification sheets. SHA-256 identifies the inspected tree, not current functionality or security. Keep historical JUnit outcomes, campaign dates and source revisions separate. Corrections to source attribution do not rewrite past campaigns or private registries.

## Public dashboard

The FR/EN toggle changes UI labels; raw evidence, names and provenance remain unchanged. README/wiki links point to the owning repositories. The dated publication workflow supports `selected`, `all`, and `rollback`; use `preview_only=true` first, then explicit `preview_only=false` and environment approval where configured. Archived source commits and UTC dates preserve historical views.

Private local evidence, raw paths and [[Ecosystem-Diagnostic-Bridge]] imports are not public. Public documentation is not security or production certification.

## Snapshot sources

- `README.md`
- `docs/VALIDATIONS_AUTOMATIQUES_V021.md`
- `docs/SOURCE_STRUCTURE_AND_LIMITS_2026_10_30.md`
- `docs/PUBLICATIONS_DATEES_FR_EN.md`
