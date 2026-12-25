# CHRONOS — GitHub Copilot Project Instructions

This document defines the product concept, architecture, engineering conventions, and implementation priorities for the CHRONOS mobile game. Treat it as the primary project context when generating or modifying code.

**Current status:** Greenfield project. Most gameplay numbers are provisional and must be configurable rather than hard-coded.

## 1. Product overview

CHRONOS is an asynchronous, online, mobile strategy/collection game about time travel and competing interpretations of history.

Players belong to one of two opposing factions:

- **Continuum** seeks to preserve historical stability and reduce or control temporal entropy.
- **Paradox** seeks to disrupt history, introduce anomalies, and increase temporal entropy.

Neither faction should be portrayed as unambiguously good or evil. Continuum can lead to stagnation; Paradox can create uncontrolled change.

Players manipulate a shared timeline by performing actions on historical objects and events. Examples include moving an object to another year, accelerating or delaying its appearance, destroying it, duplicating it, restoring it, or protecting it.

The game is asynchronous. Players may log in a few times per day and perform a small number of meaningful actions. It is not a real-time MMO and does not require continuous player-position synchronization, physics simulation, or a 3D game server.

The central experience is a shared, evolving history: players see the consequences and traces of other players' actions, but should not automatically know who performed each action.

Working title: **CHRONOS: Entropy**.

## 2. Core gameplay concepts

### 2.1 Shared timeline

- Every season has a shared timeline.
- Timeline objects have canonical historical properties and season-specific rules.
- Players submit actions against timeline objects.
- The backend validates every action and calculates all authoritative results.
- Players can see the current timeline state and appropriate historical traces.
- Concurrent actions against the same object must be handled safely.

### 2.2 Entropy and world state

Entropy is not merely a score. It may affect world conditions, anomalies, action costs, events, and object properties.

Potential world metrics include temporal entropy, timeline stability, historical coherence, technological development, and anomaly level. The exact metrics and formulas are game-design configuration, not constants scattered through application code.

### 2.3 Factions and scoring

Actions may contribute to faction goals and individual progression. Continuum generally benefits from stabilizing or restoring history; Paradox generally benefits from destabilizing or changing history.

Actions that conflict with a player's faction may be allowed, but should not automatically grant faction rewards. Season scoring should distinguish team performance, individual contribution, and investigation/deduction performance.

Avoid hard-coding provisional point values. Store balance parameters in season configuration.

### 2.4 Seasons

A season may last approximately one week; this is a provisional design value. The gameplay rules remain broadly consistent, while each season can change available timeline objects, object properties, entropy values, objectives, costs, recipes and synergies, and special events.

Use a clear separation between:

- **Canonical timeline** — baseline historical data.
- **Season configuration** — active season's object availability, balance, rules, objectives, and recipes.
- **Player collection** — permanently unlocked objects, fragments, and discoveries.
- **Season state** — current shared timeline and season-specific player/guild progress.

Do not assume that an object permanently owned by a player is automatically available in every season.

### 2.5 Collection and crafting

Players collect fragments to unlock artifacts/objects. Fragments can come from missions, anomalies, season rewards, and discoveries. Some objects may require recipes or combinations of fragments.

Collection should have long-term value, while active-season availability and usage rules preserve balance. Avoid pay-to-win. Essential objects and competitive season resources must remain obtainable through gameplay.

### 2.6 Skills and specializations

Possible specializations:

- **Chronotechnician** — timeline manipulation and object operations.
- **Analyst** — investigation and evidence analysis.
- **Saboteur** — disruption and concealment.
- **Guardian** — stabilization, restoration, and protection.

Skills should create different play styles without making established players unbeatable by newcomers. Prefer unlocking options and play styles over large raw-stat bonuses.

### 2.7 Investigations and exposing players

Players may collect evidence and spend investigation tokens to identify suspected opponents or reveal information.

Potential evidence stages:

- **Trace** — an action occurred.
- **Profile** — multiple traces may be linked.
- **Evidence** — sufficient information to make a formal accusation.

Avoid random accusations with no evidence. False leads may exist as controlled game mechanics. Exact token limits, rewards, and penalties are provisional and must be configurable.

### 2.8 Guilds and cooperative missions

Guilds are social groups within a faction. They may coordinate missions, research, timeline operations, artifact discovery, and investigations.

Possible mission categories: exploration and anomaly discovery; intelligence and investigation; timeline operations; defense and protection; research and crafting.

Guilds should contribute meaningfully without being able to decide the entire season independently. Guild progression should primarily unlock new possibilities, not provide overwhelming percentage-based power bonuses.

### 2.9 Monetization

Use a free-to-play model without pay-to-win. Appropriate candidates include character and artifact cosmetics, visual effects, profile frames and titles, faction/guild emblems, guild headquarters customization, and cosmetic season pass rewards.

Do not sell direct competitive advantages such as extra investigation-token limits, increased faction power, or exclusive essential season objects. Keep payment validation and entitlement grants server-side. Never trust a purchase claim sent by the mobile client.

## 3. Technology decisions

### Mobile client

- Flutter and Dart; Android first, while keeping the architecture compatible with a future iOS release.
- Riverpod for state management, go_router for navigation, and Dio for HTTP API calls.
- Freezed and json_serializable for typed models.
- Firebase Cloud Messaging for push notifications; Firebase Crashlytics and Analytics where appropriate.

The client is responsible for presentation, input, local UI state, and calling the backend. It is not authoritative for game rules, costs, scoring, inventory grants, or timeline outcomes.

### Backend

- Python, FastAPI, and Pydantic for request/response validation.
- Firebase Admin SDK for token verification and trusted Firebase operations.
- pytest for automated tests.
- Docker container deployed to Google Cloud Run.

Keep the backend as a modular monolith initially. Do not introduce microservices without a demonstrated scaling or ownership need.

### Firebase / Google Cloud

Initial platform:

- Firebase Authentication — identity and sign-in.
- Cloud Firestore — primary document database.
- Firebase Cloud Messaging — push notifications.
- Firebase App Check — additional protection against unauthorized clients.
- Cloud Run — Python/FastAPI backend.
- Cloud Scheduler — scheduled season and maintenance jobs.
- Cloud Logging and Monitoring — operational visibility.
- Cloud Storage — media assets if needed.
- Firebase Analytics and Crashlytics — product analytics and crash reporting.

Start without Redis and without PostgreSQL. Reconsider additional infrastructure only when measured requirements justify it.

## 4. Architecture principles

### 4.1 Server-authoritative game logic

The backend is the source of truth. The client may send an intent such as:

```json
{
  "objectId": "quantum_engine",
  "action": "MOVE_TO_YEAR",
  "targetYear": 1900,
  "requestId": "client-generated-unique-id"
}
```

The client must not submit authoritative values such as entropy delta, energy cost, score awarded, inventory quantity granted, faction result, or success/failure outcome. The backend calculates these values from trusted season configuration and current game state.

### 4.2 Idempotency

Every mutating client request should include a unique request/idempotency ID. The backend must ensure retries do not apply the same action twice. Store or otherwise reliably track processed request IDs and return the original result for duplicate requests.

### 4.3 Concurrency

Multiple players may act on the same timeline object at nearly the same time. Use Firestore transactions or an equivalent safe consistency mechanism for critical updates. Consider object version numbers / optimistic concurrency. Define deterministic conflict rules.

Do not implement read-modify-write sequences outside a transaction when correctness depends on the value remaining unchanged.

### 4.4 Event history

Treat timeline actions as immutable events. An event should record enough information to audit and reproduce the change, for example: event ID, season ID, actor/player ID, object ID, action type, source and target year where relevant, server timestamp, calculated costs and effects, resulting object version, and outcome/status.

Do not allow clients to create arbitrary authoritative event documents directly. The current timeline state is a materialized/current view. Event history is the audit trail. Design retention and archival policies before event volume becomes large.

### 4.5 Trust boundaries and security

- Verify Firebase Authentication ID tokens on every protected API request.
- Use Firebase Admin SDK only on trusted server infrastructure.
- Never embed service-account credentials in the Flutter app.
- Apply Firestore Security Rules that deny direct client writes to authoritative game state.
- Prefer routing all game mutations through FastAPI.
- Validate ownership, faction, season status, action permissions, resource balances, cooldowns, and limits server-side.
- Apply rate limiting and abuse controls.
- Avoid exposing private player information or hidden faction/identity information.
- Do not trust client timestamps; use server timestamps.
- Protect against replay, duplicate requests, multi-account abuse, and automated farming.

### 4.6 Cost-conscious design

The game is asynchronous and has relatively few actions per player. Optimize for simple, efficient request/response operations.

- Do not poll the entire timeline continuously. Read only the documents needed for a screen or action.
- Avoid unbounded Firestore queries and large documents. Paginate event histories and mission lists.
- Avoid a single globally hot document updated by every player. Aggregate faction/season statistics in controlled batches or partitioned counters where appropriate.
- Use push notifications for important events rather than frequent polling.
- Measure Firestore reads/writes, Cloud Run CPU/memory, request latency, and egress.
- Do not add Redis, Kafka, Kubernetes, or microservices preemptively.

## 5. Suggested Firestore data model

This is a starting point, not a rigid schema. Keep documents small and avoid deeply nested arrays that grow without bounds.

```text
players/{playerId}
  profile
  factionId
  createdAt
  status

players/{playerId}/progression/{progressionId}
  xp
  specialization
  skills

players/{playerId}/inventory/{itemId}
  unlockedAt
  fragmentCount
  metadata

seasons/{seasonId}
  status
  startsAt
  endsAt
  configurationVersion

seasons/{seasonId}/timeline/{objectId}
  currentYear
  state
  version
  updatedAt

seasons/{seasonId}/events/{eventId}
  actorId
  objectId
  action
  parameters
  calculatedEffects
  createdAt
  resultingVersion

seasons/{seasonId}/playerScores/{playerId}
  factionId
  individualScore
  contribution
  updatedAt

guilds/{guildId}
  factionId
  name
  emblem
  createdAt

guilds/{guildId}/members/{playerId}
  role
  joinedAt

guilds/{guildId}/missions/{missionId}
  type
  status
  progress
  rewards
  expiresAt

seasons/{seasonId}/investigations/{investigationId}
  investigatorId
  evidence
  targetId
  status
  createdAt
```

Important modeling notes:

- Do not store an unlimited event history inside a single player or timeline document.
- Do not store all guild members in one ever-growing array.
- Do not expose hidden faction or player identity fields through public queries.
- Use season-scoped paths for temporary state and separate permanent player data.
- Keep canonical timeline data and season configuration separate from mutable season state.
- Use stable IDs for objects, seasons, missions, recipes, and events.
- Use server timestamps and explicit schema/configuration versions.

## 6. API conventions

Use versioned REST endpoints, for example:

```text
GET    /api/v1/me
GET    /api/v1/seasons/active
GET    /api/v1/seasons/{seasonId}/timeline
POST   /api/v1/seasons/{seasonId}/timeline/actions
GET    /api/v1/me/inventory
GET    /api/v1/me/progression
GET    /api/v1/guilds/{guildId}
POST   /api/v1/guilds/{guildId}/missions/{missionId}/contribute
POST   /api/v1/investigations
GET    /api/v1/rankings/{seasonId}
```

- Use typed Pydantic request and response models.
- Return consistent error structures and suitable HTTP status codes. Validate all inputs.
- Include request IDs for mutating operations.
- Do not expose Firestore document structures directly as public API contracts. Keep API DTOs separate from persistence models.
- Document endpoints with OpenAPI.
- Use pagination for potentially large result sets.

## 7. Python code quality

- Use type hints throughout. Prefer small, testable functions.
- Keep business rules in `game/` or domain services, not in FastAPI route handlers.
- Keep Firestore access behind repository interfaces. Keep external Firebase/Google Cloud calls behind service adapters where practical.
- Use dependency injection for repositories and services.
- Use structured logging; do not log secrets or sensitive player data.
- Use environment variables / Secret Manager for configuration and secrets.
- Pin and regularly update dependencies.
- Run formatting, linting, type checking, and tests in CI.

Suggested tools: Ruff for linting and formatting; pytest and pytest-asyncio for tests; mypy or pyright for static type checking; pre-commit for local quality checks.

## 8. Suggested repository layout

A monorepo is suitable for the initial project:

```text
chronos/
├── .github/
│   └── copilot-instructions.md
├── mobile/
│   └── Flutter application
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── api/
│   │   ├── core/
│   │   ├── domain/
│   │   ├── game/
│   │   ├── repositories/
│   │   ├── services/
│   │   └── schemas/
│   ├── tests/
│   ├── Dockerfile
│   └── pyproject.toml
├── firebase/
│   ├── firestore.rules
│   ├── firestore.indexes.json
│   └── firebase.json
├── docs/
│   ├── game-design.md
│   ├── architecture.md
│   └── data-model.md
└── README.md
```

If the repository is split later, preserve the same logical boundaries.

## 9. Development priorities

Implement in small vertical slices. Keep the application runnable after each step.

### Phase 1 — Foundation

- Create Flutter application and FastAPI backend.
- Configure Firebase project and Authentication.
- Configure Firestore and restrictive Security Rules.
- Deploy a minimal health-check API to Cloud Run.
- Verify Firebase ID token validation from the backend.
- Add CI for tests and static checks.

### Phase 2 — First playable loop

- Create a development season with a small fixed set of timeline objects.
- Show the timeline in Flutter.
- Allow a player to select an object and submit one action.
- Validate and process the action on the backend.
- Persist an immutable event and update the timeline state safely.
- Display the result to the player.
- Add tests for invalid actions, duplicate requests, and concurrent actions.

### Phase 3 — Factions and seasons

- Add faction selection and configurable faction objectives.
- Add season lifecycle and scheduled jobs.
- Add faction and individual scoring and basic rankings.

### Phase 4 — Collection and progression

- Add fragments and permanent unlocks, recipes and crafting, XP and specializations.
- Ensure all rewards are granted server-side.

### Phase 5 — Social systems

- Add guilds and membership, cooperative missions, investigation evidence and accusations, and push notifications.

### Phase 6 — Monetization and production hardening

- Add cosmetic store and season pass, and integrate platform purchase validation.
- Add abuse prevention, rate limits, operational dashboards, backups, and incident procedures.
- Run load tests using realistic action/read patterns before scaling.

## 10. Testing requirements

At minimum, test:

- Valid and invalid timeline actions.
- Faction-specific scoring and season-specific object availability.
- Insufficient resources and expired or inactive seasons.
- Duplicate request IDs and simultaneous actions against the same object.
- Unauthorized access to another player's private data.
- Attempts to modify authoritative state directly from a client.
- Reward and inventory grant correctness.
- Scheduled season transitions.

Keep game-rule calculations deterministic and test them independently from Firebase and HTTP.

## 11. Instructions for GitHub Copilot

When generating code for this project:

- Follow this document unless a newer explicit project decision supersedes it.
- Do not invent or hard-code provisional game-balance numbers. Put them in versioned season configuration.
- Never trust the mobile client for game outcomes, resources, points, costs, timestamps, or rewards.
- Do not let the client write authoritative Firestore documents.
- Keep the backend modular; do not create microservices without a concrete reason.
- Prefer simple solutions appropriate for an asynchronous game with a small number of actions per player.
- Include tests for business rules and security-sensitive behavior.
- Do not add infrastructure or dependencies without explaining the need.
- Preserve backward compatibility of API contracts where practical; version breaking changes.
- If a requirement is ambiguous, state the assumption and keep the implementation configurable.
- Do not implement all future game systems at once. Work only on the requested vertical slice.
- Before changing the data model, explain migration and compatibility implications.

## 12. Open design decisions

The following are not yet finalized. Do not silently treat examples as approved game rules:

- Exact season duration.
- Exact entropy formula and thresholds.
- Exact action costs and cooldowns.
- Exact fragment counts and rarity thresholds.
- Exact investigation-token earning/spending rules.
- Whether guilds are permanent and how mission contribution is shared.
- Exact item usage limits per season.
- Final scoring formula.
- Final rules for revealing player identities and factions.

Keep these values in configuration and make the game engine easy to rebalance.

**Guiding principle:** Build a small, secure, server-authoritative asynchronous strategy game first. Keep the architecture simple, the game rules testable, and the season configuration flexible. Scale only in response to measured usage.
