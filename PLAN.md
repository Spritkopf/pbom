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
| `render.blood` | draw functions (table, prompts, hints) |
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
    Browse            // list navigation
    Add               // new-item form
    EditField(Field)  // editing r/c/q/s of selected item
    ConfirmDelete     // y/n confirmation
}
pub struct State { items: Vec<Item>, selected: u64, mode: Mode, input: str, status: str }
```

Pure functions on `State` (no effects): `add`, `remove_selected`, `move_sel(+1/-1)`,
`begin_add`, `begin_edit_field(f)`, `commit_input` (validates + writes field), `cancel`.

Validation rules: name non-empty after trim; cost parses via `std.num.parse_f64` and >= 0;
quantity parses via `std.num.parse_u64`. Invalid input → status-line error, stay in mode.

## 4. Keymap

| Key | Action |
|---|---|
| `Up`/`k`, `Down`/`j` | move selection (clamped) |
| `a` | add mode: form for name, cost, quantity, supplier (Tab/Enter next field) |
| `d` | confirm-delete prompt (`y` deletes, anything else cancels) |
| `Enter` | select item → edit menu hint; in forms, commit current field |
| `r`/`c`/`q`/`s` | edit name/cost/quantity/supplier of selected item (inline input) |
| `S` | save to TOML (path from prompt/default `pbom.toml`) |
| `L` | load TOML (prompt default `pbom.toml`) |
| `Esc` | cancel current mode / clear status |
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
4. Input prompts (add/edit fields): `tui.text_input`/`input_box` leaf in an overlay or inline row.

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
4. ✅ **Mutations**: add form, delete w/ confirm, field edits (`r/c/q/s`) with validation.
5. ✅ **Save/load shortcuts** (`S`/`L`) wired to persist module.
6. ✅ **Polish**: column widths, status messages, empty-list state; final check/lint/test/build.

## Open questions (defaults chosen)

- Save path: prompt with default `pbom.toml`, or always `pbom.toml` in cwd? → decided: fixed `pbom.toml` in cwd (per AGENTS.md; no path prompt).
- Quantity integer vs. fractional (e.g. 2.5 m of cable)? → integer for now.
- Duplicate names allowed / merge on add? → allowed, no merging.