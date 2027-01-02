# webp

[English](README.md) | 简体中文

基于 `core.ffi` C ABI 类型、`core.alloc` 与 [`lin-community/dynload`](https://github.com/lin-community/dynload)（`>=0.1.5`）运行时动态加载的 [Lin](https://github.com/linlang-dev/lin)（`>=0.22.0`）WebP (`libwebp`) FFI 绑定与惯用图像编解码封装库。

---

## 特性

- **自动生成的动态 FFI 绑定**：`src/raw.lin` 由 `bindgen --mode dynamic` 直接从官方 `libwebp` 头文件（`headers/webp/types.h`、`headers/webp/decode.h`、`headers/webp/encode.h`，经由 `headers/webp.h`）生成；`0.1.3` 已迁移至 `dynload.SafeRegistry`、`dynload.LoaderLock`、`dynload.ResolveCandidates` 与 `core.alloc`。
- **多格式解码**：支持 `DecodeRgba`、`DecodeRgb`、`DecodeBgra`、`DecodeBgr`，返回 `DecodedImage` 并自动执行 `WebPFree` 释放资源。
- **有损与无损编码**：提供 `EncodeRgba`、`EncodeRgb`、`EncodeLosslessRgba`、`EncodeLosslessRgb` 及其自定义步长变体（`*WithStride`），并校验质量范围（`0.0..=100.0`）。
- **头信息与位流特征查询**：提供 `GetInfo`、`GetFeatures`（`BitstreamInfo`）、`HasWebpMagic`、`DecoderVersion`、`EncoderVersion`。
- **结构化错误处理**：`WebpError` 映射 `VP8StatusCode`，并在进入 FFI 前完成尺寸、质量与缓冲区校验。
- **解码 OOM 预算**：默认 `DecodeLimit` 在调用 C 解码器前拦截边长大于 `16384`、像素总数大于 `67_108_864` 或解码缓冲大于 `256 MiB` 的输入。可通过 `DecodeRgbaWithLimit` / `DecodeRgbWithLimit` / `DecodeBgraWithLimit` / `DecodeBgrWithLimit` 传入自定义 `DecodeLimit{ maxDim; maxPixels; maxBytes }`；非正配置返回 `ERR_INVALID_ARGUMENT`，超限返回 `ERR_LIMIT_EXCEEDED`。
- **零拷贝像素缓冲**：使用公开 API `List[U8].WithCapacity(n)` + `SetLen(n)` + `slice.AsPtr()`（含显式 `n == 0` 保护，不依赖运行时私有 List ABI），通过 `WebPDecode*Into` 直接写入目标 `List[U8]`。
- **灵活的动态库发现**：支持通过环境变量 `LIN_WEBP_LIB` 覆盖库路径，也支持 `LoadLibraryFrom(path)` 显式加载。

---

## 绑定生成命令

`src/raw.lin` 由 [`bindgen`](https://github.com/lin-community/bindgen) 从 [headers/webp.h](headers/webp.h)（包含 [headers/webp/types.h](headers/webp/types.h)、[headers/webp/decode.h](headers/webp/decode.h) 与 [headers/webp/encode.h](headers/webp/encode.h)）生成：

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

## 安装 libwebp 动态库

本包在运行时动态加载 `libwebp`。若系统默认动态库搜索路径尚未包含它，请先安装或设置 `LIN_WEBP_LIB`：

### Windows（`libwebp-7.dll` / `webp.dll` / `libwebp.dll`）

- **MSYS2 / UCRT64**：`pacman -S mingw-w64-ucrt-x86_64-libwebp`
- **vcpkg**：`vcpkg install libwebp:x64-windows`
- **显式路径**：
  ```powershell
  $env:LIN_WEBP_LIB = "C:\path\to\libwebp-7.dll"
  ```

### Linux（`libwebp.so.7` / `libwebp.so`）

- **Debian / Ubuntu**：
  ```bash
  sudo apt-get update && sudo apt-get install -y libwebp-dev
  ```
- **Fedora / RHEL**：`sudo dnf install -y libwebp`
- **Arch Linux**：`sudo pacman -S libwebp`
- **Alpine Linux**：`apk add libwebp`

### macOS（`libwebp.7.dylib` / `libwebp.dylib`）

```bash
brew install webp
```

---

## 快速上手

要求 **Lin `>=0.22.0`**。在 `lin.toml` 中添加：

```toml
[dependencies]
"lin-community/webp" = "^0.1.6"
```

示例：

```lin
import webp

fun Main() -> Unit ! webp.WebpError {
	// 无损编码 2x2 RGBA 图像并解码校验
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

## 解码资源限额

```lin
import webp

fun DecodeSmall(data: List[U8]) -> webp.DecodedImage ! webp.WebpError {
	// 拒绝任一边长超过 16px 或总像素数超过 64 的图像
	let limit = webp.DecodeLimit{ maxDim: 16; maxPixels: 64 }
	webp.DecodeRgbaWithLimit(data, limit)
}
```

非法限额（`maxDim <= 0`、`maxPixels <= 0` 或 `maxBytes <= 0`）会返回 `ERR_INVALID_ARGUMENT`；超限文件头会在调用原生解码前返回 `ERR_LIMIT_EXCEEDED`。

---

## 开发与测试

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race .
lin bench . --samples 5 --time 200ms
```

- 离线单元测试（常量、错误类型、魔数检测、尺寸/质量/缓冲校验、候选库路径解析）无需安装 `libwebp` 即可运行。
- 当宿主机存在 `libwebp`（或设置了 `LIN_WEBP_LIB`）时，自动运行端到端有损/无损编解码与头信息测试。
- `src/webp_bench_test.lin` 中的基准测试覆盖纯 Lin 预解码热路径（VP8L 头解析、解码预算校验以及对超限头、非法限额、空输入和过小编码缓冲的严格拒绝），无需 `libwebp` 即可运行。

---

## 许可证

[Apache-2.0](LICENSE)
