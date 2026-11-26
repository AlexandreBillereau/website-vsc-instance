# website-vsc-instance

Landing page for [VSCode Instance Manager](https://github.com/AlexandreBillereau/vsc-instance), the desktop app that runs isolated VS Code / Cursor instances.

## Stack

AdonisJS 6 · Inertia.js · React 19 · TypeScript · Vite

```
inertia/
├── pages/         home, 404 and 500 pages
└── components/    hero, feature grid, detailed features, call to action, licence section
start/             AdonisJS routes and kernel
```

Server-side routing comes from AdonisJS; Inertia renders the React pages without a separate API.

## Run it

Requirements: Node.js 20+.

```bash
npm install
npm run dev   # http://localhost:3333
```

Create a `.env` file first:

```env
NODE_ENV=development
PORT=3333
HOST=localhost
LOG_LEVEL=info
SESSION_DRIVER=cookie
APP_KEY=   # generate with: node ace generate:key
```

Other scripts: `npm run build`, `npm run lint`, `npm run typecheck`, `npm test`.
