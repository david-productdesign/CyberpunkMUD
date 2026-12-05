# CyberpunkMUD

A multiplayer text game (MUD) played over SSH, set in Sector 7, Kowloon Vertical.
README.md covers running, playing, limits and logs; PLAN.md is the original
Milestone 1 design (written for telnet and Node, both since replaced by SSH and Bun).

## Commands

```sh
bun install        # installs ssh2 only; bunfig.toml skips its optional native add-on
bun seed.js        # load world/*.json into mud.db (idempotent)
bun server.js      # SSH on 127.0.0.1:4022; connect with: ssh -p 4022 anyone@localhost
bun test           # package.json adds --timeout 60000; tests spawn a real server
```

Docker: `docker compose up --build -d`, then `ssh -p 4023 anyone@localhost`.
On macOS, Colima must be running first (`colima start`).

## Architecture

- `server.js` opens the database, loads the world, and builds one `ctx` object
  (`{ db, world, sessions, limits, throttles }`) that is passed to every command.
- `src/net/`: SSH listener, sessions, terminal input (echo, backspace, control-character
  filtering), ANSI colours, and the connection and rate limits.
- `src/game/`: login state machine, the command table in `dispatch.js`, and one module
  per feature (move, room, items, comm, trips, death).
- `src/db/`: `schema.sql` (applied on every open, so it must stay `IF NOT EXISTS`),
  prepared statements, players, and scrypt password hashing.
- SQLite is accessed through `node:sqlite` (`DatabaseSync`), which Bun provides.

## Conventions

- Plain ES modules, small functions, **no classes**. Sessions and the world are plain
  objects; commands are entries in a lookup table.
- The only runtime dependency is `ssh2`. Don't add more without asking.
- Comments explain *why* in full sentences; keep that style.
- Player-facing text keeps the in-world cyberpunk voice ("jacked in", "your deck").

## Working on the game

- **Adding a command:** write `cmdX(session, args, ctx)` in the relevant `src/game/` module,
  register it in `COMMANDS` in `dispatch.js` (order decides prefix matches), and update both
  the `HELP` lines in `comm.js` and the Playing table in README.md.
- **Output:** use `send()` to reply to the player who typed the command. Use `toRoom()` /
  `toAll()` (built on `sendInterrupt()`) for messages others didn't ask for. The actor
  usually gets their own wording and is excluded from the broadcast.
- **World content** lives in `world/*.json`, which is the source of truth. Never hand-edit
  rooms or item prototypes in the database. Re-run `bun seed.js` after editing. Seeded items
  carry a stable `spawn_key` so re-seeding never duplicates them or moves one a player holds.
- Rooms and prototypes are loaded into memory once at boot (`world.js`), so the server must be
  restarted to pick up world changes. Players, items and trips are read from SQLite live.
- Item `location` is `'room:<id>'` or `'player:<id>'`.
- **Security limits** live in `src/net/limits.js`. Env-tunable ones use `MUD_*` variables and
  must be documented in README's Limits table. Keep `test/limits.test.js` passing.

## Branches

- Do all work on the local `dev` branch, which tracks `origin/dev`. Check the current
  branch before editing and switch to `dev` if needed. Never edit `main` directly.
- Commit on `dev` only when asked.
- Push every commit on `dev` to `origin/dev` straight after making it, so GitHub always
  matches the local branch.
- Merge `dev` into `main` and push to the remote only after the changes have been tested
  locally and approved.

## Tests

`test/smoke.test.js` and `test/limits.test.js` seed a temporary database, spawn `server.js`
on port 0, and drive it with real `ssh2` clients. Run `bun test` before committing gameplay
or networking changes.

## Don't commit

`*.db`, `*.db-wal`, `*.db-shm`, and `ssh_host_*_key` (all git-ignored). Replacing the
host key makes every client warn that the server changed.
