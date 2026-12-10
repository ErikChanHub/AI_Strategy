# HTML 图表缩放规则

## 适用范围

生成 `.html` 文件时，只要其中包含**图示类内容**，默认必须支持缩放。包括但不限于：

- 时序图（sequence diagram）
- 流程图 / 泳道图（flowchart / swimlane）
- 架构图、部署图、ER 图、状态机图
- 甘特图、思维导图、依赖图
- 其他由 SVG / Canvas / Mermaid / 手写图形绘制的示意图

> 说明：这些图应按代码生成（SVG / CSS / Mermaid 渲染为 SVG），不视为"生成图片"，与 `AGENT_IMG.md` 的规则不冲突。

## 默认要求

1. **可缩放**：图表区域必须支持放大 / 缩小。
   - 推荐鼠标滚轮缩放，以光标位置为缩放中心。
   - 提供 `+` / `-` / `重置(100%)` 按钮。
   - 可选支持双击放大、触摸双指缩放。
2. **可平移**：放大后可拖拽平移，或至少提供滚动容器。
3. **初始适配**：首次显示时自动 `fit` 到容器宽度（或等比缩放到完整可见），不出现内容被裁切。
4. **边界限制**：缩放范围建议 `0.25x ~ 4x`，并限制平移范围，避免图"跑丢"。
5. **清晰度**：优先使用内联 SVG（矢量），缩放时不糊；避免放大位图。
6. **响应式**：容器使用自适应尺寸，窗口变化时保持可用。
7. **无外部依赖**：缩放逻辑用原生 JS / CSS 实现，默认不引入 CDN 库（如需 Mermaid 等渲染库，允许使用，但缩放交互仍自行实现）。

## 实现约定

- 把每张图包在一个统一容器中，例如：

  ```html
  <figure class="diagram" data-zoomable>
    <div class="diagram-viewport">
      <div class="diagram-stage"><!-- SVG / 图形内容 --></div>
    </div>
    <div class="diagram-toolbar">
      <button data-zoom-in>+</button>
      <button data-zoom-out>-</button>
      <button data-zoom-reset>重置</button>
    </div>
  </figure>
  ```

- 缩放通过 `transform: scale()` + `translate()` 作用在 `.diagram-stage` 上。
- 若页面有多张图，缩放互不影响。
- 工具栏和缩放状态（如当前百分比）应可见、可读。

## 验收标准

- 打开 HTML 后，无需额外操作即可缩放/复位图表。
- 时序图、流程图放大后文字清晰、可平移查看。
- 图不会被永久裁切、溢出或错位。
