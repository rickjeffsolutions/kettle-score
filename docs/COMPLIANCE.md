<!-- КеттлСкор — Документация по соответствию требованиям -->
<!-- अंतिम अद्यतन: 2026-06-18 — रात के 2 बजे इसे मत छुओ -->
<!-- TODO: Priya said to double-check MBN section 7.3 before next comp season, ticket #KS-441 -->
<!-- вернись к этому после разговора с Dmitri о схеме апелляций, он обещал ещё в марте -->

# KettleScore Compliance Reference

> **حالة المستند:** قيد المراجعة — لم يتم الاعتماد الرسمي بعد
> Last touched: see git blame. Do not email me asking why section 4 is incomplete.

---

## Раздел 1 — Sanctioning Authorities / प्राधिकरण निकाय

KettleScore is designed to operate under the rulebooks of the following sanctioning bodies:

- **KCBS** — Kansas City Barbecue Society (rulebook rev. 2024-Q4)
- **MBN** — Memphis BBQ Network (bylaws v11.2, amended Jan 2025)

<!-- القسم التالي كتبته من الذاكرة، يجب التحقق منه مع النظام الأساسي الرسمي -->
<!-- seriously need to cross-check this with the actual KCBS 2025 update, Reza has the PDF -->

Both bodies require that any digital scoring platform demonstrate:

1. Judge anonymization at point of entry
2. Immutable score records (append-only audit trail — see §4)
3. Support for paper-based fallback (عمليات الطوارئ — §6)
4. Chain-of-custody logging for blind boxes (अंध बॉक्स — see §5)

Competitions operating under KCBS rules where the team count exceeds 40 **must** use a platform certified at Tier 2 or above. MBN events have no hard digital-platform requirement but recommend Tier 1 minimum.

<!-- я так и не понял зачем им этот tier вообще нужен для малых событий, но окей -->

---

## Раздел 2 — Judge Certification Tiers / न्यायाधीश प्रमाणीकरण स्तर

### درجات اعتماد الحكام

KettleScore tracks judge certification in the `judge_profiles` table. The `प्रमाणीकरण_स्तर` field accepts the following values:

| Tier | Label | Description |
|------|-------|-------------|
| 0 | Trainee / प्रशिक्षु | Shadow scoring only, not counted in final tabulation |
| 1 | Certified Table Captain Candidate | Eligible to score, not eligible to captain |
| 2 | Certified Table Captain | Full scoring + table captain privileges |
| 3 | Master Judge / मास्टर जज | Cross-table calibration, protest panel eligible |
| 4 | CBJ Rep / مندوب رسمي | Sanctioning body liaison, override authority |

<!-- ВАЖНО: уровень 4 нельзя назначать из UI — только через миграцию БД вручную -->
<!-- this is intentional, see issue #KS-102. Fatima approved this restriction 2025-02-14 -->

Tier assignment is **read-only** from the competition dashboard. Promotions must be submitted via the official KCBS portal and synced through the `/api/v2/judge_sync` endpoint before event start.

KettleScore does **not** validate tier authenticity — it trusts the upstream record. This is a known gap. #KS-388 is open on this, been open since November.

---

## Раздел 3 — KCBS и MBN: Различия правил / नियमों में अंतर

<!-- هذا القسم مهم جداً — الفروق الجوهرية بين المنظمتين -->

There are several rule divergences between KCBS and MBN that KettleScore must handle differently depending on the active `sanctioning_mode` flag:

### 3.1 — Scoring Scale

- **KCBS**: 6-point scale per category (Appearance, Taste, Tenderness) — scores of 9, 8, 7, 6, 5, or 2 only
- **MBN**: Continuous 10-point scale per subcategory (Appearance, Aroma, Taste, Texture) — decimals allowed to one place

<!-- я всё ещё не понимаю почему KCBS выбрала именно это подмножество чисел -->
<!-- यह पागलपन है लेकिन यही नियम है, हम कुछ नहीं कर सकते -->

When `sanctioning_mode = 'KCBS'`, the scoring UI constrains input to the valid set `{9, 8, 7, 6, 5, 2}`. Any other value submitted via API will be rejected with `HTTP 422 / خطأ في التحقق`.

### 3.2 — Category Structure

| Category | KCBS | MBN |
|----------|------|-----|
| Chicken | ✓ | ✓ |
| Ribs | ✓ | ✓ (Baby Back separate from Spare) |
| Pork | ✓ | ✓ |
| Brisket | ✓ | ✗ |
| Whole Hog | ✗ | ✓ |
| Dessert | ✗ | optional |

<!-- MBN Whole Hog is a whole separate beast (literally), talk to Priya about the scoring weight, #KS-441 -->

### 3.3 — Discard Logic / छूट नियम

- **KCBS**: High and low scores from a 6-judge table are discarded automatically
- **MBN**: No standard discard; Rep may authorize a manual throw-out if a judge is flagged

KettleScore implements KCBS discard automatically. MBN manual throw-out requires explicit `rep_override` action logged to the audit trail (§4.3).

---

## Раздел 4 — Audit Trail Schema / ऑडिट ट्रेल स्कीमा

<!-- المخطط الكامل للتدقيق — لا تحذف هذا القسم أبداً -->
<!-- Dmitri хочет добавить сюда поле для цифровой подписи — TODO: обсудить на следующей неделе -->

Every score entry, modification, or deletion generates an immutable event record. The schema for `audit_events`:

```
audit_events
├── id              UUID (primary key)
├── घटना_प्रकार      VARCHAR — see §4.1
├── judge_id        UUID → judge_profiles.id
├── entry_id        UUID → score_entries.id (nullable for system events)
├── timestamp_utc   TIMESTAMPTZ — always UTC, do not localize
├── payload_before  JSONB (nullable)
├── payload_after   JSONB
├── نوع_التشغيل     VARCHAR — 'UI' | 'API' | 'MIGRATION' | 'OVERRIDE'
├── ip_address      INET
├── session_token   VARCHAR (hashed, not plaintext — see KS-209)
└── rep_id          UUID → judge_profiles.id (nullable, for overrides)
```

### 4.1 — Event Types / घटना के प्रकार

| `घटना_प्रकार` value | Meaning |
|---------------------|---------|
| `SCORE_SUBMIT` | Initial score submission |
| `SCORE_LOCK` | Table captain locks the table's scores |
| `OVERRIDE_DISCARD` | Rep manually discards a score |
| `PROTEST_OPEN` | Protest filed — triggers hold on affected entries |
| `PROTEST_RESOLVE` | Protest adjudicated (see §5) |
| `JUDGE_REPLACE` | Mid-event judge substitution |
| `SYNC_KCBS` | Score data pushed to KCBS upstream |
| `SESSION_REVOKE` | Judge session manually terminated |

<!-- добавить EVENT_TYPE для пересчёта — Reza просил ещё в апреле, всё ещё не сделано -->
<!-- यह सूची अधूरी है, मुझे पता है -->

### 4.2 — Immutability Guarantee

Audit rows are **insert-only**. There is no `UPDATE` or `DELETE` path in the application layer. The database role `ks_app` does not hold `UPDATE` or `DELETE` grants on `audit_events`.

If you need to correct an audit record: don't. File a competition incident report manually.

### 4.3 — Rep Override Logging

<!-- هذا القسم مهم للغاية من الناحية القانونية — يجب أن يوافق عليه Reza قبل النشر -->

Any `rep_override` action must capture:

1. `rep_id` (must be Tier 4 judge)
2. Textual justification (min 20 chars — yes this is enforced, yes I know it's annoying)
3. Sanctioning body acknowledgment checkbox state logged in `payload_after.ack`

Override records are flagged for export in end-of-event reports sent to KCBS/MBN coordinators. This is non-negotiable per KCBS rulebook §18.4.

---

## Раздел 5 — Protest Adjudication / विरोध निर्णय

<!-- احتجاجات: العملية الأكثر تعقيداً في النظام بأكمله -->
<!-- и самая сломанная, если честно — #KS-317 открыт с 15 марта, добро пожаловать в ад -->

### 5.1 — Filing a Protest

Protests may be filed by a team representative via the physical Protest Form (paper) **or** digitally through the KettleScore Rep dashboard. Paper protests must be transcribed by a Rep within 15 minutes of receipt.

Filing triggers:
- `PROTEST_OPEN` audit event
- Status hold on all affected entry_ids
- Notification push to Rep dashboard (real-time via websocket)
- Automatic timestamp of protest receipt vs. score lock time (required for KCBS §21 compliance)

### 5.2 — Adjudication Panel / निर्णय पैनल

<!-- लोग इसे गलत तरीके से करते रहते हैं, इसलिए मैंने इसे लिख दिया -->

KCBS protests require a panel of:
- 1× Tier 4 CBJ Rep (mandatory)
- 2× Tier 3 Master Judges (from outside the affected table)
- Table captain of the affected table (advisory, non-voting)

MBN protest panels: at least 2 officials, no explicit tier requirement. Honestly the MBN docs are vague here, #KS-441 again.

Panel decisions are logged via `PROTEST_RESOLVE` event with `payload_after.decision` containing:

```json
{
  "outcome": "UPHELD | DENIED | PARTIAL",
  "affected_entries": ["uuid", "..."],
  "action_taken": "RESCORE | DISCARD | NO_ACTION",
  "vote_tally": "2-1 | unanimous | ...",
  "notes": "free text"
}
```

<!-- заметка для себя: нужно добавить валидацию на `vote_tally` формат — сейчас это свободная строка и Priya уже один раз написала туда "everyone agreed I think" -->

---

## Раздел 6 — Blind Box Chain of Custody / अंध बॉक्स श्रृंखला अभिरक्षा

<!-- سلسلة الحفظ لصناديق التسليم المجهولة — مطلوبة من KCBS -->

### 6.1 — Overview

Blind box assignments map a team to a randomly assigned box number, breaking the link between team identity and submitted samples. KettleScore manages this via the `box_assignments` table.

<!-- рандомизация сидирована от timestamp события + team_count, НЕ от Math.random() -->
<!-- यह महत्वपूर्ण है — Math.random() पर भरोसा मत करो, KS-189 देखो -->

### 6.2 — Assignment Schema

```
box_assignments
├── id            UUID
├── event_id      UUID → events.id
├── team_id       UUID → teams.id
├── رقم_الصندوق   SMALLINT — the blind box number shown to judges
├── category      VARCHAR → matches event categories
├── assigned_at   TIMESTAMPTZ
├── असाइन_किया_था UUID → judge_profiles.id (the Rep who ran assignment)
└── sealed        BOOLEAN — if true, no further reassignment possible
```

Once `sealed = true`, the assignment cannot be changed except via a `rep_override` (§4.3) with justification. Re-sealing after an override generates a `PROTEST_OPEN` event automatically if scores have already been submitted.

<!-- это было ошибочным решением архитектуры но уже поздно менять — KS-312 -->

### 6.3 — Reveal / रहस्योद्घाटन

Box-to-team reveal happens only after all scores are locked. The reveal endpoint:

- Requires Tier 4 auth token
- Accepts an `event_id`
- Returns the mapping **one time** (not cached, not stored in response logs)
- Generates a `SYNC_KCBS` or `SYNC_MBN` audit event depending on `sanctioning_mode`

<!-- المبادئ التوجيهية لـ KCBS تقول إن الكشف يجب أن يتم بحضور ممثل الفريق -->
<!-- in practice nobody does this but I logged it here for CYA purposes, 2026-06-18 -->

---

## Раздел 7 — Fallback & Emergency Operations / आपातकालीन संचालन

<!-- قسم الطوارئ — يأمل الجميع ألا يحتاجوه أبداً -->

KettleScore supports a **paper fallback mode** (`mode = 'PAPER_SHADOW'`) where the app continues logging but scores are officially taken from paper sheets. In this mode:

- All score submission endpoints return `202 Accepted` but entries are flagged `shadow = true`
- Shadow entries are not included in live leaderboard calculations
- After event, a Rep can bulk-import from paper and toggle `shadow = false` on verified entries

This mode exists because we lost connectivity at the Tulsa event in October and Reza nearly had a breakdown. Never again.

<!-- TODO: document the manual paper import CSV format here — blocked since #KS-399, someone talk to Dmitri -->

---

## Раздел 8 — Known Gaps / ज्ञात कमियाँ / الفجوات المعروفة

<!-- я знаю что это здесь выглядит ужасно но лучше честность чем вранье в доке -->

1. **Tier 4 upstream validation** (#KS-388) — we trust the sync, we don't verify. Bad but fixing it requires KCBS API access we don't have yet.

2. **MBN Whole Hog scoring weights** (#KS-441) — placeholder values in prod. Priya is getting the official breakdown from MBN directly. ETA unknown.

3. **Protest panel quorum enforcement** (#KS-317) — the system logs who's on the panel but does not enforce minimum panel composition at submission time. Honor system for now.

4. **Audit export format for MBN** — KCBS export is solid. MBN wants a different column layout and I have not had time. The export button for MBN events shows a warning banner, that's intentional.

<!-- यह सूची और लंबी है लेकिन मैं अभी सो जाना चाहता हूँ -->
<!-- وسيتم تحديث هذا القسم قبل موسم المنافسة القادم، نأمل في ذلك -->

---

*अंतिम अद्यतन / последнее обновление / آخر تحديث: 2026-06-18*

*— kettle-score/docs/COMPLIANCE.md — не удалять, не переименовывать*