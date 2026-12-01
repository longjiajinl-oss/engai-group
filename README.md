# EngAI Group 官网单页

EngAI Group（全球 AI 应用集团）的品牌落地页，单文件 HTML，暗色主题 + 品牌红。

## 文件结构

| 文件 | 说明 |
|---|---|
| `engai-group.html` | 整个页面：HTML + 内联 CSS + 内联原生 JS，共 698 行；无构建、无外部 CDN、无网络请求 |
| `engai-icon-1024.png` | 唯一图片依赖（1024×1024 品牌图标）。页面里 3 处 `<img src="engai-icon-1024.png">` 相对引用，**必须和 HTML 放在同一目录** |
| `preview.png` | 首屏渲染截图（在 Edge / Chromium 里打开本地文件截的） |

## 怎么打开 / 预览

直接双击 `engai-group.html` 用浏览器打开即可（`file://` 就能跑）。

也可以起个本地静态服务：

```bash
cd 本目录
python -m http.server 8080
# 浏览器打开 http://127.0.0.1:8080/engai-group.html
```

## 页面内容（从上到下）

1. **顶部导航**：EngAI 图标 + 字标；产品 / 全球 / 理念 / 联系（锚点跳转）+「开始使用」按钮
2. **首屏 Hero**：图标、「ENGAI GROUP · GLOBAL AI ECOSYSTEM」、主标题「一个引擎 / 无限智能」、副文案、「探索产品」「联系我们 →」
3. **数据带**：120K+ 活跃用户、21 AI 产品、4 全球节点、99.9% 可用性（滚动进入时数字滚动动画）
4. **产品矩阵（#products）**：21 个产品卡片 —— EngAI Bot、MLTV Move、MLTV Video、MV 大师、EngAI Studio、Claudecut、LG 素材平台、EngAI Harness、LY 运营平台、LoongAI、行家 HANGJIA、OpsPilot、OtherMe、何掌柜 Hezhanggui、NVWA 女娲、向钱看、恩宠、第三空间、克隆分身、PaperMind、InvestPilot
5. **全球布局（#global）**：全球节点 / 本地服务
6. **理念（#values）**：智能普惠 / 全球视野 / 产品驱动 三张卡
7. **CTA + 联系（#contact）**：「准备好进入 AI 时代了吗」+ 联系我们
8. **页脚**：logo、栏目链接、版权

## 技术要点（给要改它的 AI）

- **纯静态单文件**：所有 CSS 在 `<style>`，所有 JS 在文件底部 `<script>`；没有框架、没有 `package.json`、无需 npm/build。
- **字体**：系统字体栈（SF Pro Display / Segoe UI Variable / PingFang SC / Microsoft YaHei / system-ui），不加载网络字体。
- **配色**：背景 `#040406`、面板 `#0a0a0d`、品牌红 `#c8102e` / 高亮 `#e01834`、白 `#f1f1f3`、灰 `#87878f` 等，CSS 变量定义在 `:root`。
- **动效**：
  - `#bg-canvas` 星空 + 粒子连线背景（`<canvas>` + `requestAnimationFrame`）；
  - `IntersectionObserver` 驱动 `.reveal` 滚动淡入；
  - 数据带的 `.s-num` 数字滚动（`data-count` 属性）。
- **响应式**：CSS 里有多档 `@media`，窄屏会收导航/调字号/单列。
- **无后端**：联系按钮等是 `href="#"` 占位，没有表单提交、没有接口请求。

## 部署建议

任意静态托管都能放（GitHub Pages / 对象存储 / Nginx）：

- 想根路径直接访问：把 `engai-group.html` 复制或重命名为 `index.html`（图片引用不用改）。
- 图标必须一起上传，保持相对路径。

## 已知限制 / 注意

- 文案里的数据（120K+、99.9% 等）是静态展示文案，不是实时数据。
- 联系入口没有接表单/邮箱；「开始使用」「加入我们」「隐私政策 / 服务条款 / 版权声明」等是 `#` 占位。
- 全页截图工具可能在滚动触发 reveal 之前截到空白区块，逐屏滚动截图或截图前等动画触发。
- 产品名、品牌红、暗色基调、单文件可直接打开这几点是当前的设计约定，改版时建议保留（除非明确要求换品牌）。

## 验证记录

- 2026-12-02 在 Windows 10 + Edge 158 打开 `file:///.../engai-group.html`：图标、字体、星空背景、滚动 reveal、数字滚动全部正常；截图见 `preview.png`。
