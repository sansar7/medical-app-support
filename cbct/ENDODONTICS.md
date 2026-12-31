# Endo Workspace

Endo adds a tooth-region source review workflow on Mac, iPhone, and iPad. It uses
the STSR26 Dataset513 PulpSegPretrain checkpoint requested for this workspace.
The checkpoint predicts whole-tooth and pulp regions independently. TIPs is not
part of this implementation. This reference covers the October 26 workflow,
including canal-point editing, grouped Undo/Redo, canal-distance readouts and
bounded STL serialization; [STATUS.md](../STATUS.md) records exact verification
and delivery evidence. The interface and guide text are English only.

## Workflow

1. Open the original DICOM study and choose **Endo** (Command-5 on Mac).
2. Align the crosshairs on the tooth, set the target, and enter a tooth identifier.
   Adjust the region to include the tooth. The target is manually localized;
   the app does not assign or verify a tooth number. The region is a cube of
   18 to 36 mm with at most 16 million voxels. On a scan too fine for a cube
   of the chosen size (below about 0.096 mm at the default 24 mm), the region
   keeps its length along the scan axis nearest superior-inferior and narrows
   across it, to 15 mm at the least: 18 mm across by 24 mm long at 0.08 mm,
   where it used to shrink to a 20 mm cube, shorter than many teeth. The
   Target tab then states both sizes. A tooth lying across that axis has less
   room than in the cube; choosing a size whose cube fits gives the cube
   again. (Since December 30, 2026; checked by tests only, since no example
   scan is finer than 0.11 mm.)
3. Run **Segment Tooth & Pulp**. The bundled Core ML model runs locally.
4. Compare the colored masks with axial, coronal and sagittal slices of the
   current unenhanced study grid. Optional Super Resolution and Metal Artifact Reduction apply while
   navigating; **Show Original** compares the same current-grid slice without enhancement.
   Painting, erasing, or placing canal points displays **Original · editing**
   and uses one unenhanced current-grid slice. Paint or erase masks as needed; undo and restoration of the original
   prediction are available. The 3D view shows tooth and pulp independently.
5. Record manual canal paths, a reference landmark, and review notes. A path's
   length is the sum of straight segments between the placed 3D points in
   millimetres. It is not an established working length. With the Trace tool,
   pressing a point on a slice selects it, dragging moves it (the path changes
   when the drag ends), tapping between two points on the same slice inserts a
   point there, and tapping elsewhere adds one at the end. The inspector steps
   through the points, inserts after the selected point at the crosshair,
   deletes the selected point (also the Delete key on Mac) and removes the
   last point. The 3D view marks the selected point.
   In the December 28 source, a hollow diamond marks where a segment crosses
   the current slice when neither endpoint is visible. A dot marks an actual
   trace point. Diamonds are display aids only. They leave the saved points,
   point count, length and curvature unchanged.
6. Review the current result and export separate tooth and pulp STL objects
   with a JSON record of geometry, model provenance, edits, traces, and notes.
7. Use **Save State** or **Save State Copy** to retain the workspace. Reopening
   requires the matching original scan. Export approval is never restored.

Before volume reorientation, the current grid is the acquisition grid. After
reorientation, every workspace, including Endo, uses the resampled derived grid.
**Show Original** and **Original · editing** mean unenhanced pixels of that
current grid; they do not restore acquired slices. Use **Reset to Source** in
Volume Orientation if you want to return to the acquisition grid. Reset follows
the same confirmation and work-replacement rules as reorientation.

Replacing a target or region with existing masks or traces requires explicit
confirmation. Mask edits and changes to recorded information invalidate export
review. Closing or replacing a study cancels pending work.

Undo and Redo are one grouped history for the workspace: a brush stroke, a
placed, inserted, moved, deleted or removed trace point, a new or deleted
trace, and a change to a trace's name or landmark (typing into one field is
one step) are undone in the order they were made. A new prediction or Restore
Prediction drops the mask steps and keeps the trace steps; replacing the
target drops both.

**Distance to the nerve canal.** Open Surface Export → Labels, select IAN,
then open Canal tools to trace an inferior alveolar canal. Once the canal is
traced and the tooth is segmented, the Target tab's Nerve
Canal Distance shows, for each traced canal, the closest distance from the
tooth mask boundary to that canal's radius envelope
(`CanalCenterline.clearance(from:)`), in the volume's millimetre frame. The
boundary is every tooth voxel (tooth or pulp label) with a six-neighbour
outside the mask or on a face of the region, and the distance is measured
from those voxels' faces: the centreline point nearest a voxel's centre is
clamped into the voxel's cube and the clearance is evaluated there. The search
bounds each voxel by its centre's distance to boxes around 4 mm runs of the
centreline less half the voxel diagonal, so it gives the same minimum as an
exhaustive search in a fraction of the time. When the region cuts off the
tooth on the canal's side, the readout adds a caveat to enlarge the region.
When the boundary touches or enters the envelope the readout says "0.0 mm
(within the canal envelope)". The measurement runs off the main actor, is
superseded by an edit of the tooth mask or a canal change, and is recorded nowhere: it is not part of the saved state, the
review or the export. Show Where moves the three slices to the tooth point and
marks both points on the slice overlays, with the measured segment projected
onto each plane, until the slices move again. It is a geometric distance
between two reviewed geometries, not a validated safe distance, and nothing
in the workspace judges it.

Paint and erase sweep the selected physical-radius brush between accepted
pointer samples on the same current-grid slice. Unequal column, row and slice
spacing is respected, the stroke is clipped to the target region, and one
stroke produces one undo step. Erasing pulp returns those voxels to tooth;
erasing tooth preserves pulp. Samples from different source
planes or slices are never connected.

A change to the source, slice, target region, tool or brush settings before
release discards the pending gesture, even if the controls are later returned
to their original values. A gesture exceeding the point limit is also
discarded as a whole; release and start a shorter stroke. No retained prefix
is joined to the final release point after intermediate samples were dropped.

Wide windows show the inspector beside all four views. On iPhone and narrow
windows, use the **Axial / Coronal / Sagittal / 3D** picker for the full-width
view and **Controls** for target, trace, and review settings. The compact Controls
sheet keeps segmentation progress and Cancel above the inspector while work
runs. On iPhone and iPad,
backgrounding requests cancellation of pending inference and postprocessing;
returning to the same study starts it again from the beginning after the
cancelled work has drained.
Explicit cancellation and changing studies discard that pending restart.

Mask overlays rasterize off the UI actor and retain only the target region's
pixels, positioned on the current-grid slice without changing its geometry or
colors. Hidden slice panes cancel and release their overlays; source, slice,
mask revision and visibility checks reject obsolete results. Brush commits
and undo update tooth, pulp and edit counts from the changed indices rather
than recounting the entire region. An edit rebuilds only the surface whose
membership it changed; painting or erasing pulp inside the tooth keeps the
tooth surface. Component floods, contact splitting, pulp
closing and source-grid mapping observe cancellation in addition to the
prediction and minimum-cut boundaries. Current synthetic verification and
performance limits are recorded in [STATUS.md](../STATUS.md).

## Model and Geometry

- Upstream: [STSR26](https://github.com/longls1810/STSR26-nnUNet-for-Teeth-and-Pulp-Segmentation),
  commit `f2af8d41cb1d1760ce9009befa0117f2ed4706b0`.
- Checkpoint SHA-256: `13180dc59f3e28cd0fabe8b07947abf5052a9f6d8cac327a8802adf986a8d094`.
- Single-tooth stage: `Dataset513_PulpSegPretrain`, `3d_fullres`, `fold_all`,
  `checkpoint_best.pth`; 0.3 mm model sampling, YZX patch shape 56 x 88 x 48.
- User localization replaces the upstream jaw and numbered-tooth cascade.
  This is an adaptation of the single-tooth stage, not the complete 64-class
  pipeline. The target point decides which tooth is kept, so center it on the
  tooth.
- Native preprocessing adds 2 mm context where scan coverage allows and
  resamples in canonical LPS coordinates. Each model crop is z-scored on its
  own (the checkpoint's `ZScoreNormalization`), and overlapping tiles are
  blended with nnU-Net's Gaussian weights. Each tile is predicted once; there
  is no test-time mirroring, matching the upstream script's `--disable_tta`.
- **Target tooth (since October 15, 2026).** The released stage was trained on
  crops of one tooth: its bounding box plus 2 mm, which is about
  14 × 16 × 25 mm (left–right × anterior–posterior × superior–inferior). Given a 24 mm or larger region, it also segments
  neighbouring teeth, and sometimes bone or soft tissue, as "tooth". The app
  therefore runs it in passes:
  1. A tooth-sized crop centred on the target (up to 20 × 20 × 28 mm, long
     axis superior–inferior, inside the region) is predicted, and the piece
     at the target (or within 3 mm of it) is chosen. Starting from this crop
     rather than the whole region keeps a large region from pulling in bone
     and neighbouring teeth.
  2. That piece's bounding box plus 2 mm is cropped, normalized on its own and
     predicted again, like the upstream crop. The piece at the target is kept.
     **A crop that labels nothing at the target is predicted once more,
     centred on the target** (since December 30, 2026; step 1's crop too).
     The model labels the tooth its crop frames. A crop that holds two narrow
     teeth, lower incisors above all, can label only the other one, and the
     piece nearest the target was then the neighbouring tooth. The second
     prediction is 12 mm wide (left–right and anterior–posterior) around the
     target, with the first crop's own height. When it labels the target with
     a tooth-sized piece (25 mm³), that piece is the tooth, whatever was held
     before. When it does not, a tooth that already holds the target is kept
     rather than exchanged for a piece of another tooth (a piece that holds
     at least 80% of it is the same tooth and replaces it), and otherwise
     the piece within 3 mm is taken as before. A crop that labels a
     tooth-sized piece within 1 mm of the target is not predicted again: the
     target is on that tooth's edge or in a small gap in it, and a 12 mm
     crop would cut a molar. No crop is predicted
     twice. On public scans with reference masks the result was mostly a neighbouring tooth for 24 of 509 teeth before this and for 3 after; 22 of the 24 were lower incisors, nearly one lower incisor in four
     ([benchmark](history/SEGMENTATION_BENCHMARK_2026-12-30.md)).
  3. Step 2 repeats until the crop stops changing (up to six crops; most
     teeth settle after one or two). This separates a neighbour that the first
     pass merged and regrows a root an earlier crop cut. Once already in
     tight-crop refinement (`passIndex >= 1`), an isolated single tooth (`<=
     500 mm³`) that underwent no split and kept its horizontal width refuses a
     pass that merely loses `3...14` slices of height and `10–32%` of volume.
  4. After every pass, teeth joined at a contact are separated by eroding the
     piece up to 1.8 mm until it falls apart into tooth-sized parts (at least
     25 mm³); if no classical split occurs across all erosions, narrower eroded
     cores (`>= 3.1 mm³`) whose regrown parts both reach `75 mm³`, overlap by
     at least `55%` in height and stand at least `3 mm` (`> 1.2 × |Δz|`) apart
     laterally across the arch also separate crowded incisors and premolars.
     Each voxel then goes back to the part it reaches first, and the part at
     the target is kept. A single tooth whose thin roots erode first stays
     whole.
  5. An opposing or adjacent crown joined over too broad an area for erosion is
     separated by a minimum cut when the piece holds a second pulp chamber (a
     predicted pulp piece of at least 2 mm³ besides the target's, excluding
     dark beam-hardening voids encased in hyperdense metal crowns). Cutting
     through a voxel costs more the brighter it is, from the target pulp's
     level (or the 2nd-percentile dark border on strictly occlusal bites over
     obturated root-canal fillings) up to the tooth's median, so the cut
     follows the darker seam where the crowns meet. The far side is removed
     when it meets the standard occlusal seam rule (`mean <= 0.5`, `>= 25 mm³`,
     `>= 3 mm` occlusal offset), the clenched-molar enamel-on-enamel rule
     (`mean <= 0.78`, opposing chamber `>= 10.8 mm³`, `>= 7.2 mm` directly
     occlusal with `offset >= 2.5 × lateral`, removed share `22–72%`), or—with
     a coronal spine pinned above the target chamber—a dark interproximal
     lateral seam between two natural pulps at least `5.85 mm` apart in a
     multi-tooth block (`>= 648 mm³`, `mean <= 0.22`, keeping `>= 65%` of the
     target's coronal column). A cut that would drop the target is refused, and
     a part removed by an accepted seam cut stays removed in later passes. A
     multi-rooted tooth stays whole. *(Since October 15, 2026; expanded
     December 30, 2026 — [refinement](history/SEGMENTATION_REFINEMENT_2026-12-30.md).)*
  6. Pulp is kept only inside the kept tooth and closed once with a
     six-connected closing, as upstream `06_postprocess_pulp_connectivity.py`
     does.
  7. Everything else a pass predicted is removed, and the review warning
     reports its volume. Since December 30, 2026 that volume includes pieces
     that only a later pass predicted; before, only the first pass counted.
     When no tooth lies near the target, the result is empty and the review
     asks you to center the target on the tooth.
- **Source resolution.** The blended logits are linearly resampled to the
  scan's own voxels and then thresholded, as nnU-Net exports a prediction.
  Boundaries therefore fall between model voxels instead of on the 0.3 mm grid
  faces. The interpolation stays within one model voxel of the kept tooth and
  pulp, and the 26-connected source piece overlapping the model-grid tooth most
  (plus any diagonally stepping apical root tip carrying resolved pulp, with a
  1-voxel tooth coat around promoted whole-cell pulp inside `toothNear`) is
  kept. Where a neighbour or opposing crown was cut away in the final pass, the
  boundary stays at the cut instead of reaching back into the removed side, and
  if a 12 mm target-centred retry crop was the final box and clipped tooth or
  pulp on an internal X/Y face inside the ROI, the boundary-touch warning fires
  as well. This does not add anatomical detail the model did not predict.
- **Thin pulp is kept through the resampling (since December 30, 2026).**
  Interpolating the logits loses a thin canal. One model voxel of weak pulp
  between strongly negative neighbours resamples to a thread narrower than a
  source voxel, and where the canal steps diagonally on the model grid it
  resamples to nothing; the pieces left over were then small enough to be
  returned to tooth as specks. Now thin pulp the model *resolved* is kept. A
  model-grid pulp piece of at least four voxels (0.1 mm³), counted with
  diagonal neighbours, is resolved. Where it is one model voxel thick (along
  a grid axis neither neighbour is pulp: a narrow canal or an isthmus), a
  voxel left with less than a quarter of its own source voxels as pulp is
  kept whole. And a resolved piece is kept in one piece: a model voxel whose
  source voxels fell into two pieces, two neighbouring model voxels whose
  source voxels share no piece, and a model voxel left with none that lies
  between two pieces are kept whole, and the check repeats. A chamber's wall
  keeps its interpolated position, and pulp never extends beyond the
  interpolated mask and the model's own voxels together. Limits: where a scan
  axis is coarser than 0.3 mm, or the scan is oblique, neighbouring model
  voxels need not have touching source voxels, so a piece can still come
  apart; and the step that keeps only the tooth piece at the target can
  still drop the end of a root that resampled into a separate tooth piece,
  with its pulp. Specks are now pieces under 0.1 mm³ that hold no resolved
  model voxel; they return to tooth and the review reports how many.
  Far fewer of the model's own pulp voxels are lost in the mapping, and the
  pulp reaches slightly nearer the root's end ([record](history/SEGMENTATION_FIXES_2026-12-30.md)).
  This is about keeping the model's prediction. It does not show that the
  prediction is right.
- **Review notes (since December 30, 2026).** Besides the volume removed
  outside the target tooth, the review lists the number of pulp specks
  returned to tooth, and says when the predicted pulp is in two or more
  separate pieces (diagonal neighbours count as joined), so the slices
  between them can be checked. It is a prompt to look,
  not a finding: a calcified stretch, a missed canal and a wrong prediction
  all look the same here. The note is fixed when the prediction is made and
  does not follow later edits.
- Every editing pane uses one unenhanced current-grid slice, independent of MPR slab
  thickness or image-enhancement previews. Navigation previews use a separate
  display layer; segmentation, mask edits, traces, 3D surfaces, and exports retain
  source geometry and source-based masks. Original DICOM pixels are unchanged.
- Mesh coordinates are millimetres in the DICOM patient LPS frame. Native mask
  sampling, crop boundaries, and source geometry remain part of the export.
  STL serialization transforms vertices into that frame in its bounded facet
  buffer and derives each face normal there, avoiding a second full copy of
  the mesh's vertex and shading-normal buffers.
- Tooth and pulp surfaces follow the Surface Export **Surface** setting, and the
  3D pane and the export always use the same one. **Smooth** (the default)
  smooths and simplifies each surface, puts back local shrinkage and caps each
  piece's volume change at 10%. Vertices move at most 0.25 mm from the
  unsmoothed extracted surface, plus at most about 0.03 mm from
  simplification; because that extracted surface already cuts voxel corners,
  the result can lie about 0.3 mm (0.15 mm voxels) to 0.4 mm (0.4 mm voxels)
  from the voxel-mask boundary. Since October 15, 2026, the smoothed surface
  is then moved onto the CT's own edge before simplification, as the jaw
  surfaces are: up to 0.35 mm along the surface normal, wherever the image
  shows one clear edge (for the pulp, the dentin wall around it). Where it
  does not (a narrow canal, a thin wall, another structure just beyond,
  enamel or metal much brighter than the rest), the surface holds still.
  Voxels you painted or erased vote to stay, so the move fades out near them,
  but beside a narrow edit (one or two brush slices) a vertex can still take
  up to about half of its neighbours' move. Where it
  follows the CT edge it can therefore lie up to about 0.75 mm from the
  voxel-mask boundary. No piece is removed or bridged; the tooth's enclosed
  voids are filled (they have no surface), and the masks are unchanged.
  **Exact voxels** keeps the unsmoothed source-grid surface. Changing the
  setting clears the Endo surfaces and the Endo review; the surfaces are rebuilt
  at once in Endo, or when Endo is next opened.
  Long enclosed-void traversals check cancellation within the flood, so closing,
  replacement and cancellation can stop that stage before it finishes.
  `endodontic-summary.json` (schema 6) records the style and each surface's
  settings, triangle counts and CT-edge refinement (`edgeRefinement`: vertices
  moved and their mean move); its `model` block keeps the model provenance
  and warnings, and each canal's `source` (manual, proposed or edited
  proposal) and `curvature`. The Endo saved state is schema 3. Endo saved states from
  earlier versions (including schema 2, which recorded mirrored inference) are
  rejected as invalid instead of being migrated.
- Numerical conversion checks compare Core ML against the original PyTorch
  checkpoint. They do not measure anatomical accuracy.

The reproducible converter is `Tools/Endodontics/convert_stsr26.py`. Python is
development tooling only. The app uses its bundled model without a Python
install, server, account, or network access.

## Interpretation and Privacy

No expert reference masks were supplied for the example studies. Predicted
chambers, fine branches, and apical or accessory canals can be incomplete or
incorrect. Metal, motion, scan resolution, and cropping affect the result.
Disconnected pieces are not a canal count, and a missing prediction does not
establish absence of a canal. A smaller output voxel pitch cannot create
anatomical information absent from the source.

Predictions outside the target tooth, including pulp outside it, are removed
and their volume is reported for review. Pulp or tooth touching the region
boundary is flagged because the region can truncate the tooth and exported crop
surfaces can be artificially closed; enlarge the region and run again. Apart
from the upstream one-voxel pulp closing, no bridging or invented canal
completion is performed.

Saved states and reviews contain Endo masks and user-authored text as well as
sensitive anatomical geometry. Text can identify a person. Endo exports do not
automatically copy DICOM demographics, but they are not anonymized records.
The workspace is experimental and has not been validated for diagnosis, access
preparation, or treatment decisions. Upstream's MIT license is preserved;
its README also describes research and academic use.

## Verification

The public verification record is limited to synthetic engineering checks and implementation limits. Regression tests exercise target-region geometry, editing and undo behavior, cancellation, surface preparation and export. The current Endo STL serializer uses bounded output buffers; synthetic triangle fixtures verified byte parity and source-buffer preservation. These checks establish software behavior for those fixtures, not anatomical accuracy, clinical performance, or equivalence to another viewer.

The tooth/pulp model and CT-edge refinement require independent evaluation on appropriately authorized data with expert reference annotations. No reference-based diagnostic accuracy or treatment-planning validity is established. Physical-device memory, thermal behavior and learned-inference performance remain separate checks. Private study-derived evaluation details are excluded from public support documentation. [STATUS.md](../STATUS.md) records dated engineering runs and their scope.

**October 14 audit.**

The October 14 audit added synthetic regressions for continuous paint/erase,
anisotropic brush radius, ROI clipping, plane changes, grouped undo and
cancellation during enclosed-void filling. The complete Mac suite passed
1,022 tests with 21 optional-input skips; the iPhone iOS 18.6 Simulator suite
passed 1,018 with 14 skips; targeted iPad simulator checks passed 148 with no
skips. All had zero failures. These checks do not establish the feel of the
final brush gesture on a physical device or clinical accuracy. No private study
was opened or enabled for this audit.

The app repository's `STATUS.md` and `docs/AUDIT_COVERAGE.tsv` record the exact
candidate, verification boundaries and per-file review. Its dated October 9
Endo validation record preserves earlier native tests, example-scan checks,
visual inspection and limitations; those private-study results were not rerun
by the October 14 audit.

## Canal path proposals and curvature (December 23, 2026)

- **Propose Canal Paths** (Trace tab) runs `EndodonticCanalProposer` on the
  current pulp mask. For the largest 26-connected pulp piece it uses the
  distance-to-boundary field, a chamber seed at the largest inscribed sphere,
  and centre-seeking paths to the farthest tips. A first path needs 3 mm; each
  further one needs at least 3 mm and 25% of the longest path outside pulp
  already claimed. A tip counts only within about 70° of the apical direction,
  so pulp horns and the far corners of a wide chamber are left out. Up to 6
  paths, each simplified to at most 24 points no more than 3 mm apart.
- Two canals that join before the apex are both followed to the shared tip.
  Two or more canals each start where they leave the chamber. Enclosed holes
  up to 0.1 mm³ in the mask are ignored.
- A single path must be clearly longer than the pulp around it is wide: it
  runs at least 3 mm, 2.4 × the largest inscribed radius and 1.25 × the local
  width past the widest part, or its whole length is at least 1.75 × the
  pulp's width at a quarter, half and three quarters of the way. A chamber
  that the region cut off above its canals therefore gives "No canal path
  could be proposed" instead of a line across the chamber, while a wide pulp
  with an open apex is still followed. A single canal starts at a coronal end
  only when the pulp rises to it, not at the side of a flat chamber. Known
  limits: a ragged, slab-shaped chamber can still give a path, a canal under
  about 3 mm below a chamber is refused, and a calcified gap ends a path.
- The paths are added beside existing traces in one undo step as ordinary
  `EndodonticCanal`s with `origin` `.automatic`, which becomes
  `.editedProposal` when a point changes. Paths already in the list are not
  added twice. Later mask edits do not move them.
  A pulp edit while a proposal runs discards it. A pulp mask over 2 million
  voxels is refused. Pieces are never joined, so a gap in the predicted pulp
  ends a path there.
- Pulp pieces separate from the largest one are searched the same way, the
  largest first, after the largest piece's own paths and within the same limit
  of 6. A separate piece takes the largest piece's apical direction or, when
  that piece gave no path (a compact chamber), the direction from the
  chamber's widest point to the separate piece's centroid. Its path must also
  run within about 70° of that direction from end to end, so a sideways
  fragment is left out. Such a trace is named, for example, "Canal 3 (separate
  pulp piece)" and keeps the origin `.automatic`; the notice says that the gap
  was not traced. Pulp in pieces that gave no path is reported by volume.
  Known limits: beside a compact chamber the direction comes from the piece's
  position alone, so a long fragment beside or above the chamber can give a
  path; and when the largest piece gives a path that is not a canal (one
  across a box-shaped chamber, for example), its direction is reused, so
  real detached roots can be left out and counted as not followed.
- `EndodonticCanalCurvature` reports, per trace, the bend between its first
  and last parts (least-squares directions of the first and last 4 mm, or a
  third of a shorter path) and the tightest radius of curvature (a
  least-squares fit over a sliding 5 mm window) with its position along the
  path. A radius above 40 mm, or a path that bends under 10° and stays within
  0.3 mm of one line, reads "straight". There is no readout below 3 points or
  4 mm. The windows make the readout steady on voxel steps and on hand-placed
  points, and they understate short features: on synthetic paths a 2 mm
  apical hook of 4 mm radius read 12.6 mm, and an 80° arc of 5 to 8 mm
  radius read a bend of about 53° (48 to 50° before the December 28, 2026
  correction of the end-window fit). These are geometric readouts of the traced path, never a
  working length, a curvature class or a recommendation.
- Before each path is simplified, its points are moved to the centroid of
  their pulp cross-section (at most one voxel, kept inside the pulp) and
  smoothed, so a straight root gives collinear points.
- Checked on synthetic masks only; no real scan or model-predicted mask has
  been used to validate the proposals.
