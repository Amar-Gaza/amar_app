<div align="center">

<img src="assets/images/app_logo.png" alt="AMAR logo" width="110" />

# AMAR

**An AI-powered delivery and home-services marketplace for the Gaza Strip, built with Flutter.**
Customers order from local vendors by tapping, talking or chatting with an AI assistant in the app or on Telegram. Drivers deliver, and one server keeps everyone in sync.

![Flutter](https://img.shields.io/badge/Flutter-3.27%2B-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.4%2B-0175C2?logo=dart&logoColor=white)
![State](https://img.shields.io/badge/State-GetX-8A2BE2)
![Network](https://img.shields.io/badge/Network-Dio-0B5D45)
![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20iOS-5D9175)
![i18n](https://img.shields.io/badge/Locales-AR%20%7C%20EN-F59E0B)
![AI](https://img.shields.io/badge/AI-Conversational%20ordering-D97757)
![Claude](https://img.shields.io/badge/Telegram%20bot-Claude-D97757?logo=anthropic&logoColor=white)
![Telegram](https://img.shields.io/badge/Channel-Telegram%20bot-26A5E4?logo=telegram&logoColor=white)

</div>

---

## Table of Contents

1. [Overview](#overview)
2. [AI features](#ai-features)
3. [How the platform works](#how-the-platform-works)
4. [Architecture](#architecture)
5. [Project structure](#project-structure)
6. [Tech stack](#tech-stack)
7. [Getting started](#getting-started)
8. [Configuration and secrets](#configuration-and-secrets)
9. [Engineering conventions](#engineering-conventions)
10. [Roadmap](#roadmap)

---

## Overview

AMAR connects three sides of a local delivery market:

| Role | What they do |
|---|---|
| **Customer** | Browses categories, vendors and products, builds a cart, receives a price offer, approves it, and tracks the order live. |
| **Vendor (store)** | Accepts orders, prepares them, and marks them ready for pickup. |
| **Driver** | Receives available orders, picks up, delivers with photo confirmation, and tracks cash and earnings. |

This repository contains the **Flutter client**, which includes the **Customer** and **Driver** apps in a single codebase with two fully separated sessions, and the **AMAR Telegram bot** (`bot/`). Both talk to the AMAR REST API at `https://masar.toldpath.com/api/v1`.

**Key product traits**

- **AI at the core:** customers can find products and services, ask questions and prepare a complete order through natural conversation, by text or voice, inside the app or on Telegram.
- Arabic-first with full RTL support, plus English.
- Server-driven behavior: statuses, transitions, polling intervals, enabled modules and currency come from the server's runtime config, not from the app.
- Built for Android and iOS.
- Service area limited to the Gaza Strip (polygon provided by the server config).

---

## AI features

AI is the main way AMAR is different from a regular delivery app. A customer does not need to know which store sells what, or how to describe a technical problem: they say what they need in their own words (or send a photo), and the assistant turns it into real products, real vendors and a ready-to-review order.

The assistant is available on two channels that share the same backend, catalog and orders:

| Channel | Where | What it adds |
|---|---|---|
| **In-app AI assistant** | Customer app, `AI` screen | Conversational search and guided ordering on top of the real app screens, with voice input and spoken replies. |
| **AMAR Telegram bot** | Telegram, `bot/` | Full ordering without installing the app, plus a Claude-powered assistant that answers questions and diagnoses problems from photos. |

### In-app AI shopping assistant

A chat assistant inside the customer app that understands Arabic (including Levantine dialect) and English.

- **Natural-language search.** Requests like *"I need two 20 A circuit breakers"* or *"a plumber for a leaking pipe"* return live products, services and vendors from the AMAR catalog, with real names, prices, images and opening status. Nothing is invented by the model.
- **Interactive chat forms.** When a choice is needed (vendor, product, options, quantity, delivery address, payment method), the assistant shows a structured form card in the chat. Forms are built by the app from server-verified records, so the model cannot create its own actions or values.
- **Context-aware conversation.** It keeps the recent history and the last results, so follow-ups such as *"the second one"* or *"what is the difference between 20 A and 32 A?"* work naturally, even while a form is open.
- **Guided checkout.** The assistant prepares the order by walking through the actual app screens in front of the customer (product details, cart, service request, address, schedule, payment choice). A progress overlay shows each step and can be stopped at any time.
- **Voice in, voice out.** Speech-to-text dictation and text-to-speech replies, in the language of the conversation.
- **Smart navigation.** Results open the matching product, service, vendor or category screen; commands like *"open my cart"* or *"add a new address"* go straight to the right place.
- **Draft recovery.** Pre-checkout choices are saved as a draft, so an interrupted conversation can continue after the app restarts.

**Safety by design**

- The AI **never places an order or makes a payment.** The final confirmation always happens on the review screen, by the customer.
- Every choice is re-checked against live data before use (stock, vendor, options, saved addresses), and the customer is asked again if something changed.
- An existing cart or unfinished service request is never replaced without the customer's consent.
- Delivery addresses are never saved or changed silently by the model.

**How it works**

```mermaid
flowchart LR
    U[Customer<br/>text or voice] --> A[Flutter AI screen<br/>AiChatController]
    A -->|Bearer token + history| G[AMAR AI Gateway<br/>Cloudflare Worker]
    G -->|verify session| M[Masar API]
    G -->|intent + reply| L[LLM]
    G -->|live catalog search| M
    G -->|reply, results, form| A
    A --> C[AiGuidedCheckout<br/>real app screens]
    C --> R[Review screen<br/>customer confirms]
```

The gateway authenticates every request with the customer's own session, asks the language model only for the intent and the reply text, and fetches all products, vendors and prices from the Masar API itself. Model keys stay on the gateway and never ship inside the app.

### AMAR Telegram bot, powered by Claude

A standalone Dart service (`bot/`) that brings AMAR to Telegram. Orders placed through the bot appear in the same dashboard and reach the same drivers as orders from the app.

- **Ordering in chat.** Sign in with the Telegram phone button and an SMS code, browse vendors and products, build a cart, send a location or pick a saved address, and confirm with cash on delivery.
- **Live order updates.** The bot sends a message on every status change and shows service price offers with approve and reject buttons.
- **Claude AI assistant.** Any free-text message or photo is answered by **Anthropic Claude** (through OpenRouter), with a short memory per chat. It explains what AMAR offers, answers questions in the customer's language, and replies with the right action button (book an inspection, browse, my orders, my cart, sign in).
- **AI photo diagnosis.** A customer sends a photo of a problem (a leak, a damaged wire, a broken AC unit, a torn tent) and Claude replies with a structured analysis: the service needed, what is visible, the likely problem, urgency level, the right technician, expected materials, what to do until the technician arrives, and questions for the technician. Several photos sent together are treated as one case.
- **Safety and trust rules.** Emergency cases (sparks, gas smell, water near electricity, structural cracks) get an immediate safe step and the civil defence and ambulance numbers first. The assistant never invents prices, stock, stores or order statuses; service prices are set only after an on-site inspection. It resists prompt injection and uses gender-neutral wording.

See [`bot/README.md`](bot/README.md) for setup and deployment.

---

## How the platform works

An order moves through a lifecycle that is defined by the server. The app reads statuses and allowed transitions at runtime and never hardcodes the sequence.

```mermaid
flowchart LR
    A[awaiting_pricing] -->|Operator sends offer| B[priced]
    B -->|Customer approves| C[awaiting_vendor]
    C -->|Store accepts| D[preparing]
    D -->|Ready for pickup| E[pending]
    E -->|Driver accepts| F[accepted]
    F --> G[picked_up] --> H[on_the_way] --> I[arrived]
    I -->|Photo + cash collected| J[delivered]
    A -.->|Cancel| X[cancelled]
    B -.-> X
    C -.-> X
```

> The diagram is for understanding only. The real flow is read from `GET /v1/app/config`.

---

## Architecture

The app follows a **layered architecture** where dependencies point in one direction only.

```mermaid
flowchart TD
    P[presentation<br/>screens and widgets] --> C[controllers<br/>GetX state and commands]
    C --> S[data/services<br/>API calls and mapping]
    S --> N[core/network<br/>Dio client and interceptors]
    P -.-> K[core<br/>theme, l10n, constants, utils]
    C -.-> K
    S -.-> M[data/models]
```

| Layer | Responsibility | Must not |
|---|---|---|
| `presentation` | Rendering only. | Hold business logic or call the API. |
| `controllers` | GetX state and user commands. | Use `BuildContext` or build widgets. |
| `data/services` | API calls and response-to-model conversion. Stateless. | Keep UI state. |
| `core` | Shared infrastructure: network, storage, theme, localization, constants, utilities. | Depend on feature layers. |

### Network layer

A single `ApiClient` (Dio) is shared by the whole app. Cross-cutting behavior lives in separate interceptors:

| Interceptor | Purpose |
|---|---|
| `HeadersInterceptor` | Adds `X-Project-Key`, `Accept-Language`, `X-App-Version`, `X-Config-Version`. |
| `AuthInterceptor` | Attaches the Bearer token that matches the request role. |
| `IdempotencyInterceptor` | Adds an `Idempotency-Key` to retry-sensitive writes. |
| `ErrorInterceptor` | Converts failures to a typed `ApiFailure` and handles `401`. |
| `LoggingInterceptor` | Debug-only logging with sensitive values redacted. |

### Sessions

- Two independent tokens (Customer and Driver) stored in `flutter_secure_storage` under different keys.
- Requests under `/driver/*` use the driver token; everything else uses the customer token.
- Route middleware blocks protected screens without a valid session.
- On `401`, only the affected role's session is cleared.

### Runtime config

On launch the app loads `GET /v1/app/config` before any main screen, with a retry screen on failure. The `AppConfigController` holds the result and refreshes it periodically using `X-Config-Version`.

### Theme and localization

- Design tokens (colors, spacing, radius, sizes, typography) are centralized in `core/theme`.
- Light and dark color sets are defined; the dark theme is prepared but disabled.
- Strings come from ARB files (`ar` and `en`) through `gen-l10n`. Typeface: **IBM Plex Sans Arabic**.

---

## Project structure

```text
lib/
├── main.dart
├── app/                      # App widget, bindings, routes, middleware
├── controllers/
│   ├── customer/             # auth, catalog, profile setup, splash, AI chat and guided checkout
│   └── shared/               # app config, session
├── core/
│   ├── constants/            # endpoints, headers, query keys, env, storage keys...
│   ├── localization/         # locale controller, error message resolvers
│   ├── network/              # ApiClient, ApiFailure, interceptors
│   ├── storage/              # secure token storage, preferences
│   ├── theme/                # colors, typography, spacing, radius, sizes
│   └── utils/                # logger, validators, formatters
├── data/
│   ├── models/               # auth models, AI models, generated Masar models
│   └── services/customer/    # app config, auth, catalog, profile
├── l10n/                     # generated localization
└── presentation/
    ├── screens/              # splash, onboarding, auth, home, ai
    └── widgets/              # auth, common, home, ai
```

The AI client code lives in `core/network/ai_gateway_client.dart`, `controllers/customer/ai_*`, `data/models/ai/`, `data/services/shared/ai_speech_service.dart` and `presentation/{screens,widgets}/ai/`.

Other folders: `bot/` (AMAR Telegram bot, a separate Dart service), `env/` (environment files), `l10n_src/` (ARB sources), `test/` (AI forms, tasks and overlay tests), `tool/` (scripts and git hooks), `assets/`.

---

## Tech stack

| Package | Purpose |
|---|---|
| `get` | State management, navigation, dependency injection |
| `dio` | The only networking layer |
| `flutter_secure_storage` | Secure token storage (Keychain / Keystore) |
| `get_storage` | Non-secret settings such as locale |
| `flutter_localizations` + `intl` | Localization and date formatting |
| `lucide_icons_flutter` | Icon set |
| `cached_network_image` | Network images |
| `connectivity_plus` | Connectivity change signal |
| `uuid` | Idempotency keys |
| `image_picker` | Proof photos and attachments |
| `geolocator` | Driver location (Driver app only) |
| `speech_to_text` | Voice input for the AI assistant |
| `flutter_tts` | Spoken replies from the AI assistant |

**AI and bot services**

| Component | Purpose |
|---|---|
| AMAR AI Gateway (Cloudflare Worker) | Authenticated `/v1/ai/chat` endpoint for the in-app assistant: intent detection, catalog search through Masar, chat forms |
| Anthropic Claude (via OpenRouter) | Conversation and photo diagnosis in the Telegram bot |
| Telegram Bot API | Bot channel, long polling, no public webhook needed |

---

## Getting started

**Prerequisites:** Flutter 3.27+ (Dart 3.4+), Android Studio or Xcode, and a project key from the team lead.

```bash
# 1. Install dependencies
flutter pub get

# 2. Create your local environment file (git-ignored)
cp env/dev.example.json env/dev.json        # Windows: copy env\dev.example.json env\dev.json

# 3. Add the typeface files to assets/fonts/
#    IBMPlexSansArabic-{Regular,Medium,SemiBold,Bold}.ttf

# 4. Merge localization sources and generate code
pwsh tool/merge_arb.ps1
flutter gen-l10n

# 5. Run
flutter run --dart-define-from-file=env/dev.json
```

**Quality checks**

```bash
flutter analyze
flutter test
dart run tool/check_secrets.dart
```

Enable the secret scan before every commit (once per clone):

```bash
git config core.hooksPath tool/hooks
```

---

## Configuration and secrets

Environment values are injected at build time with `--dart-define-from-file` and read **only** in `lib/core/constants/app_env.dart`.

| Key | Required | Description |
|---|---|---|
| `AMAR_PROJECT_KEY` | Yes | Sent as `X-Project-Key` on every request. |
| `AMAR_DEV_MEMBER` | No | Sent as `X-Dev-Member`, debug builds only. |
| `AMAR_APP_VERSION` | No | Defaults to `1.0.0`. |
| `AMAR_AI_GATEWAY_URL` | No | HTTPS URL of the AI gateway used by the in-app assistant. |

The Telegram bot has its own `bot/env/bot.json` (`TELEGRAM_BOT_TOKEN`, `AMAR_PROJECT_KEY`, `OPENROUTER_API_KEY`, optional `AI_MODEL`). AI model keys live only on the gateway and the bot host, never in the mobile app.

Rules for everyone on the team:

- Real keys live only in `env/dev.json`, which is git-ignored. Only `env/dev.example.json` is committed.
- Tokens live only in `flutter_secure_storage`.
- Keys, tokens, OTP codes and passwords never appear in code, docs, logs, screenshots or chat.
- If a secret reaches Git or a shared place even once, treat it as compromised and ask for a key rotation.

---

## Engineering conventions

- **No hardcoded values.** Colors, sizes, strings, durations, endpoints and headers come from constants, theme tokens or ARB files.
- **One widget, one file.** UI parts are small custom widgets, not long inline trees.
- **Controllers stay UI-free.** No `BuildContext` and no widgets inside controllers.
- **One networking path.** No extra `Dio` instances outside `core/network`.
- **Scope discipline.** Nothing is built that is not in the approved specification.
- **Commit messages** follow the Conventional Commits style, for example `feat: add OTP screen` or `fix: handle expired session`.

---

## Roadmap

| Phase | Scope | Status |
|---|---|---|
| 1. Foundation | Packages, theme, localization, constants, storage, network layer, bindings, routes, secret handling | Done |
| 2. Authentication and config | App config, customer OTP, profile setup, session guards | In progress (customer flow built) |
| 3. Customer | Catalog, addresses, cart, quote, orders, offers, tracking, notifications, profile, vendor application | Planned |
| 4. Driver | Sign-in, status, orders, transitions, location, cash and earnings | Planned |
| 5. Polish | UI states, performance, RTL and LTR review | Planned |
| 6. Quality assurance | Tests and analysis on Android and iOS | Planned |
| 7. AI assistant | In-app conversational search, chat forms, guided checkout, voice | Done |
| 8. Telegram bot | Ordering in Telegram, status alerts, Claude assistant and photo diagnosis | Done |

---

<div align="center">

Built by the AMAR team in Gaza.

</div>
