# Easy3D Capture Support

Last updated: December 31, 2026

Easy3D Capture turns photographs of an object or a face into a 3D model on your iPhone. It needs iOS 27 or later and an iPhone that supports both Object Capture and on-device reconstruction; the app checks this before a capture. A Mac version, new with 1.3, rebuilds a scan at higher detail from its photographs; it needs a Mac with Apple silicon and macOS 26 or later. Both are in English.

This page describes version 1.2, released on December 29, 2026, and later versions. Where something applies only to versions after 1.2, it says so. See also the [privacy policy](PRIVACY_POLICY.md) and the [terms of use](TERMS.md).

## Before you rely on a model

- **Accuracy has not been verified.** Every model is an approximation. The developer has not tested the app's measurements against a physical reference on an iPhone. Check anything that matters with a suitable measuring tool.
- **Not for medical or dental use.** The app is not a medical device. Do not use it to diagnose, treat or plan anyone's care, to make anything used in that care, or to keep patient records.
- **Scan people only with their permission.** If someone is under 18, a parent or guardian must agree. A face scan can identify a person.
- **Keep your own copies.** Scans are not included in iPhone backups. Export what you need before you delete the app. The developer cannot recover lost scans.

## Contact

Write to Chris Gupta at [sansargupta10@gmail.com](mailto:sansargupta10@gmail.com). Include the app version, iPhone or Mac model, iOS or macOS version, whether you chose Object or Face, and the steps that lead to the problem. Do not send face scans, photographs of people, or names from your scan labels.

## Check your older scale checks

Versions 1.1 and 1.1.1 could place a point on the far side of the model when you were zoomed in, which gave a wrong length. Version 1.2 fixed this. If you saved a scale check with 1.1 or 1.1.1, measure it again. Versions after 1.2 mark every check that an earlier version saved, on screen and in exports.

## Capture

Open **New scan**, choose **Object** or **Face**, and follow the guidance. Versions after 1.2 ask you to agree to the terms before your first scan, and to confirm before each face capture that you have permission.

- Use soft, even light and keep the subject still. Fill the frame, and let neighboring photographs overlap by at least 70 percent.
- **Object:** move around it at three heights. Use **Review coverage** between passes to see gaps. You can turn a rigid, textured object over between passes with **Flip object**.
- **Face:** move across the front and both sides while the person keeps one position and expression. The phone can say when to hold still; turn this off with **Spoken prompts**.
- Shiny, transparent, very smooth or moving subjects reconstruct poorly. The number of photographs and the capture dial do not show how accurate or complete a model is.

**If building stops**, for example because you left the app or the iPhone is too warm, the capture screen keeps the photographs and offers **Resume building**. Let the iPhone cool, free at least 2 GB of storage, and keep the app open. An interruption while you are still taking photographs discards that capture.

**If a capture fails or stalls**, use **Share diagnostics**. The report has versions, timings, counts and device state. It has no photographs, models, labels or file locations, and nothing is sent unless you share it.

**If you cancel**, wait until the app has removed the unfinished files. If it cannot remove them, unlock the iPhone, check free storage and try again.

## Review tools

Open a saved scan and look under **Check and prepare**. The arrows on the model open it full screen, and the share button goes to the export options.

- **Measure and scale check:** tap two points, or zoom in, put the mark under the cross and tap **Place point**. To check scale, choose a reference, type its known length and tap **Save scale check**. The app reports the difference and never resizes the model. A difference is a reason to scan again or not to use the dimensions.
- **Crop and orient:** turn the model until it faces you upright and tap **Set as front and upright**. Move each edge to trim, or turn on **Remove loose pieces**. **Reset all** and **Save** bring the complete model back. Original USDZ is never cropped.
- **Compare:** shows two scans side by side at one scale. It does not line them up or measure the difference.
- **Validation log:** records repeat scans and exports them as CSV. Do not type personal details into it.
- **Surface check:** lists open borders, loose pieces and average triangle size. It cannot find areas that the reconstruction filled in or smoothed.
- **Stone** shows the model without its photographs, with open edges in orange.
- **Model extent** is the size of the box around the model. It is not a verified measurement.

## Export

Choose a format, then a destination in the share sheet.

- **OBJ, PLY and STL** are ZIP files in millimetres with a read-me and a technical file. Unzip first and keep the files together. These formats do not store units, so check the size, and that left and right are not swapped, in the software that opens them.
- **Original USDZ** is the unchanged model.
- **Photo set for Mac** is available when you kept the photographs of that capture.
- Older scans from removed capture methods can still be exported. Splat files are in metres.

File names start with the **Export ID** shown in the scan. Your scan label is never written into an export. You can find a scan in the library by its label or Export ID.

## Rebuild on a Mac at higher detail

Before you open the camera, turn on **Keep photographs for Mac reconstruction**. It needs 5 GB of free storage and is off for every new capture. Afterwards choose **Photo set for Mac (ZIP)**. The photographs are full size, show the background, and can identify people.

**With Easy3D Capture for Mac** (version 1.3 or later, once it is available in the Mac App Store):

- Copy the ZIP to the Mac. Drop it, or the folder you unzipped it to, on the window or on the app's Dock icon, or press Command-O. The app checks every photograph first.
- Choose a detail level and press **Build model**. Full detail can take from several minutes to much longer, depending on the Mac and the number of photographs. You can cancel at any time.
- Look at the finished model before you save it. Drag to turn it, hold Shift while dragging to move it, and pinch or use the buttons to zoom. **Stone** hides the photographs and marks open borders in orange.
- Check the model size and the surface counts, then press Command-S. The app saves OBJ, PLY and STL in millimetres and a USDZ, and never replaces a file you already have.
- The new model has its own position. Crop, orientation and scale checks from the iPhone are not applied to it.
- The working copy of the photographs is removed when you choose **Remove from this Mac** or quit. Your own ZIP or folder is not touched.

**With Apple's tools:** unzip the set on a Mac whose graphics processor has at least 4 GB of memory and ray tracing. Import the folder into Object Capture in Reality Composer Pro at Full detail with unordered ordering. Apple's tools write metres; multiply by 1000 for millimetres.

Either way the result has more triangles and larger textures, but that does not make it more accurate.

A photo set can have up to 2,000 files, 3.5 GB in total and 200 MB per file. If a capture is larger, the app keeps the model and removes the photographs, with a warning.

## Delete and recover

- **A scan:** **Scan actions**, then **Delete scan**, or touch and hold it in the library.
- **Kept photographs only:** **Scan actions**, then **Delete photographs**.
- **Rename:** **Scan actions**, then **Rename scan**. Use a label that does not name anyone.
- Copies you have already shared must be deleted where you shared them.

If saving fails or the app closes first, open the library. The capture appears under **Unsaved captures**, where you can save or discard it. A save that was interrupted may be restored when you open the library after 24 hours. If the library reports files it could not open, write to support with the wording of the message, not the files.

## Earlier versions

- Version 1.0 includes 14 other languages. From 1.1 the app is in English only, and scan names you saved earlier do not change.
- The withdrawn version 1.0 (12) and earlier test copies wrote the scan label into the technical file of an export, as `name` in `scan-manifest.json` or `splat-manifest.json`. Check such files before you share them.
