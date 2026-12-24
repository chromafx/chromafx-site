# Getting started

Install the meta-package and start with `Image.Load` / `Mutate` / `Clone` / `Save`.

::: tip Current line
Current NuGet version, package layout, and SemVer promise: [packages](./packages). Changelog: [CHANGELOG.md](https://github.com/chromafx/chromafx/blob/master/CHANGELOG.md).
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
| Retro palettes, dithering, and classic CRT/retro FX | `ChromaFx.Retro` (opt-in; [details](./filters#retro-package)) |
| WebP / AVIF / JPEG XL (still + animated) | `ChromaFx.Native` (opt-in; [details](./formats#webp-avif-and-jpeg-xl)) |

Prefer `ChromaFx` for new apps. Pull Core / IO / Processing separately when you want a smaller graph. Add `ChromaFx.PixelArt` for pixel-art upscaling or rotation, `ChromaFx.Retro` for retro palettes and FX, and `ChromaFx.Native` for WebP, AVIF, or JPEG XL ([still + animated](./formats#webp-avif-and-jpeg-xl)).

## Next

- [Packages](./packages) — NuGet layout
- [Processing](./processing) — Mutate, Clone
- [Text art](./textart) — Terminal / HTML art (opt-in `ChromaFx.TextArt`)
- [Filters](./filters) — fluent helpers and catalog
- [Formats & encoders](./formats) — JPEG/PNG/GIF/BMP/TGA/TIFF/ICO and plugins
- [Migration](./migration) — breaking changes and renames across 0.x releases
- [ChromaLab](https://github.com/chromafx/chromalab/releases) — desktop showcase (download zips; not a NuGet package)
