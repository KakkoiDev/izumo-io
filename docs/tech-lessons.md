# Technical Lessons

## Phase 1: The Workbench (Environment Setup)

Install the tools before the first cut

> A craftsman prepares the workbench before starting the first piece

- [T01: Environment Setup](lessons/t01.md) - Install VS Code, Node.js, Git, and a browser. Verify with the terminal. Write hello.html and see it run.

## Phase 2: The Command Line (Terminal)

Direct line to the machine - text beats clicks at scale

> Buttons are for tourists. Commands are for residents

- [T02: Terminal Basics](lessons/t02.md) - Navigate, create, delete files. Read the manual. Learn the PATH and speed tricks.
- [T03: Pipes & Power Tools](lessons/t03.md) - stdin/stdout/stderr, pipes, grep/find/sed/awk, chaining, small shell scripts.

## Phase 3: The Book (HTML/CSS)

Structure and decoration, no JavaScript at all

> Like building a book: skeleton (HTML) and design (CSS)

- [T04: Hello World](lessons/t04.md) - Your first webpage. Create a file, open it in a browser.
- [T05: HTML Tags](lessons/t05.md) - The building blocks: headings, paragraphs, lists, links, images.
- [T06: HTML Forms & Blocks](lessons/t06.md) - Interactive HTML: input, select, textarea, validation, details/summary.
- [T07: CSS Basics](lessons/t07.md) - Making things look good: selectors, colors, fonts, box model.
- [T08: CSS Layout](lessons/t08.md) - Organizing the page: flexbox, grid, responsive design, media queries.
- [T09: CSS to the Limit](lessons/t09.md) - Pure CSS interactivity: animations, transitions, :target, accordion/tabs.

## Phase 4: The Brain (JavaScript)

Adding thinking and interaction to the page

> Like adding muscles and a brain to your book

- [T10: JavaScript Intro](lessons/t10.md) - First steps with JS: console.log, variables, types, functions.
- [T11: DOM Manipulation](lessons/t11.md) - Controlling the page: querySelector, createElement, events.
- [T12: Forms & Dialog](lessons/t12.md) - Handling user input: JS form validation, dialog element.
- [T13: Data Structures](lessons/t13.md) - Organizing information: arrays, objects, loops, dynamic lists.
- [T14: Persistence](lessons/t14.md) - Remembering data: localStorage, JSON parse/stringify.
- [T15: Fetch API](lessons/t15.md) - Talking to servers: HTTP requests, async/await, promises.
- [T16: Dynamic Site: Routing](lessons/t16.md) - One page, many views: hash routing, components, state.
- [T17: Dynamic Site: Offline](lessons/t17.md) - Works without internet: service workers, PWA, caching.
- [T18: Dynamic Site: Polish](lessons/t18.md) - Production quality: performance, lazy loading, error handling.

## Phase 5: The Time Machine (Git & GitHub)

Track every change, collaborate without stepping on each other

> Git is your time machine. GitHub is the shared workshop where time travelers meet

- [T19: Git Basics](lessons/t19.md) - The time machine: three areas, commits, branches, undo without fear.
- [T20: GitHub & Collaboration](lessons/t20.md) - The shared workshop: remotes, push/pull, GitHub Flow, pull requests.
- [T41: Your GitHub Account](lessons/t41.md) - The key to the shared workshop: sign up, pick a username, turn on two-factor, public vs private.
- [T42: Connect Your Computer to GitHub](lessons/t42.md) - The key for the door: the GitHub CLI, your name and email in git, SSH keys, fixing 'Permission denied'.
- [T43: Your First Repository](lessons/t43.md) - From a folder on your computer to GitHub: .gitignore first, one command to publish, secrets kept out, a README.
- [T48: Your First Website on GitHub Pages](lessons/t48.md) - Five steps from an empty folder to a live web address: create the repository, push a page, switch on Pages, check it, put the link in the description.

## Phase 6: The Kitchen (Backend)

Servers, APIs, and databases

> Building the restaurant kitchen that prepares the food

- [T21: Node.js Server](lessons/t21.md) - Building the kitchen: HTTP server, serving files, request handling.
- [T22: API Endpoints](lessons/t22.md) - The menu: REST design, JSON responses, routing.
- [T23: JSON Database](lessons/t23.md) - The recipe book: read/write files, CRUD with JSON.
- [T24: SQLite](lessons/t24.md) - The filing cabinet: SQL, tables, CRUD, schema, foreign keys.
- [T25: Authentication](lessons/t25.md) - The ID check: sessions, cookies, password hashing, login/logout.
- [T44: Putting a Server Online](lessons/t44.md) - Your kitchen needs a building: your own machine with Tailscale Funnel, a small VPS with Caddy, or a platform. Costs, trade-offs, what changes in production.
- [T45: A Python Server with FastAPI](lessons/t45.md) - The same kitchen in Python: uv, routes that return HTML and JSON, typed parameters, tests with TestClient.
- [T46: HTML over the Wire with htmx](lessons/t46.md) - The kitchen sends finished plates: the server returns HTML pieces, htmx swaps them into the page. A FastAPI list with add and delete.

## Phase 7: The Robot Chef (AI)

Integrating artificial intelligence

> Hiring a robot that read millions of books to help in your kitchen

- [T26: Ollama & Chat](lessons/t26.md) - The robot chef: local LLM setup, chat API, chat interface.
- [T27: Full Stack AI App](lessons/t27.md) - The whole restaurant: connect frontend, backend, AI, and database.

## Phase 8: The Franchise Kit (Frontend Frameworks)

Component-based UI and type-safe JavaScript

> Upgrading from a hand-drawn menu to a professional POS system

- [T28: React Foundations](lessons/t28.md) - Component thinking: JSX, props, event handling, rendering lists.
- [T29: React State & Effects](lessons/t29.md) - Interactive UIs: useState for memory, useEffect for side effects.
- [T30: TypeScript](lessons/t30.md) - Type safety: annotations, interfaces, typing React components.
- [T31: Next.js: Routing & Rendering](lessons/t31.md) - File-based routing, server vs client components, layouts.
- [T32: Next.js: Data & API](lessons/t32.md) - Data fetching in server components, API routes, building a full page.
- [T40: Case Study: Shipping kakkoi.dev](lessons/t40.md) - A real Next.js site in production: static export, two languages, GitHub Pages, a meta CSP, stale deploys.

## Phase 9: The Headquarters (Backend Frameworks)

Enterprise-grade backend architecture with Nest.js

> Building the corporate kitchen that manages all your franchise branches

- [T33: Nest.js: Architecture](lessons/t33.md) - Modules, controllers, services, and dependency injection.
- [T34: Nest.js: Data & Auth](lessons/t34.md) - DTOs, validation, database integration, authentication guards.

## Phase 10: The Lego Kit (Web Components)

Invent your own HTML tags - platform-native components that work in any framework

> Lego bricks built into the browser. Snap together, no framework required

- [T35: Web Components I](lessons/t35.md) - Invent your own tags: Custom Elements, Shadow DOM, :host and ::part.
- [T36: Web Components II](lessons/t36.md) - Templates, slots, lifecycle callbacks, and Lit as the sugar layer.

## Phase 11: The Blueprint (System Design)

Architect large systems: scale, storage, caching, trade-offs

> Architects draw blueprints before anyone pours concrete

- [T37: System Design: The Framework](lessons/t37.md) - Requirements, entities, API, high-level design, deep dives, trade-offs.
- [T38: System Design: Scale & Storage](lessons/t38.md) - Vertical vs horizontal, SQL vs NoSQL, replication, sharding, CAP theorem.
- [T39: System Design: Caching, Queues & Patterns](lessons/t39.md) - Cache-aside, queues, load balancers, CDNs, monolith vs microservices, numbers to know.
