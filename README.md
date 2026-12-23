# AI Industry Map

Datasets and visualizations for building an intuition of how the AI industry is set up: who builds what, who buys it, and where it is actually deployed.

Each slice of the map lives in its own folder, with its own data and a README covering what the data is, how it was collected, and what to collect next.

## Slices

| Folder | What it covers | Status |
| --- | --- | --- |
| [`healthcare-ai-adoption/`](healthcare-ai-adoption/) | AI deployments across U.S. payers and providers, by use case: member virtual assistants, ambient scribes, prior authorization and more. Includes a BCBS plan sweep. | v1, collected 2026-12-08, corrected 2026-12-23: 64 adoption records, 12 use cases, 32 BCBS plans |

## Conventions

- **Public sources only.** Every row cites a public URL.
- **Record null results.** Coverage files list what was searched and found nothing, so "not found" stays distinct from "not looked for."
- **CSV in `data/`**, one folder per slice, with a README that defines every column.
- **One commit per collection pass**, with the collection date in the message, so git history doubles as the change log.
