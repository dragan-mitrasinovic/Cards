<div align="center">

# Cards 🃏

**A cooperative card game for two players who can't talk to each other.**<br>
Sort 14 hidden cards into order together, guided only by where your partner puts theirs.

[![CI](https://github.com/dragan-mitrasinovic/Cards/actions/workflows/ci.yml/badge.svg)](https://github.com/dragan-mitrasinovic/Cards/actions/workflows/ci.yml)
![Go](https://img.shields.io/badge/Go-1.27-00add8?logo=go&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-22-dd0031?logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178c6?logo=typescript&logoColor=white)
![WebSocket](https://img.shields.io/badge/WebSocket-realtime-4b5563)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**[▶ Play it at cards.side-projects.online](https://cards.side-projects.online)**

<img src="docs/screenshots/gameplay.webp" alt="Placement phase: a face-down board, one of your own cards peeked, and the next card selected" width="900">

</div>

## How it plays

Each player is dealt 7 cards from a 40-card deck (four suits of 1 to 10). Together you place all 14 cards **face
down** on a shared board of 15 slots, taking turns. You can't see your partner's hand or any card on the board,
only which slots are taken. When every card is down, they're revealed left to right. You both win if they're in
order (♥ < ♠ < ♦ < ♣, then by number), and you both lose if a single card is out of place.

So the whole game is reading your partner: where they leave gaps, when they hurry and when they hold back. A few tools
help:

- **Turn order.** Before playing, each of you looks at your hand and says whether you want to go first, second, or
  don't mind. If you both want the same spot, you pick again; if neither of you minds, it's a coin flip.
- **Peek.** Click one of your own face-down cards to check what it is.
- **Pass.** Once per game, let your partner play twice in a row.
- **Swap.** Propose swapping any two face-down cards, at any time. Your partner must accept, and each of you gets
  one accepted swap per game. After placement there's one last swap round before the reveal.

## Screenshots

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/turn-order.webp" width="290" alt="Turn order"><br><sub>Deciding who goes first, with your hand in view</sub></td>
    <td align="center"><img src="docs/screenshots/swap-request.webp" width="290" alt="Swap request"><br><sub>Your partner proposes a swap of two face-down cards</sub></td>
    <td align="center"><img src="docs/screenshots/reveal.webp" width="290" alt="Reveal"><br><sub>The reveal, with an emote from your partner</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/waiting.webp" width="290" alt="Waiting room"><br><sub>A room code and a link to share</sub></td>
    <td align="center"><img src="docs/screenshots/card-styles.webp" width="290" alt="Card styles"><br><sub>Six card styles</sub></td>
    <td align="center"><img src="docs/screenshots/win-dark.webp" width="290" alt="Win in dark theme"><br><sub>A win, in dark theme with the Nightfall style</sub></td>
  </tr>
</table>

## Features

- **No accounts.** Enter a name, create a room and share its 4-character code or link. Rematches keep the same
  room and partner.
- **Drag and drop or tap.** Drag a card from your hand onto a slot, or tap the card and then the slot. The most
  recent placement is highlighted, and your own cards on the board are marked.
- **Swaps you can see.** Proposed swaps highlight both cards and don't pause the game. Accepted swaps stay marked
  for the rest of the game.
- **A real reveal.** Cards flip one at a time, left to right, then the result and a "Play Again" button appear.
- **Emotes, not chat.** "Wow", "Well Played" and "Interesting" are the only ways to talk, so the no-talking rule
  still holds.
- **Survives bad connections.** A dropped player has 30 seconds to come back, and reloading the page rejoins the
  same game exactly where it was. Your partner sees when you're away and when you're back.
- **Looks how you like.** Six card styles (Basic, Royal, Ocean, Ember, Nightfall, Cyber), light and dark themes that
  follow your system until you choose, and a smaller two-row board on phones.

## Engineering highlights

- **The server is the referee.** All rules live in a Go state machine (`game.go`) that does no I/O and is unit tested
  on its own. Handlers validate each message, change the game under the room's lock, release it, and only then
  broadcast, so a slow client never blocks the room.
- **Hidden cards stay hidden.** Clients are never told face-down values: a placement is broadcast as "slot 6, player
  2", a peek answer goes only to that card's owner, and values are sent to both players only at the reveal. Reading
  the network traffic can't help you cheat.
- **Robust real-time connections.** Each connection has its own read and write goroutines, a buffered send queue
  that never blocks, a 4 KB message limit and ping/pong keepalive. The client reconnects with exponential backoff
  (0.5 s up to 5 s) and queues messages while offline. After a reconnect, the server replays the full state: hand,
  board, passes, swaps, any pending swap, and the current phase.
- **Fair randomness.** Shuffles are Fisher–Yates over `crypto/rand`. Room codes come from `crypto/rand` too, over an
  alphabet without look-alike characters (0/O, 1/I/L).
- **Rooms clean up after themselves.** Grace timers remove players who don't come back. Leaving ends the game at
  once so your partner can wait for someone new, empty rooms are removed, and a periodic sweep catches anything
  missed.
- **One small container.** The Go binary serves the Angular build (with SPA fallback), the `/ws` endpoint and
  `/health`, which reports the deployed commit, and it shuts down gracefully on SIGTERM. The three-stage Docker build
  ends in a non-root Alpine image. WebSocket origins can be restricted with `ALLOWED_ORIGINS`.
- **Modern Angular.** Standalone components with signals and `OnPush` change detection throughout, Angular CDK for
  drag and drop, and Tailwind CSS 4.
- **Tested and automated.** 117 Go test cases cover dealing, turn order, placement, passes, peeks, swaps, the win check
  and rooms, and 50 Vitest tests cover the WebSocket service, the components and theming. CI runs `go vet`, both test
  suites and the production build, builds the Docker image and waits for its health check. Dependabot updates wait
  out a cooldown, and minor/patch updates merge themselves once CI passes, which deploys them.

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | Angular 22 (standalone components, signals), Angular CDK drag and drop, Tailwind CSS 4, RxJS |
| Backend | Go 1.27, standard library `net/http`, gorilla/websocket, `log/slog` |
| Protocol | JSON messages over a single WebSocket per player |
| Tooling | TypeScript (strict), Vitest, `go test` |
| Delivery | Docker (multi-stage, non-root, health check), GitHub Actions, Dependabot, Coolify |

## Architecture

```mermaid
flowchart LR
  A[Player 1<br>Angular app] <-->|JSON over WebSocket| C1[Client<br>read and write pumps]
  B[Player 2<br>Angular app] <-->|JSON over WebSocket| C2[Client<br>read and write pumps]
  C1 --> H[Message handlers<br>validate · apply · broadcast]
  C2 --> H
  H --> R[Room<br>players · reconnect grace · rematch]
  R --> G[Game<br>pure rules state machine]
  RM[Room manager<br>codes · cleanup sweep] --> R
```

The game moves through these phases. Every transition is decided by the server:

```mermaid
stateDiagram-v2
  direction LR
  [*] --> Lobby
  Lobby --> TurnOrder: second player joins
  TurnOrder --> TurnOrder: both want the same spot
  TurnOrder --> Placement
  Placement --> Swap: all 14 cards placed
  Swap --> Reveal: both swap turns done or skipped
  Reveal --> GameOver
  GameOver --> TurnOrder: both choose Play Again
```

```
server/
  main.go           HTTP server: /ws, /health, static SPA, origin check, graceful shutdown
  client.go         one per connection: read/write pumps, keepalive, message dispatch
  handlers.go       one handler per message type; reconnect state replay
  game.go           the rules: deck, deal, turn order, placement, passes, peeks, swaps, win check
  room.go           rooms and room codes, reconnection grace period, cleanup
  messages.go       JSON message types for both directions
src/app/
  home/             create or join a room
  game/             game screen: turn order, board, hand, swap phase, reveal, game over, emotes
  shared/           WebSocket service, game state (signals), message types, theme and card style
docs/PLAN.md        design decisions and the implementation plan
Dockerfile          Angular build → Go build → Alpine runtime
```

## Getting started

Requires Go 1.27 and Node.js 26.

```bash
npm ci

# Terminal 1: game server on :8080
cd server && go run .

# Terminal 2: Angular dev server on :4200, proxying /ws to :8080
npm start
```

Open http://localhost:4200 in two windows (one of them private) and play against yourself.

```bash
cd server && go test ./...      # Go tests
npx ng test --watch=false       # Vitest tests

docker build -t cards . && docker run -p 8080:8080 cards   # production image on :8080
```

| Variable | Default | Meaning |
|---|---|---|
| `PORT` | `8080` | HTTP port |
| `ALLOWED_ORIGINS` | *(empty)* | Comma-separated origins allowed to open a WebSocket. Empty allows all, for development. |

## License

[MIT](LICENSE)
