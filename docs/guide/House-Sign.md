# A house sign with sketch text

> **Needs FreeCAD 26.3.** This tutorial uses the Sketcher's new **Text** tool, which FreeCAD still marks as
> experimental. On older versions make the letters with a ShapeString, as in [Getting started](Getting-Started.md).

This tutorial carves a name, a small ornament and a frame into a 144 × 84 mm board, 1.5 mm deep. At the end you
change the name, and the toolpaths follow: draw the sign once, then carve it for every house in the street.

![The carved sign, rendered from the toolpaths](images/house-4-relief.png)

The tools are those of [Getting started](Getting-Started.md): a 60° **V-bit** (tip 0.1 mm) and a 3.175 mm
**end mill**.

## 1. Draw the frame and the ornament

Create a sketch on the XY plane in the **Sketcher** workbench. Everything goes into this one sketch.

1. **Frame:** take the **Rectangle** tool, mode *Center, width, height*, and tick **Rounded corners** and
   **Frame**. Draw it around the origin: 134 × 74 mm outside, corner radius 10 mm, and the second outline 2.5 mm
   inside the first. The addon carves the band between the two.
2. **Leaves:** with **Arc From 3 Points** draw two arcs that share both end points, from (4, -11) to (30, -11),
   bulging 2.6 mm up and down. Draw the same leaf on the left, from (-4, -11) to (-30, -11).
3. **Dot:** a circle of 1.8 mm radius at (0, -11).

The exact numbers are not important. What matters is that every outline is closed, and that no two outlines cross
or touch.

## 2. Write the name

1. Choose **Sketch → Geometries → Text (Experimental)**.
2. In *Text parameters* keep the mode **Width**, pick a bold serif font (here P052-Bold, a Palatino) and type
   `Miller`.
3. Click the left end of the name at (-46, 0), then the right end at (46, 0). The text fills the width between
   the two clicks.

![The Text tool: the name follows the mouse](images/house-1-text.png)

The text stands on a dashed construction line. Constrain **that line**, not the letters; the letters follow it:

- select its two end points and the vertical axis, and make them **symmetric**: the name stays centred;
- give it a **length** of 92 mm: any name will fit the frame;
- put it on the horizontal axis.

Add `EST. 1926` the same way, 40 mm wide and 26 mm below the axis, then close the sketch.

![The finished sketch](images/house-2-sketch.png)

> **Width or Height?** With *Width* a longer name gets smaller letters but always fits. With *Height* all names
> get letters of the same size, and a long one can run into the frame.

## 3. Carve it

1. In the **CAM** workbench create a **Job** from the sketch, with a stock of 144 × 84 mm around it, and add tool
   controllers for the V-bit and the end mill.
2. Select the sketch's clone under *Model*, press **V-Carve Pair**
   (![](../../vcarve_flat/resources/icons/vcarve_pair.svg)), set **Flat Depth** to 1.5 mm and press **OK**.

![The toolpaths](images/house-3-paths.png)

Most of this sign is V-bit work: the end mill only fits into the middle of the leaves. The strokes of the name and
the frame reach the flat floor at 1.5 mm. The strokes of the small date are too narrow for that, so the V-bit cuts
them as shallower grooves.

Run the **Simulator** and post-process as in [Getting started](Getting-Started.md#4-look-at-the-toolpaths).

## 4. Change the name

1. Double-click the sketch to open it again.
2. Double-click **a letter of the name** in the 3D view. (The text does not appear in the *Constraints* list, so
   you cannot open it from there.)
3. Type the new name and press **OK**.

![The Edit Text dialog](images/house-5-edit.png)

4. Close the sketch. Both ops recompute by themselves.

![The same sign with another name](images/house-6-rosewood.png)

The name is still centred and 92 mm wide. Post-process again, and the next sign is ready to cut.

> **Carve the whole sketch, not selected edges.** A new name has new outlines with new edge numbers. An op made
> from the whole sketch, as here, does not mind; one made from selected edges can lose them or carve the wrong ones.

## Next

- [V-Carve Flat and Clearance](V-Carve-Flat.md): what each property does, rest machining with a second end mill.
- [Inlays](Inlays.md): a pocket and a matching plug of another wood.
