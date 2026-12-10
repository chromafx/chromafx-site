# Getting started

Install the meta-package and start with `Image.Load` / `Mutate` / `Clone` / `Save`.

::: tip 0.x line
NuGet gallery is **0.8.1**, the 1.0 API candidate (0.8.x may still carry breaks; see migration); master heads toward **0.9 / 1.0-rc** (API freeze) (tag-only releases). See the [library changelog](https://github.com/chromafx/chromafx/blob/master/CHANGELOG.md) and [packages](./packages) for the SemVer promise after 1.0.
:::

## Install

```bash
dotnet add package ChromaFx
```


Requires the **.NET 10** SDK. The meta-package injects common usings via `buildTransitive` props.

## Quick example

```csharp
var thumb = Image.Load("input.png")
    .Clone(ctx => ctx
        .Resize(200, 200)
        .Rotate(90)
        .Invert());

thumb.Save("output.jpg", new JpegEncoder { Quality = 85 });

Image.Load("input.png")
    .Mutate(ctx => ctx.Resize(800, 600).Brightness(0.1f))
    .Save("output.png");
```

## Where things live

| Concern | Package |
|---------|---------|
| `Image`, `Color`, `Animation`, `DecodeLimits` | `ChromaFx.Core` |
| `Load` / `Save`, encoders, `ImageFormats` | `ChromaFx.IO` |
| `Mutate` / `Clone`, filters | `ChromaFx.Processing` |
| Scale2x / Scale3x / Hq2x–4x / CleanEdge / Eagle / SaI / `RotateSprite` / `CleanEdgeRotate` | `ChromaFx.PixelArt` (opt-in; [details](./filters#pixelart-package)) |
| Web-safe / CGA / EGA / VGA DAC quantize | `ChromaFx.Retro` (opt-in; [details](./filters#retro-package)) |
| WebP / AVIF / JPEG XL (still + animated) | `ChromaFx.Native` (opt-in; [details](./formats#webp-avif-and-jpeg-xl)) |

Prefer `ChromaFx` for new apps. Pull Core / IO / Processing separately when you want a smaller graph. Add `ChromaFx.PixelArt` for pixel-art upscaling or rotation, `ChromaFx.Retro` for retro palettes, and `ChromaFx.Native` for WebP, AVIF, or JPEG XL ([still + animated](./formats#webp-avif-and-jpeg-xl)).

## Next

- [Packages](./packages) — NuGet layout
- [Processing](./processing) — Mutate, Clone, Terminal / HTML art
- [Filters](./filters) — fluent helpers and catalog
- [Formats & encoders](./formats) — JPEG/PNG/GIF/BMP/TGA/TIFF/ICO and plugins
- [Migration](./migration) — Structure.Sketching-era removals, soft-freeze renames, and the 0.8 final break batch
- [ChromaLab](https://github.com/chromafx/chromalab/releases) — desktop showcase (download zips; not a NuGet package)
