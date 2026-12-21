# ConvertStitch — Machine Embroidery File Format Guide

[![Live Tool](https://img.shields.io/badge/Free%20Converter-convertstitch.com-emerald.svg)](https://convertstitch.com)
[![Privacy](https://img.shields.io/badge/Privacy-100%25%20Browser--Only-teal.svg)](https://convertstitch.com/privacy)
[![Formats](https://img.shields.io/badge/Formats-PES%20%7C%20JEF%20%7C%20DST%20%7C%20EXP%20%7C%20VP3%20%7C%20HUS%20%7C%20SVG-indigo.svg)](https://convertstitch.com/tools)
[![License: MIT](https://img.shields.io/badge/Docs%20License-MIT-blue.svg)](LICENSE)

An open reference guide to **machine embroidery file formats**, **hoop sizes**, **USB transfer rules**, and **troubleshooting** — maintained by **[ConvertStitch](https://convertstitch.com)**, a free, 100% browser-native embroidery file converter and auto-digitizer.

> **Why Zero-Upload Matters:** Every conversion on [convertstitch.com](https://convertstitch.com) runs entirely inside your browser memory (zero server uploads). Your paid Etsy designs, client logos, and proprietary stitch files never leave your computer.

---

## Contents

- [Format Specs & Binary Overview](FORMAT_SPECS.md)
- [Standard Embroidery Hoop Sizes](HOOP_SIZES.md)
- [Common Machine Errors & Fixes](TROUBLESHOOTING.md)

---

## Quick Format Compatibility Matrix

| Machine Brand | Native Format(s) | Popular Free Conversion Tools |
|---|---|---|
| **Brother / Baby Lock** | `.PES`, `.PEC` | [PES → JEF](https://convertstitch.com/convert/pes-to-jef) · [PES → DST](https://convertstitch.com/convert/pes-to-dst) · [PES → EXP](https://convertstitch.com/convert/pes-to-exp) · [PES → VP3](https://convertstitch.com/convert/pes-to-vp3) |
| **Janome / Elna** | `.JEF` | [JEF → PES](https://convertstitch.com/convert/jef-to-pes) · [JEF → DST](https://convertstitch.com/convert/jef-to-dst) · [JEF → EXP](https://convertstitch.com/convert/jef-to-exp) · [JEF → VP3](https://convertstitch.com/convert/jef-to-vp3) |
| **Tajima / Commercial** | `.DST` | [DST → PES](https://convertstitch.com/convert/dst-to-pes) · [DST → JEF](https://convertstitch.com/convert/dst-to-jef) · [DST → EXP](https://convertstitch.com/convert/dst-to-exp) · [DST → VP3](https://convertstitch.com/convert/dst-to-vp3) |
| **Bernina / Melco** | `.EXP` (+ `.INF`) | [EXP → PES](https://convertstitch.com/convert/exp-to-pes) · [EXP → JEF](https://convertstitch.com/convert/exp-to-jef) · [EXP → DST](https://convertstitch.com/convert/exp-to-dst) · [EXP → VP3](https://convertstitch.com/convert/exp-to-vp3) |
| **Pfaff / Husqvarna Viking** | `.VP3`, `.HUS`, `.VIP` | [VP3 → PES](https://convertstitch.com/convert/vp3-to-pes) · [VP3 → JEF](https://convertstitch.com/convert/vp3-to-jef) · [VP3 → DST](https://convertstitch.com/convert/vp3-to-dst) · [HUS → DST](https://convertstitch.com/convert/hus-to-dst) |
| **Singer** | `.XXX` | [XXX → JPG Proof](https://convertstitch.com/convert/xxx-to-jpg) |

---

## Artwork, Mockups & Plotter Workflows

| Workflow | Tools |
|---|---|
| **PNG Logo → Stitch (Auto-Digitizer)** | [PNG → PES](https://convertstitch.com/convert/png-to-pes) · [PNG → DST](https://convertstitch.com/convert/png-to-dst) · [PNG → JEF](https://convertstitch.com/convert/png-to-jef) · [PNG → EXP](https://convertstitch.com/convert/png-to-exp) |
| **JPG Image → Stitch** | [JPG → PES](https://convertstitch.com/convert/jpg-to-pes) · [JPG → DST](https://convertstitch.com/convert/jpg-to-dst) · [JPG → JEF](https://convertstitch.com/convert/jpg-to-jef) · [JPG → EXP](https://convertstitch.com/convert/jpg-to-exp) |
| **SVG Vector → Stitch** | [SVG → PES](https://convertstitch.com/convert/svg-to-pes) · [SVG → DST](https://convertstitch.com/convert/svg-to-dst) · [SVG → JEF](https://convertstitch.com/convert/svg-to-jef) · [SVG → EXP](https://convertstitch.com/convert/svg-to-exp) |
| **Stitch → PNG/JPG Mockups** | [PES → PNG](https://convertstitch.com/convert/pes-to-png) · [PES → JPG](https://convertstitch.com/convert/pes-to-jpg) · [DST → PNG](https://convertstitch.com/convert/dst-to-png) · [JEF → PNG](https://convertstitch.com/convert/jef-to-png) |
| **Stitch → SVG (Cricut / Silhouette)** | [PES → SVG](https://convertstitch.com/convert/pes-to-svg) · [DST → SVG](https://convertstitch.com/convert/dst-to-svg) · [JEF → SVG](https://convertstitch.com/convert/jef-to-svg) |
| **Specialty Utilities** | [PES → Thread Meters Calculator](https://convertstitch.com/convert/pes-to-meters) · [PES → BX Font Mapping Guide](https://convertstitch.com/convert/pes-to-bx) |

---

## Free Resources

- [Free Embroidery Pattern Library](https://convertstitch.com/library) — Download ready-to-stitch sample designs.
- [Thread & Hoop Reference Charts](https://convertstitch.com/charts) — Hoop boundaries and thread conversion tables.
- [All Conversion Tools Directory](https://convertstitch.com/tools) — Searchable index of supported format pairs.

---

## Languages

ConvertStitch is available in 9 languages:
[English](https://convertstitch.com/) · [Deutsch](https://convertstitch.com/de) · [Français](https://convertstitch.com/fr) · [Español](https://convertstitch.com/es) · [Italiano](https://convertstitch.com/it) · [Português](https://convertstitch.com/pt) · [Nederlands](https://convertstitch.com/nl) · [Türkçe](https://convertstitch.com/tr) · [日本語](https://convertstitch.com/ja)

---

## License

The documentation in this repository is licensed under the [MIT License](LICENSE).
