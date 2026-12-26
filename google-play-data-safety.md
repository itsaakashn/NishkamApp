# Google Play Data Safety — Nishkam App

This document provides the answers for Google Play Console's **Data Safety** form, required for all apps published on the Play Store. It is published here for transparency so that users can independently verify the claims made in our Play Store listing.

**Last Updated:** December 26, 2026

---

## Summary

| Question | Answer |
|----------|--------|
| Does your app collect or share any of the required user data types? | **Yes — Name, Email address and User ID, for the account the App requires** |
| Is all data collected encrypted in transit? | **Yes** — HTTPS |
| Can users request that their data is deleted? | **Yes** — Settings → Delete account & data, or https://github.com/itsaakashn/NishkamApp/blob/main/delete-account.md |

Accounts are handled by Firebase Authentication (email and password, or Sign in with Google). There is no guest mode. Google processes the data on our behalf as a service provider, which Play does not count as sharing.

---

## Data types

| Category | Data type | Declare as | Purpose |
|----------|-----------|------------|---------|
| Personal info | Name | Collected, not shared, required | App functionality, Account management |
| Personal info | Email address | Collected, not shared, required | Account management, Fraud prevention and security |
| Personal info | User IDs (Firebase account ID) | Collected, not shared, required | Account management, Fraud prevention and security |
| All other categories | — | Not collected | — |

Data is not processed only ephemerally: the account record is kept until deleted.

Firebase Authentication also logs IP address and user agent for security (kept a few weeks). The Privacy Policy discloses this. Play has no separate data type for an IP address that is not used for location.

Reading progress, bookmarks, streak, date of birth and settings stay on the device and are not "collected".

---

## Form answers

**Which methods of account creation does your app support?**
→ **Username and password** and **OAuth**

**Delete account URL**
→ https://github.com/itsaakashn/NishkamApp/blob/main/delete-account.md

**Can users request deletion of some data without deleting the account?**
→ **Yes** — Logout clears the stored name and date of birth; Android Clear data erases everything on the phone.

---

## Contact for Data Safety Questions

**Email:** hello@theaighth.com

---

*This document reflects the current state of the Nishkam App and will be updated whenever data practices change (e.g. if Google Sign-In is removed or extended). The Play Store Data Safety declaration must be updated to match whenever this document changes.*
