<p align="center"><img src="icon.png" width="128" alt="Preview+ icon"></p>

# Preview+

A Mac app that opens documents, PDFs, code, web pages, pictures and 3D models in one window that looks and feels like Preview, and lets you edit most of them.

**[Download Preview+ for Mac](https://github.com/HenryDaSaviour/PreviewPlus/releases/latest/download/PreviewPlus.dmg)** · [Website](https://previewplus.athalye.in)

Needs macOS 14 Sonoma or newer. Looks its best on macOS 26.

## What it opens

- **Documents** (docx, doc, rtf, odt, txt): a page-by-page editor with a Word-style ribbon.
- **PDFs**: draw, highlight by selecting text, add notes and text, sign, move pages, and read pages out loud with broken ligatures ("Aﬀec ng") fixed.
- **Code** (Python, JavaScript, Java, C, Swift and more): coloured code and a Run button with a console.
- **Web and design files** (html, css, svg, md, csv, json): live preview as you type.
- **Pictures** (png, jpeg, heic, tiff, gif, webp): crop, resize, adjust colour, mark up, remove backgrounds, copy text.
- **3D models** (stl, 3mf, obj, ply, usdz, dae): turn, arrange on a grid, export.

Anything else opens with Quick Look.

## Install

1. Download `PreviewPlus.dmg` from the [latest release](https://github.com/HenryDaSaviour/PreviewPlus/releases/latest).
2. Open it and drag Preview+ into Applications.
3. The first time, right-click Preview+ in Applications, choose **Open**, then click **Open** again.

Preview+ isn't notarised by Apple, so macOS warns that it can't check it. If there's no Open button, go to System Settings → Privacy & Security and click **Open Anyway**, or run:

```
xattr -dr com.apple.quarantine "/Applications/Preview+.app"
```

Preview+ isn't made by or connected with Apple. Preview is a trademark of Apple Inc.
