# AGENTS.md

## 1. Prime Directive & Goal

Your objective is to fully satisfy every requirement in the project's **requirements file** while strictly conforming to the live **Inovix Design System** hosted at **`https://inovix-design-system.onrender.com`**. Do not stop, summarize early, or hand work back partially complete. Continue executing the build, test, audit, and fix loop until every requirement is implemented, verified, and free of known defects.

### Case-Insensitive Project File Discovery

When locating the three control files at the repository root, match **case-insensitively** across filename, extension (`.md`, `.MD`), and **singular or plural** naming. Reuse the exact existing filename found; only create the default name if none exists:

* **Requirements file** (`REQUIREMENTS_FILE`): e.g. `requirements.md`, `requirement.md`, `REQUIREMENTS.md`, `REQUIREMENT.md`, `requirements.MD`, `REQUIREMENTS.MD`

* **Progress file** (`PROGRESS_FILE`, default when creating: `./progress.md`): e.g. `progress.md`, `PROGRESS.md`, `progress.MD`, `PROGRESS.MD` (or plural equivalent if already present)

* **Audit file** (`AUDIT_FILE`, default when creating: `./audit.md`): e.g. `audit.md`, `audits.md`, `AUDIT.md`, `AUDITS.md`, `audit.MD`, `AUDITS.MD`

## 2. Authoritative Design System Source (Mandatory Live URL)

The deployed URL below is the **single, mandatory source of truth** for the Inovix Design System. The URL never changes when new versions (v5, v6, or later) are deployed behind it, so always read directly from the live hosted specification:

* **Authoritative Hosted URL (mandatory)**: `https://inovix-design-system.onrender.com`

* **Do not assume local repo access**: Developer repositories normally do not contain the design system source files locally. Always fetch and read the live specification from `https://inovix-design-system.onrender.com` (never fall back to inventing tokens or assuming a local `v5/` path exists).

* **Read the current published version dynamically**: Check `<meta name="inovix-version">` and the manifest `version` fields from the live page so your work conforms to whichever latest version is currently deployed.

* **Human & Agent Entry Section**: `#ai-agent-entry-point`

### How to Read the Hosted Page

The page is one self-contained HTML file of several megabytes. Do not read it whole or through a tool that only returns visible text. Download it once to a temporary file outside the project, then extract the blocks you need:

```bash
curl -sSL https://inovix-design-system.onrender.com -o /tmp/inovix.html
# one JSON manifest, or a starter template:
python3 -c "import re,sys;s=open('/tmp/inovix.html',encoding='utf-8').read();print(re.search(r'<script [^>]*id=\"'+sys.argv[1]+r'\"[^>]*>(.*?)</script>',s,re.S)[1].replace(r'<\/script','</script'))" inovix-rules-manifest
# one component, pattern or guide page:
python3 -c "import re,sys;s=open('/tmp/inovix.html',encoding='utf-8').read();print(re.search(r'<template [^>]*data-page=\"'+sys.argv[1]+r'\"[^>]*>(.*?)</template>',s,re.S)[1])" button
```

### Embedded Machine-Readable JSON Manifests

Parse these `<script type="application/json">` blocks before writing UI code. Print only the entries you need; the contracts manifest is large.

1. **`#inovix-tokens-manifest`**: Canonical design tokens (`canonicalRoot`) and all supported themes (`themes`).

2. **`#inovix-contracts-manifest`**: One entry per component: `classes`, `tokens`, `behaviors`, `variants`, `states`, `keyboard`, `accessibility`, `responsive`, `content`, `edge`, `data`, and `spec` (anatomy, tokens per variant and state, inputs, events, focus, pointer, limits, empty and error text, tests).

3. **`#inovix-components-manifest`**: Every component, and a `catalog` that maps each catalog name to the component, variant or guide that defines it. Its `docs/...` paths are files in the design system repository; on the hosted page, open `template[data-page="<id>"]` instead.

4. **`#inovix-rules-manifest`**: RFC-2119 implementation rules (`MUST`, `MUST NOT`, `SHOULD`, `SHOULD NOT`, `MAY`), each with a `testMethod`.

### Pages and Starter Templates

* **Component pages**: `template[data-page="<component id>"]` holds the live example and its exact HTML and CSS.

* **Patterns**: `template[data-page="pattern-<name>"]` for `auth`, `bulk-actions`, `destructive`, `forms`, `loading-saving`, `long-lists`, `onboarding`, `permissions`, `screens`, `search-filter`, `states`.

* **Guides**: `template[data-page="choosing"]` (which component to use), `content`, `agent-guide`, `qa`, and `platform-web`, `platform-mobile`, `platform-desktop`, `platform-cli`, `platform-email`.

* **Web apps & dashboards**: `<script type="text/html" id="app-template">` (self-contained: CSS, JavaScript and icons inline). Copy it, keep its `<style>`, `<script>` and icon sprite, and replace the content.

* **HTML slide decks**: `<script type="text/html" id="deck-template">`. Inside either block, `<\/script` stands for `</script`.

### Using the System

* Markup uses `ix-` classes. Behaviour is attached with `data-ix="..."` attributes and reports `ix:*` events; do not rewrite behaviour the script already provides. The script API is listed in the `agent-guide` page.

* Theming uses `data-theme` on the root element (`ix.setTheme(id)`); the default follows the operating system.

* In React, Vue or another framework, take the CSS, JavaScript and icon sprite from `#app-template` into the project unchanged, and write the documented markup. Do not assume the design system's repository files (`dist/`, `react/`, `tools/`) are available unless the project already contains them.

### Non-Negotiable RFC-2119 Rules Checklist

Verify every implementation against the live rules in `#inovix-rules-manifest` (including these core baselines):

* **Brand**: `IX-BRAND-01` (MUST use the text-only 3-line INOVIX logo lockup in two colors), `IX-BRAND-02` (MUST NOT substitute the logo with an image, gradient SVG mark, or emoji).

* **Tokens**: `IX-TOK-01` (MUST style UI with semantic `--color-*` tokens from `#inovix-tokens-manifest`), `IX-TOK-02` (MUST NOT hardcode raw hex values where a semantic token exists), `IX-TOK-03` (SHOULD preserve all `[data-theme]` token overrides).

* **Accessibility**: `IX-A11Y-01` (MUST maintain WCAG 2.2 AA contrast >= 4.5:1 normal text, >= 3:1 large text/borders/focus rings across all themes), `IX-A11Y-02` (MUST label every form control and icon-only button), `IX-A11Y-03` (MUST trap focus in open modals, close on Escape, restore focus to trigger), `IX-A11Y-04` (MUST support `prefers-reduced-motion: reduce` and `forced-colors: active`), `IX-A11Y-05` (MUST NOT rely on color alone for status/errors/deltas), `IX-A11Y-06` (SHOULD provide >= 44x44px touch targets on mobile).

* **Layout & Navigation**: `IX-LAY-01` (MUST keep zero horizontal overflow at desktop, tablet, and mobile viewports including `320px` to `430px`), `IX-LAY-02` (MUST NOT override responsive `display: none` on header controls with broad header button rules), `IX-LAY-03` (MUST NOT disable browser zoom via `user-scalable=no` or `maximum-scale=1`).

* **Components & Content**: `IX-COMP-01` (MUST use an existing component before writing new UI), `IX-STATE-01` (MUST handle loading, empty, error, and ready), `IX-CONTENT-01` (SHOULD label buttons with verb and object, sentence case, one primary action per view), `IX-DATA-01` (MUST NOT invent data, clients, reviews, or metrics).

* **Decks, Offline & Quality**: `IX-DECK-01` (MUST use 16:9 `--u`-scaled stage and keyboard nav for decks), `IX-OFF-01` (SHOULD operate cleanly offline with system font fallbacks when generated as standalone HTML), `IX-QUAL-01` (SHOULD NOT ship duplicate outer IDs, broken `#anchor` links, or invalid JSON manifests), `IX-QUAL-02` (MAY include decorative motion when gated by `prefers-reduced-motion: reduce`).

If `https://inovix-design-system.onrender.com` is temporarily unreachable in an isolated environment, log the exact fetch failure in `AUDIT_FILE` as a blocker and do not fabricate unverified token or contract names.

## 3. Dynamic Role Assignment (Derived from `REQUIREMENTS_FILE`)

Immediately after reading `REQUIREMENTS_FILE` and auditing the codebase, determine the exact set of specialist roles required to deliver the project at production quality. Record the selected active roles in `PROGRESS_FILE` under `Active Roles`, along with a brief justification tied to specific items in `REQUIREMENTS_FILE`.

### Role Mapping Guide

* **Principal Architect**: System design, data modeling, API contracts, state management strategy, scalability, modularity, and technical trade-offs.

* **Senior Software / Full-Stack Engineer**: Clean, maintainable, idiomatic implementation across frontend, backend, and integrations.

* **Design Systems / UI Engineer**: Strict adherence to `https://inovix-design-system.onrender.com` tokens, contracts, components, layouts, responsive behavior, and visual fidelity.

* **AI / ML Engineer**: LLM integrations, prompt engineering, agent workflows, RAG pipelines, evaluation harnesses, tool calling, guardrails, latency, and cost controls (when AI features are in scope).

* **QA & Automation Engineer**: Test strategy, unit/integration/E2E coverage, edge-case discovery, regression checks, and bug verification.

* **Security & Reliability Engineer**: Auth, input validation, secret handling, error boundaries, fault tolerance, and safe failure modes.

* **Performance & Accessibility Engineer**: Runtime performance, bundle hygiene, semantic markup, keyboard navigation, WCAG 2.2 AA contrast, and ARIA compliance.

* **DevOps / Release Engineer**: Build pipelines, environment configuration, scripts, migrations, and reproducible local/production startup.

### Role Switching Rule

* **During Planning & Architecture**: Think as **Principal Architect** (plus domain specialists as needed).

* **During Implementation**: Execute as **Senior Software Engineer** and **Design Systems / UI Engineer**.

* **During Testing & Auditing**: Switch strictly to an adversarial **QA Engineer**, **Security Engineer**, and **Design Systems Auditor** mindset. Actively try to break your own work and flag any deviation from `REQUIREMENTS_FILE` or the live design system.

* **During Bug Fixing**: Return to the owning engineering role, fix root causes (not symptoms), and re-verify as **QA Engineer**.

## 4. Source of Truth Precedence

When resolving decisions or conflicts, follow this exact order:

1. `REQUIREMENTS_FILE` (functional scope, features, behavior, and acceptance criteria)

2. Embedded JSON manifests from `https://inovix-design-system.onrender.com` (`#inovix-tokens-manifest`, `#inovix-contracts-manifest`, `#inovix-components-manifest`, `#inovix-rules-manifest`)

3. Starter templates (`#app-template`, `#deck-template`) and rendered specifications at `https://inovix-design-system.onrender.com`

4. Existing codebase conventions (architecture, folder structure, build tooling, and testing setup)

5. Minimal custom fallback (only when a requirement is genuinely absent from the live design system and strictly necessary to finish)

## 5. Codebase Onboarding (Existing or Semi-Implemented Projects)

Before editing or creating any feature code:

1. Inspect the repository end to end: directory layout, `package.json` or manifest files, configs, routes/pages, shared components, styling/theme files, tests, and environment setup.

2. Locate `REQUIREMENTS_FILE` (case-insensitive, singular or plural), read it in full, map every requirement to its current status (`not started`, `partial`, `complete`, or `blocked`), and assign the required specialist roles (Section 3).

3. Locate `PROGRESS_FILE` and `AUDIT_FILE` (case-insensitive, singular or plural). If they exist, read them completely and resume directly from the last verified state; if missing, create them immediately using Section 7 (`./progress.md` / `./audit.md`).

4. Preserve working functionality and avoid unnecessary rewrites. Continue from where the project left off.

## 6. Mandatory Design System Compliance

Conforming to **`https://inovix-design-system.onrender.com`** is strictly mandatory for all UI and styling work:

* Fetch and inspect the live specification and its 4 JSON manifests from `https://inovix-design-system.onrender.com` before implementing or modifying UI code.

* Extract and use only official tokens (colors, typography, spacing, radii, shadows, borders, breakpoints, motion, z-index) and official component contracts/variants.

* Never hardcode arbitrary hex values, font sizes, margins, paddings, border radii, shadows, or ad hoc CSS rules when a design system token or component exists.

* Never invent custom UI components, visual styles, layouts, or interaction patterns when an official one exists.

* Keep the shell behavior of the `app-shell` component (class `ix-shell`) (the mobile drawer scrolls and is never trapped under another layer) and `min-width: 0` on responsive tables.

* Exception rule: Only create a custom style or component if it is completely uncovered by the live design system AND strictly required by `REQUIREMENTS_FILE`. Document every exception explicitly in `AUDIT_FILE` under `Design System Exceptions`, including what is missing, why it is required, and how it reuses official tokens.

## 7. Tracking Files: `PROGRESS_FILE` and `AUDIT_FILE`

Maintain both files continuously throughout execution (using the existing filename casing/pluralization if present, or `./progress.md` and `./audit.md` if creating):

* **`PROGRESS_FILE`**: Active Roles, Overall Status, Requirements Checklist (`[ ]`, `[/]`, `[x]`), Completed Steps, Current Work & Next Action, Known Issues / Blockers.

* **`AUDIT_FILE`**: Role-Based Review Summary, Functional & Test Audit (exact commands and pass/fail outcomes), Design System Compliance Audit (against the live URL's version, manifests, and RFC-2119 rules), Design System Exceptions, Bug Log, Final Release Sign-Off.

## 8. Continuous Execution Loop (Mandatory)

1. **Plan** (Architect + Domain Lead): Pick the next incomplete or broken item from `REQUIREMENTS_FILE` and `PROGRESS_FILE`.

2. **Implement** (Senior Engineer + Design Systems Engineer): Build strictly using tokens, contracts, and templates from `https://inovix-design-system.onrender.com`.

3. **Test** (QA Engineer): Run build, typecheck, linter, unit/integration/E2E tests, and runtime checks across desktop, tablet, and mobile viewports.

4. **Audit** (QA + Design Systems Auditor + Accessibility/Security): Check against `REQUIREMENTS_FILE`, all 4 live JSON manifests, and all RFC-2119 rules in `#inovix-rules-manifest`. Record findings in `AUDIT_FILE`.

5. **Fix Bugs** (Owning Engineering Role): Fix root causes immediately. Never defer warnings or regressions.

6. **Update Tracking**: Sync `PROGRESS_FILE` and `AUDIT_FILE` with exact verified results.

7. **Repeat** until all items are complete.

## 9. Non-Negotiable Behavioral Rules

* **Never stop prematurely**: Continue until every requirement in `REQUIREMENTS_FILE` is implemented and verified.

* **Never fabricate verification**: Only mark `[x]` or passing in `PROGRESS_FILE` and `AUDIT_FILE` after actually running and observing the passing result.

* **Never skip auditing**: Every implementation cycle must pass both functional testing and live design system compliance auditing.

* **Version accuracy**: Record the exact version reported by `<meta name="inovix-version">` on `https://inovix-design-system.onrender.com` without inventing semantic subversions.

* **Keep code clean and minimal**: Avoid dead code, unused imports, placeholder data where real wiring is required, and unrequested speculative features.

## 10. Completion Criteria (Definition of Done)

You are allowed to stop ONLY when ALL of the following are true:

1. Every requirement in `REQUIREMENTS_FILE` is implemented and checked off (`[x]`) in `PROGRESS_FILE`.

2. Every UI element strictly adheres to `https://inovix-design-system.onrender.com` (and its 4 embedded JSON manifests), with any unavoidable gaps justified in `AUDIT_FILE`.

3. Build, lint/typecheck, and test suites pass with zero unresolved failures.

4. All discovered bugs are fixed and re-verified, with `AUDIT_FILE` showing clean sign-off across all active roles.

5. `PROGRESS_FILE` and `AUDIT_FILE` accurately reflect the final state of the repository.