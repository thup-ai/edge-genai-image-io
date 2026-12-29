> **Merged & Archived**: This library has been consolidated into THUP.AI's flagship repository **[`thup-ai/thup-mcp`](https://github.com/thup-ai/thup-mcp)** (`import { extractBase64Image } from "@thup-ai/mcp/edge-io"`). All future updates, issues, and tests live there.

# `@thup-ai/edge-genai-image-io`

**Zero-dependency streaming Base64 JSON image extraction (with automatic Gemini thinking-draft discard) and <300 KB streaming 4K PNG mask transcoding for 128 MB edge isolates.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Built by THUP.AI](https://img.shields.io/badge/Production%20Tested-THUP.AI-0f172a)](https://thup.ai)

[English](./README.md) · [简体中文](./README.zh-CN.md)

---

## Why This Exists

Running 4K/8K generative image APIs inside strict 128 MB V8 isolates (such as Cloudflare Workers) hits two immediate OOM walls:

1. **Multi-megabyte Base64 JSON Responses**: Gemini `generateContent` and OpenAI `images/edits` return 20–64 MB Base64 image payloads wrapped inside JSON. Calling `await response.json()` crashes the isolate (`Error 1102`). Worse, **Gemini thinking models can emit a provisional draft image inside `inlineData` and emit `"thought": true` *after* the Base64 blob in the same JSON object**.
2. **4K Inpainting Mask Format Mismatch**: OpenAI-family endpoints expect transparent alpha masks (`alpha < 255` = editable), while Gemini/diffusion endpoints expect 8-bit binary RGB masks (`255` = editable, `0` = locked). Decoding a single `3504×2336` RGBA mask (32.7 MB raw) through a WASM image library pushes isolate memory past 128 MB.

## Memory Footprint Comparison (4K Payload)

| Operation | Naive / WASM Full Decode | `@thup-ai/edge-genai-image-io` |
| :--- | :--- | :--- |
| Parse 40 MB Gemini/OpenAI JSON Base64 -> R2 | ~140+ MB (**OOM 1102**) | **~8.5 MB** fixed multipart buffer |
| Discard Gemini `"thought": true` draft image | Buffers entire draft in RAM | **Zero extra buffer** via `onReset` |
| Transcode `3504×2336` OpenAI alpha mask -> RGB binary PNG | ~110–135 MB (**OOM 1102**) | **< 300 KB** working memory |
| Rasterize 4K polygon selection mask PNG | ~40–90 MB (Canvas/WASM) | **< 128 KB** RAM, **< 5 ms** |

## Usage

### 1. Stream Gemini / OpenAI Base64 Image Responses Directly to R2

```ts
import { extractBase64Image, R2ChunkWriter } from "@thup-ai/edge-genai-image-io";

const writer = new R2ChunkWriter(env.RESULTS_BUCKET, "results/output.img", {
  httpMetadata: { contentType: "image/jpeg" },
});

const { skeleton, imageBytes, found } = await extractBase64Image(
  upstreamResponse.body!,
  (chunk) => writer.write(chunk),
  2 * 1024 * 1024,
  {
    // If Gemini emits `"thought": true` AFTER `"inlineData"`, abort & reset multipart upload
    onReset: () => writer.reset(),
  },
);

if (found) {
  await writer.close();
} else {
  await writer.abort();
}

// `skeleton` is valid JSON with base64 blobs replaced by "" — safe to inspect finishReason / errors
const meta = JSON.parse(skeleton);
```

### 2. Zero-WASM 4K PNG Mask Validation, Conversion & Polygon Rasterization

```ts
import {
  assertAlphaMaskHasEditablePixel,
  convertAlphaMaskToBinaryRgbPng,
  renderPolygonMaskPng,
} from "@thup-ai/edge-genai-image-io";

// 1) Validate OpenAI-style alpha mask (8-bit or 16-bit RGBA / Grayscale+Alpha, all 5 PNG filters)
await assertAlphaMaskHasEditablePixel(alphaMaskBytes);

// 2) Convert OpenAI alpha mask -> Gemini binary RGB mask (white = editable, black = locked)
const binaryRgbMask = await convertAlphaMaskToBinaryRgbPng(alphaMaskBytes);

// 3) Rasterize a normalized quadrilateral/polygon into an 8-bit grayscale binary PNG mask
const quadMask = await renderPolygonMaskPng(3840, 2160, [
  [0.07, 0.07],
  [0.93, 0.07],
  [0.93, 0.93],
  [0.07, 0.93],
]);
```

## Verification

```bash
bun test
bun run typecheck
```

Requires standard Web Streams (`ReadableStream`, `DecompressionStream`, `CompressionStream`) — supported natively on Cloudflare Workers, Bun, Deno, Node.js 18+, and modern browsers.

---

## Production Usage

Extracted directly from the 4K/8K edge photo-restoration worker powering **[THUP.AI](https://thup.ai)**. Read the accompanying imaging engineering case studies at [thup-ai/imaging-engineering](https://github.com/thup-ai/imaging-engineering).

## License

MIT © [THUP.AI](https://thup.ai)
