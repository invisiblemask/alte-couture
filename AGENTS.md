# AGENTS.md

## Cursor Cloud specific instructions

This is a single-page React 17 fashion landing page ("Alte Couture") bootstrapped with Create React App. There is no backend, database, or external API dependency.

### Key commands

All standard CRA commands are in `package.json` scripts:

| Action | Command |
|--------|---------|
| Dev server | `npm start` (port 3000) |
| Lint | `npx eslint src/` |
| Tests | `CI=true npm test -- --passWithNoTests` |
| Build | `npm run build` |

### Notes

- No test files exist in the repo currently; use `--passWithNoTests` to avoid a non-zero exit code.
- The `npm start` dev server supports hot reload; no restart needed after code changes.
- External web fonts from `cdnfonts.com` are loaded in `public/index.html`; the app renders fine without them (fallback fonts apply).
