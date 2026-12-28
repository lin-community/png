# png

> **Deprecated / 已废弃**：`lin-community/png` is retired. Please migrate new and active projects to [**`lin-community/image`**](https://github.com/lin-community/image) (pure-Lin multi-format image codec & SIMD processing). Existing tags stay frozen for compatibility.
>
> `lin-community/png` 已退役；新项目与活跃项目请迁移至 [**`lin-community/image`**](https://github.com/lin-community/image)（纯 Lin 多格式图像编解码与 SIMD 处理库）。现有 tag 保持冻结以兼容历史依赖。

Pure-Lin PNG image encoder and decoder library for the [Lin](https://github.com/linlang-dev/lin) programming language. RFC 1951 DEFLATE, RFC 1950 zlib, and Adler-32 are shared through the published pure-Lin `lin-community/gzip` 0.2.0 package, while chunk CRC-32 uses the zero-allocation `std.hash.Crc32(Slice[U8])` kernel and big-endian fields use `core.bits.ReadU32BE` / `WriteU32BE` (no `std.ffi`/`@Extern`/`@Link`; remains `[pure]`).

纯 Lin 实现的 PNG 图像编解码库，支持常见 8 位色彩类型与全部 5 种扫描行滤波器；RFC 1951 DEFLATE、RFC 1950 zlib 与 Adler-32 委托给已发布的纯 Lin 包 `lin-community/gzip` 0.2.0，chunk CRC-32 直接使用零分配的 `std.hash.Crc32(Slice[U8])`，大端字段读写使用 `core.bits.ReadU32BE` / `WriteU32BE`（无 `std.ffi`/`@Extern`/`@Link`，保持 `[pure]`）。

## Features / 核心特性

- **8-bit PNG Color Types**:
  - Grayscale (`COLOR_GRAY = 0`)
  - RGB (`COLOR_RGB = 2`)
  - Palette / Indexed (`COLOR_PALETTE = 3`) with `PLTE` and optional `tRNS`
  - Grayscale + Alpha (`COLOR_GRAY_ALPHA = 4`)
  - RGBA (`COLOR_RGBA = 6`)
- **All 5 Scanline Filters**: `None (0)`, `Sub (1)`, `Up (2)`, `Average (3)`, and `Paeth (4)` on both decode and encode, plus adaptive `FilterStrategy.Auto` selection.
- **Convenient Pixel Buffer API**: `Image`, `Color`, `NewRGBA`, `NewRGB`, `NewGray`, `NewGrayAlpha`, `NewPalette`, `NewPaletteWithAlpha`, `GetPixel`, `SetPixel`, `GetIndex`, `SetIndex`, `ToRGBA`.
- **Strict Validation**: Verifies PNG signature, chunk structure, IEEE 802.3 CRC-32 per chunk, RFC 1950 zlib header & Adler-32 checksum (including rejecting trailing bytes after the Adler-32 trailer), scanline filter types, palette bounds, critical/ancillary chunk rules, checked IHDR dimension arithmetic, and high-byte-correct 16-bit tRNS samples.
- **Decompression Bomb Limits**: `Inflate`, `ZlibDecompress`, and `Decode` default to a 256 MiB output cap; use `InflateWithLimit`, `ZlibDecompressWithLimit`, and `DecodeWithLimit` for custom caps.
- **Shared Pure-Lin Codec Dependency**: zlib/DEFLATE and Adler-32 delegate to `lin-community/gzip` 0.2.0 via thin wrappers (`Deflate`, `Inflate`, `InflateWithLimit`, `ZlibCompress`, `ZlibDecompress`, `ZlibDecompressWithLimit`, `Adler32`); chunk and public `Crc32Bytes` CRC-32 use `std.hash.Crc32(Slice[U8])` with zero heap allocation. Big-endian chunk fields use `core.bits.ReadU32BE`/`WriteU32BE`, and scanline/IDAT/output buffers are preallocated (`WithCapacity`/`AppendSlice`) with pointer-based specialized filter kernels. Preserves PNG's `PngErrorKind` mapping and decompression limits. No native libraries or FFI.

## Dependencies / 依赖

| Package | Version | Role | Pure-Lin |
| :--- | :--- | :--- | :--- |
| `lin-community/gzip` | `0.2.0` | RFC 1951 DEFLATE / RFC 1950 zlib codec, Adler-32 | Yes (`[pure]`, zero dependencies) |

`png` contains no `std.ffi` / `@Extern` / `@Link` and remains a pure-Lin package; CRC-32 uses `std.hash.Crc32(Slice[U8])`, and its only dependency `gzip` 0.2.0 is pure-Lin and zero-dependency.

## Installation / 安装

Add `lin-community/png` to your `lin.toml`:

```toml
[dependencies]
"lin-community/png" = "0.1.2"
```

Then fetch and build:

```bash
lin fetch
lin build
```

## Usage / 使用示例

```lin
import png

pub fun Main() -> I64 {
	// 1. Create a 2x2 RGBA image
	let img = png.NewRGBA(2, 2)
	_ = img.SetPixel(0, 0, png.Color.Rgba(255 as U8, 0 as U8, 0 as U8, 255 as U8))
	_ = img.SetPixel(1, 0, png.Color.Rgba(0 as U8, 255 as U8, 0 as U8, 255 as U8))
	_ = img.SetPixel(0, 1, png.Color.Rgba(0 as U8, 0 as U8, 255 as U8, 128 as U8))
	_ = img.SetPixel(1, 1, png.Color.Rgba(255 as U8, 255 as U8, 255 as U8, 0 as U8))

	// 2. Encode to PNG bytes (or use png.EncodeFile)
	let bytes = match png.Encode(img) {
		.Ok(b) => b
		.Err(e) => {
			Println("encode error: " + e.ToString())
			return 1
		}
	}

	// 3. Decode back and inspect pixels
	let decoded = match png.Decode(bytes) {
		.Ok(d) => d
		.Err(e) => {
			Println("decode error: " + e.ToString())
			return 1
		}
	}
	match decoded.GetPixel(0, 0) {
		.Ok(c) => Println("pixel(0,0) r=" + (c.r as I64).ToString())
		.Err(e) => Println("pixel error: " + e.ToString())
	}
	0
}
```

## API Overview / API 概览

- **Codec**: `Decode`, `DecodeWithLimit`, `DecodeFile`, `Encode`, `EncodeWithOptions`, `EncodeFile`, `EncodeOptions` (`Default`, `WithFilter`).
- **Color & Image**: `Color` (`Rgba`, `Rgb`, `Gray`, `GrayAlpha`), `Image` (`NewRGBA`, `NewRGB`, `NewGray`, `NewGrayAlpha`, `NewPalette`, `NewPaletteWithAlpha`, `BytesPerPixel`, `GetPixel`, `SetPixel`, `GetIndex`, `SetIndex`, `ToRGBA`), top-level `NewRGBA`, `NewRGB`, `NewGray`, `NewGrayAlpha`, `NewPalette`, `NewPaletteWithAlpha`.
- **Constants & Filters**: `COLOR_GRAY`, `COLOR_RGB`, `COLOR_PALETTE`, `COLOR_GRAY_ALPHA`, `COLOR_RGBA`, `FILTER_NONE`, `FILTER_SUB`, `FILTER_UP`, `FILTER_AVERAGE`, `FILTER_PAETH`, `FilterStrategy` (`None`, `Sub`, `Up`, `Average`, `Paeth`, `Auto`), `PaethPredictor`, `FilterScanlines`, `UnfilterScanlines`.
- **Low-level Helpers**: `Crc32Bytes`, `Adler32`, `Deflate`, `Inflate`, `InflateWithLimit`, `ZlibCompress`, `ZlibDecompress`, `ZlibDecompressWithLimit`.
- **Errors**: `PngError`, `PngErrorKind` (`InvalidSignature`, `InvalidFormat`, `InvalidChunk`, `CrcMismatch`, `UnsupportedFeature`, `CorruptZlib`, `CorruptDeflate`, `InvalidFilter`, `OutOfBounds`, `IoError`).

## Development / 开发与测试

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
```

## License / 许可证

Apache-2.0. See [LICENSE](LICENSE).
