# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Next.js 16.1.4 application using the App Router architecture, React 19, TypeScript, and Tailwind CSS 4. The project uses the newer Tailwind CSS postcss plugin (`@tailwindcss/postcss`).

## Development Commands

### Running the development server
```bash
npm run dev
```
Opens on http://localhost:3000 with hot-reload enabled.

### Building for production
```bash
npm run build
```

### Running the production server
```bash
npm start
```

### Linting
```bash
npm run lint
```
Uses ESLint with Next.js configs for both core web vitals and TypeScript.

## Architecture

### App Router Structure
- Uses Next.js App Router (app directory) rather than Pages Router
- `app/layout.tsx`: Root layout with Geist font configuration (sans and mono variants)
- `app/page.tsx`: Home page component
- All routes follow the App Router file-based routing conventions

### Styling
- Tailwind CSS 4 with PostCSS plugin configuration
- Global styles in `app/globals.css`
- Uses CSS variables for theming (fonts defined in layout)
- Dark mode support via Tailwind's `dark:` variant

### TypeScript Configuration
- Path alias: `@/*` maps to root directory
- Strict mode enabled
- Target: ES2017
- Uses `next/font` for optimized font loading (Geist Sans and Geist Mono)

### ESLint
- Uses new flat config format (`eslint.config.mjs`)
- Configured with `eslint-config-next/core-web-vitals` and `eslint-config-next/typescript`
- Ignores: `.next/`, `out/`, `build/`, `next-env.d.ts`

## Project Conventions

- All components use TypeScript with `.tsx` extension
- Functional components with React Server Components by default (App Router)
- Uses `next/image` for optimized image loading
- Metadata exported from page/layout files for SEO
