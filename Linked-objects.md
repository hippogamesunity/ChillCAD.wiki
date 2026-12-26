# Linked objects

Linked objects are instances of one shared definition. Use them for repeated parts such as four identical mounting brackets.

| Shared | Individual to each instance |
| --- | --- |
| Geometry, shape parameters, child hierarchy, materials, and name | Position, rotation, scale, visibility, and lock |

## Create and edit

1. Select one shape, group, or Union.
2. Choose **Actions → Linked Duplicate** or press **Alt+D** (**Option+D** on Mac). The original and copy now share content.
3. Position the instances independently. Linked instances have a chain icon and blue name in the hierarchy.
4. Select an instance and choose **Edit Shared Content**. Opening its properties also enters this workspace.
5. Edit the part, then choose **Apply and Exit** to update every instance. **Cancel** discards the shared edits; **Done** exits an unchanged workspace.

Example: duplicate a bracket four times, place each copy, then change its hole diameter once in shared content. All four brackets update without changing their instance transforms.

## Make one different

Select an instance and use **Make Independent** (**Alt+U**, or **Option+U** on Mac). Its current geometry and placement remain; later shared edits no longer affect it.

## Copy, save, and Union

- Copy/paste and smart duplicate of an existing instance retain its link. Use **Make Independent** for an unrelated copy.
- Native **JSON** preserves shared definitions and instances. Links are local to a project; pasting into another project does not establish live synchronization between projects.
- **Union** freezes the current geometry. Later shared edits do not change the baked result. **Ungroup** restores linked sources using their latest shared content.
- Nested linked definitions are not supported. Ordinary nested shapes and groups can be part of shared content.

See also: [Modeling and hierarchy](Modeling-and-hierarchy) · [Projects and files](Projects-and-files).
