# 🦊 ferox v0.3.2+shinsei.1

> Released: 2026-12-14 · Fork of [frkdrgt/ferox](https://github.com/frkdrgt/ferox), based on upstream 0.3.2

---

## ✨ What's New

### 🔢 Number-like text stays exactly as stored

Text values that happen to look like numbers are no longer reformatted. A `text` column holding `000010` used to show `10`; SAP-style order and item numbers (`0010000007` / `000010`), zip codes, `+10`, `1e5`, `0.10` and integers too large for 64 bits now keep every character.

- `numeric(p,s)` values such as `10.50` and `43.000` are right-aligned with the other numbers; zero-padded identifiers stay left-aligned
- Sorting is numeric for number-like text, and consistent for columns that mix both kinds of value
- The filter builder quotes such values (`= '000010'`), which works for both text and numeric columns

### 📋 Copy qualified name

Right-click a table, view or materialized view in the schema browser → **Copy qualified name** copies `schema.table`, ready to paste into a query. Each part is quoted only when needed: `public.users`, `public."Users"`, `public."order"`, `"My Schema".t`.

### 🔍 Filter / Exclude by Selection

pgAdmin-style filtering in browse mode: a funnel ▾ menu in the filter bar and a **Filter** submenu on the cell right-click menu. Works on a single cell (`= value`, `IS DISTINCT FROM`, `IS NULL`) or a multi-row selection (`IN (…)` / `NOT IN (…)`).

### 🔄 Updates follow this fork

The update check now looks at this fork's releases and understands `+shinsei.<n>` revisions.

The About window shows the fork version alongside the upstream version it is based on, and links both repositories.

### 💻 `ferox --version`

`ferox --version` (or `-V`) prints the version (`0.3.2+shinsei.1`) and exits without opening a window.

---

## 📦 Downloads

| Platform | File |
|---|---|
| Windows x64 | `ferox-windows-x64.exe` |
| Linux x64 | `ferox-linux-x64.tar.gz` |

macOS builds aren't published by this fork for now; build from source or use upstream's releases.
