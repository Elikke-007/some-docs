# PDF.js 使用教程（Vue 3 + TypeScript）

> 本文以 `pdfjs-dist` 新版 ESM 为例，结合 Vue 3 + Vite + TypeScript。

---

## 1. 基础介绍

### 1.1 PDF.js 是什么

- 由 Mozilla 开源的 **纯 JavaScript PDF 渲染引擎**。
- 通过 npm 包 `pdfjs-dist` 使用，可在浏览器中解析并渲染 PDF 到 `<canvas>` 或现有 UI 中。

### 1.2 核心特性与适用场景

- **跨平台、纯前端**：不依赖浏览器内置 PDF 插件，自由控制样式和交互。
- **可高度定制**：可自定义工具栏、权限、搜索、缩放等复杂交互。
- **Worker 支持**：在 Web Worker 中解析，避免主线程卡顿。
- **典型场景**：管理后台文档预览、在线合同/报表、知识库阅读器、SaaS 文档服务等。

---

## 2. 安装与基础配置

### 2.1 安装（npm / yarn / pnpm）

```bash
npm install pdfjs-dist
# 或
yarn add pdfjs-dist
# 或
pnpm add pdfjs-dist
```

> 新版本已自带 TypeScript 类型，通常无需安装 `@types/pdfjs-dist`。

### 2.2 CDN 引入（快速 Demo）

```html
<script type="module">
  import * as pdfjsLib from "https://cdnjs.cloudflare.com/ajax/libs/pdf.js/5.4.394/pdf.min.mjs";
  pdfjsLib.getDocument("/example.pdf");
</script>
```

实际使用时还需设置 Worker，见下文。

### 2.3 Worker 配置（Vite + ESM，推荐）

```ts
// main.ts 或单独 util
import { GlobalWorkerOptions } from "pdfjs-dist";
import PdfWorker from "pdfjs-dist/build/pdf.worker.mjs?worker";

GlobalWorkerOptions.workerPort = new PdfWorker();
```

> 如果 TS 报错 `Cannot find module '...mjs?worker'`，可在 `env.d.ts` 中补充：
>
> ```ts
> declare module "pdfjs-dist/build/pdf.worker.mjs?worker";
> ```

CDN / 传统 script 方式可使用：

```js
pdfjsLib.GlobalWorkerOptions.workerSrc =
  "https://cdnjs.cloudflare.com/ajax/libs/pdf.js/5.4.394/pdf.worker.min.mjs";
```

---

## 3. 核心功能概览

- **加载与渲染**：`getDocument()` → `PDFDocumentProxy` → `getPage()` → `page.render()`。
- **页面导航**：维护 `currentPage`，通过 `getPage(pageNum)` 切换页。
- **缩放控制**：通过 `viewport = page.getViewport({ scale })` 调整缩放。
- **搜索文本**：使用 `page.getTextContent()` 读取文字并匹配关键字。
- **获取元数据**：通过 `pdf.numPages`、`pdf.getMetadata()` 获取页数、标题、作者等。

下面的完整组件示例会把这些功能串起来。

---

## 4. Vue 3 + TS 实战组件示例

一个可直接使用的 `PdfViewer.vue`，实现：加载、导航、缩放、简单搜索与下载。

```vue
<script setup lang="ts">
import { ref, onMounted, onUnmounted } from "vue";
import { getDocument, GlobalWorkerOptions, type PDFDocumentProxy } from "pdfjs-dist";
import PdfWorker from "pdfjs-dist/build/pdf.worker.mjs?worker";

GlobalWorkerOptions.workerPort = new PdfWorker();

const props = defineProps<{ src: string }>();

const canvasRef = ref<HTMLCanvasElement | null>(null);
const pdfDoc = ref<PDFDocumentProxy | null>(null);
const currentPage = ref(1);
const totalPages = ref(0);
const scale = ref(1.25);
const keyword = ref("");

async function renderPage(pageNum: number) {
  if (!pdfDoc.value || !canvasRef.value) return;
  const page = await pdfDoc.value.getPage(pageNum);
  const viewport = page.getViewport({ scale: scale.value });
  const canvas = canvasRef.value;
  const ctx = canvas.getContext("2d")!;
  const dpr = window.devicePixelRatio || 1;
  canvas.width = viewport.width * dpr;
  canvas.height = viewport.height * dpr;
  canvas.style.width = viewport.width + "px";
  canvas.style.height = viewport.height + "px";
  const transform = dpr !== 1 ? [dpr, 0, 0, dpr, 0, 0] : undefined;
  await page.render({ canvasContext: ctx, viewport, transform }).promise;
  currentPage.value = pageNum;
}

function prevPage() {
  if (!pdfDoc.value) return;
  const p = Math.max(1, currentPage.value - 1);
  renderPage(p);
}

function nextPage() {
  if (!pdfDoc.value) return;
  const p = Math.min(pdfDoc.value.numPages, currentPage.value + 1);
  renderPage(p);
}

function zoomIn() {
  scale.value = Math.min(3, scale.value + 0.25);
  renderPage(currentPage.value);
}

function zoomOut() {
  scale.value = Math.max(0.5, scale.value - 0.25);
  renderPage(currentPage.value);
}

async function downloadPdf() {
  if (!pdfDoc.value) return;
  const data = await pdfDoc.value.getData();
  const blob = new Blob([data], { type: "application/pdf" });
  const url = URL.createObjectURL(blob);
  const a = document.createElement("a");
  a.href = url;
  a.download = "file.pdf";
  a.click();
  URL.revokeObjectURL(url);
}

async function searchFirst() {
  if (!pdfDoc.value || !keyword.value) return;
  const kw = keyword.value.toLowerCase();
  for (let i = 1; i <= pdfDoc.value.numPages; i++) {
    const page = await pdfDoc.value.getPage(i);
    const textContent = await page.getTextContent();
    const full = textContent.items.map((it: any) => it.str).join(" ").toLowerCase();
    if (full.includes(kw)) {
      await renderPage(i);
      break;
    }
  }
}

onMounted(async () => {
  const task = getDocument(props.src);
  pdfDoc.value = await task.promise;
  totalPages.value = pdfDoc.value.numPages;
  await renderPage(1);
});

onUnmounted(() => {
  pdfDoc.value?.cleanup();
  pdfDoc.value?.destroy();
});
</script>

<template>
  <div class="pdf-viewer">
    <div class="toolbar">
      <button @click="prevPage">上一页</button>
      <span>{{ currentPage }} / {{ totalPages }}</span>
      <button @click="nextPage">下一页</button>
      <button @click="zoomOut">-</button>
      <span>{{ (scale * 100).toFixed(0) }}%</span>
      <button @click="zoomIn">+</button>
      <button @click="downloadPdf">下载</button>
      <input
        v-model="keyword"
        placeholder="搜索... 回车跳转"
        @keyup.enter="searchFirst"
      />
    </div>
    <canvas ref="canvasRef" class="pdf-canvas"></canvas>
  </div>
</template>
```

> 使用时：`<PdfViewer src="/example.pdf" />`。

---

## 5. 常见问题与解决方案

### 5.1 跨域（CORS）

- 后端需为 PDF 响应添加 `Access-Control-Allow-Origin` 等 CORS 头。
- 或通过后端代理转发，保持前端只访问同源接口。
- 也可将 PDF 放在项目 `public/` 中，直接同域访问。

### 5.2 Worker 相关告警

- 控制台出现 `Setting up fake worker` 多半是未正确配置 Worker。
- Vite + ESM 环境优先使用 `?worker` 方式（见 2.3），避免在主线程解析。

### 5.3 常见错误

- `getDocument is not a function`：检查导入方式是否为 `import { getDocument } from "pdfjs-dist";`。
- 打开非 PDF 资源：会抛出 `InvalidPDFException`，请确认 URL 返回的是 PDF。

---

## 6. 最佳实践

- 只渲染当前可见页，避免一次渲染大量页面。
- 限制缩放上限（如 3 倍），防止 canvas 过大导致内存占用过高。
- 在组件销毁时调用 `cleanup()` 与 `destroy()` 释放资源。
- 对大文件展示加载中状态与错误提示，改善用户体验。

