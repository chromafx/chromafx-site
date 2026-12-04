# Packages

Current NuGet line is **0.7.1** (published from version tags only). SemVer 0.x may still change before 1.0.

### API stability (0.x)

Soft freeze — not a 1.0 promise. Bugfixes, security, and bit-compatible perf anytime; justified breaks before 1.0 get a [migration](./migration) note.

**Intended-stable:** Mutate/Clone, `Image`/`Animation` Load·Save, `DecodeLimits`, `ImageFormats` + typed encoders, `ManagedFormats` / `NativeFormats`, `Color` (`R`/`G`/`B`/`A`/`Packed`), fluent filters, `ImageSimilarity` / `ColorDifference`, `OrderedDitherMethod`, opt-in pack fluents.

**Provisional** (expected to evolve before 1.0): `Image.Metadata` (opaque EXIF·XMP bag; use `SetMetadata` / `ClearMetadata`), Terminal/HtmlArt (`BlockArtOptions` shared by ANSI/HTML; `TerminalCellMetrics` resolve/query), public filter `*Base` classes, Processing `Numerics` (`Rectangle` uses `MinY`/`MaxY`; `Matrix5x5` / histograms stay public).

Built-in `FormatBase` / `*Format`, Core `Octree` / `OrderedDither` / `Palette`, `Numerics.Distance`, and resampling kernel types are **internal** — use the registry, fluent `Quantize` / Retro palettes, and `ResamplingFilter` on `Resize` / `AffineScale`.

| Package | Role | NuGet |
|---------|------|-------|
| **ChromaFx** | Meta-package (`Core` + `IO` + `Processing`) | [ChromaFx](https://www.nuget.org/packages/ChromaFx/) |
| **ChromaFx.Core** | Image, color, animation, exceptions; `DecodeLimits`; `ImageSimilarity` / `ColorDifference` / `Image.Metadata` | [ChromaFx.Core](https://www.nuget.org/packages/ChromaFx.Core/) |
| **ChromaFx.IO** | Decode/encode, Load/Save, format registry; JPEG/PNG/TIFF EXIF·XMP preserve (Native still WebP/AVIF/JXL bags too) | [ChromaFx.IO](https://www.nuget.org/packages/ChromaFx.IO/) |
| **ChromaFx.Processing** | Filters and Mutate/Clone (`Curves`, `Perspective`, …) | [ChromaFx.Processing](https://www.nuget.org/packages/ChromaFx.Processing/) |
| **ChromaFx.PixelArt** | Opt-in Scale2x / Scale3x / Hq2x–4x / CleanEdge / Eagle / SaI and `RotateSprite` / `CleanEdgeRotate` (not in the meta-package) | [ChromaFx.PixelArt](https://www.nuget.org/packages/ChromaFx.PixelArt/) |
| **ChromaFx.Retro** | Opt-in retro palettes + Millennium / classic FX / plasma / fire (not in the meta-package) | [ChromaFx.Retro](https://www.nuget.org/packages/ChromaFx.Retro/) |
| **ChromaFx.Native** | Opt-in WebP, AVIF, and JPEG XL still + animated (not in the meta-package; [details](./formats#webp-avif-and-jpeg-xl)) | [ChromaFx.Native](https://www.nuget.org/packages/ChromaFx.Native/) |

All packages target **net10.0** and ship under Apache 2.0.

[ChromaLab](https://github.com/chromafx/chromalab) is a separate Avalonia desktop showcase — not a NuGet package. Download builds from [Releases](https://github.com/chromafx/chromalab/releases).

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
