# Modeling and hierarchy

## Shape properties and scale

**Shape properties** rebuild a primitive from its parameters. For example, a rounded plate can grow while retaining its thickness and corner radius.

The inspector's **Size** fields and size handles change scale. Scaling a parent stretches its children too, including holes and roundings.

## Groups and Union

| Operation | Result |
| --- | --- |
| **Group selection** | A container for moving and organizing separate objects. |
| **Union** | Baked geometry made from the visible shapes. Solids add material, holes subtract it, and masks keep the intersecting region. |
| **Ungroup** | Removes a group container, or restores a Union's source objects. |

Hidden objects are retained in a Union's source archive but excluded from its result. Archived sources are read-only until you ungroup the Union.

## Nested objects

Drag a hierarchy row **onto another object** to make it a child. Drop on the insertion line to reorder it or move it to another level. Drag it out to remove the relationship.

A parent can be a group or a shape. A shape keeps its own geometry and editable parameters; adding children does not turn it into a group. A child keeps its Solid, Hole, or Mask role.

Children follow their parent's movement, rotation, and scale. Changing parents preserves world placement and clears the child's old anchor. Reordering within the same parent retains the anchor.

To combine a shape and its children, select the parent and use **Union**. A primitive with children has no **Ungroup** command; extract children by dragging them out.

## Anchors and pivots

Select a child and use **Anchor** and **Pivot** in the inspector:

- **Anchor** chooses a point on the parent's rectangle.
- **Pivot** chooses the child's reference point.
- The **X/Y position fields** become offsets from the anchor to the pivot, in millimetres. Choosing an anchor preserves the current position; edit the offsets afterward.

Anchors work only in the parent's **local XY plane**, even when it is rotated. They reposition children without changing their dimensions or height along the parent's local Z axis.

For a shape, the rectangle is the projection of its own geometry; children do not enlarge it. For a group, it comes from unanchored contents, preferring solid bodies. Anchored children do not size the group's rectangle.

## Example: four mounting holes

1. Create a **100 × 60 × 3 mm** rounded plate with a **5 mm** corner radius.
2. Place four **4 mm diameter** cylinder holes through it, with each center **7 mm inward** from its nearest corner.
3. Drag the holes into the plate. Keep their pivots centered and choose the matching corner anchors.
4. In the plate's **Shape properties**, change the dimensions to **140 × 80 × 3 mm**.

The holes follow the corners. Their diameters, 7 mm offsets, the plate's thickness and corner radius, and all scale values stay unchanged.

For repeated parts that should update together, use [Linked objects](Linked-objects).
