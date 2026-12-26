# WORDPATH Android handoff notes

## Current state
Version 0.5 is a mobile-first web/PWA prototype. It is not yet a native Android application or signed APK.

## Recommended next technical steps
1. Review and test the web app on Android Chrome and desktop browsers.
2. Decide the production backend and configure authentication, database and row-level security.
3. Add export/import and account-based sync so local entries can migrate safely.
4. Package the web app using Capacitor (Android) or an equivalent maintained approach.
5. Configure Android app ID, app icon, splash screen, permissions and HTTPS endpoints.
6. Test offline behavior, upgrades, device rotation, accessibility and data recovery.
7. Arrange rights for the Bible translations, audio, lexicons and reference materials selected.
8. Add a reviewed privacy policy, terms, support contact and donation transparency statement.
9. Run security and functional testing, then build a signed Android App Bundle for Google Play review.

## Content and theological quality
- Use a translation only under a licence that permits the intended display and distribution.
- Label AI-generated explanations as study assistance, not Scripture or authoritative doctrine.
- Include references for historical and linguistic claims and have theological content reviewed.
- Hebrew/Greek study should include morphology and context, not just word-number lookups.
- Never imply the current device TTS sample is a licensed audio Bible or East African professional narration.

## Local data warning
The prototype stores data in browser localStorage. It is not encrypted and may be lost if browser data is cleared. Users should avoid putting highly sensitive personal information in this prototype until a production privacy and security review is complete.
