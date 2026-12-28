# datagrid

A data grid for [Blood](https://blood-lang.org)'s `ui` package. It draws only the visible cells, so
ten million rows cost the same as ten.

It has a fixed header, resizable columns, draggable scrollbars, a cell cursor with macOS keyboard
shortcuts, and describes the current cell to screen readers. Rows share one height, and only one
cell can be selected.

Early development: the API will change. Tested on macOS with Blood 0.0.25.

## Install

Add this to `package.blood`:

```blood
deps: [
    Dep { name: "datagrid", source: .Git { url: "https://github.com/k11q/datagrid.git", tag: "v0.4.0" }, allow_ffi: true }
    Dep { name: "ui", source: .Blood, allow_ffi: true, allow_callbacks: ["blood_ui_live_relayout_cb"] }
]
```

Then run `blood pkg lock`. The `ui` line is needed because `ui` contains C code, which Blood only
allows when your own project approves it.

## Use

```blood
let grid = datagrid.Grid.new(datagrid.Layout.new([80.0, 200.0], 1000000, 24.0))

// In `draw`:
datagrid.view(mut v, "rows", grid, size, ui.Theme.dark(),
    { col => "column ${col}" },
    { cell => "row ${cell.row}" },
    { cell => .None },
    { action => Msg.Grid(action) })

// In `on`, when a `Msg.Grid(action)` arrives:
grid.apply(action, datagrid.body_size(size))
```

The third function can return a background colour for a cell. `Action.Open(cell)` arrives when the
user double-clicks a cell or presses Return, so that your app can show or edit it. `Action.Head` arrives
when the user clicks on the name of a column, so that your app can sort.

The user selects several cells by dragging, with Shift, or with Command-A. `Grid.selection` gives the rows
and columns, and `Action.Copy` arrives for Command-C.

## Code

| File | Contents |
|---|---|
| `src/layout.blood` | Row and column positions, what is visible, hit testing |
| `src/grid.blood` | Grid state and the actions that change it |
| `src/view.blood` | Painting and input |

Tests sit beside each file. Run them with `blood test`.
