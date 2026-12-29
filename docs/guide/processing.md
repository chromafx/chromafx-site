# Processing

ChromaFx uses an explicit **Mutate / Clone** model instead of silent in-place helpers.

## Mutate vs Clone

```csharp
// In-place
image.Mutate(ctx => ctx.Resize(800, 600).Brightness(0.1f));

// New image; original unchanged
var copy = image.Clone(ctx => ctx.Rotate(90).Invert());
```

## Fluent context

Core ops live on `IImageProcessingContext` (including `Grayscale()`). More filters arrive via extensions (`BoxBlur`, `Saturation`, `Dilate`, …). Escape hatch:

```csharp
image.Mutate(ctx => ctx.Apply(myFilter));
```

See the [filters catalog](./filters) for the full list.

## Image similarity

`ImageSimilarity` and `ColorDifference` compare same-size images (alpha ignored; not an `IFilter`).

```csharp
var mse = ImageSimilarity.Mse(a, b);
var psnr = ImageSimilarity.Psnr(a, b);   // ∞ when identical
var ssim = ImageSimilarity.Ssim(a, b);
var diff = ImageSimilarity.CreateDiffImage(a, b);

var de = ColorDifference.Cie76(colorA, colorB);
var meanDe = ColorDifference.MeanCie76(a, b);
```

Also: `Rmse`, `Mae`, `MeanAbsDiff`, `CountDifferingPixels`, `AssertSimilar`.

## Pixel art

Opt-in [`ChromaFx.PixelArt`](./packages) (Scale2x / Scale3x / Hq2x–4x / CleanEdge / Eagle / SaI / `RotateSprite` / `CleanEdgeRotate`) — see the [filters guide](./filters#pixelart-package).

## Retro

Adaptive or fixed-palette snap: `Quantize(maxColors, dither?)` / `Quantize(palette, dither?)` (shared Core octree; `DitherMethod` ordered + error diffusion). Classic 1-bit: `Monochrome()` (Rec. 709 luma, default Atkinson; unreleased on `master`). Fixed retro palettes: opt-in [`ChromaFx.Retro`](./packages) (`WebSafeQuantize`, `CgaQuantize`, … with Core `OrderedDitherMethod`) — see the [filters guide](./filters#retro-package).

## Terminal & HTML art

Opt-in [`ChromaFx.TextArt`](./textart) (`ChromaFx.TextArt.Terminal` / `.Html`) renders ASCII/ANSI art, inline Sixel/Kitty/iTerm2 images, and fixed-width HTML art — see the [text art guide](./textart).

## Performance notes

Hot paths lean on `Span<T>`, `ArrayPool`, and SIMD (`Vector` / AVX2 / SSE2 / AdvSimd) where it pays off — color-matrix rows, IQ metrics, byte abs-diff, PNG predictors, JPEG IDCT/YCbCr. Native codecs can still win raw pixel throughput; ChromaFx prioritizes **deployability** and allocation-conscious decode → filter → encode loops. Measure with `tests/ChromaFx.Benchmarks` in the [library repo](https://github.com/chromafx/chromafx).
