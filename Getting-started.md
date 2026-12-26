# Getting started

## Make a part

1. Open **Main menu → New project**.
2. Press **+** and add a **Rounded plate**. Set its base size to **100 × 60 mm**, thickness to **3 mm**, and corner radius to **5 mm**. Apply.
3. Add a **Cylinder**, choose **Hole**, and position it through the plate. Use shape properties for its diameter and height; use the inspector for its position.
4. Select the plate and hole, then choose **Actions → Union** to cut the hole. **Ungroup** restores the editable source objects.
5. Choose **Main menu → Export as… → STL** or **3MF**, then open the file in your slicer.

Keep a native **JSON** copy using **Save project to file…** to retain editable objects.

## Place and resize

Coordinates are in millimetres: **X/Y** lie on the workplane; **Z** is height.

Click or tap empty space to set an insertion point. New shapes, pasted objects, and imported models use it as their bottom center. Selecting an object clears the point.

Change a primitive's dimensions in **Shape properties** to retain independent parameters such as corner radius. The inspector's **Size** fields and size handles scale the geometry, including holes and roundings.

Next: [Modeling and hierarchy](Modeling-and-hierarchy) · [Controls](Controls-and-keyboard-shortcuts).
