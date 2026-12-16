# Other Tools
---
<h4  id="onion" style="display: flex; align-items: center; gap: 10px;">
  <img src="assets/bt-onionskin.svg" width="50" style="max-width: 50px;" />
  <span>Onion Skin</span>
</h4>

<img src="assets/gifs/onion_skin.gif" alt="Onion Skin" width="100%" style="max-width:550px; height:auto; align: center;" />
<br><br>
Shows forward and backward ghost overlays of nearby frames on the selected layer for reference. The onion skin is excluded from renders and nested comps.
<br><br>

| Modifier | Function | Action |
| -------- | :------: | ------ |
| Click | Activate / Deactivate | Select a layer and click to turn its onion skin on. Click again on a layer that's currently active to turn off every onion skin in the comp. Works on multiple selected layers at once. |
| SHIFT | Add / Remove | Adds a parallel onion skin on the selected layer, or removes just that layer's onion skin if it already has one. |
| OPT/ALT | Remove All | Removes every onion skin setup in the comp. |
| CMD/CTRL | Settings | <img src="assets/gifs/onion-skin-settings-dialog.png" width="100%" style="max-width:350px; height:auto; align: center;"/><br><br>Opens the Onion Skin settings: steps forward/backward, colors (or no color), transparency, decay, and Behind/Blend/On Top positioning. Changes apply live to every onion skin already active in the comp. |

---
<h4  id="isolate" style="display: flex; align-items: center; gap: 10px;">
  <img src="assets/bt-isolateselection.svg" width="50" style="max-width: 50px;" />
  <span>Isolate Selection</span>
</h4>

<img
  src="assets/gifs/isolate_selection.gif"
  alt="Isolate Selection"
  width="100%"
  style="max-width:650px; height:auto; align: center;"
/>

<br>

When working on a complex shape layer, it is easy to accidentally move points that should not be touched. Isolate Selection locks all paths in the layer except the ones you select, keeping everything else frozen in place while you edit.
<br><br>
The button icon changes when isolation is active. Click it again to release all locks.
<br><br>

| Modifier | Function | Action |
| -------- | :------: | ------ |
| Click | Isolate | Select one or more points in the comp viewer, then click to lock all other paths in the layer. Works on shape paths and mask paths. Selecting only mask paths also locks all shape paths, and vice versa. |
| Click (active) | Release all | When isolation is already active, clicking the button releases all locked paths across every layer in the comp. |
| SHIFT + selection | Add to isolated set | Adds the selected paths to the current isolated set without releasing the existing ones. |
| OPT/ALT + selection | Remove from isolated set | Removes the selected paths from the isolated set, locking them again. |
| SHIFT (nothing selected) | Restore previous selection | Restores the last isolated set. Very useful when focusing on a particular part of a character.|

> Locked paths are also immune to **Free Transform** (the double-click transform operation in the comp viewer).

> Mask path support respects the **Affect Masks** setting.

```
💡 IMPORTANT: To add or remove paths when Isolate Selection is active you'll need to use a rectangle selection, as the other points are not directly selectable (If the pen tool is active, holding opt/alt activates the selection tool).
```

---
<h4  id="renamer" style="display: flex; align-items: center; gap: 10px;">
  <img src="assets/bt-renamer.svg" width="50" style="max-width: 50px;" />
  <span>Renamer / Selector</span>
</h4>
<img
  src="assets/gifs/renaming.gif"
  width="100%"
  style="max-width:650px; height:auto; align: center;"
/>
<br>
<br>
This button has triple function:
<br><br>

| Modifier       | Function | Action                       |
| ------------- | :--------: | --------------------------- |
| -      |    Renamer    | <img src="assets/gifs/renamer-dialog.png" width="100%" style="max-width:250px; height:auto; align: center;"/><br><br>Renames selected Shape Groups or mask paths, and updates all other layers/expressions that reference them. When renaming a mask path, also updates `.mask("name")` references in expressions and any layer names that reference the mask.<br> If more than one shape or layer is selected, the function will append "01,02,03..." to the names.<br> <div class="alert-note"> ⚠️ The shape group and mask names need to be unique for the renamer to work fully. If names are not unique, expressions and other layers won’t be updated. </div>    |
| OPT/ALT |   Selector     | Reads a point selection in the comp viewer and selects the Shape Groups and keyframed properties related to it.<br><br> Double-tap `SS` on your keyboard to reveal and isolate the selected properties in the timeline.|
| CMD/CTRL |   Group Shapes     | Groups the selected shapes together. Type the name of the new group in the dialog.<br> <div class="alert-note"> ⚠️ Grouping shapes that have inverted opacity pairs, linked nulls or any other expression related function will break connections. </div>|


```
💡 TIP: The selector is incredibly useful for isolating and editing specific keyframes in the timeline.
```



---
<h4  id="invert" style="display: flex; align-items: center; gap: 10px;">
  <img src="assets/bt-invert.svg" width="50" style="max-width: 50px;" />
  <span>Clone & Invert Opacity</span>
</h4>
<img
  src="assets/gifs/stacking.gif"
  alt="Visibility Tools"
  width="100%"
  style="max-width:400px; height:auto; align: center;"
/>
<br>
<br>
This button has quadruple function:
<br><br>

| Modifier | Function | Action |
| -------- | :------: | ------ |
|      -    |     Stacking   |  Clone Layer or Shape Groups and invert opacity. <br> Click again to invert opacity only.       |
|      OPT/ALT    |    Remove Pair       |     Remove inverted opacity pair (created for stacking) and resets the opacity of the selection   |
|     CMD/CTRL     |   Hide Selection  |    Hides the selection by setting 0% opacity keyframes.<br><div class="alert-note"> ⚠️ When an inverted opacity pair is present, opacity keyframes will be added to the pair as well. Make sure keyframes are aligned with the original object keyframes. </div>    |
|    SHIFT    |   Apply to parent group  |   Holding shift will invert the opacity of the parent group, not the selected shape(s) </div>    |





---

<h4  id="copy" style="display: flex; align-items: center; gap: 10px;">
  <img src="assets/bt-copy.svg" width="50" style="max-width: 50px;" />
  <span>Copy / Paste Shape States</span>
</h4>

| Modifier | Function | Action |
| -------- | :------: | ------ |
|     -     |  Copy state       |   Copy the current state of all selected paths. Works with multiple selections, including mask paths.     |
|     SHIFT     |  Copy selected points only       |   Copy only the currently selected points from each path (partial copy). Useful when you want to lock down specific control points without affecting the rest of the path.     |
|     CMD/CTRL     |    Paste to current frame      |  Paste the copied state to the current time. After a SHIFT copy, pastes just those points to the current frame.       |
|     SHIFT + CMD/CTRL     |    Paste to all keyframes in work area      |  Pastes the copied points to every keyframe within the work area for each affected path. After copying selected points with SHIFT, set the work area to the target range and use this to apply the fix across all keyframes at once.       |

> Mask path support respects the **Affect Masks** setting.

**How to use (Copy / Paste full state):**
1. Select one or more points in the comp viewer (accepts more than one path) and press the button.
2. Move the timeline to the desired point in time.
3. Hold CMD/CTRL and press the button to paste the copied shape state to the current time.
<br><br>

**How to use (Copy / Paste selected points across keyframes):**
1. Select the specific points you want to lock down in the comp viewer.
2. Hold SHIFT and press the button to copy those points.
3. Set the work area to the range of keyframes you want to update.
4. Hold SHIFT + CMD/CTRL and press the button to paste those points to every keyframe within the work area.

> Pasting only works if you keep the same paths selected.


---
<h4  id="tweak" style="display: flex; align-items: center; gap: 10px;">
  <img src="assets/bt-tweakPath.svg" width="50" style="max-width: 50px;" />
  <span>Tweak Path</span>
</h4>

<img
  src="assets/gifs/TweakPath_forDoc.gif"
  alt="Tweak Path"
  width="100%"
  style="max-width:650px; height:auto; align: center;"
/>

<br>

Tweak Path lets you make a shape correction on a single frame and automatically apply those changes to all keyframes within the work area, accounting for how the path is deforming at each frame. It's like "find and replace" for shape edits. Works on both shape paths and mask paths (when **Affect Masks** is enabled).

<br>

**THIS IS A TWO-STEP PROCESS:**
<br><br>

**Step 1 - Register a baseline:**
1. Select the points you want to adjust in the comp viewer.
2. Click the button to register the current state of those points as the baseline. The button icon will change to signal that a baseline is active.
<br><br>

**Step 2 - Apply the tweak:**
1. Adjust the path at the baseline frame - move the points to where they should be.
2. Set the work area to the range of keyframes you want to update.
3. Click the button again to apply the delta to all keyframes in the work area.
<br><br>

| Modifier | Function | Action |
| -------- | :------: | ------ |
|     -     |  Register baseline / Apply delta       |   First click registers the baseline. After adjusting the path, click again to apply the correction to all keyframes in the work area.   |
|     SHIFT (on Apply)     |    Keep baseline after applying      |  By default, the baseline is cleared after applying. Holding SHIFT keeps it active so you can continue tweaking and re-applying.   |
|     OPT/ALT     |    Clear baseline      |  Clears the stored baseline and resets the button to its default state without applying anything.   |

```
💡 TIP: Set a tight work area around only the keyframes that need the correction. Keyframes outside the work area are left untouched.
```

<div class="alert-note"> ⚠️ If a keyframe in the work area has a different point count than the baseline, the correction may not land as expected. Narrow the work area to exclude it. </div>

```
💡 TIP: To reshape many baseline points at once, use Distort Points before applying. Tweak Path's Apply applies the open distort first.
```

---
<h4  id="distort" style="display: flex; align-items: center; gap: 10px;">
  <img src="assets/bt-distort.svg" width="50" style="max-width: 50px;" />
  <span>Distort Points</span>
</h4>

<img
  src="assets/gifs/distort_points.gif"
  alt="Distort Points"
  width="100%"
  style="max-width:550px; height:auto; align: center;"
/>

<br>

Reshape a group of points by dragging the corners of a cage around them, like a free distort. Pull handles out of the cage corners to bend its edges and warp the points along with them. Works on both shape paths and mask paths (when **Affect Masks** is enabled), across several layers at once.
<br>
<br>

**How to use:**
1. Select the points you want to distort in the comp viewer (or select whole paths).
2. Click the button. An orange cage appears around the selection and the button changes to its Apply state.
3. Drag the cage corners. The points follow live and stay inside the cage, even when you pull a corner inward.
4. Click the button again to apply the change to the current frame.
<br><br>

**Bending the edges:** pull handles out of a cage corner (Convert Vertex tool, or OPT/ALT-drag a corner with the Pen tool) to curve that edge. The points along it bend to follow the curve.
<br>
<br>

**Adding cage points:** add points to the cage with the Pen tool for finer control. Each new point stays pinned to its spot on the edge, so you can drag it to push or pull just that part of the shape.
<br>
<br>

**Deleting cage points:** delete any point you added and that edge goes back to a straight line. Delete a corner and the shape folds onto the new edge between its neighbors, as if you had dragged the corner onto it: with three corners left, the cage acts as a triangle. That new edge can be bent and given points like any other.
<br>
<br>

**Deleting the cage layer:** if you delete the cage by hand, the paths show an expression error ("the Distort Points cage was deleted") and can't be edited for the moment. Move the mouse over the Cleanup Master panel and they are released, unchanged, or undo the deletion to get the cage back.
<br>
<br>

| Modifier | Function | Action |
| -------- | :------: | ------ |
|     -     |  Start / Apply       |   First click creates the cage around the selected points. Second click applies the distortion to the current frame and removes the cage.     |
|     OPT/ALT (on Apply)     |  Cancel      |   Removes the cage and leaves the paths as they were.     |

Only the selected points move, and no points are added to your paths. The cage layer itself is locked in place: only its path can be edited.
<br>
<br>

**With Tweak Path:** Distort Points is a handy way to reshape a [Tweak Path](#tweak) baseline. Register the baseline, use Distort Points to reshape those points, then click **Tweak Path's** Apply button. It applies the open distort first and then carries the change to every keyframe in the work area, in a single undo step. (Applying Distort Points on its own changes only the current frame.)
<br>
<br>

**With Points Follow Nulls:** a linked path can be distorted in [edit mode](features-linking.md#editmode) (SHIFT-click Points Follow Nulls first). On Apply, the Nulls of the distorted points move too, handles included (their In/Out Handle values, or the handle Nulls), so the shape stays distorted when you leave edit mode. Animated Nulls get a keyframe at the current frame; Nulls without keyframes move for the whole animation, as if you had dragged them. Points Follow Nulls waits until the distort is applied or cancelled.

```
💡 TIP: Leave the cage untouched and click Apply to back out: nothing is changed and no keyframe is added. (A deleted corner counts as a change: it folds the shape, so Apply bakes it.)
```

<div class="alert-note"> ⚠️ Only the current frame is changed. If the path has keyframes and there isn't one at the current time, a keyframe is added. Paths that already have an expression are skipped. </div>

---
<h4  id="collapse" style="display: flex; align-items: center; gap: 10px;">
  <img src="assets/bt-collapse.svg" width="50" style="max-width: 50px;" />
  <span>Collapse Points</span>
</h4>
Align points precisely on top of each other, or straighten them into a line. Works on both shape paths and mask paths (when **Affect Masks** is enabled).
<br>
<br>

| Modifier | Function | Action |
| -------- | :------: | ------ |
|     -     |  Collapse Points       |   Averages the position of all selected points, collapsing them to the same position.     |
|     SHIFT     |  Collapse to Line      |  Aligns all selected points to a straight line. The direction is detected automatically: if the points are spread horizontally they align to the average Y (horizontal line); if spread vertically they align to the average X (vertical line).     |
|     OPT/ALT     |  Zero bezier handles      |  Zero bezier handles while collapsing.      |

```
💡 TIP: Move points as close to the intended position as possible before using the tool for more predictable and precise results.
```

---
<h4  id="fitarc" style="display: flex; align-items: center; gap: 10px;">
  <img src="assets/bt-fitarc.svg" width="50" style="max-width: 50px;" />
  <span>Fit to Arc / Circle</span>
</h4>
Turn hand-drawn curves into perfect ellipses, circles and arcs. Select the points and the tool works out whether they form a full ellipse or an arc. Works on both shape paths and mask paths (when **Affect Masks** is enabled), and on motion paths.
<br>
<br>

**Motion paths:** select 3 or more spatial keyframes (Position, Anchor Point, or a Point Control) and the keyframes are fitted the same way, getting exact arc tangents. Their timing doesn't change. On 3D layers the arc is fitted in X and Y, and Z stays as it is.
<br>
<br>

**How it decides:**
- **Full ellipse:** when every point of a closed path is selected, when the points wrap most of the way around, or when the first and last points meet (an open path drawn back to its start). The ellipse stays centered on your shape and keeps its proportions and angle.
- **Arc:** any other run of points. The first and last selected points stay exactly where they are, so the arc connects seamlessly to the rest of the path.
- **Straight line:** if the points are closer to a straight line than to any arc, they are lined up instead.
<br>

Points slide onto the curve at their nearest spot, keeping your spacing, and get exact arc handles, so the result is a true ellipse or arc rather than an approximation.
<br>
<br>

| Modifier | Function | Action |
| -------- | :------: | ------ |
|     -     |  Fit to Arc       |   Puts the selected points (or spatial keyframes) on a perfect ellipse or elliptical arc that follows them as closely as possible.     |
|     SHIFT     |  Perfect circle      |  Perfect circle or circular arc instead of an ellipse, with the points (or keyframes) spaced evenly along it.     |
|     CMD/CTRL     |  Keep end tangents      |  A perfect circular arc that leaves the first point in the direction the path comes in and reaches the last one in the direction it goes out, so it continues the path smoothly with no bulge. To make that possible, one end point slides along its own line (like a fillet), so the path outside the selection keeps its direction. The points between keep their spacing (add SHIFT to space them evenly). Two points (or two spatial keyframes) are enough.     |

```
💡 TIP: Select just the points that should form the arc. With only a few points, the tool uses a circular arc, which is the most predictable shape.
```

<div class="alert-note"> ⚠️ If the path has keyframes, the tool adds a keyframe at the current time. A path without keyframes simply gets the new shape. </div>

---
<h4  id="key" style="display: flex; align-items: center; gap: 10px;">
  <img src="assets/bt-key.svg" width="50" style="max-width: 50px;" />
  <span>Add Keyframes</span>
</h4>
Add keyframes to path properties and masks. Works across all selected layers simultaneously.
<br>
<br>

| Modifier | Function | Action |
| -------- | :------: | ------ |
|     -     |  Add keyframes     |   Add a keyframe to selected paths and masks. If nothing is selected, adds a keyframe to all paths in the layer, or to all masks on layers that aren't shape layers (masks need **Affect Masks** on). Works on all selected layers at once.    |


---
<h4  id="delete" style="display: flex; align-items: center; gap: 10px;">
  <img src="assets/bt-delete.svg" width="50" style="max-width: 50px;" />
  <span>Delete Points / Simplify, Keep Animation</span>
</h4>
<img
  src="assets/gifs/delete.gif"
  alt="Visibility Tools"
  width="100%"
  style="max-width:400px; height:auto; align: center;"
/>
<br>
<br>
If you are familiar with shape layers in After Effects you probably know that deleting points in an animated path is a big NO NO. Not anymore.
<br>
<br>
<strong> Say hello to "Delete Points - Keep Animation" and goodbye to unwanted points.</strong>
<br>
<br>

**How to use:**
1. Select one or more points in the comp viewer at any point in time
2. Press the button
3. That's it!
<br>
<br>

| Modifier | Function | Action |
| -------- | :------: | ------ |
|     -     |  Delete Points       |   Deletes the selected points from the current frame, keeping the rest of the animation.     |
|     CMD/CTRL     |  Simplify      |  Opens a slider that removes points from the current frame while keeping its shape as close as possible, with a live preview in the viewer. Drag left for no simplification, right for the fewest points, then click Apply. Works on the selected points (two or more), or on the whole path.     |

```
💡 TIP: Simplify is a quick way to clean up a frame that was drawn with too many points. Apply is a single undo step, and Cancel leaves no trace.
```
<br>

**⚠️ Important:**
- After using this tool, you'll essentially have another version of the path on the same track. This means that any changes made to one of the versions (adding or deleting points the normal way) only affects the current version.
- You can have as many path versions as you want.
- Different shape versions need to have different point count at all times. If you delete or create more points and the count matches the neighboring versions, the versions will merge.

> This function only works on one path at a time.


---
<h4  id="masks" style="display: flex; align-items: center; gap: 10px;">
  <img src="assets/bt-masks.svg" width="50" style="max-width: 50px;" />
  <span>Create Masks from Paths</span>
</h4>
<img
  src="assets/gifs/masks.gif"
  alt="Visibility Tools"
  width="100%"
  style="max-width:650px; height:auto; align: center;"
/>
<br>
<br>

Clicking the button always opens a dialog where you choose where the masks go and how strokes are handled.<br>The masks remain linked to the original paths even if you move the target layer around.
<br><br>

<img src="assets/gifs/create-mask-dialog.png" width="100%" style="max-width:350px; height:auto; align: center;"/>
<br>
<br>

**Dialog options (remembered between sessions):**
<br>

- **Target layer:** choose where the masks are created:

| Option | Behavior |
| ------ | -------- |
| New shape layer *(default)* | Creates a new dedicated shape layer with the masks, placed directly above the source layer and parented to it. |
| Any existing layer | Applies the masks directly to that layer. Works for any layer type. |

- **Subtract:** when checked, creates Subtract masks instead of Add masks.
- **Include strokes:** when enabled, sets Mask Expansion on the created mask, linked to the source shape's stroke width. Expression-driven and respects stroke visibility dynamically.

| Direction | Behavior |
| --------- | -------- |
| Inside − *(default)* | Contracts the mask to the inner stroke edge. |
| Outside + | Expands the mask to the outer stroke edge. |



<span style="
  background-color: #d5d5d5;
  border: 1px solid #a9a9a9;
  border-radius: 15px;
  color: #1e1e1e;
  font-family: 'Roboto Mono', Monaco, courier, monospace;
  font-size: 0.8rem;
  padding: 0 25px 0 25px;
  white-space: pre-wrap;
  display: block;
">
💡 TIP: Great for faces and details that need to be inside a shape. Combine with <a href="/#/features-linking#nulls">Nulls Follow Paths</a> and <a href="/#/features-linking#parent">Parent Shape Group to Null</a>.<br>
</span>

---
<h4  id="clippingmask" style="display: flex; align-items: center; gap: 10px;">
  <img src="assets/bt-clippingmask.svg" width="50" style="max-width: 50px;" />
  <span>Create Clipping Masks</span>
</h4>
<img
  src="assets/gifs/clippingmasks_01.gif"
  alt="Visibility Tools"
  width="100%"
  style="max-width:650px; height:auto; align: center;"
/>
<br>
<br>
This button has triple function:
<br>
<br>

| Modifier | Function | Action |
| -------- | :------: | ------ |
|     -     |  Create Clipping Mask     |  Select a shape and press this button, then choose another shape to act as the mask. A dialog lets you set the options below before applying. Cleanup Master will automatically create the full Merge Paths hierarchy, clipping the first shape with the second.     |
|     OPT/ALT     |    Remove Masks from selected     |  Removes the masks from the selected shapes and return them to the original condition.|
|     CMD/CTRL     |    Convert Strokes to Fills     |  <img src="assets/gifs/clippingmasks_stroketofills_01.gif" width="100%" style="max-width:400px; height:auto; align: center;"/>  <img src="assets/gifs/clippingmasks_stroketofills_01_taper.gif" width="100%" style="max-width:400px; height:auto; align: center;"/><br><br>When clipping strokes, After Effects closes the resulting shape by default. This function avoids that by generating a filled shape that perfectly matches the original stroke, allowing strokes to be clipped just like any other shape. <strong>It supports all cap/join modes and TAPER!</strong><br><br><strong>The script will add 3 effects to your shape layer. </strong><br><br>You can:<br><br>• Control the resolution of the shape by adjusting the samples. <br>• Control the resolution of the line caps by changing the Cap Steps.<br>• Temporatily disable the shape to reduce point clutter by checking the checkbox.<br><br><img src="assets/gifs/strokes_to_fills_sliders.png" width="100%" style="max-width:400px; height:auto; align: center;"/> |

**Dialog options (remembered between sessions):**

<img src="assets/gifs/clipping-masks-dialog.png" alt="Clipping Masks dialog" width="100%" style="max-width:350px; height:auto; align: center;"/>
<br>
<br>

**Mode:** sets the Merge Paths blend mode applied to the mask group:

| Mode | Description |
| ---- | ----------- |
| Merge | Standard merge. |
| Add | Adds the shapes together. |
| Subtract | Subtracts the mask shape. |
| Intersect | Shows only the overlapping area. *(default)* |
| Exclude Intersections | Excludes the overlapping area. |

**Include strokes:** when enabled, adds an Offset Paths modifier to the mask group. The offset amount is expression-linked to the stroke widths of both shapes, so the clipping boundary automatically accounts for strokes.

| Direction | Behavior |
| --------- | -------- |
| Inside − *(default)* | Offsets inward, so the shapes are contained inside the strokes. |
| Outside + | Offsets outward, so the shapes sit on top of the strokes. |

> The selected shape's stroke is only included if it is currently visible. Toggling stroke visibility in AE adjusts the offset live.



<span style="
  background-color: #d5d5d5;
  border: 1px solid #a9a9a9;
  border-radius: 15px;
  color: #1e1e1e;
  font-family: 'Roboto Mono', Monaco, courier, monospace;
  font-size: 0.8rem;
  padding: 0 25px 0 25px;
  white-space: pre-wrap;
  display: block;
">
💡 TIP: You can clip multiple shapes at once and/or clip shapes in sequence. Play with combinations and see what works! <br>
</span>

---
<h4  id="combine" style="display: flex; align-items: center; gap: 10px;">
  <img src="assets/bt-combine.svg" width="50" style="max-width: 50px;" />
  <span>Combine Paths</span>
</h4>

<img
  src="assets/gifs/combine_paths.gif"
  alt="Combine Paths"
  width="100%"
  style="max-width:550px; height:auto; align: center;"
/>

<br>

Merge two or more paths into one, like Pathfinder's Unite, across the whole animation. Works on shape paths and mask paths (when **Affect Masks** is enabled), on one layer or across several.
<br>
<br>

**How to use:**
1. Select the paths or shape groups to combine. Select whole layers to combine everything visible on them.
2. Click the button. It checks every frame first and tells you what will happen before anything changes.
3. Confirm, and the selected paths become one path.
<br><br>

**The result:**
- Goes in the top selected path, which keeps its fill and stroke. Across layers, it goes on the top layer and each path stays where it was, layer animation included.
- Keeps a keyframe at every source keyframe, with its ease, plus extra keyframes only where the in-between frames would drift from the true shape (by more than half a pixel).
- Rectangles, ellipses and polystars become an editable path. Open paths are combined as if closed by a straight line. Paths that cross themselves work too.
<br>

**Before anything changes**, a question lists:
- Frames where the paths come apart. Shapes that still overlap keep being combined; the rest are left out on those frames.
- Gaps enclosed between the paths, which get filled in.
- Linked items that would stop working (inverted opacity pairs, clipping masks, Shade Group, Masks from Paths). They're removed if you continue.
- Expressions that read a deleted path, and modifiers (Trim Paths, Offset Paths...) that the combine doesn't take into account.
<br>

**What stays working:**
- Nulls that follow the combined paths (Nulls Follow Points, Trace Path) are baked to keyframes, so they and their children keep their motion.
- Other expressions that read a merged path, its group or a removed layer are relinked to the result. Any that still error are listed.
- Layers left empty are removed. Layers parented to them move up to their parent and stay in place.
- **With Points Follow Nulls** (in [edit mode](features-linking.md#editmode) or not): the Nulls drive the same points of the combined path, renumbered and renamed to match. Nulls whose point ends up inside the other shapes are listed and deleted.
<br>

| Modifier | Function | Action |
| -------- | :------: | ------ |
|     -     |  Combine Paths       |   Checks the selected paths, lists what will happen, and combines them into one.     |
|     Esc (while checking)     |  Cancel      |   Stops the check. Nothing is changed.     |

**Keep the originals:** turn off **Combine Paths: delete the original paths/layers** in [Settings](interface.md) to keep them, hidden, instead of deleting them. The result then goes in a copy of the first path.

```
💡 TIP: Combine works on the whole comp duration: keyframes outside it are ignored.
```

<div class="alert-note"> ⚠️ Across layers, the layers must be 2D. It doesn't start while Distort Points or Tweak Path is active. </div>

---
<h4  id="shade" style="display: flex; align-items: center; gap: 10px;">
  <img src="assets/bt-shade.svg" width="50" style="max-width: 50px;" />
  <span>Create Shade Group</span>
</h4>
<img
  src="assets/gifs/shade.gif"
  alt="Visibility Tools"
  width="100%"
  style="max-width:650px; height:auto; align: center;"
/>
<br><br>
Think Pre-Comping for shape groups.<br>
This tool will create a clone of the current shape layer with only the selected shape groups.
<br>

| Modifier | Behavior |
| -------- | -------- |
| - | Creates the shade group using whatever's currently saved in Shade Group settings (see CMD/CTRL below). |
| SHIFT | Toggles the hidden originals visible/hidden for editing. Works even if the shade group layer itself is selected: it resolves to the original automatically, switches selection to it while editing, then restores whatever was selected before once you toggle back off. |
| OPT/ALT on shade group layer | Deletes the shade group and restores all hidden originals on the source layer. |
| OPT/ALT on source layer | Restores only the selected hidden groups on that layer. |
| CMD/CTRL | <!-- TODO: replace with <img src="assets/gifs/shade-group-settings-dialog.png" width="100%" style="max-width:350px; height:auto; align: center;" /> once the settings dialog screenshot exists --> Opens the Shade Group settings.<br><br>**Hide Originals** *(off by default)*: when creating a shade group, hides the selected original shapes (eye off) instead of leaving them visible alongside the clone.<br><br>**Properties linked to original** *(all on by default)*: Fills (including gradient fills), Strokes, Shape Transforms, Layer Transforms, and Shape Modifiers (Merge Paths, Offset Paths, Pucker & Bloat, and every other path operation). Any of these left unchecked has its link to the original removed right after the shade group is created, instead of tracking it live. |

> When Hide Originals is on, the clone's opacity dynamically references the original's: keyframes and static values are respected live, as long as Shape Transforms (which includes opacity) stays linked.

**Use this for:**
1. Combining shapes together for shading (adding inner shadow, inner glow effect, and so on...)
2. Also great for comping: create layers to be used as track mattes.
<br>

```
💡 TIP: Always do this as your last step, after all the animation is already cleaned up. As this will create a few more layers, some "comping problem-solving" will be required depending on the complexity of you animation.
```

---
<h4  id="zero" style="display: flex; align-items: center; gap: 10px;">
  <img src="assets/bt-zero.svg" width="50" style="max-width: 50px;" />
  <span>Zero Transforms</span>
</h4>
<img
  src="assets/gifs/zero_transform.jpg"
  alt="Visibility Tools"
  width="100%"
  style="max-width:650px; height:auto; align: center;"
/>
<br><br>
Sometimes, for various reasons, imported shape groups in after effects come with non-zero transform properties. This can cause alignment issues in several situations with different scripts and/or plugins.
<br>
Althought this function is already applied automatically when using anything in Cleanup Master, I decided to leave it as a standalone function in case you need it for other uses.

---
<h4  id="expressions" style="display: flex; align-items: center; gap: 10px;">
  <img src="assets/bt-expressions.svg" width="50" style="max-width: 50px;" />
  <span>Remove Expressions</span>
</h4>
Remove expressions does what the name implies: Remove expressions. 
- Works for the whole layer
- Works for selected properties only
- Works with point selections in the comp viewer
<br>

**Use this for:**
1. Cleanup broken expressions
2. Remove unwanted expressions
<br>

---