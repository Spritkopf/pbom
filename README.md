# pbom — Project Bill of Materials

A keyboard-driven TUI for managing the materials used in a project. Written in
[Blood](https://github.com/anomalyco/blood).

Each material has a name, cost, quantity, supplier, and comments. The list is shown in
a table with a highlighted cursor row and can be saved to / loaded from a TOML file
(`pbom.toml`). If no `pbom.toml` exists in the current directory, pbom starts empty
and asks for a project name.

## Screenshots

![pbom screenshot1](./screenshot1.png)
![pbom screenshot2](./screenshot2.png)
## Features

- Table view of all materials (name, cost, quantity, supplier, comments) with a
  highlighted cursor row
- Add/edit via one centered modal dialog
- Edit a single field directly: rename (`r`), cost (`c`), supplier (`s`), comments (`C`)
- Increase/decrease quantity with `+` / `-`
- Delete with confirmation (`d`, then `y`)
- Save (`S`) and load (`L`) the project as `pbom.toml`; auto-loaded at startup

## Key bindings

| Key | Action |
|---|---|
| `↑`/`k`, `↓`/`j` | move the cursor |
| `Enter` | edit the item under the cursor |
| `n` | add a new material |
| `Tab` / `Shift+Tab`, `↑`/`↓` | cycle fields in the dialog |
| `r` / `c` / `s` / `C` | edit name / cost / supplier / comments directly |
| `+` / `-` | increase / decrease quantity |
| `d` | delete (confirm with `y`) |
| `S` / `L` | save / load `pbom.toml` |
| `Esc` | cancel / close dialog |
| `q` or Ctrl-C | quit |

## Build & run

```sh
blood build   # produces ./pbom
./pbom        # runs the TUI in the current directory
```

Run `blood check` and `blood test` after changes to validate and test the package.

## AI disclaimer

This project was purely written by an LLM. I am using this project to explore the capabilities of local LLMs for software development. More specifically I exclusively used a self hosted Qwen4 35B A3B in a 'spec driven vibe codnig' approach: I wrote the AGENTS.md myself let the AI derive a plan.
Further features I draft as Github issues and let the AI implement them and publish PR's.

## Blood version

Since Blood is still in early development, APIs may change and break. The current version builds with blood v0.0.30
