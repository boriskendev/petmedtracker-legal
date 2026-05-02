# Privacy Policy

**Effective date:** April 27, 2026
**Last updated:** April 27, 2026

This Privacy Policy explains what Pet Med Tracker ("we", "us", "the app") collects, how we use it, and the choices you have. It applies to the Pet Med Tracker mobile application and the cloud services that support it.

If you have questions or want to exercise your rights, email **boris.kendev+petmed@gmail.com**.

---

## 1. Who we are

Pet Med Tracker is operated by the publisher of the same name (sole-developer publisher; this entity name is a placeholder and will be updated before public release). Contact: **boris.kendev+petmed@gmail.com**.

## 2. The data we collect

We only collect what's needed to run the features you use. The categories below correspond to fields actually present in the app.

### Account data
- Email address (if you sign in with email/password) or the Apple ID identifier and email relay (if you use Sign in with Apple).
- A Firebase-issued user ID (UID).
- Authentication tokens issued by Firebase Authentication.

### User preferences (`users/{uid}` in Firestore)
- Veterinarian email address (only if you enter one) and your consent to email it.
- Whether you have opted in to anonymous analytics and crash reporting.
- Push-notification tokens (FCM tokens) issued by Apple Push Notification service / Firebase Cloud Messaging.

### Pet and medication data (per-pet collections in Firestore + local SQLite)
- Pet profile: name, species, breed, date of birth, weight, allergies, profile photo.
- Medications: name, dosage, unit, schedule (RRULE), start/end dates, instructions, quantity on hand, refill threshold.
- Dose logs: scheduled time, actual time, status (given/skipped/refused/missed), free-text notes, optional photo, the user who logged it.

### Photos
- Profile photos and dose-log photos that you choose to attach. These are uploaded to Firebase Cloud Storage under `pets/{petId}/...`.

### Diagnostic data (only if you opt in)
- Anonymous crash reports via Sentry.
- Anonymous usage events via Firebase Analytics.
Both are off by default and only initialized when `analyticsOptIn` is true in Settings.

### Data we do NOT collect
- We do not collect precise device location.
- We do not collect contacts, calendar, microphone, or health data.
- We do not run advertising trackers and we do not sell personal data.

## 3. Where the data lives

- **On your device:** an encrypted-at-rest SQLite database (managed by your operating system) is the primary store and works offline.
- **In Firebase (operated by Google LLC, USA):** Firestore (account, pets, medications, logs), Cloud Storage (photos, exports), Firebase Authentication (account), Firebase Cloud Messaging (push tokens), Cloud Functions (server logic), and — only if you opt in — Firebase Analytics.
- **In Sentry (only if you opt in):** crash stack traces and runtime context.

Firebase services are provided by Google and may process data on Google's infrastructure in the United States and other regions.

## 4. How we use the data

| Purpose | Data used | Legal basis (EU/UK GDPR) |
|---|---|---|
| Authenticate you and keep you signed in | Account data | Contract (Art. 6(1)(b)) |
| Show your pets, medications, schedules, and history | Pet and medication data | Contract |
| Sync your data across your devices | Pet and medication data | Contract |
| Send dose reminders and missed-dose alerts | Push tokens, schedule data | Contract |
| Send a missed-dose email to your vet (only if you enable it) | Vet email + dose data | Consent (Art. 6(1)(a)) |
| Detect crashes and improve reliability | Crash and usage events | Consent (off by default) |
| Comply with legal obligations | Any of the above | Legal obligation (Art. 6(1)(c)) |

## 5. Field-level encryption (what it actually is)

Some sensitive free-text fields — pet **allergies**, medication **instructions**, and dose-log **notes** — are encrypted on your device with AES-256-GCM before they are uploaded to Firestore. The 32-byte data key is generated on first launch and stored on the device using Apple Keychain / Android Keystore (via `expo-secure-store`).

Plain-language summary:
- These fields are unreadable to anyone who only has Firestore access without your device key.
- The app keeps a plaintext copy in your local SQLite database to power offline features.
- This is **not** end-to-end encrypted messaging. We do not claim to be HIPAA compliant, SOC 2 audited, or zero-knowledge.
- Other fields (names, dosages, schedules, photos, account email) are stored unencrypted in Firestore (they are only protected by access-control rules, TLS in transit, and Google's encryption at rest).

## 6. Sharing and third parties

We share the minimum data needed to provide the service. We do not sell your data and we do not share it for advertising.

| Third party | What is shared | Why | Where |
|---|---|---|---|
| Google LLC (Firebase) | All synced app data, account, push tokens, photos, exports | Hosting, auth, storage, push, server functions | USA + Google global infrastructure |
| Apple Inc. | Apple ID identifier and email (if you use Sign in with Apple) | Authentication | USA |
| Google Sign-In (Google LLC) | Google account email/profile (if you sign in with Google) | Authentication | USA |
| Apple Push Notification service | Push token + notification payload (title/body) | Deliver iOS notifications | USA |
| Firebase Cloud Messaging | Push token + notification payload (title/body) | Deliver Android notifications | USA |
| Sentry (Functional Software, Inc.) | Crash stack traces, device model, OS version, app version | Crash reporting (only if you opt in) | USA |
| Your veterinarian (if you opt in) | Missed-dose summary, pet name, medication name | Vet alerts via email | Their email provider |

We may also disclose information when required by law (subpoena, court order, lawful government request) or to protect rights, safety, and property. We will not disclose user data without legal process unless you ask us to.

## 7. International transfers

If you use the app from the EU, UK, Canada, or anywhere outside the United States, your data will be transferred to and processed in the United States and other countries where Google operates. For transfers from the EU/UK we rely on the European Commission's Standard Contractual Clauses that Google offers under its Firebase Data Processing Addendum, plus any additional safeguards Google publishes. By using the app, you understand that the legal protections in those countries may differ from those in your home country.

## 8. How long we keep data

- Pet, medication, log, and scan data: for as long as the pet exists in your account. Soft-deleted records use a tombstone (`deletedAt`) and are removed on the next sync; account deletion removes them server-side as described below.
- Account data: until you delete your account.
- Push tokens: removed when you sign out, uninstall, or delete the account.
- Crash reports (if opted in): up to 90 days in Sentry by default.
- Data export files: signed-URL exports created by the in-app "Export my data" button live in Cloud Storage at `users/{uid}/exports/...`. Their signed URLs expire 30 minutes after creation; the underlying files are removed when you delete your account.

## 9. Your rights

Depending on where you live, you have some or all of the following rights:

- **Access / portability:** export every record we hold about you using **Settings → Export my data**. The export is a single JSON file delivered via a short-lived signed URL.
- **Deletion / "right to be forgotten":** delete your account and all owned-pet data using **Settings → Delete my account**. This cascades to medications, logs, scans, photos, and your user profile, and removes you as a member from any shared pets.
- **Correction:** edit pet, medication, and log records directly in the app.
- **Object / restrict / withdraw consent:** turn off vet alerts, scanner contributions, and analytics in Settings at any time.
- **Lodge a complaint:** EU/UK residents may complain to their local data-protection authority (e.g., the UK ICO).

### California (CCPA / CPRA)
California residents may request to know, delete, correct, and limit the use of their personal information. We do not sell or "share" personal information for cross-context behavioral advertising. We do not knowingly collect data from anyone under 16. To exercise California rights, email **boris.kendev+petmed@gmail.com**; the in-app export and delete buttons satisfy the access and deletion rights.

### EU / UK (GDPR / UK GDPR)
We act as the data controller for the data you provide. The legal bases we rely on are listed in the table in Section 4. You can withdraw any consent at any time without affecting the lawfulness of prior processing.

### Canada (PIPEDA)
We extend access and deletion rights to Canadian users on a comparable basis. PIPEDA-specific complaints can be sent to the Office of the Privacy Commissioner of Canada.

## 10. Children

Pet Med Tracker is intended for adults managing pet care. It is **not directed at children under 13** (or the equivalent minimum age in your jurisdiction, e.g., 16 in parts of the EU). We do not knowingly collect personal information from children. If you believe a child has provided us data, email **boris.kendev+petmed@gmail.com** and we will delete it.

## 11. Security

We rely on:
- TLS 1.2+ in transit between the app and Firebase / our Cloud Functions.
- Google's encryption at rest for Firestore and Cloud Storage.
- Apple Keychain / Android Keystore to hold the field-encryption key.
- Firebase Security Rules so users can only read pets they're a member of and only edit pets where their role is `owner` or `editor`. See `firestore.rules` and `storage.rules` in the project.
- Cloud Functions for sensitive server actions (invite acceptance, account deletion, data export) so that the client cannot bypass server-side checks.

No system is perfectly secure. If you discover a vulnerability, please report it to **boris.kendev+petmed@gmail.com**.

## 12. Account deletion details

When you tap **Delete my account**, our `deleteUserData` Cloud Function runs and:
1. For pets where you are the **owner**: deletes the pet, its medications, logs, scans, and any storage files under `pets/{petId}/`.
2. For pets where you are a **non-owner member**: removes you from the pet's `memberRoles` map. Other members keep the pet.
3. Deletes invites you created.
4. Deletes your user profile document.
5. Deletes any storage at `users/{uid}/`.
6. Deletes your Firebase Authentication record.

Local SQLite data is removed by uninstalling the app or signing out and clearing storage.

## 13. Changes to this policy

If we make material changes, we will update the "Effective date" above and surface a notice in the app. Continued use after a change constitutes acceptance of the updated policy.

## 14. Contact

**Pet Med Tracker** — boris.kendev+petmed@gmail.com

## 15. Changelog

- **April 27, 2026** — Initial publication.

---

*This document is provided for transparency. It is not legal advice. Have your own attorney review this policy before publishing.*
