# DrawGuess — Real-Time Multiplayer Drawing & Word-Guessing Game

Full-stack Node.js/Express/Socket.io app. Vanilla HTML/CSS/JS on the frontend —
no build step required.

## Run it

```bash
npm install
npm start
```

Then open **http://localhost:3000**. To test multiplayer locally, open the
same URL in several tabs (or share your LAN IP / a tunnel like ngrok for
other devices).

Node 18+ recommended. No database — all state lives in server memory
(`Map`s in `server.js`), which is fine for a single-process deployment;
swap in Redis if you need to scale across multiple server instances.

## How it satisfies the spec

### 1. Rooms & teams
- First person to `createRoom` becomes **host** (`room.hostId`). The
  `Start Game` button (`#startGameBtn`) is only rendered enabled for the
  host — the server also re-checks `socket.id === room.hostId` on
  `startGame`, so a non-host can't force-start via devtools.
- Non-hosts see "⏳ Waiting for the host to start the game..." (`#nonHostWaiting`).
- Room codes are short (6 hex chars) and become a shareable link:
  `?room=<code>` — opening that link auto-fills the Join form.
- Teams are created with `createTeam`, joined with `joinTeam`. Team size is
  unbounded (`Set` of member socket ids) — tested conceptually for 60+
  players across many teams; the UI teams panel scrolls independently.
- If the host disconnects, the next connected player is silently promoted
  to host so the room doesn't get stuck.

### 2. Turn mechanics (all timers are server-authoritative)
Server drives a state machine per room:
`lobby → selecting(10s) → word_choice(10s) → drawing(45s) → guessing(15s) → round_end(5s) → (next team) ... → game_over`

- **Selecting**: server randomly picks a drawer from the current team,
  broadcasts an announcement + highlights them in the team list, and emits
  `yourTurnComing` **only to that socket**, which triggers a Web-Audio beep
  (and a vibration on supporting mobile devices) — no external asset needed.
- **Word choice**: 3 words are sent in the `roomState` payload, but the
  server only *includes* `wordOptions` in the snapshot sent to the drawer's
  own socket (`io.to(sid).emit(...)` per player) — everyone else's snapshot
  has an empty array, so they render "Drawer is choosing a word...". If no
  `chooseWord` arrives in 10s, the server auto-picks.
- **Drawing (45s)**: only the drawer's strokes are accepted
  (`socket.id !== room.currentDrawerId` is rejected server-side, not just
  hidden in the UI) and relayed via `socket.to(room.id).emit('draw', ...)`
  for near-zero-latency sync. The guess input is `disabled` for everyone
  during this phase.
- **Guessing (15s)**: input re-enables for non-drawers who haven't already
  guessed correctly. A synced countdown ring (`#timerRing`) is driven by a
  `phaseEndTime` timestamp from the server, so every client's timer agrees
  regardless of local drift.

### 3. Scoring
`pointsForElapsed()` in `server.js` implements the 14→1 sliding scale
(1 point lower per elapsed second, floor of 1 point up to the 15s mark, 0
after that), computed from the server's own `guessPhaseStartTime` — never
trusted from the client. Correct guessers are added to
`room.correctGuessers` and locked out of further guessing/points that
round; if the whole team (minus the drawer) has guessed, the round ends
early automatically.

### 4. Anti-cheat / state integrity
Everything that matters — secret word, phase, timers, scores, whose turn it
is, who already guessed — lives only in the `rooms` Map on the server.
Clients only ever receive a filtered, per-socket snapshot
(`roomSnapshot(room, socketId)`), so opening devtools network/WS traffic
never leaks the word to non-drawers.

### 5. UI/UX
- Dark/light toggle (persisted in `localStorage`) via a `data-theme`
  attribute and CSS variables.
- Team cards show live member lists, highlight the current drawer, and mark
  players who've already guessed correctly.
- Central canvas with brush color, brush size, eraser, and clear — clear is
  synced to everyone via `clearCanvas`.
- A synced circular countdown + phase pill + round counter sit above the
  canvas; a toast/announcement banner shows turn changes and word reveals;
  a scoreboard strip runs along the bottom; a game-over modal shows the
  final ranked scoreboard.

## Notable implementation choices / things to extend
- Word bank (`WORD_BANK`) is a small built-in list of ~65 easy/medium
  words — swap in a bigger list or a difficulty setting easily.
- One shared canvas per room (classic skribbl-style) — all teams watch the
  same drawer each turn, guess simultaneously, and only the drawer's own
  team scores off that round (guesses are still visible as chat to
  everyone). If you want simultaneous *parallel* drawing per team instead
  of one drawer at a time, split `room.state` per team.
- No persistence — restarting the server clears all rooms. Add Redis/a DB
  if you need rooms to survive restarts or to run multiple server
  processes behind a load balancer (Socket.io's Redis adapter is the
  standard fix for horizontal scaling of the 60+ concurrent players case).
