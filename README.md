# webp

English | [简体中文](README.zh-CN.md)

WebP (`libwebp`) FFI bindings and idiomatic image encoding/decoding wrapper for [Lin](https://github.com/linlang-dev/lin) (`>=0.22.0`), built on `core.ffi` C ABI types, `core.alloc`, and runtime dynamic loading via [`lin-community/dynload`](https://github.com/lin-community/dynload) (`>=0.1.5`).

---

## Features

- **Generated dynamic FFI bindings**: `src/raw.lin` is generated directly from official `libwebp` headers (`headers/webp/types.h`, `headers/webp/decode.h`, `headers/webp/encode.h` via `headers/webp.h`) using `bindgen --mode dynamic`, backed by `dynload.SafeRegistry`, `dynload.LoaderLock`, and `dynload.ResolveCandidates` (migrated in `0.1.3` along with `core.alloc`).
- **RGBA / RGB / BGRA / BGR decoding**: `DecodeRgba`, `DecodeRgb`, `DecodeBgra`, `DecodeBgr` returning `DecodedImage` with automatic `WebPFree` cleanup.
- **Lossy & lossless encoding**: `EncodeRgba`, `EncodeRgb`, `EncodeLosslessRgba`, `EncodeLosslessRgb` plus custom-stride variants (`*WithStride`) and quality validation (`0.0..=100.0`).
- **Header & bitstream inspection**: `GetInfo`, `GetFeatures` (`BitstreamInfo`), `HasWebpMagic`, `DecoderVersion`, `EncoderVersion`.
- **Structured error handling**: `WebpError` with `VP8StatusCode` mapping and pre-FFI dimension/quality/buffer validation.
- **Decode OOM budgets**: Default `DecodeLimit` rejects dimensions over `16384`, pixel counts over `67_108_864`, and decoded buffers over `256 MiB` before calling the C decoder. Use `DecodeRgbaWithLimit` / `DecodeRgbWithLimit` / `DecodeBgraWithLimit` / `DecodeBgrWithLimit` with a custom `DecodeLimit{ maxDim; maxPixels; maxBytes }` to tighten or relax limits; non-positive config values are rejected with `ERR_INVALID_ARGUMENT` and budget violations return `ERR_LIMIT_EXCEEDED`.
- **Zero-copy pixel buffers**: Uses public `List[U8].WithCapacity(n)` + `SetLen(n)` + `slice.AsPtr()` with an explicit `n == 0` guard (no private runtime List ABI). Decoding writes directly into the destination `List[U8]` via `WebPDecode*Into`.
- **Flexible library discovery**: Runtime discovery with `LIN_WEBP_LIB` environment variable override and `LoadLibraryFrom(path)`.

---

## Binding Generation

`src/raw.lin` is generated from [headers/webp.h](headers/webp.h) (including [headers/webp/types.h](headers/webp/types.h), [headers/webp/decode.h](headers/webp/decode.h), and [headers/webp/encode.h](headers/webp/encode.h)) using [`bindgen`](https://github.com/lin-community/bindgen):

```bash
bindgen --mode dynamic \
  --input headers/webp.h \
  --output src/raw.lin \
  --lib webp \
  --libs "libwebp-7.dll,libwebp.so.7,libwebp.7.dylib" \
  --env LIN_WEBP_LIB \
  --allow-prefix WebP,WEBP_,VP8,MODE_ \
  --rename keep
```

---

## Installing libwebp Shared Library

This package loads `libwebp` at runtime. If not already on your system's default library search path, install it or set `LIN_WEBP_LIB`:

### Windows (`libwebp-7.dll` / `webp.dll` / `libwebp.dll`)

- **MSYS2 / UCRT64**: `pacman -S mingw-w64-ucrt-x86_64-libwebp`
- **vcpkg**: `vcpkg install libwebp:x64-windows`
- **Explicit path**:
  ```powershell
  $env:LIN_WEBP_LIB = "C:\path\to\libwebp-7.dll"
  ```

### Linux (`libwebp.so.7` / `libwebp.so`)

- **Debian / Ubuntu**:
  ```bash
  sudo apt-get update && sudo apt-get install -y libwebp-dev
  ```
- **Fedora / RHEL**: `sudo dnf install -y libwebp`
- **Arch Linux**: `sudo pacman -S libwebp`
- **Alpine Linux**: `apk add libwebp`

### macOS (`libwebp.7.dylib` / `libwebp.dylib`)

```bash
brew install webp
```

---

## Quick Start

Requires **Lin `>=0.22.0`**. Add to `lin.toml`:

```toml
[dependencies]
"lin-community/webp" = "^0.1.6"
```

Example:

```lin
import webp

fun Main() -> Unit ! webp.WebpError {
	// Encode a 2x2 RGBA image losslessly and decode it back
	let rgba: List[U8] = [
		255, 0, 0, 255, 0, 255, 0, 255,
		0, 0, 255, 255, 255, 255, 0, 255,
	]
	let encoded = try webp.EncodeLosslessRgba(rgba, 2, 2)
	let info = try webp.GetInfo(encoded)
	let decoded = try webp.DecodeRgba(encoded)
	Println("WebP size: " + I64ToString(info.width as I64) + "x" + I64ToString(info.height as I64))
	Println("Decoded bytes: " + I64ToString(decoded.ByteLen()))
	.Ok(.())
}
```

---

## Decode Limits

```lin
import webp

fun DecodeSmall(data: List[U8]) -> webp.DecodedImage ! webp.WebpError {
	// Reject images larger than 16px in either dimension or 64 pixels total.
	let limit = webp.DecodeLimit{ maxDim: 16; maxPixels: 64 }
	webp.DecodeRgbaWithLimit(data, limit)
}
```

Invalid limits (`maxDim <= 0`, `maxPixels <= 0`, or `maxBytes <= 0`) fail with `ERR_INVALID_ARGUMENT`. Oversized headers are rejected before any native decode call with `ERR_LIMIT_EXCEEDED`.

---

## Development & Testing

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race .
lin bench . --samples 5 --time 200ms
```

- Offline unit tests (constants, error types, magic detection, dimension/quality/buffer validation, library candidate resolution) always run without requiring `libwebp`.
- End-to-end lossless/lossy encoding, header inspection, and decoding tests automatically run whenever `libwebp` is available on the host (or via `LIN_WEBP_LIB`).
- Benchmarks in `src/webp_bench_test.lin` measure the pure-Lin pre-decode hot paths (VP8L header parsing, decode budget validation, and strict rejection of oversized headers, invalid limits, empty input, and undersized encode buffers) and always run without `libwebp`.

---

## License

[Apache-2.0](LICENSE)
