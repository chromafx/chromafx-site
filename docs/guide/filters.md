# Filters

Most filters implement `IFilter` (`ChromaFx.Processing.Filters`) and run through `Mutate` / `Clone`. Prefer fluent helpers when they exist; otherwise `Apply(new SomeFilter(...))`. Resize kernels take `ResamplingFilter` (`…Filters.Resampling`).

## Fluent helpers

On `IImageProcessingContext`:

`Apply`, `Resize`, `Rotate`, `Crop`, `Flip`, `Invert`, `Brightness`, `Contrast`, `Gamma`, `Grayscale`, `GaussianBlur`, `Sharpen`, `Threshold`, `DrawRectangle`, `DrawEllipse`

Extensions: `Grayscale601`, `BlackWhite`, `RedChannel` / `GreenChannel` / `BlueChannel`, `ColorMatrix`, `Replace`, `Threshold(color1, color2, t)`, `Monochrome`, `BoxBlur`, `Saturation`, `Hue`, `Dilate`, `Erode`, `MorphOpen`, `MorphClose`, `Noise`, `FilmGrain`, `Pixelate`, `Sepia`, `Emboss`, `SobelEmboss`, `StretchContrast`, `Equalize`, `AdaptiveEqualize`, `Logarithm`, `Levels`, `Curves`, `Alpha`, `KelvinTint`, `Tint`, `WhiteBalance`, `AutoWhiteBalance`, `Kodachrome`, `Polaroid`, `Lomograph`, `Median`, `Kuwahara`, `SnnBlur`, `Unsharp`, `Posterize`, `Solarize`, `Jitter`, `Glow`, `Vignette`, `Blend` (optional `BlendMode`), `AdaptiveThreshold`, `Canny`, `EdgeDetect`, `Duotone`, `Colorize`, `MotionBlur`, `ShadowsHighlights`, `OilPaint`, `Quantize`, `DrawLine`, `DrawPolygon`, `DrawPolyline`, `FloodFill`, `DrawText`, `DrawImage`, `Skew`, `Perspective`, `Translate`, `ResizeCanvas`, `ResizeFit`, `ResizeFitMaxEdge`, `ResizeCover`, `ResizePad`, `CropToAspect`, `ChromaBleed`, `ChromaNoise`, `LumaSharpen`, `ChromaSubsample`, `LinearGradient`, `RadialGradient`, `GradientMap`, `ChannelCurves`, `Lut3D`, `Exposure`, `SoftClip`, `LensDistortion`, `RowShift`, `DisplacementMap`, `Bilateral`, `SaltAndPepper`, `LumaNoise`, `Spotlight`, `Apply(filter, mask)`, `DustAndScratches`, `PaperTexture`, `Toner`, `DrawSevenSegment`

```csharp
image.Mutate(ctx => ctx
    .Resize(800, 600)
    .BoxBlur()
    .Apply(new Unsharp()));
```

`Apply(filter, amount)` mixes any filter's output with the original (`0` = untouched, `1` = full effect). Seeded filters (`Noise`, `Jitter`, `RowShift` jitter, `SaltAndPepper`, `LumaNoise`, `DustAndScratches`, `PaperTexture`, `Toner`) take `seed:`; the same seed gives the same output on any thread count. `Mutate` / `Clone` also accept a `CancellationToken`.

```csharp
using ChromaFx.Processing.Filters.Effects;
using ChromaFx.Processing.Filters.Normalization;

var lut = Lut3D.FromCube(File.ReadAllText("film.cube"));
var sunset = new ColorGradient(Color.Navy, Color.Orange);

image.Mutate(ctx => ctx
    .ResizeCover(1200, 630)
    .Exposure(0.5f, softClipKnee: 0.8f)
    .Lut3D(lut, amount: 0.7f)
    .GradientMap(sunset, amount: 0.25f)
    .LumaNoise(0.04f, seed: 42));
```

### Masks, lighting, and print textures

`Apply(filter, mask, amount)` limits any same-size filter to a `Mask` (`ChromaFx.Processing.Filters.Overlays`): `Mask.Radial`, `Mask.Linear`, `Mask.Luma`, or `Mask.FromImage`, with `Invert()` to flip. Mask weights come from the unfiltered input. Positions are normalized (0–1) and radii use short-side units, so the same settings fit any resolution.

`Spotlight` brightens a soft pool of light and darkens the falloff around it. With `autoCenter: true` it centers on `ImageAnalysis.EstimateSubject(image)` (`ChromaFx.Processing.Analysis`), a saliency-weighted heuristic that also returns a `Confidence` and, with `skinBoost`, favors skin tones. `DustAndScratches`, `PaperTexture`, and `Toner` (a photocopy look) are seeded and size-independent. `DrawSevenSegment` draws an LCD-style readout (digits, `A`–`F`, `-`, `:`, `.`, `'`) with optional skew and glow. `BitmapFonts.Classic8x8` (a bundled public-domain ASCII 8×8 font) and `BitmapFonts.SevenSegment(height)` plug into `DrawText`.

```csharp
using ChromaFx.Processing.Filters.Overlays;
using ChromaFx.Processing.Filters.Pipelines;

image.Mutate(ctx => ctx
    .Spotlight(0.6f, autoCenter: true)
    .Apply(new GaussianBlur(6), Mask.Radial(innerRadius: 0.25f, outerRadius: 0.6f).Invert())
    .DustAndScratches(0.4f, 0.2f, seed: 7)
    .DrawSevenSegment("'98 12 24", 24, 24, 28, Color.Orange, glow: 0.6f));
```

## Catalog

Base / helper types (`*FilterBase`, `ColorMatrix`, `ConvolutionFilter`, …) are omitted. Resampling kernels are selected via the `ResamplingFilter` enum (concrete kernel types are internal).

| Category | Filters |
|----------|---------|
| Arithmetic | `Add`, `Subtract`, `Multiplication`, `Division`, `Modulo`, `And`, `Or`, `Xor` |
| Binary | `Threshold`, `AdaptiveThreshold`, `NonMaximalSuppression`, `Monochrome` (1-bit Rec. 709 luma; default Atkinson; unreleased on `master`) |
| Color | `Brightness`, `Contrast`, `Gamma`, `Hue`, `Saturation`, `KelvinTint` (Helland illuminant tint; not WB), `Tint` (green↔magenta), `WhiteBalance`, `AutoWhiteBalance` (GrayWorld / WhitePatch), `Alpha`, `BlackWhite`, `Grayscale601`, `Grayscale709`, channel filters (`RedChannel` / `GreenChannel` / `BlueChannel`), `Sepia`, `Kodachrome`, `Lomograph` / `LomographMatrix`, `Polaroid` / `PolaroidMatrix`, color-blindness sims (`Achromatomaly` / `Achromatopsia`, `Deuteranomaly` / `Deuteranopia`, `Protanomaly` / `Protanopia`, `Tritanomaly` / `Tritanopia`) |
| Convolution | `BoxBlur`, `Sharpen`, `SharpenLess`, `Emboss`, `SobelEmboss`, `Prewitt`, `Scharr`, `Kirsch`, `Kayyali`, `Robinson`, `RobertsCross`, `LaplaceEdgeDetection`, `LaplacianOfGaussianEdgeDetector` |
| Drawing | `Line`, `DrawRectangle`, `Ellipse`, `Polygon`, `Polyline`, `FloodFill`, `DrawText` (+ `BitmapFont`, bundled `BitmapFonts.Classic8x8` / `BitmapFonts.SevenSegment`), `DrawSevenSegment` |
| Effects | `Invert`, `Posterize`, `Solarize`, `Pixelate`, `Noise`, `FilmGrain`, `Jitter`, `Replace`, `SinWave`, `Pointillism`, `Turbulence`, `Duotone`, `Colorize`, `MotionBlur`, `ShadowsHighlights`, `OilPaint`, `RowShift`, `SaltAndPepper`, `LumaNoise`, print textures (`DustAndScratches`, `PaperTexture`, `Toner`), YCbCr (`ChromaBleed`, `ChromaNoise`, `LumaSharpen`, `ChromaSubsample`), gradients (`LinearGradient`, `RadialGradient`, `GradientMap` over a `ColorGradient`) |
| Morphology | `Dilate`, `Erode`, `MorphOpen`, `MorphClose` |
| Normalization | `Equalize`, `AdaptiveEqualize`, `StretchContrast`, `Logarithm`, `Gamma`, `Levels`, `Curves`, `ChannelCurves`, `Lut3D` (`.cube` via `Lut3D.FromCube`), `Exposure`, `SoftClip` |
| Overlays | `Blend` (+ `BlendMode`: Normal, Multiply, Screen, Overlay, SoftLight, Lighten, Darken, Add, ColorDodge, ColorBurn, HardLight, Difference, Color, Luminosity; `BlendOverlaySizing`: Stretch / Fit / Cover), `Glow`, `Vignette`, `Spotlight`, `MaskedFilter` (+ `Mask`) |
| Pipelines | `GaussianBlur`, `CannyEdgeDetection`, `EdgeDetect`, `BumpMap`, `NormalMap`, `Polaroid`, `Lomograph` |
| Quantize | `Quantize` — adaptive (`colorCount`) or fixed palette (`IReadOnlyList<Color>`, optional `useLab`, `serpentine`). `DitherMethod`: None, Bayer2x2 / 4x4 / 8x8, BlueNoise, FloydSteinberg, Atkinson, JarvisJudiceNinke, Stucki, Sierra, SierraLite |
| Resampling | `Resize`, `ResizeCanvas`, `Crop`, `Flip`, `Rotate`, `AffineScale` (affine; prefer `Resize`), `Skew`, `Perspective`, `Translate`, `AffineTransformation`, `LensDistortion` (barrel `+` / pincushion `−`), `DisplacementMap`. Kernels via `ResamplingFilter` enum (concrete kernel types are internal). |
| Sharpening | `Unsharp` |
| Smoothing | `Median`, `Kuwahara`, `SnnBlur`, `Bilateral` |

Drawing via fluent API today: `DrawRectangle` / `DrawEllipse` / `DrawLine` / `DrawPolygon` / `DrawPolyline` / `FloodFill` / `DrawText` / `DrawImage`. Fill color alpha is composited; stroke width 1 is Xiaolin Wu AA; thicker strokes use a soft circular brush; ellipse edges are AA’d (polygon fills stay hard-edged). `DrawText` renders a `BitmapFont` loaded from BDF (`BitmapFont.FromBdf`) or a fixed-grid glyph atlas.

`Monochrome(dither?, threshold?, ink?, paper?, strength?, serpentine?)` is the classic 1-bit look: Rec. 709 luma, then ink/paper (defaults black/white). Default dither is Atkinson (Mac 1-bit). `DitherMethod.None` is a hard luma cut; Bayer / blue-noise use a full-range luma threshold (`strength` default 1). Alpha is preserved. `Quantize` to a two-color palette (including Retro `Palettes.Mono2`) is an RGB snap, so bright green can go black. Unreleased on `master` until the next tag.

Full sources: [`Filters/`](https://github.com/chromafx/chromafx/tree/master/src/ChromaFx.Processing/Filters) in the library repo. Visual samples: [filter gallery](./gallery).

## PixelArt package

Opt-in [`ChromaFx.PixelArt`](./packages) is **not** in the meta-package. After `dotnet add package ChromaFx.PixelArt` and `using ChromaFx.PixelArt;`:

| Family | Fluent helpers |
|--------|----------------|
| EPX | `Scale2x`, `Scale3x`, `Scale4x`, `Scale8x` |
| HQX | `Hq2x`, `Hq3x`, `Hq4x` (may blend) |
| cleanEdge | `CleanEdge(scale, lineWidth?, similarThreshold?, highestColor?)` — edge/line reconstruction (default 4×) |
| Eagle | `Eagle`, `SuperEagle` (SuperEagle may blend) |
| SaI | `Scale2xSaI`, `Super2xSaI` (may blend) |
| Rotation | `RotateSprite(degrees, emptyColor?)` — RotSprite (similarity Scale2x → 8×); `CleanEdgeRotate(degrees, emptyColor?, lineWidth?, …)` — cleanEdge sample-through. Both use a 1× AABB canvas, exact cardinal remaps, and opaque-black empty fill by default. |

```csharp
image.Mutate(ctx => ctx.Scale2x());
image.Mutate(ctx => ctx.CleanEdge(4));
image.Mutate(ctx => ctx.RotateSprite(45));
image.Mutate(ctx => ctx.CleanEdgeRotate(45));
```

## Retro package

Opt-in [`ChromaFx.Retro`](./packages) is **not** in the meta-package. After `dotnet add package ChromaFx.Retro` and `using ChromaFx.Retro;`:

| Filter | Fluent helper |
|--------|----------------|
| Netscape 6×6×6 | `WebSafeQuantize(dither?, strength?)` |
| CGA Mode 4 / RGBI / mono | `CgaQuantize(mode, dither?, strength?)` |
| EGA 64-color `00/55/AA/FF` approx (or Adaptive16 = image-frequency 16 of 64) | `EgaQuantize(mode?, dither?, strength?)` |
| VGA 6-bit DAC levels (or Adaptive256 = Mode 13h-style 256 of ~262 144) | `VgaQuantize(mode?, dither?, strength?)` |
| Bad web scale (NN down→up) | `BadWebScale(factor?, webSafe?, dither?, strength?)` |
| Soft bevel (lighten/darken edges) | `Bevel(depth?, style?, expandCanvas?, strength?)` |
| Mode resolution snap | `RetroMode(width?, height?, aspectMode?)` (default 320×200 stretch, nearest-neighbor) |
| Rotated circular-dot halftone | `Halftone(cellSize?, angleDegrees?, strength?)` |
| Horizontal CRT-style scanlines | `Scanlines(strength?, spacing?)` |
| Stylized CRT (barrel + scanlines + bloom + RGB mask + vignette) | `Crt(strength?, curvature?, mask?, scanlineStrength?, scanlineSpacing?, border?)` — OOB barrel fill defaults to opaque black; pass transparent/`Color` for clear or custom bezel |
| Lens flare (hot spot + ghosts) | `LensFlare(centerX?, centerY?, strength?)` |
| Liquid metal chrome | `LiquidChrome(strength?)` |
| Plastic wrap / jelly sheen | `PlasticWrap(strength?)` |
| JPEG macroblock crush | `JpegBlocks(blockSize?, strength?)` |
| Purple fringe / CA look-alike | `ChromaticAberration(amount?, strength?)` |
| Digicam flash glare + cross streak | `CcdBloom(threshold?, radius?, strength?, knee?, relativeRadius?)` |
| Page curl | `PageCurl(amount?, fromRight?)` |
| Twirl / pinch / sphere warp | `Warp(mode?, amount?, radius?, centerX?, centerY?)` |
| Glass lens | `GlassLens(refraction?, radius?, centerX?, centerY?, rim?)` |
| Kaleidoscope | `Kaleidoscope(segments?, centerX?, centerY?)` |
| Vortex tile | `VortexTile(twist?, zoom?, centerX?, centerY?)` |
| Lightning overlay | `Lightning(seed?, strength?, bolts?)` |
| Fractal noise overlay | `FractalNoise(strength?, frequency?, seed?, octaves?)` |
| Plasma | `Plasma(strength?, scale?, time?)` |
| Fire | `Fire(strength?, seed?, cooling?, imageInfluence?)` — demoscene fire; optional `imageInfluence` (0 = classic RNG sparks, 1 = luma-seeded heat) |

Alpha is preserved on palette snaps. Optional ordered dither: Core `OrderedDitherMethod.None` (default), `Bayer2x2`, `Bayer4x4`, `Bayer8x8`, `BlueNoise`; `strength` ~0.3–0.6 is typical (Retro bias scale ~±127.5 at strength 1; read back via `DitherStrength`). Processing `Quantize` uses `DitherMethod` (adds error diffusion: Floyd–Steinberg, Atkinson, JJN, Stucki, Sierra, Sierra Lite) with a milder ordered scale (~±32). `JpegBlocks` is a fun NxN crush, not a DCT codec.

`Palettes` (`ChromaFx.Retro`) has ready-made fixed palettes for Processing `Quantize`: `Ansi16`, `Win16`, `Mac16`, `Cga16`, `Green4`, `Mono2`, `WebSafe216`. For classic 1-bit photos use Processing `Monochrome`, not `Quantize(Palettes.Mono2)`.

```csharp
using ChromaFx.Core.Quantization;
using ChromaFx.Processing.Filters;
using ChromaFx.Retro;
using ChromaFx.Retro.Filters;

image.Mutate(ctx => ctx.WebSafeQuantize());
image.Mutate(ctx => ctx.WebSafeQuantize(OrderedDitherMethod.Bayer4x4, 0.4f));
image.Mutate(ctx => ctx.CgaQuantize());
image.Mutate(ctx => ctx.BadWebScale(0.25f, webSafe: true));
image.Mutate(ctx => ctx.RetroMode(320, 200).Bevel());
image.Mutate(ctx => ctx.Halftone(6, 45f));
image.Mutate(ctx => ctx.Scanlines());
image.Mutate(ctx => ctx.Crt());
image.Mutate(ctx => ctx.ChromaticAberration(3f).CcdBloom());
image.Mutate(ctx => ctx.LensFlare().LiquidChrome(0.8f));
image.Mutate(ctx => ctx.PlasticWrap().JpegBlocks());
image.Mutate(ctx => ctx.Warp(WarpMode.Twirl).PageCurl());
image.Mutate(ctx => ctx.Plasma().Fire(0.7f));
image.Mutate(ctx => ctx.Quantize(16, DitherMethod.Bayer4x4));
image.Mutate(ctx => ctx.Quantize(Palettes.Mac16, DitherMethod.Atkinson, useLab: true));
image.Mutate(ctx => ctx.Monochrome());
```
