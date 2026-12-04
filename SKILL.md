---
name: horizon-ui-refactor
description: 将 horizon-fe 的页面重构为已确认的 V8 浅色功能页视觉语言（色相渐变报头、紧邻统计簇、编号+留白分组、品牌浅染瓦片、HF 式单行页脚、缩放半补偿字号）。当用户要求"按镜像站那套风格/既定设计重构其它页面"或延续该语言做新页面时使用；不用于纯业务逻辑、接口改动、深色主题或营销落地页需求。设计稿先行，用户确认后才改业务代码。
---

# horizon-ui-refactor

把 horizon-fe 其它页面重构成与镜像站 V8 一致的浅色功能页视觉语言。目标产物顺序固定：**静态设计稿 → 用户确认 → 复盘审计 → 业务实现 → 截图验证 → 提交**。跳过确认直接写业务代码是本 skill 明确禁止的（历史上因此被用户两次拒绝提交）。

## 硬约束

- 浅色 only。用户明确否决过深色主题；不做 dark mode。
- 平台是固定 1920×1080 画布整体缩放（`useScreenScale` 只缩不放）。不做响应式断点；宽屏靠**内容列限宽居中留白**（HF 式），不靠放大。
- 数字字体固定 DM Mono（tabular-nums），**不得更换**；设计稿必须加载与实现相同的 woff2，否则回退字体会被误读为"改了字体"。
- 功能页语法：首屏第一排就是内容对象；页头压成报头卡片，不放口号段落。参照 HF models / TUNA / VS Code Marketplace 的密度，不做营销 collage。
- 功能骨架以原型/后端契约为准；V8 只给视觉语法，超出原型的增补（筛选组/下拉/统计/操作按钮等）先列出来问，不默认加。
- 样式全部 Tailwind v4 utility；`@theme` 令牌与 `@font-face` 放 `src/styles/mirror.css` 并由 `index.css` `@import`（见 pitfalls #2/#3）。
- 缩放补偿用**半补偿** `k = sqrt(max(1, 1920/视口宽))`，并同时订阅 `window resize` + `visualViewport resize`（浏览器缩放只触发后者）；大屏 1:1 不变、小屏适度缩小、缩放实时不用刷新（pitfalls #17/#18）。
- 静态装饰 SVG 一律抽离为 `src/assets/<page>/*.svg` 文件、import 后 `<img>` 引用（颜色 baked 为令牌值）；数据驱动的品牌 path 除外（pitfalls #21）。
- 镜像站页头锁定为 `AppHeader` 的 mirror 变体（内容列对齐 + 半补偿字号），作为整页重构基线不再改动；其它页面保持 platform 默认（pitfalls #23）。页头/页脚骨架列全平台统一，禁止按页面参数化列宽。
- 业务代码只在用户确认设计稿后改；提交前跑 eslint + vue-tsc + shoot 截图自查。
- 起前端 dev 服务前先查已有 vite：可用复用、不可用关掉重开（#29）；后端接口连接问题先查 docker 容器是否正确运行（#28）。

## 流程

1. **盘点**：读目标视图/组件/store/样式变量；留基线截图（shoot.mjs）。确认分支：功能代码可能在 dev 而非 main；在用户指定工作树操作。
2. **设计稿**：在 `ui-mockups/<page>/design/` 写自包含静态 HTML（内联 CSS、内联 SVG、本地字体副本），落实 [design-language](references/design-language.md) 的令牌与组件配方；画小样前先读真实 AppHeader/布局形态（platform 变体实为全出血 px-10/88px，不凭记忆画页头）；数据用真实接口快照；无接口时用原型数据归一快照并向用户披露改动。
3. **截图+确认**：shoot.mjs 截整页/首屏，检查清零后把图给用户（Markdown 图片用**正斜杠绝对路径 + ASCII 文件名**，见 pitfalls #8），等确认。未确认不写业务代码。多版比较用 `variant-<x>.html` + 循环截图并逐版说明 tradeoff；选定后先复述一句构图理解再落调整。收到确认后先跑复盘审计（见「复盘审计」），再进实现。
4. **实现**：用项目现有组件/变量/utility 落地，不整段搬小样样式；复用 `assets/mirror-tokens.css` 的令牌与补偿系数写法。
5. **验证**：eslint、vue-tsc、shoot（整页+首屏+三态）；与确认稿逐区比对；整页改版派一轮独立盲审（oil-ui 协议），小改动自查即可。三态可用 `page.route` 拦截强制（pitfalls #22），多宽度 computed-style 探针实证（见优点）；fixed/sticky 交互态另截滚动态 viewport（fullPage 不体现）。
6. **提交**：conventional commit；lint-staged 会自动 eslint+prettier（注意 prettier 会重排 TS 字面量，见 pitfalls #9）。

## 复盘审计（设计确认后自动执行，无需老板提醒）

- 对照：本轮新坑点/关注点逐条核对 pitfalls / design-language / 流程 / 验收，已有记录不重复提。
- 精简折叠：页型特有做法折进对应配方一句；跨页型陷阱才立新条；环境/工具类合并一条；旧条扩一句优先于新条；一次性数据细节与非视觉约定不进 skill。
- 先列后写：增补清单（含折叠/剔除理由）给老板过目，批准才写盘；锚点替换 + 落盘核验。
- 无增量时明说「本轮无需补充」，不为凑清单硬提。

## 与 oil-ui / ui-ux-pro-max 的分工（默认无需手动点名）

- **默认自足**：延续已确认 V8 语言做同平台新页面时，本 skill 自带令牌/配方/间距/字阶/半补偿/坑点，并指向项目内真实素材（`src/assets/fonts/mirror/*.woff2`、`mirrorBrand.ts` 品牌 path、`src/assets/<page>/*.svg`），单用即可复现现有效果。oil-ui / pro-max 自带素材（示例 webp、instrument-serif 字体、CSV 目录）**不是**镜像站观感来源，不必为复现而加载。
- **何时加深（出现才读，不预读）**：
  - 新组件/新视觉决策超出已确认语言（图表、表单、复杂浮层、新动效、全新方向）→ 读 oil-ui 对应 reference（visual-language / motion / media / layout-and-viewport / tools）；评审与 UX 走查按 oil-ui 协议（流程第 5 步已引用）。
  - 需要可检索设计依据（配色/字搭/图标族/图表类型/a11y 细则/vue 栈规则）→ 跑 ui-ux-pro-max `search.py --domain/--stack`；结论落回 design-language 令牌，不直接搬 CSV 原文。
  - 用户明确要比较方向/更有辨识度 → oil-ui 显式探索 / 设计方向。
  - markdown 长文排版硬规则（60–75 字符/行、行高按角色、标题递减）→ better-typography（已装）；结论落回 design-language 文章配方，V8 令牌/字阶不变。
- **素材归属**：观感素材在项目仓库（字体/品牌/SVG），不在任何 skill；skill 只带令牌与指南。新页面缺素材时按 oil-ui media 选/生，落到 `src/assets/<page>/`。
## 踩坑速查

实现前必读 [pitfalls](references/pitfalls.md)：EP 无层 button 规则压 utility、@theme 内 var() 在定义处解析、缩放补偿、字体回退、shoot waitfor/relay、vue 内 no-undef、图片路径/文件名、工作区重置丢未跟踪文件等，均含已验证修复。本轮新增：原生 select 面板不可样式化（#16）、全量补偿小屏显大（#17）、浏览器缩放只触发 visualViewport（#18）、.vue 内 DOM 类型名 no-undef（#19）、字符串 ref / :ref 解包两坑（#20）、SVG 抽文件丢 currentColor（#21）、三态用 route 拦截（#22）、只读工作树/残留服务/无 bundled 浏览器（#23）。本轮再增：prop 撞保留属性（#24）、隐式 grid 撑出右缘（#25）、固定槽仅轮播+右缘统一内边距（#26）、探针合成 alpha+浅染底深钴蓝（#27）、后端先查 docker（#28）、前端服务先查复用/关掉重开（#29）、shoot 哈希 stale+route 时机（#30）、入场动画截图确定性（#31）。本轮新增：安装通道 pnpm store 冲突/github raw 兜底（#32），#23/#27 各扩一句。本轮再增：缩放画布坐标系（#33），#23/#31/#32 各扩一句。

## 优点与已验证做法（沿用）

- **页头变体 prop**：`AppHeader variant="mirror"` 做镜像站变体、platform 默认零回归；内容列居中数学（1920 内居中 max-w 等价于 1840 内容区居中）使页头与正文左缘精确对齐（多宽度实测相等）。
- **自定义 listbox**：button 触发器 + `role=listbox` 面板替代原生 select；用 `focusout` 收起（免全局 click 监听、免 no-undef），键盘 Arrow/Enter/Esc + 外部点击全验证。
- **函数式 ref**：`:ref="setX"` 回调赋值 `.value`，规避 vue-tsc 字符串 ref 报未读、`:ref` 绑 ref 对象被模板解包两坑（#20）。
- **三态 route 拦截**：`page.route` fulfill 500 / `[]` 强制 error/empty，不必停 relay（改进 #7）。
- **多宽度实证**：1920/1440/1280/1152  computed-style 探针（字号/高度/左缘）+ 真实截图，而非目测。
- **右缘对齐探针**：除左缘外量 `getBoundingClientRect().right`（统计簇/搜索按钮/列表操作按钮），多容器横向内边距一致才同线（#26）。
- **确定性真实数据截图**：后端抖动/契约问题时用 `page.route` fulfill 真实接口快照出数据态截图，与 live 直连验证分开跑（#28/#30）。
- **只读工作树协作**：主工作区暂存 + 一次提权复制；复用残留 vite/relay 前先 fetch 模块源码确认服务的是当前工作树（#23）。

## 验收清单

- 首屏第一排内容对象完整可见；报头为渐变卡片而非呆白底。
- 统计簇紧邻（gap 24）；**轮播**活文本有固定槽位防跳动，静态文本自然宽度。
- 报头统计簇、搜索按钮、列表操作按钮右缘对齐（统一横向内边距，实测右缘相等）。
- 分组靠编号+内联细图标+留白（48/24）分层，无重复分隔线、无图标底盒。
- 瓦片：品牌 12% 浅染芯片 + DM Mono 数字 + 新鲜度灯（≥365 天"长期未同步"加粗）+ 底部对数规模条（全页统一 min/max，6% 下限，title 披露）。
- 页脚 HF 式：顶部分隔线 + 56px 单行 + 灰色次要链接（真实路由）。
- 三态（loading/error/empty）统计、文案、pill、计数联动降级。
- 页头与正文内容列左缘对齐（多宽度实测相等）；窗口缩放与浏览器缩放均实时调字号、无需刷新。
- 静态 SVG 均为文件引用，组件内无内联 `<svg>`（数据驱动 path 除外）。
- 对比度：正文/小字 ≥4.5:1；shoot 可读性提示清零（mirror 页头已用 m-muted 达标；platform 页头既有 warning 属平台级另立任务）。
- 文章详情页：铺满骨架列双栏、prose 铺满纸卡内宽（已确认例外）；右栏元信息/目录/相关推荐同级卡头、手动吸顶、超一屏才出滚动条；滚动态截图断言 TOC 高亮正确；页头/正文/页脚逐宽度同缘。