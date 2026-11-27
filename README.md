# silpakorn-ai

![Banner: three easels with a blank canvas, a mustard canvas with a speech bubble and a red canvas, and a paintbrush](docs/banner.png)

A Next.js starter site with three placeholder pages for a planned AI chatbot.

Portfolio: https://suphanut.pages.dev

## What it does

- Serves three static pages with the Next.js App Router:
  - `/`: the home page, titled "Welcome to AI Chatbot with LangChain & Next.js".
  - `/about`: an "About Us" placeholder page.
  - `/contact`: a "Contact Us" placeholder page.
- Loads the Geist and Geist Mono fonts with `next/font`.
- Sets light and dark colours in `src/app/globals.css` from the system colour scheme.

## Why

The package name (`aichatbot-langchain-nextjs`) and the home page title show that
the project is the start of an AI chatbot built with LangChain and Next.js.
No file in the repository states more about its purpose.

## Tech stack

- Next.js 15.5 (App Router)
- React 19.1
- TypeScript 5
- Tailwind CSS 4 (through PostCSS)
- ESLint 9 with `eslint-config-next`

## How to run

You need Node.js 18.18 or later, which Next.js 15 requires, and npm.
The app reads no environment variables.

1. Install the dependencies from `package-lock.json`:

   ```bash
   npm ci
   ```

2. Start the development server:

   ```bash
   npm run dev
   ```

3. Open `http://localhost:3000` in a browser.

To make and serve a production build:

```bash
npm run build
npm run start
```

To check the code with ESLint:

```bash
npm run lint
```

## Example

With the development server running, request the about page:

```bash
curl -s http://localhost:3000/about | grep -o "<h1>[^<]*</h1>"
```

The output is `<h1>About Us</h1>`.

## Limits

- The project has no chatbot, no AI model calls and no LangChain dependency yet.
  Only the page title and package name refer to them.
- The pages contain placeholder text only. They have no links to each other.
- The page metadata still uses the create-next-app defaults
  ("Create Next App").
- The pages use no Tailwind utility classes yet.
- The project has no tests.

## Licence

This repository has no licence file, so default copyright applies.
