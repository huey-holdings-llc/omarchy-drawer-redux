# Changelog

All notable changes to this project are documented here. Format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow SemVer.

## [Unreleased]

## [1.0.2] - 2026-11-27

### Changed
- Maintenance mode through March 2027: fixes if an Omarchy update breaks the
  plugin, no new features. Omarchy 4.5's native tray drawer covers the core job;
  the README explains how to move to it.

## [1.0.1] - 2026-11-20

### Changed
- Tested on Omarchy 4.5.0. No code changes were needed.
- The README says Omarchy 4.5's native tray drawer now covers what this plugin
  does, explains how to move to it, and sets the plan for maintenance mode.

## [1.0.0] - 2026-11-01

First public release.

### Added
- List rows lead with the same icon as the tiles.
- The grid or list choice survives a restart.
- Keyboard use: arrows or hjkl move, Enter or Space opens, Esc closes.
- A hotkey can open the drawer: `omarchy-shell shell toggle <plugin id>`.
- The edit view moves widgets for real, in both directions. They keep their bar
  settings, and they use them while in the drawer.

### Changed
- The drawer card opens above the bar in one fixed spot and no longer covers bar
  icons, using the same panel as Omarchy's own widgets.
- The list view is only as wide as its longest row. The Window size applies to
  the grid and edit views.
- Previews are pictures of each widget, taken when the drawer opens, not second
  live copies. Live copies duplicated their IPC handlers.

### Removed
- Enable, disable and remove buttons in the edit view. Omarchy no longer gives
  bar widgets the access they needed, and `omarchy plugin` does all three.

### Fixed
- Hosted widgets get the drawer button as their anchor. They were getting
  nothing, because of a bad reference.
- Dragging lands where it shows: rows in the grid, forward drags, and hidden
  widgets in the list no longer put a widget in the wrong slot.
- A widget that also ends up on the bar is no longer mounted twice.
- A widget with no panel says so instead of closing the drawer and doing nothing.
- Clicking a dimmed widget unhides it, even if the mouse moves a little.
- The edit list and widget scanning see every bar section, not just left, center
  and right.
- A long drawer scrolls instead of clipping.
- Leaving the edit view with the pen button no longer discards your changes.

## [0.9.0] - 2026-11-01

First development version of Redux. Numbering restarts here because the new
plugin id has no update path from Plugin Drawer; 1.0.0 is the first public
release.

### Changed
- Continued as Omarchy Drawer Redux under Huey Holdings LLC, with the new plugin
  id `io.github.huey-holdings-llc.omarchy-drawer-redux`.

### Fixed
- Works on Omarchy 4.0.3 and later: the drawer reads the widget registry through
  its own service, and settings and the edit checklist work again.
- Panels hosted in the drawer keep their bar reference when the bar rebuilds. It
  used to go null after a monitor change, and new rows in the Bluetooth panel
  rendered black on a dark background.
- All text renders as plain text, so a plugin name cannot inject markup.

## [1.2.0] - 2026-09-12

The last version of Plugin Drawer by Aly Sarhan, the starting point for this
project.
