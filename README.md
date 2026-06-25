# KettleScore

<!-- updated for MBN double-blind recount + 3 new integrations — see #GH-882 / was blocked since like April trying to get the MBN spec docs from Renata -->

[![Build Status](https://ci.kettlescore.io/build/badge?ref=main)](https://ci.kettlescore.io)
[![Sanctioning Body Submission](https://api.kettlescore.io/v1/badges/sanctioning-status?org=MBN)](https://kettlescore.io/docs/submissions)
[![License: BSL-1.1](https://img.shields.io/badge/License-BSL--1.1-blue.svg)](LICENSE)
[![Integrations: 7](https://img.shields.io/badge/integrations-7-brightgreen)](https://kettlescore.io/docs/integrations)

**KettleScore** is a real-time competition scoring and results management platform for kettlebell sport federations, meet directors, and sanctioning bodies. Handles multi-discipline events, live leaderboard sync, and now — finally — MBN double-blind recounts.

---

## What's New (v2.6.x)

### MBN Double-Blind Recount Support

Long overdue. MBN requires a double-blind recount protocol where two independent judges submit rep counts without seeing each other's totals; KettleScore now natively handles the adjudication workflow including variance thresholds, automatic escalation, and the final arbitrator override path.

Configure in `kettle.config.toml`:

```toml
[scoring.recount]
protocol = "mbn_double_blind"
variance_threshold = 2          # reps — escalates above this
auto_escalate = true
arbitrator_timeout_seconds = 120
```

If both judge counts fall within `variance_threshold`, the lower count is accepted (per MBN rulebook §7.4.2). Outside threshold → escalation. See docs/mbn-recount.md for the full flow. Renata, if you're reading this, yes I finally read the whole spec doc.

### Protest Escalation Webhook

New endpoint for protest events. When a protest is filed and escalated past the head judge, KettleScore fires a `POST` to your configured webhook.

```
POST /api/v2/webhooks/protest-escalation
```

Payload shape:

```json
{
  "event": "protest.escalated",
  "competition_id": "string",
  "athlete_id": "string",
  "lift": "string",
  "original_count": 0,
  "disputed_count": 0,
  "status": "pending_arbitration | resolved | overturned",
  "escalated_at": "ISO8601",
  "meta": {}
}
```

Register your endpoint in the admin panel under **Settings → Webhooks → Protest Events**. Auth is HMAC-SHA256 on the raw body, secret configured per-org. Don't skip verifying the signature, I will not be held responsible if you don't.

---

## Integrations

We're at **7 integrations** now (was 4 — added GSHA export, FitOps live sync, and the Vega timing gate adapter in this cycle):

| Integration | Type | Status |
|---|---|---|
| MBN Results Portal | Sanctioning body push | ✅ stable |
| IGSF Online | Sanctioning body push | ✅ stable |
| Vega Timing Gates | Hardware / lift detection | ✅ stable (new) |
| FitOps | Athlete mgmt sync | ✅ stable (new) |
| GSHA Export | Results archive | ✅ stable (new) |
| Scoreboard.live | Live leaderboard embed | ✅ stable |
| Stripe | Registration payments | ⚠️ beta |

<!-- TODO: добавить webhooks в таблицу когда они вылезут из беты, спросить Пита -->

Full integration docs at [kettlescore.io/docs/integrations](https://kettlescore.io/docs/integrations).

---

## Quick Start

```bash
npm install -g kettle-score-cli
kettle init my-meet
cd my-meet
kettle serve
```

Runs on `localhost:4040` by default. First run walks you through org setup and sanctioning body config.

---

## Requirements

- Node.js >= 18
- PostgreSQL >= 14
- Redis (for live leaderboard pub/sub — don't skip this, the leaderboard will just silently not update and you'll spend 2 hours wondering why)

---

## Configuration

Copy `.env.example` to `.env`. Minimum required vars:

```
DATABASE_URL=
REDIS_URL=
KETTLE_ORG_SECRET=
MBN_API_KEY=          # get from Renata or the MBN portal
WEBHOOK_SIGNING_KEY=
```

---

## Sanctioning Body Submission Badge

The badge at the top of this README reflects live submission status for the configured org. To use it in your own deployment:

```markdown
![Sanctioning Body Submission](https://api.kettlescore.io/v1/badges/sanctioning-status?org=YOUR_ORG_ID)
```

Badge states: `submitted`, `pending`, `action_required`, `accepted`, `rejected`. Updates within ~30s of a status change from the sanctioning body API.

---

## Docs

- [MBN Double-Blind Recount Protocol](docs/mbn-recount.md)
- [Protest Escalation Flow](docs/protests.md)
- [Webhook Reference](docs/webhooks.md)
- [Integrations](docs/integrations.md)

---

## License

BSL-1.1. Production use requires a license. Contact us. Don't email the dev alias directly, it goes to my personal inbox and I have 4,000 unread messages in there.