# AflaDesk — შიდა კომპლაიანს შენიშვნები
### FDA 21 CFR Part 11 + USDA FGIS Audit Requirements
_ბოლო განახლება: 2026-05-29 — nika, 02:17_

---

> **⚠ გაფრთხილება:** ეს დოკუმენტი არ არის საჯარო. არ გაგზავნო Slack-ში ჯგუფური არხებით.
> Fatima ითხოვდა რომ audit trail section გადაგვეწერა — ჯერ კიდევ არ მოვრჩენილვარ. TODO: დავასრულო ეს კვირამდე.

---

## 1. FDA 21 CFR Part 11 — ძირითადი მოთხოვნები

### 1.1 Electronic Records (§11.10)

სისტემამ უნდა უზრუნველყოს:

- **validation** — ყველა workflow validated უნდა იყოს გამოყენებამდე. ჩვენ ამჟამად გვაქვს partial coverage. CR-2291 ჯერ არ დახურულა.
- **audit trail** — timestamp + user ID + change description. დაინახე `audit_log` ცხრილი. *პრობლემა*: timestamp timezone handling — Dmitri-მ თქვა UTC გამოვიყენოთ ყველგან, მაგრამ legacy import path-ები local time-ს წერენ. JIRA-8827.
- **record retention** — 3 წელი minimum grain transaction records-ისთვის. ჩვენი current S3 lifecycle policy არის 2yr. **ეს პრობლემაა. გასწოროთ.**
- **access controls** — role-based. ჯერ implemented. user_roles migration-ს ელოდება review.

### 1.2 Electronic Signatures (§11.50 / §11.100)

ყველა aflatoxin test result confirmation-ს სჭირდება:
1. სახელი + გვარი (printed)
2. timestamp
3. signature meaning (e.g. "approved for shipment" vs "quarantined")

```
// TODO: signature_meaning field — ახლა enum-ს ველი არ ვლიდირებ server-side
// Kenji-მ გააგზავნა PR #441 ამის გამო, ჯერ არ გავხელ
```

**ნ.ბ.:** ერთი გამყიდველი ჰკითხა შეგვიძლია თუ არა PIN ვიყენოთ password-ის ნაცვლად. 21 CFR 11.200(a)(1) — დიახ, შეიძლება, მაგრამ additional identity verification-ს მოითხოვს. პასუხი ჯერ პენდინგია.

---

## 2. USDA FGIS — Audit Expectations

### 2.1 Grain Inspection Documentation

FGIS-ის ინსპექტორებს უნდა შეუძლიათ ნახონ:

| სფერო | მოთხოვნა | სტატუსი |
|---|---|---|
| Sample ID traceability | Lot → Sample → Lab Result chain | ✅ implemented |
| Inspector credentials | FGIS license # logged per test | ⚠ partial — license expiry check missing |
| Instrument calibration logs | Within-test-window valid calibration | ❌ არ გვაქვს ჯერ |
| Chain of custody | Who handled sample at each step | ⚠ gaps in transit handoff |

გასულ audit-ზე (Kansas City, მარტი 2025) inspector-მა კომენტარი გაუკეთა instrument calibration-ს. ვიცით. ეს Q2 roadmap-შია. თუ ვინმე კითხულობს — **ticket #509**.

### 2.2 Aflatoxin Threshold Enforcement

FDA: ≤20 ppb ადამიანის მოხმარებისთვის
USDA: ≤20 ppb interstate commerce (corn, peanuts)
Export markets: varies — EU-ს ≤4 ppb ზოგ product type-ში

```
// ეს hardcoded threshold-ები ახლა config table-შია
// მაგრამ EU_THRESHOLD-ი ჯერ კიდევ constants.py-შია hardcoded როგორც 4
// нужно исправить это до релиза — Dmitri-ს ვუთხარი, ელოდება devops approval
```

`threshold_engine.py`-ში `check_load_compliance()` — ყურადღება: function ახლა **early return**-ს აკეთებს თუ market_destination null-ია. ეს default-ად FDA threshold-ს იყენებს. ეს სწორი behavior არის? შეამოწმეთ Priya-სთან legal team-იდან.

---

## 3. System Validation Status (IQ/OQ/PQ)

ჩვენი validation approach ეყრდნობა GAMP 5 framework-ს (adapted for SaaS).

- **IQ (Installation Qualification):** ✅ complete — infra docs `/docs/infra/iq_checklist_2024.pdf`
- **OQ (Operational Qualification):** ⚠ in progress — test scripts 60% written. blocekd on staging env issue since March 14.
- **PQ (Performance Qualification):** ❌ not started — waiting on OQ

### Change Control

ყველა production deploy-ს სჭირდება:
- [ ] change request ticket (ConfluenceSpace: AFLA/CR)
- [ ] impact assessment (ვინ ხელს აწერს? Nika ან Tomasz)
- [ ] test evidence attached
- [ ] rollback plan documented

```
//솔직히 말하면 ეს process-ი ბოლო 3 deploy-ზე არ დაგვიცავს
// პირდაპირ hotfix-ები გავიდა. Tomasz-მა იცის. ჩვენ ვსაუბრობთ.
```

---

## 4. Data Integrity Requirements

### 4.1 ALCOA+ Principles

Regulatory expectation (FDA alignment):

**A**ttributable — ყველა ჩანაწერს ჰყავს author
**L**egible — human-readable export format (CSV + PDF)
**C**ontemporaneous — timestamp real-time, არ post-hoc
**O**riginal — immutable raw record + separate derived fields
**A**ccurate — no silent rounding. **ეს ვერ დამტკიცებულა ჯერ.**

Plus: Complete, Consistent, Enduring, Available

```
// "Enduring" means we can't just DELETE FROM aflatoxin_results WHERE...
// გვქონდა incident სადაც ops team-მა გამასუფთავა duplicate rows
// audit log-მა დაიჭირა მაგრამ FGIS-ს ამის ახსნა რთული იქნება
// incident report: /docs/incidents/2025_09_data_delete_incident.md
```

### 4.2 Backup & Recovery

- RTO: 4 სთ (კონტრაქტული)
- RPO: 1 სთ
- Last DR test: 2025-11-03 — **passed**, but failover DNS propagation was slow (22 min)

---

## 5. Open Items / Action List

| # | საკითხი | პასუხისმგებელი | Deadline |
|---|---|---|---|
| 1 | S3 retention policy 2yr → 3yr | devops (Ali) | ASAP |
| 2 | License expiry validation | backend (Kenji) | Sprint 41 |
| 3 | Instrument calibration log UI | product + backend | Q3 2026 |
| 4 | OQ test script completion | QA (Priya) | 2026-06-15 |
| 5 | EU threshold in constants.py | Dmitri | Sprint 40 |
| 6 | Chain of custody transit gaps | Kenji + Fatima | Sprint 42 |
| 7 | Change control retroactive tickets | Tomasz | უკვე ვიციანებთ |

---

## 6. სრულყოფილი ჩამოტვირთვა / Audit Package Contents

ინსპექტორისთვის წარსადგენი package უნდა შეიცავდეს:

1. სისტემის validation summary (IQ/OQ/PQ docs)
2. User access log (90-day rolling, exportable)
3. Audit trail for specific lot range
4. Instrument calibration certificates (external, PDF)
5. Aflatoxin test results with chain of custody
6. Change control log for period under review

```
// Export wizard-ი ჯერ ყველა ამ ნივთს ერთ ZIP-ში ვერ აგროვებს
// Item 4 manual process-ია — user-ი ხელით ატვირთავს PDF-ებს
// Fatima-ს არ მოეწონა ეს. მართალია.
// TODO: unified export — PR draft გაქვს Kenji-ს, blocked on #441
```

---

_ბოლო შენიშვნა: თუ ამ ფაილს კითხულობ audit მომზადების გამო — დამიძახე პირდაპირ, ნუ ენდობი მხოლოდ ამ დოკუმენტს. ეს 2am notes-ია, არა official policy document._

_— nika_