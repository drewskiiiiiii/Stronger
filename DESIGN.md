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

## Iron look (default theme "Iron")
- Palette (tokens in `THEMES`, `src/app.jsx`): bg `#090A0B`, secondary `#111315`, cards `#181B1E`, borders `#292D31`, lime accent `#B5F23D`, text `#F4F5F2` / muted `#92989D`. Lime is reserved for completed sets, active selections, progress, PRs and the main action; amber/red are for warnings/destructive. Command, Fitbod, Steel and the other themes stay selectable; devices on an older default move to Iron once (`SKIN_VERSION`).
- Small radii (6-8px), 1px borders, no blur/glass, Inter with tabular numerals (`tabular-nums`), large numerals for set weight/reps and dashboard stats.
- Layout: bottom tab bar below 768px, left sidebar from 768px. Home = next workout + Start, streak / weekly volume / program / week tiles, recent PRs, upcoming workouts (numbers come from `dashStats`).
- Stats: lime SVG `LineChart` per exercise, volume bars with axis, 8-week consistency bars.
- Motion (`src/input.css`): 180ms screen fade, set-complete pop, bar grow, reveal. All disabled under prefers-reduced-motion.
