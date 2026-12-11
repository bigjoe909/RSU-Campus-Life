# RSU Campus Life

**Your campus. Your story.**

An independent virtual campus-life platform concept. This project is not
officially affiliated with Rivers State University.

## Stack

- React and TypeScript, built with Vite
- Three.js for the interactive 3D campus room
- Tailwind CSS for utility-first styling
- ESLint and TypeScript project references for code-quality checks
- Supabase authentication and database integration use local environment variables

## Requirements

- Node.js 26.14.0 (see `.nvmrc`) and npm

## Local development

```powershell
npm.cmd install
npm.cmd run dev
```

## Checks

```powershell
npm.cmd run typecheck
npm.cmd run lint
npm.cmd run build
```

To preview a production build locally, run `npm.cmd run preview` after
`npm.cmd run build`.

If PowerShell blocks the `npm.ps1` launcher, use the `npm.cmd` commands above.
If Node.js was just installed, restart VS Code so new terminals inherit the
updated user `PATH`.

## Source layout

- `src/components/` — shared UI components
- `src/features/` — feature-specific modules
- `src/layouts/` — reusable page layouts
- `src/lib/` — shared utilities and service integrations
- `src/types/` — shared TypeScript types
- `src/assets/` — local static assets

The Phase 2 landing page presents an illustrative concept and links between its
sections. Authentication, live campus data, social features, and virtual
currency are planned for later phases and are not live. No real student data or
real-money payments are used.

The Campus route includes an interactive Three.js room scene; drag to look
around. Overview, character, events, and the other app sections open inside the
in-world phone rather than replacing the room. Displayed activity, balances, and
notifications are illustrative UI only and are not connected to live services.

The Map control opens a separate draggable 3D game map inspired by Rivers State
University and Port Harcourt. Its landmarks are illustrative and the map is not
to scale.
