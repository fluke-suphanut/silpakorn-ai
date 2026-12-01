# silpakorn-ai

> A Next.js starter site with three placeholder pages for a planned AI chatbot, for developers who want to see where the project starts.

## Overview

This project is a Next.js App Router site with three static pages.
The package name (`aichatbot-langchain-nextjs`) and the home page title show that
the project is the start of an AI chatbot built with LangChain and Next.js.
No file in the repository states more about its purpose.

## Objectives

The home page title, "Welcome to AI Chatbot with LangChain & Next.js", and the package name are the only statements of the goal: an AI chatbot built with LangChain and Next.js.

## Key Features

- Serves three static pages with the Next.js App Router:
  - `/`: the home page, titled "Welcome to AI Chatbot with LangChain & Next.js".
  - `/about`: an "About Us" placeholder page.
  - `/contact`: a "Contact Us" placeholder page.
- Loads the Geist and Geist Mono fonts with `next/font`.
- Sets light and dark colours in `src/app/globals.css` from the system colour scheme.

## Architecture

```text
src/app/layout.tsx   root layout: fonts, globals.css, page metadata
  ├── src/app/page.tsx           -> /
  ├── src/app/about/page.tsx     -> /about
  └── src/app/contact/page.tsx   -> /contact
```

There are no API routes, no data store and no client-side state.

## System Workflow

1. The browser requests `/`, `/about` or `/contact`.
2. Next.js renders the page inside the root layout.
3. The page returns an `<h1>` and one `<p>` of placeholder text.

## Tech Stack

- Next.js 15.5 (App Router)
- React 19.1
- TypeScript 5
- Tailwind CSS 4 (through PostCSS)
- ESLint 9 with `eslint-config-next`

## Quick Start

You need Node.js 18.18 or later, which Next.js 15 requires, and npm.

1. Install the dependencies from `package-lock.json`:

   ```bash
   npm ci
   ```

2. Start the development server:

   ```bash
   npm run dev
   ```

3. Open `http://localhost:3000` in a browser.

## Configuration

The app reads no environment variables.
`next.config.ts` holds no options. `postcss.config.mjs` loads the `@tailwindcss/postcss` plugin.

## Usage

With the development server running, request the about page:

```bash
curl -s http://localhost:3000/about | grep -o "<h1>[^<]*</h1>"
```

The output is `<h1>About Us</h1>`.

## Project Structure

| Path | Purpose |
| --- | --- |
| `src/app/layout.tsx` | Root layout: fonts, global CSS and page metadata. |
| `src/app/page.tsx` | Home page (`/`). |
| `src/app/about/page.tsx` | About page (`/about`). |
| `src/app/contact/page.tsx` | Contact page (`/contact`). |
| `src/app/globals.css` | Tailwind import and light/dark colour variables. |
| `public/` | Default SVG icons from create-next-app. No page uses them. |
| `docs/` | Image assets for the repository. |
| `eslint.config.mjs` | ESLint config that extends `next/core-web-vitals` and `next/typescript`. |

## Testing & Evaluation

The project has no tests. To check the code with ESLint:

```bash
npm run lint
```

## Deployment

There is no deployment configuration in the repository. To make and serve a production build:

```bash
npm run build
npm run start
```

## Monitoring & Observability

The app has no logging, metrics or health endpoint.

## Security

The app reads no environment variables, has no API routes and takes no user input. `.gitignore` excludes `.env*` and `*.pem` files.

## Troubleshooting

- `npm ci` fails: check that Node.js is 18.18 or later, which Next.js 15 requires.
- `curl` to `http://localhost:3000` gets no answer: start the development server with `npm run dev` first.

## Known Limitations

- The project has no chatbot, no AI model calls and no LangChain dependency yet.
  Only the page title and package name refer to them.
- The pages contain placeholder text only. They have no links to each other.
- The page metadata still uses the create-next-app defaults
  ("Create Next App").
- The pages use no Tailwind utility classes yet.
- The project has no tests.

## Contributing

This is a personal project. Open an issue to report a bug or suggest a change.

## Documentation

This README is the only documentation.

Portfolio: https://suphanut.pages.dev

## License & Ownership

This repository has no licence file, so default copyright applies.

Maintained by fluke-suphanut.
