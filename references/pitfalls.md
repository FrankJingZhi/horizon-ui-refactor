# 踩坑与已验证修复

1. **流程越界**：设计阶段写业务代码 → 用户拒提交。修复：设计稿（静态 HTML）→ 确认 → 才改 Vue；提交被拒就停手问意图。
2. **@theme 令牌内 var() 不生效**：`--text-x: calc(16px * var(--m-k))` 在 :root 定义处就解析（k=1），继承后补偿失效。修复：calc+var 直接写进 utility class（`text-[calc(16px*var(--m-k))]`），var 在元素上解析。
3. **@theme 未进 Tailwind 图**：mirror.css 仅被组件 JS import 时 utility 不生成。修复：`index.css` 里 `@import 'tailwindcss'; @import './mirror.css';`。
4. **Element Plus 无层规则压 utility**：EP 样式含无层 `button{color:inherit}`，cascade 无层 > 分层 → `text-white` 失效。修复：按钮字色用 important 修饰 `text-white!` / `text-m-muted!`。实测 computed color 验证。
5. **大屏字巨大**：useScreenScale = min(1, w/1920) 只缩不放；为笔记本调大的字阶在 1:1 显形。修复：缩放补偿 k（见 design-language），真实 px 恒定；宽屏另加内容列限宽居中。
6. **设计稿数字"被改字体"**：小样没带 woff2 → 回退 Consolas。修复：小样复制与实现相同字体文件并 @font-face；数字字体 DM Mono 不动。
7. **shoot 截图陷阱**：`waitfor .grid button` 在骨架态无 button 会超时 → 用 `wait 6000`；vite proxy 指向 localhost:80 需临时 relay 转发真实 API（验收用、不进仓库）；截 error 态需停 relay 再恢复。
8. **App 图片不显示**：Markdown 图片反斜杠路径 → 占位灰块；中文/分号文件名也裂。修复：正斜杠绝对路径 + ASCII 文件名副本（ui-mockups/<page>/view/）。
9. **prettier 重排 TS 字面量**：对象键去引号、长字符串换行 → JSON.parse 失败。修复：正则 /(\w+):\s*'([^']*)'/g 解析 mirrorBrand.ts。
10. **vue 内 no-undef**：.vue 里 window/setInterval 报 no-undef（eslint 对 .vue 未关）。修复：逻辑移入 composable .ts。
11. **工作区/分支陷阱**：main 无功能代码（在 dev）；工作区重置会清掉未跟踪 ui-mockups；node_repl 内核闲置重置、写权限随工作区变 → 用 tmp 暂存+复制模式；git 在沙箱内 dubious ownership → 提权。
12. **对比度地板**：灰字 #9aa2ad 2.43:1 不达标 → 次级统一 #646d7c（≥4.5）。shoot 可读性提示要清零（平台 AppHeader 既有 2.65:1 属平台级，另立任务）。
13. **活文本推动布局**：ticker 长度变化挤邻居 → 固定槽 + truncate + title（pro-max Content Jumping，High）。
14. **分层生硬**：每组 border-t + 图标底盒被用户否。修复：留白 48/24 + 编号 + 内联细图标；oil-ui"留白已分开不补线、不每层画线"。
15. **呆白报头**：纯白卡被用户否。修复：色相偏移浅渐变 + 点阵 + 柔光（oil-ui 表面层级用色温/色相）。

16. **原生 select 展开面板不可样式化**：收起态 utility 生效但展开选项是 OS 渲染（蓝底大字），CSS 管不了。修复：自定义 listbox（button 触发器 + `role=listbox` 面板 + `role=option`），V8 白卡样式；键盘 Arrow/Enter/Esc、外部点击关闭。
17. **全量缩放补偿小屏显大**：`k=1920/w` 使真实字号恒定，小屏上文字相对缩小的版面偏大、比平台其它页大一圈，用户评"突兀"。修复：半补偿 `k=sqrt(max(1,1920/w))`；1920 不变、1280 导航 15→12.2px、标题 30→24.5px，向平台密度靠拢又保留可读性。
18. **浏览器缩放只触发 visualViewport resize**：Ctrl±/触控板缩放不触发 window resize，只订阅 window 时 k/scale 停旧值、要刷新。修复：`useScaleCompensation` 与 `useScreenScale` 同时订阅 `window resize` + `window.visualViewport resize`（卸载时对称移除）。
19. **.vue 内 DOM 类型名也 no-undef**（扩展 #10）：不仅 window/setInterval，连类型位置的 `HTMLButtonElement/KeyboardEvent/FocusEvent/HTMLElement/Node` 在 .vue 都报 no-undef。修复：逻辑移入 .ts composable，.vue 只 import 接线。
20. **字符串 ref 报未读 / :ref 绑 ref 被解包**：`ref="x"` 字符串 ref vue-tsc 报 TS6133 未读；改 `:ref="x"` 又因模板自动解包 ref 成元素报 TS2322（null 非 VNodeRef）。修复：函数式 ref `:ref="(el)=>setX(el)"`，回调内 `x.value = el as T`。
21. **SVG 抽文件丢 currentColor**：内联 `stroke=currentColor` 抽成 .svg 用 `<img>` 后不再继承 CSS 颜色。修复：颜色 baked 为对应令牌 hex（各图标色固定）；若需跟随文本色改用 mask-image + `bg-current`。注意 vite 把 <4KB svg 内联成 data URI，`img.src` 尾部是 `svg%3e` 非文件名，用 `complete&&naturalWidth>0` 判断加载。mask 的 url 需加引号 `url("…")`（data-URI 含单引号/空格，无引号 url() 被 CSSOM 静默丢弃、呈实心色块）；模板双引号属性内不能嵌双引号，mask 样式对象在 script 组装后 `:style` 绑定。
22. **三态截图用 route 拦截**（改进 #7）：`page.route('**/xxx', r=>r.fulfill({status:500}))` 强制 error、fulfill `[]` 强制 empty，不必停/恢复 relay，干净可复现。
23. **只读工作树 / 残留服务 / 无 bundled 浏览器**：附加工作树在 writable root 外，写文件/vite/eslint 缓存需提权 → 主工作区暂存 + 一次提权复制；上会话残留 vite(5173)/relay(80) 仍在跑，先 fetch 模块源码确认服务当前工作树再复用；bundled playwright 无 chromium → `executablePath` 指系统 Chrome。另：PowerShell `.Replace` 用 CRLF 匹配 LF 文件会静默失效，先归一 LF。另：createRequire/bundled 路径硬编码旧 WindowsApps 版本号时，运行时升级后先经 `load_workspace_dependencies` 取当前 bundle 路径再写/复用 shoot 脚本。另：prettier 提交时重排缩进/行尾，多行精确锚点静默失败 → 补丁用行级/子串锚点 + LF 归一 + 断言。
24. **prop 名撞 Vue 保留属性**：prop 起名 `slot`，模板 `:slot="x"` 被 `vue/no-deprecated-slot-attribute` 判为 Vue2 废弃 slot 报 error。修复：prop 改名（如 `filterLabel`）+ `:filter-label`；`key/ref/is/slot` 等保留名不做 prop。
25. **隐式 grid 轨道被长内容撑出右缘**：`display:grid` 不写列模板 → 隐式 auto 轨道按 max-content sizing，长描述把卡片撑出内容列、操作按钮挤出视口。修复：显式 `grid-template-columns:minmax(0,1fr)` + 卡片 `min-width:0`；单列列表 grid 也要写。
26. **防抖动固定槽只给真轮播文本；右缘对齐靠统一横向内边距**：210px 固定槽防 Content Jumping 仅用于轮播活文本；静态文本（如检索页“当前筛选”）套固定槽留尾部空白、视觉右缘提前结束 → 去固定槽改 `whitespace-nowrap`。报头横向 padding 与结果卡不一致会使搜索按钮/操作按钮右缘差 ~10px；右缘对齐必须统一各容器横向内边距；边框也计入内缘：报头有 1px 边框而结果卡无时同 padding 仍差 1px → 无边框容器补 `border:1px solid transparent`。
27. **对比度探针要合成 alpha；浅染底文字用深钴蓝**：探针把 `rgba(acc,.08)` 当不透明原色算误报 ratio=1；混白后实测选中态钴蓝文字 ~4.37:1<4.5。修复：探针 0<a<1 先混白；8% tint 浅染底上文字改深钴蓝 `#2f4fd8`（≥4.5），纯白底仍用 m-acc；字母徽章标记色同样是文本节点会被探针扫：品牌中间调（#1a73e8/#0078d4 等）在 12% 浅染底 <4.5，需加深（如 #174ea6/#005a9e）或改图形 path。代码高亮注释色同被探针扫：github-light 默认 `#6e7781` 在 `#f6f8fa` 临界 → 用 note 色 `#5a6472`。
28. **后端连接问题先查 docker 容器，再查代理/残留进程**：本地后端 = docker 容器映射 `127.0.0.1:80`，vite 代理已按此配置。接口失败排查顺序：① `docker ps`/日志确认容器正确运行；② 查残留进程掩盖 docker（旧 relay 抢 `127.0.0.1:80`，specific binding 优先于 docker `0.0.0.0:80`；或代理 `http://localhost` 解析到无人监听 `::1`），netstat PID+进程名定位（com.docker.backend vs node）清掉掩盖者；③ 代理 target 显式 `http://127.0.0.1`（核心配置改动需说明理由）；④ 后端自身 400/500 属后端契约/健康，不在 UI 重构范围，不反向改前端契约去凑。
29. **前端 dev 服务生命周期：先查复用，不可用关掉重开**：起前端前先查是否已有 vite：fetch 模块源码确认服务当前工作树→可用直接复用；不可用（僵尸/旧工作树/全路径 404/绑 [::1] 拒绝 127.0.0.1）先 kill 再重开，不盲目换端口留僵尸。`--strictPort` 报 port in use 但 127.0.0.1 拒绝 = 典型 [::1] 僵尸信号（扩展 #23）。
30. **shoot 哈希导航 stale + route 注册时机**：`page.goto` 到相同 hash URL 不触发重新导航/watch；load 后注册的 `page.route` 拦不到已完成请求 → 三态串态。修复：每态独立新页面、先注册 route 再 goto；数据态 `waitForSelector('article h2')` 等真实结果卡（骨架/状态面板无 h2 不误中）。
31. **入场动画截图确定性 + Tailwind v4 translate/transform 分离**：headless 截图可能抓入场动画初帧（opacity≈0）；小样 `animation … backwards` + hover transform 互相覆盖。修复：截图前 `page.emulateMedia({reducedMotion:'reduce'})`（顺带验证 reduced-motion）。实现侧 v4 `hover:-translate-y-*` 走独立 `translate` 属性、`animate-m-rise` 走 `transform`，可共存不冲突。另：fullPage 截图不触发 `loading=lazy`（内容图塌陷）→ 内容图不加 lazy；loading 态截图用 CDP CPU 节流拉长 mock 延迟窗口确定化。
32. **安装通道**：bundled pnpm 与项目 `packageManager` major 不一致报 `ERR_PNPM_UNEXPECTED_STORE`（store v10/v11）→ 用 `bundled pnpm dlx pnpm@<锁定版>` 执行 add/install，不改全局 store-dir；github.com:443 直连被阻断（raw/api 通道通）时 skills CLI git clone 必失败 → api.github.com contents 列文件 + curl raw.githubusercontent 逐文件 `--retry` 落盘，**落盘后核对文件数**（曾静默落 2/8）；npx 不在 PATH 用 bundled pnpm dlx。另：pnpm store 在沙箱读白名单外 → vue-tsc/vite 沙箱内跑会 TS2307 假报/服务不可达，须沙箱外执行。
33. **缩放画布坐标系**：画布 `transform: scale()` 使 Chromium sticky 偏移换算错误（<1920 必现、1920 不复现）→ 吸顶改滚动监听手动 translateY、按 scale 换算（useCanvasSticky 已验证）；同族：`100vh` 是真实 px、画布内容是局部 px，max-h/探针偏移须除以 scale（否则滚动条提前出现）；入场动画 fill:both 的 keyframe transform 永久覆盖同元素 inline transform → 动画放 wrapper、位移放内层。
