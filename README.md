# Axis Cylinder

A Fusion 360 add-in with one command, **Cylinder from Axis**: a solid cylinder
placed by a direction and an origin that are both read off the model rather than
typed in.

Built for screw and pin trajectories on patient-specific plates and guides, where
the direction that matters is *perpendicular to this bit of bone* or *down this
bore*, and there is often no analytic normal or axis to read off it.

## How to use

### Where the button is

Design workspace, two places (the same command):

- **Solid** tab > **CREATE** panel > **Cylinder from Axis**
- **Mesh** tab > **MODIFY** panel > **Cylinder from Axis**

### Before you start

- You need the geometry the direction comes from: a face (planar, cylindrical,
  scanned or lofted), a straight or circular edge, a sketch line, a construction
  axis or a construction plane.
- The fits read BRep faces (solid or surface bodies). A mesh body has no BRep
  faces, so convert it first if the direction has to come from a mesh.
- Nothing else is needed. The add-in runs on Fusion's own Python, standard
  library only. No external Python, no packages.

### Step by step

1. **Activate the component the cylinder should belong to.** The cylinder is
   created in the **active** component: the root, unless you have activated
   another one. See *What you get* for why this matters.
2. Click **Cylinder from Axis**.
3. In **Direction from**, choose how the direction is found:

   | Option | Select | Direction | Default origin |
   |---|---|---|---|
   | **Perpendicular to a surface (fitted plane)** (first-use default) | **Surface**: one or more faces | normal of one least-squares plane through all of them | their centre of gravity, dropped onto the surface if **Put a surface origin on the surface** is ticked |
   | **Along an edge or axis** | **Edge or axis**: one straight or circular edge, construction axis, sketch line, face or construction plane | the edge/line direction; a circle's normal; the axis of a cylindrical or conical face; the normal of a planar face or construction plane | see the next table |
   | **Axis of a cylindrical face** | **Cylindrical face**: one face | its exact axis | middle of the axis over the face |
   | **Axis of a cylinder fitted to a surface** | **Surface**: one or more faces, cylindrical or not | axis of a least-squares cylinder through all of them | middle of the fitted axis over the surface |

   Default origin in **Along an edge or axis**:

   | You picked | Default origin |
   |---|---|
   | straight edge, sketch line | its midpoint |
   | circular edge or arc | its centre |
   | cylindrical or conical face | middle of its axis over the face |
   | planar face | its centre of gravity, dropped onto the face |
   | construction axis made from two points | midpoint of its two points |
   | construction axis made from an edge or a round face | as for that edge or face |
   | construction axis with no extent of its own (for example one copied by a component mirror, which loses its points) | middle of where the axis runs through its own component's bodies, taking the run nearest the axis origin; a hole it threads counts |
   | construction axis that meets no body of its component | a point on the axis; the panel says so - pick an origin |
   | construction plane | the plane's origin |

4. Optional: pick **Origin (optional)** to override the default. It takes a
   vertex, sketch point or construction point (used as is), or a face (its centre
   of gravity). Clear the selection to go back to the default.
5. Set the size and options:

   | Input | Default (first use) | Unit | What it does |
   |---|---|---|---|
   | **Diameter** | 4 | mm | Cylinder diameter. In the two cylinder modes it is overwritten with the surface's own diameter each time you pick a surface or switch mode; type over it afterwards if you want another size. |
   | **Length** | 20 | mm | Cylinder length from the origin along the direction. In the two cylinder modes it is overwritten with the surface's length along the axis, as above. |
   | **Half each way from the origin** | off | - | Centres the cylinder on the origin instead of starting it there. Ticked automatically when you switch to any of the three axis modes. |
   | **Flip the direction** | off | - | Reverses the direction. |
   | **Put a surface origin on the surface** | on | - | Moves a face's centre of gravity onto the face. Shown only when the origin comes from a face. Keep it on for a screw entry point on bone; turn it off for a point in the middle of a bore. |
   | **Preview** | off, at every opening | - | Builds the real cylinder on every change so you can see it. |

6. Read the panel at the bottom of the dialog (see *Checking the result*).
7. Click **Create**. It stays greyed out until a direction, an origin, and a
   diameter and length above zero are all available.

Diameter, length, the three checkboxes and the direction mode are remembered for
the next time you open the command (only when you click **Create**).

### What you get

- One solid body named **`Cylinder <diameter> x <length> mm`**, for example
  `Cylinder 4.00 x 20.00 mm`.
- It is put in the **active component**, at the place where the picked geometry
  is **on screen at the moment you click Create** (world position). This works
  when the picked geometry is inside a moved, mirrored or nested component.
- It has **no link to the geometry it was read from**. If the source moves or
  changes later, the cylinder does not follow. If you want the cylinder to move
  with a plate, activate the plate's component before you start, so the body is
  stored in that component.
- In a parametric design the body is inside a **Base Feature** in the timeline.
  In a direct design it is a plain body.
- If you dragged a component and did not press **Capture Position**, adding a
  feature would normally snap it back. The tool records the positions, builds
  the cylinder, and puts the moved components back where you left them. The move
  is still pending: pressing Capture Position is still your decision.
- Nothing is cut or joined. Use **Combine** yourself to make a hole, a sleeve or
  a boss.

### Checking the result

The panel under the inputs shows, live:

- **direction**: the unit vector and where it came from;
- **origin (default)** or **origin (picked)**: coordinates in mm and where it
  came from, including how far a centre of gravity was moved onto the surface;
- **cylinder**: diameter x length, *half each way* or *all one way*;
- in the cylinder modes, **surface**: the face's own diameter and length along
  the axis;
- **plane fit** or **cylinder fit**: rms and worst deviation in mm, the number of
  points used, and for a cylinder the degrees of arc covered.

Bold warnings appear when a fit should not be trusted:

- the surface stands more than 2 % of its own width off the fitted plane;
- the surface departs from the fitted cylinder by more than 5 % of its radius;
- less than 45 degrees of the circumference is there, so radius and axis are
  weakly defined.

Before you trust a trajectory, check the worst deviation against your tolerance,
check that the direction points the way you meant (use **Flip the direction** if
not), and turn on **Preview** to see the cylinder against the part.

### Where it fits

Use it for screw and pin trajectories on a patient-specific plate or guide:
perpendicular to a fitted patch of bone or plate surface, along a planned axis,
or down an existing bore. Then cut or join the cylinder with Combine to make the
hole or the drill sleeve.

### Known limits

- No parametric link: re-run the command if the source geometry changes.
- A plane fitted to a strongly curved surface still gives a normal; read the
  deviation and the warning, not just the direction.
- The fits use Fusion's display tessellation of the faces. The cylinder fit is
  pure Python and uses at most 4000 points (the length along the axis still uses
  all of them).
- An infinite construction axis that meets no body of its own component has no
  natural middle: pick an origin.
- Several faces are fitted together as one patch, so include only faces that
  belong to the same feature.

## Direction first, then the origin

You choose **how the direction is found** and pick the geometry for it. The
origin then **defaults from that same geometry**, and the dialog shows where it
landed. Picking something in **Origin (optional)** overrides the default; clear
it to go back.

| Direction from | you select | direction | default origin |
|---|---|---|---|
| **Perpendicular to a surface (fitted plane)** | one or more faces | normal of one total-least-squares plane through them | their centre of gravity, dropped onto the surface |
| **Along an edge or axis** | a straight or circular edge, construction axis, sketch line, cylindrical/conical face | read off the entity | the midpoint of the axis: edge or sketch-line midpoint, circle centre, middle of the face along its axis, midpoint of a two-point axis's points |
| **Axis of a cylindrical face** | one cylindrical face | its analytic axis, exactly | the midpoint of the axis over the face |
| **Axis of a cylinder fitted to a surface** | one or more faces, cylindrical or not | axis of a least-squares cylinder through them | the midpoint of the fitted axis over the surface |

In the two cylinder modes the **diameter and length default to the surface's
own** when you pick it — written into the fields once, so you can still type a
pin longer than its bore. Switching to any axis mode also ticks **Half each way
from the origin**, since the origin is now the middle of the axis; untick it if
you want the cylinder to start there.

A construction axis built from two points takes the midpoint of those points; one
built from an edge or a round face takes that entity's midpoint. An axis with no
extent of its own - for example one a component mirror copied as a fixed line,
losing its points - takes the middle of where it runs through its own
component's bodies (a hole it threads counts), the run nearest the axis origin.
Only an axis that meets none of them is left without a midpoint, and the dialog
says so: pick an origin.

Everything is read where it is **on screen at the moment of the click** (world
space), so a pick inside a moved, mirrored or nested component gives the
direction and origin you see, not the ones stored in the component.

### Every fit reports itself

A direction is only as meaningful as the primitive it came from, so both fits
print their residuals in the dialog:

```
plane fit      rms 0.0412 mm, worst 0.1883 mm, over 2104 points
cylinder fit   rms 0.0031 mm, worst 0.0120 mm, 353 deg of arc, over 1880 points
```

and warn in bold when they should not be trusted: a plane that the surface stands
more than 2% of its own width off; a cylinder the surface departs from by more
than 5% of its radius, or one fitted to less than 45 degrees of arc, where the
radius and the axis are barely constrained.

Several faces are fitted **together**, as one patch, rather than fitted
separately and averaged — averaging would weight a sliver face as heavily as the
one actually carrying the surface.

The cylinder fit is Fit Primitives' `fit_cylinder`, unchanged: seeded from the
uncentred moment of the surface normals (every normal of a cylinder is
perpendicular to its axis), then Levenberg-Marquardt on the true geometric
residual. Past 4000 mesh vertices it fits a subsample; the extent along the axis
always uses every vertex, so the midpoint and length are not shortened.

### Origin override

| you select | origin |
|---|---|
| a vertex, sketch point or construction point | that point |
| a face | its **centre of gravity** — `BRepFace.centroid`, computed by Fusion from the real surface, not from a tessellation |

On a curved face the centre of gravity generally does **not** lie on the face, so
**Put a surface origin on the surface** (on by default) drops it onto the face
with the surface evaluator and reports how far it moved. For a screw starting at
the bone you want the point on the bone; for an axis down the middle of a bore you
do not, so it is a checkbox rather than a rule.

## Length

A length you type, running from the origin along the direction, with **Half each
way from the origin** to centre it instead and **Flip the direction** to reverse
it. Nothing is trimmed to other geometry — boolean the result yourself.

With **Preview** ticked (it is off every time the dialog opens), the preview is
the real body, rebuilt on every input change.

## Why it is fitted to vertices, and weighted by area

Both points are inherited from [Fit Primitives](https://github.com/iagoandreu/fit-primitives),
whose plane fit this is:

- **Vertices, not triangle centroids.** Centroids of a tessellated surface lie
  *inside* it; vertices sit on it.
- **Weighted by a third of each adjacent triangle's area**, the standard lumped-area
  approximation to a surface integral — so a face tessellated finely in one corner
  does not drag the plane towards that corner.

## Install

1. Clone or copy this folder anywhere.
2. Run `powershell -File install.ps1`. It copies the add-in into
   `%APPDATA%\Autodesk\Autodesk Fusion 360\API\AddIns\AxisCylinder`.
3. In Fusion: **Utilities → ADD-INS → Scripts and Add-Ins → Add-Ins** →
   `AxisCylinder` → tick **Run on Startup** → **Run**.
4. The button appears in **Solid → Create** and **Mesh → Modify**.

No dependencies. It runs on Fusion's bundled Python, stdlib only.

## How the body is built

`TemporaryBRepManager.createCylinderOrCone`, added through a `BaseFeature`. That
works identically in a parametric and a direct design.

It goes into the **active** component (the root unless another is activated), not
the component of the selection: a body there would follow that component's
occurrence about, and the cylinder is meant to stay where the axis was when it
was made. The world end points are converted into the active component's space
first, and the body keeps no link to the entity it was read off. In a parametric
design a component dragged but not yet captured snaps back as soon as a feature
is added, so the uncaptured positions are recorded first and put back after the
build; Capture Position stays the user's choice. A sketch-and-extrude would
be parametrically editable, but positioning it needs a construction plane placed
by an arbitrary `Plane`, and `ConstructionPlaneInput.setByPlane` is documented as
direct-modelling only — so it would work in exactly the designs where it matters
least.

## Repository layout

```
AxisCylinder.py   add-in shell: lifecycle, toolbar, events, dev bridge
ac_core.py        all the working code; re-imported on every command
ac_fit.py         the plane and cylinder fits; stdlib, no adsk
install.ps1       push into Fusion's AddIns folder
resources/        toolbar icons
tools/            dev-bridge client, icon generator
tests/            offline tests, no Fusion required
```

`ac_core.py` and `ac_fit.py` **hot-reload** — re-imported on every command
(`ac_core` reloads `ac_fit` itself; the shell only reloads `ac_core`), so pushing
them takes effect on the next click; only `AxisCylinder.py` needs a
Stop/Run. Because of that reload, nothing may keep state in a module global
between events.

## Tests

```
py -3.10 tests/test_geometry.py
```

`tests/stub` fakes `adsk`, so it runs without Fusion. It covers the plane fit
against planes whose answer is known by hand, the cylinder fit through a
tessellated tube and a 40 degree strip, and the cylinder placement maths (length,
symmetric, flip, skew axes).

What it deliberately does **not** cover is reading an origin or a direction off a
real selection: those are Fusion object types and the stub answers yes to every
`cast`, so a test against it would prove nothing. Those go through the dev bridge
in a live Fusion. `tools/livetest.py` runs the add-in's own self-test — all four
direction modes through the real dialog logic, against a box, a cylinder and a
sphere whose answers are known in advance, and the same picks inside a rotated,
moved and nested component, including an uncaptured move. It opens a **new** document and closes
it unsaved; the active document is never touched.

```
py -3.10 tools/livetest.py
py -3.10 tools/ac.py ping
py -3.10 tools/ac.py fit  '{"body": "Body1", "face": 0}'
py -3.10 tools/ac.py make '{"body": "Body1", "face": 0, "diameter_mm": 4, "length_mm": 20}'
```

Off by default — create a `devbridge.on` file next to the add-in to enable it.
Nothing in normal operation depends on it.

## Licence

MIT — see [LICENSE](LICENSE).
