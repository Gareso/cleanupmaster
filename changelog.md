
## Changelog

---

### v1.5.0 - December 2026

<h3 style="color:#e94934">ADDED</h3>

<strong>:: DISTORT POINTS ::</strong>

- New tool: puts an orange cage around the selected points (or paths, masks too, across layers). Drag its corners and the points follow live, staying inside the cage even when you pull a corner in. Pull handles out of the corners (Convert Vertex, or OPT/ALT-drag with the Pen tool) to bend its edges and warp the shape, and add points to the cage for finer control: each one stays pinned to its spot on the edge. Click again to apply it to the current frame (a keyframe is added if there isn't one), or OPT/ALT-click to cancel. Only the selected points move and no points are added, so you can use it to reshape a Tweak Path baseline: Tweak Path's Apply applies the open distort first, then carries it to the other keyframes. Paths inside inverted opacity clones are ignored in the selection. Cage points can be deleted: delete a corner and the shape folds onto the new edge, as if the corner had been dragged there (points added on that edge work like any other). If the cage layer is deleted by hand, the paths show a warning and are released the next time the mouse is over the panel. Paths linked with Points Follow Nulls can be distorted in edit mode: on Apply, the Nulls of the distorted points (and their handles) move to match, so the shape stays distorted after leaving edit mode.

<strong>:: COMBINE PATHS ::</strong>

- New tool: unites two or more selected paths (or masks) into a single path, like Pathfinder's Unite, across the whole animation. The result keeps a keyframe at every source keyframe, with its ease, and gets extra keyframes only where the in-between frames would drift from the true shape. It checks every frame first. On frames where the paths come apart, shapes that still overlap keep being combined, and shapes that don't overlap or are outside the comp view are left out (if that still leaves a choice, the topmost wins) and tells you which frames those are before anything changes. Gaps the paths enclose between them are filled in, and those frames are listed too. The first selected path keeps its fill and stroke. Only the comp's duration is used: keys outside it are ignored. The originals are deleted by default; turn off "Combine Paths: delete the original paths/layers" in Settings to keep them, hidden, instead. Rectangles, ellipses and polystars can be combined too (the result is an editable path). Open paths are combined as if closed by a straight line from their last point to their first. Paths that cross themselves work too. Works across layers as well: select paths or groups on several layers, or select whole layers to combine everything visible on them. The result goes on the top layer, and each path stays where it was, layer animation included. Layers left empty are deleted; layers parented to them move up to their parent and stay exactly in place. An emptied layer is hidden instead only when it moves and has child layers, or is a track matte. Nulls that follow the combined paths (Nulls Follow Points, Trace Path) are baked to keyframes first (keys only where needed), so they and anything parented to them keep their motion. Other expressions that read a merged path, its group or a removed layer (on any layer, whatever made them) are relinked to the result: the layer, the combined path and its group, with fills, strokes and other items matched by type and order. Any that still show an error afterwards are listed. Layers that are linked copies of a removed layer (every path on them an expression reading it) are removed with it. Across layers, the layers must be 2D. Copies made by other tools (inverted opacity clones, clipping mask copies) are ignored in the selection. Anything that would stop working is listed before anything changes, and deleted if you continue: inverted opacity pairs (the originals get their opacity back), clipping masks, the Shade Group clone and Masks from Paths masks. Onion Skin is re-pointed if layers above it are deleted. The same question also lists other expressions that read a deleted path, and modifiers (Trim Paths, Offset Paths and so on) that the combine does not take into account. Paths linked with Points Follow Nulls (in edit mode or not) stay linked: each Null drives the same point of the combined path (renumbered and renamed to match, expressions that read it updated), and the result stays in edit mode when the source was. Nulls whose point ends up inside the other shapes on any frame are listed and deleted. It does not start while Distort Points or Tweak Path is active.

<h3 style="color:#e94934">IMPROVED</h3>

- **Panel layout:** Visibility, Linking and Other Tools have a title with a line instead of a frame, so the panel is more compact. In the narrow (vertical) layout the gaps between them are gone, with lines above and below Linking to keep them apart, and the panel switches to it before any icon gets cropped.
- **Buttons turned off in Settings:** the remaining buttons stay evenly spaced, right away, without resizing the panel.
- **Other Tools:** one section in Settings instead of Row 1 and Row 2. Up to 6 buttons on sit on one row; more are split evenly over two rows, the top row getting the extra one when the count is odd.
- **Settings:** the Masks option is now labeled "Create Masks from Paths", like the button.
- **Fit to Arc / Circle:** messages name the shape group instead of "Path 1". New CMD/CTRL modifier keeps the end points' tangents: a perfect arc that continues the path coming in and going out, with no bulge. To make that possible, one end point slides along its own line (like a fillet). The points between keep their spacing (add SHIFT to space them evenly). Two points are enough.
- **Tweak Path:** the "baseline registered" and "baseline cleared" messages open in a dark Cleanup Master window instead of the system alert, so there's no alert sound on Windows.
- **Tooltips:** a blank line now separates each button's description from its modifier keys.
- **Speed over long sessions:** Combine Paths, Fit to Arc / Circle, Tweak Path, Points Follow Nulls and other tools no longer leave data behind in After Effects' script memory after each use, which made every script slower the longer After Effects stayed open.
- **Points Follow Nulls edit mode:** entering and leaving it is much faster on paths with many keyframes.
- **Points Follow Nulls:** the handles can be scaled separately: the Null's X scale sets the In handle and its Y scale the Out handle (unlink the scale). A uniform scale works as before. Removing handle Nulls from a scaled Null always works now: the handles stay put and its current scale becomes their rest scale (a "Handle Rest Scale" effect on the Null).

<h3 style="color:#e94934">FIXED</h3>

- **Simplify (Delete Points, CMD/CTRL):** works when every point of the path is selected.
- **Tweak Path, Distort Points and saved settings:** work on After Effects installs (seen on Windows) where they couldn't read their stored data back.
- **Points Follow Nulls edit mode:** points that aren't linked to a Null no longer shift slightly (rounded to 1/16 px) each time you enter and leave edit mode. Leaving it restores the original animation exactly.
- **Undo names:** Inverted Opacity with SHIFT or CMD/CTRL, and Align Points with zero tangents or align to line, show the right name in Edit > Undo.
- **Add Keyframes:** works on linked paths in Points Follow Nulls edit mode.
- **Renamer:** renaming a shape or layer that has Points Follow Nulls keeps its points connected to their Nulls (the Nulls are renamed along with it, and the path now follows them).

<h3 style="color:#e94934">CHANGED</h3>

- **Zero Transforms:** the button is off by default on new installs, and Reset Defaults in Settings turns it off too. Turn it on in Settings. Settings you've already saved are kept.

---

### v1.4.2 - December 2026

<h3 style="color:#e94934">IMPROVED</h3>

- **Fit to Arc / Circle:** works on motion paths. Select 3 or more spatial keyframes (Position, Anchor Point, Point Controls) to put them on a perfect arc or circle with exact arc tangents. SHIFT spaces them evenly.
- **Control Nulls:** Points Follow Nulls and Nulls Follow Points / Trace Nulls are 60 px by default (sizes you've already set in Settings are kept).
- **Add Keyframes:** works on masks too. Selected masks get a keyframe on any layer type, and with nothing selected, layers that aren't shape layers get a keyframe on all their masks (with **Affect Masks** on).

<h3 style="color:#e94934">FIXED</h3>

- **Clone + Invert Opacity:** OPT/ALT removes every selected inverted opacity pair, not just the first one.
- **Points Follow Nulls:** works on a mask when all its points are selected, or when the mask is selected in the timeline (it used to ask you to select points).

---

### v1.4.1 - November 2026

<h3 style="color:#e94934">ADDED</h3>

<strong>:: FIT TO ARC / CIRCLE ::</strong>

- New tool: puts the selected points on a perfect ellipse or arc, with exact arc handles. Arc ends stay where they are. SHIFT makes a perfect circle or circular arc with evenly spaced points.

<strong>:: POINTS FOLLOW NULLS - GROUP NULLS ::</strong>

- Click with two or more of its Nulls selected to group them under a new Null at their center, to move, rotate and scale them together. Shape Layer group Nulls show a G. OPT/ALT with a group Null selected removes just the group, leaving the path as it is.

<strong>:: DELETE POINTS - SIMPLIFY ::</strong>

- CMD/CTRL opens a slider that removes points from the current frame while keeping its shape, with a live preview in the viewer. Apply is a single undo step.

<h3 style="color:#e94934">IMPROVED</h3>

- **Delete Points:** works on paths linked with Points Follow Nulls. The deleted points' Nulls are removed and the remaining points stay linked.
- **Delete Points:** no longer adds keyframes to paths that aren't animated.
- **Points Follow Nulls:** handle Nulls added to points that are already linked now sit right under their point's Null, like when creating them with handles from the start.

<h3 style="color:#e94934">FIXED</h3>

- The Other Tools panel no longer shows up empty when all its tools are turned off in Settings.
- Horizontal layout: panels turned off in Settings no longer leave a gap, and the remaining buttons stretch to fill the panel.

---

### v1.4.0 - November 2026

<h3 style="color:#e94934">ADDED</h3>

<strong>:: POINTS FOLLOW NULLS ::</strong>

- New tool: pins selected points to Nulls, including their handles. Other points keep their animation. Includes handle Nulls (CMD/CTRL) and an edit mode (SHIFT).

<strong>:: SHAPE LAYER NULLS ::</strong>

- Linking tools can now create shape layers instead of Nulls, so your project doesn't fill up with Solids. Choose in Settings, along with size and colors for each tool. A Hide Nulls checkbox in the Linking panel hides them all.

<h3 style="color:#e94934">IMPROVED</h3>

- **Parent Shape Groups to Null:** groups follow rotation the Null inherits from its own parents, and can be parented to Nulls that follow points on the same layer.
- **Create Nulls to Follow Points / Trace Path:** work on parented and transformed groups.
- **Copy / Paste:** CMD/CTRL pastes partially copied points to the current frame.

<h3 style="color:#e94934">FIXED</h3>

- Trace Path rotation now includes the layer's rotation.

---

### v1.3.0c - July 2026

<h3 style="color:#e94934">FIXED</h3>

<strong>:: ONION SKIN ::</strong>

- Fixed an error on some AE versions when using the tool.

---

### v1.3.0 - July 2026

<h3 style="color:#e94934">ADDED</h3>

<strong>:: ONION SKIN ::</strong>

- New tool: forward/backward ghost overlays of nearby frames on the selected layer, for reference while animating. Excluded from renders and nested comps.

<h3 style="color:#e94934">CHANGED</h3>

<strong>:: CREATE SHADE GROUP ::</strong>

- CMD/CTRL now opens a Shade Group settings dialog: Hide Originals, and which properties (Fills, Strokes, Shape Transforms, Layer Transforms, Shape Modifiers) stay linked to the original. A plain click always uses the current settings.
- SHIFT toggle for editing now works when the shade group layer itself is selected, and remembers your selection so toggling back off returns to it.

---

### v1.2.6b - June 2026

<h3 style="color:#e94934">FIXED</h3>

<strong>:: TWEAK PATH ::</strong>

- Fixed an issue where, in some cases, shapes that weren't part of the baseline could be included in the changes.

---

### v1.2.6a - June 2026

<h3 style="color:#e94934">FIXED</h3>

<strong>:: CREATE MASKS FROM PATHS ::</strong>

- Fixed an issue where only one mask was created regardless of how many paths were selected, and the Subtract option was ignored.

---

### v1.2.6 - June 2026

<h3 style="color:#e94934">IMPROVED</h3>

<strong>:: ISOLATE MASKS ::</strong>

- Isolated masks are now locked with expressions, making them distinct from regular masks..

<strong>:: TWEAK PATHS ::</strong>

- Overall logic updated with improved results.
- Collapsed vertices in the baseline stay collapsed across the entire animation.
- Separate shapes now automatically follow their parent shape's deformation, and joint connection points stay welded across keyframes.

<strong>:: ALIGN & COLLAPSE POINTS ::</strong>

- Undo history is now clean: one step per operation, no invisible intermediate steps.

---

### v1.2.5 - May 2026

<h3 style="color:#e94934">ADDED</h3>

<strong>:: SOLO SELECTED SHAPES ::</strong>

- New modifier: OPT/ALT + SHIFT selects all points in the parent shape group of the current selection. If the selection is at root level (no parent group), selects all points in the entire layer.

<strong>:: CREATE CLIPPING MASKS ::</strong>

- New mode dropdown: choose the Merge Paths blend mode before applying (Merge, Add, Subtract, Intersect, Exclude Intersections). Defaults to Intersect.
- New Include strokes option: adds an Offset Paths modifier to the mask group, with the offset linked to the stroke widths of both shapes. Inside − (default) offsets inward; Outside + offsets outward. The offset respects stroke visibility dynamically.

<strong>:: CREATE MASKS FROM PATHS ::</strong>

- A dialog now always opens (no modifier needed) with all options in one place:
  - **Target layer** dropdown: choose **New shape layer** to create a dedicated mask layer above the source, or pick any existing layer to apply masks directly to it.
  - **Subtract**: applies masks in Subtract mode.
  - **Include strokes** + **Inside −** / **Outside +**: sets Mask Expansion linked to the shape's stroke width. Expansion is expression-driven and respects stroke visibility dynamically.
  - All choices persist between sessions.

<h3 style="color:#e94934">CHANGED</h3>

<strong>:: COPY / PASTE SHAPE STATES ::</strong>

- Paste modifier changed from OPT/ALT to CMD/CTRL (and SHIFT + OPT/ALT to SHIFT + CMD/CTRL). OPT/ALT is now consistently used for delete/remove across all buttons.

<h3 style="color:#e94934">FIXED</h3>

<strong>:: ADD KEYFRAMES ::</strong>

- Now correctly adds keyframes across all selected shape layers simultaneously (previously only affected the first selected layer).

<strong>:: RENAME ::</strong>

- Updates to the renamer engine to prevent expression breaking in some situations.

---

### v1.2.3 - May 2026

<h3 style="color:#e94934">ADDED</h3>

<strong>:: MASK SUPPORT ::</strong>

The following tools now work on mask paths, in addition to shape layer paths:

- **Visibility Tools** (Solo, Hide Selected, Restore Visibility): solo/hide now includes selected mask paths
- **Copy / Paste Shape State**: copies and pastes mask path shapes
- **Align Points (Collapse Points)**: works on selected mask points
- **Tweak Path**: registers and applies delta to mask points
- **Isolate Selection**: locks/unlocks unselected mask paths; selecting only mask paths will also lock all shape paths, and vice versa
- **Create Nulls to Follow Points**: creates nulls linked to mask path vertices
- **Trace Path**: creates a null that travels around a mask path
- **Renamer**: renames mask paths and updates `.mask("name")` references in expressions; also updates layer names that reference the mask

> Mask support respects the **Affect Masks** setting (see Settings below).

<strong>:: SETTINGS: "AFFECT MASKS" TOGGLE ::</strong>

A new **Tool-wide options** section appears at the top of the Settings dialog. It contains a single checkbox:

☑ **Affect Masks**: when enabled, all buttons that support masks will also work on mask paths. Uncheck to revert all tools to shape-only behavior.

<strong>:: SHADE GROUP: NEW MODIFIERS ::</strong>

The Create Shade Group button now has three modifier behaviors:

| Modifier | Behavior |
| -------- | -------- |
| CMD/CTRL | Creates the shade group and hides the selected original shapes (eye off). The clone's opacity dynamically references the original's opacity; keyframes and static values are respected live. |
| SHIFT | Toggles the hidden originals visible/hidden for editing. Use this when you need to access the original shapes. |
| OPT/ALT on shade group layer | Deletes the shade group and restores all hidden originals on the source layer. |
| OPT/ALT on source layer | Restores only the selected hidden groups on that layer. |

<h3 style="color:#e94934">CHANGED</h3>

<strong>:: ISOLATE SELECTION ::</strong>

- Paths locked by Isolate Selection are now also immune to **Free Transform** (the double-click transform operation in the comp viewer). Previously the lock could be bypassed this way.

<h3 style="color:#e94934">FIXED</h3>

<strong>:: ISOLATE SELECTION ::</strong>

- Selecting only one mask path (with more shapes present): now correctly locks the shapes.
- Selecting one mask path out of several alongside shape paths: now locks both the other mask paths and all shape paths.

---

### v1.2.2 - Apr 2026

<h3 style="color:#e94934">CHANGED</h3>

<strong>:: ISOLATE SELECTION ::</strong>

- Releasing isolation now unlocks locked paths across **every layer in the comp**, not just the active one. Ensures no stale locks are left behind after switching layers.
- Auto-release on layer switch has been removed. Click the button explicitly to release isolation.

<strong>:: ADD KEYFRAMES ::</strong>

- Default behavior flipped: now adds a keyframe to **selected paths only**. If no path is selected, adds to all paths in the layer.

<h3 style="color:#e94934">FIXED</h3>

<strong>:: ISOLATE SELECTION ::</strong>

- Added guard for unactionable selections: if the layer has only one path, or all paths are selected, the button now shows a clear message instead of locking nothing silently.

<strong>:: GENERAL ::</strong>

- Fixed "Cannot run a script while a modal dialog is waiting for response" errors. Button states (Tweak Path, Isolate Selection) now sync on mouseover instead of background polling.

---

### v1.2.1 - Apr 2026

<h3 style="color:#e94934">CHANGED</h3>

- Updated licensing framework.

---

### v1.2.0 - Mar 2026

<h3 style="color:#e94934">ADDED</h3>

<strong>:: ISOLATE SELECTION ::</strong>

- New tool. Select the paths you want to keep editable and click to lock everything else in the layer. Click again to release all locks.
- SHIFT + selection: Add paths to the current isolated set.
- OPT/ALT + selection: Remove paths from the isolated set.
- SHIFT (nothing selected): Restore the previous isolated selection.

<strong>:: TWEAK PATH ::</strong>

- New tool. Make a shape correction on a single frame and apply that same delta to all keyframes within the work area.
- Hold SHIFT on apply to keep the baseline active for further tweaks.
- Hold OPT/ALT to clear the baseline without applying.

<strong>:: COPY / PASTE SHAPE STATES - COPY / PASTE SELECTED POINTS TO WORK AREA ::</strong>

- Hold SHIFT to copy selected points only (partial copy).
- Hold SHIFT + OPT/ALT to paste those points to every keyframe within the work area.

<strong>:: COLLAPSE POINTS - COLLAPSE TO LINE ::</strong>

- Hold SHIFT to collapse selected points to a line. Direction is detected automatically based on the spread of the selection.

<strong>:: SETTINGS PANEL ::</strong>

- Click the gear icon at the bottom of the panel to open the Settings dialog.
- Choose which features are visible in the panel. Rows are hidden automatically when all their buttons are turned off.

---

### v1.1.3 - Sep 2025

<h3 style="color:#e94934">FIXED</h3>

- Fixed issues where some functions were not working on WINDOWS PCs.
- Renamer now ignores inverted opacity pairs.

---
### v1.1.2 - Sep 2025

<h3 style="color:#e94934">ADDED</h3>

<strong>:: STROKE TO SHAPES ::</strong>

- Added checkbox to hide converted shapes for easier editing.

<strong>:: COLLAPSE POINTS ::</strong>

- Collapsing points in parented shape groups is now supported.

<strong>:: PARENT SHAPE GROUP TO NULLS ::</strong>

- Hold SHIFT to parent Groups



<h3 style="color:#e94934">CHANGED</h3>

<strong>:: MASKS FROM PATHS ::</strong>

- Open paths now create closed Masks by default.
- Masks can now be created from parented shape groups.
- Created Shape Layers with masks now have the same in/out points and is created on top of the original layer.

<strong>:: SOLO OPT/ALT ::</strong>

- Select all points now respects current visibility.

<strong>:: CREATE NULLS TO FOLLOW POINTS :: </strong>

- Created Nulls now have the same in/out points of the original Shape Layer



<h3 style="color:#e94934">FIXED</h3>

<strong>:: CLIPPING MASKS ::</strong>

- Slider values are not reset after converting a new stroke to shape.
- Converted Strokes to Shapes, now parent to nulls properly
- More robust inverted opacity deletion (holding alt/opt)
- Nested groups now work with parented shape groups

<strong>:: ADD KEYFRAMES ::</strong>

- Now it skips masks and any path with expressions.

<strong>:: DELETE POINTS ::</strong>

- Now ignores "inverted opacity" pairs in the selection.

<strong>:: STACKING :: </strong>

- Fixed opacity not inverting when no non-zero keyframes were available
- Group toggle fixed

<strong>:: PARENT SHAPE GROUP TO NULLS ::</strong>

- More robust remove Parent (holding alt/opt)



---

### v1.1.1 - Aug 2025

#### Bug Fixes:
<strong>:: CLIPPING MASKS ::</strong>

- Fixed issue where stroke to shape broke at 1st point with different bezier angles.

---
### v1.1.0 - Aug 2025

#### New features:
<strong>:: CLIPPING MASKS ::</strong>

- Use other shapes in the same layer as clipping masks with merge paths – even fewer layers needed.
- Hold CMD/CTRL to convert strokes to fills, so strokes are cut as well.
<br><br>

<strong>:: PARENT GROUPS with SHIFT ::</strong>

[Stacking]
- Hold SHIFT + Invert Opacity → apply to parent groups.
- SHIFT + OPT/ALT → delete parent group pairs.
- SHIFT + CMD/CTRL → zero out opacity of parent groups.

[Renamer]
- Hold SHIFT to rename parent groups.

[Shade Groups]
- Shade groups now fully respects parent groups and inverted opacity pairs.
<br><br>

<strong>:: CREATE MASKS FROM PATHS → ADD MASKS TO LAYER ::</strong>

-  OPT/ALT now adds masks directly to the layer, with choice of Add or Subtract mode.
-  Target layer can be moved, rotated, or scaled while keeping the mask perfectly aligned.

---
### v1.0.1 - Jul 2025

#### New features:
- Hold OPT/ALT and press the Solo Button to select all points in the selected paths instantly.
- Hold CMD/CTRL and press the Renamer Button to nest selected paths into a new group (and name the group)
<br>

#### Bug Fixes:
- Fixed issue with nested groups and inverted opacity
- CMD/CTRL option on Invert Opacity now reverts back to the original value when clicking more than once

---

### v1.0 - Jul 2025

* Initial release with full suite of cleanup and shape layer tools.