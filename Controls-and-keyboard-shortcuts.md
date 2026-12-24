# Controls and keyboard shortcuts

ChillCAD supports mouse, keyboard, touch, and pen input. This page lists the
keyboard shortcuts and gestures for selecting objects, moving the camera,
transforming shapes, and managing projects.

On Windows and Linux, use **Ctrl** for the primary shortcut modifier.
On macOS, use **Cmd (Command, ⌘)** instead. **Option (⌥)** is the Mac equivalent
of **Alt**. The interface shows the shortcuts for your platform.

You can also browse and search the shortcut list inside ChillCAD under
**Settings → Controls**.

## Move objects with the keyboard

Ordinary arrow keys move the selected objects only along the workplane's **X and
Y axes**. The direction adapts to the camera rotation: ChillCAD chooses the
nearest axis to the requested screen direction. Each press moves along one axis,
without changing the object's height or moving diagonally.

To move an object up or down along the vertical **Z axis**, hold **Ctrl** on
Windows/Linux or **Cmd** on Mac while pressing the Up or Down arrow key.

| Action | Windows / Linux | macOS |
| --- | --- | --- |
| Move on the XY workplane relative to the camera | Arrow keys: Up, Down, Left, Right | Arrow keys: Up, Down, Left, Right |
| Move by ten grid steps | Shift + arrow key | Shift + arrow key |
| Move up along Z | Ctrl + Up Arrow | Cmd + Up Arrow |
| Move down along Z | Ctrl + Down Arrow | Cmd + Down Arrow |
| Move up by ten grid steps | Ctrl + Shift + Up Arrow | Cmd + Shift + Up Arrow |
| Move down by ten grid steps | Ctrl + Shift + Down Arrow | Cmd + Shift + Down Arrow |

The movement distance follows the current grid snap step. For example, with a
1 mm step, an arrow moves the selection by 1 mm, and Shift + arrow moves it by
10 mm. With a 0.01 mm step, the distances are 0.01 mm and 0.1 mm respectively.
Multiple selected objects move together, preserving their relative positions.

## Select and inspect objects

| Action | Windows / Linux | macOS |
| --- | --- | --- |
| Select all visible top-level objects | Ctrl + A | Cmd + A |
| Rename the selected object in the hierarchy | F2 | F2 |
| Open shape properties | Alt + Enter | Option + Return |
| Focus the camera on the selection | F | F |
| Show the entire project | Home | Home |

- Click or tap an object in the scene or hierarchy to select it.
- Shift + click adds an object to the selection or removes it from the selection.
- Drag on empty space with the left mouse button to select objects with a rectangle.
- Double-click or double-tap an object to focus the camera on it.
- Click or tap an already selected name in the hierarchy to begin renaming it
  after a short delay. A quick double-click focuses the object instead.
- Click or tap the object name in the inspector to open the rename dialog.
- Use the eye icon in the hierarchy to show or hide an object.

## Edit objects

| Action | Windows / Linux | macOS |
| --- | --- | --- |
| Undo | Ctrl + Z | Cmd + Z |
| Redo | Ctrl + Y or Ctrl + Shift + Z | Cmd + Y or Cmd + Shift + Z |
| Cut | Ctrl + X | Cmd + X |
| Copy | Ctrl + C | Cmd + C |
| Paste | Ctrl + V | Cmd + V |
| Smart duplicate | Ctrl + D | Cmd + D |
| Delete selected objects | Delete or Backspace | Delete / Backspace |
| Combine objects with a Boolean union | Ctrl + G | Cmd + G |
| Separate a union or ungroup a group | Ctrl + Shift + G | Cmd + Shift + G |
| Create a hierarchy group without a Boolean union | Ctrl + B | Cmd + B |
| Ungroup | Ctrl + Shift + B | Cmd + Shift + B |
| Make the selection a hole | H | H |
| Make the selection solid | S | S |
| Hide selected objects | Ctrl + H | Cmd + H |
| Show hidden objects | Ctrl + Shift + H | Cmd + Shift + H |
| Lock or unlock the selection | Ctrl + L | Cmd + L |
| Open the mirror-axis menu | M | M |
| Place the selection on the workplane | D | D |
| Open the deformation menu | Ctrl + T | Cmd + T |

**Group** keeps objects together in the hierarchy while retaining their separate
geometry. **Union** combines their geometry and applies the included visible
holes. Separate a union to return to its source objects.

**Smart duplicate example:** duplicate an object with Ctrl + D or Cmd + D, move
the copy, then use the shortcut again to repeat the duplication and transformation.

When another object or group is selected, **Paste** places the copied set at the
center of that selection. Importing models uses the same selection-center rule.
The imported or pasted objects keep their relative arrangement.

Right-clicking empty space also offers **Paste** when the clipboard contains
objects. This version places the set at the clicked position.

## Camera controls with a mouse

| Action | Windows / Linux | macOS |
| --- | --- | --- |
| Orbit the camera | Right mouse drag | Right mouse drag |
| Orbit using the left button | Ctrl + left mouse drag | Cmd + left mouse drag |
| Pan the camera | Middle mouse drag or Shift + right mouse drag | Middle mouse drag or Shift + right mouse drag |
| Pan using the left button | Ctrl + Shift + left mouse drag | Cmd + Shift + left mouse drag |
| Zoom in or out | Mouse wheel | Mouse wheel |
| Zoom in with the keyboard | + or = | + or = |
| Zoom out with the keyboard | - | - |
| Focus the selection | F or double-click an object | F or double-click an object |
| Frame the whole project | Home | Home |

A right-click without dragging opens the object's actions menu. The view controls
also let you switch between the 3D view and the standard axis views.

## Transform handles

Use the inspector's Move, Rotate, and Scale (Size) tools to manipulate the selected objects.
Drag a handle to transform along its axis. When looking directly at a coordinate
plane, Move also provides a handle for dragging within that plane.

| Action | Windows / Linux | macOS |
| --- | --- | --- |
| Resize uniformly | Hold Shift while dragging a size handle | Hold Shift while dragging a size handle |
| Resize about the center | Hold Alt while dragging a size handle | Hold Option while dragging a size handle |
| Rotate in 45-degree increments | Hold Shift while dragging a rotation handle | Hold Shift while dragging a rotation handle |
| Drag a copy instead of the original | Hold Alt while moving or rotating | Hold Option while moving or rotating |

For precise placement, edit the position, rotation, or size fields in the inspector.
The **Center** command in Actions centers the selection on the workplane's XY
origin while preserving its height. It has no default keyboard shortcut.

## Projects and files

| Action | Windows / Linux | macOS |
| --- | --- | --- |
| Create a new project | Ctrl + N | Cmd + N |
| Open a file | Ctrl + O | Cmd + O |
| Open My projects | Ctrl + Shift + O | Cmd + Shift + O |
| Save the current project | Ctrl + S | Cmd + S |
| Save the project to a file | Ctrl + Shift + S | Cmd + Shift + S |
| Export | Ctrl + E | Cmd + E |
| Open the controls reference | F1 | F1 |

Inside **My projects**, select an item and use:

| Key | Action |
| --- | --- |
| Enter / Return | Open the selected project or folder |
| F2 | Rename the selected project or folder |
| Delete or Backspace | Move the selected project or folder to Trash |

## Touch controls

| Gesture | Action |
| --- | --- |
| Tap an object | Select it |
| Double-tap an object | Focus the camera on it |
| Hold an object for about one second | Open its actions menu |
| Drag with one finger | Use the current viewport tool: orbit, pan, or rectangle selection; drag selected objects with the Move tool |
| Move two fingers together | Pan the camera |
| Pinch or spread two fingers | Zoom out or in |
| Twist two fingers | Rotate the camera around the workplane |

On touch devices, the on-screen selection controls let you select multiple
objects without a physical keyboard. Transform handles and inspector fields are
also available by touch.

Optional virtual joysticks provide camera navigation and hierarchy scrolling.
Show or hide them in **Settings → Additional settings → Virtual joysticks**.
Mouse and touch input can be used in the same session.

## Escape, dialogs, and text fields

**Esc / Escape** cancels an active transform gesture or closes the topmost active
window. Press it again to close the next window. In a confirmation dialog, Escape
chooses the cancel or negative action rather than confirming it.

While a text or numeric field is being edited, keyboard input goes to that field.
Arrow keys move the caret instead of moving objects, and editing shortcuts apply
to the field. Click the scene to return keyboard control to modeling.

In sketch editing, Ctrl + Z / Cmd + Z undoes sketch edits; Ctrl + Y / Cmd + Y or
Ctrl + Shift + Z / Cmd + Shift + Z redoes them. Delete or Backspace removes the
selected sketch vertex.

Available actions depend on the current selection. Locked objects must be
unlocked before they can be transformed or deleted. A modal dialog temporarily
takes priority over scene shortcuts.
