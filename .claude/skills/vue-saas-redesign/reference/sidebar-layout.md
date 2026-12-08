# Sidebar Layout Reference

Patterns for the SaaS app shell. Adapt names to the app; keep the structure.

## Markup skeleton (root layout, e.g. `App.vue`)

```vue
<template>
  <div class="app-shell">
    <!-- Mobile top bar: hidden on desktop -->
    <header class="mobile-bar">
      <button class="icon-btn" aria-label="Open navigation" @click="sidebarOpen = true">
        <!-- inline SVG menu icon -->
      </button>
      <span class="brand-name">{{ t('nav.companyName') }}</span>
    </header>

    <div v-if="sidebarOpen" class="sidebar-overlay" @click="sidebarOpen = false"></div>

    <aside class="sidebar" :class="{ open: sidebarOpen }">
      <div class="sidebar-brand">
        <span class="brand-name">{{ t('nav.companyName') }}</span>
        <span class="brand-sub">{{ t('nav.subtitle') }}</span>
      </div>

      <nav class="sidebar-nav" aria-label="Primary">
        <router-link
          v-for="item in navItems"
          :key="item.to"
          :to="item.to"
          class="nav-item"
          active-class="active"
          :aria-current="$route.path === item.to ? 'page' : undefined"
        >
          <svg class="nav-icon" viewBox="0 0 24 24" aria-hidden="true"><path :d="item.icon" /></svg>
          <span>{{ t(item.labelKey) }}</span>
        </router-link>
      </nav>

      <div class="sidebar-footer">
        <LanguageSwitcher />
        <ProfileMenu @show-profile-details="..." @show-tasks="..." />
      </div>
    </aside>

    <div class="main-column">
      <div class="page-toolbar"><FilterBar /></div>
      <main class="main-content"><router-view /></main>
    </div>

    <!-- existing modals stay here, unchanged -->
  </div>
</template>
```

Notes:
- `navItems` is built from the app's existing routes and translation keys. Use `exact-active`/path match for `/` so it is not active on every page.
- Close the drawer on navigation: `watch(() => route.path, () => { sidebarOpen.value = false })`.
- Keep `<router-view />` and the modals where they are logically; only the surrounding shell changes.

## Shell CSS

```css
body { font-family: var(--font-sans); background: var(--color-bg); color: var(--color-text); }

.app-shell { min-height: 100vh; }

.sidebar {
  position: fixed; inset: 0 auto 0 0;
  width: var(--sidebar-width);
  display: flex; flex-direction: column;
  background: var(--color-sidebar-bg);
  border-right: 1px solid var(--color-sidebar-border);
  z-index: 200;
}
.sidebar-brand { padding: var(--space-6) var(--space-5); border-bottom: 1px solid var(--color-sidebar-border); }
.brand-name { display: block; color: var(--color-sidebar-text-active); font-size: var(--text-lg); font-weight: var(--weight-bold); }
.brand-sub { display: block; margin-top: var(--space-1); color: var(--color-text-muted); font-size: var(--text-xs); }

.sidebar-nav { flex: 1; overflow-y: auto; padding: var(--space-4) var(--space-3); display: flex; flex-direction: column; gap: var(--space-1); }
.nav-item {
  display: flex; align-items: center; gap: var(--space-3);
  padding: var(--space-2) var(--space-3);
  border-radius: var(--radius-sm);
  color: var(--color-sidebar-text);
  font-size: var(--text-sm); font-weight: var(--weight-medium);
  text-decoration: none;
  transition: background var(--transition-fast), color var(--transition-fast);
}
.nav-item:hover { background: var(--color-sidebar-hover); color: var(--color-sidebar-text-active); }
.nav-item.active { background: var(--color-sidebar-active); color: var(--color-sidebar-text-active); }
.nav-item:focus-visible { outline: none; box-shadow: var(--focus-ring); }
.nav-icon { width: 20px; height: 20px; fill: none; stroke: currentColor; stroke-width: 1.75; stroke-linecap: round; stroke-linejoin: round; }

.sidebar-footer { padding: var(--space-4); border-top: 1px solid var(--color-sidebar-border); display: flex; flex-direction: column; gap: var(--space-3); }

.main-column { margin-left: var(--sidebar-width); min-height: 100vh; display: flex; flex-direction: column; }
.page-toolbar { position: sticky; top: 0; z-index: 100; background: var(--color-surface); border-bottom: 1px solid var(--color-border); }
.main-content { flex: 1; width: 100%; max-width: var(--content-max-width); margin: 0 auto; padding: var(--space-6) var(--space-8); }

.mobile-bar, .sidebar-overlay { display: none; }

@media (max-width: 768px) {
  .sidebar { transform: translateX(-100%); transition: transform 200ms ease; }
  .sidebar.open { transform: translateX(0); box-shadow: var(--shadow-md); }
  .sidebar-overlay { display: block; position: fixed; inset: 0; background: rgba(15, 23, 42, 0.5); z-index: 150; }
  .mobile-bar { display: flex; align-items: center; gap: var(--space-3); height: var(--header-height); padding: 0 var(--space-4); background: var(--color-surface); border-bottom: 1px solid var(--color-border); position: sticky; top: 0; z-index: 100; }
  .main-column { margin-left: 0; }
  .main-content { padding: var(--space-4); }
}
```

## Shared surface patterns

```css
.card { background: var(--color-surface); border: 1px solid var(--color-border); border-radius: var(--radius-lg); box-shadow: var(--shadow-sm); padding: var(--space-6); }
.page-header { margin-bottom: var(--space-6); }
.page-header h2 { font-size: var(--text-3xl); font-weight: var(--weight-bold); color: var(--color-text); }
.page-header p { margin-top: var(--space-1); font-size: var(--text-sm); color: var(--color-text-muted); }
.badge { display: inline-block; padding: 2px var(--space-2); border-radius: var(--radius-full); font-size: var(--text-xs); font-weight: var(--weight-semibold); }
```

Spacing rules: space between sections is `--space-6`; between related controls `--space-3`/`--space-4`; card padding `--space-6` (`--space-4` on mobile). Map any other value to the nearest scale step.

## Worked example: this repo's `client/src/App.vue`

| Before | After |
| --- | --- |
| `.top-nav` sticky white bar, 70px | `.sidebar` fixed left, 256px, dark |
| `.nav-container` flex row, max-width 1600px | `.sidebar` column layout; content moves to `.main-column` |
| `.logo` (h1 + `.subtitle`) | `.sidebar-brand` (name + sub) |
| `.nav-tabs a` (6 links, blue active underline) | `.sidebar-nav .nav-item` with icons, filled active state |
| `<LanguageSwitcher />`, `<ProfileMenu />` in the top bar | `.sidebar-footer` |
| `<FilterBar />` under the top bar | `.page-toolbar` at the top of `.main-column` |
| `.main-content` max-width 1600px, padding 1.5rem 2rem | same element, `--content-max-width`, `--space-6 / --space-8` |

Routes to include: `/` (nav.overview), `/inventory`, `/orders`, `/spending` (nav.finance), `/demand` (nav.demandForecast), `/reports`. The "Reports" label is currently hardcoded; add a translation key rather than leaving it hardcoded if you touch it.

## Verification checklist

- [ ] All routes render inside the shell; active item is correct (including `/`).
- [ ] No top nav bar remains on desktop.
- [ ] Sidebar is fixed; main content scrolls independently of it.
- [ ] Mobile (390px): hamburger opens the drawer, overlay and link click close it, no horizontal scroll.
- [ ] Filter bar, language switcher, profile menu, and modals work as before.
- [ ] Only tokens used for color, spacing, radius, and shadow in new or edited CSS.
- [ ] Keyboard: Tab reaches every nav item with a visible focus ring; `aria-current` set on the active link.
- [ ] Text contrast meets 4.5:1 (notably sidebar text on the dark background).
- [ ] No new console errors; `npm run build` succeeds.
