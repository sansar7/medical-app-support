# Dental CBCT Studio support

Updated December 31, 2026 for version **2.6**. An App Store update reaches each device after Apple approves it, and iPhone, iPad and Mac can be approved on different days. Check your installed version at the top of **Privacy & Licenses** or **Quick Start & Help**; the additions of versions 2.3 to 2.6 are listed below.

New in version 2.6:

- **Terms of Use:** the first time you open the app it asks you to agree to the [Terms of Use](TERMS_OF_USE.md). A scan you open from Files, Mail or the Finder before that waits and opens once you agree. The terms stay available in **Privacy & Licenses** and online. The app is for education, demonstration and software evaluation, and it is not a medical device.
- **Names:** in Implants, **Safety Margin** is now **Display Offset**, and planned implants are now called placed implants. In reports, the clinic header is now the **Report header**; the lines you saved are kept.
- **Removing header identifiers:** the De-identified DICOM export is now **DICOM Without Header IDs**. It writes the same image data. The new name and warning say what stays in it: the shape of the face, the teeth and any burned-in text.
- **Exported files:** STL, USDZ and CSV files now carry a notice that they are not validated and not for clinical use. The CSV has a new last column, and the implant positions file is named `implant-layout.json`.
- **Surface Export:** the inside of the lower jaw is filled where the automatic result left gaps; paint **Lower jaw** over a filled area to confirm it as bone. A newly opened region also uses the image around it, so upper and lower teeth are told apart more reliably, and nerve canals on a scan of one side are assigned to the correct side more often. Results of a new segmentation can differ from 2.5, so review them again.
- **Endo:** thin canals and root tips are kept, and a tooth is separated from its neighbors more reliably. **Propose Canal Paths** also covers separate pieces of pulp and names them in the list.
- **Implants:** bone wall readouts continue across filled marrow and say how much of the distance is low-density, so they can read larger than in 2.5.
- **Saved views and reports:** a new saved view keeps its slab settings and, in Slice & Panorama, its arch. The key image in the report uses them even after you redraw the arch. At the first and last slices, slab captions count the slices actually used.
- **Recovery copy:** when a folder's saved state and the recovery copy could both be the newer work, the app asks. **Cancel** keeps both.
- **Layout:** in small windows Viewer Controls start hidden to leave room for the image; choose the Viewer Controls button to show them. Sideways screens and the largest text sizes have more room too.

New in version 2.5:

- **Workspaces:** on narrow screens, choose the workspace name in the toolbar to switch. Choose the **Viewer Controls** heading to jump directly to a section.
- **Choosing a CT region:** the top picker controls the preview plane, and **Region bounds** controls the axis for **Start** and **End**. Keep some anatomy above the upper jaw: in a region cut close to the teeth, automatic segmentation can label part of the upper teeth as lower teeth. If you see this, reopen the study with **Import Full CT** or a taller region and check again.
- **Measurements:** tools show their names below their icons or in a menu. **W/L** means Window/Level. With measurements on several cuts, use the double chevron beside Annotations to fold or expand all groups.
- **Report:** select the saved views to print by their thumbnails. The arrows change the order for this PDF only. **Export CSV…** still includes the measurement table even with the PDF’s Measurement table switch off.
- **Endo:** dots mark trace points and hollow diamonds show crossings between points. Only the dots are editable handles. The bend angle now follows the end of the path more closely, so it can read up to 9° larger than in 2.4; the length and the tightest radius are unchanged.
- **3D Segments:** see-through jaws show the teeth and nerve canals inside them in the right order.
- **Save State:** if the study folder already holds a saved state that this session did not open, the app keeps it as an “(earlier copy)” beside the new one.
- **Implants:** bone readouts no longer read 0.0 mm when the implant lies in low-density bone. They can still stop at a thin strut inside the bone, so check the wall on the section. Air and tooth distances say when the scan ends first.

When the app restores a saved state from a ZIP, it can compare the saved file’s date with a recovery copy. If it cannot tell which is newer, the prompt warns you. Restore replaces the work on screen. Discard removes the recovery copy. Neither changes the ZIP.

The current source adds saved views, configurable PDF reports and CSV measurements; unsaved-work prompts and measurement Undo/Redo; arrows and text; Window/Level presets and 3D clipping; editable Endo canal points; model-uncertainty overlays and custom regions; JPEG Lossless import, a series picker and a DICOM copy with header identifiers removed; reviewed USDZ export; Universal/FDI numbers; optional recovery copies; and volume reorientation. The workflows below explain their controls and limits. The app is **not validated for diagnostic use**.

The October 26 fixes preserve existing work when reorientation fails or is cancelled, prevent stale recovery/save work from replacing newer edits, improve cancellation and memory use during import and export, and keep compact report and Endo controls usable. Synthetic and simulator checks are engineering evidence; they do not establish clinical accuracy or physical-device performance.

The November 3 changes redesign Media Export around **Image** and **Video**, write Surface Export STL files in DICOM patient millimetres, and correct 2D slice measurements, which could read slightly short (by up to one voxel across the full image) with overlays up to half a voxel off. They also fix recovery-copy, DICOM import, Implants and iPhone/iPad layout problems found in two review passes.

The November 10–17 changes add moving, zooming and a chosen center of rotation to the Media Export 3D views, with **Ease in and out** and **Frame Crop Box**; keyboard commands that step the arch scout and the cross-section; **Copy Value** for a measurement and **Copy Readouts** in Implants; a brush outline in Labels and Endo; and a Save State, Discard or Cancel prompt when the Mac window is closed with unsaved work. They also fix problems found in four review passes, among them studies refused because their slice positions were written to two decimals, segmentation input at the outermost plane of some scan sizes, a cancelled segmentation that restarted when the Surface Export panel changed, and iPhone and iPad layout problems, and they shorten surface building, label overlays and region import.

The December 21 fixes, in version 2.3:

- **Saving:** a canal point placed beyond the edge of the scan no longer stops later saves, and a study saved before segmentation finished gets its arches back when it is reopened. A study holds up to 2,048 measurements, arrows and labels, the most a saved file can store.
- **Exports:** the DICOM copy without identifiers and Enhanced CT can be saved to external drives and accept the same slightly rounded slice directions as import. USDZ surfaces open in the colors the app shows.
- **Implants:** distances are measured to the closest point of the implant's surface, so they can read slightly closer than in 2.2. Two canals on one side have separate readouts.
- **iPhone and iPad:** Endo and Implants leave more room for the image, and taps near the zoom buttons register while marking an arch.
- **Mac:** Return or a click in an image ends text editing, so **⌘Z** undoes the last step in the workspace.

New in version 2.4:

- **Rotated MPR planes:** with **Navigate** active and crosshairs shown, each crosshair line carries a small ring on both sides of the center. Dragging a ring turns the other two planes about the pane you drag in, so a root, an impacted tooth or a condyle can be lined up without resampling the study. The header shows **Oblique** with the tilt, and **Reset Plane Rotation** (also in the Mac View menu) returns to the acquired slices. While planes are rotated, slabs, enhancement previews, segment labels, nerve canal overlays, placed implant outlines and measurements placed on acquired slices are not drawn, except that a pane whose own plane was not turned still shows its acquired slice with that slice's measurements; reports and Media Export slice views keep showing the acquired slices.
- **Path:** a measuring tool whose points may lie on different slices. Tap points on any MPR slice, scrolling between them; **Undo Point** removes the last one and **Finish**, Return on the Mac, or a second tap on the last point completes it. Two points give a cross-slice distance, more give a length along the path. It is the sum of straight segments between the points placed, not a clinical working length.
- **.zip studies:** **Open CBCT Study**, drag and drop and Open With accept a `.zip` archive of a DICOM series. The app extracts it into a private temporary folder that it removes when the study is closed or replaced, and never changes the archive. **Save State** then asks where to save; reopen the same `.zip` and open that state file to restore it. Password-protected, split and Deflate64 archives must be extracted first.
- **Endo canal path proposals and curvature:** **Propose Canal Paths** derives up to six centerline paths from the current pulp mask as editable traces, marked **Automatic** until a point is changed. Each trace shows a bend angle and its tightest radius of curvature. These are geometric readouts of the traced path, not a working length, a curvature class or a recommendation, and every proposal needs checking against the source slices.
- **3D Segments in Media Export:** the colored segment surfaces chosen in Surface Export can be exported as an image or video, with a **Jaw opacity** slider. **Placed implants** adds implant bodies and schematic crowns; each frame then carries a fixed experimental-visualization notice, and licensed stock crowns are never drawn into an export.
- **Label maps:** **Export Label Map…** in Surface Export and Endo writes the reviewed masks as one voxel label map (NRRD `.seg.nrrd` or NIfTI `.nii.gz`) with a JSON label table, positioned in DICOM patient coordinates for 3D Slicer and similar tools. It holds no patient demographics but is as sensitive as a surface export.

Version 2.4 also fixes problems found in a review of every feature:

- **Surface Export:** **Fill Between Slices** keeps the shape painted on the slices instead of filling a thin core. **Next Uncertain Region** always stops inside the region.
- **Implants:** a section at the last slice of the scan is drawn, and an implant or crown stays visible while its size changes. Where surfaces overlap, the distance can read up to about 0.1 mm deeper than in 2.3.
- **Saved views and reports:** a recalled view also restores panes that were not zoomed, and the measurements CSV opens in Excel with its symbols intact.
- **iPhone and iPad:** the prompt of a measurement tool leaves the image visible on a sideways iPhone, unavailable buttons look unavailable, and **Save to Files** and **Share** show as soon as a video export finishes.
- **Speed:** scrolling through slices with Viewer Controls open is lighter, and dental segmentation is shorter.

## Endo

The Endo workspace uses bundled STSR26 inference on the device, with no separate
runtime or server. Center the target on one tooth, select its region and review
the tooth and pulp masks against all three slice planes of the current study grid. Endo keeps
only the tooth at the target: neighbouring teeth and other predicted pieces are
removed, and the review lists the removed volume. If the tooth touches the
region boundary, enlarge the region and run again. Optional enhancement appears only while
navigating; painting, erasing, and placing canal points use one unenhanced
current-grid slice with an **Original · editing** label. Use **Show Original** for
immediate comparison with the unenhanced current-grid image while navigating.
After reorientation, that grid is resampled; **Show Original** does not return
to the acquisition. **Reset to Source** in Volume Orientation restores the
acquisition grid. Manual trace length is not a clinical
working length. Tooth and pulp surfaces follow the Surface Export **Surface**
setting. Save State retains masks, traces, and notes; restored surfaces
require review before export. Notes may identify a person. See the
[Endo workflow](docs/ENDODONTICS.md).

In Endo, Up and Down Arrow step the active slice view; with the Trace tool,
Option+arrow moves the selected point one voxel, and a run of moves undoes as
one step. **Endo ▸ Target** warns, without blocking, when no tooth identifier
is entered or the target is not on a segmented tooth.

For **Nerve Canal Distance**, open **Surface Export → Labels**, select **IAN**,
then open **Canal tools** to trace an inferior alveolar canal. Once the tooth is
segmented, Endo shows its closest geometric distance to the traced canal's
radius envelope. The crosshair button shows where it was measured; this is
not a validated safe distance.

Painting and erasing connect the points of a drag with the selected physical
brush radius, including on scans with unequal voxel spacing. One stroke has
one undo step and stays inside the selected region. Changing the slice,
region, source or brush settings before release discards the pending stroke.
Very long gestures can also be rejected; release and start a shorter stroke.
In Labels and Endo, **Paint** and **Erase** show the brush's size as an outline
under the pointer or finger.

Mask overlays update in the background for the selected tooth region; hidden
slice panes release their overlays. Cancellation also reaches component
cleanup, contact splitting, pulp closing and source-grid mapping. An active
calculation still needs to finish or reach a cancellation check before its
memory can be released.

## Contact

Contact Chris Gupta at **sansargupta10@gmail.com**. The app is published independently and is not a service of any dental practice; messages about a person's care are not answered. Choose **Report a Bug or Request a Feature** in Viewer Controls (Settings), Review & Help, Privacy & Licenses, or the Mac Help menu. Select Bug Report, Crash Report, or Feature Request, describe the issue, and choose **Open Email** to review and send a draft. The form includes app version/build and OS/platform only. **Copy Report** and **Copy Email Address** work when email is unavailable or a report is too long for an email link. Reports are never sent automatically; crash reporting is a description of a previous crash, with no automatic crash-log collection or attachments. Privacy & Licenses also includes the complete offline privacy policy.

Find the app version and build at the top of **Privacy & Licenses** or **Quick Start & Help**. Include both, your OS version, device model, steps to reproduce and any error message. Prefer an anonymous synthetic sample. Do not send patient names, identifiable screenshots, full DICOM studies, saved states, review files containing patient-related anatomy, or clinical records in ordinary support email. The developer receives information you choose to include; contact the same address to request deletion of correspondence, subject to applicable retention obligations.

## Opening a study

The app supports native iOS/iPadOS 18+ and Apple-silicon macOS 15+. Choose **Open CBCT Study** / **Choose DICOM File or Folder** and select one DICOM series folder or a `.dcm`/`.dicom` file. Supported transfer syntaxes are Implicit VR Little Endian, Explicit VR Little Endian, Explicit VR Big Endian, Deflated Explicit VR Little Endian, RLE Lossless, and JPEG Lossless (Process 14, including the first-order prediction form, 1.2.840.10008.1.2.4.57 and .70). Pixels must be single-sample MONOCHROME1 or MONOCHROME2 with 8-bit or 16-bit integer data.

Enhanced multi-frame files need valid per-frame patient positions, orientation, spacing, and consistent rescale values describing a regular spatial stack. A single-frame file also needs declared slice extent. A Slice Thickness or Spacing Between Slices of 0, which some exporters write for "unknown", is treated as absent, so the slice positions set the spacing. Lossy JPEG, JPEG-LS, JPEG 2000, HTJ2K, other compressed transfer syntaxes, color images, and PACS networking are not supported. When a folder holds more than one series with enough images to form a volume (at least three, and at least a quarter as many as the largest series), a **series picker** lists them with description, modality, image count, matrix and spacing and suggests the original scan (Image Type not DERIVED or LOCALIZER); **Cancel** abandons the import, and the choice is not remembered. A folder with one such series opens it directly, preferring an original scan over reformats, scout images and secondary captures. Viewer Controls notes how many other files were ignored. An export folder already mounted in Finder (Go → Connect to Server) or added to Files (Connect to Server) can be selected like another folder. The operating system handles the share; the app has no PACS receiver, server login or remembered location. A rejected study needs a compatible export preserving physical geometry from its source system. Model proposals and measurements are not clinically validated for diagnostic use.

**Choose CT Region** opens after the selected series is read and before segmentation or workspace processing begins. Inspect the three slice directions and the reduced-resolution 3D preview. Drag an outlined edge, or choose an axis and adjust **Start** and **End**; the slice slider checks coverage through the scan, and the number beside it is the source slice shown, although the preview itself is reduced in resolution. **Import Region** retains only those voxels for every workspace. **Import Full CT** keeps the complete scan. The original DICOM files are unchanged. The summary shows the retained dimensions and percentage of voxels. This reduces the working grid, not the initial DICOM decoding; processing time depends on the region and hardware.

If the folder has a saved state, its region starts selected. **Open Saved Study** restores that work. Choosing different bounds opens a new region without applying the old work. The previous saved-state file stays in place; when you next use **Save State**, the app keeps it beside the new one as `Dental-CBCT-State (earlier copy).cbctstate`, as it does for any state in the folder that it did not open, and **Open State or Review…** opens that copy. Save states, copies and reviews record the import bounds and reconstruct the selected region from the matching source. Reopen the source and change its region to include more anatomy. Cancel keeps the previously open study.

If an import reports that slice positions drift from a regular spatial grid, obtain a new compatible export from the source system with consistent patient geometry. The check covers the whole stack, not just each neighboring pair. Do not change geometry tags to make a study pass.

Pixel Spacing must also remain consistent between slices, including when its
values are very small. If the app rejects differing spacing, obtain a compatible
export from the source system rather than editing calibration tags.

A short **Tutorial** opens the first time the app starts. Replay it from **Show Tutorial** on the welcome screen, in **Review & Help**, in Quick Start & Help, or in the Mac Help menu. A tip appears on the first visit to each workspace with enough room to show it. **Got It** hides the tip and **Learn More** opens the matching help topic. **Quick Start & Help** is available offline, including before a study is open. It explains MPR, Slice & Panorama, Endo, Surface Export, Media Export, and Implants. Use the slice slider or the previous/next slice buttons on every platform. Viewer Controls starts open; use its toolbar button to hide or show it. It reserves space beside or below the viewer. Compact MPR layouts use an Axial / Coronal / Sagittal / 3D picker, including on folded iPhone Duo. On Mac, source panes also support scrolling and the app offers keyboard/menu commands; the Distance tool is **⌥⌘L**.

Viewer Controls puts **Display**, **Measurements**, **Saved Views** and **Save State** first while a study is open. Navigation and viewing options follow. **Image Enhancement**, **Volume Orientation**, **Preferences** and **Session & Memory** sit below the everyday controls; study information, privacy and feedback are near the bottom.

## Display, clipping and orientation

**Viewer Controls → Display** contains brightness, contrast, inversion and the **Default**, **Soft Tissue**, **Bone**, **Teeth** and **Full Range** presets. The presets come from this study's histogram and value range, not fixed Hounsfield-unit assumptions. With **Window/Level** selected (**⌥⌘G** on Mac), drag horizontally for width and vertically for level on MPR, the arch scout, panorama or cross-sections. This changes the display, not source pixels.

**Clip** on the MPR 3D tile opens a dock beside or below the render, keeping the volume visible. On compact screens it temporarily takes the Viewer Controls space; Done brings those controls back. Choose Axial, Coronal or Sagittal to adjust one pair of faces, or clip at the current MPR slice positions. Media Export's **3D Volume / X-ray** can use that crop. It does not crop source slices, segmentation surfaces, measurements or voxel exports, and the crop is kept in saved display settings.

**Viewer Controls → Volume Orientation**, or **Tools → Reorient Volume…** on Mac, rotates a derived study grid by pitch, roll and yaw. **Suggest from Segmentation** provides an editable starting point. Review the preview, then confirm Apply: a completed replacement clears work anchored to the old grid, including measurements, arches, segmentation edits, Endo work and the implant layout, while retaining display settings. A failure or cancellation preserves the previous grid and its work. **Reset to Source** rereads and restores the acquisition grid within the region chosen during import; the original files must remain reachable. Until then, every workspace, including Endo, uses the resampled grid; Show Original only turns off enhancement for that grid. Save State keeps the angles and reconstructs that grid on restore, whether you reopen the CBCT folder or choose the state with **Open State or Review…**. Resampling does not establish measurement accuracy. [Reorientation details](docs/VOLUME_REORIENTATION.md).

## Super Resolution and Metal Artifact Reduction

In **Viewer Controls → Image Enhancement**, **Super Resolution** uses BoneEnhance Baseline 2D and **Metal Artifact Reduction** uses RISE-MAR Dental Preview. Both are optional, start off, and run on the device using bundled models. The selected options are retained in saved states and reviews; older files open with both off. There is no model download or upload of scan data.

These options process the visible MPR slices/slabs, arch scout, simulated panorama, tooth cross-sections, and Endo slice panes in the background. The unenhanced current-grid image stays visible while processing; a completed processed view is labeled **Enhanced preview**. **Show Original** instantly compares the same cut with its unenhanced current-grid image while retaining the processed result. If the study was reoriented, this remains a resampled image; use Reset to Source to return to the acquisition. This temporary comparison choice is not saved. Turn both options off or choose **Reset Display** to disable enhancement. Scrolling or changing views can restart processing. If a model is unavailable, a view is too large, or available memory is insufficient, the original view remains usable and the app explains the problem. **Clear Memory** releases enhancement models and processed views while retaining the selected options; a subsequent view interaction may process the view again.

The corrections are deliberately limited, so broad streaks may remain and the visible difference can be subtle. Compare the same cut and display settings; a visible change does not establish recovered anatomy. Enhancement is experimental and may alter anatomy and grayscale. A denser display grid does not prove improved diagnostic resolution, and CBCT gray values may differ from the model's training inputs. Enhancement previews do not change the current study grid used for measurements, ROI statistics, segmentation and 3D rendering. That grid is acquired data before reorientation and resampled data after reorientation; the original acquisition files are unchanged. PDF, annotated image, DICOM Secondary Capture, and media exports exclude enhancement previews. Model licenses and attribution are available offline in **Privacy & Licenses → Image enhancement models**. Clinical accuracy and physical-device performance are not established by the software checks.

## Exporting an enhanced CT copy

Choose **Export → Export Enhanced CT…**, select Super Resolution and/or Metal Artifact Reduction, and choose a destination folder outside the open study's folder (a copy saved inside it would compete with the source series when that folder is reopened, so the app refuses it). This separately processes every axial slice and saves a derived DICOM series on the current study grid: the full scan, the region chosen during import, or the resampled grid after a reorientation, with that grid's dimensions and voxel spacing. The progress view reports completed slices; cancellation waits for the current calculation to finish and removes the incomplete output. If the app quits or stops during an export, a visible `…-incomplete` folder may remain; delete it, or the next export to the same folder removes it once it is a day old. **Open Saved CT** opens the completed copy with live enhancement off.

The copy includes available source patient/study information and processed grayscale. Retain the original scan for comparison and review identifiers before sharing. The processed values are not calibrated HU, and the copy is not a validated diagnostic reconstruction. Regular PNG, PDF, DICOM Secondary Capture, and media exports continue to use source data. On narrow screens and at large text sizes, scroll the export details; the destination and cancel/done controls remain available.

## Exporting a copy with header identifiers removed

Choose **Export → DICOM Without Header IDs…** and a destination folder outside the open study's folder. The app writes the open study again as uncompressed Explicit VR Little Endian CT images, one file per slice, with the identifying attributes it holds removed or emptied under the DICOM PS3.15 Basic Application Level Confidentiality Profile: patient name, ID, birth date and sex, dates and times, accession number, study ID, institution, referring/performing/operator names, series description, device identifiers and comments; private elements, curves and overlays are not carried over, and the study, series, image and frame-of-reference identifiers are replaced consistently within the export. Pixel values, geometry, rescale, window and pixel padding are unchanged; the output uses CT Image Storage with modality CT. A study imported as a region exports only that region, and its images are marked as derived. Reset a reoriented volume to its source before exporting. The copy records Patient Identity Removed = YES with the de-identification method.

**What stays in the copy.** This export removes identifying header fields. It does not alter the image. A CBCT scan can show the shape of the face when it is rendered in 3D, and teeth, restorations and implants are distinctive, so a person may still be recognized. Text burned into the image is not removed. This is not a determination that the copy is de-identified under HIPAA or any other law. Decide that, or have a qualified expert decide it, before you share the copy.

Cancellation removes the incomplete `…-incomplete` folder; one left by a quit or crash is removed by the next export to that folder once it is a day old.

## Drawing a dental arch

In **Slice & Panorama**, choose the jaw and review its automatic arch. To draw it manually, choose **Draw** or **Redraw** on **Arch Scout**, then click or tap successive points along the arch on one scout slice. The points connect along the same smoothed curve the panorama and cross-sections follow; dragging does not draw a line. Choose **Finish Arch** after placing at least two points to update the panorama and cross-sections.

**Undo Last Point** (⌘Z on Mac) removes the latest point, **Clear Points** starts the draft over, and **Cancel** keeps the previous arch and its measurements. While points are placed, the scout slice controls are paused so the draft stays on one slice; changing the tool or workspace discards unfinished points. When zoomed, a one-finger drag pans the scout and never places a point. In the canal tools, Draw starts a mandibular arch when no arch exists. Replacing an arch with cross-section measurements asks for confirmation; the measurements are removed only when the new arch is finished.

**Next Scout Slice** (⌥⌘↑) and **Previous Scout Slice** (⌥⌘↓) move the arch scout one slice; **Section Forward 1 mm** (⌥⌘→) and **Section Back 1 mm** (⌥⌘←) move the cross-section along the arch. They are in the View menu on Mac and work with a hardware keyboard on iPad.

## Measurements

Cross-section measurements belong to the current dental arch. Switching jaw, **Use Automatic**, **Redraw Arch** from any of its buttons, or clearing the arch asks before those measurements are deleted. Cancel keeps the arch and its measurements. **Undo** (⌘Z) and **Redo** (⇧⌘Z), also under Measurements in Viewer Controls, step through placements, row Deletes, **Clear All** (which asks first), handle and label drags, and label text, font and size edits in MPR, Slice & Panorama and the implant sections; the history holds up to 100 steps for the open study and is not saved. Measurements are not clinically validated.

**Arrow** and **Text** annotations carry no measured value. Arrow takes a tail and a head and an optional caption; Text asks for its text after one tap. Edit the text or caption under Measurements → Selected label. On the Mac, Arrow is **⌥⌘R** and Text is **⌥⌘K**. Labels are saved with states and reviews, drawn on PDF, image, DICOM SC and media exports, and listed in the report table (arrows only when they have a caption). Text you type may identify a person.

In Viewer Controls → Measurements, **Copy Value** in a measurement's context menu copies its value as shown, with units. Arrows and text labels have no value to copy.

A very small oval ROI between sample centers reports the nearest current-grid or
cross-section sample. Its area still describes the drawn oval; a one-sample
value does not imply that the scan resolves anatomy at that area.

Panorama canal overlays omit points beyond either end of the drawn arch instead
of pinning them to the image edge. Review those canal portions on the source
slices or cross-sections. A cancelled canal-handle drag releases its old handle
so a later drag can begin normally.

## Surface Export

New studies start every segment at **100% opacity**. Restored studies retain saved opacity values.

Review the jaw, tooth, and IAN labels against the source slices, correct them, and confirm each surface before exporting STL files. STL files are written in DICOM patient (LPS) millimetres, the same frame as the Endo and Implants exports, so the surfaces of one study line up with each other and in other DICOM-based software; each sidecar records the coordinate system. Builds made before November 3, 2026, including 1.1.1 (9), wrote these STL files in a frame centred on the scan volume, so export the surfaces again instead of combining older and newer files. The **Surface** setting is **Smooth** by default: interior spaces are filled, loose fragments removed, and each structure is smoothed and simplified into a closed solid for viewing and 3D printing. **Exact voxels** builds the source-grid label surface without filling, smoothing or simplification, and uses coarser sampling when memory is low; its STL files are not closed solids (they can have open edges and many separate pieces), so repair them before 3D printing. Changing the setting rebuilds the surfaces and clears their reviews. The Surface setting also applies to Endo tooth and pulp surfaces and clears an Endo review. With Smooth surfaces, **Combine into one STL** writes two or more reviewed structures to one STL file with one sidecar: a jaw and its teeth fuse into one solid, while upper and lower structures stay separate solids unless their teeth touch. Smoothing does not add anatomy the model did not label. Automatic segmentation is not validated for diagnostic use.

**Show model uncertainty** in **Surface Export → Labels** hatches the recorded voxels where the model's top two classes were closest. **Low**, **Medium** and **High** cover the lowest 5%, 10% and 20% of retained margins; **Next Uncertain Region** moves to the next region. This indicates model ambiguity, not a probability of error or a clinical finding, and is available only while the prediction retains those margins.

**Custom region** lets you paint and erase your own label on slices, then **Fill Between Slices** interpolates between two or more painted slices in the selected plane. Inspect every filled slice: interpolation follows the outlines, not the anatomy. The displayed volume is voxel count × voxel volume. Custom strokes and fills have their own Undo/Redo; their Smooth or Exact surfaces use the same review gate and STL export as other segments. Names and masks are kept in states/reviews and can be identifying; names are not written into STL files or sidecars. In Media Export, custom regions shown in the Segments view are drawn in **3D Segments** and not in the other views.

**Export USDZ…** in the Segments panel saves the export-selected reviewed surfaces in their segment colors as one `.usdz` scaled to meters, optionally with the placed implants and schematic crowns (stock library crowns are never included). It opens in AR Quick Look on iPhone and iPad and in Quick Look on Mac. On iPhone and iPad the export first checks free memory; if the selected surfaces need more than is available, it stops with a message instead of risking the app being closed, so close other apps or export fewer surfaces. The same review gate and privacy notice apply as for STL; the file is a visualization, not a validated model. When **Export USDZ…** is unavailable, the line beneath it says why.

**Tooth numbers** (Viewer Controls ▸ Preferences) chooses Universal (1–32) or FDI two-digit numbers for the Implants tooth chart, labels, readouts, the implant report and its export; the report names the convention. Plans and saved states keep Universal numbers. The first launch chooses Universal in the United States and FDI elsewhere.

**Colors** in the Segments panel chooses the segment palette: **Default**, **High Contrast**, **Colorblind-Safe**, or your own color for any segment. Colors apply to the 3D surfaces, the slice overlays, the legend in Viewer Controls and Media Export, and are remembered on this device for every study. **Reset Colors** returns to Default. Colors are not stored in Save State, reviews or STL files, and changing them never clears a review.

In the Segments and Endo 3D views, drag to rotate and drag with two fingers to pan. On Mac, pinch on the trackpad, use a mouse scroll wheel, or hold Option (⌥) while scrolling to zoom; a Magic Mouse scroll pans, so use ⌥-scroll to zoom with it. On iPhone and iPad, pinch to zoom; an iPad trackpad's two-finger scroll also pans. The reset camera button recenters the model.

Cancelling or changing studies can wait for active surface work to drain;
long cavity and component traversals check cancellation during processing.
For Smooth surfaces, the reported simplification error covers the bounded
collapse passes, not the separate minimum-spacing corrections. Triangle-target
status describes the final surface after both stages.

If voxel spacing would require a Smooth surface larger than the supported size,
preparation stops before making large allocations. Normal surface processing
is unchanged.

## Images and video

Media Export creates still images and H.264 video from its captured viewer
settings. Choose **Image** or **Video** at the top, then pick a view from the
gallery: 3D Volume, 3D X-ray (MIP), 3D Bone Surface, Axial, Coronal, Sagittal,
MPR Overview, Cross Section or Panorama. Drag the 3D preview, or choose Front,
Left, Right or Back, to set the view; an image is exactly what the preview
shows, and a slice image starts at the viewer's current slice. On iPhone and
iPad, drag sideways on the preview to turn it; a vertical swipe scrolls the
page, so use the Elevation slider to look from above or below. In the 3D
views, **Rotate** turns the view around its center of rotation and **Move**
slides the picture. Choose **Set Center of Rotation** and then click or tap a
point, or double-click or double-tap the preview, to turn the view around that
point. Zoom with the zoom-out and zoom-in buttons or by pinching. **Reset
View** turns around the center of the scan again, centers the picture and
restores the opening framing. On a Mac, Option-drag or right-drag always moves
the view; on iPhone and iPad, two fingers move the view. **Ease in and out**
makes a Between two views video start gently from the Start view and slow down
into the End view. **Frame Crop Box** turns the view around the middle of the
3D crop box, centers it and zooms until the whole box just fits; on the Mac,
Option-scroll over the preview zooms about the pointer. A video adds a
motion and a speed: Orbit, Rock side to side and Tilt up and down turn around
the view you set, **Between two views** keeps separate Start and End views,
and slice, cross-section and panorama videos sweep, turn or hold. More motion
and timing options holds the angles, direction, duration and frame rate.
**Make an Image of This Frame** turns the frame on the video timeline into a
still; going back to Video without changing the image restores the video's
motion, while an edited image becomes the video's first frame. Export from the
bar under the preview, which stays on screen while you scroll and shows the
time left during a long export. **Use Viewer Settings** takes a fresh snapshot. **3D Bone Surface**
builds a threshold-derived bone surface in Media Export. Its Surface and Bone
threshold controls stay in that workspace; use Update Surface after changing
the threshold. This surface is available for images and videos. If a rebuild finishes while
an export is running, that export keeps its captured surface and the preview
refreshes after it finishes or is cancelled. Review the refreshed preview
before exporting again. Leaving the workspace or changing studies cancels work;
existing output files are replaced only after a complete export is ready.

## Saved views and reports

**Save Current View** (Viewer Controls → Saved Views, or View → Save Current View…, **⇧⌘B**, on Mac) keeps the workspace, slices, zoom, display window and 3D cameras under a name; click or tap a saved view to show it again, and rename, caption, reorder or delete it from its menu. **Export → Report (PDF)…** opens the report composer: choose US Letter or A4 and the sections (study header, current views, saved views as key images with their captions and measurements, a cross-section contact sheet of evenly spaced sections along the installed arch numbered on a panorama, the measurement table and notes). The title, the not-validated notice and page footers are always printed. **Measurements (CSV)…** writes the measurement table as a spreadsheet file; the report composer shows how many rows the CSV will contain, and explains when there are none, for example when the only annotations are arrows without captions. Source DICOM patient demographics are excluded. Text labels and arrow captions are included and may identify a person. Report notes and saved views are kept in Save State; the report header printed above the title stays in this device's preferences only. Measurements on contact-sheet sections are not drawn; the table lists them.

Report buttons adapt to narrow portrait windows. Saved-view names, captions and report notes remain editable study content; saving an older snapshot while you make further edits leaves the newer work marked Edited. Saved views recall their captured workspace and pane; Media Export and Endo 3D cameras and the selected implant are not captured. If a key image cannot be rendered, the report identifies that limitation instead of silently implying an image was included.

## Implants

The experimental **Implants** workspace is immediately after Endo in the workspace picker (**⌘6** on Mac) and supports full editing on Mac, iPad and iPhone using the CBCT. Its experimental-use notice appears the first time Implants opens on a device; the information button in the workspace header shows it again.

1. Wait for dental segmentation, then choose the jaw and review its arch. If the automatic arch is missing or unsuitable, draw one in Slice & Panorama.
2. Use the panorama and position slider to browse the arch. In the tooth chart, select **Implant**, choose a tooth site, then click the arch-perpendicular X-ray section. A crown is optional; select **Crown** to place one separately or place it first and propose an implant from its axis. Crown dimensions and automatic orientation remain editable starting values.
3. Adjust the implant's position, angle and size. Choose BioHorizons Tapered Pro (modeled from published dimensions with estimated details labeled), a generic body, or an implant-body STL imported under your own license. **Make Parallel to…** turns it parallel to another implant in the same jaw. **Roll** turns the body about its axis from a fixed reference (the scan's left–right axis, carried across the implant), so a roll angle means the same turn at every site and in both jaws. For an imported body, readouts measure from an envelope that encloses the imported mesh, so a distance near the apex can read slightly short, never long.
4. Inspect the implant and optional crown against the segmented maxilla and mandible in 3D, together with the CBCT sections. Jaw meshes reuse the current edited segmentation surfaces. The panorama and perpendicular section share the selected arch; tangential and axial views remain available for inspection. Expand a pane for a closer look, restore it to return to the layout, and use section measurements or editing handles as needed.

**Display offset:** **Show display offset** draws an operator-selected offset around every implant body, set separately at the sides and beyond the apex (0.5–4 mm): a translucent shell in 3D and dashed outlines in the X-ray views. Overlaps with another implant's margin, a traced canal or a segmented tooth are shaded. It is a display offset, not a validated safe distance.

**Readouts:** geometric measurements are shown against literature reference lines, never pass/fail results or recommendations. **Key Distances** come first: the distance to the nerve canal for a lower-jaw implant, or for an upper-jaw implant the distance to air or low-density bone as a sinus or nasal floor proxy (not a segmented sinus); the mesial and distal teeth (when DentalSegmentator teeth labels exist); the nearest implant; and facial and lingual bone at the crest. **Bone** adds the platform depth below each crest and bone thickness at mid-body and apex; **Neighboring Implants** lists the mesial and distal implants in the same jaw with the angle between their axes; **Orientation** gives the implant's tilt from the site's occlusal axis and its angle to the crown axis; **Crown and Screw Channel** shows where the screw channel leaves the crown and the crown-to-implant ratio; **Gray Values Around the Implant** summarizes gray values in a shell around the implant. The crosshair button beside a readout shows where it was measured. **Copy Readouts** copies the same readouts as text, one per line with its value and reference line, followed by the Implants notice. Readouts refresh shortly after each edit. CBCT values are not HU unless calibrated. Implants starts or resumes segmentation and waits for it to complete before placement.

**Other workspaces:** MPR and Slice & Panorama show placed implants and crowns as display-only outlines. Turn them off with **Show Placed Implants** in Viewer Controls or the Mac View menu. **Show in MPR** and **Show in Slice & Panorama** open those workspaces with their planes through the selected implant.

**Saving and exports:** Save State and reviews keep implant and crown parameters and placements, the display offset and measurements drawn in the implant views, never imported meshes or file names. Imported implant bodies retain only a salted digest for re-import. Export a PDF report with the disclaimer on every page, implant and schematic-crown STL surfaces, and a JSON file with volume and DICOM patient coordinates. Treat these files as sensitive.

The workspace does not create surgical guides, sleeves or drill protocols and does not recommend implants.

Implants is an experimental visualization for education, demonstration and software evaluation. It is not a medical device, is not cleared or approved by the FDA, is not CE- or UKCA-marked, and has not been validated. Do not use it, or anything exported from it, to diagnose a patient, to plan or carry out treatment, or to make a surgical guide. Its measurements are geometric readouts from the CBCT scan, its dental segmentation and the placed implant geometry, including any imported implant body file. They can be wrong and are not clinical recommendations. Decisions about a patient must be made by a licensed clinician using software cleared for that purpose.

## Saving and memory

**Save State** (Viewer Controls → Save State) writes `Dental-CBCT-State.cbctstate` in the selected writable CBCT folder. Reopening that folder automatically restores the last explicitly saved state only after checking the full source content and geometry. Use **Save State Copy** for a different destination, a read-only folder, or a single-file study. To open a saved-state copy, select it and provide the matching original DICOM source when prompted. Save explicitly after changes; there is no autosave into the CBCT folder, recent-folder reopening, or automatic study restoration at app launch. **Keep a recovery copy** (Viewer Controls ▸ Session & Memory, off by default) writes the same state content into the app's private storage about half a minute after your changes pause, at most once a minute, for the last three studies. The recovery copy has the same contents and sensitivity as a saved state. When you reopen the same scan and see a recovery prompt, Restore replaces the work on screen and Discard removes the offered copy. Save State, Close Study and Discard in the unsaved-work prompt remove the current session’s copy. Turning recovery off removes all copies.

An **Edited** marker beside the workspace picker (and the window's edited dot on the Mac) shows that measurements, labels, arches, canal traces, segmentation edits, Endo work, the implant layout, saved views, report notes or volume reorientation changed since the last Save State; display settings and navigation do not count. Undo that brings the measurements, labels and implant layout back to what was last saved clears the marker again when nothing else changed since. **Close Study**, opening a replacement study, opening a state or review over the current one, a file opened from the Finder or Files, and the window's close button and Quit on the Mac then ask whether to **Save State** (or **Save State Copy** when the study has no writable folder), **Discard** or **Cancel**. Clear Memory keeps the work and does not ask.

A saved state is matched to the source pixels and geometry. Valid established spacing remains unchanged; if an older import represented a long decimal-rounded stack with incorrect spacing, the corrected geometry may reject that older state. Reopen the original source, review the work, and save a new state.

Saved states retain views, zoom, measurements, arrows and text labels, arches, canal traces, accepted edits, display settings, saved views and report notes. They exclude source voxels, DICOM patient demographics and identifiers, paths, imported provenance text, media captions/timelines, generated meshes, and export approval. User-authored text labels, arrow captions, Endo notes, tooth designations, custom region names, saved view names and captions and report notes are retained and may identify a person; saved view thumbnails are small renderings of the scan. Saved geometry is still study-specific and sensitive. Keep the original DICOM source: a state file is not a scan backup. The older **Save Review / Open Review** workflow remains available; `.cbctreview` files include a series identifier and sensitive anatomical work and also require the matching original source.

**Clear Memory** in Viewer Controls releases generated segmentation, surfaces, reformat caches, and the inference model after active work finishes. It keeps the loaded source and accepted work and returns to MPR with its 3D view unloaded. Choose **Load 3D View** to resume; regenerate and explicitly review segmented surfaces before exporting again. It does not discard the loaded study or free every allocation.

**Close Study** clears the visible study immediately. If you then open another study, “Finishing current study work” means canceled processing is still releasing its source buffers before replacement loading starts. This avoids overlapping large study allocations. **Cancel** in the loading view stops reading a folder that was chosen by mistake; the study that was already open stays open.

## Siri and Spotlight

**Search Guide & Siri Topics** opens fourteen public app guides, including image enhancement and Implants. Siri and Shortcuts can open, search, and read these guides; Spotlight indexes only bundled public guide content. **Reset MPR View** requires the active MPR workspace, a loaded study, and no pending operation, drawing, or measurement. It resets pane focus and the MPR camera without changing records or approving an export. Patient data, filenames, pixels, measurements, saved states, and reviews are never donated to this public catalog. Availability depends on device, OS, language, and Apple settings.

Terms of Use: in the app, under **Privacy & Licenses**.

Public support: https://sansar7.github.io/medical-app-support/cbct/index.html

Privacy policy: https://sansar7.github.io/medical-app-support/cbct/privacy.html

## Language and text feedback

The source updated on October 26, 2026 supports **English only**. This change takes effect in builds made from that source; previously installed or submitted builds retain their bundled languages. Interface text and app-authored help work offline. Imported content, filenames, patient data, annotations and saved identifiers are not translated. Measurements, physical geometry and file formats keep their existing definitions.

For a wording or layout issue, include the app version, OS version, screen name, exact app-authored wording and expected wording. Use a synthetic example and remove private content from screenshots. Siri availability and external support pages depend on Apple settings and their own language support.

## Trademarks

DICOM® is the registered trademark of the National Electrical Manufacturers Association for its Standards publications relating to digital communications of medical information. BioHorizons and Tapered Pro are names used by BioHorizons to identify its products. Dental CBCT Studio is not affiliated with or endorsed by the National Electrical Manufacturers Association or BioHorizons.
