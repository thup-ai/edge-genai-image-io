> **已合并归档**：本引擎已合并进 THUP.AI 开源主力仓库 **[`thup-ai/thup-mcp`](https://github.com/thup-ai/thup-mcp)**（子路径导出：`@thup-ai/mcp/edge-io`），后续维护与更新请移步主力仓。

# `@thup-ai/edge-genai-image-io`

**专为 128 MB 边缘隔离环境（如 Cloudflare Workers）打造的零依赖图像 I/O 工具库：流式提取 64 MB Gemini/OpenAI Base64 JSON 大图（支持自动丢弃 Gemini Thinking 草稿图）+ <300 KB 峰值内存 4K PNG 蒙版流式互转。**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Built by THUP.AI](https://img.shields.io/badge/Production%20Tested-THUP.AI-0f172a)](https://thup.ai)

[English](./README.md) · [简体中文](./README.zh-CN.md)

---

## 解决的两大 128 MB 边缘内存痛点

1. **4K/8K Base64 JSON 爆内存**：Gemini `generateContent` 与 OpenAI `images/edits` 常将 20–64 MB 的 Base64 图像包裹在 JSON 中返回，在 Cloudflare Worker 中直接 `await res.json()` 会立即触发 Error 1102 OOM。更隐蔽的是：**Gemini 思考模型会在 JSON 对象里先输出草稿图 `inlineData`，之后才出现 `"thought": true`**。本库通过字节级 JSON 栈帧解析与 `onReset` 回调，边解码边分片直写 R2 Multipart，并在发现思考草稿后零缓冲回滚丢弃。
2. **4K 蒙版格式互转爆内存**：OpenAI 家族使用透明通道蒙版（`alpha < 255` 可编辑），而 Gemini/扩散编辑接口常要求 8-bit RGB 黑白蒙版（白 255 可编辑、黑 0 锁定）。WASM 解码单张 4K RGBA 蒙版（32.7 MB 原始像素）即可撑爆 128 MB Isolate。本库纯手写 PNG chunk 解析与 5 种扫描行反滤波，结合原生 `DecompressionStream` / `CompressionStream("deflate")` 逐行流式转码，**4K 蒙版转换峰值内存 < 300 KB**；配套多边形扫描线光栅化生成 4K 二值蒙版 **< 128 KB、< 5 ms**。

## 内存对比（4K 场景）

| 操作 | 常规 `json()` / WASM 解码 | `@thup-ai/edge-genai-image-io` |
| :--- | :--- | :--- |
| 提取 40 MB Gemini/OpenAI JSON Base64 写入 R2 | ~140+ MB（**OOM 1102**） | **~8.5 MB** 固定分片缓冲 |
| 丢弃 `"thought": true` 思考草稿图 | 需整图缓存至内存 | 通过 `onReset` **零额外缓冲** |
| `3504×2336` OpenAI 透明蒙版转 RGB 黑白 PNG | ~110–135 MB（**OOM 1102**） | **< 300 KB** 工作内存 |
| 生成 4K 多边形二值选区蒙版 PNG | ~40–90 MB | **< 128 KB**，**< 5 ms** |

## 验证

```bash
bun test
bun run typecheck
```

---

## 线上应用

抽离自 **[THUP.AI](https://thup.ai)** 生产环境 4K/8K 边缘照片修复 Worker。更多视觉与生成式影像工程笔记见 [thup-ai/imaging-engineering](https://github.com/thup-ai/imaging-engineering)。

## 许可协议

MIT © [THUP.AI](https://thup.ai)
