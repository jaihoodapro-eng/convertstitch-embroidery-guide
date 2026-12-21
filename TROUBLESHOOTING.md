# Machine Embroidery Troubleshooting Guide

Quick fixes for the most common file conversion and USB transfer problems.

## 1. "Unsupported File" on Janome / Brother / Bernina Machines
- **Check file format:** Brother reads `.PES`, Janome reads `.JEF`, Bernina reads `.EXP` (+ `.INF`), Tajima reads `.DST`.
- **Format the USB drive as FAT32** (not exFAT or NTFS). Older machines prefer smaller drives (2 GB – 16 GB).
- **Use the right folder:** Many Janome models (e.g. MC500E / MC400E) look inside `EMBF/`. Avoid deep subfolders and special characters in filenames.
- **Verify hoop limits:** A design that exceeds the machine's max hoop area will be hidden or rejected.

## 2. Missing Colors After Converting to `.DST` or `.EXP`
- `.DST` and raw `.EXP` **do not store RGB thread colors** inside the stitch stream — they only store *color stop* commands.
- On **Bernina**, keep the matching `.INF` color sheet file next to the `.EXP` file (ConvertStitch generates this automatically).
- On **Tajima / commercial machines**, assign needles using your thread sheet or proof sheet (`PES → JPG`).

## 3. Browser Error: "A requested file or directory could not be found"
- Common on **Windows** when dragging `.PES` files directly from:
  - A **OneDrive / Dropbox cloud-only folder** (not downloaded locally), or
  - Inside an **unextracted `.ZIP` archive** opened in Windows Explorer.
- **Fix:** Copy or extract the `.PES` files to a local folder (like your Desktop) first, then upload them.

## 4. Uploading `.ZIP`, `.PDF`, `.TTF`, `.EMB`, or `.VP4`
- **`.ZIP`:** Extract the archive first and upload the embroidery file inside.
- **`.TTF` / `.PDF`:** Font files and PDFs are not stitch files — convert lettering or vector artwork to `.SVG` / `.PNG` first.
- **`.EMB` / `.VP4`:** Proprietary editable working files must be exported from Wilcom / mySewnet to `.DST`, `.PES`, `.JEF`, or `.VP3` first.

## 5. Very High Stitch Count (> 500,000 Stitches)
- Browser converters cap extreme auto-digitized outputs at 500,000 stitches to protect your device's memory.
- **Fix:** Simplify complex gradients/noise in your `.SVG` or `.PNG` or reduce the target width before digitizing.

---

Back to [README](README.md) · Try the free converter: [convertstitch.com](https://convertstitch.com)
