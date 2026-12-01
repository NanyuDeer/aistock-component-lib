# AGENTS.md - aistock-component-lib

> AI 开发助手入口地图。修改前端页面前必读。

## 文档完成状态标记（spec / plan 强制）

> 目的：让后续会话一眼区分「已完成 / 进行中 / 未开始」的 spec，避免重复做或漏做。

1. **文件头状态块**：spec / plan / 执行包 / 未接线清单 / 盘点报告等任务型文档，标题下方必须写：
   - `> 状态：✅ 已完成（YYYY-MM-DD，证据：<测试命令/commit/PR>）`
   - `> 状态：🚧 进行中（已完成 X/Y；下一步：<...>）`
   - `> 状态：⏳ 未开始`
2. **完成即打勾**：每完成一个任务/阶段/清单项，立即在对应标题或列表项后加 `✅`，并补完成日期与证据（命令输出 / commit / PR）。
3. **部分完成**：文件头标 `🚧 部分完成`，正文分「已完成 / 未完成」两段；禁止只改正文不更新文件头。
4. **证据门槛**：没有验证命令输出或可观察状态，不得打 ✅（遵循 `verification-before-completion`）。
5. **废弃项**：标 `❌ 已废弃` + 一行原因，保留历史，禁止直接删除让文档「看起来完成」。
6. **同步**：状态变化时同步更新 `docs/00-文档地图.md` / `CHANGELOG.md`（若该仓库存在）。

## 组件库使用规则

前端（aistock-app-frontend / aistock-frontend）修改页面前，先从组件库找组件：

- 有现成组件 → 直接使用
- 没有 → 找林晓研补充，不要在业务代码里手写

## 仓库结构

| 目录 | 作用 |
|------|------|
| `src/components/` | 组件库本体，每个 .vue 文件是一个组件 |
| `src/styles/variables.scss` | Design Token，所有颜色/字号/间距/圆角变量 |
| `src/index.ts` | 统一导出入口 |
| `dev/` | 本地预览环境（不入组件库导出） |
| `design/` | HTML 设计稿 |

## Design Token

所有颜色、字号、间距、圆角必须用 `src/styles/variables.scss` 中的变量，禁止硬编码。

设计系统参考：`design/FinDesign System · 蓝白金融设计系统.html`

## 组件清单

共 42 个组件，分 8 类（基础/反馈/交互/导航布局/金融业务/数据可视化/金融数据展示/AI对话与媒体）。完整清单见 `README.md`。

新增组件（从 app 前端提取并按设计系统重新设计）：
- 数据可视化：RadarChart、RelationGraph、Sparkline、Gauge、Timeline（纯 SVG 实现）
- 导航布局：NavBar、Footer、TabBar、GlobalChatBar、SubPageCard2、Steps
- 交互金融：Segmented、BottomSheet、ActionSheet、QuoteHeader
- 金融数据展示：Rate、DataTable、IndexCard
- 交互反馈：Modal、Toast、Collapse
- AI 对话与媒体：ChatBubble、StreamingText、AudioPlayer
- 洞见标志组件（洞察之眼系统）：InsightTag、InsightCard

> **注意**：SubPageCard 已弃用（@deprecated），新功能请使用 SubPageCard2。组件选用指南见 `README.md`。

## 组件规范

- 标签：用 `view`/`text`/`image`/`scroll-view`，不用 `div`/`span`/`img`（uni-app 跨端要求）
- 单位：用 `rpx`，不用 `px`
- 事件：用 `@tap`，不用 `@click`（uni-app 跨端要求）
- 类名：统一 `as-` 前缀
- Props：用 `withDefaults(defineProps<{}>(), {})` 写法
- 图标：用 SvgIcon 组件加载 SVG，禁用 emoji
- 样式：`<style lang="scss" scoped>`，首行 `@import '@/styles/variables.scss';`
- A 股涨跌色：红涨绿跌，`$stock-up-color`（红）/ `$stock-down-color`（绿），不要搞反

## 禁止事项

- 禁止使用 emoji 图标
- 禁止用 px 单位
- 禁止用 div/span/img 标签
- 禁止硬编码颜色值
