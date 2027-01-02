# datagrid

A data grid for [Blood](https://blood-lang.org)'s `ui` package. It draws only the visible cells, so
ten million rows cost the same as ten.

It has a fixed header, row numbers, frozen and resizable columns that can be dragged to another place,
draggable scrollbars, a selection of several blocks of cells or whole rows with macOS keyboard shortcuts, text
that wraps, a place for an editor in a cell, and describes the current cell to screen readers. Rows share one height.

Early development: the API will change. Tested on macOS with Blood 0.0.25.

## Install

Add this to `package.blood`:

```blood
deps: [
    Dep { name: "datagrid", source: .Git { url: "https://github.com/k11q/datagrid.git", tag: "v0.10.0" }, allow_ffi: true }
    Dep { name: "ui", source: .Blood, allow_ffi: true, allow_callbacks: ["blood_ui_live_relayout_cb"] }
]
```

Then run `blood pkg lock`. The `ui` line is needed because `ui` contains C code, which Blood only
allows when your own project approves it.

## Use

```blood
let grid = datagrid.Grid.new(datagrid.Layout.new([80.0, 200.0], 1000000, 28.0))
grid.numbers = .Some(1) // The number of the first row. Leave it out for no row numbers.
grid.frozen = 1         // How many columns at the left do not scroll.

// In `draw`:
datagrid.view(mut v, "rows", grid, size, ui.Theme.dark(),
    { col => "column ${col}" },
    { cell => datagrid.CellLook { text: "row ${cell.row}", right: cell.col == 0 } },
    .None, { mut _, _, _ => },
    { move action => Msg.Grid(action) })

// In `on`, when a `Msg.Grid(action)` arrives:
grid.apply(action, datagrid.body_size(size))
```

`CellLook` has the text of a cell, and if you want its colour, its background, and whether it stands at the right.
Its `icon` is a macOS symbol at the right edge, such as `arrow.right`, that can be clicked. If a column has some, make it
`datagrid.ICON_W` wider than `fit_width` says. Screen readers do not hear of it, so offer the same in another way too.
After the last argument, `[datagrid.HeadIcon { col: 0, symbol: "chevron.up" }]` puts macOS symbols after the titles of columns.
Then comes a `datagrid.Head`: which titles stand at the right, as in `Head { right: [0] }`, and their font and colours.
The last one is a `datagrid.Body`, with what is behind the rows: stripes, the chosen row, and rows of their own colour such as new ones.
`grid.font` is the font of cells and row numbers. All its characters must have the same width. Give it to `fit_width` too, and
make the rows high enough for it.

For long text that wraps, set `grid.lines` to the most lines that a cell shows, and make each row
`(lines - 1) * datagrid.line_h(grid.font)` higher. All rows keep the same height, so scrolling stays fast.

Columns are frozen only while there is room for others beside them.

Always give an action to `Grid.apply` first. These also ask your app for something:

| Action | When | What the app can do |
|---|---|---|
| `Open(cell)` | Double-click, Return | Show or edit the cell |
| `Icon(cell)` | Click on the symbol in a cell | Whatever the symbol means |
| `Type(text)` | Typing, also Space | Edit the cell at `Grid.cursor`, starting with this text |
| `Delete` | Backspace, Delete | Empty the cells or delete the rows |
| `Below` | A double-click below the last row | Add a row |
| `Copy` | Command-C | Copy the selection |
| `Head { col, add }` | Click on a name, with Option if `add` | Sort |
| `Menu { on, x, y }` | Right click, Control-click | Open a menu at this place in the window. `on` is `Blank` where there is no cell |
| `MoveCol { col, to }` | Drag of a name, if `grid.movable` | Put column `col` where `to` says, in your data and in a new `Layout` |
| `Fit(col)` | Double-click on a column's edge | `grid.resize_col(col, datagrid.fit_width(texts), view)` |

## Selection

The user selects with the mouse, Shift, or Command-A. Command-click adds a cell or a row, or takes it away, and Shift
or dragging changes the block that came last. Shift-Space selects whole rows, and Escape goes back to one cell.

`Grid.bands` gives everything that is selected, from top to bottom: rows, and the columns selected in them. `is_selected`
answers for one cell. `Grid.selection` is only the block that came last. If `Grid.whole_rows` is true, that one was selected by
row numbers, and its columns are all columns. To select from your app, use `Select(cell)` and then `Extend(cell)`.

Tab and Shift-Tab go to the next and previous cell, also into the next row. Home and End go to the first and last
row, Command-Left and Command-Right to the ends of a row. While the mouse is dragged past an edge, the rows
scroll with each movement, but not while it is held still.

## An editor in a cell

The grid knows nothing about editing. Your app says which cell is edited, and draws the editor:

```blood
    .Some(datagrid.Edit { cell, min_w: 240.0 }),
    { mut v, w, h => my_editor(mut v, "text", w, h) },
```

The grid puts it over the cell, with a border, and moves it with the rows. If the cell is narrower than `min_w`, the
editor is wider than the cell. It is drawn even when its cell is scrolled out of sight, because it would lose the
keyboard otherwise.

Who has the keyboard is up to your app:

- **Begin** on `Open` or `Type`: set the cell, and call `cmds.focus(datagrid.editor_id(grid_id).child("text"))`, where
  `grid_id` is the id of the grid in your window. The grid gets no keys while the editor has them.
- **Return** keeps the text. **Tab** keeps it and goes on: `grid.apply(.Move(.Next), view)`, or `.Prev` with Shift, then
  edit `grid.cursor`. **Escape** drops the text. Bind them right after your editor with `v.on_key`, which comes
  before the editor's own keys.
- **End**: stop giving an `Edit`, and call `cmds.focus(datagrid.body_id(grid_id))`, so that the arrow keys work again.
- A click on another cell arrives as `Press`. Keep or drop the text then.

## Code

| File | Contents |
|---|---|
| `src/layout.blood` | Row and column positions, what is visible, hit testing |
| `src/grid.blood` | Grid state and the actions that change it |
| `src/view.blood` | Painting, input, and the place of the editor |

Tests sit beside each file. Run them with `blood test`.
