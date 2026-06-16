# BUILD_SB_NR — CRM Lifecycle Strategy & Tactical Plan

**End-to-end lifecycle for Sales & Marketing through CRM**

| | |
|---|---|
| **Owner** | Snobbi Coffee (BUILD_SB_NR initiative) |
| **Status** | Draft v1.0 |
| **Last updated** | 2026-06-16 |
| **Stack assumed** | CRM (HubSpot-class) · Mailchimp (email/automation) · Google Drive (docs/asset store) |

> **Working assumptions** (confirm before build):
> - Business model is **hybrid**: DTC / retail (B2C, high volume, low touch) **+** wholesale / B2B accounts (cafés, offices, resellers — lower volume, higher value, sales-assisted).
> - Primary marketing automation runs through **Mailchimp**; CRM is the system of record for contacts, deals, and lifecycle stage.
> - Team is small — automation must carry most of the lifecycle; humans focus on B2B deals and VIP retention.
> - Adjust segment definitions, thresholds, and SLAs once real volume data exists (first review at +30 days).

---

## 1. Objectives & Guiding Principles

### 1.1 Business objectives
1. **Single source of truth** — every contact, order, and conversation visible in one CRM record.
2. **No lead left behind** — automated capture, scoring, and routing from first touch to first purchase.
3. **Grow revenue per customer** — increase repeat-purchase rate and average order value through lifecycle marketing.
4. **Scale wholesale** — a repeatable B2B pipeline from inquiry to signed account to reorder.
5. **Measurable funnel** — every stage has a conversion metric and an owner.

### 1.2 Guiding principles
- **Lifecycle stage is the spine.** Every contact has exactly one lifecycle stage at all times; it only moves forward (with explicit win-back as the exception).
- **Marketing owns demand & nurture; Sales owns deals.** Clear handoff with an SLA, not a vague hand-wave.
- **Automate the predictable, humanize the valuable.** B2C lifecycle = mostly automated. B2B + VIP = human-led.
- **Data quality is a feature.** Required fields, validation, dedupe, and consent enforced at entry.
- **One channel = one job.** Email nurtures, SMS reminds (optional later), CRM tasks prompt the team.

---

## 2. The End-to-End Lifecycle Model

A unified funnel spanning marketing and sales. Each contact carries a **Lifecycle Stage** (where they are) independent of **Deal Stage** (for B2B opportunities) and **Lead Score** (how hot).

```
 MARKETING OWNED                          SALES OWNED              SHARED / RETENTION
┌───────────┬───────────┬───────────┐  ┌───────────┬──────────┐  ┌───────────┬───────────┬──────────┐
│  Subscri- │   Lead    │    MQL    │  │   SQL /   │   Cust-  │  │  Onboard  │  Loyal /  │ Advocate │
│   ber     │  (raw)    │ (qualif.) │→ │   Oppty   │   omer   │→ │           │  Repeat   │          │
└───────────┴───────────┴───────────┘  └───────────┴──────────┘  └───────────┴───────────┴──────────┘
                                                                         ↑
                                                                   ┌──────────┐
                                                                   │ At-risk /│
                                                                   │ Win-back │
                                                                   └──────────┘
```

### 2.1 Stage definitions, entry triggers, and owner

| # | Lifecycle stage | Definition (entry criteria) | Owner | Primary goal |
|---|---|---|---|---|
| 1 | **Subscriber** | Opted into email/marketing but no clear buying intent (newsletter, content download, event). | Marketing | Build profile, earn permission, warm up. |
| 2 | **Lead** | Identifiable contact who took a low-intent action (account created, abandoned cart, sample request). | Marketing | Capture intent signal, begin nurture. |
| 3 | **MQL** (Marketing Qualified Lead) | Lead crosses score threshold **or** hits a high-intent trigger (wholesale form, repeated product views, pricing page). | Marketing → routes to Sales for B2B | Qualify & route. |
| 4 | **SQL / Opportunity** | Sales accepts the lead (B2B) — real need, budget, decision path. A **Deal** is created. | Sales | Move deal through pipeline to close. |
| 5 | **Customer** | First successful purchase (DTC order **or** signed wholesale account). | Sales (B2B) / Automation (B2C) | Convert + trigger onboarding. |
| 6 | **Onboarding** | 0–30 days post first purchase. | Marketing automation + Sales (B2B) | Drive product success & 2nd purchase. |
| 7 | **Loyal / Repeat** | ≥2 purchases or active subscription / standing wholesale order. | Marketing + Account mgmt | Grow frequency & AOV. |
| 8 | **Advocate** | High satisfaction (NPS promoter, referral, review, UGC). | Marketing | Activate referrals & social proof. |
| 9 | **At-risk / Win-back** | No purchase/engagement past expected reorder window. | Marketing automation | Re-engage or sunset. |

### 2.2 Marketing → Sales handoff (the critical seam)
- **Trigger:** Contact becomes **MQL** with a B2B signal (wholesale inquiry, business email domain, volume intent).
- **SLA:** Sales accepts or rejects within **24 business hours**. Accept → SQL + Deal created. Reject → back to nurture with reason logged.
- **Round-trip:** Rejected/lost deals are **recycled** to marketing nurture, never deleted.

---

## 3. CRM Architecture & Data Model

### 3.1 Core objects
- **Contact** — the person. Carries lifecycle stage, lead score, consent, source.
- **Company / Account** — for B2B (café, office, reseller). Contacts associate to a company.
- **Deal** — a B2B sales opportunity, moves through the **sales pipeline**.
- **Order / Purchase** — synced from store (Shopify/Square/etc.) — feeds lifecycle & retention logic.
- **Activity** — emails, calls, meetings, notes, tasks (timeline).

### 3.2 Required contact properties (data model)
| Field | Type | Purpose / used by |
|---|---|---|
| Lifecycle stage | Enum (the 9 above) | Spine of all automation & reporting |
| Lead score | Number | MQL threshold, prioritization |
| Lead source / first touch | Enum | Attribution |
| Contact type | Enum: DTC / Wholesale / Both | Routing & segmentation |
| Consent — email | Bool + timestamp | Compliance (GDPR/CAN-SPAM/CASL) |
| Consent — SMS (future) | Bool + timestamp | Compliance |
| Last purchase date | Date (synced) | Retention & win-back timing |
| Total orders / Lifetime value | Number (synced) | Loyalty tiering, VIP flag |
| Preferred products / roast | Enum/multi | Personalization |
| Mailchimp tags ↔ sync | Sync field | Channel orchestration |

### 3.3 B2B sales pipeline (Deal stages)
| Deal stage | Exit criteria | Default forecast % |
|---|---|---|
| 1. New inquiry | Logged, contact reachable | 10% |
| 2. Qualified | Need + volume + decision path confirmed | 25% |
| 3. Samples sent | Samples shipped, follow-up booked | 40% |
| 4. Proposal / pricing | Quote delivered | 60% |
| 5. Negotiation | Terms under discussion | 80% |
| 6. Closed–Won | Account signed, first PO | 100% |
| —. Closed–Lost | Reason logged → recycle to nurture | 0% |

### 3.4 Lead scoring model (starting point — tune monthly)
**Positive (intent):** wholesale form +30 · pricing page view +15 · abandoned cart +20 · email click +5 · repeat product view +10 · business email domain +15.
**Negative (decay):** no engagement 30 days −10 · email unsubscribe → exit nurture · role-based/free email for B2B −5.
**MQL threshold:** **50 points** (B2C self-serve buys regardless of score; threshold mainly gates B2B routing).

---

## 4. Channel & Tooling Architecture

```
        ┌──────────────────────────────────────────────┐
        │                    CRM                         │
        │  (system of record: contacts, deals, scoring,  │
        │     lifecycle stage, orders, activity)         │
        └───────▲───────────────▲──────────────▲────────┘
                │               │              │
        2-way sync         order sync     asset links
                │               │              │
        ┌───────┴──────┐  ┌─────┴─────┐  ┌─────┴───────┐
        │  Mailchimp   │  │  Store     │  │ Google Drive│
        │ (email +     │  │ (Shopify/  │  │ (proposals, │
        │  automations │  │  Square)   │  │  collateral,│
        │  + segments) │  │            │  │  playbooks) │
        └──────────────┘  └───────────┘  └─────────────┘
```

- **CRM ↔ Mailchimp:** two-way sync of contacts, lifecycle stage, tags, and consent. CRM lifecycle stage drives Mailchimp audience segments; Mailchimp engagement (opens/clicks) feeds lead score.
- **Store ↔ CRM:** orders create/update Customer stage, LTV, last-purchase date — the engine for onboarding, loyalty, and win-back timing.
- **Google Drive ↔ CRM:** central store for wholesale proposals, sample-kit sheets, brand assets, and the sales playbook; linked from deal records.

---

## 5. Lifecycle Programs (Marketing Automation)

Each program = a triggered Mailchimp journey + CRM stage update + (for B2B) a sales task.

| Program | Trigger | Flow (summary) | Exit / success |
|---|---|---|---|
| **Welcome / nurture** | New Subscriber or Lead | 3–5 emails: brand story → bestsellers → first-order offer → social proof | First purchase → Customer |
| **Abandoned cart** | Cart abandoned | T+1h reminder → T+24h value/UGC → T+48h incentive | Purchase or expire |
| **Wholesale inquiry** | Wholesale form (MQL) | Auto-ack + sales task (24h SLA) + sample-kit info | Sales accepts → SQL/Deal |
| **Onboarding** | First purchase | Brewing guide → "how's it going?" → 2nd-order nudge | 2nd purchase → Loyal |
| **Replenishment** | Days since last order ≈ consumption cycle | Timely reorder reminder + subscribe-and-save offer | Reorder |
| **Loyalty / VIP** | ≥2 orders or high LTV | Early access, perks, birthday, tier rewards | Advocate |
| **Review & referral** | 14 days post-delivery | Ask for review → referral offer | UGC / referral |
| **Win-back** | Past reorder window + inactive | "We miss you" → strong offer → sunset/suppress | Reactivate or suppress |

---

## 6. Segmentation Strategy

Built from CRM data, synced to Mailchimp audiences:
- **By lifecycle stage** (the 9 stages) — primary segmentation.
- **By contact type** — DTC vs Wholesale (different content, cadence, offers).
- **By value** — VIP (top LTV), regular, one-time.
- **By behavior** — engaged / lapsing / dormant (recency × frequency).
- **By preference** — roast/product affinity, region.
- **Suppression** — unsubscribed, hard-bounced, no-consent → never mailed.

---

## 7. Tactical Rollout Plan (90 Days)

### Phase 0 — Foundation (Weeks 1–2)
- [ ] Confirm assumptions, business model split (DTC vs B2B %), and CRM platform choice.
- [ ] Finalize lifecycle stage definitions & owners (Section 2).
- [ ] Define data model, required fields, and picklists (Section 3.2).
- [ ] Document consent & compliance rules (CAN-SPAM/GDPR/CASL).
- [ ] Set up Google Drive structure: `/Sales Playbook`, `/Wholesale Collateral`, `/Brand Assets`, `/Reports`.

### Phase 1 — CRM build & data (Weeks 3–4)
- [ ] Configure objects, properties, lifecycle stage, lead-score fields.
- [ ] Build B2B deal pipeline & stages with exit criteria.
- [ ] Import & dedupe existing contacts; backfill lifecycle stage & consent.
- [ ] Stand up reporting dashboards (Section 8) — even if empty.

### Phase 2 — Integrations (Weeks 4–6)
- [ ] Connect CRM ↔ Mailchimp (two-way sync, tag/segment mapping, consent sync).
- [ ] Connect Store ↔ CRM (order sync → Customer stage, LTV, last-purchase).
- [ ] Validate end-to-end: test contact flows capture → score → stage → segment.

### Phase 3 — Automations live (Weeks 6–9)
- [ ] Launch Welcome/nurture, Abandoned cart, Wholesale inquiry + sales SLA task.
- [ ] Launch Onboarding + Review/referral.
- [ ] Define & test marketing→sales handoff with the team.

### Phase 4 — Retention & optimize (Weeks 9–12)
- [ ] Launch Replenishment, Loyalty/VIP, Win-back.
- [ ] Set up A/B tests (subject lines, offers, send times).
- [ ] First funnel review: tune lead-score weights, MQL threshold, segment rules.
- [ ] Document runbook & train team; hand off to BAU.

---

## 8. KPIs & Dashboards

| Funnel area | Metric | Starting target* |
|---|---|---|
| Acquisition | New subscribers/leads per month; cost per lead | Trend ↑ |
| Activation | Subscriber → first purchase rate | 5–10% |
| B2B sales | MQL→SQL accept rate; SQL→Won rate; sales-cycle length; pipeline value | Establish baseline |
| Handoff health | MQL response within SLA (24h) | ≥95% |
| Retention | Repeat-purchase rate; 2nd-order rate within 30d | ↑ each quarter |
| Value | Average order value; customer LTV | ↑ |
| Engagement | Email open/click; deliverability; unsub rate | <0.5% unsub |
| Win-back | Reactivation rate from dormant | Establish baseline |
| Advocacy | NPS; reviews & referrals generated | Establish baseline |

\* *Targets are placeholders — set real baselines after 30 days of data, then commit to quarterly goals.*

**Dashboards:** (1) Executive funnel overview, (2) Marketing engagement & program performance, (3) Sales pipeline & forecast, (4) Retention & LTV cohort.

---

## 9. Roles & Responsibilities (RACI)

| Activity | Marketing | Sales | Ops/Admin | Leadership |
|---|---|---|---|---|
| Lifecycle stage definitions | A/R | C | C | I |
| Lead capture & nurture | A/R | I | C | I |
| Lead scoring model | A/R | C | C | I |
| MQL → SQL handoff | R | A | I | I |
| Deal management (B2B) | I | A/R | I | C |
| Onboarding & retention | A/R | C (B2B) | C | I |
| Data quality & dedupe | C | C | A/R | I |
| Reporting & reviews | R | R | C | A |

*(A=Accountable, R=Responsible, C=Consulted, I=Informed)*

---

## 10. Data Governance & Compliance
- **Consent at capture** — explicit opt-in, timestamped; no marketing to non-consented contacts.
- **One person = one record** — dedupe on email; merge rules documented.
- **Required fields enforced** at entry to keep segmentation reliable.
- **Suppression honored everywhere** — unsubscribes sync across CRM & Mailchimp instantly.
- **Compliance** — CAN-SPAM (US), plus GDPR/CASL readiness for EU/Canada contacts: right to access/erase, clear unsubscribe, sender identification.
- **Access control** — least-privilege CRM roles; PII access logged.

---

## 11. Risks & Mitigations
| Risk | Mitigation |
|---|---|
| Dirty/duplicate data undermines trust | Dedupe + validation + required fields from day one |
| Leads ignored after handoff | 24h SLA + automated sales tasks + escalation |
| Over-mailing → unsubscribes | Frequency caps, suppression, preference center |
| Small team can't keep up | Automation-first; humans only on B2B/VIP |
| Integration sync gaps | Phase 2 end-to-end validation + monitoring |
| Vanity metrics | Tie every stage to a conversion metric with an owner |

---

## 12. Immediate Next Steps (this week)
1. **Confirm assumptions** in the header box — especially DTC/B2B split and CRM platform.
2. **Approve the 9-stage lifecycle model** (Section 2) and the marketing→sales SLA.
3. **Lock the data model & required fields** so the CRM build can start.
4. **Set up the Google Drive folder structure** as the asset/playbook home.
5. **Schedule the +30-day funnel review** to replace placeholder targets with real baselines.

---

*This is a living document. Revisit lead-score weights, MQL threshold, segment definitions, and KPI targets at each 30-day review until the funnel stabilizes.*
