# GearTurnaround v1.0.0 · equipment loan operations desk

[Download v1.0.0](GearTurnaround-v1.0.0.zip) · [日本語](README.ja.md) · [MIT License](LICENSE)

A dependency-free local desk for a small creative equipment pool: reservations, checkout, late/damaged return, inspections, maintenance holds, explicit alternative allocation, audit, historical branching and backup restore. The bundled data are fictional.

## Download and launch

Download and extract the [complete distribution](GearTurnaround-v1.0.0.zip). Open the extracted **GearTurnaround** directory (not this repository root), then run using Python 3.11+:

```sh
python -m gear.server --db gear-turnaround.sqlite3 --port 8777
```

Open http://127.0.0.1:8777. No runtime installation, accounts, API keys or internet connection are required.

Alternatively verify and extract from a repository checkout:

```sh
python verify_bundle.py GearTurnaround-v1.0.0.zip SHA256SUMS --extract gear-extracted
cd gear-extracted/GearTurnaround
python -m gear.server --db gear-turnaround.sqlite3 --port 8777
```

Choose a new destination. The [SHA-256 sidecar](SHA256SUMS) and independent verifier check exact ZIP bytes and every internal manifest member. The checksums detect inconsistencies and do not establish cryptographic authenticity.

## Demonstration

Start with the synthetic overview; CAM-A is overdue and an afternoon reservation is affected. Preview the exact bounded alternative without changing the ledger. Explicitly commit the planned change, record damaged/normal return and inspection, then reassign and check out a now-ready item. Verify history, export backup and CSV, restore or branch non-destructively. Detailed bilingual guides, model assumptions, synthetic backup, and tests are inside the ZIP.

Snipe-IT and ERPNext already provide mature asset-lifecycle tools. GearTurnaround focuses on a narrower local single-operator creative pool and explicit time-window what-if allocation plus replay recovery. It does not claim physical equipment safety, commercial validation or production multi-user security.

## Verification

The exact corrected development ZIP SHA-256 `e3b1e0f9d1d20655cedfda5618494371224dcea0c0d2eb5ef7b97b3f3ef6cf5f` passed [CI run 52281803642](https://github.com/Masanori-Spec/gear-turnaround/actions/runs/52281803642): external/member manifest and three corruption rejection checks, 26 backend tests including 1,000 independently enumerated allocation comparisons, and 14 actual Chromium 151 desktop/mobile-width checks (external requests 0, page errors 0). No physical-device or manual screenshot inspection claims.

The v1.0.0 distribution preserves the tested application and test bytes exactly (including its embedded 0.1.0 development marker). Documentation and the verifier/workflow ZIP selection are updated. The exact v1.0.0 package's own [CI](.github/workflows/verify.yml) must run after publication; check Actions for its latest result. Standard Ubuntu runner, official Playwright Chromium, no artifacts or paid runners.

MIT.
