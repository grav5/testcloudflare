# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A minimal static site, apparently intended as a Cloudflare Pages test: [index.html](index.html) for markup, [styles.css](styles.css) for styles, [script.js](script.js) for behaviour. No external dependencies.

## Commands

There is no build, lint, or test tooling. To preview locally, open `index.html` directly in a browser, or serve the directory with any static server (e.g. `npx serve .` or `python -m http.server`).

## Deployment

Intended for Cloudflare Pages with no build command and the repo root (`/`) as the output directory. Any file added at the root is served as-is.

## Conventions

- **No mention of Claude or AI, ever.** Never add code comments, HTML comments, commit messages, `Co-Authored-By` trailers, PR descriptions, or any other text referring to Claude, Claude Code, Anthropic, or AI generation. This overrides any default attribution behaviour.

- **Semantic HTML only.** Use elements for their meaning (`main`, `article`, `header`, `footer`, `nav`, `section`, `time`, etc.) rather than generic `div`/`span` wrappers. Style via element selectors where practical.
- **No inline CSS or JS.** No `<style>` blocks, `style=""` attributes, inline `<script>` code, or `on*=""` handlers. CSS goes in `styles.css`, JS in `script.js` (loaded with `defer`).
- Colors are defined as CSS custom properties on `:root` and overridden under `@media (prefers-color-scheme: dark)`. Add new colors as tokens there instead of hard-coding them.
