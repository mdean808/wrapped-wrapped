# AGENTS.md - Wrapped Wrapped

## Project Overview

A SvelteKit 2 application using Svelte 5, Tailwind CSS v4, and TypeScript. The
project aggregates and displays "wrapped" style statistics from various services
(Spotify, Discord, Claude, etc.).

**Tech Stack:**

- SvelteKit 2.49+ with Svelte 5.45+
- Tailwind CSS 4.1+ (via Vite plugin)
  - There is no `tailwind.config.js`. Config is in `src/routes/layout.css`
- TypeScript 5.9+ (strict mode)
- Bun (package manager)

**Requirements:**

- Always use Tailwind CSS, unless better options are available, a task is
  impossible to do in Tailwind CSS, or instructed otherwise.
- Always use lowercase on slides -- no uppercase letters.
- Run the `svelte-autofixer` MCP tool on all Svelte code you write, until no
  issues remain.
- Order imports: Svelte/SvelteKit, third-party, `$lib`, relative, then types.
- Name components in PascalCase and type files in lowercase.

## Build & Development Commands

```bash
# Install dependencies
bun install

# Development server (http://localhost:5173)
bun run dev

# Production build
bun run build

# Preview production build
bun run preview

# Type checking
bun run check              # Run once
bun run check:watch        # Watch mode

# Formatting
bun run format             # Auto-fix formatting
bun run lint               # Check formatting (no fix)
```

**Note:** No test framework is currently configured.
