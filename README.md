# Developer Soundtrack

Turns a GitHub repository's commit history into music. Play back a date range, or listen live as commits are pushed.

## How commits become sound

The same commit always produces the same notes.

| Commit | Music |
|---|---|
| Lines added | Pitch and length |
| Files changed | Volume and octave |
| Main language | Instrument |
| CI status | Scale: major for passing, minor for failing, dorian otherwise |
| Author | Stereo position, rhythm and colour |
| Late at night | More reverb |
| Merge commit | Echo |

## Features

- Play any repository you can access on GitHub
- Live mode, through a GitHub webhook
- Links to share a soundtrack
- WAV export, made in the browser

## Setup

Requires Node.js 24 and pnpm.

```sh
pnpm install
cp .env.example .env.local
pnpm dev
```

Then open <http://localhost:3000>.

| Setting | Needed for |
|---|---|
| `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET`, `NEXTAUTH_URL`, `NEXTAUTH_SECRET` | Signing in with GitHub |
| `TURSO_DATABASE_URL`, `TURSO_AUTH_TOKEN` | The database. The default is a local file. |
| `PUSHER_*`, `NEXT_PUBLIC_PUSHER_*` | Live mode |

## Development

```sh
pnpm test
pnpm typecheck
pnpm lint
pnpm build
```

Built with Next.js, Tone.js, D3 and Turso.
