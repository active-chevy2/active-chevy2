---

# AI Prompts

### Anubis Container Name Variable
> *"Create and/or modify the file(s) needed so that the container name of Anubis is variable and can be easily modified by the deployers, such as within the `.env` file (e.g., `.env.example` as an example)."*

```text
Create and/or modify the file(s) needed so that the container name of Anubis is variable and can be easily modified by the deployers, such as within the `.env` file (e.g., `.env.example` as an example).
```

```text
[PURPOSE: Environment-Driven Configuration]
Refactor the Docker Compose setup so the Anubis container name is sourced exclusively from an environment variable (e.g., `ANUBIS_CONTAINER_NAME`). Update `.env.example` with a clear, commented placeholder. Ensure that if the variable is missing, Compose falls back to a sane default (e.g., `anubis-proxy`) without breaking.
```

```text
[PURPOSE: Deployer-Friendly DX (Developer Experience)]
Create a zero-friction pattern where deployers only edit `.env` to change the Anubis container name. Provide a pre-flight validation script that checks if the chosen name conflicts with existing containers, and print a helpful error message with resolution steps.
```

```text
[PURPOSE: Orchestration & Multi-Environment]
Design the variable substitution so that the same `docker-compose.yml` works across dev/staging/prod by sourcing `ANUBIS_CONTAINER_NAME` from `.env` – but also allow override via shell export for CI/CD pipelines. Document the precedence order clearly.
```

```text
[PURPOSE: Security & Isolation]
Ensure that renaming the container via `.env` does not break internal DNS resolution or network aliases. Update all internal service references (e.g., reverse-proxy upstreams) to use the variable name, not a hardcoded string, to prevent accidental exposure or misrouting.
```

---

### Docker Compose & .env Externalization
> *"Generate a complete, updated `docker-compose.yml` and `.env.example`, so that we can minimise the need for deployers to modify `docker-compose.yml`, with almost everything editable by deployers contained within `.env` (using `.env.example` as the example file)."*

```text
Generate a complete, updated `docker-compose.yml` and `.env.example`, so that we can minimise the need for deployers to modify `docker-compose.yml`, with almost everything editable by deployers contained within `.env` (using `.env.example` as the example file).
```

```text
[PURPOSE: 12-Factor App Compliance]
Generate a `docker-compose.yml` that externalizes *every* configurable parameter (ports, volumes, environment vars, image tags, resource limits, restart policies) into `.env`. Provide a `.env.example` with exhaustive, well-commented keys grouped by service (Anubis, app, DB, cache) – deployers never touch the compose file.
```

```text
[PURPOSE: Maintenance & Upgradability]
Produce a pattern where the compose file uses `${VARIABLE:-default}` syntax for every setting, so `.env` is optional but strongly recommended. Include a `docker-compose.override.yml` example for local dev, keeping the base compose file pristine and untouched by deployers.
```

```text
[PURPOSE: Validation & Safety]
Alongside the compose and `.env.example`, generate a shell script that validates all required `.env` variables are set before `docker-compose up`, preventing cryptic runtime errors. Include type-checking for ports (numeric) and booleans (true/false).
```

```text
[PURPOSE: Multi-Stack Portability]
Design the compose file so that the same `.env` structure works for both `docker-compose` and `docker stack deploy` (Swarm). Use only native Compose v3 syntax and avoid extensions that break in Swarm mode – all config moves to `.env` for universal deployer reuse.
```

---

### Anubis Anti-Bot Implementation
> *"Let's implement Anubis - the anti-bot, into this app. Don't forget to tell me to create `anubis-config/botPolicies.yaml` in the git repo. Please provide the full contents of each file that needs to be updated and/or created so I can copy and overwrite my files entirely without manual editing."*

```text
Let's implement Anubis - the anti-bot, into this app. Don't forget to tell me to create `anubis-config/botPolicies.yaml` in the git repo. Please provide the full contents of each file that needs to be updated and/or created so I can copy and overwrite my files entirely without manual editing.
```

```text
[PURPOSE: Turnkey Copy-Paste Integration]
Provide the *full, exact* content for: `docker-compose.yml` (with Anubis service), `anubis-config/botPolicies.yaml` (starter policy), `.env.example` (Anubis env vars), and any app-side middleware file. All files are ready to overwrite – no diffs, no manual merges. Include a clear reminder to commit `anubis-config/` to the repo.
```

```text
[PURPOSE: Progressive Rollout (Canary)]
Implement Anubis in "monitor-only" mode by default in `botPolicies.yaml` (log threats but don't block). Provide a second commented-out "blocking" section. Include clear instructions in a `README` snippet on how deployers flip the switch without touching code.
```

```text
[PURPOSE: Zero-Downtime Injection]
Provide a compose file that adds Anubis as a sidecar proxy without restarting the main app container. Include healthcheck and dependency ordering (`depends_on` with `condition: service_healthy`) so Anubis is fully ready before traffic flows – all files provided in full.
```

```text
[PURPOSE: Observability & Debugging]
Generate the full file set with Anubis logs exposed via `stdout` (for `docker logs`) and optional Prometheus metrics endpoints. Include an `anubis-config/botPolicies.yaml` that logs every decision (allow/block/challenge) to a dedicated file volume for deployers to audit.
```

---

### Beginner-Friendly Deployment Guide
> *"Let's deploy this app. Teach me how to do it using simple, beginner-friendly English."*

```text
Let's deploy this app. Teach me how to do it using simple, beginner-friendly English.
```

```text
[PURPOSE: Absolute Beginner Tutorial]
Write a step-by-step deployment guide using only plain English (no jargon). Break it into: "Step 1: Install Docker", "Step 2: Copy `.env.example` to `.env`", "Step 3: Run one command". Include screenshots-in-text (ASCII flow) and a troubleshooting FAQ for common errors (port conflicts, permission denied).
```

```text
[PURPOSE: Interactive CLI Assistant]
Design a deployment script that asks deployers questions in plain English (e.g., "What domain are you using?" "Do you want HTTPS?") and automatically fills `.env` and runs `docker-compose up -d`. Provide the full script and teach deployers to run it with one beginner-friendly command.
```

```text
[PURPOSE: Visual Walkthrough + Validation]
Create a deployment guide that pairs each English step with a concrete terminal command. Include a "sanity check" after each step (e.g., "Run `docker ps` – you should see three containers with 'healthy' status"). Use checkboxes so deployers can mark progress.
```

```text
[PURPOSE: Deployment Pitfalls Edition]
Teach deployment but deliberately highlight the top 5 beginner mistakes (forgetting `.env`, wrong port mapping, not creating volumes, missing botPolicies.yaml, using `localhost` vs container name). Provide clear "if you see X, do Y" recovery instructions in plain English.
```

---

### Full Copy-Paste Overwrite Package
> *"Please provide the full contents of each file that needs to be updated and/or created so I can copy and overwrite my files entirely without manual editing."*

```text
Please provide the full contents of each file that needs to be updated and/or created so I can copy and overwrite my files entirely without manual editing.
```

```text
[PURPOSE: Atomic Overwrite Package]
Deliver a zip-like textual manifest: for each file (e.g., `Dockerfile`, `docker-compose.yml`, `.env.example`, `src/config.js`, `anubis-config/botPolicies.yaml`), present the complete, final content in a single contiguous code block with clear file-path headers. No "add this line" – every file is 100% ready to overwrite.
```

```text
[PURPOSE: Diff-Free Migration]
Provide the full file set, but also include a pre-migration backup command (`cp -r . ../backup-$(date)`) and a rollback instruction. Ensure the new files are self-contained and do not reference legacy variables, so overwriting is completely safe and doesn't leave orphaned config.
```

```text
[PURPOSE: Minimal Delta Disclosure]
Alongside full file contents, add a "What changed" summary (in English) that lists which lines were removed/added, so advanced deployers can review before overwriting – but still provide the full ready-to-copy content for those who trust the changes.
```

---

### Full Security & Code Review with Fixes (Overwrite)
> *"Please check for bugs, imperfections, vulnerabilities, ugliness, and any other issues, and we will fix them. Conduct a full review of the repository and suggest improvements. Tell me if it's true that this app is deploy-able. Please provide the full contents of each file that needs to be updated and/or created so I can copy and overwrite my files entirely without manual editing."*

```text
Please check for bugs, imperfections, vulnerabilities, ugliness, and any other issues, and we will fix them. Conduct a full review of the repository and suggest improvements. Tell me if it's true that this app is deploy-able. Please provide the full contents of each file that needs to be updated and/or created so I can copy and overwrite my files entirely without manual editing.
```

```text
[PURPOSE: Security-First Audit]
Perform a deep security scan (OWASP Top 10) – check for hardcoded secrets, outdated base images, exposed ports, and missing rate-limiting. Provide a "deployable? – Yes/No" verdict with a risk score. For every critical fix, output the full corrected file ready to overwrite.
```

```text
[PURPOSE: Production Readiness Checklist]
Review the repo against 20 production criteria (logging, health checks, graceful shutdown, resource limits, read-only root FS). List each imperfection with severity (P0–P3). Deliver full, corrected files for all P0/P1 issues so the app becomes genuinely deployable to production.
```

```text
[PURPOSE: Code Quality & Maintainability]
Focus on "ugliness" – inconsistent indentation, magic numbers, duplicated logic, lack of comments, and poor error handling. Refactor and provide full beautified files. Confirm deployability after refactoring, but note that deployability does not guarantee scalability (add a separate recommendation).
```

```text
[PURPOSE: Integrated Fix + Test]
After review, not only provide fixed file contents but also add a new `healthcheck.sh` and a `test-integration.sh` that validates all fixes. State clearly: "The app is deployable if and only if these tests pass" – and provide the fixed files that make them pass.
```

---

### Comprehensive Repository Review (Deployability Check)
> *"Please check for bugs, imperfections, vulnerabilities, ugliness, and any other issues, and we will fix them. Conduct a full review of the repository and suggest improvements. Tell me if it's true that this app is deploy-able."*

```text
Please check for bugs, imperfections, vulnerabilities, ugliness, and any other issues, and we will fix them. Conduct a full review of the repository and suggest improvements. Tell me if it's true that this app is deploy-able.
```

```text
[PURPOSE: Executive Summary Report]
Deliver a one-page, non-technical summary: "Is it deployable? – Yes/No." List top 3 risks in plain English, top 3 strengths, and a bullet-list of improvements. Do NOT provide full files – only a high-level action plan for the team to prioritize.
```

```text
[PURPOSE: Technical Deep-Dive]
Provide a line-by-line review of every file with comments on each issue. Use a severity matrix (Critical/Major/Minor). Conclude with a clear deployability statement: "Deployable only after fixing Critical items." Offer to generate fixed files upon request (do not output them here to keep the response lean).
```

```text
[PURPOSE: Performance & Load Testing Focus]
Review the repo for bottlenecks – N+1 queries, blocking I/O, lack of caching, heavy middleware. Suggest improvements like connection pooling and CDN integration. State deployability as "Yes, but not under high load – expect 50 concurrent users max" and propose optimizations.
```

```text
[PURPOSE: Dependency & Supply-Chain Review]
Audit `package.json`/`requirements.txt` for known CVEs, deprecated libraries, and license conflicts. Suggest specific version upgrades. Confirm deployability only after upgrading those dependencies, and provide the exact `package.json`/`requirements.txt` fixes.
```

---

### Mobile-Friendly Responsive Overhaul
> *"Make this application fully mobile-friendly, responsive, and optimized for vertical displays. [with 5 detailed requirements]"*

```text
Make this application fully mobile-friendly, responsive, and optimized for vertical displays. 

Implement the following requirements:
1. UI Layout: Use a fluid, flexible grid or Flexbox layout that automatically adjusts to narrow mobile screen widths without horizontal scrolling. Ensure all content fits cleanly within a portrait orientation.
2. Touch Targets: Make all buttons, links, and interactive elements at least 48x48 pixels to allow for easy tapping, with adequate spacing between clickable items.
3. Typography: Implement responsive font sizes using relative units (like rem or em) so text remains highly readable on small screens without manual zooming.
4. Navigation: Convert desktop navigation bars into a mobile-friendly menu pattern, such as a collapsible hamburger menu or a bottom navigation bar.
5. Performance & Scaling: Ensure the HTML includes the standard viewport meta tag (<meta name="viewport" content="width=device-width, initial-scale=1.0">). Ensure all images and media are fluid using max-width: 100%.
```

```text
[PURPOSE: Pure CSS/HTML Overhaul]
Provide the complete, overwrite-ready `index.html`, `style.css`, and `script.js` that implement all 5 requirements using only Flexbox/Grid, `clamp()` for typography, and a collapsible hamburger menu. No external frameworks – 100% vanilla, ready to copy.
```

```text
[PURPOSE: Framework-Agnostic Component Library]
If the app uses React/Vue/Svelte, deliver the full rewritten component files (e.g., `Navbar.jsx`, `Layout.module.css`, `Button.jsx`) that enforce 48px touch targets, bottom nav, and fluid layouts. Include a global CSS reset with viewport meta tag hardcoded in the main HTML shell.
```

```text
[PURPOSE: Accessibility & Inclusive Design]
Extend the mobile-friendly requirements to meet WCAG 2.1 AA – ensure color contrast, focus indicators, touch targets are 44x44 (min) but we use 48x48, and navigation is keyboard-tabbable. Provide full files that are both responsive and accessible for all users.
```

```text
[PURPOSE: Responsive Testing Harness]
Alongside the full mobile-optimized files, create a `responsive-test.html` page that displays the app inside iframes at 320px, 375px, 768px, and 1024px breakpoints, so deployers can visually verify responsiveness immediately after overwriting.
```

---

### Deployability Audit with On-Demand Fixes
> *"Please check for bugs, imperfections, vulnerabilities, ugliness, and any other issues, and we will fix them. Conduct a full review of the repository and suggest improvements. Tell me if it is true that this app is deployable. If there are things that need to be fixed, provide the full contents of each file so I can copy and overwrite my files entirely, without manual editing."*

```text
Please check for bugs, imperfections, vulnerabilities, ugliness, and any other issues, and we will fix them. Conduct a full review of the repository and suggest improvements. Tell me if it is true that this app is deployable. If there are things that need to be fixed, provide the full contents of each file so I can copy and overwrite my files entirely, without manual editing.
```

```text
[PURPOSE: Zero-BS Verdict + Fix Pack]
Give a direct "DEPLOYABLE: YES / NO" at the top. If NO, list exactly which files block deployment and provide the complete corrected versions for only those blocking files. If YES, still provide optional "polish" files for future-proofing.
```

```text
[PURPOSE: Infrastructure-as-Code Review]
Treat the repo as a production service – review Terraform/Ansible/Helm charts (if any) alongside app code. Provide full corrected `Dockerfile`, `docker-compose.yml`, and cloud-config files so that deployability means "can run on AWS/GCP/Azure" with zero manual cloud console clicks.
```

```text
[PURPOSE: Logging & Monitoring Integration]
During the bug review, identify missing log streams and health endpoints. Provide full new files (`logger.js`, `healthz.go`, `prometheus.yml` snippets) and integrate them into the existing code – all files ready to overwrite – so that deployability includes "observable out-of-the-box".
```

```text
[PURPOSE: Database Migration Safety]
Review the repo for hardcoded DB credentials, missing migration scripts, and lack of transaction rollback. Provide full corrected environment files and migration SQL – and clearly state that the app is deployable only after running the migrations in order, with a provided `migrate.sh` script.
```

---

### Advanced Mobile Optimization (Tailwind, PWA, Gestures)
> *"Make this application fully mobile-friendly, responsive, and optimized for vertical displays. [with 5 detailed requirements]"* (duplicate of #8)

```text
[PURPOSE: Tailwind/Utility-First Approach]
Rewrite all frontend files using Tailwind CSS classes exclusively. Provide the full `index.html` (or component files) with responsive prefixes (`sm:`, `md:`, `lg:`) and a custom `touch-target` plugin that ensures 48px min-height/width – all files overwrite-ready.
```

```text
[PURPOSE: Mobile-First Performance Budget]
Optimize the responsive build with lazy-loaded images, critical CSS inlined, and non-critical JS deferred. Provide full files that not only fit vertical screens but also score >90 on Lighthouse Mobile – all within a single overwrite package.
```

```text
[PURPOSE: Gesture & Touch Interaction]
Beyond layout, enhance the files with smooth swipe gestures for carousels/drawers, pull-to-refresh, and long-press context menus. Provide the full JS + CSS that implements all 5 base requirements plus these native-feel touch interactions, ready to copy.
```

```text
[PURPOSE: Offline-First Responsive PWA]
Extend the mobile-responsive files to include a Service Worker and manifest.json, so the app works offline on mobile. Provide full `sw.js`, `manifest.json`, and updated HTML/CSS – all overwritten – making the app both responsive and installable as a PWA.
```
