# Machine Embroidery Format Specs (Quick Reference)

Technical overview of common stitch file formats supported by **[ConvertStitch](https://convertstitch.com)**.

| Format | Primary Brands | Coordinate Unit | Stores Thread Colors? | Typical Notes |
|---|---|---|---|---|
| **`.PES`** | Brother, Baby Lock, Deco | 0.1 mm | Yes (palette index / RGB in newer versions) | Contains `#PES` header + embedded `PEC` stitch block (v1–v10). |
| **`.PEC`** | Brother / Baby Lock | 0.1 mm | Yes (palette index) | Compact stitch block used inside `.PES` files. |
| **`.JEF`** | Janome, Elna, Kenmore | 0.1 mm | Yes (Janome palette index) | Centered coordinate origin; strict hoop boundary codes in header. |
| **`.DST`** | Tajima, Ricoma, SWF, commercial multi-needle | 0.1 mm | **No** (stop commands only) | 512-byte ASCII header + 3-byte ternary delta records. Colors must be assigned on the machine. |
| **`.EXP`** | Bernina, Melco | 0.1 mm | **No** (pair with `.INF`) | Signed delta pairs. Use an accompanying `.INF` color sheet so Bernina displays thread colors. |
| **`.VP3`** | Pfaff, Husqvarna Viking | 0.01 mm | Yes (RGB) | Supports multi-hoop / layered metadata and exact RGB thread colors. |
| **`.HUS`** | Husqvarna Viking (older) | 0.1 mm | Yes (palette index) | Compressed coordinate stream; older machines require smaller USB drives & shorter filenames. |
| **`.VIP`** | Pfaff / Husqvarna Viking | 0.1 mm | Yes (RGB) | Predecessor to `.VP3` for mid-generation Viking/Pfaff machines. |
| **`.XXX`** | Singer | 0.1 mm | Yes (palette table) | Used on Singer Futura / home embroidery lines. |

## Non-Stitch Input Formats

| Format | Type | How ConvertStitch Uses It |
|---|---|---|
| **`.SVG`** | Vector paths | Auto-digitizer parses paths/curves (`M`, `L`, `C`, `Q`, `Z`) into tatami fills and satin borders. |
| **`.PNG` / `.JPG`** | Raster image | Traces high-contrast artwork into stitch regions for quick digitization. |
| **`.EMB` / `.VP4`** | Proprietary editable working files | Must be exported to `.DST`, `.PES`, `.JEF`, or `.VP3` from Wilcom / mySewnet first. |

---

Back to [README](README.md) · Open converter: [convertstitch.com](https://convertstitch.com)
