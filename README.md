# Logdex

Cloud workspace for **Logdex** — the coaching workflow product that brings planning, communication, and progress tracking into one place.

## What this repo is

This is the primary Git home for Logdex cloud-agent work (`michaelcreative/creative-hub`).

| Area | Purpose |
| --- | --- |
| `apps/web` | Static workspace home / demos |
| `docs` | Product notes, handoffs, and agent context |
| `.cursor` | Cloud Agent environment and project rules |

Related references (not in this repo):

- Design System workbench (local Mac): `~/Logdex-Design-System/`
- Marketing prototype: [`michaelcreative/logdex-v1`](https://github.com/michaelcreative/logdex-v1)
- Fitness docs: [`HKMark/logdex-fitness-docs`](https://github.com/HKMark/logdex-fitness-docs)

## Local preview

```bash
python3 -m http.server 8080 --directory apps/web
```

Open `http://localhost:8080`.

## Cloud Agents

Environment config lives in `.cursor/environment.json`. Start agents against this repository (or the saved environment named **logdex** once created in the Cloud Agents dashboard).

## Language

Product surfaces are bilingual (EN / 粵語·中文) where user-facing. Agent status updates for Michael should prefer Cantonese when that is the active preference.
