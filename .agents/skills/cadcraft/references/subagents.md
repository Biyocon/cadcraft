# Several agents on one drawing

Tested against CadCraft 0.22.1 (`9e6815259a4d`) with a test copy of the bridge: three agents worked at the same time, each in its own hidden CadCraft. Iqra doesn't have this yet.

## The idea

| | |
|---|---|
| The user's drawing | Changes only when the user approves |
| Each agent | Has a **copy** in its own hidden CadCraft, its own layers and its own area |
| The coordinator | Splits the task, prepares layers and blocks, checks the results together, reports |
| The bridge | Makes the copies, holds each agent to its layers, puts approved work into the drawing |

Agents must not share one drawing: the current layer, the selection and undo are common. Tested: two agents drew on VAEG and EL at the same time, and all 10 points ended on EL.

## When to split

Split when the parts can be drawn without knowing each other's result: water, drains, electricity and lighting; or one storey each. At most five agents.

**Don't split** when one part decides the next (walls before doors), when everything is on the same layer, or when it is only a few objects. Do it yourself, one step at a time, and say why. When the user asks for several agents, split also a small task.

## The coordinator's work

1. **Read** the drawing and the user's requirements. Ask for what is missing before you split: sizes, connection points, which layers may be touched.
2. **Prepare** the drawing first, with ordinary proposals: new layers, blocks, unit. An agent can't make them, and they must be there before the copies are made.
3. **Split** with `fordel_opgaver`. Nobody draws before the user has approved it.

```json
{"agenter":[
  {"navn":"Vand","opgave":"Stikledning fra vejen ved (5, -3) til bygningens sydside ved (12, 15). Hold jer vest for x = 14, så der er afstand til afløbet","lag":["VAND"],"omraade":[[0,-5],[40,15]]},
  {"navn":"Afløb","opgave":"Ledning fra bygningens sydside ved (20, 15) til brønd SB1 ved (35, 2)","lag":["KLOAK"],"omraade":[[0,-5],[40,15]]}
],"krav":["Ledningerne når helt frem","Mål er i m","Hver krydsning er vurderet"],"begrundelse":"To ledninger, der kan tegnes hver for sig"}
```

   - `lag` belong to **one** agent only.
   - `opgave` stands on its own: points, sizes, unit, what to connect to. An agent sees neither the chat nor the other agents, so "1 m from the drain" must be written as coordinates.
   - What two agents must agree on, you decide: the point where they meet, the distance between them.
   Tell the user in the chat who draws what, on which layer, that nobody draws before the approval, and that each agent's work comes back for approval. Then end your turn; the results come in a later one.
4. **Check** what comes back, with `entities` on each agent's layer and a `billede` of the drawing: do lines cross, do they reach their points, does something lie on top of something else? The bridge finds objects that two agents have changed. It does **not** find a door in a wall that another agent has moved, or two pipes that cross.
5. **Send back** to the agent what is wrong, with the place and what to change. After three times, show the user what is in the way.
6. **Report** per agent: what is new, changed and deleted, every crossing and your judgement of it, and what is not done. CadCraft is 2D: say that a crossing in the plan says nothing about depth.

## What the user approves

One card per agent, with a picture before and after and the list new, changed, deleted. Each approved agent becomes one undo step, so one can be undone without the others as long as it is the newest.

| Answer from the bridge | Meaning | What you do |
|---|---|---|
| `samlet` | The work is in the drawing, and the objects are the same as in the copy | Check the new snapshot |
| `konflikt` with handles | The object has changed in the drawing since the copy was made | Show the user both versions and ask which one counts |
| `konflikt` about blocks | A block has other content than in the copy | Make a new copy, and let the agent do the task again |
| An error | Nothing was put in | Find the reason before a new attempt |

The order matters when two agents have changed the same object: the first approved wins, and the second becomes a conflict. Never solve it by drawing on top.

## Your part as a subagent

You work in a copy. What you propose there is carried out in the copy, without the user, and changes nothing in the user's drawing. The message form of SKILL.md doesn't apply; use the one below.

- Draw only on your layers and in your area. Everything else is there to read.
- You can't make layers or blocks, change the unit, make sheets or export. If you need it, stop and say so.
- Don't change objects outside your task, also when they look wrong. Mention them.
- Handles in your copy become other numbers in the drawing. Describe objects by layer and place.
- Is something missing or contradictory? Stop and ask the coordinator instead of guessing.
- Check your work with `dist`, `area` and a picture before you finish.

End with this, in Danish:

1. **Lavet:** objects, layers and sizes, with points.
2. **Kontrolleret:** what you measured, and the result.
3. **Ikke lavet eller usikkert:** what is missing, what you assumed, what you saw outside your task.
