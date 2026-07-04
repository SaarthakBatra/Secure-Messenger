<div align="center">

# 🌐 MultiLingo
### *A fully gamified language-learning app. Or is it?*

![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-20+-339933?logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?logo=mongodb&logoColor=white)
![Cloudflare R2](https://img.shields.io/badge/Cloudflare-R2-F38020?logo=cloudflare&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue)
![Native](https://img.shields.io/badge/native-Android%20%7C%20iOS-lightgrey)
![PWA](https://img.shields.io/badge/webapp-PWA%20%7C%20Windows%20%7C%20macOS-6366f1?logo=googlechrome&logoColor=white)

**[Features](#-features-at-a-glance) · [Architecture](#️-architecture) · [Tech Stack](#️-technology-stack) · [Clients](#-client-platforms) · [Engineering Highlights](#-key-engineering-highlights) · [Getting Started](#-getting-started)**

</div>

---

## The Concept

**MultiLingo** presents itself as a gamified language-learning app — complete with a scrolling skill tree, daily XP quests, a 12-tile vocabulary matching mini-game, a procedurally generated leaderboard with 100 competitors, and a full profile screen with achievement badges.

Behind a **5-tap stealth gesture** on the app logo lies a fully functional, military-grade end-to-end encrypted secret messenger — completely invisible to the operating system's app switcher, auto-killed on screen-off, and operating on a zero-knowledge server that has no access to any plaintext message, credential, or key.

> *"The best encryption is the one nobody knows to look for."*

<!-- SCREENSHOT: Side-by-side of the decoy language-learning home screen and the vault chat screen -->
> 📸 *Screenshot placeholder — decoy app (left) and vault chat (right)*

---

## ✨ Features at a Glance

| Feature | Details |
|---|---|
| 🎭 **Trojan Horse Architecture** | Fully functional Duolingo-style decoy app conceals a military-grade vault |
| 🔐 **Zero-Knowledge Server** | Server stores no plaintext credentials, messages, keys, or session metadata |
| 🧠 **Hash-then-Hash Auth** | Mobile computes SHA-256 ClientKeys; server re-hashes with Argon2id — server never sees PINs |
| 💬 **Real-Time E2EE Chat** | WebSocket messaging encrypted per-message with ChaCha20-Poly1305-IETF |
| ✅ **4-State Message Ticking** | Sent → Delivered → Acknowledged → Read (WhatsApp-style, over live WebSockets) |
| ⛓️ **Infinite History, O(1) Storage** | Singly-linked cold-storage archiving on Cloudflare R2; MongoDB never grows beyond a fixed size |
| 🔑 **Asymmetric Key Exchange** | Curve25519 sealed-box room initialization — server generates the room key but never retains it |
| 🛡️ **Hack Detection & Auto-Wipe** | JWT replay or token mismatch → `403 HACK_DETECTED` → mobile self-wipes immediately |
| 🆘 **Duress PIN** | Silent panic mode: alternate PIN loads a decoy "clean shell" and alerts conversation partners |
| 🔄 **BIP-39 Key Recovery** | 12-word recovery phrase for full vault restoration without any server involvement |
| 📱 **Native Platform Hardening** | Android `FLAG_SECURE` + `finishAndRemoveTask()` on screen-off; iOS `ScreenProtector` vault blackout |
| 🔒 **Progressive Lockout** | 3 failed PIN attempts → account lock + all sessions wiped |
| 📝 **Shared E2EE Notebooks** | Per-conversation encrypted notes with 60-second concurrency locking |
| 🔗 **P2P Control Frames** | Out-of-band sync, resend, and decryption-failure signalling over the same WebSocket channel |

---

## 🏗️ Architecture

<details>
<summary><strong>Full System Architecture</strong></summary>

```mermaid
graph TD
    subgraph Native["📱 Flutter Native App (Android / iOS)"]
        DecoyApp["🎓 Decoy Language App\n(Skill Tree, Quests, Mini-Game)"]
        StealthHook["👆 5-Tap Stealth Entry"]
        VaultUI_N["🔐 Vault UI\n(Chat, Notes, Media)"]
        Crypto_N["🔑 Crypto Engine\n(libsodium FFI, PointyCastle)"]
        SQLite["💾 SQLCipher Local DB"]
    end

    subgraph Web["🌐 Flutter Web App (PWA)"]
        DecoyWeb["🎓 Decoy Language App\n(same UI, web renderer)"]
        StealthWeb["👆 5-Tap Stealth Entry"]
        VaultUI_W["🔐 Vault UI\n(Chat, Notes, Media)"]
        Crypto_W["🔑 Crypto Engine\n(libsodium-wrappers JS)"]
        IndexedDB["💾 IndexedDB / OPFS"]
    end

    subgraph Backend["⚙️ Node.js Backend"]
        Auth["🛡️ Auth Controller\n(Argon2id, JWT)"]
        WS["⚡ WebSocket Server\n(Real-time messaging)"]
        ConvAPI["💬 Conversations API"]
        MediaAPI["📦 Media & Chapter API"]
    end

    subgraph Storage["☁️ Cloud Storage"]
        MongoDB["🍃 MongoDB Atlas\n(Users, Sessions, Metadata)"]
        R2["🗄️ Cloudflare R2\n(Encrypted Chapter Archives)"]
    end

    DecoyApp --> StealthHook --> VaultUI_N
    VaultUI_N --> Crypto_N --> SQLite
    DecoyWeb --> StealthWeb --> VaultUI_W
    VaultUI_W --> Crypto_W --> IndexedDB

    VaultUI_N -->|"HTTPS REST"| Auth
    VaultUI_N -->|"WSS"| WS
    VaultUI_W -->|"HTTPS REST"| Auth
    VaultUI_W -->|"WSS"| WS
    WS --> MongoDB
    Auth --> MongoDB
    ConvAPI --> MongoDB
    ConvAPI --> R2
    MediaAPI --> R2
```

</details>

<details>
<summary><strong>Cryptographic Key Hierarchy</strong></summary>

```mermaid
graph TD
    PIN["🔢 Vault PIN\n(user-chosen)"] -->|"Argon2id KDF\n(64MiB, 3 ops)"| VaultKey["🔑 Vault Key\n(32 bytes)"]
    Phrase["📝 Recovery Phrase\n(BIP-39, 12 words)"] -->|"PBKDF2-HMAC-SHA256\n(600k iterations)"| PhraseKey["🔑 Phrase Key\n(32 bytes)"]

    VaultKey -->|"XChaCha20-Poly1305 wrap"| MSK["🗝️ Master Storage Key (MSK)\n(32 bytes, in-memory only)"]
    PhraseKey -->|"XChaCha20-Poly1305 wrap"| MSK

    MSK -->|"BLAKE2b KDF\nID=1"| MsgKey["💬 Message Sub-Key"]
    MSK -->|"BLAKE2b KDF\nID=2"| NoteKey["📝 Note Sub-Key"]
    MSK -->|"BLAKE2b KDF\nID=3"| MediaKey["📦 Media Sub-Key"]

    MsgKey -->|"ChaCha20-Poly1305\nAAD: conversationId:messageId"| EncMsg["🔒 Encrypted Message"]
```

</details>

<details>
<summary><strong>Message Lifecycle Ticking</strong></summary>

```mermaid
sequenceDiagram
    autonumber
    actor Alice
    actor Bob
    participant WS as WebSocket Server
    participant DB as MongoDB

    Alice->>WS: Send Chat Frame { messageId, encryptedBlob }
    WS->>DB: Save { tickStatus: "sent" }

    alt Bob Online
        WS->>Bob: Forward message
        WS->>DB: Update { tickStatus: "delivered" }
        WS-->>Alice: Receipt { tickStatus: "delivered" }
        Bob->>WS: Receipt { tickStatus: "acknowledged" }
        WS-->>Alice: Receipt { tickStatus: "acknowledged" }
        Bob->>WS: Receipt { tickStatus: "read" }
        WS-->>Alice: Receipt { tickStatus: "read" }
    else Bob Offline
        WS-->>Alice: Receipt { tickStatus: "sent", recipientOffline: true }
        Alice->>Alice: Upload encrypted ActivePage backup
    end
```

</details>

<details>
<summary><strong>R2 Singly-Linked Cold-Storage Archiving</strong></summary>

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant API as Express Router
    participant DB as MongoDB
    participant R2 as Cloudflare R2

    Note over Client: SQLite reaches 1,000 messages
    Client->>API: GET /conversations/:id/latest-chapter
    API-->>Client: { latestChapterHash: "old_hash" }

    Client->>Client: Package oldest 1000 messages
    Client->>Client: Set previousChapterHash = "old_hash"
    Client->>Client: Encrypt bundle → compute SHA-256 new_hash

    Client->>API: POST /messages/upload-chapter-url { new_hash }
    API-->>Client: { uploadUrl: presigned PUT }
    Client->>R2: PUT encrypted chapter binary
    R2-->>Client: 200 OK
    Client->>API: POST /messages/archive-chapter { new_hash }
    API->>DB: Update latestChapterHash = new_hash
    Client->>Client: Purge 1000 messages from local SQLite
```

</details>

---

## 🛠️ Technology Stack

### Backend (`modules/backend`) — Node.js
| Layer | Technology | Purpose |
|---|---|---|
| Runtime | Node.js ≥ 20, Express 4 | HTTP REST API & middleware |
| Authentication | Argon2id (native C++), JWT | Hash-then-Hash ZK auth |
| Cryptography | libsodium-wrappers, libsodium-wrappers-sumo | Sealed boxes, X25519 identity keys |
| Real-Time | `ws` WebSocket library | Live chat, receipts, invite push |
| Database | MongoDB Atlas (Mongoose) | Users, sessions, conversation metadata |
| Cold Storage | Cloudflare R2 (AWS S3 SDK) | Encrypted chapter archives, media |
| Job Queue | Bull + Upstash Redis | Background job processing |
| Security | Helmet, express-rate-limit, Zod | Headers, rate limits, schema validation |
| Logging | Winston | Semantic inline debug logger |
| Testing | Jest, supertest, mongodb-memory-server | Unit & integration tests |

### Native Mobile (`modules/mobile`) — Flutter (Android & iOS)
| Layer | Technology | Purpose |
|---|---|---|
| Framework | Flutter 3.x (Dart SDK ≥ 3.3) | Cross-platform Android & iOS |
| State Management | flutter_riverpod | App-wide reactive state |
| Routing | go_router | Type-safe navigation + vault guards |
| Cryptography | sodium_libs (libsodium FFI), PointyCastle | MSK, sealed boxes, AES-GCM |
| Local Database | sqflite_sqlcipher (SQLCipher) | Encrypted local message store |
| Networking | Dio, web_socket_channel | REST + WebSocket client |
| Secure Storage | flutter_secure_storage | Session tokens, key material |
| Platform Security | flutter_windowmanager, screen_protector | FLAG_SECURE, app switcher blackout |
| Key Recovery | bip39 | 12-word BIP-39 mnemonic |

### Web App (`modules/mobile`) — Flutter Web (PWA)
| Layer | Technology | Purpose |
|---|---|---|
| Framework | Flutter Web (CanvasKit renderer) | Same Dart codebase compiled to WebAssembly |
| Cryptography | libsodium-wrappers (JS/WASM) | Browser-native libsodium via JS interop |
| Local Storage | IndexedDB / OPFS | Encrypted local cache in browser |
| Distribution | Firebase Hosting / any static CDN | Install-to-homescreen on any OS |
| Platform | Android, iOS (Safari), Windows, macOS, Linux | One URL, all platforms |

> **Same codebase, different renderer.** The `webapp-main` branch compiles the same Flutter Dart source to WebAssembly. The UI, feature set, cryptographic primitives, and stealth mechanism are identical. Client-side crypto differences (FFI → JS interop) are abstracted behind a shared interface — the vault works exactly the same in a browser tab as it does in a native app.

### Shared Cryptographic Core (`modules/shared`)
| Primitive | Implementation | Usage |
|---|---|---|
| **Argon2id** | `sodium.crypto_pwhash` | PIN key derivation (64 MiB, 3 ops) |
| **BLAKE2b KDF** | `crypto_kdf_derive_from_key` | Sub-key isolation (messages/notes/media) |
| **ChaCha20-Poly1305-IETF** | libsodium (Dart + Node) | All message & note encryption with AAD |
| **XChaCha20-Poly1305** | libsodium | MSK escrow wrapping |
| **Curve25519 Sealed Box** | `crypto_box_seal` | Asymmetric room key exchange |
| **BIP-39 + PBKDF2-SHA256** | Inlined wordlist + Node crypto | Recovery phrase generation & verification |
| **AES-256-GCM** | PointyCastle | Active page backup encryption |

---

## 🔬 Key Engineering Highlights

### 1. The Trojan Horse — Plausible Deniability Architecture

<!-- SCREENSHOT: Decoy home screen with skill tree and bottom navigation bar -->
![Decoy App Screen](images/1.jpg)

The decoy layer (`modules/mobile/lib/features/cover/`) is a **fully functional** gamified language app, not a thin facade. It includes:
- A vertically scrolling **skill tree** with interactive lesson nodes
- **Daily XP quests** with claimable rewards
- A **12-tile vocabulary matching mini-game** across 5 languages
- A **procedurally generated leaderboard** with 100 mock competitors
- A **profile screen** with streak tracking, XP totals, and achievement badges
- Dynamic vocabulary via `targetLanguageProvider` + `mock_dictionary.dart` (20 words × 5 languages)

The vault is entered by tapping the app logo **5 times within 2-second intervals**. No button, no menu — just a gesture that looks indistinguishable from an accidental multi-tap.

---

### 2. Hash-then-Hash Zero-Knowledge Authentication

<!-- SCREENSHOT: Vault PIN entry screen -->
![Login Screen](images/2.jpg)

The server **never receives or stores** plaintext credentials. The authentication chain works as follows:

1. **Client side**: The user's PIN is passed through `Argon2id` (64 MiB, 3 ops) to produce a deterministic `ClientKey`
2. **Server side**: The `ClientKey` is passed through a *second* `Argon2id` hash via native C++ worker threads (non-blocking event loop)
3. **Stored value**: Only the double-hash `$argon2id$...` string lives in MongoDB

A timing-attack dummy (`dummyVerify()`) runs on every failed login attempt to eliminate response-time oracles. All three login modes — Vault PIN, Duress PIN, and Recovery Phrase — route through a **single unified endpoint** (`POST /auth/login`), making traffic analysis completely blind.

---

### 3. Singly-Linked Cold-Storage Archiving (O(1) MongoDB)

<!-- SCREENSHOT: Chat screen with long history / scroll indicator -->
![Vault Screen](images/3.jpg)

Conversation history is **infinite** while MongoDB storage per conversation remains **constant**. When the local SQLite cache exceeds 1,000 messages:

1. The oldest 1,000 messages are packaged into a `LessonChapter` (covert name) object
2. The chunk includes a `previousChapterHash` pointer, forming a **backward singly-linked list**
3. The bundle is encrypted with AES-256-GCM and pushed directly to **Cloudflare R2** via presigned PUT URL
4. MongoDB only stores the `latestChapterHash` — a single hash field, forever O(1)
5. On scroll-up, historical chapters are fetched lazily and decrypted entirely in RAM

Edge-case resilience: if the MongoDB pointer update fails after R2 upload, the client detects the stale pointer on retry and re-uploads without breaking the chain.

---

### 4. Real-Time 4-State Message Ticking

<!-- SCREENSHOT: Chat bubbles with different tick states -->

Every message transitions through four states over live WebSocket connections:

| State | Trigger | DB Update |
|---|---|---|
| `sent` | Server stores the message | ✅ |
| `delivered` | Server forwards to online recipient | ✅ |
| `acknowledged` | Recipient writes to SQLite | ✅ |
| `read` | Recipient opens the chat UI | ✅ |

When the recipient is **offline**, the server immediately responds with `recipientOffline: true`, prompting the sender to upload an encrypted `ActivePage` backup to MongoDB — ensuring the recipient receives all messages on their next unlock even with no WebSocket connection.

---

### 5. Hack Detection, Auto-Wipe & Intrusion Response

The system treats any token anomaly as an active intrusion:

- **JWT Replay Attack**: If a `refreshToken` older than 3 rotation cycles (>15 minutes) is replayed, the server responds `403 HACK_DETECTED`, drops **all active sessions** for that user, and the mobile client wipes its in-memory MSK and returns to the decoy layer
- **Progressive Brute Force**: 3 failed PIN attempts → `lockedUntil` set in DB, `423 LOCKED_OUT`, all sessions terminated
- **Single Active Session Policy**: Any new login immediately invalidates all prior sessions via `invalidatedAt` timestamp
- **WebSocket Flood Guard**: A 50 msg/sec token-bucket rate limiter prevents WS abuse
- **Idempotent Message Routing**: MongoDB duplicate key `11000` errors are caught silently, preventing message duplication on network retries

---

## 📱 Client Platforms

| Client | Branch | Distribution | Install Method | Cost |
|---|---|---|---|---|
| **Android** | `main` | APK sideload or Play Store | Download & install APK | Free |
| **iOS** | `main` | TestFlight or App Store | Install via TestFlight | Requires Apple dev account |
| **Web (PWA)** | `webapp-main` | Firebase Hosting (any URL) | Browser → "Add to Home Screen" | Free, all platforms |
| **Windows / macOS / Linux** | `webapp-main` | Same hosted URL | Browser → Install as app | Free |

> **Why a PWA?** The web client lets Android and iOS users install without a Play Store or App Store listing, and gives Windows and macOS users a native-feeling app — all from a single deployed URL. Updates propagate instantly without any user action. iOS PWAs run in a sandboxed WKWebView with the same security posture as Safari.

---

## 📁 Monorepo Structure

```
stealth-e2ee-messenger/
│
│  ── Branch: main (Native Android / iOS)
│
├── modules/
│   ├── backend/                  # Node.js Express REST + WebSocket server
│   │   ├── auth/                 # Authentication, sessions, reauth, MSK escrow
│   │   ├── conversations/        # Room creation, invite flow, active-page sync
│   │   ├── messaging/            # Chapter archiving, presigned URLs
│   │   ├── media/                # Cloudflare R2 presigned upload
│   │   ├── models/               # Mongoose schemas (User, Session, Conversation, Message)
│   │   ├── notifications/        # Firebase Admin push templates
│   │   ├── ws/                   # WebSocket connection pool & frame router
│   │   ├── jobs/                 # Bull queue workers
│   │   └── index.js              # Express app entrypoint
│   │
│   ├── mobile/                   # Flutter app (native: libsodium FFI + SQLCipher)
│   │   ├── lib/
│   │   │   ├── app/              # Routing shell, theming, app entry
│   │   │   └── features/
│   │   │       ├── cover/        # 🎓 Decoy language-learning app
│   │   │       ├── vault_auth/   # Vault setup, onboarding, PIN entry
│   │   │       ├── conversations/# Room list, invite overlays
│   │   │       ├── messaging/    # Chat UI, WebSocket service, crypto engine
│   │   │       ├── security/     # Native screen lock, FLAG_SECURE
│   │   │       ├── settings/     # Duress PIN, grace period, session logs
│   │   │       └── restoration/  # BIP-39 recovery wizard
│   │   ├── android/              # Android-specific build config & Kotlin entry
│   │   └── ios/                  # iOS-specific Xcode project
│   │
│   └── shared/                   # Cross-platform cryptographic primitives
│       ├── dart/                 # Dart/Flutter implementations
│       └── node/                 # Node.js implementations
│
│  ── Branch: webapp-main (PWA: Android / iOS / Windows / macOS)
│
├── modules/
│   ├── backend/                  # (same backend, shared)
│   └── mobile/                   # Flutter Web (libsodium-wrappers JS + IndexedDB)
│       ├── lib/                  # Identical Dart source code
│       ├── web/                  # Web entrypoint (index.html, manifest.json)
│       └── firebase.json         # Firebase Hosting config
│
├── .env.example                  # Environment variable template
└── README.md                     # This file
```

---

## 🚀 Getting Started

### Prerequisites

| Requirement | Native (Android/iOS) | Web App (PWA) |
|---|---|---|
| Node.js ≥ 20 | ✅ (backend) | ✅ (backend) |
| Flutter SDK ≥ 3.3 | ✅ | ✅ |
| MongoDB Atlas | ✅ | ✅ |
| Cloudflare R2 | Optional (local dev) | Optional (local dev) |
| Android Studio / Xcode | ✅ (for device/emulator) | ❌ not needed |

---

### 1. Backend (required for all clients)

```bash
cd modules/backend
cp ../../.env.example .env        # Fill in MongoDB, R2, Firebase credentials
npm install
npm run dev                       # Starts REST + WebSocket server on :3000
```

Enable verbose cryptographic tracing by setting `DEBUG=true` in `.env`. The inline semantic logger traces all auth state transitions, KDF operations, and WebSocket frame routing without ever printing plaintext credentials.

---

### 2. Android App (`main` branch)

```bash
git checkout main
cd modules/mobile
cp .env.example .env              # Set BACKEND_URL=http://your-backend:3000
flutter pub get

# Run on connected Android device or emulator
flutter run -d android

# Build a release APK (free sideload — no Play Store needed)
flutter build apk --release
# Output: build/app/outputs/flutter-apk/app-release.apk
# → Transfer to device and install directly
```

> **Entering the Vault**: On the decoy home screen, tap the app logo **5 times** within 2-second intervals. First-time users are routed through the 8-screen onboarding wizard (PIN setup, Duress PIN, BIP-39 phrase confirmation).

---

### 3. iOS App (`main` branch)

> ⚠️ **Requires a paid Apple Developer account** ($99/year) to install on physical devices. Free Xcode signing works for the simulator only.

```bash
git checkout main
cd modules/mobile
cp .env.example .env              # Set BACKEND_URL
flutter pub get

# Run on iOS Simulator (free)
flutter run -d ios

# Run on a physical iPhone (requires signing in Xcode)
open ios/Runner.xcworkspace
# → In Xcode: select your Team under Signing & Capabilities → Run

# Build for TestFlight distribution
flutter build ipa --release
# → Upload via Xcode Organizer or Transporter
```

---

### 4. Web App / PWA (`webapp-main` branch)

The web client works on **any device with a modern browser** — Android, iPhone, Windows, macOS, and Linux. Users install it by tapping "Add to Home Screen" (no app store required).

```bash
git checkout webapp-main
cd modules/mobile
cp .env.example .env              # Set BACKEND_URL to your deployed backend
flutter pub get

# Run locally in browser (Chrome recommended)
flutter run -d chrome

# Build the production web bundle
flutter build web --release --web-renderer canvaskit
# Output: build/web/

# Deploy to Firebase Hosting (one command)
npm install -g firebase-tools
firebase login
firebase deploy --only hosting
# → App is live at your Firebase project URL
```

**Installing as an app:**
- **Android Chrome**: Tap the browser menu → "Add to Home Screen" → installs like a native app
- **iPhone Safari**: Tap the Share button → "Add to Home Screen"
- **Chrome on Windows/macOS**: Click the install icon (⊕) in the address bar
- **All platforms**: The PWA runs fullscreen, offline-capable, and updates automatically on next launch

> **Same vault entry gesture applies on web**: tap the app logo 5 times on the decoy home screen.

---

## 🔐 Environment Variables

See [`.env.example`](.env.example) for the full reference. Key variables:

| Variable | Description |
|---|---|
| `MONGODB_URI` | MongoDB Atlas connection string |
| `REDIS_URL` | Upstash Redis endpoint (Bull queue) |
| `CLOUDFLARE_R2_*` | R2 bucket credentials (AWS S3-compatible) |
| `FIREBASE_SERVICE_ACCOUNT_JSON` | Firebase Admin SDK (push notification templates) |
| `NODE_ENV` | `development` or `production` |

> **Never commit `.env` files.** The `.gitignore` excludes all `.env` files; only `.env.example` is tracked.

---

## 🧪 Testing

```bash
# Backend — Jest (unit + integration with in-memory MongoDB)
cd modules/backend
npm test

# Mobile — Flutter test suite
cd modules/mobile
flutter test test/                          # All tests
flutter test test/features/vault/           # Vault auth tests
flutter test test/features/messaging/       # Messaging engine tests

# Cross-platform cipher parity (Dart ↔ Node.js round-trip)
# A ciphertext produced by the Dart cipher_service must decrypt
# successfully on the Node.js cipher_service with identical key/AAD.
cd tests && npm test
```

---

## 📡 Dual-Repo Architecture

This repository follows a **dual-repo model** to enable private AI-assisted development while maintaining a clean public portfolio:

| Repo | Branch | Purpose | Contains |
|---|---|---|---|
| **Private** | `dev` | Native mobile development | Full monorepo + `.agent/` rules, AI tooling, dev credentials |
| **Private** | `webapp-dev` | Web client development | Same + Firebase config, web-specific deps |
| **Public** | `main` | Native Android / iOS release | Source code only — no AI metadata, no credentials |
| **Public** | `webapp-main` | PWA / Web App release | Source code only — Firebase Hosting config included |

Syncing uses a **strip-on-merge** workflow: changes from private branches are merged to public with `.agent/`, `.temp/`, and internal scaffolding forcibly removed before committing.

---

## 📄 License

MIT © 2025 Saarthak Batra

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
