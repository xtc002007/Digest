# Privacy Policy for Digest: AI Summary, Read Aloud (`com.xtc.digest`)

**Application Name:** Digest: AI Summary, Read Aloud (Digest: AI阅读与语音朗读)  
**Package Name:** `com.xtc.digest`  
**Developer:** Tianchang Xu (徐天长)  
**Contact Email:** [xtc002007@gmail.com](mailto:xtc002007@gmail.com)  
**Effective Date:** October 23, 2026  
**Last Updated:** December 1, 2026  
**Hosted Policy URL:** [https://xtc002007.github.io/Digest/privacy.html](https://xtc002007.github.io/Digest/privacy.html)

---

## 1. Overview & Local-First Commitment
Digest is an AI-powered reading companion built with a **Local-First** architecture:
- Your saved articles, reading progress, highlights, personal notes, mind maps, and knowledge star graph are stored **locally on your device** in private app storage.
- Digest contains **no third-party advertising SDKs** and **no behavioral analytics/tracking SDKs**.
- We never sell, rent, or trade user data.

---

## 2. Data We Handle & Optional Cloud Features
Digest handles data strictly to provide requested functionality:
- **Saved Content & Study Notes (Local Only by Default):** URLs, cleaned article text, layered summaries, highlights, notes, and topic tags reside in the app's local SQLite database (with optional user-enabled **SQLCipher AES-256** database encryption).
- **Clipboard Detection (Foreground Only, Optional):** When enabled and while Digest is in the foreground, the app checks clipboard text solely to offer one-tap article URL import. Clipboard contents are never monitored in the background or uploaded automatically.
- **Optional Cloud AI Summarization & Q&A Mode:** When you select **Cloud AI** mode for summarization, translation, or article Q&A, the relevant article text (up to processing limits) and your question are sent over **HTTPS/TLS** to Digest's serverless API endpoint (`https://t2otw2hphc.execute-api.us-east-2.amazonaws.com/dev`) solely to generate the requested summary or response transiently (ephemeral processing). You may switch to **On-Device / Offline AI** mode in Settings at any time so no article text leaves your device.
- **Optional Account Sign-In:** Registration/login is **not required** to use Digest. If you voluntarily create or sign in to an account to sync subscription quota/entitlements, your **email address** and authentication token (`JWT`) are stored securely and transmitted over HTTPS to Digest's authentication endpoint.
- **Offline Text-to-Speech (Sherpa-ONNX):** Optional voice models downloaded from public model mirrors run 100% locally on your device, and synthesized audio segments are cached strictly inside your private app sandbox.
- **Optional WebDAV Backup:** If you configure your own WebDAV server (e.g., Nextcloud, Synology NAS), your backups are transmitted directly from your device to your chosen WebDAV endpoint over HTTPS; Digest has no access to your server or credentials.

---

## 3. Data Security Practices
- **Encryption in Transit:** All network communication (web article fetching, voice pack downloads, optional auth/Cloud AI requests, and WebDAV sync) uses HTTPS (TLS 1.2+).
- **Encryption at Rest:** Local data resides inside Android's isolated app sandbox, and users can enable hardware-backed **SQLCipher** database encryption in Settings.
- **No AI Model Training:** We do not use your articles, highlights, or queries to train AI models.
- **No Third-Party Ad/Tracking SDKs:** Zero AdMob, Firebase Analytics, or third-party ad attribution SDKs are embedded in Digest.

---

## 4. Data Retention, Deletion & User Control
- **Immediate Item Deletion:** Delete any saved article, highlight, or note at any time inside the app.
- **Full Local Wipe:** Clear all local data via `Settings -> Data Security -> Clear All Data` or Android system settings.
- **Account Deletion:** If you created an optional account, email [xtc002007@gmail.com](mailto:xtc002007@gmail.com) from your registered email address with the subject `Account Deletion Request` to permanently remove your account record.
- **Uninstall:** Uninstalling Digest permanently deletes the local app sandbox and offline voice cache.

---

## 5. Android Permissions Used
- `INTERNET` & `ACCESS_NETWORK_STATE`: Fetch user-saved web URLs, download optional offline voice models, and serve optional Cloud AI / WebDAV requests.
- `FOREGROUND_SERVICE` & `FOREGROUND_SERVICE_MEDIA_PLAYBACK`: Provide continuous background TTS audio playback and lock-screen media controls while listening.
- `WAKE_LOCK`: Prevent audio stuttering when the screen is off during TTS playback.
- `POST_NOTIFICATIONS`: Show media playback controls, ingestion status, and user-enabled review reminders.

---

## 6. Children's Privacy
Digest is intended for general audiences aged 18+ (or 13+/16+ where applicable under local law) and does not knowingly collect personal information from children.

---

## 7. Contact Us
For privacy questions or account deletion requests:  
**Email:** [xtc002007@gmail.com](mailto:xtc002007@gmail.com)
