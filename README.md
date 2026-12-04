# horizon-ui-refactor

Codex skill：将 horizon-fe 的页面重构为已确认的 V8 浅色功能页视觉语言（色相渐变报头、紧邻统计簇、编号+留白分组、品牌浅染瓦片、HF 式单行页脚、缩放半补偿字号）。

## 流程

静态设计稿 → 用户确认 → 复盘审计 → 业务实现 → 截图验证 → 提交。跳过确认直接写业务代码被明确禁止。

## 结构

- `SKILL.md` — 技能主文件（硬约束 / 流程 / 验收清单）
- `references/design-language.md` — 设计令牌与组件配方
- `references/pitfalls.md` — 踩坑速查（含已验证修复）
- `assets/mirror-tokens.css` — 镜像站设计令牌
- `agents/openai.yaml` — agent 元数据

## 安装

将本仓库内容复制到 `~/.codex/skills/horizon-ui-refactor/` 即可被 Codex 识别。

```powershell
git clone git@github.com:FrankJingZhi/horizon-ui-refactor.git "$env:USERPROFILE\.codex\skills\horizon-ui-refactor"
```
