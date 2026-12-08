---
name: vue-saas-redesign
description: Redesign a Vue 3 application's UI into a modern SaaS-style interface with a vertical left sidebar instead of a top nav bar, consistent spacing, and a polished professional look. Use when asked to redesign or modernize a Vue 3 UI, move top navigation to a sidebar, or apply a SaaS dashboard look.
---

# Vue 3 SaaS Redesign

Turn a Vue 3 app with a top navigation bar into a SaaS-style app shell: fixed left sidebar, a main content column, and one consistent set of design tokens. This is a **presentation-only** change.

Reference files (read them before editing):
- `reference/design-tokens.css`: the fixed token set (spacing, colors, radii, shadows, type, layout).
- `reference/sidebar-layout.md`: markup and CSS patterns, a worked example, and the verification checklist.

## Guardrails

- Change presentation only. Do not touch API calls, data, routes, route paths, or business logic.
- Keep existing `router-link` targets, active-state logic, modals, and event handlers working exactly as before.
- Keep i18n: nav labels must keep using the app's translation function (for example `t('nav.inventory')`). Do not replace them with hardcoded strings.
- Use the tokens from `design-tokens.css`. After installing them, do not introduce new hex colors, ad hoc pixel spacing, or one-off radii and shadows.
- Icons are inline SVG. Do not add an icon library unless the user approves.
- No emojis in the UI.
- Accessibility: `<nav aria-label>` landmark, `aria-current="page"` on the active link, visible `:focus-visible` rings, text contrast of at least 4.5:1.
- Follow the project's own conventions (Composition API, scoped styles, unique `v-for` keys). If the project defines a Vue specialist agent or delegation rule for `.vue` files (check `CLAUDE.md` and `.claude/agents/`), follow it.

## Workflow

### 1. Discover
Find and read, without editing:
- Router setup (`main.js` or `router/`): list every route and its label.
- Root layout (`App.vue`): the top nav markup, global styles, and anything mounted beside it (filter bars, language switcher, profile menu, modals).
- Existing global styles and any design-system notes in `CLAUDE.md`.
- How views set page padding, headings, cards, tables, and buttons, so you can map them to tokens.

Summarize the current shell and your plan in a few lines before changing code.

### 2. Install tokens
Add the contents of `reference/design-tokens.css` to the app's global styles (the existing global `<style>` block in `App.vue` or a global stylesheet imported in `main.js`). Where the app already uses a variable or color that matches a token, switch it to the token.

### 3. Restructure the shell
Replace the top bar with a two-column shell, following `reference/sidebar-layout.md`:
- **Sidebar (left, fixed width):** brand/logo at the top, primary nav links with icons in the middle, and utilities (language switcher, profile menu) pinned to the bottom.
- **Main column:** an optional sticky page header strip (page title, global filters), then `<router-view />` inside a max-width content container.
- Move, do not rewrite, existing components such as the filter bar, language switcher, and profile menu. Keep their props, events, and modals intact.

### 4. Responsive behavior
Below 768px, turn the sidebar into an off-canvas drawer opened by a hamburger button in a slim top bar, with an overlay that closes it. Close the drawer on route change. Content must never scroll horizontally.

### 5. Normalize spacing and surfaces
Go through the views and shared components and:
- Replace ad hoc paddings, margins, and gaps with the spacing scale.
- Unify cards (border, radius, shadow), page headings, section titles, tables, buttons, and status badges.
- Keep chart and data-visual colors as they are unless they clash with the token palette; if you change them, change them everywhere consistently.

Prefer small, mechanical edits per file. Do not redesign component internals beyond surface styling.

### 6. Verify
Run the app's dev server and check, at desktop (about 1440px) and mobile (about 390px) widths:
- Every route renders inside the new shell, and the active nav item is highlighted correctly.
- Sidebar links navigate; the drawer opens and closes on mobile.
- Filters, language switching, profile menu, and modals still work.
- No new console errors, no horizontal scroll, consistent spacing between pages.

Then run the project's build or test commands if they exist (for example `npm run build`). Work through the checklist at the end of `reference/sidebar-layout.md` and report anything you could not verify.

## Output
Finish with a short summary: files changed, the new shell structure, any deviations from the tokens, and anything left for the user to decide.
