# AGENTS.md

## Cursor Cloud specific instructions

This is **Alte Couture**, a React 17 fashion landing page bootstrapped with Create React App. It is a single front-end app with no backend, database, or external services.

### Commands

All standard commands are in `package.json` scripts:

- **Dev server:** `npm start` (port 3000, hot-reload)
- **Build:** `npm run build`
- **Lint:** `npx eslint src/`
- **Tests:** `npm test` (no test files exist currently; use `--passWithNoTests` to avoid exit code 1)

### Notes

- The project has no `.nvmrc`; Node 18+ works fine.
- There are no environment variables or secrets required.
- `caniuse-lite` outdated warning is cosmetic and can be ignored.
