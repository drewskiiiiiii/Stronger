# UI conventions

Keep new screens consistent with these sizes (Tailwind classes in `src/app.jsx`; colours always come from the `th-*` theme tokens).

| Element | Rule |
|---|---|
| Touch targets | At least 44px high/wide. |
| Primary call to action | `min-h-[48px]`, `rounded-xl`, `text-sm font-black`, solid accent, normal case. |
| Standard button | `min-h-[44px]`, `px-4`, `rounded-xl`, `text-xs font-bold`; secondary = `bg-th-elevated border border-th-line`. |
| Chip / tab / toggle | Same as a standard button; the selected one is solid accent (normal case). |
| Icon button | `min-w-[44px] min-h-[44px]`, `rounded-xl`. |
| Destructive | Red `#F43F5E` text + border (solid red only inside the confirm dialog). |
| Card | `bg-th-card border border-th-line rounded-xl p-4`; compact list rows `p-3`; empty states `p-5` dashed. |
| Input / select | `min-h-[44px]`, `rounded-xl`, `px-3`, inherit the 16px base size (prevents iOS zoom). |
| Exercise names | Active workout card `text-xl font-black` (with an accent "Exercise n of N" caption); program detail rows `text-base font-black`; history `text-sm font-bold`. |
| Headings | Page title `h2 text-lg font-black` (sentence case); card title `h3 text-sm font-black`. Small eyebrow labels may stay uppercase. |
| Text scale | 10px captions, 11px small, `text-xs` (12px) controls/body, `text-sm` (14px) titles. No 9/12/13px. |

`node scripts/normalize-ui.js` re-applies the button/card/input sizing rules to `src/app.jsx` (safe to re-run).

## Command look (default theme "Command")
- Palette (tokens in `THEMES` in `src/app.jsx`): bg `#0B0F14`, panels `#111820`, elevated `#18212B`, borders `#293441`, accent `#4C9AFF`, text `#E8EDF3` / muted `#8995A3`. Status colours: green `#31D583` done, amber `#F59E0B` attention, red `#F43F5E` critical, blue accent = active/info. Older themes stay selectable; devices on Fitbod Black / Stealth Ember move to Command once (`SKIN_VERSION`).
- Shapes: `rounded-lg` 8px, `rounded-xl`/`2xl` 10px, sheets 12px; buttons are no longer pills.
- Type: Inter for UI, IBM Plex Mono for every `tabular-nums` value (timers, sets x reps, dates). Both fonts are optional (system fallback offline).
- Layout: below 768px a bottom tab bar; from 768px the same `nav` becomes a 15rem left sidebar (with Settings) and the header shows the page title and date.
- Global interaction states (hover, focus ring, active press, disabled) live in `src/input.css`; icons are Lucide paths in `ICONS` (no emoji in the UI).
