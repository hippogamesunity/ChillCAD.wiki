# Controls and keyboard shortcuts

**Primary** means **Ctrl** on Windows/Linux and **Cmd (⌘)** on Mac. **Alt** means **Option (⌥)** on Mac. Browse the app's current bindings in **Settings → Controls** or press **F1**.

## Select and navigate

| Action | Shortcut |
| --- | --- |
| Select all visible top-level objects | Primary+A |
| Rename | F2 |
| Shape properties | Alt+Enter |
| Focus selection | F |
| Show entire project | Home |
| Center selection on XY, preserving height | C |
| Zoom in / out | + or = / − |

- Click or tap to select. **Shift+click** toggles objects in the scene.
- In the hierarchy, **Primary+click** toggles rows; **Shift+click** selects a range.
- Drag empty space with the left button for rectangle selection.
- Double-click or double-tap an object to focus it. Click an already selected hierarchy name to rename after a short delay.
- Drag hierarchy rows to nest, extract, or reorder objects. The eye icon toggles visibility.
- Click or tap empty space to set an insertion point; selecting an object clears it.

| Camera action | Mouse |
| --- | --- |
| Orbit | Right drag, or Primary+left drag |
| Pan | Middle drag, Shift+right drag, or Primary+Shift+left drag |
| Zoom | Wheel |
| Actions menu | Right-click without dragging |

## Transform objects

**Arrow keys** move along the camera's nearest workplane X/Y axis, without changing height. **Primary+Up/Down** moves along Z. The distance follows the grid step; **Shift** multiplies it by ten.

| Handle action | Modifier |
| --- | --- |
| Uniform resize | Shift+size handle |
| Resize about the center | Alt+size handle |
| Rotate in 45° steps | Shift+rotation handle |
| Drag a copy | Alt+move or rotate |

Inspector position, rotation, and size fields accept precise values. Size handles scale geometry; see [shape properties versus scale](Modeling-and-hierarchy#shape-properties-and-scale).

## Edit objects

| Action | Shortcut |
| --- | --- |
| Undo | Primary+Z |
| Redo | Primary+Y or Primary+Shift+Z |
| Cut / Copy / Paste | Primary+X / Primary+C / Primary+V |
| Smart duplicate | Primary+D |
| Linked duplicate | Alt+D |
| Make independent | Alt+U |
| Delete | Delete or Backspace |
| Union | Primary+G |
| Group selection | Primary+B |
| Ungroup / restore Union sources | Primary+Shift+G or Primary+Shift+B |
| Hole / Solid | H / S |
| Hide selected / Show hidden | Primary+H / Primary+Shift+H |
| Lock / Unlock | Primary+L |
| Mirror-axis menu | M |
| Place on workplane | D |
| Deformation menu | Primary+T |

For a repeated pattern, smart duplicate an object, move the copy, then duplicate again to repeat the transformation. For shared geometry, use [Linked objects](Linked-objects).

## Projects

| Action | Shortcut |
| --- | --- |
| New project | Primary+N |
| Open file | Primary+O |
| My projects | Primary+Shift+O |
| Save | Primary+S |
| Save project to file | Primary+Shift+S |
| Export | Primary+E |

In **My projects**: **Enter** opens, **F2** renames, and **Delete/Backspace** moves the selected project or folder to Trash.

## Touch and text entry

| Gesture | Action |
| --- | --- |
| Tap / double-tap an object | Select / focus |
| Hold an object for about one second | Actions menu |
| One-finger drag | Current viewport tool; drag selected objects with Move |
| Two fingers moving together | Pan |
| Pinch / spread | Zoom |
| Two-finger twist | Rotate around the workplane |

Use the on-screen selection controls for multiple selection. Optional joysticks are in **Settings → Virtual joysticks**.

**Escape** cancels an active gesture or closes the topmost window. While editing a field, shortcuts apply to that field. In the sketch editor, Undo/Redo affects the sketch and Delete removes the selected vertex. Available actions depend on the selection and locks.
