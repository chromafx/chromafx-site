# Formats & encoders

Built-in managed codecs: **BMP**, **PNG**, **JPEG**, **GIF** (including animation), **TGA**, **TIFF** (first page), and **ICO**. Current NuGet line and opt-in packs: [packages](./packages).

## Loading

```csharp
var fromPath = Image.Load("input.png");
var fromBytes = Image.Load(pngBytes);                 // zero-copy when array-backed
var fromMemory = Image.Load(pngBytes.AsMemory());
var fromSpan = Image.Load(pngBytes.AsSpan());         // one pooled copy

var asyncImage = await Image.LoadAsync("input.png");  // async read, sync decode
await using var network = /* non-seekable stream */;
var buffered = Image.Load(network);                   // sync Load buffers if !CanSeek
```

`Animation.Load` / `LoadAsync` mirror the same shapes (path, stream, memory, span, byte[]).

## DecodeLimits

Untrusted input uses process-wide `DecodeLimits.Default` (initially `SafeDefault`: 32M pixels per frame, 128M total animation pixels, 256 MiB input, 16 MiB chunks, 10k frames, 256 JPEG scans). Override per call or with an ambient scope; violations throw `ImageException`. Managed codecs and Native WebP/AVIF/JXL decode/encode honor ambient `MaxPixels` / `MaxTotalPixels` / `MaxFrames` (Native C entrypoints take the same caps).

```csharp
var tight = new DecodeLimits { MaxPixels = 4_000_000, MaxInputBytes = 8 * 1024 * 1024 };
var image = Image.Load(untrustedStream, tight);

using (DecodeLimits.Push(tight))
{
    var batch = Image.Load("batch.png");
}
```

## Saving

```csharp
image.Save("out.jpg", new JpegEncoder { Quality = 85 });
image.Save("out.png"); // extension → registered format
await image.SaveAsync("out.png"); // path: encode to temp then atomic replace

// Path and stream Save accept ImageFormatKey (path encodes to temp then replaces atomically).
image.Save("out.bin", ManagedFormats.Png);
image.Save(stream, ManagedFormats.Png);

// ManagedFormats holds ImageFormatKey ids (bmp/png/jpeg/gif/tga/tiff/ico); registry is ImageFormats.
var bytes = image.ToByteArray(ManagedFormats.Png);
var b64 = image.ToBase64String(ManagedFormats.Png);
```

Path `Save` / `SaveAsync` without a key pick the **last** registered format that accepts the extension (plugins can override built-ins). `Save(path|stream, ManagedFormats.Png)` selects by id: the last registration whose `ImageFormatKey` matches (ordinal-ignore-case) supplies `CreateEncoder`. `ImageFormats.TryGetFormat` still returns the **first** match.

## Typed encoders

Encoders live under `ChromaFx.IO.Encoders` — `JpegEncoder` (`Quality`, `Subsample` default **4:2:0**; use `JpegChromaSubsample.Ratio444` for no chroma downsampling), `PngEncoder`, `BmpEncoder`, `GifEncoder` (also `IAnimationEncoder`), `TgaEncoder`, `TiffEncoder`, `IcoEncoder`.

GIF still/animation encode builds its palette with the shared Core octree quantizer (same algorithm as Processing `Quantize`; the `Octree` type is internal). Transparent-index plumbing stays GIF-specific in IO.

`TgaEncoder` writes uncompressed 32-bit top-left TGA (`.tga`, `.targa`). Decode reads raw and RLE images: 8-bit indexed or greyscale, and 15/16/24/32-bit truecolor, including a bottom-left origin. `TiffEncoder` writes little-endian 8-bit RGBA (`.tif`, `.tiff`); set `Compression` to `TiffCompression.None` (default) or `Deflate`. Decode reads the first IFD only: bilevel, greyscale, palette, or RGB, with optional alpha on greyscale and RGB, 1/4/8 bits per sample, chunky strips or tiles, uncompressed, PackBits, LZW, or Deflate (horizontal differencing on LZW and Deflate). BigTIFF, JPEG-in-TIFF, CMYK, 16-bit, float, and planar images are rejected. `IcoEncoder` writes PNG image(s), each at most 256×256 (`.ico`); use `Encode(stream, images)` for multi-size icons. Decode uses the largest directory entry: a PNG payload, or an uncompressed 1/4/8/24/32-bit BMP plus its AND mask.

JPEG and PNG decode read orientation tag 274 and bake values 1–8 into the pixels, so a phone photo loads upright.

`Image.Metadata` holds optional EXIF (raw TIFF IFD), XMP (opaque bag), and ICC profile bytes (`IccProfile`; never null — use `SetMetadata` / `ClearMetadata` to replace). Still JPEG/PNG/TIFF and Native still WebP/AVIF/JPEG XL populate the bag on decode and write it back with orientation forced to **1** (pixels stay upright). Assign `image.Metadata.Exif` / `Xmp` / `IccProfile` before save to inject (byte arrays clone on get/set). Pixels are sRGB-encoded by contract: matrix/TRC RGB profiles (e.g. Adobe RGB, Display P3) are converted to sRGB on decode and cleared, while LUT/CMYK/malformed profiles pass through untouched until full color management lands. TIFF/WebP/AVIF bake orientation on decode (AVIF also maps lone `irot`/`imir`; JPEG XL uses libjxl’s reorientation). Animated Native encodes stay pixels-only. Typed EXIF models are deferred past 1.0.

## WebP, AVIF, and JPEG XL

Opt-in [`ChromaFx.Native`](./packages) registers WebP, AVIF, and JPEG XL when the package is referenced. Their ids are `NativeFormats.WebP`, `Avif`, and `Jxl` (`webp`, `avif`, `jxl`), not members of `ManagedFormats`. Still and animated IO use `Animation.Load` / `Save` (`Image.Load` → frame 0; typed `IAnimationEncoder` on the Native encoders).

```csharp
using ChromaFx.Native;
using ChromaFx.Native.Encoders;

image.Save("out.webp", new WebPEncoder { Quality = 75 });
var webp = image.ToByteArray(NativeFormats.WebP);
image.Save("lossless.webp", new WebPEncoder { Lossless = true });
image.Save("out.avif", new AvifEncoder { Quality = 60 });
image.Save("out.jxl", new JxlEncoder { Quality = 75 });
var jxl = image.ToByteArray(NativeFormats.Jxl);
image.Save("lossless.jxl", new JxlEncoder { Lossless = true });
var still = Image.Load("photo.avif");
```

`WebPEncoder.Quality` defaults to 75 and is ignored when `Lossless` is set. `AvifEncoder.Quality` defaults to 60. `AvifEncoder.Lossless` writes full-range 4:4:4 with an identity matrix; lossy AVIF is 4:2:0. `JxlEncoder.Quality` defaults to 75. Lossy distance is `(100 - quality) / 10`. `Lossless`, and quality 100, write distance 0. A later `ImageFormats.Register` wins for `Save` by extension and for `NativeFormats.WebP` / `Avif` / `Jxl`. Native binaries ship inside the package for **linux-x64**, **linux-arm64**, **osx-arm64**, **win-x64**, and **win-arm64** (no **osx-x64**). Native ABI tracks the NuGet package version (when building from source, re-run `native/build.sh` after upgrading).

## Plugins

Implement `IImageFormat` / `IAnimationFormat` and give it an `ImageFormatKey`. `Encode` throws on failure (no bool return). `CreateEncoder` defaults to calling `Encode`; override it to return a typed encoder. A plugin can use `new ImageFormatKey("qoi")` without a change to `ChromaFx.IO`. Register your own WebP, AVIF, or JPEG XL plugin after `ChromaFx.Native` if you need to override it. The last registration wins for encode.

## Animation

`Animation` delays are **GIF centiseconds** (1 cs = 10 ms): `GetFrameDelayCs` / `SetFrameDelayCs` / `FrameDelaysCs` / `DelayCs` / `SetAllFrameDelaysCs`. `GetFrameDelay` / `SetFrameDelay` use `TimeSpan` (via `DelayCsToTimeSpan` / `TimeSpanToDelayCs`).

`RepeatCount`: `0` = loop forever, `1` = play once, `N` = play N times. GIF encode writes a NETSCAPE 2.0 block when not `1`.

```csharp
using ChromaFx.Native.Encoders;

var anim = Animation.Load("rings.gif");
await anim.SaveAsync("out.gif");
anim.Save("frame0.png"); // non-animation extension → first frame as still

var webpAnim = Animation.Load("clip.webp");
webpAnim.Save("out.webp", new WebPEncoder { Quality = 75 });
```

GIF and Native WebP/AVIF/JPEG XL all support `Animation.Load` / `Save`.
