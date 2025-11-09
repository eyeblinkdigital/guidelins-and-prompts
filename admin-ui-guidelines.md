# Admin UI guidelines — TailAdmin + DaisyUI (Base Template)

Use this document as the **single source of truth** whenever generating or modifying UI code for my admin app. All outputs must follow these standards by default.

---

## 0) Tech Stack & Sources

- **CSS framework:** Tailwind CSS
- **Component library:** DaisyUI (as a Tailwind plugin)
- **Admin template base:** **TailAdmin (free version)** — use its structure, layout patterns, utilities, and component compositions as your **only** visual baseline. Deviation is allowed only for small adjustments explicitly listed here.
- **Icons:** Font Awesome (preferred) and Heroicons (only if TailAdmin already uses it), consistent sizing.
- **JS runtime/build:** Vite or Next.js (CSR/SSR fine). For quick prototypes you must use **CDN links**.

---

## 1) Project Preparation (once)

**IMPORTANT:** Always use **CDN links** for Tailwind, DaisyUI, and Font Awesome unless I explicitly ask for a framework-integrated build.

1. **Install & configure (for local dev only):**
2. **Load base assets via CDN:**
   - Tailwind + DaisyUI plugin
   - TailAdmin base layout patterns (sidebar, topbar, content grid)
3. **Tailwind config tokens (when applicable):** define a DaisyUI theme extending TailAdmin palette. Keep tokens stable (spacing, radii, shadows, z-index).
4. **Global layout primitives:**
   - App shell: **Left sidebar** (collapsible) + **Top bar** (actions/search/profile) + **Centered workspace** with max-width to avoid overly wide content on desktop.
   - Use TailAdmin’s container and grid utilities for consistent gutters.
5. **Component mapping:** When asked for a UI element, first map it to the closest **TailAdmin example**. If missing, combine **DaisyUI** components minimally to match TailAdmin look.
6. **Behavioral rules:**
   - **No `alert()` dialogs.** Use **DaisyUI `modal`** for confirmations, destructive actions, and long messages; use **non-intrusive toasts/notifications** for success/info.
   - **Routing:** Left menu links must point to existing pages; highlight active item; breadcrumbs mirror the URL hierarchy.
   - **Accessibility:** Use semantic HTML, `aria-*` for interactive parts; keyboard focus states must be visible.

---

## 2) Design Tokens & Conventions (stable)

- **Theme name:** `tailadminTheme`
- **Typography:**
  - Headings: TailAdmin defaults (`text-2xl/3xl` for page titles), body `text-sm`/`text-base`.
  - Use `font-medium` for labels, `font-semibold` for section titles.
- **Spacing:** Base unit `4` (`1rem`). Page sections `py-6`, cards `p-6`, form fields `mb-4`.
- **Radii:** Cards & inputs `rounded-2xl` for modern look (consistent with TailAdmin vibe).
- **Shadows:** Use TailAdmin’s default `shadow-sm`/`shadow` for cards; `shadow-lg` for modals.
- **Layout width:** Main workspace constrained to `max-w-screen-2xl` and centered; do **not** stretch full width unless specifically asked.
- **Icons:** Font Awesome classes (e.g., `fa-solid fa-gear`). Size via `text-[length]` utilities; color via text classes.
- **Color usage:** Follow TailAdmin palette; success/info/warn/danger via DaisyUI variables (`--su`, `--in`, `--wa`, `--er`).

**Tailwind config (reference for non-CDN builds):**

```js
// tailwind.config.js (excerpt)
module.exports = {
  content: ["./index.html", "./src/**/*.{js,ts,jsx,tsx,html}"],
  theme: { extend: { container: { center: true, padding: "1rem" } } },
  plugins: [require("daisyui")],
  daisyui: {
    themes: [
      {
        tailadminTheme: {
          "primary": "#3b82f6",
          "secondary": "#6366f1",
          "accent": "#22d3ee",
          "neutral": "#111827",
          "base-100": "#0b1220",
          "base-200": "#111827",
          "base-300": "#1f2937",
          "info": "#38bdf8",
          "success": "#22c55e",
          "warning": "#f59e0b",
          "error": "#ef4444",
        },
      },
    ],
    darkTheme: "tailadminTheme",
  },
}
```

---

## 2A) Theme Management: Easy Color Updates (4‑color input)

**Goal:** Provide **four brand colors** (primary, secondary, accent, base/neutral) and have the UI adopt them **without rebuilds**, in **CDN mode**.

### A. Runtime theme with DaisyUI CSS variables (CDN‑friendly)

DaisyUI compiles themes to CSS variables and uses `hsl(var(--p))` etc. Inject a `<style>` tag at runtime that defines the variables in **HSL numeric format**.

```html
<!-- Place near the end of <head> after loading Tailwind+DaisyUI -->
<script>
  // 1) Provide exactly 4 inputs (hex ok) and optional status colors
  window.BRAND_THEME = {
    primary:   "#2563eb",
    secondary: "#9333ea",
    accent:    "#06b6d4",
    base:      "#0b1220", // used for base-100
    info:      "#38bdf8",
    success:   "#22c55e",
    warning:   "#f59e0b",
    error:     "#ef4444",
  };

  // 2) Helpers: hex -> "H S% L%" (numbers only, as DaisyUI expects)
  function hexToHslNums(hex){
    hex = hex.replace('#','');
    if (hex.length===3) hex = hex.split('').map(c=>c+c).join('');
    const r = parseInt(hex.slice(0,2),16)/255,
          g = parseInt(hex.slice(2,4),16)/255,
          b = parseInt(hex.slice(4,6),16)/255;
    const max = Math.max(r,g,b), min = Math.min(r,g,b);
    let h, s, l = (max+min)/2;
    const d = max-min;
    if (d===0){ h=0; s=0; } else {
      s = l>0.5 ? d/(2-max-min) : d/(max+min);
      switch(max){
        case r: h = (g-b)/d + (g<b?6:0); break;
        case g: h = (b-r)/d + 2; break;
        case b: h = (r-g)/d + 4; break;
      }
      h *= 60;
    }
    return `${Math.round(h)} ${Math.round(s*100)}% ${Math.round(l*100)}%`;
  }

  function applyBrandTheme(t){
    const p  = hexToHslNums(t.primary);
    const s  = hexToHslNums(t.secondary);
    const a  = hexToHslNums(t.accent);
    const b1 = hexToHslNums(t.base);
    const info = t.info?hexToHslNums(t.info):'198 93% 60%';
    const success = t.success?hexToHslNums(t.success):'142 72% 45%';
    const warning = t.warning?hexToHslNums(t.warning):'38 92% 50%';
    const error   = t.error?hexToHslNums(t.error):'0 84% 60%';

    const css = `:root{
  --p:${p};
  --s:${s};
  --a:${a};
  --n:${b1};
  --b1:${b1};
  --in:${info};
  --su:${success};
  --wa:${warning};
  --er:${error};
}`;

    let el = document.getElementById('brand-theme');
    if(!el){ el = document.createElement('style'); el.id='brand-theme'; document.head.appendChild(el); }
    el.textContent = css;
  }

  applyBrandTheme(window.BRAND_THEME);
</script>
```

**How it works:** DaisyUI tokens (e.g., `bg-primary`, `text-secondary`, `btn-primary`, `bg-base-100`) read `--p`, `--s`, `--a`, `--b1` from `:root`. Changing the 4 hex values updates the entire palette instantly.

### B. Optional: Multiple brand presets & switching

Provide an array of brand presets and swap at runtime (e.g., theme switcher or per-tenant branding):

```html
<script>
  const THEMES = {
    ocean:   { primary:'#0ea5e9', secondary:'#6366f1', accent:'#22d3ee', base:'#0b1220' },
    forest:  { primary:'#16a34a', secondary:'#065f46', accent:'#14b8a6', base:'#0b1220' },
  };
  function setTheme(name){ applyBrandTheme(THEMES[name]); }
  // setTheme('ocean');
</script>
```

### C. Static build alternative (Tailwind config)

If/when moving off CDN, define a DaisyUI theme in `tailwind.config.js` and select it via `data-theme="tailadminTheme"`. For day‑to‑day CDN prototypes, prefer **A**.

---

## 3) Layout Contract (App Shell)

All pages must include:

- **Top Bar:** left (breadcrumb), center (page title), right (actions: search, add/create, notifications, profile menu).
- **Left Sidebar:** fixed, scrollable with groups and icons; active state highlighted. Collapsible on `<lg`.
- **Content Area:** centered workspace, single-column for forms; responsive grid for cards/tables.
- **Footer (optional):** subtle, matches TailAdmin.

**Mandatory elements per page:**

- **Breadcrumbs** (no duplicates).
- **Page title** (one instance).
- **Primary action** (top-right or within header card).
- **Consistent spacing** between sections.

---

## 4) Component Catalog (use these first)

Map each request to TailAdmin + DaisyUI primitives:

- **Navigation:** sidebar (sections + items), topbar menus, breadcrumb.
- **Forms:** stacked form with labels, input, select, textarea, checkbox, radio; field help text; validation states.
- **Data display:** cards, tables (sticky header, responsive overflow), badges, avatars, tabs.
- **Feedback:** modal (confirm/cancel), drawer (optional), toast/alert (non-blocking), empty states with call-to-action.
- **Utilities:** pagination, search input, filters panel, datepicker (use DaisyUI input + any lightweight lib when needed), dropdown menus.

**Rules:** Prefer TailAdmin demo compositions; if missing, combine DaisyUI components minimally and keep TailAdmin styling.

---

## 5) Interaction Rules

- **Confirmations:** destructive = modal with explicit red action; success/info = toast top-right, auto-dismiss.
- **Routing:** left menu links must be correct; “Settings” must not point to “Locations.”
- **Buttons:** include icons when meaningful; position primary on the right.
- **Keyboard:** `Enter` submits primary form; `Esc` closes modals.
- **State:** loading uses skeletons or button spinners; disabled states styled.

---

## 6) Output Format Expectations

- **Default ask:** produce **one self-contained HTML file** using CDN links (Tailwind + DaisyUI + Font Awesome) **unless** I ask for a framework component.
- Keep **left sidebar** and **top bar** consistent across pages (same markup block). Highlight active menu.
- **No inline styles** unless necessary; use Tailwind utilities.
- **No redesign** unless explicitly requested; follow this base.

---

## 7) Minor Adjustments Allowed (and common ones)

- Tighten vertical spacing if content is dense (but keep page breathing).
- Normalize icon sizes and alignment.
- Ensure workspace width and card max-width are consistent.
- Replace any lingering default JS `alert()` with modal/notify.

---

## 8) Request Schema (what I will send you)

When I ask for a UI, I’ll include a compact spec you must follow. You must adhere to this JSON **schema** (pseudo) and mirror it in code.

```json
{
  "page": {
    "title": "string",
    "breadcrumbs": ["Home", "Section", "Page"],
    "activeSidebar": "menu-key",
    "primaryAction": { "label": "Create X", "icon": "fa-plus", "href": "/x/create" }
  },
  "layout": {
    "maxWidth": "2xl|3xl|full",
    "columns": 1
  },
  "sections": [
    { "type": "card", "title": "string", "body": "markdown|html" },
    { "type": "form", "title": "string", "fields": [
      { "name": "fieldId", "label": "Label", "component": "input|select|textarea|checkbox|radio|switch|datepicker", "placeholder": "", "required": true, "help": "", "icon": "fa-..." }
    ], "actions": [{ "label": "Save", "style": "primary", "icon": "fa-save" }] },
    { "type": "table", "title": "string", "columns": ["Name", "Status"], "rows": [["A", "Active"]], "pagination": true }
  ]
}
```

---

## 9) “Pinned Master Prompt” (paste me verbatim to generate UI)

> **SYSTEM / ALWAYS**: Use **TailAdmin (free)** as the exclusive visual and structural baseline, with DaisyUI and Tailwind. Keep the left sidebar, top bar, and content layout consistent across pages. No creative deviations unless requested. Use Font Awesome for icons. All alerts/confirmations must be DaisyUI **modals** or non-intrusive **toasts** (no native alerts). Breadcrumbs: exactly one instance. Page title: exactly one instance. Center the workspace, constrain width (default `max-w-screen-2xl`).
>
> **TASK**: Generate a single self-contained **HTML** file using CDN links (Tailwind, DaisyUI, Font Awesome) that implements the provided JSON spec exactly. Include the shared **sidebar** and **topbar** blocks (from this base) and highlight the active menu. For forms, use DaisyUI components and TailAdmin spacing. Ensure keyboard accessibility and clean focus states. Replace any destructive actions with modal confirmations.
>
> **INPUTS**: You receive a JSON spec (see schema above). If any field is missing, use sensible defaults from this base.
>
> **OUTPUTS**: Return a complete HTML file. No explanatory text—just the code block. Ensure links like `primaryAction.href` and sidebar routes are correct.

---

## 10) Example Mini Spec

```json
{
  "page": {
    "title": "Locations",
    "breadcrumbs": ["Dashboard", "Locations"],
    "activeSidebar": "locations",
    "primaryAction": { "label": "Create location", "icon": "fa-location-dot", "href": "/locations/new" }
  },
  "layout": { "maxWidth": "2xl", "columns": 1 },
  "sections": [
    { "type": "card", "title": "Overview", "body": "Manage your venues and addresses." },
    { "type": "table", "title": "All locations", "columns": ["Name", "City", "Status"],
      "rows": [["Riviera Hotel", "Tangier", "Active"], ["Belvedere Spa", "Marrakech", "Draft"]], "pagination": true }
  ]
}
```

---

## 11) Sidebar Structure Keys (reference)

Use these keys for `activeSidebar` and routing:
- `dashboard`, `forms`, `locations`, `orders`, `customers`, `analytics`, `settings`, `help`

---

## 12) Quality Checklist (run before returning code)

- [ ] Uses TailAdmin baseline (sidebar/topbar styles preserved)
- [ ] Exactly one breadcrumb block, one page title
- [ ] Left sidebar active state correct
- [ ] Workspace centered, constrained width
- [ ] No native alerts; modals/notifications used
- [ ] Buttons with appropriate icons
- [ ] Accessible: labels, focus states, keyboard behavior
- [ ] Links and routes point to correct pages
- [ ] No duplicated or missing sections

---

## 13) Prototype Mode (CDN snippet)

Use CDN links for quick demos; migrate to Vite/Next for production.

```html
<link href="https://cdn.jsdelivr.net/npm/daisyui@latest/dist/full.min.css" rel="stylesheet" />
<script src="https://cdn.tailwindcss.com"></script>
<script>
  tailwind.config = { plugins: [daisyui], daisyui: { themes: ["tailadminTheme"] } }
</script>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css" />
```
