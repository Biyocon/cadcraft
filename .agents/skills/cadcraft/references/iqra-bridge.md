# The contract between Iqra's chat and CadCraft

For developers. The agent doesn't need this file to do its work.

**Status:** nothing of this exists in Iqra (2026-12-24). It is a proposal that follows the pattern of WordCraft and GridCraft. Iqra's code was not read or run here. Statements marked **tested** were run against CadCraft 0.22.1 (`9e6815259a4d`) in Chromium, with a test copy of the bridge.

## Who does what

| Part | Responsibility | Must not |
|---|---|---|
| Model | Reads the snapshot, calls the tools | Reach `request` or `execute`, or be told that something is done before it is |
| Convex | Checks calls against the schema and the list; stores conversations, plans, proposals, decisions and versions | Change the drawing |
| Chat panel (Iqra's origin) | Shows cards, takes the user's decision | Call `window.cadcraft` |
| Bridge (CadCraft's origin) | Checks again, writes, rolls back, saves, holds the copies | Run a method or a command outside its list |
| CadCraft | Carries out commands | – |

```
Model ─tool call─> Convex ─proposal─> chat panel ─MessagePort─> bridge ─window.cadcraft─> CadCraft
```

The bridge and CadCraft share one origin; Iqra has another, on purpose. **Tested:** a page on another origin got no messages from CadCraft and could not read `window.cadcraft`.

## The tools

| Tool | Same as in the other apps | Different in CadCraft |
|---|---|---|
| `foreslaa_i_tegning` | Proposals for content, the same fixed answers | New objects and corrected properties instead of paragraphs or cells |
| `brug_vaerktoej` | `trin`, `begrundelse` | Objects are handles in each step's `indstillinger`; `navn` and `@navn` join steps |
| `find_vaerktoejer` | `soeg`; up to 12 hits | Searches only the approved list |
| `laeg_plan` | `trin` (1 to 8); waits for the user | Nothing |
| `laes_tegning` | New | A drawing is too big for one snapshot, and a picture is needed. Reads only, no approval |
| `fordel_opgaver` | New | Only for the coordinator. The user approves the split |

### `foreslaa_i_tegning`

```json
{
  "type": "object",
  "required": ["begrundelse"],
  "properties": {
    "nye": {
      "type": "array", "maxItems": 40,
      "items": {
        "type": "object",
        "required": ["kommando", "lag", "indstillinger"],
        "properties": {
          "navn": { "type": "string" },
          "kommando": { "type": "string" },
          "lag": { "type": "string" },
          "indstillinger": { "type": "object" }
        }
      }
    },
    "ret": {
      "type": "array", "maxItems": 40,
      "items": {
        "type": "object",
        "required": ["objekter", "felter"],
        "properties": {
          "objekter": { "type": "array", "minItems": 1, "items": { "type": "string" } },
          "felter": { "type": "object" }
        }
      }
    },
    "begrundelse": { "type": "string" }
  }
}
```

### `brug_vaerktoej`

```json
{
  "type": "object",
  "required": ["trin", "begrundelse"],
  "properties": {
    "trin": {
      "type": "array", "minItems": 1, "maxItems": 10,
      "items": {
        "type": "object",
        "required": ["vaerktoej", "indstillinger"],
        "properties": {
          "navn": { "type": "string" },
          "vaerktoej": { "type": "string" },
          "indstillinger": { "type": "object" }
        }
      }
    },
    "begrundelse": { "type": "string" }
  }
}
```

### `laes_tegning`

```json
{
  "type": "object",
  "required": ["kommando"],
  "properties": {
    "kommando": { "type": "string" },
    "indstillinger": { "type": "object" }
  }
}
```

`billede` becomes `request("ui.render", {window, width, height, background: "white"})`. It doesn't move the user's view. With `layout` it becomes `execute("preview", {layout, width: 1200})`, the sheet as it will be printed (**tested**). The other commands are the group Read in [commands.md](commands.md).

### `fordel_opgaver`

```json
{
  "type": "object",
  "required": ["agenter", "krav", "begrundelse"],
  "properties": {
    "agenter": {
      "type": "array", "minItems": 2, "maxItems": 5,
      "items": {
        "type": "object",
        "required": ["navn", "opgave", "lag", "omraade"],
        "properties": {
          "navn": { "type": "string" },
          "opgave": { "type": "string" },
          "lag": { "type": "array", "minItems": 1, "items": { "type": "string" } },
          "omraade": { "type": "array", "minItems": 2, "maxItems": 2 }
        }
      }
    },
    "krav": { "type": "array", "items": { "type": "string" } },
    "begrundelse": { "type": "string" }
  }
}
```

**Answers** are the fixed ones: the proposal is shown and nothing has changed, or `Fejl: Intet er foreslået.` and the reason in Danish.

## The snapshot

| Field | From |
|---|---|
| `fil`, `enhed` (mm, cm, m) | The name of the file; `getvar INSUNITS`: 4, 5, 6 |
| `lag`: name, colour, visible, locked, number of objects | `layer`, `entities` |
| `blokke`, `layouts` | `docInspect` |
| `markering` | The user's selection |
| `objekter`: handle, type, layer, geometry; `udeladt` | `entities`. At most 60 in the test; the rest with `laes_tegning` |

## The approved list

The model never gets free access to `request` or `execute`. The bridge checks both when a proposal is made and when it runs:

1. The command is on the list in [commands.md](commands.md) and in `commands()` of the running version.
2. Every setting marked `*` is there, and **no unknown name** is. CadCraft doesn't check this itself.
3. Every layer exists, exactly as written, or is made earlier in the same proposal. It isn't locked.
4. Every handle exists. Objects to be changed are not on a locked layer. `handles` is never empty or missing.
5. `block` doesn't use a name that exists.
6. `exportpdf` stands alone. `layout.new` has `viewport` `false`.

## Course of an approval

1. The right drawing is in front, and no command of the user's is running (`cmdline.state`). Otherwise wait or refuse.
2. Lock with `inert` **and** `blur()`, and open again in a `finally`. **Tested:** `inert` alone let the keyboard through.
3. Read the objects of the proposal again and compare them with the ones it was made from. Refuse if they differ.
4. Note the undo depth. `undo {"mode":"begin"}`.
5. Run the steps. For `nye`: the command, then `properties.set` with the new handles and `lag`. Never `layer.current`: that changes what the user draws on. `@navn` is replaced by the new handles of that step (for `mview`: `viewports`).
6. After each step, compare numbers: `erased`, `moved`, `changed` must be the number of handles, `skipped` and `ignored` must be empty. Otherwise it is an error.
7. `undo {"mode":"end"}`. Read the drawing again, and store new, changed and deleted handles with the decision.
8. Save: `saveas {path: <name>, overwrite: true}`, which arrives as `cadcraft:save`. `qsave` fails, because a drawing sent in by the page has no file name.

| Situation | What must happen |
|---|---|
| A step fails | `undo {"mode":"end"}`, then `undo {"count":1}` **only if** the depth has grown. An empty group makes no step, and the undo would take the user's own (**tested**) |
| No answer within 30 s | The outcome is **unknown**. Read again before anything is repeated or stored as rejected |
| `busy: 64 calls` | Not run. The bridge sends one proposal at a time, so it shouldn't happen |

**Tested:** the 71 commands ran this way; each proposal was one undo step, a failed step in the middle left the drawing as it was, and drawings were the same after saving and reopening.

## The card

A picture before and after, the new, changed and deleted objects by layer, and the agent's `begrundelse`. A fixed line on every card: "Kan fortrydes i CadCraft, men fortryd fjerner også det, der er lavet bagefter."

A picture **after** needs the steps to be run in a copy first. It also finds errors before the user has approved.

## PDF

`execute("exportpdf", {layout})` without `path` returns the bytes as base64 in `data` (**tested**), so the bridge can store a new file. With `path` it comes as `cadcraft:save`, without a mark that it is an export: stored as an ordinary save it would replace the drawing.

## Several agents

One hidden frame with CadCraft for each agent, on the bridge's page. **Tested:** three copies were ready in 2.9 s and four frames drew at the same time, also with `display: none`. Memory with large drawings is not measured: start with at most three at a time.

### Making a copy

1. `document.bytes` of the user's drawing; `open {data, name}` in the agent's frame. Handles are kept (**tested**).
2. Keep a **base**: all objects, and the content of the named blocks.
3. Give the bridge the agent's `lag`. It refuses new objects on other layers, changes to objects on other layers, and every command in the groups "Layers and blocks" and "Units, layouts and PDF", and `find` with `replace`.
4. The agent's proposals run at once in the copy, with the same checks. Keep the list of the calls that ran, with the handles each one made.

`omraade` is not enforced in the test copy of the bridge. Compare the new objects with it and show what is outside.

### Putting the work into the drawing

After the user's approval, one agent at a time:

1. **Conflict on objects:** what the agent has changed or deleted must be as in the base in the user's drawing. Otherwise stop with the handles.
2. **Conflict on blocks:** the named blocks must have the same content as in the base. Otherwise stop. Without this check, an 800 mm door silently became the drawing's 900 mm door.
3. `undo begin`, and run the agent's calls again on the user's drawing. Replace the handles made in the copy with the new ones as you go: the copies of two agents both start at the same number.
4. Compare every new and changed object with the copy: type, layer, colour, geometry. If one differs, roll back.
5. `undo end`, save, store the decision.

**Tested:** two agents were put in one after the other, with a new, a copied, a moved and a deleted object; each was one undo step, and undoing the last left the first. A third agent that had moved the same object was stopped. A changed block was stopped.

Calls are repeated instead of copying objects over the clipboard: the clipboard is the user's, changed objects would get new handles, and the drawing in front would have to change.

### What the bridge can't see

Two pipes that cross, a door in a wall that has been moved, text on top of text. The coordinator looks for it, and the user decides.

## Order of building

1. `laes_tegning` and the snapshot: the agent can answer questions about a drawing.
2. `foreslaa_i_tegning` and `brug_vaerktoej` with the checks and the card.
3. Sheets and PDF.
4. Copies and `fordel_opgaver`, first with two agents.

## To decide in Iqra

- DWG: the browser refuses it. `cadcraft-cli` can convert to DXF outside the browser, with losses that must be shown to the user.
- Where the copies live when the user closes the page in the middle of a run.
