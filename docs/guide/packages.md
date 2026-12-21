# Packages

NuGet gallery line is **0.8.2**, the 1.0 API candidate (0.8.x may still carry breaks; see migration). Master heads toward **0.9 / 1.0-rc** (API freeze) (tag-only releases).

### API stability (1.0 candidate)

**0.8.x** is the last breaking line before **1.0** (0.8.1 carried late JPEG / `GaussianBlur` breaks found while dogfooding; 0.8.2 is additive). The API freeze is declared with **0.9.0** (or `1.0.0-rc`); after that, additive-only unless a must-fix break, then **1.0.0**.

### SemVer after 1.0

| Change | Version |
|--------|---------|
| Bugfixes, security, bit-compatible perf | **1.0.x** |
| Additive APIs (filters, fluent helpers, encoder knobs) | **1.y.0** |
| Breaking public surface | **2.0** |

Meta `ChromaFx` and opt-in packs (**PixelArt** / **Retro** / **Native**) share the same version line and SemVer promise. ChromaLab stays **0.x** and pins the library.

**Stable surface (from 0.8):** Mutate/Clone, `Image`/`Animation` Load·Save, `DecodeLimits`, `ImageFormats` + typed encoders, `ManagedFormats` / `NativeFormats` (JPEG XL key is `NativeFormats.Jxl`), `Color` (`R`/`G`/`B`/`A`/`Packed`), fluent filters, `ImageSimilarity` / `ColorDifference`, `OrderedDitherMethod`, opaque `Image.Metadata` (`SetMetadata` / `ClearMetadata`), Terminal/HtmlArt in Processing (`BlockArtOptions`, `TerminalCellMetrics` resolve/query), public filter `*Base` classes (custom-filter hooks), Processing `Numerics` (`Rectangle` `MinY`/`MaxY`, `Matrix5x5`, histograms), opt-in pack fluents.

Built-in `FormatBase` / `*Format`, Core `Octree` / `OrderedDither` / `Palette`, `Numerics.Distance`, resampling kernel types, and `PixelArt2xHelpers` are **internal** — use the registry, fluent `Quantize` / Retro palettes, `ResamplingFilter` on `Resize` / `AffineScale`, and PixelArt fluent / typed filters.

**Dither enums (intentional split):** Processing adaptive `Quantize` uses `DitherMethod` (Bayer + Floyd–Steinberg). Retro fixed-palette filters use Core `OrderedDitherMethod` (ordered only). Do not treat them as interchangeable.

| Package | Role | NuGet |
|---------|------|-------|
| **ChromaFx** | Meta-package (`Core` + `IO` + `Processing`) | [ChromaFx](https://www.nuget.org/packages/ChromaFx/) |
| **ChromaFx.Core** | Image, color, animation, exceptions; `DecodeLimits`; `ImageSimilarity` / `ColorDifference` / `Image.Metadata` | [ChromaFx.Core](https://www.nuget.org/packages/ChromaFx.Core/) |
| **ChromaFx.IO** | Decode/encode, Load/Save, format registry; JPEG/PNG/TIFF EXIF·XMP preserve (Native still WebP/AVIF/JXL bags too) | [ChromaFx.IO](https://www.nuget.org/packages/ChromaFx.IO/) |
| **ChromaFx.Processing** | Filters and Mutate/Clone (`Curves`, `Perspective`, …); Terminal / HtmlArt | [ChromaFx.Processing](https://www.nuget.org/packages/ChromaFx.Processing/) |
| **ChromaFx.PixelArt** | Opt-in Scale2x / Scale3x / Hq2x–4x / CleanEdge / Eagle / SaI and `RotateSprite` / `CleanEdgeRotate` (not in the meta-package) | [ChromaFx.PixelArt](https://www.nuget.org/packages/ChromaFx.PixelArt/) |
| **ChromaFx.Retro** | Opt-in retro palettes + Millennium / classic FX / plasma / fire / Scanlines / Crt (not in the meta-package) | [ChromaFx.Retro](https://www.nuget.org/packages/ChromaFx.Retro/) |
| **ChromaFx.Native** | Opt-in WebP, AVIF, and JPEG XL still + animated (not in the meta-package; [details](./formats#webp-avif-and-jpeg-xl)) | [ChromaFx.Native](https://www.nuget.org/packages/ChromaFx.Native/) |

All packages target **net10.0** and ship under Apache 2.0.

[ChromaLab](https://github.com/chromafx/chromalab) is a separate Avalonia desktop showcase — not a NuGet package; it stays **0.x** while the library moves to 1.0. Download builds from [Releases](https://github.com/chromafx/chromalab/releases).

```bash
dotnet add package ChromaFx

# modular (instead of the meta-package):
dotnet add package ChromaFx.Core
dotnet add package ChromaFx.IO
dotnet add package ChromaFx.Processing

# pixel-art upscaling / rotation (opt-in; not included in ChromaFx)
dotnet add package ChromaFx.PixelArt

# retro palettes (opt-in; not included in ChromaFx)
dotnet add package ChromaFx.Retro

# WebP / AVIF / JPEG XL still + animated (opt-in; not included in ChromaFx)
dotnet add package ChromaFx.Native
```

## Next

- [Getting started](./getting-started)
- [Processing](./processing)
- [Filters](./filters)
