# MisterWhite – Newton Edition 

This is a personal project of an Android game app called **Mister White** — a pass-and-play social deduction party game made for game nights with friends.
Players pass a single phone around. Everyone gets a secret word from a selected category, except the secret imposters (Mr. White) who receive no word at all. Once everyone checks their role, the discussion begins: players give subtle clues without giving the secret away, trying to deduce who is bluffing.

---

## Technical Architecture & Frameworks

### Frontend (Mobile App)
* **Framework:** React Native (`0.81.5`) with **Expo SDK 54** (New Architecture enabled).
* **Storage & Security:**
  * `expo-secure-store`: Encrypted on-device storage for auth credentials and JWT access tokens.
  * `expo-file-system`: Local JSON file storage for offline player groups and fallback persistence.
* **UI & Aesthetics:** Custom styling using `expo-linear-gradient`, responsive grid layouts, custom modal flows, and dark mode neon theme.
* **Config & Assets:** `expo-constants` for environment variable injection, Metro bundler configured to bundle `.txt` dictionary assets.
* **Internationalization (i18n):** Lightweight custom translation module supporting dynamic parameter interpolation in both **English (`en`)** and **Italian (`it`)**.

### Backend (API & Data)
* **API Framework:** **FastAPI** (Python async REST API).
* **Database & ORM:** Relational **SQL Database** storing user records, hashed credentials, custom category wordbanks, and saved group rosters.
* **Auth & Security:** OAuth2 Bearer token authentication with JSON Web Tokens (JWT) and secure password hashing.
* **Containerization:** Packaged as a Docker container, targeted for registry deployment via GitHub Container Registry (`ghcr.io/xxfidxx/fid-repo:v1.0`).

## 🔌 Backend Note

The app is designed to communicate with a FastAPI + SQL backend for account authentication, personal categories, and cloud-synced player groups. 

> **Note:** The live backend server is currently offline. The frontend will gracefully fall back to local offline storage and online Gist categories for gameplay. The backend container image is hosted at `ghcr.io/xxfidxx/fid-repo:v1.0`.


*Created with by [xxFidxx](https://github.com/xxFidxx)*
