# Migration

ChromaFx removed several Structure.Sketching-era APIs. Prefer `Mutate` / `Clone`, typed encoders, and `ImageFormats`. Removed APIs are not kept as obsolete shims; call sites must update.

| Removed | Use instead |
|---------|-------------|
| `img.Apply(...)` / `img.Apply<T>()` | `img.Mutate(c => c.Invert())` / `c.Apply(filter)` |
| `img.Process(...)` / `ImagePipeline` | `img.Mutate` / `Clone` |
| `ImageOperatorExtensions` (`BrightnessUp`, …) | `Clone`/`Mutate` + context ops |
| `img.Copy()` | `img.Clone()` |
| `img.Save(path)` → `bool` | `void` (throws on failure) |
| `IImageFormat.Encode` → `bool` | `void` (throws on failure) |
| `LoadAnimation(path)` | `Animation.Load(path)` |
| `FormatManager` / `Manager` | `ImageFormats.Register` |
| `IFormat` | `IImageFormat` |
| `ManagedFormats` enum, including `WebP` / `Avif` / `JpegXl` | `ImageFormatKey`. Managed ids stay on `ManagedFormats`. Native ids are `NativeFormats` |
| `FileFormats` (format id holder) | `ManagedFormats` (same members; registry remains `ImageFormats`) |
| `ChromaFx.Processing.Filters.Interfaces.IFilter` | `ChromaFx.Processing.Filters.IFilter` |
| `ResamplingFiltersAvailable` | `ResamplingFilter` in `ChromaFx.Processing.Filters.Resampling` |
| `FilterList.Filters[…]` | `ResamplingFilter` enum on `Resize` / `AffineScale` (fluent `Resize`) |
| `ChromaFx.Core.ExtensionMethods.Extensions` | **internal** helpers — do not depend on them (`FloatExtensions` / `ByteExtensions` are internal) |
| `ChromaFx.Core.Colors.ColorSpaces.*` | `ChromaFx.Core.Colors.*` |
| Public format types as the only API | Prefer `ImageFormats` / typed encoders (built-in `*Format` types are internal) |
| `Temperature` | `KelvinTint` (same Helland math; illuminant tint, not white balance). Pair with `Tint` for green↔magenta. Use `WhiteBalance` / `AutoWhiteBalance` for photographic correction. |

### PixelArt helpers (0.7.0)

| Removed / old | Use instead |
|---------------|-------------|
| `Scale2xHelpers.ApplyPasses(image, passCount)` | Fluent `Scale4x` / `Scale8x` (or `Scale2x` twice/thrice); `PixelArt2xHelpers` removed from public API in **0.8.0** |

### Pre-1.0 batch (0.8.3, unreleased on `master`)

| Removed / old | Use instead |
|---------------|-------------|
| `ChromaFx.Processing.Terminal` / `ChromaFx.Processing.HtmlArt` (in `ChromaFx.Processing` / meta-package) | Opt-in **`ChromaFx.TextArt`** package: `ChromaFx.TextArt.Terminal` / `ChromaFx.TextArt.Html` (add `dotnet add package ChromaFx.TextArt`; namespaces are no longer injected by the meta-package). Type names unchanged |
| Quantizer `Strength` property (obsolete since 0.8.2; Processing `Quantize`, Retro `WebSafeQuantize` / `CgaQuantize` / `EgaQuantize` / `VgaQuantize` / `BadWebScale`) | `DitherStrength` |
| Fluent `CropAspect(w, h)` | `CropToAspect(w, h)` (the name the 0.8.2 docs already used) |

Behavior changes (no source break):

- **Color/ICC:** pixels are sRGB-encoded by contract. Still-image decode now converts matrix/TRC RGB ICC profiles (Adobe RGB, Display P3, …) to sRGB and clears the profile; sRGB profiles are cleared without touching pixels; LUT-based and CMYK profiles round-trip (PNG/JPEG/TIFF/WebP). sRGB/unprofiled images decode byte-identically. New: `ImageMetadata.IccProfile`, `Oklab`/`Oklch` color spaces.

### Additive release (0.8.2)

No removals; defaults reproduce 0.8.1 output.

| Obsolete | Use instead |
|----------|-------------|
| Quantizer `Strength` property (Processing `Quantize`, Retro `WebSafeQuantize` / `CgaQuantize` / `EgaQuantize` / `VgaQuantize` / `BadWebScale`) | `DitherStrength` (same value; ctor `strength:` named argument unchanged) |

### Late break batch (0.8.1)

| Removed / old | Use instead |
|---------------|-------------|
| JPEG encode **4:4:4** chroma (prior default) | Default is now **4:2:0**. Opt into `new JpegEncoder { Subsample = JpegChromaSubsample.Ratio444 }` for prior behavior |
| `GaussianBlur` ≈ 3× `BoxBlur(size)`; fluent float as box size | Real separable Gaussian; ctor/`GaussianBlur(float)` take **sigma** (`radius = ⌈3σ⌉`). Use `BoxBlur` for box blur |

### Final break batch (0.8.0) — 1.0 candidate

| Removed / old | Use instead |
|---------------|-------------|
| `IImageProcessingContext.Greyscale()` | `Grayscale()` |
| `PixelArt2xHelpers` / `PixelArt2xAlgorithm` | Fluent / typed filters (`Scale2x`, `Scale4x`, `Scale8x`, `Eagle`, …) |
| `NativeFormats.JpegXl` | `NativeFormats.Jxl` (id string still `jxl`) |

### Soft-freeze follow-up (0.7.1)

| Removed / old | Use instead |
|---------------|-------------|
| `Rectangle.Top` / `Rectangle.Bottom` | `MaxY` / `MinY` (y increases downward; `MinY` is the smaller edge) |
| `Image.Metadata = …` | `image.SetMetadata(…)` / `ClearMetadata()` |
| `ChromaFx.Processing.Numerics.Distance` | **internal** — use `ColorDifference` / your own metric |
| `AnsiArtOptions` / `HtmlArtOptions` : `TerminalArtOptions` | Inherit `BlockArtOptions` (`UseHalfBlocks` / `BackgroundColor` on the base; `ColorMode` / `WrapInPre` stay on the leaves) |

### Soft-freeze API batch (0.7.0)

| Removed / old | Use instead |
|---------------|-------------|
| `Animation.Delay` / `FrameDelays` | `DelayCs` / `FrameDelaysCs` (GIF centiseconds; 1 = 10 ms) |
| `GetFrameDelay(int)` → `short` | `GetFrameDelayCs(int)` or `GetFrameDelay(int)` → `TimeSpan` |
| `SetFrameDelay(int, short)` / `SetAllFrameDelays(short)` | `SetFrameDelayCs` / `SetAllFrameDelaysCs`; `SetFrameDelay(int, TimeSpan)` |
| `Scale` (affine resampling filter) | `AffineScale` (or fluent `Resize` for general sizing) |
| `IImageProcessingContext.Greyscale()` | `Grayscale()` (alias removed in **0.8.0**) |
| `DecodeLimits.Ensure*` (public) | **internal** — codecs/hosts via first-party friends; apps use `Push` / `Load(..., limits)` |
| `ChromaFx.Processing.Numerics.Random` | **internal** — use `System.Random` in your own code |
| Built-in `BmpFormat` / `PngFormat` / … / `FormatBase` / Native `WebPFormat`… | Prefer `ImageFormats` + typed `*Encoder`s / `IImageFormat` plugins |
| `BellFilter`… / `IResamplingFilter` / `ResamplingKernels` / `Weights` | `ResamplingFilter` enum on `Resize` / `AffineScale` (and fluent `Resize`) |
| `OctreeNode` (+ `Octree.Root` / `ReducibleNodes` / `TrackPrevious`) | **internal** (first soft-freeze batch) |
| `Octree` / `OrderedDither` / `Palette` | **internal** — use fluent `Quantize` / Retro palette filters + `OrderedDitherMethod` |
| `FloatExtensions` / `ByteExtensions` | **internal** |
| `Color.Red`/`Green`/`Blue`/`Alpha` channels | `R` / `G` / `B` / `A` |
| `Color.IntData` | `Packed` |
| `Color.RedColor` / `GreenColor` / `BlueColor` | `Color.Red` / `Green` / `Blue` |
| `Color.Grey*` named colors | `Gray*` (US spelling) |
| Mutable `Color.Add`/`Subtract`/`Multiply`/… | Operators (`+`, `-`, `*`, …) returning new values |
| `implicit Color(string)` / `implicit byte[]` | `new Color("#…")`; no byte[] conversion |
| `Image.Buffer` / public `PixelBuffer` | `GetRowSpan` / `PixelSpan` / `Fill(Color)`; `ReCreate` **internal** |
| `Greyscale709` / `Greyscale601` | `Grayscale709` / `Grayscale601` |
| `Pixellate` | `Pixelate` |
| `Matrix5X5` | `Matrix5x5` |
| `ResizeOptions` | `ResizeAnchor` |
| `Filters.Drawing.Rectangle` | `DrawRectangle` |
| `TerminalCellMetrics` parse/test hooks | **internal** (`ResetCache`, `SetCachedCharacterAspect`, `TryParse*`) |

### 0.6.4 dither renames

| Removed / old | Use instead |
|---------------|-------------|
| `QuantizeDitherMethod` | `DitherMethod` (Processing adaptive `Quantize`) |
| `RetroDitherMethod` | Core `OrderedDitherMethod` (Retro fixed palettes) |

### 0.6.5 filter renames

| Removed / old | Use instead |
|---------------|-------------|
| `Constrict` | `Erode` (fluent was already `Erode`) |
| `Sepiatone` | `Sepia` |
| `XOr` | `Xor` |
| `RedFilter` / `GreenFilter` / `BlueFilter` | `RedChannel` / `GreenChannel` / `BlueChannel` |
| `PolaroidColorMatrix` / `LomographColorMatrix` | `PolaroidMatrix` / `LomographMatrix` (pipelines stay `Polaroid` / `Lomograph`) |
| `MatrixBaseClass` | `MatrixFilterBase` |
| `AffineBaseClass` | `AffineTransformBase` |
| `ConvolutionBaseClass` / `Convolution2DBaseClass` | `ConvolutionBase` / `Convolution2DBase` |
| `ShapeBaseClass` | `ShapeFilterBase` |
| `ProcessingPipelineBaseClass` | `ProcessingPipelineBase` |

```csharp
// Before
img.Apply<Invert>();
img.Save("out.png"); // bool

// After
img.Mutate(c => c.Invert());
img.Save("out.png"); // throws on failure
```

See also [Processing](./processing) and [Formats & encoders](./formats).
