# Poe Editor App

The React app behind [Poe Markdown Editor](../../README.md), with live preview, Vim keybindings and text transformation pipelines. Documents are saved compressed in the URL, so there is no backend storage and no accounts.

## Development

Run these from the repository root:

```bash
npm install

npm run dev:app     # app dev server
npm run dev         # app and proxy together

npm run build       # build the app

npm test            # unit tests
npm run test:e2e    # E2E tests
```

From this package directory:

```bash
cd packages/app

npm run dev

npm run build

npm run lint
npm run lint:fix

npm run format

npm run test
npm run test:coverage
npm run test:e2e

npm run deploy      # manual deploy
```

## Deployment

Cloudflare Pages deploys the app on every push to `main`, with these build settings:

- Root Directory: `packages/app/`
- Build Command: `npm ci && npm run build`
- Output Directory: `dist`

To deploy by hand:

```bash
npm run deploy:app  # from the repo root
npm run deploy      # from this package directory
```

## Project structure

```text
packages/app/
├── src/
│   ├── components/     # React components
│   ├── hooks/          # Custom React hooks
│   ├── utils/          # Utility functions
│   ├── test/           # Test utilities
│   ├── App.tsx         # Main app component
│   ├── main.tsx        # Entry point
│   └── globals.css     # Global styles
├── public/             # Static assets
├── tests/              # E2E tests
└── dist/               # Build output
```

## Built with

- [React 19](https://react.dev/)
- [TypeScript](https://www.typescriptlang.org/)
- [Vite](https://vitejs.dev/)
- [Tailwind CSS v4](https://tailwindcss.com/)
- [Monaco Editor](https://microsoft.github.io/monaco-editor/)
- [Markdown-it](https://github.com/markdown-it/markdown-it) for Markdown parsing and rendering
- [LZ-String](https://pieroxy.net/blog/pages/lz-string/index.html) for compressing document state into the URL

MIT License © 2026 Paul Chiu
