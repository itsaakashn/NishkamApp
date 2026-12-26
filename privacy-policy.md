# Privacy Policy — Nishkam App

**Effective Date:** June 11, 2025
**Last Updated:** December 26, 2026
**App Package:** `com.nishkam.app`
**Developer:** The Aighth (hello@theaighth.com)

---

## 1. Introduction

Welcome to **Nishkam** ("we," "our," or "us"). This Privacy Policy explains how we collect, use, disclose, and safeguard your information when you use our Android mobile application ("App"). Please read this policy carefully. If you disagree with its terms, please discontinue use of the App immediately.

We are committed to protecting your privacy. Nishkam is built to work **offline** and to collect as little as possible. You need an account to use it, so we hold your account details (Section 3.2). What you read, bookmark and set stays on your phone.

---

## 2. Applicability

This Privacy Policy applies to:
- All users of the Nishkam Android application
- All versions of the App available on the Google Play Store

It does **not** apply to third-party websites, services, or applications that may be linked to or from the App, which have their own privacy policies.

---

## 3. Information We Collect

### 3.1 Information We Do NOT Collect

Apart from the account details in Section 3.2, Nishkam does **not** collect, transmit, store on external servers, or share any of the following:

| Data Type | Collected? |
|-----------|------------|
| Location or GPS data | ✗ No |
| Device identifiers (IMEI, Android ID, advertising ID) | ✗ No |
| Reading progress, bookmarks or date of birth | ✗ No |
| Contacts, calendar, or media access | ✗ No |
| Usage analytics or behavioral tracking | ✗ No |
| Crash reports sent to external servers | ✗ No |
| Financial information of any kind | ✗ No |
| Biometric data | ✗ No |
| Voice, audio, or camera data | ✗ No |
| Browser history or search queries | ✗ No |

We do not use advertising SDKs, analytics SDKs, or tracking SDKs of any kind.

### 3.2 Your Account

Nishkam requires an account. You can create one with an **email address and password**, or use **Sign in with Google**. Accounts are handled by **Firebase Authentication**, a service provided by Google that we use to sign readers in.

| Account detail | When | Why |
|------|------|-----|
| Email address | Always | To sign you in, confirm the address and reset your password |
| Name | The name you type, or your Google account's name | To greet you and, if you share a verse, to sign the poster |
| Password | Email accounts | Sent over an encrypted connection to Firebase, which stores it only in scrambled (hashed) form. We never see it |
| Profile photo link | Google accounts | Google includes it in the account record. The App does not show or download it |
| Account ID, sign-in method, date created and last signed in | Always | To manage the account |
| IP address and device/app information (user agent) | When you sign in or create an account | Used by Firebase for security and to prevent abuse |

**What we can see:** as the developer we can see the list of accounts (email, name, sign-in method and those dates). We use it to know how many readers have signed up, to answer you, and to switch off or delete an account that is being misused. We cannot see your password, and we cannot see what you read.

**Emails you receive:** a link to confirm a new email address, and a password reset link when you ask for one. We do not send marketing email.

**Where it is kept:** Firebase Authentication processes account data in the United States. Firebase keeps logged IP addresses for a few weeks and other account data until the account is deleted, after which it is removed from live and backup systems within 180 days. See [Privacy and Security in Firebase](https://firebase.google.com/support/privacy) and [Google's Privacy Policy](https://policies.google.com/privacy).

With Sign in with Google we ask for your email address and basic profile only. We never receive your Google password.

### 3.3 Information Stored Locally on Your Device

Apart from your account above, Nishkam stores the following data **exclusively on your device** using Android's local app-private storage (`SharedPreferences`). This data never leaves your device:

| Data | Purpose |
|------|---------|
| Display name (from your account, editable) | Personalizes greetings, the verse poster, and share card |
| Date of birth (optional, user-provided) | Enables age-appropriate contextual features on the Student path |
| Chosen guidance path (Student / Professional / Grihastha) | Customizes verse takeaways and reflections per path |
| Chosen display language (English / Hindi / Gujarati) | Displays verse content and app text in your preferred language |
| Reading progress (which verses are read, current verse) | Tracks your journey through all 701 verses |
| Bookmarked verses | Stores your saved verse library |
| Reading streak and last-opened date | Shows your daily reading streak |
| "Carry This" commitments | Remembers the verse you chose to carry into your day |
| Reading font preference | Remembers your chosen font for each verse's reflection and the shareable verse poster |
| App theme (N or A) | Remembers which of the App's two designs you chose |
| Notification time preference and reminder text | Schedules your daily reminder, which quotes the verse you are on |
| Rooted-phone notice shown | Makes sure that notice (see Section 10) appears only once |
| Login state | Determines whether onboarding has been completed |

Your display name and date of birth are additionally encrypted (AES-256-GCM) with a key that Android's Keystore creates and holds on your phone. On the few phones where the Keystore does not work, they are kept in the same private storage without this extra layer.

**None of this data is transmitted to us or any third party.** It is not copied to your account, so it does not move to a new phone. If more than one account is used on the same phone, each keeps its own progress there.

### 3.4 Encrypted App Content

The Bhagavad Gita verse content bundled within the App is stored in an encrypted format (`assets/data/gita.enc`) using AES-256 encryption with HMAC-SHA256 integrity protection, and is decrypted only on your device. This is a content-protection measure to protect our intellectual property — it is not a mechanism to collect or access your data.

---

## 4. How We Use the Information

We do not use any information for profiling, advertising, or any commercial purpose. The locally stored preferences listed in Section 3.3 are used solely to:

- Display your progress and greet you by name within the App
- Deliver your daily verse reminder notification at your preferred time
- Customize the verse takeaway (Student, Professional, or Grihastha perspective) in your chosen language
- Pre-fill your name in the downloadable verse poster

---

## 5. Sharing of Information

We do **not** sell, trade or rent any information about you. Google processes your account details on our behalf to run sign-in (Section 3.2). We would disclose them only if the law required it.

### 5.1 User-Initiated Sharing

The App includes a feature to export a verse as an image ("Liquid Glass Poster") and share it via Android's system share sheet. When you use this feature:

- The image is generated entirely on your device and written only to the App's private, sandboxed cache directory — no separate storage permission is needed or requested.
- The image is then handed to Android's built-in share mechanism — you choose where to send it (WhatsApp, Instagram, email, etc.).
- We do not receive, intercept, or log any information about what you share or where you share it.

### 5.2 No Third-Party Tracking SDKs

Nishkam does not embed any third-party SDKs that independently collect or transmit data, including:
- No Google Analytics / Firebase Analytics
- No Facebook SDK
- No Crashlytics or Sentry
- No advertising networks (AdMob, etc.)

### 5.3 Firebase Authentication and Google Sign-In

These are the only Google services in the App that send data off your phone, and they are used only for your account. No Firebase analytics, crash reporting or database is used.

---

## 6. Permissions Requested

| Android Permission | Reason |
|--------------------|--------|
| `POST_NOTIFICATIONS` | To deliver your opted-in daily verse reminder notification (scheduled as a battery-friendly inexact alarm — we deliberately do not request `SCHEDULE_EXACT_ALARM`) |
| `RECEIVE_BOOT_COMPLETED` | To re-register your notification reminder after device restart |
| `INTERNET` | To create and sign in to your account. After you are signed in, reading works offline |
| `VIBRATE` | Used for tactile feedback on taps and selections, and by the notification channel |

We do **not** request access to contacts, camera, microphone, location, phone state, storage, or any other sensitive permission.

**Device time zone:** if — and only if — you set a daily reminder, the App reads your device's time zone name (for example `Asia/Kolkata`) so the reminder fires at the hour you actually chose rather than at that hour in UTC. This is read on-device at scheduling time, is never stored by the App, and is never transmitted anywhere. It requires no permission and is not location data.

---

## 7. Data Retention and Deletion

The data in Section 3.3 is on your device and kept until you delete it. The account details in Section 3.2 are kept by Firebase until your account is deleted.

### 7.1 Deleting your account

You can delete your Nishkam account and all associated data at any time:

1. **In the App (instant):** Settings → **Delete account & data** → **Delete**, then confirm it is you (your password, or Google). This deletes your Firebase account, erases everything listed in Section 3.3 for that account on this phone, cancels your daily reminder, and, for Google accounts, removes Nishkam's access to your Google account.
2. **Without the App:** email **hello@theaighth.com** with the subject "Nishkam account deletion" from the email address of your account. We will delete the account and reply within 7 days.

After deletion, Firebase removes remaining copies from its live and backup systems within 180 days; we keep none ourselves. Your Google account itself is not affected. Step-by-step instructions: [https://github.com/itsaakashn/NishkamApp/blob/main/delete-account.md](https://github.com/itsaakashn/NishkamApp/blob/main/delete-account.md).

### 7.2 Deleting some data without deleting your account

- **Signing out** (Settings → Logout) clears your stored name and date of birth while keeping your reading progress on the device.
- **Clearing app data** (Android Settings → Apps → Nishkam → Storage → Clear data) or **uninstalling** the App erases all local data.

We cannot recover a deleted account or its progress.

---

## 8. Children's Privacy (COPPA Compliance)

Nishkam's content is appropriate for all ages, but the App is intended for users aged **13 and older** (see our Terms of Service), and an account is required to use it. We do not ask for or verify age when an account is created, and we do not knowingly hold an account for a child under 13. If we learn of one, we will delete it, consistent with the Children's Online Privacy Protection Act (COPPA).

If you believe a child has used the App in a manner inconsistent with COPPA, please contact us at the address below.

---

## 9. International Users and GDPR

Nishkam minimizes personal data processing wherever possible. For users in the European Economic Area (EEA), the United Kingdom, and other jurisdictions with data protection laws:

- **Legal basis for processing:** an account and the data on your phone are needed to provide the App you asked for (performance of a contract). Keeping accounts safe from abuse is our legitimate interest.
- **Transfers:** account data is processed in the United States by Google, which states it is certified under the Data Privacy Framework.
- **Your rights (access, correction, erasure, portability):** the data on your phone is in your hands. For your account details, delete the account in the App or write to hello@theaighth.com for a copy or a correction.
- **Data Protection Officer (DPO):** Not required given the limited scope of data processed.

---

## 10. Security

We employ the following technical safeguards:

- All app content is AES-256 encrypted at rest within the App bundle.
- Local preferences are stored in Android's private app data directory, inaccessible to other apps on non-rooted devices.
- Your display name and date of birth are encrypted with a key held in Android's Keystore (see Section 3.3).
- The App checks on your device whether the phone appears to be rooted, because local data could be at greater risk there. If so, it shows a one-time notice; it does not stop you from using the App. The result is not sent anywhere.
- Account sign-in runs on Google's Firebase Authentication over encrypted (HTTPS) connections; passwords are stored only hashed. We run no servers of our own.

Your data's security on the device depends on your device's security measures. We strongly recommend using a strong screen lock (PIN, pattern, or biometric).

---

## 11. Links to Third-Party Services

The App may contain attribution links or references to third-party websites (e.g., our GitHub repository, Play Store listing) and uses Google Sign-In and Firebase Authentication as described above. We are not responsible for the privacy practices or content of those third-party services. We encourage you to review their privacy policies before engaging with them.

---

## 12. Changes to This Privacy Policy

We may update this Privacy Policy periodically. When we do:

- The "Last Updated" date at the top of this document will be revised.
- If the changes are material, we will say so in the App's release notes on Google Play.
- Continued use of the App after the revised policy takes effect constitutes your acceptance of the new policy.

We recommend reviewing this policy whenever you update the App.

---

## 13. Contact Us

If you have questions, concerns, or requests regarding this Privacy Policy, please contact us:

**Email:** hello@theaighth.com
**GitHub Issues:** [github.com/itsaakashn/NishkamApp/issues](https://github.com/itsaakashn/NishkamApp/issues)

We aim to respond to all privacy-related inquiries within **30 days**.

---

*This Privacy Policy was written to be clear, complete, and free of legal jargon. If any section is unclear, please reach out — we're happy to explain.*
