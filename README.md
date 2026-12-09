# Hi, I'm João Victor Ferrari

**Full-Stack & AI Agent Developer.** I put AI agents to work in real businesses: browser, phone, voice, multi-model.
Founder and developer of Sócia, Computer Systems student at BCIT, based in Vancouver. Open to part-time and contract
roles in Vancouver and remote.

I also take freelance work: fast websites, custom systems and AI agent automation for small businesses. Work and prices:
[joaoferrari-dev.pages.dev](https://joaoferrari-dev.pages.dev)

## Sócia · [oisocia.com.br](https://oisocia.com.br)

One operations app for many small service businesses in Brazil: orders, cash, stock and the end of day close, for
places that still run on paper and WhatsApp. Built solo since July 2026. The product code is private, but the product is not:
[oisocia.com.br](https://oisocia.com.br) shows the real screens, and seven fictional businesses are live with their public
customer pages, no account needed, for example [app.oisocia.com.br/p/forno-nove](https://app.oisocia.com.br/p/forno-nove). What's behind it:

- **Front end:** React 19, Vite, TanStack Query, shadcn/ui, installable PWA
- **Data:** Supabase Postgres, row level security keeping every company's data apart, 148 versioned migrations, Edge Functions
- **Quality:** 300+ test files, CI on GitHub Actions, a deploy pipeline built so an update never takes the live app down
- **Next:** the first real businesses, family-run shops in Salvador, Brazil, go live with me there in person

## How I build with AI agents

Claude Code is my working method, not autocomplete. Every decision is written down (210 architecture decision
records so far), scripted guards refuse to deploy when a rule breaks, and test runs walk the whole flow with fictional
businesses, logging what's right and what's wrong. Subagents get a model per task: cheap to read, stronger to build,
strongest to review. In September 2026 that added up to 1,231 commits across the Sócia repositories.

The method is open source: [**metodo-agentic**](https://github.com/joaoferrari12/metodo-agentic) packages it as eleven
Claude Code skills you install with two commands (Apache-2.0), including how to run parallel agent sessions from one
board and builders in their own git worktrees. In its evals (November 2026, rerun alone on a quiet machine), answers passed 32 of 33
runs with the skills installed and 13 of 33 without them.

The agents also work outside the code: they drive a real browser on live sites, control an Android phone from the PC
(scrcpy + adb), and run scheduled jobs under hard rules, like my freelance pipeline, which reads replies and drafts
proposals and never sends one without my yes. Two measured cases, with what they cost and what went wrong:
[agents at work](https://joaoferrari-dev.pages.dev/sites/?lang=en#agentes).

| An agent with hard rules | Five agent sessions, one board |
|---|---|
| ![Scheduled agent reads four fake-order scam messages, opens no link or attachment and finds 0 real orders](assets/demos/esteira-en.gif) | ![Five agent sessions on one board and three builders in git worktrees, each with tokens and minutes](assets/demos/orquestradora-en.gif) |
| **Skills that prove themselves** | **The agent on my phone** |
| ![metodo-agentic evals: 32 of 33 runs pass with the plugin, 13 of 33 without](assets/demos/eval-en.gif) | ![An agent on a Samsung S23 opens the hub, taps, scrolls and opens a case, driven from the PC with scrcpy and adb](assets/demos/s23-phone.gif) |

## Dance by Maria · [dancebymaria.com](https://dancebymaria.com)

My first client delivery: sign-up site and teacher dashboard for adult ballet classes in Vancouver. Live on the client's
own Cloudflare account, so she runs it without me. The code stays private (client data).

## Blindagem Digital · [joaoferrari12.github.io/blindagem-digital](https://joaoferrari12.github.io/blindagem-digital/)

A 10-minute digital security check-up for everyday people, in Portuguese and English: a score, an action plan, and a
leaked-password test that never sends the password (k-anonymity against the Have I Been Pwned range API). Vite +
TypeScript, no backend, 29 Vitest tests, 0 axe violations across 38 screens, 55.7 kB gzipped on first load.
[Source](https://github.com/joaoferrari12/blindagem-digital).

## Vancouver Public Art · [joaoferrari12.github.io/vancouver-public-art](https://joaoferrari12.github.io/vancouver-public-art/)

Every public artwork in Vancouver on a map, live from the City's open data: 751 works filtered by kind, neighbourhood,
decade and status, with the registry's descriptions and artist biographies joined in the browser, "near me" and a
visited list. React 19, TanStack Query, React Router (filters in the URL), Leaflet; 25 tests, axe-core 0 violations
on 12 screens in CI. [Source](https://github.com/joaoferrari12/vancouver-public-art).

## Games

Small games in Godot 4, published early and measured with real players. Olympian Descent is in closed testing on
Google Play ([privacy policy](https://github.com/joaoferrari12/olympian-descent-privacy)).

## Earlier work

- [**cambio**](https://github.com/joaoferrari12/cambio): daily Canadian dollar rates from the Bank of Canada, with
  history charts, a converter and favourites. React 19, TanStack Query, Recharts, 16 tests, axe clean
  ([live](https://joaoferrari12.github.io/cambio/))
- [**Civitas**](https://github.com/joaoferrari12/civitas) (archived): a community decision app with an AI layer on the
  Anthropic API that explains instead of persuading. NestJS, Postgres, Redis, Expo. What came before Sócia.
- [**angular-movie-browser**](https://github.com/joaoferrari12/angular-movie-browser): Angular 19 movie browser with
  signals, an accessible poster-first UI and a Cloudflare Worker keeping the API key off the browser
  ([live](https://joaoferrari12.github.io/angular-movie-browser/))
- [**property-agency-api**](https://github.com/joaoferrari12/property-agency-api): Spring Boot REST API over the
  [java-property-agency](https://github.com/joaoferrari12/java-property-agency) domain
- [**blog-database-sql**](https://github.com/joaoferrari12/blog-database-sql): MySQL schema and 14 analytical queries
- [**petvida-website**](https://github.com/joaoferrari12/petvida-website): seven-page site for Pet Vida, my family's
  pet shop and vet clinic in Salvador, with demo content. Version 3.0: motion with a reason, an "open now" pill on
  Salvador's clock, plain HTML, CSS and JS, and a 653-check Playwright battery (axe-core 0, no layout shift, 44 px
  tap targets) ([live](https://joaoferrari12.github.io/petvida-website/))

## Stack

TypeScript · React · Angular · PostgreSQL / Supabase · Java / Spring Boot · SQL · Godot (GDScript) · Cloudflare ·
GitHub Actions · Claude Code

Também falo português.

También hablo español.
