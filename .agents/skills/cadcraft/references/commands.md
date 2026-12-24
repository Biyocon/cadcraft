# Approved commands

71 commands. Everything else is blocked: if a task needs another command, tell the user that you can't do it from the chat.

**This list does not replace the running version.** If `find_vaerktoejer` doesn't find a command, or its settings differ, the running version wins.

- **Tested:** CadCraft 0.22.1, commit `9e6815259a4d`, in the browser build (Chromium), through a test copy of the bridge. Every command that changes the drawing gave one undo step per proposal, and one undo gave the same drawing back.
- **Headless:** the same engine; most were run there too. **Desktop:** not tested.

Settings marked `*` are required by the bridge, also where CadCraft doesn't demand them: without handles, CadCraft uses what the user happens to have selected. CadCraft ignores unknown settings without an error; the bridge refuses them.

Points are `[x, y]` in drawing units, angles in degrees, handles are text such as `"101"`. Classes: **change** = propose first. **always** = deletes, replaces or exports, so name what is lost and never treat a general permission as approval.

## Read

With `laes_tegning`, field `kommando`. `billede` is there too: `{"window":[[x1,y1],[x2,y2]]}`, or no setting for the whole drawing, or `{"layout":"Plan A3"}` for a sheet as it will be printed. No approval.

| Command | Settings | Class | What it does and what to know |
|---|---|---|---|
| `entities` | `type`, `layer`, `window`, `crossing`, `limit`, `offset` | read | Objects with handle, type, layer, colour and geometry. `count` is all matches, so fetch the rest with `offset` |
| `texts` | `contains`, `layer`, `window`, `limit`, `offset` | read | Text of TEXT, MTEXT, attributes and leaders |
| `shapes` | `type`, `layer`, `window`, `crossing`, `limit`, `offset` | read | Closed shapes with area and perimeter, for rooms |
| `dist` | `p1`*, `p2`* | read | Distance and angle between two points |
| `area` | `handle`, `points` | read | Area and perimeter of one closed object or a list of points |
| `properties.describe` | `handles`* | read | All properties of an object, and which can be changed |
| `usage` | `type`, `limit`, `offset` | read | `type`: `layers`, `blocks`, `textstyles`, `linetypes`. How many objects use each |
| `countlist` | `space`, `nested` | read | Number of each block |
| `find` | `find`*, `matchCase`, `wholeWord` | read | Where a text occurs. Replacing is a proposal |

## New objects

With `foreslaa_i_tegning`, in `nye`. The layer stands in `lag`, never in `indstillinger`.

| Command | Settings | Class | What it does and what to know |
|---|---|---|---|
| `line` | `points`*, `closed` | change | One LINE per stretch. For walls and pipes use `pline` |
| `pline` | `vertices`*, `closed`, `width` | change | One connected line. A room outline has `closed`: true |
| `rectang` | `p1`*, `p2`, `dimensions`, `rotation` | change | `p2` or `dimensions` `[length, height]` |
| `circle` | `center`*, `radius`, `diameter` | change | `radius` or `diameter` |
| `arc` | `center`, `radius`, `start`, `end`, `p1`, `p2`, `p3` | change | Degrees, counterclockwise from `start` to `end`. Or three points |
| `polygon` | `sides`*, `center`*, `radius`*, `inscribed`, `angle` | change | Regular polygon |
| `ellipse` | `center`*, `major`*, `ratio`*, `start`, `end` | change | `major` is the vector of half the long axis |
| `point` | `at`* | change | Point |
| `text` | `at`*, `text`*, `height`*, `rotation`, `justify` | change | One line. `height` in drawing units |
| `mtext` | `at`*, `text`*, `height`*, `width`, `rotation`, `justify` | change | Several lines, `\n` between them |
| `hatch` | `handles`*, `pattern`*, `scale`, `angle` | change | Fills closed objects. `pattern` such as `ANSI31` or `SOLID`. Follows its edge |
| `dimlinear` | `object`, `p1`, `p2`, `at`*, `rotation` | change | Horizontal or vertical dimension. `p1` and `p2`, or `object` for a line. Follows the objects whose corners or ends it hits exactly |
| `dimaligned` | `p1`*, `p2`*, `at`* | change | Dimension along a slope. Follows in the same way |
| `dimradius` | `handle`*, `at` | change | Radius of a circle or arc |
| `dimdiameter` | `handle`*, `at` | change | Diameter |
| `dimangular` | `lines`*, `at`* | change | Angle between two lines, two handles |
| `mleader` | `points`*, `text`* | change | Note with an arrow. The first point is the tip. Its text is far too small until `height` is set with `ret` |
| `table` | `at`*, `rows`*, `cols`*, `cells`, `title`, `header`, `colWidth`, `rowHeight` | change | `rows` counts data rows, without title and header. Draw it in paper size and enlarge it with `scale`, or the text is far too small |
| `insert` | `name`*, `at`*, `scale`, `rotation`, `attribs` | change | Put in a block the drawing has. `attribs`: `{"NR":"7"}` |
| `revcloud` | `p1`*, `p2`*, `arcLength` | change | Revision cloud |

## Change objects

With `brug_vaerktoej`. All objects must be on layers that are not locked; `edges` and `source` may be.

| Command | Settings | Class | What it does and what to know |
|---|---|---|---|
| `move` | `handles`*, `delta`* | change | `delta` `[dx, dy]` |
| `copy` | `handles`*, `delta`*, `count` | change | `count` copies with the same spacing |
| `rotate` | `handles`*, `base`*, `angle`* | change | Degrees, counterclockwise |
| `scale` | `handles`*, `base`*, `factor`* | change | Changes the real size, not the drawing scale |
| `mirror` | `handles`*, `p1`*, `p2`*, `erase` | change | `erase`: true removes the original, and is then `always` |
| `offset` | `handle`*, `distance`*, `side`* | change | Parallel copy, for example the other side of a wall. `side` is a point on the side it goes to |
| `stretch` | `window`*, `delta`* | change | Moves the corners inside the window and stretches what crosses it. Check afterwards what was caught |
| `trim` | `handle`*, `pick`*, `edges`* | change | Cuts away the piece at `pick`, up to `edges` |
| `extend` | `handle`*, `pick`*, `edges`* | change | Lengthens to `edges`. `pick` is a point on the edge it must reach |
| `lengthen` | `handle`*, `pick`*, `total`, `delta` | change | Gives a line the length `total`, from the end nearest `pick` |
| `fillet` | `h1`*, `p1`*, `h2`*, `p2`*, `radius`* | change | Rounds a corner. `radius` 0 gives a sharp corner |
| `chamfer` | `h1`*, `p1`*, `h2`*, `p2`*, `d1`*, `d2`* | change | Cuts a corner |
| `arrayrect` | `handles`*, `rows`*, `cols`*, `rowSpacing`*, `colSpacing`*, `associative`* | change | Rows and columns, original included. Use `associative`: false, so each copy is an object of its own |
| `arraypolar` | `handles`*, `center`*, `count`*, `angle`, `associative`* | change | Around a centre. Use `associative`: false |
| `properties.set` | `handles`*, `layer`, `height`, `arrowSize` | change | Layer or text height of something an earlier step of the same proposal made: `"handles":"@ny"`. For existing objects use `ret` in `foreslaa_i_tegning` |
| `matchprop` | `source`*, `targets`* | change | Copies layer, colour and other properties from one object |
| `draworder` | `handles`*, `order`* | change | `front` or `back` |
| `attedit` | `handle`*, `values`* | change | Attributes of a block: `{"NR":"7"}` |
| `dimtedit` | `handles`*, `at`* | change | Moves the text of a dimension, not its value |
| `find` | `find`*, `replace`*, `handles`, `matchCase`*, `wholeWord`* | always | Search and replace in the whole drawing. Read first where the text occurs |
| `explode` | `handles`* | always | Splits blocks, polylines and dimensions into parts. They stop belonging together |
| `join` | `handles`* | always | Joins lines that meet end to end. The separate objects disappear |
| `erase` | `handles`* | always | Deletes. Dimensions attached to the object stay, without a connection |

## Layers and blocks

With `brug_vaerktoej`. Not for subagents.

| Command | Settings | Class | What it does and what to know |
|---|---|---|---|
| `layer.new` | `name`*, `color`, `linetype`, `lineweight` | change | New layer. `color` 1 red, 2 yellow, 3 green, 4 cyan, 5 blue, 6 magenta, 7 black/white |
| `layer.set` | `name`*, `on`, `frozen`, `locked`, `color`, `linetype`, `lineweight`, `plot` | change | Changes a layer: hide, lock, colour |
| `layer.current` | `name`* | change | The layer the user draws on. Only when the user asks |
| `rename` | `table`*, `from`*, `to`* | change | `table`: `layer` |
| `laymrg` | `from`*, `to`* | always | Moves the objects to `to` and deletes the layers in `from` |
| `layer.delete` | `name`* | always | Deletes an **empty** layer. Refuses when it is in use |
| `laydel` | `names`* | always | Deletes the layers **and every object on them** |
| `block` | `name`*, `base`*, `handles`*, `keep`* | change | Makes a block. `keep`: `convert` turns the objects into the block, `retain` leaves them. The block lands on the current layer: put it on the right one with `properties.set`. The bridge refuses a name that exists, because CadCraft would change every use of that block |
| `blockreplace` | `block`*, `with`* | always | Replaces every use of one block with another |
| `purge` | `type`*, `names` | always | Removes unused `layers`, `blocks` or `textstyles`. `names` limits it: `"EL*"` |

## Units, layouts and PDF

With `brug_vaerktoej`. Not for subagents.

| Command | Settings | Class | What it does and what to know |
|---|---|---|---|
| `units` | `insunits`* | always | 4 mm, 5 cm, 6 m. Changes the **label only**: nothing is converted |
| `dimstyle` | `name`*, `textHeight`, `arrowSize`, `scale`, `decimals`, `current` | change | Appearance of dimensions. `always` when the style exists, because all its dimensions change |
| `layout.new` | `name`*, `viewport`* | change | New, empty sheet. `viewport` must be `false`: a window made here gets the size of an A4 page and does not follow `pagesetup` |
| `mview` | `layout`* | change | The window on the sheet that shows the drawing. After `pagesetup`, so it fills the paper |
| `layout.rename` | `from`*, `to`* | change | Rename a sheet |
| `layout.delete` | `name`* | always | Deletes a sheet |
| `pagesetup` | `layout`*, `paper`*, `landscape`* | change | `paper` such as `A3`, `A1` |
| `viewport.set` | `handle`*, `scale`*, `center`, `locked` | change | `scale` is paper mm per drawing unit: `"1:50"` when the unit is mm, but `20` for 1:50 when it is m (1000/50). `center` is a point in the drawing |
| `vplayer` | `handle`*, `freeze`, `thaw` | change | Hide or show layers on one sheet only |
| `exportpdf` | `layout`* | always | PDF of one sheet. Stands alone in its proposal. The drawing is not changed |

## Fields in `ret`

`foreslaa_i_tegning` corrects properties of existing objects with `ret`: `layer`, `color`, `linetype`, `lineweight`, `text`, `height`, `rotation`, `radius`, `start`, `end`, `center`, `dimStyle`, `textHeight`, `arrowSize`. Colour is `"ByLayer"`, a name such as `"red"` or a number 1 to 255. A field that the object doesn't have is refused.

## Blocked, and why

| Commands | Reason |
|---|---|
| `lisp`, `script`, `appload`, `cmdline.*`, `ui.*` | Can run anything |
| `undo`, `redo`, `close`, `new`, `open`, `document.*`, `saveas`, `export` | The bridge and the user handle them. `close` drops unsaved changes without asking |
| `select`, `copyclip`, `pasteclip`, `view.set` | The selection, clipboard and view belong to the user |
| `region`, `3d*`, `boundary`, constraints, arrays that stay linked | Not needed for the tasks here, and not tested enough |
