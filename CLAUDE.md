# Power Tracker

NOPZ-regulated project: a real-time web app tracking the 10 most powerful people.

## Stack

- FastAPI backend with SSE streaming
- Vanilla HTML/JS frontend
- In-memory data store with thread-safe access

## Conventions

- All regulation files use `.nopz.py` extension
- Regulations import from `nopz.regulations`
- Generated app output goes to a `runs/` or `output/` directory (gitignored)
- Run `nopz *.nopz.py --validate-only` to check regulations without making changes
