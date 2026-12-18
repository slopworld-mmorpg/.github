<div align="center">
  <img src="https://raw.githubusercontent.com/slopworld-mmorpg/slopworld/master/public/assets/ui/slopworld-crest.png" alt="SlopWorld crest" width="160" />

  <h1>SlopWorld MMORPG</h1>

  <p>
    <strong>AI Native MMORPG.</strong> Play the game. Prompt the experience.
  </p>

  <p>
    <a href="https://github.com/slopworld-mmorpg/slopworld">slopworld</a> ·
    <a href="https://github.com/slopworld-mmorpg/slopworld/blob/master/docs/getting-started.md">Getting started</a> ·
    <a href="https://github.com/slopworld-mmorpg/slopworld/blob/master/docs/gameplay.md">Gameplay</a> ·
    <a href="https://github.com/slopworld-mmorpg/slopworld/blob/master/docs/architecture.md">Architecture</a>
  </p>
</div>

## About

SlopWorld is a persistent browser MMORPG inspired by the classic era of
Ragnarok Online, MU Online and Tibia, with an original world, art and
mechanics. It runs entirely in the browser: no client install, no launcher.

The stack is Colyseus 0.18 authoritative rooms (fixed 30 Hz timestep, client
prediction, lag compensation) on the server, PixiJS 8 isometric rendering on
the client, PostgreSQL persistence, and strict TypeScript throughout.

## Projects

| Repository | Description | Visibility |
|---|---|---|
| [slopworld](https://github.com/slopworld-mmorpg/slopworld) | The game: server, client, assets, docs | Private |

## Tech stack

- **Server**: Node.js 24+, Colyseus 0.18, Express, PostgreSQL 16 (or JSON file backend), Redis (optional, multi-process presence)
- **Client**: PixiJS 8, TypeScript strict, Vite
- **Shared**: deterministic movement (`stepWorldEntity`), A* pathfinding, pure combat/loot/trading/crafting math
- **Infra**: Docker Compose (postgres + redis), GitHub Actions CI

## Quick start

```bash
git clone git@github.com:slopworld-mmorpg/slopworld.git
cd slopworld
npm install
npm run dev        # http://localhost:2567
```

For PostgreSQL end to end:

```bash
npm run dev:all    # docker compose up (postgres, redis) + migrate + dev server
```

See the [getting started guide](https://github.com/slopworld-mmorpg/slopworld/blob/master/docs/getting-started.md)
for controls, Docker setup and environment variables.

## Contributing

- English only, everywhere: chat, code, commits, docs, UI copy
- Conventional Commits: `feat(scope): ...`, `fix(scope): ...`
- Branches: `feature/...`, `fix/...`, `docs/...`, `refactor/...`
- Green gates before review: `npm run typecheck`, `npm test`, `npm run lint`
- PRs welcome; the user merges. See `AGENTS.md` in the repo for full rules.

## License

MIT. See [LICENSE](https://github.com/slopworld-mmorpg/slopworld/blob/master/LICENSE).
