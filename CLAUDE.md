# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A small static site (French, `fr-CA`). Everything served lives in [public/](public/): HTML pages, one shared [styles.css](public/styles.css), one shared [script.js](public/script.js). No external dependencies. Pages link to each other through a `<nav>` in the body's top `<header>`; when adding a page, add it to the nav on every page and mark the current one with `aria-current="page"`.

## Commands

There is no build, lint, or test tooling. To preview locally, serve `public/` with any static server (e.g. `npx serve public`), or run `npx wrangler dev` to emulate the Cloudflare setup.

## Deployment

Deployed as a Cloudflare **Workers** project (static assets only) via Workers Builds connected to GitHub. [wrangler.jsonc](wrangler.jsonc) sets the project name (`testcloudflare`, must match the Cloudflare project) and points assets at `./public`. Only files in `public/` are published; repo files like this one are not. Production deploys from `main`; pushes to other branches (e.g. `dev`) run `npx wrangler preview`, which fails unless `wrangler.jsonc` keeps its (empty) `"previews": {}` block. The `dev` preview is served at `https://dev-testcloudflare.frederic-c-gravel.workers.dev`.

## Conventions

- **No mention of Claude or AI, ever.** Never add code comments, HTML comments, commit messages, `Co-Authored-By` trailers, PR descriptions, or any other text referring to Claude, Claude Code, Anthropic, or AI generation. This overrides any default attribution behaviour.

- **Semantic HTML only.** Use elements for their meaning (`main`, `article`, `header`, `footer`, `nav`, `section`, `time`, etc.) rather than generic `div`/`span` wrappers. Style via element selectors where practical.
- **No inline CSS or JS.** No `<style>` blocks, `style=""` attributes, inline `<script>` code, or `on*=""` handlers. CSS goes in `styles.css`, JS in `script.js` (loaded with `defer`).
- Colors are defined as CSS custom properties on `:root` and overridden under `@media (prefers-color-scheme: dark)`. Add new colors as tokens there instead of hard-coding them.
