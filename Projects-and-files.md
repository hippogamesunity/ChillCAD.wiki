# Projects and files

## Save and recover

Projects are autosaved locally and listed in **My projects**. Use **Ctrl+S** (**Cmd+S** on Mac) to save immediately.

**Save project to file…** writes a portable **JSON** file with editable parameters, hierarchy, linked definitions, and Union sources. Keep this file when you need an editable copy.

In **My projects**:

- **Projects** contains projects and folders.
- **Trash** lets you restore deleted items. They are retained for 30 days before automatic cleanup; permanent deletion is also available.
- **Backup** contains older local snapshots. **Backup settings** controls automatic backups, interval, and storage limit.

Autosave, Trash, and backups are stored on the same device. Export a JSON copy to keep it elsewhere.

## Open and import

**Open file…** opens a file as a new project. **Import…** adds supported geometry to the current project.

| Format | What is retained |
| --- | --- |
| ChillCAD JSON | Editable native project; use **Open file…**. |
| `.tinkercad` source | Supported shapes, hierarchy, colors, and hole roles; unsupported shapes can remain meshes. |
| STL / FBX / 3MF | Mesh geometry; source primitive parameters are not recovered. Supported materials/colors are retained where available. |
| SVG | Imported as a **1 mm plate** through the SVG import option. |

A `.tinkercad` source file comes from the experimental Tinkercad Source Exporter. A regular Tinkercad STL export contains mesh geometry only.

An active insertion point sets the bottom center of an imported or pasted set. Otherwise, placement uses the selection's XY center, or the workplane origin when nothing is selected. Relative positions within the set are preserved.

## Export and transfer

**Export as…** offers **STL**, **3MF**, and **FBX**, for the whole project or selected objects. Hidden objects are excluded and visible holes are applied. 3MF supports colored parts.

For another device, export the whole project using **One-time code**. On the receiving device, open **Main menu → Import… → One-time code**. The code works once, for up to **10 minutes**. This transfers a copy; it does not keep devices synchronized.

See [Privacy Policy](Privacy-Policy) for transfer data handling.
