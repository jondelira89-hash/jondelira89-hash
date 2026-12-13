# AIM Local Chat — System Design Showcase

A native mobile application scaffold for venue-based, geofenced chat. The
system combines foreground location sharing, server-verified venue membership,
and real-time room events while keeping authentication and spatial lookup on
the backend.

> This is a source-free architecture overview. The implementation is an early
> scaffold, not a production service. It requires operator-supplied Firebase
> configuration, a deployed gateway, and real venue polygons before use.

## Architecture

```mermaid
flowchart LR
    subgraph Clients
        iOS[SwiftUI iOS app]
        Android[Kotlin Android app]
        iOS --> Smooth[Foreground location sampling<br/>and Kalman smoothing]
        Android --> Smooth
    end

    Smooth -->|Firebase ID token + coordinates| API[TypeScript / Fastify API]
    API -->|Verify token and map Firebase UID| Auth[Firebase Authentication<br/>Firebase Admin SDK]
    API -->|Venue polygon lookup| DB[(PostgreSQL + PostGIS)]
    DB -->|GIST-indexed spatial query| API
    API -->|Verified venue and WebSocket endpoint| Clients
    Clients -->|Authenticated WebSocket events| Chat[Single-instance chat gateway]
    Chat -->|Presence, roster, intents, messages| Clients
    Chat -->|Profiles, blocks, account deletion| DB
    Chat -->|Retry queued identity deletion| Auth
```

The mobile clients smooth foreground location samples before sending them for
verification. The backend remains authoritative: it validates Firebase ID
tokens, maps verified Firebase identities to internal user IDs, and checks
coordinates against registered venue polygons. A PostGIS GIST index supports
the spatial lookup. The server verifies membership again on heartbeats before
keeping a user in a room.

The current chat roster and room presence are held in backend process memory.
The deployment therefore runs one backend instance; scaling horizontally
requires shared presence and cross-instance event routing. Messages are
broadcast to eligible room members but are not persisted as chat history.
Redis and gRPC are not part of the current implementation.

## Example API contracts

Examples use placeholders rather than live account, location, or venue data.
Authenticated requests carry a Firebase Authentication ID token.

### Verify a venue

`POST /api/v1/venues/verify`

```json
{
  "latitude": 0.0,
  "longitude": 0.0
}
```

The backend returns whether the coordinates fall inside a configured venue
and, when they do, the verified venue record. These coordinates are illustrative
only; production venue boundaries must be supplied by the operator.

### Join a room

After venue verification, the client connects to the configured secure
WebSocket gateway and sends:

```json
{
  "event": "ROOM_JOIN",
  "data": {
    "venue_id": "<verified-venue-uuid>",
    "current_intent": "platonic",
    "latitude": 0.0,
    "longitude": 0.0
  }
}
```

The server checks the coordinates again before adding the authenticated user to
the room. The `venue_id` and coordinates must match a real configured venue;
the example values are placeholders.

### Send a room message

```json
{
  "event": "MESSAGE_SEND",
  "data": {
    "message_body": "Hello from the room"
  }
}
```

The gateway derives the sender and venue from the authenticated connection,
then broadcasts the message to eligible members of that active room.

## Engineering trade-offs

- **Server-side geofence enforcement:** clients provide fresh coordinates, but
  the backend performs the authoritative polygon check for room joins and
  heartbeats.
- **Spatial index:** PostGIS `GEOGRAPHY` polygons and a GIST index support
  geographic containment lookups while expressing distance in meters.
- **Smoothed foreground location:** iOS and Android clients use a Kalman filter
  to reduce GPS jitter. Location collection is initiated by the user for nearby
  chat; the design does not rely on background tracking.
- **Single-instance real-time state:** in-memory WebSocket presence avoids
  introducing a distributed coordination dependency in the scaffold, but
  requires shared state and cross-instance routing before horizontal scaling.
- **No chat archive:** room messages are transient broadcasts, which avoids
  retaining conversation history in the current design.
- **Durable account deletion:** database deletion is committed with a retry
  record for Firebase identity removal, so a transient external-service failure
  does not prevent the account data cleanup from completing.

## Project status and deployment boundary

The project includes SwiftUI and Kotlin clients, a TypeScript/Fastify backend,
PostgreSQL/PostGIS schema and migrations, REST and WebSocket contracts, and
automated backend tests. It is not ready to deploy as a public service. Real
Firebase projects and app configuration, a trusted TLS-protected gateway,
production secrets, and verified venue polygons must be configured by the
operator. The documented backend is single-instance; scaling requires a shared
presence/event design first.
