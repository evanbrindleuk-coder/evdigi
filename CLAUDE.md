# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

The marketing website for **ev·digi**, a video production and digital strategy studio (Kent & London, UK). It is a static, dependency-free, no-build site — plain HTML/CSS/JS files served as-is, deployed to Netlify.

## Repository structure

```
index.html                     Homepage (single file: all CSS in <style>, all JS in <script>)
content-intelligence/index.html  "Content Intelligence System" service page (same self-contained pattern)
showreel.mp4                   Hero background video for the homepage
llms.txt                       Structured summary of the business for AI answer engines (llms.txt convention)
```

There is no `package.json`, build tool, bundler, framework, or test suite. Each `index.html` is fully self-contained: markup, CSS (in a `<style>` block), and JS (in a `<script>` block at the end of `<body>`) all live in the one file. There is no shared CSS/JS file between the two pages — styles and scripts are duplicated per-page, so a change to shared visual language (colors, fonts, nav behavior) must be applied to **both** `index.html` and `content-intelligence/index.html` by hand.

## Development workflow

There is no build, lint, or test command — this is deliberate for a static site this size.

- **Preview locally**: open the HTML file directly in a browser, or serve the directory (e.g. `python3 -m http.server`) so relative paths and the Netlify form behave normally.
- **Deploy**: pushing to the repo's connected branch triggers a Netlify deploy (see the `data-netlify="true"` form attribute below). There is no CI pipeline in this repo.
- **Validate changes**: manually check the page in a browser at mobile/tablet/desktop widths — there are no automated visual or unit tests.

## Key conventions

### Design tokens
Both pages define CSS custom properties at the top of their `<style>` block (`--ink`, `--paper`/`--warm-white`, `--signal`, plus spectrum accent colors `--clay`, `--ochre`, `--teal`, `--plum`, `--coral`). The two pages use slightly different token names and values (e.g. homepage uses `--paper`, the Content Intelligence page uses `--warm-white`) — check the local token block before reusing a color rather than assuming parity across pages. Fonts are Google Fonts: Newsreader (serif, for emphasis/headings), Hanken Grotesk (body), IBM Plex Mono (`.mono` utility class, uppercase small labels).

### Vanilla JS patterns
All interactivity is hand-rolled with no dependencies, wrapped in an IIFE at the bottom of each file:
- Nav bar gets a `.scrolled` class past a scroll threshold (for the blurred background effect).
- Scroll-reveal animation via `IntersectionObserver` on elements with a `.reveal` (homepage) or `.fade-up` (Content Intelligence page) class — note the class name differs between pages.
- The homepage has a hand-built touch/swipe-capable carousel (`#workTrack`) for the work samples, and a video lightbox (`#lightbox`) that loads YouTube/Vimeo embeds into an iframe on click.

### Contact form
The homepage contact form (`#clarityForm`) submits via **Netlify Forms** (`data-netlify="true"`, hidden `form-name` input, honeypot field `bot-field`). The JS only intercepts submission to show an inline success state when previewing locally or on a Claude-hosted preview domain (checked via `location.hostname`/`location.protocol`) — real submissions on the live domain hit Netlify's form backend normally. Don't remove the hidden `form-name` input or the honeypot field; Netlify relies on them to bind and spam-filter the form.

### SEO / AI-answer-engine metadata
Both pages carry heavy `<head>` metadata: Open Graph/Twitter tags, JSON-LD structured data (`@graph` with `LocalBusiness`, `WebSite`, and `FAQPage` schema on the homepage), and custom `ev:*` meta tags aimed at LLM answer engines. `llms.txt` at the repo root mirrors this for the [llms.txt](https://llmstxt.org/) convention. When copy changes (services, pricing, clients, FAQ answers), keep these three in sync:
1. Visible page copy
2. The JSON-LD block in the relevant page's `<head>`
3. `llms.txt`

### Content facts to keep consistent
Client list, service names, and key facts (founded 1999, Kent/London, Signal Audit = fixed fee delivered in 2–3 weeks) appear in multiple places (visible copy, JSON-LD, `llms.txt`). Treat these as the source-of-truth facts for the business — don't invent new ones, and update all occurrences together if they change.
