# Repository Guidelines

## Project Structure

This is a React 19 single-page app built with Vite and Tailwind CSS. The application and its state management live in `src/main.jsx`; global styles and Tailwind directives are in `src/styles.css`. `index.html` is the Vite document shell. Static assets, including the favicon and web app manifest, belong in `public/`. Vite, Tailwind, and PostCSS settings are in the root configuration files. GitHub Pages deployment is defined in `.github/workflows/deploy.yml`; the Vite base path is configured for `/Gym-Progress-Tracker/`.

## Build and Development Commands

- `npm install` installs dependencies (use `npm ci` for a clean lockfile-based install).
- `npm run dev` starts the local Vite server at `http://127.0.0.1:5173/`.
- `npm run build` creates the production site in `dist/`.
- `npm run preview` serves the production build locally for a quick manual check.

## Code Style

Use four spaces for JSX/JavaScript indentation, double quotes for JavaScript strings, and semicolons. Keep React components in PascalCase and local variables/functions in camelCase. Keep workout data and UI behavior in the existing `src/main.jsx` module unless a change clearly warrants a focused component or module. Use Tailwind utility classes for styling and follow the existing dark-mode conventions. There is no formatter or linter configured; keep changes consistent with nearby code.

## Testing

No automated test framework or test script is currently configured. For UI or behavior changes, run `npm run build` and manually check the affected flow in `npm run dev` or `npm run preview`. Verify responsive behavior when changing layout, and check that localStorage data continues to load and save when changing persistence logic.

## Commits and Pull Requests

Recent commits use short, imperative descriptions such as `Add app favicon` and `Add GitHub Pages deployment`. Follow that style and keep each commit focused. Pull requests should explain the user-visible change, list relevant manual checks, link related issues when available, and include screenshots for visual changes. Ensure the production build succeeds before requesting review.

## Configuration and Data

Workout information is stored in browser `localStorage`; do not add credentials or private user data to the repository. Keep the Vite `base` path aligned with the GitHub repository name so Pages assets resolve correctly. Static assets referenced from HTML should use Vite's `%BASE_URL%` placeholder where needed.
