# Music Whiteboard — Handoff

Single file: `index.html`. Live at https://music-whiteboard.onrender.com (Chrome/Edge). Saves to browser storage, so the local file and the online site keep separate boards.
Origin: `C:\Users\Nico\Downloads\music-whiteboard-handoff.txt` (earlier doodle-recognition idea, replaced by mouse+keyboard tools).

## Tools (2026-12-03)
- **1 Line xN** (1–6 lines). Wheel up/down or pressing 1 again changes the count, with a hint at the cursor. 5 lines = staff; 2–4 or 6 lines = tab.
  - Drag from start to end (press, drag, release). The old way still works: click a start point, then Shift+click the end. A Shift+click after a drag continues from its tip. Lines snap horizontal/vertical.
  - Shift+Ctrl allows any angle, with a magnet at ±15° (beams).
  - Keep Shift held to chain from the tip.
- **SMART** (small button under 1 and 2; both light up): Line and Text at once. Hold and drag = line; hold and type = text (decided by whichever happens first, with a 6px drag threshold). Double-click typing and Shift+click chaining also work. Pressing 1 or 2 returns to a single tool.
- **2 Text**: hold the mouse button and type.
  - Magnetic to tab strings. The string breaks behind numbers with a thin halo that follows the glyph shape.
  - Faint alignment guides to existing text. Away from existing text it snaps to a fixed grid: rows 36px (one M-size line) and columns 8px (half a character), shared by all text sizes. Tab strings take priority.
  - Root letter is capitalized; "m" after a letter stays lowercase.
  - Alt+letter types lowercase (e.g. the flats in R 1 2 b3 4 5 b6 b7). No automatic rules, by choice.
  - Double-click: type without holding. On an existing text it edits that text. Enter, Esc or a click elsewhere finishes (that click doesn't start a new text).
- **3 Notes**: wheel or pressing 3 again cycles black head / white head / 1-beat rest / 2-beat rest. Right-click = white head.
  - Staff: snaps to lines and spaces plus 1 ledger line. Ctrl reaches up to 4 ledgers, only if no other staff is in the way.
  - Tab: snaps to strings only.
  - Lines up vertically with other notes and tab numbers.
  - Rests sit at a fixed height on a staff.
  - Alt = free placement.
- **4 Select**: box-select, move, resize from corners. Del deletes, Ctrl+D duplicates, Ctrl+drag drags a copy. Ctrl+C / Ctrl+V pastes at the mouse (also across tabs). Picking a color or thickness changes the selection.
- **5 Erase**: may be dropped, since Select can delete.

## Touch mode (phones/tablets, 2026-12-09)
Switches on automatically on touch screens (or with `?touch` in the URL); the desktop version is unchanged.
- Bottom bar: x5 (lines), Aa (text), ● (notes), ⬚ (select), ⌫ (erase), ↶, ↷, ⋯. Tapping the active tool cycles its mode (line count / head and rest type).
- One finger draws; two fingers pinch-zoom and pan.
- Lines: drag from start to end. Toggles: ∠ free (any angle, ±15° magnet), ⛓ chain (each line starts at the last one's tip).
- Notes and text show their preview 60px above the finger and are placed on release. Text opens the phone keyboard (autocorrect off, same chord rules); Enter finishes. Ctrl-style extra ledgers are always on.
- Select: tap or drag. The box is padded and the handles are larger. 🗑 / ⧉ buttons appear while something is selected.
- ⋯ opens the full desktop bar (colors, thickness, font, export).
- Possible "essential" downgrade if it feels like too much: drop the chain/free toggles and the select tools.

## Other
- Line spacing presets: tight 21 / normal 27 (default) / wide 34. 20 colors and 3 line thicknesses. Fonts: Kalam (default) and Courier Prime.
- Ctrl+wheel zooms 100–400% at the cursor. Hold Space and move the mouse to pan (no click needed); middle-drag also pans. 0 resets the view.
- Multiple tabs plus a session name (defaults to today's date). The zoom/pan view is kept per tab.
- PNG export (one tab or all), at 2x resolution. It covers the screen area from the origin, extended to include anything drawn outside it.
  - Destination: Downloads (default) or a picked folder (H:\My Drive\Apuntes de Guitarra - Omar).
  - Duplicate file names get (2), (3)… added.

## Backlog
- ~~Dark mode~~ done 2026-12-09: ◐ toggle in the tabs row (saved per browser). Ink colors are remapped for contrast on screen; PNG exports always render light.
- ~~Online version~~ done 2026-12-09: https://music-whiteboard.onrender.com (Render static site, open link). Repo: github.com/mudshakeband/music-whiteboard. Every push to main redeploys automatically. Boards stay local per browser (no sync, by choice). Over https the folder picker is available, so Drive-folder export should work there.
- Nico to try the Drive-folder export on the online version
- Rejected idea (2026-12-18): typing at the cursor without a click. It would steal all the single-key shortcuts.
- Tune: text grid size, drag threshold, note size, line spacing presets, quarter-rest drawing
