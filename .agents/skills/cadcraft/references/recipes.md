# Recipes

Every call was run against CadCraft 0.22.1 (`9e6815259a4d`) in the browser, through a test copy of the bridge in [iqra-bridge.md](iqra-bridge.md). Iqra has no CAD chat yet.

Handles and points are examples from this drawing in mm; take yours from the newest snapshot.

| Layer | Content |
|---|---|
| VÆG | Rooms as closed polylines: `101` Stue 5000 × 3000 from (0, 0), `102` Køkken 3000 × 3000, `103` Bad 2000 × 3000. `104` a line from (0, 4000) to (4000, 4000) |
| DØR | Blocks: `111` DØR900 at (1000, 0), `112` DØR800 at (6000, 0), `113` DØR800 at (8500, 0) |
| EL | Block STIK with the attribute NR: `114` nr. 1, `115` nr. 2 |
| INVENTAR | Circles `116` and `117` in Bad, rectangle `118` in Køkken |
| TEKST | `119` Stue, `11A` Køkken, `11B` Bad, height 250 |
| MÅL | `11C` 5000 and `11D` 3000 under the plan. The ends follow the lower left corners of the rooms |
| GRUNDLAG | Locked. `100` the outline of the plot |

**Contents:** 1 Read and measure · 2 A room with name and dimension · 3 A pipe with an arrow · 4 Doors and sockets · 5 Correct text and layer · 6 Move and copy · 7 Trim and extend · 8 Lengthen a line · 9 Move a wall · 10 Other side of a wall · 11 Rows of objects · 12 Replace blocks · 13 Search and replace · 14 Delete · 15 Layers · 16 New block · 17 Table · 18 A sheet to scale · 19 PDF · 20 A sheet in a drawing in m

## 1. Read and measure

Objects of one layer in one area:

`laes_tegning`
```json
{"kommando":"entities","indstillinger":{"layer":"DØR","window":[[5000,-100],[8000,3000]]}}
```
Area and perimeter of a room. 15000000 mm² is 15 m²:

`laes_tegning`
```json
{"kommando":"area","indstillinger":{"handle":"101"}}
```
Distance between two points:

`laes_tegning`
```json
{"kommando":"dist","indstillinger":{"p1":[1000,0],"p2":[6000,0]}}
```
All rooms on a layer, number of blocks, a picture:

`laes_tegning`
```json
{"kommando":"shapes","indstillinger":{"layer":"VÆG"}}
```
`laes_tegning`
```json
{"kommando":"countlist","indstillinger":{}}
```
`laes_tegning`
```json
{"kommando":"billede","indstillinger":{"window":[[-1000,-1500],[11000,5000]]}}
```
`area` measures the outline as drawn. It says nothing about wall thickness: tell the user which line was measured.

## 2. A room with name and dimension

`foreslaa_i_tegning`
```json
{"nye":[{"navn":"rum","kommando":"rectang","lag":"VÆG","indstillinger":{"p1":[5000,3000],"dimensions":[2500,2000]}},{"kommando":"text","lag":"TEKST","indstillinger":{"at":[5700,3900],"text":"Depot","height":250}},{"kommando":"dimlinear","lag":"MÅL","indstillinger":{"p1":[5000,5000],"p2":[7500,5000],"at":[6250,5500]}}],"begrundelse":"Depot på 2,5 × 2 m over Køkken, med navn og mål"}
```
**Check:** `area` of the new object is 5000000, and the text stands inside the room.

The dimension follows Depot, because both points are exactly on its corners.

For a line it is enough to name it:

`foreslaa_i_tegning`
```json
{"nye":[{"kommando":"dimlinear","lag":"MÅL","indstillinger":{"object":"104","at":[2000,4400]}}],"begrundelse":"Mål på væggen over Stue. Det følger med, hvis væggen ændres"}
```
On a room, `object` measures one of its sides only, not the one you may want. Use `p1` and `p2` on the corners to choose.

## 3. A pipe with an arrow

The layer comes first, in a proposal of its own:

`brug_vaerktoej`
```json
{"trin":[{"vaerktoej":"layer.new","indstillinger":{"name":"AFLØB","color":3}}],"begrundelse":"Nyt grønt lag til afløb"}
```
When it is approved:

`foreslaa_i_tegning`
```json
{"nye":[{"kommando":"pline","lag":"AFLØB","indstillinger":{"vertices":[[9500,2500],[9500,-1300],[2000,-1300]]}},{"navn":"pil","kommando":"mleader","lag":"AFLØB","indstillinger":{"points":[[5500,-1300],[6000,-1600]],"text":"Ø110 PP"}}],"ret":[{"objekter":["@pil"],"felter":{"height":125,"arrowSize":125}}],"begrundelse":"Afløb fra vasken i Bad ud under Stue, med påskrift"}
```
`ret` runs after `nye`. Without it the text of the arrow is 0.18 high and can't be seen: take `height` from similar text.

**Check:** the first and last points are where the user said, and the pipe is on AFLØB.

## 4. Doors and sockets

`foreslaa_i_tegning`
```json
{"nye":[{"kommando":"insert","lag":"DØR","indstillinger":{"name":"DØR900","at":[5000,500],"rotation":90}},{"kommando":"insert","lag":"EL","indstillinger":{"name":"STIK","at":[7700,1500],"attribs":{"NR":"3"}}}],"begrundelse":"Dør på 900 mellem Stue og Køkken, og stikkontakt nr. 3 i Køkken"}
```
`rotation` turns around the insertion point, counterclockwise. Look at a picture afterwards: the hinge can end up on the wrong side.

## 5. Correct text and layer

`foreslaa_i_tegning`
```json
{"ret":[{"objekter":["11A"],"felter":{"text":"Alrum"}},{"objekter":["118"],"felter":{"layer":"VÆG","color":"ByLayer"}}],"begrundelse":"Køkken hedder Alrum, og bordet flyttes til laget VÆG"}
```

## 6. Move and copy

`brug_vaerktoej`
```json
{"trin":[{"vaerktoej":"move","indstillinger":{"handles":["112"],"delta":[500,0]}}],"begrundelse":"Døren i Køkken flyttes 500 mm mod højre"}
```
A copy with a new number, in one proposal:

`brug_vaerktoej`
```json
{"trin":[{"navn":"ny","vaerktoej":"copy","indstillinger":{"handles":["114"],"delta":[0,1000]}},{"vaerktoej":"attedit","indstillinger":{"handle":"@ny","values":{"NR":"4"}}}],"begrundelse":"Kopi af stikkontakt 1, 1 m højere oppe, som nr. 4"}
```

## 7. Trim and extend

`pick` is on the piece that goes away in `trim`, and on the edge that must be reached in `extend`:

`brug_vaerktoej`
```json
{"trin":[{"vaerktoej":"extend","indstillinger":{"handle":"104","pick":[11000,4000],"edges":["100"]}}],"begrundelse":"Væggen forlænges mod højre til skellet"}
```
`brug_vaerktoej`
```json
{"trin":[{"vaerktoej":"trim","indstillinger":{"handle":"104","pick":[500,4000],"edges":["@kant"]}}],"begrundelse":"Stykket til venstre for kanten fjernes"}
```
The second call needs an edge that crosses the line: `"@kant"` stands for its handle.

## 8. Lengthen a line

`brug_vaerktoej`
```json
{"trin":[{"vaerktoej":"lengthen","indstillinger":{"handle":"104","pick":[4000,4000],"total":4500}}],"begrundelse":"Væggen bliver 4,5 m. Den højre ende flyttes"}
```

## 9. Move a wall

Bad becomes 600 mm wider to the right. First see what has a corner in the window:

`laes_tegning`
```json
{"kommando":"entities","indstillinger":{"window":[[9900,-100],[10100,3100]],"crossing":true}}
```
`"crossing":true` also shows what is only partly inside, as `stretch` does.

`brug_vaerktoej`
```json
{"trin":[{"vaerktoej":"stretch","indstillinger":{"window":[[9900,-100],[10100,3100]],"delta":[600,0]}}],"begrundelse":"Højre væg i Bad flyttes 600 mm, så rummet bliver 2,6 m bredt. Andet flytter ikke med"}
```
**Check:** the area is 7800000, and doors and fixtures stand where they should.

A wall **between** two rooms changes both. To move the rooms behind it along, see recipe 21. A dimension follows when the corner it is attached to moves.

## 10. Other side of a wall

`brug_vaerktoej`
```json
{"trin":[{"navn":"side","vaerktoej":"offset","indstillinger":{"handle":"104","distance":120,"side":[2000,4500]}}],"begrundelse":"Væggens anden side, 120 mm over den første"}
```

## 11. Rows of objects

`brug_vaerktoej`
```json
{"trin":[{"vaerktoej":"arrayrect","indstillinger":{"handles":["116"],"rows":2,"cols":1,"rowSpacing":-600,"colSpacing":0,"associative":false}}],"begrundelse":"En vask mere, 600 mm under den første"}
```
`rows` and `cols` include the original.

## 12. Replace blocks

One door: delete it and insert the other block at the same point. All of them:

`brug_vaerktoej`
```json
{"trin":[{"vaerktoej":"blockreplace","indstillinger":{"block":"DØR800","with":"DØR900"}}],"begrundelse":"Begge døre på 800 (Køkken og Bad) bliver til 900"}
```

## 13. Search and replace

`laes_tegning`
```json
{"kommando":"find","indstillinger":{"find":"Bad","wholeWord":true}}
```
`brug_vaerktoej`
```json
{"trin":[{"vaerktoej":"find","indstillinger":{"find":"Bad","replace":"Badeværelse","matchCase":true,"wholeWord":true}}],"begrundelse":"Bad skiftes til Badeværelse 1 sted i tegningen"}
```

## 14. Delete

`brug_vaerktoej`
```json
{"trin":[{"vaerktoej":"erase","indstillinger":{"handles":["117"]}}],"begrundelse":"Sletter den højre vask i Bad"}
```
Never without handles.

## 15. Layers

`brug_vaerktoej`
```json
{"trin":[{"vaerktoej":"layer.set","indstillinger":{"name":"MÅL","on":false}}],"begrundelse":"Skjuler laget MÅL. Intet slettes"}
```
Move everything to another layer and remove the empty one:

`brug_vaerktoej`
```json
{"trin":[{"vaerktoej":"laymrg","indstillinger":{"from":["INVENTAR"],"to":"DØR"}}],"begrundelse":"3 objekter fra INVENTAR flyttes til DØR, og INVENTAR fjernes"}
```
Delete a layer with everything on it, when the user has answered clearly that the objects go too:

`brug_vaerktoej`
```json
{"trin":[{"vaerktoej":"laydel","indstillinger":{"names":["EL"]}}],"begrundelse":"Sletter laget EL og de 2 stikkontakter på det"}
```

## 16. New block

`brug_vaerktoej`
```json
{"trin":[{"navn":"vask","vaerktoej":"block","indstillinger":{"name":"VASK","base":[9000,2500],"handles":["116"],"keep":"convert"}},{"vaerktoej":"properties.set","indstillinger":{"handles":["@vask"],"layer":"INVENTAR"}}],"begrundelse":"Vasken i Bad bliver til blokken VASK, som kan sættes ind igen"}
```

## 17. Table

Two proposals. First the table in paper size (mm on the paper):

`foreslaa_i_tegning`
```json
{"nye":[{"kommando":"table","lag":"TEKST","indstillinger":{"at":[0,-2500],"rows":3,"cols":2,"colWidth":40,"rowHeight":9,"title":"Arealer","header":["Rum","m²"],"cells":[["Stue","15,0"],["Køkken","9,0"],["Bad","6,0"]]}}],"begrundelse":"Tabel med rummenes arealer under planen. Den gøres større i næste forslag"}
```
Then its size for 1:50, with the handle from the new snapshot:

`brug_vaerktoej`
```json
{"trin":[{"vaerktoej":"scale","indstillinger":{"handles":["@tabel"],"base":[0,-2500],"factor":50}}],"begrundelse":"Tabellen får den størrelse, der passer til 1:50"}
```
`"@tabel"` stands for that handle. Without the enlargement the table is there but looks like a dot. It does not follow later changes in the drawing. Say so.

## 18. A sheet to scale

The order matters. A window made before `pagesetup` keeps the size of an A4 page.

`brug_vaerktoej`
```json
{"trin":[{"vaerktoej":"layout.new","indstillinger":{"name":"Plan A3","viewport":false}},{"vaerktoej":"pagesetup","indstillinger":{"layout":"Plan A3","paper":"A3","landscape":true}},{"navn":"vindue","vaerktoej":"mview","indstillinger":{"layout":"Plan A3"}},{"vaerktoej":"viewport.set","indstillinger":{"handle":"@vindue","scale":"1:50","center":[4500,1500],"locked":true}}],"begrundelse":"Nyt ark, A3 liggende, planen i 1:50"}
```
**Check:** `laes_tegning` with `billede` and `{"layout":"Plan A3"}` shows the sheet as it will be printed.

**Does it fit?** The window on A3 landscape is 407 × 284 mm. In 1:50 it shows 20.4 × 14.2 m. If the drawing is bigger, propose a bigger sheet or another scale; don't change it yourself.

## 19. PDF

Alone in its proposal, and only for a sheet with a window:

`brug_vaerktoej`
```json
{"trin":[{"vaerktoej":"exportpdf","indstillinger":{"layout":"Plan A3"}}],"begrundelse":"PDF af arket Plan A3. Tegningen ændres ikke"}
```

## 20. A sheet in a drawing in m

`scale` is paper mm per drawing unit, so 1:N is `1000/N` when the unit is m: 1:50 is `20`, 1:100 is `10`, 1:200 is `5`. `"1:200"` would make the drawing a dot, without an error.

`brug_vaerktoej`
```json
{"trin":[{"vaerktoej":"layout.new","indstillinger":{"name":"Situationsplan","viewport":false}},{"vaerktoej":"pagesetup","indstillinger":{"layout":"Situationsplan","paper":"A3","landscape":true}},{"navn":"vindue","vaerktoej":"mview","indstillinger":{"layout":"Situationsplan"}},{"vaerktoej":"viewport.set","indstillinger":{"handle":"@vindue","scale":5,"center":[20,15],"locked":true}}],"begrundelse":"Situationsplan i 1:200 på A3"}
```

## 21. Make a room wider and move the next ones along

Køkken becomes 300 mm wider. Bad keeps its size and moves with its door, fixtures and name. The window goes from just before the moving wall and out past the last room:

`brug_vaerktoej`
```json
{"trin":[{"vaerktoej":"stretch","indstillinger":{"window":[[7900,-100],[10100,3100]],"delta":[300,0]}}],"begrundelse":"Køkken bliver 300 mm bredere. Bad flytter 300 mm mod højre med dør, inventar og navn"}
```
Check first with `entities` that all of the next room is inside, and look for things in the wider room that stand by the moving wall, such as a socket. Say whether they move or stay.

**Check:** both rooms with `shapes`, and one object in the moved room.

## 22. Dimensions in a drawing in m

New dimensions get text 2.5 units high, which is 2.5 m here. Make a style first: with `scale` 0.2 the text is 0.5 m, which is 2.5 mm on paper in 1:200. If there is no layer for dimensions, propose one in the same card:

`brug_vaerktoej`
```json
{"trin":[{"vaerktoej":"layer.new","indstillinger":{"name":"MÅL","color":1}},{"vaerktoej":"dimstyle","indstillinger":{"name":"M200","scale":0.2,"decimals":2}}],"begrundelse":"Nyt lag MÅL og en målstil til 1:200. Intet tegnes endnu"}
```
`foreslaa_i_tegning`
```json
{"nye":[{"navn":"laengde","kommando":"dimlinear","lag":"MÅL","indstillinger":{"p1":[10,15],"p2":[25,15],"at":[17.5,12]}},{"navn":"dybde","kommando":"dimlinear","lag":"MÅL","indstillinger":{"p1":[25,15],"p2":[25,25],"at":[28,20]}}],"ret":[{"objekter":["@laengde","@dybde"],"felter":{"dimStyle":"M200"}}],"begrundelse":"Mål på bygningen: 15 m og 10 m"}
```
**Check:** the values, and a picture. `at` decides the direction: beside the object gives the vertical size, above or below gives the horizontal. The wrong side gives 0 or the other size, without an error.
