# nurichinese Privacy Policy

> This Privacy Policy (v3) has completed legal review and is effective as of the effective date.
> Version: v3.0
> Last updated: 2026-04-15
> Effective date: 2026-04-23
> Note: The effective date may be adjusted once the Sprint 9 IAP launch date is confirmed.
>
> **v3 (2026-04-23)**: Added Youth Payment Limits, No Loot Boxes Statement, Refund/Withdrawal, and Wellbeing sections for Sprint 9 IAP launch.

nurichinese ("the App," "we," "us," or "our") respects your privacy. This Privacy Policy describes how we collect, use, disclose, and protect personal data, and explains your rights under the EU General Data Protection Regulation ("GDPR"), the UK GDPR, the California Consumer Privacy Act ("CCPA") as amended by the CPRA, the Children's Online Privacy Protection Act ("COPPA"), and other applicable laws.

This policy is structured in three parts:
- **Part A** — General provisions applicable to all users (GDPR-based framework).
- **Part B** — Additional rights for California residents (CCPA/CPRA).
- **Part C** — Contact information.

---

# Part A. General Provisions

## 1. Controller Identification

| Item | Detail |
|---|---|
| Service | nurichinese (mobile application for iOS and Android) |
| Controller | nurichinese (individual developer, startup stage) |
| Contact | nuri2080@gmail.com |
| Privacy Contact | See Section 14 |
| EU Representative (Art. 27 GDPR) | We do not currently serve the EU market as a primary target. An EU representative under GDPR Art. 27 will be designated before offering the service in the EU. |

---

## 2. Personal Data We Collect

### 2.1 Data Collected

| Category | Items | Examples | Collection Method |
|---|---|---|---|
| Event logs | Event name, screen views, quiz results, learning progress | `quiz.completed`, `screen.viewed` | Automatic (in-app) |
| Device information | App version, OS version, device model, locale, timezone | Android 14, Pixel 7, en-US | Automatic (in-app) |
| Session identifiers | Anonymous session ID (UUID), anonymous user ID (device_id) | Not personally identifiable | Auto-generated |
| Crash logs | Error stack traces, crash timestamps | File and line numbers | Sentry SDK (automatic) |
| Age range (optional) | Under-13, under-14, or under-16 flag | Boolean | User self-declaration |

### 2.2 Data We Do NOT Collect (Express Declaration)

We **do not collect** any of the following:

- **Direct identifiers**: name, email address, postal address, phone number, government-issued ID numbers.
- **Biometric data**: fingerprints, facial recognition data, voice recordings.
- **Location data**: GPS coordinates, Wi-Fi-based location, cellular location.
- **Contact data**: device address book, call history, SMS messages.
- **Full date of birth**: we collect only an age-range flag (e.g., "under 14"), never the exact birth date.
- **Raw free-text input**: handwriting and note content stay on-device and are not transmitted to our servers.
- **Payment information**: card numbers, bank accounts (to be disclosed separately when in-app purchases launch in Sprint 9+).

### 2.3 Special Categories / Sensitive Data
We do not process special categories of personal data as defined in Art. 9 GDPR (racial or ethnic origin, political opinions, religious beliefs, health data, sexual orientation, etc.) or sensitive personal information under CCPA § 1798.140(ae).

---

## 3. Purposes and Legal Basis for Processing (Art. 6 GDPR)

| # | Purpose | Legal Basis | Description |
|---|---|---|---|
| 1 | Service quality improvement | **Legitimate interest** (Art. 6(1)(f) GDPR) | Analyze which quizzes/screens are difficult; improve learning paths |
| 2 | Stability and crash monitoring | **Legitimate interest** (Art. 6(1)(f) GDPR) | Detect crashes and bugs early via Sentry |
| 3 | Analytics for EU/UK residents | **Consent** (Art. 6(1)(a) GDPR) | Explicit opt-in via first-launch consent modal |
| 4 | Legal compliance | **Legal obligation** (Art. 6(1)(c) GDPR) | Response to lawful requests from authorities |

**We do NOT use personal data for advertising, tracking, or marketing purposes.**

---

## 4. Data Retention

We retain personal data only as long as necessary for the purposes described above, in accordance with the following schedule. Legal and operational bases are stated for each period.

| Data type | Retention period | Legal / operational basis |
|---|---|---|
| Event logs (Hot, raw) | **90 days** from collection | Operational: analytics validity window. Individual events lose analytic value beyond 90 days. |
| Aggregated statistics (Warm, non-identifiable) | **3 years** from aggregation | Legal: Korean Statistics Act Enforcement Decree Art. 31, applied by analogy; annual trend analysis. |
| Anonymized long-term (Cold) | **13 months** from anonymization | Operational: year-over-year seasonality comparison (school terms, holidays) plus 1-month buffer. |
| Sentry crash logs | **30 days** from collection | Operational: hot-fix release cycle (2–4 weeks); auto-deleted after 30 days. |
| Data subject rights request records | **3 years** from completion | Legal: evidentiary record of compliance (GDPR Art. 5(2) accountability). |

After the retention period expires, data is deleted without undue delay.

---

## 5. Recipients and Processors

We share personal data only with the following sub-processors, who are bound by data processing agreements compliant with Art. 28 GDPR.

| Company | Country (HQ) | Service region | Processing scope | Retention | Contact |
|---|---|---|---|---|---|
| Supabase, Inc. | United States | Asia-Pacific (Tokyo) `ap-northeast-1` | Event logs, anonymous profile, learning records | 90 days (Hot) / 13 months (Cold) | support@supabase.com |
| Functional Software, Inc. (Sentry) | United States | United States (Virginia) `us-east-1` | Crash logs, error stack traces | 30 days | support@sentry.io |


We do **not** sell or share personal data with third parties for advertising or marketing.

---

## 6. International Transfers

Our sub-processors are U.S.-headquartered companies. Personal data may therefore be processed in the United States or in regional data centers as listed above.

### 6.1 Transfer Mechanisms
- **Standard Contractual Clauses (SCCs)**: We rely on the European Commission's 2021 SCCs (Decision 2021/914) for transfers to third countries that lack an adequacy decision.
- **Supplementary measures**: TLS 1.2+ encryption in transit, Row Level Security at rest, and access controls.

### 6.2 Your Right to Object
You may refuse international transfers by withdrawing analytics consent in the App settings (Profile → Privacy → Analytics Consent). Note that certain non-essential features may be limited as a result.

---

## 7. Your Rights (Arts. 15–22 GDPR)

Data subjects in the EU, UK, and equivalent jurisdictions have the following rights:

| # | Right | How to exercise | Response time |
|---|---|---|---|
| 1 | **Right of access** (Art. 15) | Email nuri2080@gmail.com | Within 30 days (extendable by 2 months for complex requests) |
| 2 | **Right to rectification** (Art. 16) | Email nuri2080@gmail.com | Within 30 days |
| 3 | **Right to erasure** ("right to be forgotten," Art. 17) | Email or App → Settings → Account → Delete Account | Within 30 days |
| 4 | **Right to restriction of processing** (Art. 18) | Email nuri2080@gmail.com | Within 30 days |
| 5 | **Right to data portability** (Art. 20) | Email nuri2080@gmail.com (JSON export) | Within 30 days |
| 6 | **Right to object** (Art. 21) | Email or App → Settings → Privacy → Analytics Consent toggle OFF | Immediate (toggle) / 30 days (email) |
| 7 | **Right to withdraw consent** (Art. 7(3)) | App → Settings → Privacy → Analytics Consent toggle OFF | Immediate |
| 8 | **Right to lodge a complaint** (Art. 77) | Your local supervisory authority | Per authority's procedure |

We do not charge a fee for exercising these rights unless the request is manifestly unfounded or excessive (Art. 12(5) GDPR).

---

## 8. Children's Privacy

### 8.1 Three-Tier Age Thresholds

We apply the **strictest applicable threshold** globally:

| Jurisdiction | Law | Threshold | Our Approach |
|---|---|---|---|
| United States | COPPA | **Under 13** | Analytics fully disabled |
| South Korea | PIPA | **Under 14** | Analytics fully disabled |
| EU (Germany, Netherlands, etc.) | GDPR-K (Art. 8) | **Under 16** | Parental consent required |

### 8.2 Global Policy

- **Users under 14 (global floor)**: analytics collection (including Sentry crash logs) is **fully disabled**, regardless of jurisdiction.
- **EU residents under 16**: analytics is permitted only with verifiable parental consent.
- Age verification is by self-declaration at first launch; we do not request additional verification, consistent with data minimization.

### 8.3 Parental Rights
Parents and legal guardians may request access, deletion, or restriction of processing of a child's data. Procedure:

1. Email nuri2080@gmail.com with:
   - Parent/guardian name and relationship to the child;
   - Device identifier (anonymous device_id) or approximate signup time;
   - Specific request (access / deletion / restriction).
2. **Identity verification**: We may request limited evidence of the parental relationship (e.g., government-issued document), only when strictly necessary, applying data minimization.
3. **Processing**: Request completed within **14 days** of verification.

---

## 9. Cookies and Similar Technologies

The App does not use web browser cookies. We use the following similar technologies:

| Technology | Purpose | Storage | Retention |
|---|---|---|---|
| AsyncStorage (anonymous device_id) | Session continuity, local cache of learning progress | Device local storage | Until app uninstall |
| Sentry breadcrumbs | Crash root-cause tracing | Sentry servers | 30 days |
| RevenueCat SDK (future) | In-app purchase ledger (to be introduced in Sprint 9+) | RevenueCat servers | Disclosed separately |

You can clear AsyncStorage at any time via App → Settings → Clear Local Data.

---

## 10. Automated Decision-Making and Profiling

We do **not** engage in automated decision-making, including profiling, within the meaning of Art. 22 GDPR.

- Learning-path recommendations are driven by the user's explicit choices (level, chapter, word list), not by automated profiling.
- We do not profile users for advertising or marketing targeting.

---

## 11. In-App Purchases and Youth Protection

This section addresses in-app purchases ("IAP") to be launched in Sprint 9 and reflects compliance with the Korean **Contents Industry Promotion Act** (콘텐츠산업진흥법), **Youth Protection Act** (청소년 보호법), **Game Industry Promotion Act** (게임산업진흥에 관한 법률), and **Act on the Consumer Protection in Electronic Commerce** (전자상거래법). If you reside outside Korea, your local consumer-protection laws apply additionally.

### 11.1 Youth Payment Limits (Ages 14–18)

Under the Korean Contents Industry Promotion Act Art. 25 and the Enforcement Decree of the Youth Protection Act, payments by minors aged 14–18 without parental consent are capped as follows:

- **Per-transaction limit**: KRW 50,000
- **Monthly cumulative limit**: KRW 70,000
- Purchases exceeding these caps are automatically blocked.
- **Parental consent procedure** (to be implemented in Sprint 9): identity verification of the legal guardian via email or phone; the caps may be raised upon successful verification.
- **Under 14**: package purchases are blocked entirely. In-app currency (元) may only be earned through learning rewards.
- Refund claims for minors require identity verification of the legal guardian.

### 11.2 No Loot Boxes / No Probabilistic Items

In compliance with the Korean Game Industry Promotion Act Art. 33 (as amended, effective March 2024):

**This App does not operate any loot boxes, gacha, or other probabilistic items.**

- All wordbook and currency (元) packages are sold with **fixed, deterministic contents**: upon purchase, the user receives exactly the items disclosed on the product description.
- Should probabilistic elements be introduced in the future, we will comply with **prior disclosure** and **mandatory probability-rate publication** requirements (per the implementing decree) before launch.

### 11.3 Refunds and Withdrawal of Subscription

Pursuant to the Act on the Consumer Protection in Electronic Commerce Art. 17 (right of withdrawal), the Contents Industry Promotion Act Art. 27, and the **Korea Consumer Contents Protection Guidelines** (콘텐츠 이용자 보호지침):

| Scope | Refund rule |
|---|---|
| Unused in-app currency (元) | **Full refund** within **7 days** of purchase if unused |
| Used in-app currency (元) | Refund net of usage, pro-rated per the Contents Protection Guidelines |
| Wordbook unlock content | Refundable if **learning progress is below 30%** |

**Refund procedure**

1. First, use the standard refund process of the Apple App Store or Google Play.
2. If the store refund is denied, contact **nuri2080@gmail.com** directly.
3. We process direct refund requests within **7 business days**.

**Special rule for minors**: Under the Contents Industry Promotion Act Art. 29, purchases made by minors without legal-guardian consent are **refunded unconditionally** after identity verification of the legal guardian.

Consumers outside Korea may additionally rely on their local consumer-protection laws (e.g., the EU Consumer Rights Directive, UK Consumer Rights Act 2015, California civil code), which continue to apply.

---

## 12. Gamification and Wellbeing

This section is provided in voluntary alignment with the WHO's classification of Gaming Disorder (ICD-11, 2019) and the Korean Game Industry Promotion Act Art. 12-3 (over-immersion and addiction prevention).

### 12.1 Gamification Features

The App employs the following gamification features to support learning motivation:

- Learning streak (consecutive-day) tracking
- Achievement badges
- Daily learning reminder notifications

### 12.2 Your Controls

You can adjust or disable gamification features as follows:

- **Opt out of daily reminders**: App Settings → Notifications → disable.
- **Disable streak tracking**: available as an additional option following Sprint 8 (activated at the time of introduction).
- **View daily learning time**: your cumulative learning time is shown in the in-app Stats screen.

### 12.3 Recommended Daily Learning Time

| Age group | Suggested daily maximum |
|---|---|
| Under 14 | 30 minutes |
| Ages 14–18 | 60 minutes |
| Adults | 90 minutes |

### 12.4 Self-Assessment for Over-Reliance

If you are concerned about excessive use, we encourage using the **Internet and Smartphone Over-Reliance Self-Assessment Scale** provided by the Korea National Information Society Agency (NIA) — available at the Smart Relief Center (스마트쉼센터): https://www.iapc.or.kr

---

## 13. Security

We implement technical and organizational measures appropriate to the risk (Art. 32 GDPR).

### 13.1 Technical Measures
- **Encryption in transit**: TLS 1.2 or higher for all communications.
- **Access controls**: Supabase Row Level Security (RLS) policies enforced at the database layer.
- **Audit logging**: DB access and administrative actions are logged.
- **Secrets management**: API keys and secrets are never exposed to the client; managed via environment variables.

### 13.2 Organizational Measures
- Access to personal data is restricted to the minimum necessary personnel.
- Regular dependency vulnerability scans (`npm audit`).

### 13.3 Personal Data Breach Notification

In the event of a personal data breach, we follow the procedure required by Art. 33 GDPR:

1. **Within 72 hours** of becoming aware of the breach, we notify the competent supervisory authority, unless the breach is unlikely to result in a risk to the rights and freedoms of natural persons.
2. **Affected data subjects** are notified without undue delay when the breach is likely to result in a high risk (Art. 34 GDPR).
3. **Contents of notification**: nature of the breach, categories and approximate number of data subjects affected, likely consequences, measures taken, and contact point.

---

## 14. Privacy Contact

| Item | Detail |
|---|---|
| Email | nuri2080@gmail.com |

You may contact us for any question regarding this policy or your personal data.

Note: A formal Data Protection Officer under PIPA Art. 31 (and equivalent requirements) will be separately designated as the service scales or upon incorporation.

---

## 15. Changes to This Policy

### 15.1 Notification
Material changes will be announced **at least 7 days before** the effective date via:
- In-app notice (pop-up on next launch)
- Email response to any inquiry sent to nuri2080@gmail.com

### 15.2 Material Changes Requiring Renewed Consent
Changes to collected data categories, purposes, third-party sharing, or international transfers will trigger a **renewed consent flow** in the App.

### 15.3 Change History
| Version | Effective date | Key changes |
|---|---|---|
| v1.0 | 2026-04-15 | Initial release |
| v2.0 | 2026-04-15 | Full GDPR/CCPA structure, SCC language, three-tier children's framework, Privacy Contact, breach notification procedure |
| v3.0 | 2026-04-23 | Added §11 (In-App Purchases and Youth Protection: youth payment caps, no loot boxes, refund/withdrawal) and §12 (Gamification and Wellbeing); subsequent sections renumbered. Note: effective date may be adjusted once the Sprint 9 IAP launch date is confirmed. |

---

## 16. Effective Date (Part A)

- v1.0 effective **April 15, 2026**
- v2.0 effective **April 15, 2026**
- **v3.0 effective on April 23, 2026** (Note: may be adjusted once the Sprint 9 IAP launch date is confirmed)

---

# Part B. California Residents (CCPA / CPRA)

This Part B supplements Part A and applies to residents of the State of California. In case of conflict between Part A and Part B with respect to California residents, Part B controls.

## B.1 Categories of Personal Information Collected

In the preceding 12 months, we have collected the following categories of personal information, as defined in Cal. Civ. Code § 1798.140:

| CCPA Category | Collected? | Source | Purpose |
|---|---|---|---|
| Identifiers (e.g., device ID) | Yes (anonymous only) | Directly from device | Service operation |
| Internet/network activity | Yes (in-app events only) | Directly from device | Service improvement |
| Geolocation | **No** | — | — |
| Biometric information | **No** | — | — |
| Commercial information | **No** | — | — |
| Sensitive personal information | **No** | — | — |

## B.2 Right to Know (Cal. Civ. Code § 1798.100, § 1798.110)

You have the right to request that we disclose:
- The categories of personal information we have collected about you;
- The categories of sources;
- The business or commercial purpose;
- The categories of third parties with whom we share personal information;
- The specific pieces of personal information we have collected about you.

To exercise, email **nuri2080@gmail.com** with subject line "CCPA Right to Know Request." We will respond within **45 days** (extendable by 45 days upon notice).

## B.3 Right to Delete (Cal. Civ. Code § 1798.105)

You may request deletion of your personal information subject to the exceptions in § 1798.105(d). Email nuri2080@gmail.com with subject line "CCPA Deletion Request."

## B.4 Right to Correct (Cal. Civ. Code § 1798.106)

You may request correction of inaccurate personal information. Email nuri2080@gmail.com with subject line "CCPA Correction Request."

## B.5 Right to Opt-Out of Sale or Sharing (Cal. Civ. Code § 1798.120)

**We do not sell personal information, and we do not share personal information for cross-context behavioral advertising**, as those terms are defined under the CCPA/CPRA.

Because we do not sell or share personal information, there is no opt-out mechanism required. However, if this changes in the future, we will provide a clear and conspicuous **"Do Not Sell or Share My Personal Information"** link and honor Global Privacy Control (GPC) signals.

<a name="do-not-sell-my-personal-information"></a>
**Do Not Sell My Personal Information**: Not applicable — we do not sell personal information.

## B.6 Right to Limit Use of Sensitive Personal Information (Cal. Civ. Code § 1798.121)

Not applicable — we do not collect sensitive personal information.

## B.7 Right to Non-Discrimination (Cal. Civ. Code § 1798.125)

We will not discriminate against you for exercising any CCPA right. We do not offer financial incentives in exchange for personal information.

## B.8 Authorized Agent

You may designate an authorized agent to submit CCPA requests on your behalf. The authorized agent must:
1. Provide written permission signed by you;
2. Provide proof of their own identity;
3. Allow us to verify your identity directly when required.

## B.9 Shine the Light (Cal. Civ. Code § 1798.83)

California residents may request information about our disclosure of personal information to third parties for their direct marketing purposes. We do not disclose personal information for third-party direct marketing.

## B.10 Minors Under 16

We do not knowingly sell or share personal information of consumers under 16 years of age without affirmative authorization, consistent with § 1798.120(c).

---

# Part C. Contact

## C.1 Privacy Contact (GDPR)
- Email: **nuri2080@gmail.com**
- Subject line suggestion: "GDPR Request — [Access / Deletion / Other]"

## C.2 EU Representative (Art. 27 GDPR)
We do not currently serve the EU market as a primary target. An EU representative under GDPR Art. 27 will be designated before offering the service in the EU. Until then, EU residents may contact the Privacy Contact directly.

## C.3 California Privacy Rights
- Email: **nuri2080@gmail.com**
- Subject line: "CCPA Request — [Know / Delete / Correct / Other]"

## C.4 UK Data Subjects
- Email: **nuri2080@gmail.com**
- Supervisory authority: Information Commissioner's Office (ICO), https://ico.org.uk

## C.5 Korean Data Subjects
See the Korean-language version of this policy (privacy-policy-ko.md) for PIPA-specific rights, remedies, and the Korean Personal Information Dispute Mediation Committee.

---

Legal review completed.
