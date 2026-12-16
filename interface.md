# Interface

<img
  src="assets/UI.svg"
  alt="Cleanup Master UI"
  width="1000"
  style="max-width:100%; height:auto; align: center;"
/>

---

## Settings

<img
  src="assets/settings_updated_6.png"
  alt="Settings Panel"
  width="100%"
  style="max-width:400px; height:auto; align: center;"
/>

<br>

Click the **gear icon** at the bottom of the panel to open the Settings window. It's a floating window, so you can keep it open while you work; click the gear again to bring it to the front.

### Tool-wide Options

At the top of the Settings dialog, a **Tool-wide options** section contains global behavior toggles:

| Option | Description |
| ------ | ----------- |
| ☑ **Affect Masks** | When enabled, all buttons that support masks will also work on mask paths. Uncheck to revert all tools to shape-only behavior. |
| ☑ **Combine Paths: delete the original paths/layers** | On (default): [Combine Paths](features-other.md#combine) deletes the paths it merged, and layers left empty. Off: they're kept but hidden, and the result goes in a copy of the first path. |

### Control Nulls

Sets up the Nulls the linking tools create, in two side-by-side sections so you can tell them apart: **Points Follow Nulls** on the left, **Nulls Follow Points / Trace** on the right. Each has the same options. Changes apply to new Nulls and to the existing ones in the active comp.

| Option | Description |
| ------ | ----------- |
| **Null Layers / Shape Layers** | **Shape Layers** (default): small guide shape layers. No Solids in the project, even outlines at any scale, and a line from each handle Null to its point.<br>**Null Layers**: real Null layers, all sharing one Solid per kind.<br>Switching only affects new Nulls. Either way, the **Hide Nulls** checkbox in the Linking panel hides them. |
| **Size (px)** | Size of the Nulls. Handle Nulls are 40% of it. With Null Layers, this resizes every control Null of that kind in the project. |
| **Stroke width** | Outline thickness (Shape Layers only). |
| **Color** (Point / Handle color for Points Follow Nulls) | Click a swatch to pick a color. With Null Layers, the Null uses the closest of your After Effects label colors. |

### Feature Visibility

From the Settings dialog you can also choose which features are visible in the panel. Unchecking a feature hides its button entirely, freeing up space and keeping the toolbar focused on what you actually use.

Features are grouped by section:

| Section | Features |
| ------- | -------- |
| **Main Panels** | Visibility Tools, Linking Tools |
| **Other Tools** | Onion Skin, Isolate Selection, Rename / Group, Inverted Opacity, Copy / Paste Path, Tweak Path, Distort Points, Collapse Points, Fit to Arc / Circle, Add Keyframes, Delete Points / Simplify, Create Masks from Paths, Clipping Mask, Combine Paths, Shade Group, Zero Transforms, Remove Expressions |

The Other Tools buttons that are on sit on one row when there are 6 or fewer, otherwise they're split evenly over two rows (the top row gets the extra one when the count is odd), and the section is hidden when they're all off. Click **Reset Defaults** to go back to the default buttons (everything on except Zero Transforms) and the default Control Nulls.

