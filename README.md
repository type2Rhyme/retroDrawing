# retroDrawing Ver.1.0

**8-BIT VECTOR & TILE PAINT ENGINE**

*Don't just view the image. Watch it come to life.*

Created by **Edgelord+Rhyme** · [GitHub](https://github.com/type2Rhyme)

## Overview

retroDrawing is a native Windows graphics application inspired by the computer graphics culture of the 1980s and early 1990s. It transforms modern raster images into digital eight-color artwork and recreates the experience of watching outlines being drawn and enclosed regions being painted, one step at a time.

Rather than simply displaying a filtered image, retroDrawing compiles an input image into an ordered drawing program and plays it back using LINE- and PAINT-style operations. Its optional RGB plane mode reconstructs the color image in three successive passes.

It is not an emulator of a particular computer, an AI image generator, or a general-purpose photo editor. It is a modern interpretation of retro computer graphics techniques.

## Features

- Eight physical RGB colors and 28 fixed 2×2 tile patterns.
- Color-region segmentation, adaptive palette matching and outline extraction.
- Graph-based stroke tracing, polyline approximation and stroke ordering.
- Scanline region filling, with color-grouped painting in normal mode.
- Optional RGB plane rendering in blue → red → green order.
- Three internal drawing widths: 320, 640 and 1280 pixels.
- Independent five-stage LINE and PAINT playback speeds.
- Optional retro square-wave sound effects.
- File opening, clipboard image input, drag and drop, PNG export.
- Natural-sort folder navigation and looping slideshow.
- Minimal interface controlled through a right-click menu.
- Native Win32 implementation, without Electron, WebView2 or .NET.
- Local image processing; no AI model, cloud service or network connection is required for rendering.

## Controls

| Input | Action |
|---|---|
| Right click | Context menu |
| Left click, upper-left half of image | Previous image |
| Left click, lower-right half of image | Next image |
| Wheel up/down | Previous/next image |
| Middle click | Toggle slideshow |
| Ctrl+O | Open image |
| Ctrl+V | Paste image |
| Ctrl+S | Save current drawing as PNG |
| Drag and drop | Open first dropped file |
| Command-line first argument | Open image at startup |
| Scrollbars | Move around artwork larger than the client area |

The two click zones are separated by an invisible diagonal from bottom-left to top-right. Wheel navigation is for image selection, not zoom. Clipboard images have no folder sequence. Slideshow requires at least two listed files.

## Settings

| Menu | Options | Default |
|---|---|---|
| Width | 320 (2×), 640 (2×), 1280 (1×) | 1280 (1×) |
| Detail | Fine, Normal, Flat | Fine |
| LINE Approx | On / Off | On |
| Line Rough | Soft, Retro, Rough | Retro |
| Vivid | Off, Medium, High, Max | High |
| RGB Plane | On / Off | On |
| Line Speed | Slower, Slow, Normal, Fast, Faster | Normal |
| Fill Speed | Slower, Slow, Normal, Fast, Faster | Slow |
| Sound | On / Off | Off |
| Slideshow | On / Off | Off at startup |

Replay restarts drawing using the current compiled image. About displays the application information and clickable author link. Exit closes the application. Width, Detail, Line Rough and Vivid trigger recompilation; LINE Approx and RGB Plane restart playback; speed and sound settings are applied without recompilation.

## Image compatibility

The file picker and folder scan recognize PNG, JPEG, BMP, GIF, TIFF, WebP and ICO extensions. Actual decoding depends on the WIC codecs installed on the system. Only the first frame is decoded. Transparent file images are composited over white. PNG or bitmap clipboard input is supported. PNG output is the current internal framebuffer, at native drawing resolution, not the enlarged display.

For best results, use cel-shaded illustrations with clearly defined outlines and relatively flat color regions. Photographs, soft gradients, low-contrast outlines and complex backgrounds may produce fragmented regions or unintended colors. No semantic object recognition or AI-based cel shading is performed.

## Rendering architecture

## Rendering architecture

```mermaid
graph TD
    A["Input image / WIC"] --> B["Bilinear resize"]
    B --> C["Color-selective smoothing"]
    C --> D["Region growing and small region merging"]
    D --> E["28-pattern palette assignment"]
    E --> F["Exact outline mask"]
    F --> G["Stroke tracing and approximation"]
    F --> H["Scanline fill plan"]
    G --> I["LINE playback"]
    H --> J["PAINT playback"]
    I --> J
    J --> K["GDI display / PNG export"]
```

### Color model

The physical palette contains black, blue, red, magenta, green, cyan, yellow and white. Each RGB channel is either 0 or 255. The logical palette consists of eight solid patterns and twenty mixed 2×2 patterns. Mixed colors are represented spatially, not by adding intermediate RGB values to the final artwork. Pattern phase is anchored to absolute pixel coordinates.

Palette matching uses original region mean RGB, luminance-weighted saturation enhancement, average tile RGB, chroma-range penalties and directional color penalties. This is a fixed-palette approximation, not error diffusion.

### LINE engine

The engine builds an exact binary boundary mask from dark source pixels, changes in assigned palette IDs and the image perimeter. Local gap repair is applied. The raw outline path uses an eight-connected depth-first traversal. The approximate path builds a pixel adjacency graph, pairs edges for straight-through continuation, separates dense 2×2 black areas into horizontal runs, simplifies polylines with a junction-aware Ramer–Douglas–Peucker method, orders nearby strokes using spatial buckets, then rasterizes them with Bresenham's algorithm. The exact mask remains authoritative for the PAINT stage.

### PAINT engine

A scanline flood-fill traversal enumerates enclosed non-boundary regions as horizontal spans. Normal mode sorts areas by logical color ID before painting. RGB plane mode uses discovery order within each pass and writes blue, red and green channel masks in succession. It reproduces the visual effect of planar color reconstruction using a modern packed RGB framebuffer, rather than actual planar VRAM.

### Playback and implementation

Image compilation runs in a worker thread. Cancellation is cooperative and results are generation-tagged before being handed to the GUI. Playback is driven by a nominal 16 ms Win32 timer, with independent pixel and span budgets. The framebuffer is presented with `StretchDIBits` using integer display scales; only margins are cleared before the transfer to reduce flicker. LINE approximation is restored to the exact boundary mask when normal PAINT starts. In plane mode, the gray LINE preview is cleared before painting.

The slideshow targets a minimum playback-plus-hold cycle of 1.8 seconds, excluding compilation, with at least 100 ms of hold after drawing. Slow drawing is allowed to finish before moving on. The context menu and About dialog pause playback; an already queued short audio sample may finish naturally.

## Author

**Edgelord+Rhyme**

https://github.com/type2Rhyme

Copyright © 2026 Edgelord+Rhyme.
