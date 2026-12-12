# PostPeer Instagram DM Android app

Single-root project: React/Vite frontend, Express/PostPeer Node backend, Capacitor Android wrapper.

Backend deploy: Node 20, start command `npm start`, environment secret `POSTPEER_API_KEY`.
GitHub Actions: set repository variable `VITE_API_BASE_URL` to the backend HTTPS URL, then run **Actions → Build Android APK → Run workflow**. Download `instagram-dm-debug-apk` from the run artifacts.

Do not put API keys in source code or the APK. Instagram DM access requires an eligible connected Instagram account and the Meta permission `instagram_business_manage_messages`; OAuth and account verification cannot be bypassed.
