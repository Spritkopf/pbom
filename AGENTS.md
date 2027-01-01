# General

This is a Blood package (`package.blood` + `.blood` files).
Use the skill at $HOME/.blood/default/share/skill/SKILL.md for instruction how to use the language and its tools.
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
Run `blood check` and `blood test` after edits (both auto-sync disk).

# Goal: TUI tool 'pbom'

The  goal of this package is to create a TUI application that manages the materials used in a project. The name `pbom` stands for "Project Bill of Materials". The application will allow users to add, remove, and view material. The items have metadata like cost, quantity, and supplier. The application will also allow users to save the list as a toml file and load it back from a toml file. The application will be keyboard driven with shortcuts for all actions.

# Features:

- TUI interface, keyboard driven with shortcuts
- The list of materials is displayed in a table with columns for name, cost, quantity, supplier, and comments; the cursor row is always highlighted. A comments cell that would spill over the line is truncated with an ellipsis (…)
- The user can navigate the list with arrow keys (`j`/`k` also possible)
- `Enter` opens the edit dialog for the item under the cursor
- Adding and editing share one centered modal dialog that shows all fields (name, cost, quantity, supplier, comments) at once: `n` adds a new material, `Enter` edits the cursor row
- when adding a new material, the quantity field is pre-filled with `1` and the cost field is pre-filled with `0.00`, so that entering a name is enough to add a new material with default values for the other fields
- In the dialog: `Tab`/`Shift+Tab` and `↓`/`↑` cycle the focused field (wrapping), `Enter` validates all fields and saves, `Esc` cancels; a validation error focuses the first invalid field and is shown inside the dialog
- Comments are edited in a native single-line input like every other field; long text scrolls horizontally to keep the caret visible (the value stays one logical string, newlines are never typed)
- Edit a specific field directly by opening the dialog focused on it (Rename: `r`, Cost: `c`, Supplier: `s`, Comments: `C`)
- Increase/decrease the quantity of the item on the cursor row with `+`/`-`
- Delete materials from the list (shortcut: `d`), confirmation needed (`y` confirms, anything else cancels)
- The pbom can be saved as a toml file (shortcut: `S`) and loaded from a toml file (shortcut: `L`)
- Quit with `q` or Ctrl-C
- When opening the tool, it automatically loads the pbom.toml file in the current working directory if it exists
- The toml file contains a general section with the project name; every item table carries all fields including comments (an item without one fails to load)
- When the tool is opened without a pbom.toml file in the current working directory, it starts with an empty list of materials and asks for the project name in a centered modal dialog (the project name is stored in the general section of the toml file)

# Material Properties

- Name: string, non-empty after trim, mandatory
- Cost: f64 (money with cents), mandatory, can be zero, displayed formatted with 2 decimals
- Quantity: u64 (counts of materials), mandatory, can be zero
- Supplier: string, optional, can be empty
- Comments: string, optional, can be empty



