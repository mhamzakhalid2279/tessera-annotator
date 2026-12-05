# Tessera

**Describe it. Tessera finds it.** An offline auto-annotation workbench for
computer-vision datasets. Type what you're looking for ("car", "boat", "solar panel",
"apple, orange") and every match comes back as an editable box or polygon. There's no
class list to define, no training run and no API key, and nothing leaves your
computer.

![Tessera 1.5](demo/Tessera_1.5_cover.png)

▶ **[Watch the 2-minute demo](demo/Tessera_1.5_showcase.mp4)**

## Download

Get the latest version from **[Releases](../../releases/latest)**:

| Platform | File |
|---|---|
| Windows 10/11 (x64) | `Tessera-1.5.0-setup.exe` (installer) or `Tessera-1.5.0-windows.zip` (portable) |
| macOS, Apple Silicon | `Tessera-1.5.0-macos-arm64.dmg` |
| macOS, Intel | `Tessera-1.5.0-macos-x86_64.dmg` |

On first run, open **Settings → Models** and install the recommended set (about 1 GB,
downloaded once). After that, everything runs offline.

The builds aren't code-signed yet. On Windows, click *More info → Run anyway* at the
SmartScreen prompt. On macOS, right-click the app and choose *Open* the first time.

## What's new in 1.5

- **A second, accuracy-first engine** for top-down, drone and unusual objects. The
  fast engine is still there for everyday shots.
- **Measured gains** (mAP50, 1.4 → 1.5): aerial imagery 0.003 → 0.208, drone footage
  0.151 → 0.333 (0.423 in small-objects mode), everyday scenes 0.560 → 0.668.
- **Draw two, it finds the rest:** your hand-drawn boxes become examples, and each
  class's confidence threshold is learned from them. This works even when you've only
  boxed a few objects on a crowded image.
- **Small-objects mode** reads the image tile by tile.
- **Pixel-tight polygon outlines** from any box.
- **Desktop app** for Windows and macOS.

## Also in the workbench

- 10 shape types: boxes, polygons, oriented boxes, masks, keypoints and more
- Classes, attributes, tags and per-item notes
- 13 export formats, including YOLO, COCO, Pascal VOC, LabelMe, CreateML, CSV, XLSX and
  segmentation masks, written as training-ready folders

## Feedback

Found a bug, or have something hard you'd like it to label? Open an
**[issue](../../issues)**.

---

Demo photos are from [Unsplash](https://unsplash.com): Ivana Cajina, Gowtham AGM,
Mehdi Sepehri, Willian Justen de Vasconcellos, Anders J, Hal Gatewood, m, Ruth Leong.
