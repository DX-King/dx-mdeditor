# DX-MD Editor

> 一款功能丰富的在线 Markdown 编辑器，纯静态单文件构建，打开即用，无需安装。

**在线体验：** [https://hdvvv.com/dx-mdeditor.html](https://hdvvv.com/dx-mdeditor.html)

---

## 功能总览

![DX-MD Editor Screenshot](https://hdvvv.com/1.png)

### 工具栏

工具栏共 **39 个按钮**，分为 8 组，从左到右依次为：

**文件操作**

| 按钮 | 快捷键 | 说明 |
|------|--------|------|
| 打开 | `Ctrl+O` | 打开本地 `.md` / `.markdown` / `.txt` / `.text` 文件 |
| 保存 | `Ctrl+S` | 保存当前文档到 localStorage |
| 新建 | `Ctrl+N` | 新建空白文档（有未保存内容时会弹出确认） |

**撤销 / 重做**

| 按钮 | 快捷键 | 说明 |
|------|--------|------|
| 撤销 | `Ctrl+Z` | 撤销上一步操作 |
| 重做 | `Ctrl+Y` | 重做已撤销的操作 |

**行内格式**

| 按钮 | 快捷键 | 说明 |
|------|--------|------|
| 粗体 | `Ctrl+B` | 选中文本包裹 `**...**` |
| 斜体 | `Ctrl+I` | 选中文本包裹 `*...*` |
| 下划线 | `Ctrl+U` | 选中文本包裹 `<u>...</u>` |
| 删除线 | — | 选中文本包裹 `~~...~~` |
| 高亮标记 | — | 选中文本包裹 `==...==`，渲染为 `<mark>` |
| 行内代码 | `` Ctrl+` `` | 选中文本包裹反引号 |

**标题**

| 按钮 | 说明 |
|------|------|
| H1 | 切换一级标题前缀 `# ` |
| H2 | 切换二级标题前缀 `## ` |
| H3 | 切换三级标题前缀 `### ` |

**列表 / 引用**

| 按钮 | 快捷键 | 说明 |
|------|--------|------|
| 无序列表 | — | 添加 `- ` 前缀 |
| 有序列表 | — | 添加 `1. ` 前缀 |
| 任务列表 | — | 添加 `- [ ] ` 前缀 |
| 引用 | `Ctrl+Q` | 添加 `> ` 前缀 |

**插入元素**

| 按钮 | 快捷键 | 说明 |
|------|--------|------|
| 链接 | `Ctrl+K` | 插入 `[文本](url)` |
| 图片 | — | 插入 `![alt](url)` |
| 音频 | — | 插入 `<audio>` 标签 |
| 视频 | — | 插入 `<video>` 标签 |
| 嵌入网页 | — | 插入 `<iframe>` 标签 |
| 表格 | — | 插入 3 列 Markdown 表格 |
| 代码块 | — | 插入围栏代码块，自动聚焦语言选择 |
| 分割线 | — | 插入 `---` |

**表情选择器**

| 按钮 | 说明 |
|------|------|
| 表情 | 人脸 / 情绪类 Emoji |
| 手势 | 手部动作类 Emoji |
| 物品 | 物品 / 工具类 Emoji |
| 食物 | 食物 / 饮料类 Emoji |
| 自然 | 动植物 / 天气类 Emoji |
| 符号 | 标志 / 符号类 Emoji |

**视图与工具（右侧对齐）**

| 按钮 | 快捷键 | 说明 |
|------|--------|------|
| AI 智能排版（开发ing） | `Ctrl+Shift+A` | 19 步本地规则引擎，一键规范化 Markdown 格式 |
| 目录大纲 | `Ctrl+Shift+L` | 侧边滑出目录面板，点击标题跳转 |
| 分栏 | `Ctrl+1` | 编辑器 + 实时预览双栏视图 |
| 纯编辑 | `Ctrl+2` | 仅显示编辑器 |
| 纯预览 | `Ctrl+3` | 仅显示预览 |
| 专注模式 | `Ctrl+Shift+F` | 仅高亮当前行，其余行降低透明度 |
| 同步滚动 | — | 编辑器与预览区双向比例同步滚动 |

### 顶部操作栏

位于页面最顶部右侧，共 7 个按钮：

| 按钮 | 快捷键 | 说明 |
|------|--------|------|
| 搜索 | `Ctrl+F` | 在编辑器中查找 |
| 替换 | `Ctrl+H` | 在编辑器中查找并替换 |
| 切换主题 | — | 下拉菜单切换 4 套主题 |
| 导出 | — | 下拉菜单选择导出格式 |
| 模板 | `Ctrl+Shift+T` | 打开模板库，快速插入预设文档 |
| 快捷键 | `?` | 显示完整快捷键面板 |
| 全屏 | `F11` | 切换浏览器全屏模式 |

**主题菜单（4 套）：** 浅色（GitHub 风格）、深色（VS Code 风格）、护眼（暖色调）、Nord（Nord 配色方案）。切换主题会同步更新编辑器、预览区、代码高亮和 Mermaid 图表的配色。

**导出菜单（4 种格式）：**

| 格式 | 快捷键 | 说明 |
|------|--------|------|
| 导出 Markdown | — | 保存为 `.md` 文件 |
| 导出 HTML | `Ctrl+Shift+E` | 自包含 HTML 文档，内联全部样式 |
| 导出 PDF | `Ctrl+Shift+P` | A4 打印优化排版，代码块/表格防分页 |
| 导出长图 | `Ctrl+Shift+I` | html2canvas 2x 高清 PNG 截图 |

导出优先使用 File System Access API 弹出原生保存对话框，不支持时自动降级为浏览器下载。

---

## Markdown 扩展

| 扩展 | 语法 | 说明 |
|------|------|------|
| GFM | 标准 GitHub 风格 | 表格、任务列表、删除线、自动换行 |
| 数学公式 | `$...$` / `$$...$$` | KaTeX 渲染，支持行内与块级 |
| 流程图 | ` ```mermaid ` | Mermaid.js 渲染，主题自适应，SVG 结果缓存（最多 50 条） |
| 代码高亮 | ` ```lang ` | highlight.js，支持 100+ 编程语言 |
| 脚注 | `[^id]` + `[^id]: 定义` | 自动收集并在文末生成脚注区 |
| Callout 提示框 | `> [!NOTE]` 等 5 种 | NOTE / TIP / WARNING / DANGER / IMPORTANT，带图标和中文标签 |
| 高亮标记 | `==text==` | 渲染为 `<mark>` 标签 |
| 上标 / 下标 | `^sup^` / `~sub~` | 渲染为 `<sup>` / `<sub>` |
| Emoji 短码 | `:name:` | 80+ 表情映射，支持自动补全 |
| HTML 嵌入 | `<audio>` `<video>` `<iframe>` `<u>` 等 | 原始 HTML 直通渲染 |

---

## 可视化编辑

- **可视化表格编辑器** —— 预览区表格可直接点击编辑单元格内容，工具栏支持增删行列、设置对齐方式，编辑完成后一键同步回 Markdown 源码
- **图片拖拽缩放** —— 预览区图片右下角出现拖拽手柄，按住可等比缩放，最小宽度 50px

---

## 文件管理

- **多标签页** —— 最多 10 个独立文档标签，各自保存内容、光标位置、文件名和修改状态；有未保存更改的标签会显示标记点
- **标签操作** —— 点击切换标签、`x` 按钮关闭（未保存时弹出确认）、双击标签重命名
- **打开文件** —— 支持 `.md` / `.markdown` / `.txt` / `.text` 格式
- **拖放导入** —— 文件拖入编辑器区域即可加载，带视觉提示
- **剪贴板粘贴图片** —— `Ctrl+V` 直接粘贴剪贴板中的图片为 Base64 内嵌
- **自动保存** —— 每 30 秒自动缓存到 localStorage，页面关闭前自动保存，下次打开自动恢复
- **斜杠命令** —— 编辑器中输入 `/` 弹出可筛选的快速插入菜单（19 种命令：H1–H3、分割线、列表、引用、代码块、表格、Mermaid 流程图、链接、图片、Callout、公式、脚注、高亮标记）
- **自动补全** —— 输入 `:` 触发 Emoji 短码补全，输入 ` ``` ` 触发编程语言补全（28 种语言），`Ctrl+Space` 强制触发

---

## 编辑器能力

基于 CodeMirror 5 构建，支持：

- 行号、代码折叠（gutter 折叠按钮）、当前行高亮
- 自动闭合括号 `autoCloseBrackets`
- 搜索 / 替换对话框、跳转到行
- 删除当前行（`Ctrl+D`）、上下移动行（`Alt+↑/↓`）
- 切换 HTML 注释（`Ctrl+/`，包裹 `<!-- -->`）
- Markdown 列表自动续行（回车键）
- Tab 缩进（2 空格）/ Shift+Tab 反缩进
- 12 种编程语言的语法高亮模式（XML、JavaScript、CSS、HTML、Markdown、Python、Shell、SQL、C-like、Go、Rust、YAML、TOML）

**状态栏：** 行数、字数（中文逐字 + 英文单词计数）、字符数、预估阅读时间（300 字/分钟）、最后保存时间、光标位置（行:列）。双击字数可设置字数目标，进度条实时显示完成百分比。

---

## AI 智能排版（开发ing）

`Ctrl+Shift+A` 一键执行 19 步规范化处理，纯本地规则引擎，不依赖云端 API：

统一换行符为 LF → 保护代码块和行内代码 → 修复标题间距 → 规范列表标记（`*`/`+` → `-`）→ 规范有序列表格式 → 修正任务列表复选框 → 修正引用间距 → 规范分割线 → 清理行尾空白 → 块级元素周围插入空行 → 合并多余空行 → 移除开头空行 → 确保末尾换行 → 还原代码块和行内代码 → 清理代码块周围空行 → 修复标题与正文间距 → 规范表格分隔符对齐。

---

## 主题

4 套精心设计的配色方案，覆盖编辑器、预览区、代码高亮、Mermaid 图表全链路：

- **Light** —— GitHub 风格浅色主题
- **Dark** —— VS Code 风格深色主题
- **Sepia** —— 护眼暖色主题（羊皮纸色调）
- **Nord** —— Nord 配色方案

每套主题覆盖 25+ CSS 变量，切换主题时同步：切换 highlight.js 明/暗样式表、使用对应 Mermaid 主题重新渲染图表（dark/nord 用暗色主题，light/sepia 用默认主题）。主题选择自动持久化到 localStorage。

---

## 视图模式

- **分栏** —— 编辑器 + 实时预览，分割线可拖拽调整比例（15%–85%）
- **纯编辑** —— 仅显示编辑器，最大化写作空间
- **纯预览** —— 仅显示渲染后的预览
- **专注模式** —— 仅高亮当前编辑行（上方一行 50% 透明度），其余行降低透明度，沉浸写作
- **同步滚动** —— 编辑器与预览区双向比例同步，带防递归锁

---

## 快速开始

```bash
# 直接浏览器打开
open dx-mdeditor.html

# 或部署到任意 Web 服务器
# 将 dx-mdeditor.html 和 /js 目录放在同一路径下即可
```

### 目录结构

```
/
├── dx-mdeditor.html                           # 主程序（单文件，~650KB）
│
│   ═══ 内联库（嵌入 HTML，无需额外文件）═══
│
│   [CSS] CodeMirror 5.65.21                    # 编辑器核心样式 + dialog + foldgutter
│   [CSS] highlight.js github-light             # 代码高亮浅色主题
│   [CSS] highlight.js github-dark              # 代码高亮深色主题（暗色主题时启用）
│
│   [JS]  CodeMirror 5.65.21 核心               # 编辑器引擎
│   [JS]  CodeMirror 插件 ×12：
│         ├─ dialog                             # 搜索/替换对话框
│         ├─ searchcursor                       # 搜索光标
│         ├─ search                             # 搜索与替换
│         ├─ jump-to-line                       # 跳转到行
│         ├─ closebrackets                      # 自动闭合括号
│         ├─ continuelist                       # 列表自动续行
│         ├─ foldcode                           # 代码折叠核心
│         ├─ foldgutter                         # 折叠指示器
│         ├─ markdown-fold                      # Markdown 按标题折叠
│         ├─ placeholder                        # 空文档占位符
│         ├─ active-line                        # 当前行高亮
│         └─ simple                             # 简单模式定义工具
│   [JS]  CodeMirror 语言模式 ×13：
│         ├─ xml / htmlmixed                    # XML、HTML
│         ├─ javascript / css                   # JS、CSS
│         ├─ markdown                           # Markdown
│         ├─ python / shell / sql               # Python、Shell、SQL
│         ├─ clike                              # C / C++ / Java / C#
│         ├─ go / rust                          # Go、Rust
│         └─ yaml / toml                        # YAML、TOML
│   [JS]  highlight.js 11.11.1                  # 语法高亮引擎 + 36 种语言
│         ├─ bash / shell                       # Bash、Shell
│         ├─ c / cpp / csharp / java            # C、C++、C#、Java
│         ├─ go / rust / swift / kotlin         # Go、Rust、Swift、Kotlin
│         ├─ python / ruby / perl / lua         # Python、Ruby、Perl、Lua
│         ├─ php / typescript / r               # PHP、TypeScript、R
│         ├─ javascript / json                  # JavaScript、JSON
│         ├─ css / scss / less                  # CSS、SCSS、Less
│         ├─ sql / ini / yaml / graphql         # SQL、INI、YAML、GraphQL
│         ├─ xml / markdown / diff              # XML、Markdown、Diff
│         ├─ makefile / wasm / vbnet            # Makefile、WASM、VB.NET
│         └─ plaintext / objectivec             # 纯文本、Objective-C
│
│   ═══ 目录加载（/js 子目录）═══
│
└── /js
    ├── marked.min.js                          # Markdown 解析引擎
    ├── katex.min.css                          # KaTeX 数学公式样式
    ├── katex.min.js                           # KaTeX 数学公式渲染
    ├── mermaid.min.js                         # Mermaid 图表渲染
    └── html2canvas.min.js                     # 长图导出引擎
```

---

## 快捷键速查

### 文件与编辑

| 快捷键 | 功能 |
|--------|------|
| `Ctrl+O` | 打开文件 |
| `Ctrl+S` | 保存 |
| `Ctrl+N` | 新建文档 |
| `Ctrl+Z` | 撤销 |
| `Ctrl+Y` | 重做 |
| `Ctrl+D` | 删除当前行 |
| `Alt+↑ / ↓` | 上下移动当前行 |
| `Ctrl+/` | 切换 HTML 注释 |
| `Ctrl+G` | 跳转到行 |

### 格式

| 快捷键 | 功能 |
|--------|------|
| `Ctrl+B` | 粗体 |
| `Ctrl+I` | 斜体 |
| `Ctrl+U` | 下划线 |
| `` Ctrl+` `` | 行内代码 |
| `Ctrl+K` | 插入链接 |
| `Ctrl+Q` | 引用 |

### 搜索

| 快捷键 | 功能 |
|--------|------|
| `Ctrl+F` | 搜索 |
| `Ctrl+H` | 替换 |

### 视图

| 快捷键 | 功能 |
|--------|------|
| `Ctrl+1` | 分栏视图 |
| `Ctrl+2` | 纯编辑视图 |
| `Ctrl+3` | 纯预览视图 |
| `Ctrl+Shift+F` | 专注模式 |
| `F11` | 全屏 |

### 工具

| 快捷键 | 功能 |
|--------|------|
| `Ctrl+Shift+A` | AI 智能排版（开发ing） |
| `Ctrl+Shift+L` | 目录大纲 |
| `Ctrl+Shift+T` | 模板库 |
| `Ctrl+Shift+D` | 切换明暗主题 |
| `Ctrl+Space` | 强制自动补全 |
| `?` | 快捷键面板 |

### 导出

| 快捷键 | 功能 |
|--------|------|
| `Ctrl+Shift+E` | 导出 HTML |
| `Ctrl+Shift+P` | 导出 PDF |
| `Ctrl+Shift+I` | 导出长图 |

### 编辑器操作

| 操作 | 说明 |
|------|------|
| `Tab` | 缩进（2 空格） |
| `Shift+Tab` | 反缩进 |
| `Enter` | 自动续行 Markdown 列表 |
| `/` | 斜杠命令菜单 |
| `:` | 触发 Emoji 短码补全 |
| `Ctrl+V` | 粘贴剪贴板图片 |

---

## 浏览器兼容

- Chrome 90+
- Edge 90+
- Firefox 90+
- Safari 15+

> `crypto.subtle` 仅在 HTTPS / localhost 环境可用，HTTP 下自动降级为纯 JS 实现。

---

## License

DX-MD editor Designed & Developed by DX-King  
Copyright All rights reserved © 2026 DX-King · MIT License
