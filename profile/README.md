# Tapestry

A text-adventure / dungeon-crawler engine. The org is named **TowerCrawlerAI**; the product is
**Tapestry**.

| Thread | Repo | What it is |
|---|---|---|
| **Wyrd** | `wyrd` | The engine — C11 + C++17 + embedded Luau; JSONL-in/JSONL-out. The centerpiece. |
| **Clotho** | `clotho` | Lowers FML markdown → Luau LFR. |
| **Loom** | `loom` | The host — Python websocket server wrapping Wyrd. |
| **Shuttle** | `shuttle` | The web play client (Svelte + Vite). |
| **Warp** | `warp` | Cross-instance orchestrator (Tavern hub + per-party instances). |
| **Skein** | — | The JSONL event stream (Wyrd's contract). |

`stdlib`, `sample-dungeon`, and `static-assets` hold content; `wiki` holds the design docs.

## Working here

See **[CONTRIBUTING](CONTRIBUTING.md)** for the work queue and the agent contract. New work starts as
an **`agent-task`** issue using the **Agent task** form.
