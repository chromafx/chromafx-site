# Text art

Opt-in [`ChromaFx.TextArt`](./packages) renders images as text for terminals and the web. It is **not** in the `ChromaFx` meta-package — add the package and the namespaces yourself:

```bash
dotnet add package ChromaFx.TextArt
```

```csharp
using ChromaFx.TextArt.Terminal;
using ChromaFx.TextArt.Html;
```

## Terminal art

`ChromaFx.TextArt.Terminal` renders images for TUIs (album-art panels, previews), including Sixel (`SixelGraphics.FromImage`) and live cell-aspect probing (`TerminalCellMetrics` → auto `CharacterAspect`). Preferred ladder: Kitty → iTerm2 → Sixel → ANSI → ASCII.

```csharp
// Grayscale ramp (dark terminal)
var ascii = image.ToAsciiArt(new AsciiArtOptions
{
    MaxWidth = 40,
    Invert = true,
});

// Truecolor half-blocks in a fixed 24×12 panel
var ansi = cover.ToAnsiArt(new AnsiArtOptions
{
    MaxWidth = 24,
    MaxHeight = 12,
    SizeMode = TerminalArtSizeMode.Exact,
    BackgroundColor = new Color(0, 0, 0),
});
```

| Option | Notes |
|--------|--------|
| `SizeMode` | `Fit` (default) or `Exact` letterbox (requires both maxima) |
| `CharacterAspect` | `0` = auto: probe cell height÷width (`TerminalCellMetrics`), else `2`; ASCII also ×`AsciiGlyphAspectBias` (1.05); half-block `▀` uses the cell ratio only |
| `UseHalfBlocks` | ANSI only; `▀` with FG+BG (default) or `█` with FG |
| `ColorMode` | ANSI `TrueColor` or `Ansi256` |
| `Invert` / `Characters` | ASCII ramp; Invert also picks black bg when `BackgroundColor` is unset |

For frequent redraws, reuse a `StringBuilder` with `AppendAsciiArt` / `AppendAnsiArt` (or `Write*Art` into an `IBufferWriter<char>`) instead of allocating a new string each time.

Inline images (Kitty / iTerm2 / Sixel):

```csharp
var png = image.ToByteArray(ManagedFormats.Png);
Console.Write(KittyGraphics.FromPng(png, columns: 24, rows: 12));
// or ITerm2InlineImage.FromPng(png, ...)
// or SixelGraphics.FromImage(image, maxWidth: 240, maxHeight: 240)
```

Use `TerminalImageCapabilities.Detect()` to choose a protocol (Kitty → iTerm2 → Sixel → ANSI → ASCII).

## HTML art

`ChromaFx.TextArt.Html` emits the same half-block / full-block grid as ANSI art, but as fixed-width colored HTML (`<pre>` + merged `<span>` CSS colors).

```csharp
var html = image.ToHtmlArt(new HtmlArtOptions
{
    MaxWidth = 48,
    MaxHeight = 24,
    SizeMode = TerminalArtSizeMode.Exact,
});
```

```bash
# from the library repo (github.com/chromafx/chromafx)
dotnet run --project samples/TextArt
```
