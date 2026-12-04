# V8 设计语言（镜像站已确认版）

来源：2026-11-30 ~ 12-01 镜像站重构，用户逐轮确认。参照产品：huggingface.co/models（页脚/限宽/恒定字号）、mirrors.tuna.tsinghua.edu.cn 与 marketplace.visualstudio.com（功能页密度）、oil-ui《视觉语言》（表面色相偏移、不重复画线、图标粗细跟字重）、ui-ux-pro-max（Content Jumping 固定槽位、Section spacing hierarchy、visual-hierarchy）。

## 令牌（真实 px，1920 画布 1:1 时）

色：
- 页面底 `#f7f8fa`；卡面 `#ffffff`；面板/页脚底可用 `#edf0f4`
- 主文字 `#1c2431`；次级 `#646d7c`；注记 `#5a6472`
- 描边 `#d3d8e0`；发丝线 `#e8ebf0`
- 强调钴蓝 `#3e63f5`；规模条 `#5b7bf7`；正常绿 `#22c55e`；过期琥珀点 `#f59e0b` / 文字 `#a16207`
- 浅染底文字深钴蓝 `#2f4fd8`（8% tint 等浅染底上的文字/选中态，≥4.5:1）；纯白底仍用强调钴蓝
- 报头渐变 `linear-gradient(118deg,#eef4fd 0%,#f6f8fd 46%,#eef6f3 100%)` + 边框 `#e3e9f2`

字（角色固定，数字一律 DM Mono + tabular-nums）：
- h1 30/600/-0.02em；lead 14/1.6；组标题 18/600；瓦片名 16/600；数字 20/500；slug 11；新鲜度 12；统计 12（数值 14/700）；tab 14/500（计数 12）；子组标签 13/600；页脚 13；编号 12
- 中文回退 'PingFang SC','Microsoft YaHei'；拉丁/数字 Instrument Sans + DM Mono（woff2 本地，OFL）

间距/形状：
- 内容列：宽屏 max-w 1600 居中、窄屏 1840；内边距 24
- 报头卡片 radius 16、padding 28/24；瓦片 radius 12、padding 16/18/18、shadow `0 1px 3px rgb(28 36 49 / .06)`
- 组间 48、组头到内容 14、子组间 24、子组标签到网格 10、网格 gap 16（4 列）
- 统计簇 gap 24；**轮播**活文本槽 210px 固定 + truncate + title，静态文本自然宽度（#26）
- 页脚：border-t 发丝线 + 56px 单行 + 链接 gap 24

## 组件配方

- **报头卡片**：渐变底 + `before` 点阵（radial 1px/22px，mask 右半渐显）+ `after` 左上柔光（radial rgba(62,99,245,.10)）；内部内容 `relative`。不用呆白底、不加重阴影。
- **统计簇**：flex 紧邻三项（源数/总量/最近同步），右对齐；**仅轮播活文本**用固定槽防跳动（pro-max Content Jumping），静态文本自然宽度（`whitespace-nowrap`）。**右缘对齐**：统计簇/搜索按钮/列表操作按钮右缘同线，靠统一各容器横向内边距（pitfalls #26）。
- **分组头**：mono 编号 01… + 16px 内联 outline 图标（stroke 1.5、无底盒、accent 色、aria-hidden）+ 标题 + 计数。**不画组间分隔线**（留白已分层）；不给每个标题硬配底盒图标。
- **瓦片**：白卡；品牌芯片 = 品牌色 12% 混白底 + 品牌深色图形（simple-icons CC0 path；无官方素材的国产 OS 用字母徽章兜底）；名称+slug 两行；DM Mono 数字+单位；新鲜度灯+文案（<1h 刚刚 / <24h N 小时前 / <30d N 天前 / ≥30d 日期 / ≥365d "长期未同步 · 日期" 加粗）；底部 5px 规模条 = 全页 log10 归一（6% 下限），title 披露精确值。
- **文本列表卡**（情报/文章等列表页，区别于资源瓦片）：序号 mono 独立左列（固定宽、与标题基线对齐）+ 单列左对齐内容（标题链接→作者/时间/来源 meta→两行摘要→类别浅染标签 + CVE mono 芯片）；标题链接承担原文溯源（hover 钴蓝）。**不套**资源瓦片的品牌芯片/操作按钮/新鲜度灯/规模条。
- **页脚**：HF models 式——border-t + 56px + 左版权/右真实路由链接（灰色，hover 加深）。
- **三态**：loading 骨架 8 瓦片；error 面板+重试；empty 面板+重试/返回全部；统计、lead、pill、tab 计数随状态联动降级（error 时 pill 灰"配置状态未知"）。

## 动效

入场 stagger ≤300ms（30ms/项，450ms ease）；hover -2px+shadow；press scale .98；ticker 4s 间隔/250ms fade（只轮播真实事件）；`prefers-reduced-motion` 全关。不做 scroll-linked、不做装饰循环。

## 缩放半补偿字号

画布只缩不放 → 大屏 1:1 时设计 px 即真实 px。补偿用**半补偿** `k = sqrt(max(1, 1920/视口宽))`（全量补偿会使小屏文字相对版面显大，见 pitfalls #17），scope 根注入 `--m-k`，所有字号/关键间距写 `calc(Npx * var(--m-k))`。**var 必须写在 utility 的 calc 里，不能写进 @theme 令牌值**（见 pitfalls #2）。订阅 `window resize` + `visualViewport resize` 双通道，浏览器缩放实时重算无需刷新（pitfalls #18）。

## 素材与许可

simple-icons@13（CC0）品牌 path；字体 fontsource（OFL）经 jsDelivr 下载（Google Fonts 直连不通）；图标 outline 家族统一 1.5 描边；装饰图标 aria-hidden。

## 资产与页头约定（2026-12-01 用户确认）

- 静态装饰 SVG 抽离为 `src/assets/<page>/*.svg`，组件 import 后 `<img>` 引用；颜色 baked 为令牌值（m-acc #3e63f5 / m-muted #646d7c / error #b3403a）。数据驱动品牌 path（mirrorBrand.ts）除外。见 pitfalls #21。
- 镜像站页头 = `AppHeader variant="mirror"`：内容列与正文同 max-w/px 对齐、字号/高度走 --m-k、配色 m-acc/m-muted/m-hair；锁定为整页重构基线。其它页面 platform 默认不动。
- 排序/筛选下拉用自定义 listbox（MirrorSortSelect + useMirrorSortSelect），不用原生 select。见 pitfalls #16。

## 文章详情页配方（markdown 长文，2026-12-03 用户确认）

- 构图终版（2026-12-04 老板确认）：正文铺满骨架列（页头/报头/正文/页脚同列，骨架列禁止按页参数化）；双栏＝纸卡 1fr + 右栏 320 竖排**同级卡**（元信息含标签/目录/相关推荐，卡头 16/600），右栏手动吸顶（useCanvasSticky）+ 超一屏才出滚动条（max-h=(100vh-24px)/scale）。**prose 铺满纸卡内宽＝已确认例外**（87–123 字符/行，覆盖 60–75 上限，仅情报详情页）。被否：紧凑居中岛、三栏左目录、页头列宽参数化、全宽纸卡居中窄字列。
- prose 字阶（新角色）：正文 16/1.6、h2 24/1.25、h3 18/1.35、报头 h1 30；行宽以**实测 chars/line 60–75** 为准（ch 不可靠：Instrument Sans 65ch≈88 字符/行；探针 = Range.getClientRects 行数÷文本长度，改字号重测；情报详情页铺满内宽为已确认例外，见构图条）；`text-wrap: pretty/balance`；数字/代码 DM Mono。
- 元素：引用块浅染+钴蓝左线；行内代码浅染深钴蓝；代码卡浅底 #f6f8fa + 语言栏 + hljs github-light 色系；表格发丝线 + mono 数字列 + overflow wrapper；figure + 12px 图注；hr 发丝线。
- 管线：markdown-it + DOMPurify（外部情报必消毒）+ highlight.js + @tailwindcss/typography prose 令牌化（`--tw-prose-*` → V8）；不引整编辑器组件。内容图用 `?no-inline` 真实 URL（markdown-it 拒 data: URI；vite dev 小资产 ?url 仍内联）。
- TOC scrollspy 用滚动位置判定（最后一个 top ≤ scrollY+25%vh 的 heading）；IO rootMargin 区间带在锚点跳转/scrollIntoView 后漏命中、高亮不跟随。