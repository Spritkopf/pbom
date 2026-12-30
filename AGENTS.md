# General

This is a Blood package (`package.blood` + `.blood` files).
Use the skill at $HOME/.blood/default/share/skill/SKILL.md for instruction how to use the language and its tools.
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
Run `blood check` and `blood test` after edits (both auto-sync disk).

# Goal: TUI tool 'pbom'

The  goal of this package is to create a TUI application that manages the materials used in a project. The name `pbom` stands for "Project Bill of Materials". The application will allow users to add, remove, and view material. The items have metadata like cost, quantity, and supplier. The application will also allow users to save the list as a toml file and load it back from a toml file. The application will be keyboard driven with shortcuts for all actions.

# Features:

- TUI interface, keyboard driven with shortcuts
- The list of materials is displayed in a table with columns for name, cost, quantity, and supplier
- The user can navigate the list with arrow keys (`j`/`k` also possible) and select an item with `Enter`
- Add new materials with metadata (cost, quantity, supplier) (shortcut: `a`)
- Delete materials from the list (shortcut: `d`), confirmation needed
- Edit selected item (select with `Enter`)
- Edit specific fields directly (Rename: `r`, Cost: `c`, Quantity: `q`, Supplier: `s`)
- The pbom can be saved as a toml file (shortcut: `S`) and loaded from a toml file (shortcut: `L`)
- When opening the tool, it automatically loads the pbom.toml file in the current working directory if it exists




