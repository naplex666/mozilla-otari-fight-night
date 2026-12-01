# Submission — lookup-cleaner (Mozilla Otari Fight Night)

Team: **lookup-cleaner** — one model (`qwen2.5:3b`, 1.93 GB), clean batch 3 + strict check batch 3, retry 1. Repo: https://github.com/naplex666/mozilla-otari-fight-night

## 1. Fight card

Two full fights at the judged setting (`PRESET=medium ROWS=50`), two different seeds. The delta holds on both.

| Seed | Net repair (ours vs stock) | Delta |
|---|---|---|
| 20261120 | 64.8% vs 62.5% | **+2.3** |
| 20261121 | 73.9% vs 55.7% | **+18.2** |

Both cards: local 100%, stock sha256 `13571dac3037`, model digest `357c53fb659c` (official), answer-key check clean.

### Seed 20261120

# Fight card: Otari Fight Night

**lookup-cleaner** beat the stock team by **+2.3 points**: net repair 64.8% vs 62.5% on 50 rows (63 messy, 88 problems), preset `medium`. Generated 2026-11-29T13:20:56+00:00.

Net repair = (dirty cells fixed - clean cells broken) / dirty cells. An untouched file scores 0. Removing duplicates and junk earns nothing (the referee can do that); keeping them costs.

## Machine

- OS: Linux 7.0.0-1020-azure (x86_64)
- CPU: AMD EPYC 9V45 96-Core Processor
- RAM: 16 GB
- GPU: none detected
- Ollama 0.40.19, Otari 0.54.0 at http://localhost:8000

## Stock vs your team

| | stock | yours |
|---|---|---|
| Team file | `teams/stock.yml` | `team.yml` |
| Models | `qwen2.5:3b` | `qwen2.5:3b` |
| Net repair | 62.5% | **64.8%** (+2.3) |
| Problems fixed | 60 / 88 | 68 / 88 |
| Clean cells broken | 5 | 11 |
| Cells exactly right (reference) | 87.1% | 86.7% |
| Duplicates kept | 0 | 1 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 1 | 1 |
| Rows a model lost or garbled (kept as-is) | 13 | 14 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 33 | 19 |
| Request seconds (including failures) | 535.7 | 547.5 |
| Requests | 14 | 41 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 32.4 | 33.6 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 83.3%, vendor 61.9%, amount 88.9%, category 42.1%, note 50.0%

Repair rate per column, yours: date 79.2%, vendor 57.1%, amount 88.9%, category 89.5%, note 66.7%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 14 | 41 |
| Errors | 0 | 0 |
| Prompt tokens | 19842 | 76525 |
| Completion tokens | 6739 | 6784 |
| Avg gateway latency (ms) | 38254 | 13343 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| clean | qwen2.5:3b | 21 | 63 | 285.7 | 10 | 0 |
| check | qwen2.5:3b | 20 | 56 | 261.8 | 4 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| clean | 36528 | 3692 | 48.3% | 52.2% | ollama: 21 |
| check | 39997 | 3092 | 51.7% | 47.8% | ollama: 20 |

Most request time: **clean** (52.2%). Most tokens: **check** (51.7%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `e1b3bb5`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://host.docker.internal:11434`
- Prompt bytes: stock 1746, yours 5203
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=team.yml SEED=20261120 PRESET=medium ROWS=50 make fight`. Messy file sha256 `f244b6558da5`. Team file sha256 `5d317c786646`, stock `13571dac3037`.

### Seed 20261121

# Fight card: Otari Fight Night

**lookup-cleaner** beat the stock team by **+18.2 points**: net repair 73.9% vs 55.7% on 50 rows (57 messy, 88 problems), preset `medium`. Generated 2026-11-29T13:27:14+00:00.

Net repair = (dirty cells fixed - clean cells broken) / dirty cells. An untouched file scores 0. Removing duplicates and junk earns nothing (the referee can do that); keeping them costs.

## Machine

- OS: Linux 7.0.0-1020-azure (x86_64)
- CPU: AMD EPYC 9V74 80-Core Processor
- RAM: 16 GB
- GPU: none detected
- Ollama 0.40.19, Otari 0.54.0 at http://localhost:8000

## Stock vs your team

| | stock | yours |
|---|---|---|
| Team file | `teams/stock.yml` | `team.yml` |
| Models | `qwen2.5:3b` | `qwen2.5:3b` |
| Net repair | 55.7% | **73.9%** (+18.2) |
| Problems fixed | 50 / 88 | 70 / 88 |
| Clean cells broken | 1 | 5 |
| Cells exactly right (reference) | 84.4% | 90.8% |
| Duplicates kept | 0 | 0 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 0 | 0 |
| Rows a model lost or garbled (kept as-is) | 3 | 5 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 56 | 35 |
| Request seconds (including failures) | 685.3 | 732.8 |
| Requests | 12 | 37 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 28.9 | 38.3 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 70.8%, vendor 25.0%, amount 93.3%, category 40.7%, note 66.7%

Repair rate per column, yours: date 87.5%, vendor 81.2%, amount 93.3%, category 66.7%, note 66.7%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 37 |
| Errors | 0 | 0 |
| Prompt tokens | 17342 | 69245 |
| Completion tokens | 6859 | 6605 |
| Avg gateway latency (ms) | 57092 | 19749 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| clean | qwen2.5:3b | 19 | 57 | 365.1 | 1 | 0 |
| check | qwen2.5:3b | 18 | 50 | 367.7 | 4 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| clean | 33117 | 3476 | 48.2% | 49.8% | ollama: 19 |
| check | 36128 | 3129 | 51.8% | 50.2% | ollama: 18 |

Most request time: **check** (50.2%). Most tokens: **check** (51.8%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `e1b3bb5`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://host.docker.internal:11434`
- Prompt bytes: stock 1746, yours 5203
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=team.yml SEED=20261121 PRESET=medium ROWS=50 make fight`. Messy file sha256 `202b2fe53410`. Team file sha256 `5d317c786646`, stock `13571dac3037`.

## 2. Team

`team.yml` plus `prompts/clean-lookup.md` and `prompts/check-strict.md` are in this repo; the team sha256 on both cards (`5d317c786646`) matches them.

Why split this way: a 3B model cannot reliably *decide* what is dirty — an earlier triage-and-route attempt lost because the model tagged dirty rows "ok" and they skipped cleaning entirely. So the clean stage does not triage at all: it repairs every row against a lookup table baked into the prompt (the 32 vendors and their deterministic vendor→category mapping, category synonyms, date formats, amount formats, the fixed note vocabulary). Knowledge moves from the model's weights into the prompt, where it is exact. The check stage then re-reads only flagged rows with a strict checker and one retry — that is the stage that made the difference, because it catches clean cells the first pass broke (category was our weakest column in the stock team at 31–42%; ours reached 89.5% on seed 1 and 66.7% on seed 2).

One model, no voting, no second model: 1.93 GB keeps net repair per GB high (33.6 and 38.3 vs stock's 32.4 and 28.9). A double-pass variant (`team-b.yml`, clean twice, batch 5) was tested on the same seed at ROWS=20 and scored +8.3 vs this team's +13.9, so it was dropped — the second pass re-broke cells for more requests and more seconds.

## 3. Feedback (the friction log)

**Where did setup or the fight slow you down or break?**

Two things. First, the Ollama installer starts its own systemd Ollama listening on 127.0.0.1, while the Otari container reaches Ollama via `host.docker.internal` — so the first two fights died in under 2 minutes with "Failed to connect to Ollama" even though Ollama was running and the model was pulled. Fix: `systemctl stop ollama`, then serve with `OLLAMA_HOST=0.0.0.0`. It is a race: one run passed by luck because our own `ollama serve` grabbed the port first. Second, the fight needs a 16 GB machine and my dev machine only has 6 GB, so every fight ran on a GitHub Actions runner (CPU-only, ~15–25 min for ROWS=50) instead of locally.

**What did you look for in Otari (dashboard, logs, config) and not find?**

A per-row diff: the card gives totals (cells broken, rows lost), but to learn *which* cells a stage broke I had to download `team.clean.csv` and diff it against `messy.csv` by hand. Also live progress — which stage and row is running right now — the log only shows request counts after the fact, so a 25-minute CPU fight is a black box until the card appears.

**Would you put Otari in front of your own local models after this? Why or why not?**

Yes, for local batch repair jobs with small models. The gateway plus referee plus fight card makes "did my prompt actually help" an honest, repeatable number instead of vibes — the delta held across two seeds, which is what convinced me. I would not use it yet where I need to debug a bad run quickly, because of the missing per-row diff above.

## 4. Video

Screen recording (max 3 minutes, with voice) showing `make fight` running, the fight card, and what changed in `team.yml` and why — recorded by the team member, link to be added here before the deadline.
