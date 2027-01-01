# React + Rspack Module Federation 2.0 Microfrontend

Demo workspace showing a React host and remote microfrontend connected with Rspack/Rsbuild and Module Federation 2.0.

## Repository Structure

- `host-app-rspack/` — Host shell application (`rsbuild.config.mjs`, `package.json`, `bun.lockb`, `src/App.jsx`).
- `remote-app-rspack/` — Remote microfrontend exposing federated modules (`rsbuild.config.mjs`, `package.json`, `bun.lockb`, `src/App.jsx`).

## Getting Started

Install dependencies and start the remote app first, then the host app (using `bun` or `npm`):

```bash
# Terminal 1 — Remote app
cd remote-app-rspack
bun install   # or: npm install
bun run dev   # or: npm run dev

# Terminal 2 — Host app
cd host-app-rspack
bun install   # or: npm install
bun run dev   # or: npm run dev
```

Check each app's `rsbuild.config.mjs` to review the configured ports and Module Federation remote/expose mappings.

## License

Licensed under the [MIT License](LICENSE).
