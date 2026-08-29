# Repository Guidelines

## Project Structure & Module Organization

The repository currently contains project documentation only. As implementation is added, keep the React frontend in `client/` and the Express API in `server/`, matching the layout documented in `readme.md`.

- `client/src/`: React components, hooks, pages, and client utilities
- `client/public/`: static browser assets
- `server/`: Express entry point, routes, middleware, and services
- Tests: place near the code they cover as `*.test.js` or in a package-level `tests/` directory

Group code by feature where practical. Avoid importing server modules into the client package or committing generated build output and dependencies such as `dist/`, `build/`, or `node_modules/`.

## Build, Test, and Development Commands

No `package.json` files are committed yet. Once packages are scaffolded, run commands from the relevant package directory:

```bash
cd client && npm install    # Install frontend dependencies
cd client && npm run dev    # Start the React development server
cd client && npm run build  # Create the production frontend bundle
cd server && npm install    # Install backend dependencies
cd server && npm run dev    # Start Express with development reloading
npm test                    # Run tests when configured in that package
```

Keep these commands synchronized with each package's `scripts` and update `readme.md` when they change.

## Coding Style & Naming Conventions

Use two-space indentation, semicolons, and single quotes in JavaScript unless the configured formatter specifies otherwise. Prefer `const`, small functions, and async/await. Name React components in PascalCase (`LinkCard.jsx`), hooks with a `use` prefix (`useLinks.js`), and utilities or Express handlers in camelCase. Use lowercase route paths and descriptive REST nouns, such as `/api/links`.

Add ESLint and Prettier configurations with the first application code; run their package scripts before submitting changes.

## Testing Guidelines

Add automated tests with every behavior change. Use React Testing Library for UI behavior and a request-level tool such as Supertest for Express endpoints. Name tests after observable outcomes, and cover success, validation, and error cases. Document any required test environment variables.

## Commit & Pull Request Guidelines

The existing history uses a short, imperative commit subject (`Add project README`). Continue that pattern: one logical change per commit, with subjects such as `Add link creation endpoint`.

Pull requests should include a concise summary, testing performed, linked issues, and screenshots for visible UI changes. Note new environment variables, API changes, or migration steps explicitly. Never commit secrets or `.env` files; provide sanitized `.env.example` files instead.
