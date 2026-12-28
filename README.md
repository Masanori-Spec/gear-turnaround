# GearTurnaround · equipment loan operations desk

**Development preview 0.1.0.** [日本語](README.ja.md). A local application that connects equipment reservations, handoffs, returns, inspection, maintenance windows, bounded reallocation and verifiable history. The example equipment and jobs are fictional.

**Status:** backend and independent allocation tests passed on Python 3.12.16; actual Chromium acceptance is pending because the development cloud lacks the browser executable. The first exact-package CI (run 52280889629) passed package/backend gates and launched Chromium 151, but the harness stopped at an ambiguous checkout button selector when two reservations were eligible. This replacement targets the intended reservation by ID with strengthened state assertions; its full CI gate has not yet run. This is not a formal release or a production-readiness claim.

## Download and run

1. Download [GearTurnaround-v0.1.0.zip](GearTurnaround-v0.1.0.zip). This archive contains the complete application, detailed Japanese/English guides, architecture, synthetic backup and tests. The repository's root is a distribution wrapper, not the application directory.
2. Extract the ZIP into a new folder. From the **extracted GearTurnaround folder**, run the following with Python 3.11 or newer:

```sh
python -m gear.server --db gear-turnaround.sqlite3 --port 8777
```

3. Open http://127.0.0.1:8777. The initial demo is synthetic. No internet, accounts or paid services are required during runtime.

Alternatively, from a checkout of this repository, verify and extract the distribution, then launch:

```sh
python verify_bundle.py GearTurnaround-v0.1.0.zip SHA256SUMS --extract gear-extracted
cd gear-extracted/GearTurnaround
python -m gear.server --db gear-turnaround.sqlite3 --port 8777
```

Choose a destination that does not yet exist. The verifier uses the [external SHA-256 sidecar](SHA256SUMS) and every member checksum in the archive's manifest. It rejects modified members, unlisted files and unsafe archive paths. The checksum detects inconsistency, not adversarial authenticity.

## Try the demo

- Overview: see overdue CAM-A and affected reservations.
- Impact and alternatives: preview a bounded exact reallocation, then explicitly commit.
- Handoff: record normal or damaged return and subsequent inspection; minimum turnaround still applies.
- History: verify replay, download a JSON backup or CSV, restore or branch without overwriting the original workspace.

The interface is Japanese. Detailed documentation is inside the ZIP: `README.md`, `README.ja.md`, `docs/ARCHITECTURE.md`, and `docs/VERIFICATION.md`.

Snipe-IT and ERPNext already support mature asset lifecycle workflows. This project focuses on a narrow single-operator creative equipment pool, an explicit local what-if allocation, and non-destructive replay recovery. It does not claim feature exclusivity, market validation, physical safety approval or production-ready multi-user security.

## Exact-package validation

The [workflow](.github/workflows/verify.yml) verifies the outer ZIP SHA-256, independently validates all manifest members, runs synthetic tampering rejection checks, safely extracts into a new directory, verifies the application's own manifest, runs backend/HTTP/oracle tests and JavaScript syntax checking, and runs real Playwright Chromium. No paid runner or artifact uploads are configured.

[MIT License](LICENSE).
