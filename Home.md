# kOA Digital Ecosystem — Audit Wiki

<!-- koa-wiki-source-review-20261223:begin -->
> **Source review — 23 December 2026.** The current captured implementation includes December engineering evidence and preserves the distinct scopes of the 49-reference inventory, 47 functional sheets and dated campaigns.
>
> **Version/scope: ** 0.22.0 (evidence-based offline audit). See [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23) for sources, limitations and dated evidence.
<!-- koa-wiki-source-review-20261223:end -->

> **Multilingual design:** the target architecture and implementation backlog are distinct from release evidence.

- [Architecture multilingue cible](Architecture-multilingue-cible)

Welcome to the English-language documentation for **kOA-Digital-Ecosystem-GitHub-Audit** (v0.22.0 — source snapshot, December 7, 2026).

The application provides **offline, read-only observation** of a reference inventory of 49 kOA repositories, targeted evidence review, engineering and security profiles, a manual architecture/security checklist, and a public-safe aggregate dashboard.

## Public dashboard (GitHub Pages)

**[Open the kOA Graph home dashboard](https://rejean-mccormick.github.io/kOA-Graph/index.html#validations)** to explore the published application directory, ecosystem graph and dated public documentation. The public site does not expose private local evidence or certify security or production readiness.

## Current implementation

- [[Ecosystem-Diagnostic-Bridge]] — private, passive import of completed ecosystem campaigns.
- [[Evidence-and-Publishing-0.22]] — source-backed evidence labels, functional sheets and dated FR/EN publishing.
- Inventory remains 49 reference repositories; 47 functional sheets and diagnostic campaign scope are distinct.

## Choose a workflow

| Goal | Guide |
| --- | --- |
| Open the app on Windows | [Quick Start](https://github.com/Rejean-McCormick/kOA-Audit/wiki/Quick-Start) |
| Find and inspect local repositories | [Offline Auditing](https://github.com/Rejean-McCormick/kOA-Audit/wiki/Offline-Auditing) |
| Interpret an audit finding | [Triage and Evidence](https://github.com/Rejean-McCormick/kOA-Audit/wiki/Triage-and-Evidence) |
| Track engineering and security profiles | [Repository Profiles and Checklist](https://github.com/Rejean-McCormick/kOA-Audit/wiki/Repository-Profiles-and-Checklist) |
| View and publish aggregate metrics | [Dashboard and Publishing](https://github.com/Rejean-McCormick/kOA-Audit/wiki/Dashboard-and-Publishing) |
| Import previous kOA diagnostics | [Historical Diagnostics](https://github.com/Rejean-McCormick/kOA-Audit/wiki/Historical-Diagnostics) |
| Understand boundaries and formats | [Architecture and Trust Boundaries](https://github.com/Rejean-McCormick/kOA-Audit/wiki/Architecture-and-Trust-Boundaries) |
| Use command-line functions | [CLI Reference](https://github.com/Rejean-McCormick/kOA-Audit/wiki/CLI-Reference) |
| Fix launch or preview problems | [Troubleshooting](https://github.com/Rejean-McCormick/kOA-Audit/wiki/Troubleshooting) |
| Publish these wiki pages | [Wiki Publishing](https://github.com/Rejean-McCormick/kOA-Audit/wiki/Wiki-Publishing) |

## The central principle

**Observed ≠ verified ≠ certified.** A repository may have a workflow configured without successful runs, no heuristic matches without being secure, and an engineering profile without being feature-complete. Unavailable or unreviewed data stays explicitly **unknown / not assessed**.

**Local inspection never modifies source repositories.** GitHub Pages and GitHub Wiki publication are separate, optional user actions using existing Git permissions.

## Current scope

- Inventory reference: **49 repositories** in `data/initial_inventory.json` (bundled snapshot, not a live authoritative inventory).
- Engineering/security checklist: **33 architecture patterns + 53 security patterns = 86 practices**.
- Initial profile folders: `Konnaxion`, `Orgo`, and `kOA-Linux-Koali`.
- Windows desktop launcher: `kOA_GitHub_Audit_Launcher.pyw`.
- Browser dashboard: `docs/index.html` (logo and `#1e6864` brand color).

The [README](https://github.com/Rejean-McCormick/kOA-Audit/blob/main/README.md) provides the short overview. This Wiki is the detailed user and maintainer reference.

<!-- koa-public-audit-links:begin -->
**Public audit / Audit public** — [Validations / Validation dashboard](https://rejean-mccormick.github.io/kOA-Graph/index.html#validations) · [Dernier audit / Latest audit](https://rejean-mccormick.github.io/kOA-Graph/audits/latest/)
<!-- koa-public-audit-links:end -->
