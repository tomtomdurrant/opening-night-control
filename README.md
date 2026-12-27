# opening-night-control

Lightweight local HTTP control service built for live macOS show-control operations on the West End production *Opening Night*.

## What it does

Exposes a small local HTTP interface (`0.0.0.0:3000`) for booth operators to manage OBS playback/recording and machine state without switching windows during a live run:

- `GET /obs` — opens or reopens OBS directly into the `Recorded` scene
- `GET /stop` — stops OBS
- `GET /delete` — removes recorded foyer `.mkv` / `.mp4` files (two-step confirmation)
- `GET /shutdown` — shuts down the host machine (two-step confirmation)

Destructive endpoints require an explicit second press to confirm, preventing accidental triggers from a single button press or stream-deck hit during a show.

## Stack & running locally

Built with [Bun](https://bun.sh), [Elysia](https://elysiajs.com), and TypeScript (`src/index.ts`).

```bash
bun install
bun run dev
```
