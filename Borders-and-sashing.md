A **border** is a frame of fabric round the quilt. **Sashing** is the strips between blocks. You lay both from the **Quilt** panel on the right, and change each one later as a whole.

With nothing selected, the **Whole quilt** section of that panel has three buttons: **Add a border**, **Add sashing** and **Resize the quilt**. Each one is a single undo step. **Resize the quilt** is described in [Set the size of the quilt](https://github.com/ddeback/QuiltPlanner/wiki/Lay-out-your-quilt#set-the-size-of-the-quilt). Above those three buttons, the same section lists the quilt's sashing, linked blocks and borders, each with a button to change it: see [Change a border or the sashing](#change-a-border-or-the-sashing).

The three buttons are hidden while the layout is locked. The list stays, for changing fabrics.

The sizes you type are finished sizes. `2.5`, `2 1/2` and `2½` all work. A border or the sashing is ½″ to 24″ wide, and a quilt can be at most 400″ each way.

## Add a border

<p><img src="https://raw.githubusercontent.com/wiki/ddeback/QuiltPlanner/images/border.png" width="380" alt="The Add a border box: a finished border width, a fabric, a Mitred corners (45°) tick box, and a note on cutting the strips and on the corners."></p>

1. Click **Add a border**.
2. Type the **Finished border width** and choose a **Fabric**.
3. Tick **Mitred corners (45°)** if you want 45° diagonal seams at the corners instead of straight butted corners.
4. Click **Add border**.

Four strips go round the edge of the quilt, sides first, then top and bottom. The quilt grows by twice the border width each way. On a quilt with a border, the **Finished size** at the top of the panel is the size with the borders: see [Set the size of the quilt](https://github.com/ddeback/QuiltPlanner/wiki/Lay-out-your-quilt#set-the-size-of-the-quilt).

Add another border and it goes round the first. The message under the boxes says so first: *This adds a second border. To widen the one there, select it and click Change border.* A quilt holds at most 20 borders: with 20, the message says *That would make 21 borders: the most a quilt can hold is 20*, and **Add border** cannot be clicked.

Cut your real border strips last. Measure the sewn top through the middle and cut to that length. The cutting guide lists the length as drawn.

By default the corners are butted: each strip ends square against the next. Tick **Mitred corners (45°)** to draw 45° mitred corners and have the cutting guide size the longer strips automatically (each strip is as long as its side of the quilt plus twice the border's width, plus 3″). See [[Quilting words]] for butted and mitred corners.

## Add sashing

<p><img src="https://raw.githubusercontent.com/wiki/ddeback/QuiltPlanner/images/sashing.png" width="380" alt="The Add sashing box: blocks across, blocks down, a finished sashing width, a fabric and a Cornerstones tick box."></p>

1. Click **Add sashing**.
2. On a quilt of pieces you drew, type how many blocks it has **across** and **down**, as whole numbers from 1 to 100. The message under the boxes gives the block size it works out. On linked blocks, laid with [Repeat as a block](https://github.com/ddeback/QuiltPlanner/wiki/Lay-out-your-quilt#repeat-a-block), the sashing goes between their own blocks, so there are no boxes to type in: the message names them, such as *5 blocks across, 5 down, each 9″ × 9″*.
3. Type the **Finished sashing width** and choose a **Fabric**.
4. Tick **Cornerstones** for a square where the strips cross, and choose a **Cornerstone fabric**.
5. Click **Add sashing**.

Things to know:

- Strips go between the blocks, not round the outside. For a frame round the outside, add a border.
- Sashing and borders go in either order. Sashing added inside a border spreads the blocks apart inside it, and the border moves out to make room.
- On a quilt of pieces you drew, every piece must sit inside one block. The app divides the quilt by the counts you type, and the message names any piece over a dividing line, such as *60 pieces cross a block edge*. **Show** selects them.
- Linked blocks stay linked, with the sashing between them. Sashing goes on one grid of linked blocks at a time: with two, the message says *Sashing goes on one grid of blocks: Unlink the others first*. A piece you drew over the blocks must be moved off first, such as *1 piece lies over the blocks: move it off, or delete it*.
- Blocks set on point take no sashing: *Sashing cannot go between blocks set on point: use Change blocks to set them straight, or add a border instead*.
- When the blocks have sashing already, **Add sashing** opens Change sashing.

## Change a border or the sashing

A border and the sashing change as a whole. Their strips and cornerstones cannot be moved, turned, resized or deleted one at a time: *Border strips stay where the border lays them: to change them, click Change border*, and the same for sashing strips, with Change sashing. A drag on one moves the view of the quilt instead.

To change one, select one of its strips. The **Border** section in the panel on the right names the border with its **Change border…** button: *Border*, or, when there are more, *Inner border*, *Outer border* or *Border 2 of 3, from the inside*. For sashing, the **Grid** section names *Sashing*, with **Change sashing…**. With nothing selected, the same buttons are in the **Whole quilt** section.

The box that made it opens again, titled **Change border** or **Change sashing**, with the border's or sashing's own settings filled in. The message under the boxes reads *No change yet* until you change something, then says what to cut and the new size of the quilt, such as *Cut strips 3½″ wide. The quilt becomes 33″ × 33″.* Click **Apply**. One <kbd>Ctrl</kbd> + <kbd>Z</kbd> undoes it.

- **Change border** changes the border's width, fabric and whether its corners are mitred (**Mitred corners (45°)**).
- **Change sashing** changes the sashing's width and fabric, and its **Cornerstones** and their fabric.

Changing only the width keeps every strip's fabric. A fabric chosen here goes to every strip: see [Fabric for a border, the sashing or plain blocks](#fabric-for-a-border-the-sashing-or-plain-blocks).

While the layout is locked, the box still opens, but only its fabric lists can be changed: *The layout is locked: only fabrics can change*.

### Remove a border or the sashing

**Remove this border**, in Change border, takes the border away, and the quilt shrinks by twice its width. **Remove sashing**, in Change sashing, takes the sashing away and closes the gaps: linked blocks stay linked, and pieces you drew are as they were before Add sashing. Each happens at once, as one undo step.

Selecting all four strips of a border and pressing <kbd>Delete</kbd> does the same as **Remove this border**. Selecting every sashing strip and cornerstone and pressing <kbd>Delete</kbd> does the same as **Remove sashing**.

### Unlink a border or the sashing

**Unlink…** turns a border or the sashing into plain pieces where they lie, to move, resize or delete one at a time. It asks first, saying what it frees:

- In Change border, it frees that border and every border inside it, such as *Borders 1 and 2 become plain pieces. Unlink?* Nothing moves on the quilt.
- In Change sashing, it frees the whole grid, its linked blocks included, such as *9 linked blocks and the sashing become plain pieces. Unlink?* Sashing between pieces you drew has no **Unlink…**: **Remove sashing** gives the pieces back.

## Fabric for a border, the sashing or plain blocks

A border, the sashing, its cornerstones, the plain blocks and the setting triangles each take one fabric, chosen in the box that changes them: **Change border…**, **Change sashing…** or **Change blocks…**. See [Change a border or the sashing](#change-a-border-or-the-sashing) and [Change blocks](https://github.com/ddeback/QuiltPlanner/wiki/Linked-blocks#change-blocks). Each fabric list starts on the fabric they have; *Choose later* leaves them with none.

One strip, cornerstone, plain block or setting triangle can still have a fabric of its own: select it and click a fabric. The list in the box then starts on *Mixed fabrics: keep them*. Leave it there to keep each one's own fabric, or choose a fabric to give it to them all; the message under the boxes says so first, such as *2 strips with their own fabric will take this one too*. *Choose later* leaves them all with none, and the message says *2 strips with their own fabric will lose it*. Changing only a width keeps every fabric.

## Shapes of borders and sashing

Border strips, sashing strips, cornerstones, plain blocks and setting triangles are not in the shape library: see [[Shapes]].

A copy of one, made with **Duplicate** or copy and paste, is a plain piece, and so is each one **Unlink** frees. Each uses a library shape of its size, added to the library if it has none.

## Borders in a quilt from an older version

A quilt made before version 0.7.2 keeps its borders and sashing as plain pieces. They move and change one strip at a time, as they always did, and have no Change button.

Linked blocks made in version 0.7 are the one exception. Their sashing, plain blocks and setting triangles join their grid where they lie exactly as **Repeat as a block** and **Add sashing** laid them, so Change works on those. Where they do not lie exactly there, they stay plain pieces.

To make old borders ones you can change:

1. Select every old border's strips, four for each border (hold <kbd>Shift</kbd> and click each), and press <kbd>Delete</kbd>. Click each strip near its end, not in the middle: the round handle above a selection can sit over the middle of a top strip. With two or more old borders, delete them all now, before adding any back: a border you add goes round everything on the quilt, old border strips too.
2. Press <kbd>Ctrl</kbd> + <kbd>A</kbd>, and under **Size & position** set **Left** and **Top** to `0`. The quilt moves up into the corner the borders left.
3. With nothing selected, set **Finished size** to the size inside the old borders: the quilt's size less twice each border's width. A 44″ quilt with a 4″ border becomes 36″, and so does a 48″ quilt with a 2″ border inside a 4″ one.
4. Click **Add a border** and add each border again, from the inside out: the inner one first, then each one round it.

Churn Dash, Sawtooth Star and Ohio Star opened in a version before 0.7.2 keep their sashing and border as plain pieces. These samples now have neither: to have one as it is now, start a **New quilt** and pick it again.

See also [[Linked blocks]].
