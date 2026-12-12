Your quilt is kept in two places: in your browser, and in any quilt file you save. Nothing is sent anywhere.

## Saved in the browser

As you work, the app saves the quilt in this browser on this device. Open the app again and the quilt is there.

At the bottom of the **Quilt** panel, **Storage** says how much is saved and whether the browser will keep it:

- *kept safe*: the browser has promised not to clear it.
- *may be cleared by the browser*: the browser may remove it when the device runs short of space.

The first time you add a photo fabric, the app asks the browser to keep its data.

The saved quilt is tied to that browser. Another browser, another device or a private window starts with an empty quilt, and clearing the browser's site data removes the quilt.

## Saved in a quilt file

**Save quilt file** downloads a file ending in `.quilt`, named after the quilt. It holds the whole quilt: its pieces, shapes, fabrics and photos. The app says *Quilt file saved to your downloads*. On a phone, **Save quilt file** is in the **⋯** menu. <kbd>Ctrl</kbd> + <kbd>S</kbd> does the same on a computer.

Save one whenever you would be sorry to lose the quilt.

## Move a quilt to another computer, phone or tablet

1. On the first device, click **Save quilt file**.
2. Send the file to the other device any way you like: email, a memory stick, a shared folder.
3. On the other device, open Quilt Designer and click **Open quilt file**.

Opening a file replaces the quilt that is open, with its shapes and fabrics. The app does not ask first and Undo does not bring it back, so save that one first if you want it.

## Messages about saving

| The app says | What it means | What to do |
|---|---|---|
| This browser isn't letting the quilt save itself | Often a private window, or an [older copy of the app](#an-older-copy-of-the-app) | Save a quilt file; in an older copy, reload the page once you are connected |
| This browser's storage is full | Your latest changes are not saved | Save a quilt file, then free some space |
| Saving failed | Your latest changes are not saved in this browser | Save a quilt file |
| Your saved quilt couldn't be read | You have a blank quilt, and the saved one has not been written over | Reload the page to try again. Opening a quilt file or starting a **New quilt** saves over the one that would not read, and the app asks first |

A quilt or file with a damaged shape or fabric opens repaired, and the app tells you what it changed.

## Older versions

A quilt saved by version 0.7.2 or later, in a file or in the browser, opens only in version 0.7.2 or later. An older version refuses its file: *This file is not a Quilt Designer project.* Quilts saved before 0.7.2 still open in 0.7.2 or later, with nothing moved and no fabric changed. Their borders, and sashing not laid between linked blocks, stay plain pieces: see [Borders in a quilt from an older version](https://github.com/ddeback/QuiltPlanner/wiki/Borders-and-sashing#borders-in-a-quilt-from-an-older-version).

From version 0.7.2 on, a file from a later version is refused in plainer words: *This quilt was saved by a newer version of Quilt Designer: reload the page to get the newest version*.

### An older copy of the app

The app keeps a copy of itself on your device, so it opens without a connection. Opened with no connection, or a very slow one, it is the version this device last fetched, which may be from before an update. A copy older than 0.7.2 cannot read a quilt that version 0.7.2 or later saved in the browser: it starts with an empty quilt and says *This browser isn't letting the quilt save itself*. Your saved quilt is not touched. Reload the page once you are connected, and the newest version opens with your quilt.

A tab left open on the older version stops saving as soon as the newer one opens in another tab, and says the same. If it holds changes you want, click **Save quilt file** there first: the newest version opens that file. Then reload the tab.

### Linked blocks from version 0.7

A quilt with [linked blocks](https://github.com/ddeback/QuiltPlanner/wiki/Linked-blocks) made in version 0.7 opens with its blocks still linked, in grids. Sashing, plain blocks and setting triangles laid with the blocks become part of their grid where they lie exactly as **Repeat as a block** and **Add sashing** laid them, so **Change sashing…** and **Change blocks…** work on them. Where they do not lie exactly there, they stay plain pieces. A block dragged away from the others opens as a grid of one block, still linked.

A block that fits no place in a grid, such as one turned 30°, opens as plain pieces where it lies, and so does a block given fabrics of its own in an older version. Nothing moves and no fabric changes, and the notice says how many, such as *Opened with repairs: 1 linked block is now ordinary pieces*.

A version from before linked blocks opens such a quilt and shows every piece, but lets you change one block's pieces on their own. When you next open the quilt in version 0.7.2 or later, a block changed that way is unlinked, and the others stay linked. The notice says how many pieces lost their link, such as *Opened with repairs: 9 pieces unlinked from their blocks* when one square of a Nine Patch was moved. If a piece was duplicated there, only the new piece is unlinked: *1 piece unlinked from its block*.
