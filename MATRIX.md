# Process Matrix: CNC vs Vacuum Casting vs 3D Printing vs Sheet Metal vs Rapid Tooling

This matrix is for prototype and small-batch mechanical parts on humanoid and service robots. The drawing remains the authority. Choose a process for the function on the print, then write the implications (draft, stock, finish, inspection) back onto the print.

Volume language in this document is qualitative only: a first article, a short series, or a run that begins to justify tooling. No day counts, hour counts, or capacity figures are given.

## 1. Comparison table

| Question on the print | CNC machining | Vacuum casting | 3D printing | Sheet metal fabrication | Rapid tooling |
| --- | --- | --- | --- | --- | --- |
| Typical role on a robot | Structural parts, joint housings, actuator mounts, datum-quality frames, finished interfaces | Cosmetic or lightly loaded covers and skins; short-series appearance parts | Form studies, fit checks, some functional polymer parts, fixtures and shop aids | Brackets, panels, shallow covers, card cages, frames welded or fastened from flats | Short-series molded parts when the geometry is already stable enough to tool |
| Geometry freedom | High on the milled or turned solid, but limited by cutter reach, workholding, and remaining wall | High for organic covers, with draft, parting, and undercut rules | High, with process-specific limits on overhang, wall, and trapped volume | Limited to unfolded and formed shapes; beads and flanges add stiffness | Follows molding rules: draft, parting, uniform wall, managed undercuts |
| Dimensional control of functional faces | Strong when those faces are machined and inspected to the datum scheme | Fair for overall form; weak as a substitute for a machined bearing bore or a precise flange stack | Depends on process and orientation; finish-machine any datum, seal, or bore that must hold a tight relationship | Strong in-plane for punched or laser features after a good flat-pattern practice; bend accumulation must be planned | Fair to good in the molded state; machine critical faces after molding when the print requires it |
| Material family | Wrought metals and many engineering plastics, as named on the print | Casting resins chosen for the duty; not a silent substitute for structural metal | Process-specific polymers, resins, or powders; metal additive only when the print and the process are actually specified | Commercial sheet in aluminum, steel, or other named stock | Tooling plus a molding material agreed on the print |
| Surface and appearance | Tool witness can be removed or left; finishing (anodizing, powder coating) is planned by face | Good for show surfaces when gates, parting, and paint or coating are planned | Layer or sinter witness is process-dependent; cosmetic faces need a stated finish path | Formed surfaces and fasteners have a distinct look; finish after forming must be named | Can approach production appearance sooner than a one-off machined skin, if the tool and material are right |
| Revision flexibility | High. A model change does not wait on a tool. | High while the master pattern is cheap to change; drops as the pattern and molds are frozen | High for early loops | High for flat-pattern changes; cuts, holes, and bends must be re-checked as a set | Lower once the tool exists. Use this route after the interface is stable. |
| Tooling | Fixtures and workholding, not a cavity tool | Silicone or similar molds taken from a master | Usually no cavity tool; support strategy and orientation matter | Blanking, forming, and welding or hardware fixtures as needed | A cavity tool (soft or short-run, as agreed). This is the point of the route. |
| Honest weak point | Cost and cutter access on large, thin, or heavily pocketed skins if the part is only cosmetic | Material properties and long-term stability may not match a machined metal housing | Anisotropy, surface, and tight-tolerance faces unless stock and secondary machining are planned | Depth of draw, compound curvature, and precision stacks across many bends | Poor fit when the design is still changing, or when the tool is asked to produce an un-drafted, uneven-wall solid |

## 2. Decision notes

### 2.1 Start from function

- If the part locates a joint, carries an actuator, or holds a bearing bore, start with a machining plan for the functional faces. Other processes may form the near-net body, but the interface usually still needs to be machined and inspected.
- If the part is a cosmetic shell, vacuum casting or a well-finished additive or sheet route may be the better first article. Do not buy structural assumptions that the material cannot support.
- If the part is a bracket or a shallow panel, sheet metal should be considered before a fully machined block is treated as the default.

### 2.2 Hybrid routes

Many robot structures are honest only as hybrids:

- Vacuum-cast or additive skin plus CNC inserts or a machined frame.
- Sheet-metal enclosure plus machined mounts.
- Rapid-tooled cover plus machined joint housing.
- CNC first article to freeze interfaces, then a near-net route for later cosmetic covers.

When you use a hybrid, the print must show which faces come from which process, and where stock is left for the secondary operation.

### 2.3 Bearing bores and close interfaces

A bearing bore called ±0.01 mm on the drawing is a drawing requirement for that feature. It is not a reason to machine every cosmetic wall to the same band, and it is not a license to skip masking or recutting after anodizing or coating. If a near-net process forms the body, leave stock and machine the bore to the print.

### 2.4 Finish is part of process selection

Anodizing and powder coating change appearance and can change size. A process that produces a good show surface but cannot protect a bore or a ground pad is not complete. Carry the mask list and the racking plan into the process choice, not into a last-day finishing note.

### 2.5 Documentation does not change with fashion

FAI, MTR, and CoC have the same meaning regardless of process:

- FAI reports actuals against ballooned drawing features and the datum scheme.
- MTR traces the issued material lot.
- CoC refers to the agreed requirements for the order and does not replace FAI when first-article evidence was required.

Additional inspection is agreed per order.

## 3. Worked examples (generic)

These examples are discussion patterns. They are not quotes.

### 3.1 Humanoid torso or limb cover

First question: is it a skin, or does it carry a joint? If it is a skin, vacuum casting or additive is often the faster way to see appearance and cutouts. If it bolts to a joint housing and shares a seal or a locator, treat those faces as machined or as inserts. Keep walls uniform, and write draft and parting if the later process will be a mold.

### 3.2 Joint housing

Start with CNC for the bore, the flange, and the actuator land. A near-net body is optional and only helpful if it still leaves a clear machining plan. Apply ±0.01 mm only if the drawing calls it on the bore. Put the datum scheme on the housing, and make the mating arm or link use the same language.

### 3.3 Actuator mount or structural frame

Prefer CNC or fabricated-and-machined structures. Sheet metal can form panels and some frames, but mount pads that set alignment should be finished and inspected. Do not hide a precision stack inside an un-toleranced weldment.

### 3.4 Service-robot exterior panel

Sheet metal is often enough: commercial thickness, named bends, hardware, and a finish after forming. Use vacuum casting or rapid tooling when the surface is styled beyond honest unfolding. Use CNC when the panel also carries a precise instrument or drive interface.

## 4. Freeze list before comparing quotes

Two quotes are not comparable until the following are the same:

1. Revision of the STEP and the 2D drawing.
2. Material and finish callouts, by face.
3. Datum scheme and the list of features that will be inspected.
4. Which faces are near-net and which are machined.
5. Mask list and color standard, if finishing matters.
6. Document set: FAI, MTR, CoC, and any extra inspection.

If those six items are not frozen, process selection is still a design discussion, not a purchasing decision.

## 5. What not to add to this matrix

Do not append shop capacity, lead time, spindle data, press ratings, or quality-system numbers to this file. If a program needs those facts, they belong in a separately verified order document, not in an open selection matrix.
