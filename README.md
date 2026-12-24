# Privacy Policy — langM

**Last updated:** December 2026

## Overview

langM ("the App") is an offline-first vocabulary builder, spaced-repetition trainer, and immersion reader. You can capture words via the OS Share Sheet, Android text selection menu, built-in translator, Immersion Reader, or YouTube subtitle player and turn them into spaced-repetition flashcards. **All your personal vocabulary, reading library, stories, and review history stay on your device.** We do not operate any backend servers that collect, store, or process your personal information.

## What Data We Collect

### Data Stored Locally (On-Device Only)

| Data Type | Purpose | Shared? |
| --- | --- | --- |
| Flashcard content & folders | Your vocabulary cards, word folders, review history, and SRS scheduling | ❌ Never |
| Reading library & stories | Imported documents, saved web articles, YouTube links/subtitles, and stories | ❌ Never |
| App settings & backups | Your language preferences, notification schedule, and automatic local backup snapshots | ❌ Never |

This data is stored in a local SQLite database and app-private local storage on your device and is **never uploaded** to any langM server.

### Data Sent to External Services (Feature-Triggered Only)

Certain optional online features connect directly from your device to third-party services only when triggered:

| Service | Data Sent | Purpose |
| --- | --- | --- |
| **Google Translate & MyMemory API** | Individual vocabulary words, phrases, or sentences being translated | Fetching automated translations (when online translation is used; on-device ML Kit models require no network) |
| **Wiktionary REST API, Free Dictionary API & Tatoeba** | Individual vocabulary words | Fetching linguistic definitions, IPA/grammar metadata, and authentic example sentences |
| **Pixabay & GIPHY** (when contextual visuals are enabled) | Individual vocabulary keywords | Fetching optional contextual memory images/GIFs |
| **YouTube** (when using YouTube Immersion) | Video URL / ID requested by the user | Loading embedded video playback and synced captions |
| **Nostr Relays** (during P2P Internet Share) | Temporary WebRTC signaling data (IP address, SDP) for a 4-character room code | Establishing direct peer-to-peer transfer between sender and receiver |
| **Your device's speech recognition service** (e.g. Google Speech Services; when you use the voice check) | Audio from your microphone while you are speaking | Turning speech into text to check it. langM does not record, store or upload the audio itself; the service may process it online under its provider's privacy policy |
| **External AI Apps** (Perplexity, DuckDuckGo AI, ChatGPT — user-initiated) | User-approved story prompt text | Handing off a vocabulary story prompt to the external AI service chosen by the user |
| **Google AdMob** (when ads are enabled) | Device advertising ID, ad interaction data (subject to regional consent) | Serving and measuring advertisements (disabled completely for minors under 18 and users in regulated jurisdictions without resolved age signals) |
| **Google Play Age Signals** (Android, on-device only) | OS/Play Store age-bracket & parental-approval status | Enforcing age-appropriate features and regional legal compliance (never stored remotely, never shared, and never used for ads, profiling, or analytics) |
| **RevenueCat** (when Pro subscriptions are enabled/purchased) | Anonymous app user ID, purchase receipts | Processing in-app subscriptions |
| **Google Play / App Store** | Purchase history, crash reports (if opted in) | App distribution and diagnostics |

_Note: In the current release, both advertisements (Google AdMob) and paid in-app subscriptions (RevenueCat) are disabled, so no advertising ID or subscription purchase data is collected or transmitted._

Except as required for the user-initiated features listed above, we do **not** share your flashcards, reading documents, or vocabulary data with any third party. During **Internet Share**, your shared cards or folders are transmitted directly peer-to-peer between devices and never stored on our servers.

### Microphone

On Android, langM asks for the microphone permission the first time you use the voice check (**Speak**), and listens only while that check is running. If you refuse, the system's own voice input window is used instead.

## Children's & Minors' Privacy (COPPA, US State Laws & Brazil Digital ECA)

langM is not directed at children under 13 and does not knowingly collect personal data from children. On Android, where required by regional regulations (such as California AB 1043, other applicable US state laws, and Brazil's Digital ECA / Law No. 15.211/2025), langM queries the Google Play Age Signals API strictly on-device to receive broad age-bracket and parental-approval signals without collecting birthdates, government IDs, or biometric data.

When a user is identified as a minor (or age verification is pending in a regulated region):
- Personalized and behavioral advertising are completely disabled (AdMob is suppressed for all users under 18).
- For users under 13 (or pending age verification), external AI prompt handoff and peer-to-peer Internet Share are restricted, and YouTube embeds use privacy-enhanced (`youtube-nocookie.com`) mode for minors.
- Age signals are never used for advertising, marketing, user profiling, or analytics, and are never transmitted to any langM server.

## Data Deletion

You can delete your data at any time:

- **Individual cards, folders, books, or stories:** Swipe to delete or use the item's menu/editor
- **All data:** Clearing app data or uninstalling the app removes all local data permanently

## Your Privacy Rights (GDPR, US State Laws & Brazil LGPD / Digital ECA)

Since all data is stored locally on your device and we operate no server-side user database:

- **Access:** Your data is always accessible directly inside the app
- **Export:** Where Data & Backup is enabled, export your cards as **CSV**, **TSV**, or **JSON** backup files (or share decks/folders via JSON file / P2P Internet Share)
- **Deletion:** Uninstall the app or delete individual items at any time
- **Portability:** Export or transfer your vocabulary in standard open formats

## Changes to This Policy

We may update this Privacy Policy from time to time. Changes will be posted at this URL with an updated "Last updated" date.

## Contact

If you have questions about this Privacy Policy, contact us at:

📧 **langmsupport@gmail.com**

---

_This privacy policy applies to the langM mobile (Android & iOS) and web applications._
