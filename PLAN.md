# pbom — Implementation Plan

Goal (see AGENTS.md): keyboard-driven TUI managing a project bill of materials.
Items have name, cost, quantity, supplier. TOML save/load, auto-load `pbom.toml` at startup.

## 1. Dependencies

Add via `blood pkg add`:

- `tui` — full-screen terminal UI (Runtime, widgets, key events). Brings transitive `terminal`.
- `toml` — parse/emit TOML for save/load.

Manifest deps in `package.blood` will look like:

```blood
Dep { name: "tui", source: .Blood, caps: [.Env], allow_ffi: true }
Dep { name: "toml", source: .Blood }
```

(Exact form confirmed by the tool when adding; `--dry-run` already validated both.)

## 2. File layout

| File | Contents |
|---|---|
| `package.blood` | manifest + deps (`toml`, `tui`, `terminal`, `ui.tokens`) |
| `main.blood` | entry point: runtime wiring, auto-load `pbom.toml` at start |
| `model.blood` | `Item` struct, `State` (list, selection, mode), pure mutations |
| `app.blood` | `Msg` enum, key decoding, dispatch (messages → model + IO) |
| `persist.blood` | TOML encode/decode for `Vec<Item>` |
| `render.blood` | draw functions (table, modal form dialog, prompts, hints) |
| `*_tests.blood` | unit tests: model, persist, app dispatch, render (TestApp) |

Keep model/persist free of TUI types so they are unit-testable; render/draw isolated.

## 3. Data model (`model.blood`)

```blood
pub struct Item {
    name: str,
    cost: f64,        // unit price
    quantity: u64,
    supplier: str,
}
```

- `cost` as `f64` (money with cents); display formatted with 2 decimals.
- `quantity` as `u64` (counts of materials).
- App state enum:

```blood
pub enum Mode {
    Browse            // list navigation; Enter opens the edit dialog
    Form              // modal dialog: add new item or edit target item
    ConfirmDelete     // y/n confirmation
}
pub struct Form { name, cost, quantity, supplier: str, focus: u64, target: Option<u64>, return_to: Mode }
pub struct State { items: Vec<Item>, selected: u64, mode: Mode, form: Form, status: str }
```

Pure functions on `State` (no effects): `add`, `remove_selected`, `move_sel(+1/-1)`,
`begin_add`, `begin_edit(f)` (prefills the form, focuses field `f`), `edit_selected`
(Enter: full edit dialog on the cursor row), `focus_field(±1)` (Tab cycling with
wraparound), `push_char`/`pop_char` (focused field), `commit` (validates all fields,
applies add/update), `cancel`.

Validation rules: name non-empty after trim; cost parses via `std.num.parse_f64` and >= 0;
quantity parses via `std.num.parse_u64`. On failure the first invalid field gets focus and
the error shows inside the dialog; the form stays open.

## 4. Keymap

| Key | Action |
|---|---|
| `Up`/`k`, `Down`/`j` | move selection (clamped) |
| `n` | new item. open the modal add dialog (name, cost, quantity, supplier) |
| `d` | confirm-delete prompt (`y` deletes, anything else cancels) |
| `Enter` | open the edit dialog for the cursor row; in the dialog, validate + save |
| `Tab` / `Shift+Tab` / `↓` / `↑` | cycle the focused dialog field (wrapping) |
| `r`/`c`/`s` | open the dialog prefilled, focused on name/cost/supplier |
| `+/-` | increase / decrease quantity of the item on the cursor row |
| `S` | save to TOML (`pbom.toml` in cwd) |
| `L` | load TOML (`pbom.toml` in cwd) |
| `Esc` | cancel current mode / close the dialog |
| `q` | quit |

All actions routed through a single `Msg` enum fed to `tui.run`'s `on` handler.

## 5. Persistence (`persist.blood`)

TOML shape:

```toml
[[item]]
name = "Oak plank"
cost = 12.5
quantity = 4
supplier = "TimberCo"
```

- `pub fn encode(items: Vec<Item>) -> str` via `toml` package (inspect its API after add;
  fall back to hand-rolled emit if the package's writer is awkward — format above is stable).
- `pub fn decode(s: str) -> Vec<Item> fails { Malformed }` — reject unknown/missing fields
  with a clear error surfaced on the status line.
- IO: `std.sys.Fs.exists("pbom.toml")` + `read_text` / `std.sys.write_text`.

## 6. Startup & main loop (`main.blood`)

1. If `pbom.toml` exists in cwd → load (errors shown, not fatal; start empty on failure).
2. `tui.Runtime.new<Msg>(...)`, then `tui.run(rt, state, config, wch, rx_ch, draw, on, on_event)`.
3. Draw: bordered table with header row (`Name | Cost | Qty | Supplier`), highlighted selected
   row, status line at bottom (current mode hints / errors / totals optional).
   Use `v.text_untrusted` for user-provided strings; fit columns with `ui.tokens.fit`.
4. Add/edit: a centered modal dialog (`tui.kit.modal` overlay with backdrop) showing all
   four fields at once; the focused field is highlighted with a block cursor, Tab cycles
   fields, Enter saves, Esc cancels. Validation errors render inside the dialog.

## 7. Testing

- `model.blood`: add/remove/move/validation logic — plain unit tests.
- `persist.blood`: encode→decode round trip; malformed input fails cleanly. Use
  `std.r#test.TempDir` or `MemFs` for file IO paths.
- UI: smoke-test the draw function headless if `pkg/tui`'s `TestApp` supports it (verify in
  `pkg/tui/README.md` after adding); otherwise keep logic tests and manual `blood build` run.
- Finish gate per skill: `blood check` + `blood lint` + `blood test`.

## 8. Milestones

1. ✅ **Scaffold**: add deps, define `Item`/`State`/`Msg`, model unit tests pass.
2. ✅ **Persistence**: TOML encode/decode + round-trip tests; auto-load on start.
3. ✅ **Browse UI**: table render, navigation, quit — runnable app.
4. ✅ **Mutations**: modal add/edit dialog with Tab field cycling, delete w/ confirm, validation.
5. ✅ **Save/load shortcuts** (`S`/`L`) wired to persist module.
6. ✅ **Polish**: column widths, status messages, empty-list state; final check/lint/test/build.

## Open questions (defaults chosen)

- Save path: prompt with default `pbom.toml`, or always `pbom.toml` in cwd? → decided: fixed `pbom.toml` in cwd (per AGENTS.md; no path prompt).
- Quantity integer vs. fractional (e.g. 2.5 m of cable)? → integer for now.
- Duplicate names allowed / merge on add? → allowed, no merging.
