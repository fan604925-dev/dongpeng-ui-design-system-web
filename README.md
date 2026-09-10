# 东鹏 UI 视觉设计体系

一个可直接打开的静态组件库文档网站，内容包含品牌基础视觉、通用组件、RTM 首页/列表页/表单页模板。

现已接入东鹏企业汇报 PPT：

- 集团标准 `.pptx` 模板下载
- DP01–DP12 标准版式说明
- 可横向翻页的网页版 PPT 示例
- `dongpeng-ppt-editor` 生成流程与仓库入口

## 使用

直接打开 `index.html`，或在本目录启动任意静态文件服务。

## AI Design Skill 下载

需要在 Codex、WorkBuddy 或支持本地 Skill 的 AI 工具中复用东鹏设计规范时，请从本仓库右侧的 **Releases** 下载 `dongpeng-ui-design-skill-<版本号>.zip`。

该安装包包含 `SKILL.md`、当前 `DESIGN.md`、`assets/brand/` 中的正式 Logo、Prompt 模板和 RTM 示例；它不包含网页源码或课程资料。请不要只复制 `skill/` 文件夹，因为该文件夹在仓库内会引用根目录规范。

## 设计底座

- 品牌主色：`#E61817`
- 中文字体：HarmonyOS Sans SC（系统无此字体时回退到微软雅黑 / 苹方）
- 图标：Lucide，固定 `stroke-width: 2`
- 图标尺寸：行内 `16px`，快捷入口 / 标题旁 `24px`
- 间距网格：`4px`
- 控件高度：`36px`
