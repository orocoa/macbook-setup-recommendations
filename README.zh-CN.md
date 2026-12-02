# MacSetup

Mac 设置与快捷键图解指南。阅读[全部 15 项设置指南](https://macsetup.orocoa.com/guides/)或[项目说明](https://macsetup.orocoa.com/about/)。

[English](./README.md)

一份包含 15 项访达、系统设置、实用工具与快捷操作建议的中英双语可视化交互指南，面向刚拿到新 MacBook、希望手动调整使用习惯的用户。每项建议都会说明发生什么变化、在哪里找到、如何手动修改，以及如何恢复原来的行为。

## 直接使用

[打开 MacSetup](https://macsetup.orocoa.com/)

[旧网址](https://macsetup.kai-nex.com/) · [迁移已保存的进度](https://macsetup.kai-nex.com/progress/to-orocoa/)

[![打开指南](https://img.shields.io/badge/指南-macsetup.orocoa.com-0A7EA4)](https://macsetup.orocoa.com/)

![MacSetup：访达路径栏的设置说明与前后对比示意](docs/preview-guide-zh-CN-20261108.webp)

无需下载或安装，建议直接在 MacBook 的浏览器中打开。

## 产品案例与个人贡献

这是由 [KAI](https://github.com/orocoa) 独立完成、使用 AI 工具辅助开发的项目。我负责问题定义、内容结构、双语交互、实现推进、验证与发布；独立完成指项目整体责任，不表示每一行代码都未经 AI 辅助。

目标是把分散的设置建议变成能理解、能执行、能恢复的指南。我选择静态页面和本地清单，因为核心任务是清晰的说明与操作记录，不需要账号或模型调用。勾选只代表用户已处理该建议，不代表网站检测或修改了系统设置。

目前已交付 15 条双语建议、公开网页及数据/存储检查；尚未建立广泛用户研究或新手效率提升指标。下一步可以观察新 Mac 用户能否独立找到、理解并完成一项设置。该项目展示产品交付和信息设计，开发使用 AI 辅助，应用本身没有 AI 功能。

## 包含什么

- 15 项建议：4 项访达、9 项系统设置、1 项独立工具推荐和 1 项内置快捷操作建议。
- 简体中文和英文内容，可在界面中切换。
- 搜索用户可见的设置内容，包括标题、说明、路径和操作步骤。
- 白纸黑线网格与适应视口高度的 Master–Detail 布局。两栏独立滚动；切换条目保留左栏位置，右栏回到标题。窄屏改为上下两块独立滚动区域。
- 固定顶部语言切换和底部说明，搜索栏保持可见；恢复说明点击 + 向下展开。
- 使用浏览器 Local Storage 保存的逐项清单。
- 修改前后说明、手动路径、操作步骤、恢复方法和来源链接。
- 静态 JSON 内容；不包含账号、数据库、API、云同步或后端。

## 不会做什么

本指南不会检测 macOS 当前状态，也不会修改任何 macOS 设置。所有系统变更都由用户在访达或系统设置中手动完成。

清单只记录一项建议是否已经处理。勾选既可以表示已经修改，也可以表示阅读后有意保留原状态。清单不能证明 macOS 的真实设置状态。

## 通过 HTTP 本地预览

页面使用 `fetch` 加载 JSON 文件，因此应通过本地 HTTP 服务器预览，而不是使用 `file://` 直接打开 `index.html`。

在本目录运行：

```bash
node scripts/build-site.mjs
python3 -m http.server 4177 --bind 127.0.0.1 --directory .makers/site
```

然后打开：

<http://127.0.0.1:4177/>

如果 macOS 安全设置允许，也可以双击 `run.command`。

## 来源与编辑边界

每项建议都包含一个或多个来源链接，主要来自 Apple 支持或《Mac 使用手册》。这些来源用于支持 macOS 功能行为、使用条件和设置位置。

部分数值和工作流是本指南的编辑建议，并非 Apple 默认设置。例如，推荐的触控板速度只是本指南提供的起点；触发角拖移文件是对多个系统功能进行人工测试后形成的组合用法。内部编辑记录保存在 JSON 中，但不会呈现为 Apple 官方结论。

Mos 条目属于独立 App 推荐，不是 macOS 设置，也不代表 Apple 推荐。Mos 需要辅助功能权限来处理鼠标输入，因此指南会先解释权限用途，再引导用户决定是否授权。

网站的视觉内容是原创 HTML/CSS 概念示意和 SVG 图，不是系统截图。历史参考图片保留在 Git，但由构建白名单排除在 Makers 发布包之外；`_config.yml` 仅保留作历史 GitHub Pages 配置。其他再分发仍需遵循 [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md)。

## 数据检查

准备当前版本的 Node.js 运行环境，然后运行：

```bash
npm test
```

对应的底层命令是：

```bash
node tests/validate-data.mjs
node --test tests/storage.test.mjs tests/search.test.mjs tests/progress.test.mjs
```

测试会检查两种语言的数据文件、必填字段、唯一 ID、来源 URL、视觉类型、引用资产，以及中英文内容的结构一致性。测试不能证明每项建议在所有 Mac 或 macOS 版本上都完全正确。

偏好测试还覆盖语言恢复、URL 优先级、已有勾选记录兼容，以及浏览器存储不可用或内容损坏时的安全降级。发布版沿用 `mac-setup-completed-v1` 和 `mac-setup-language-v1`，同一来源的已有记录继续有效。

## 已知限制

- 本指南面向近期 macOS，不记录早期版本的设置路径。
- 设置名称、位置和行为可能因 macOS 版本、Mac 型号、连接硬件、系统语言或账户配置而不同。
- 个人推荐不是统一默认值，不一定适合所有工作流。
- 第三方工具可能需要额外权限，拥有独立许可证，并会在 macOS 之外持续更新；安装前应检查当前版本与权限需求。
- Local Storage 只属于当前浏览器，不提供账号同步、备份，也不能确认真实系统状态。
- 当前版本尚未进行广泛用户研究，也没有完整的跨浏览器兼容矩阵。
- Apple、Adobe 或用户提供的参考资产仍受各自权利约束，不包含在 MIT License 中。
- 原创代码与文档采用 MIT License；第三方名称、商标、截图和参考资产不包含在该授权中，详见 `THIRD_PARTY_NOTICES.md`。

## 项目结构

```text
index.html                  界面结构
styles.css                  视觉样式、动效与减少动态效果的替代呈现
app.js                      数据加载、语言、搜索、路由与状态
data/settings.json          简体中文设置建议
data/settings.en.json       英文设置建议
grid-motion.js              黑色网格线切换动画
visuals.js / visuals.css     概念示意与交互演示
ui-text.js                  双语界面文案
assets/original/            发布网站使用的原创 SVG
assets/                     保留的历史参考资产
_config.yml                 Pages 构建排除历史参考图
tests/validate-data.mjs     静态数据检查
tests/storage.test.mjs      语言偏好与存储失败回归测试
tests/search.test.mjs      短词与双语搜索回归测试
run.command                 本地预览辅助脚本
THIRD_PARTY_NOTICES.md      资产来源与再分发说明
```

## 贡献方向

有价值的贡献包括：近期 macOS 路径修正、更清楚的修改与恢复步骤、可靠的一手来源、中英文术语修正、无障碍视觉说明，以及可复现的用户测试发现。

除非经过验证的产品需求确实需要，否则不要引入框架、后端、账号系统、数据库或 AI 功能。

## 独立项目声明

这是一个独立项目，不是 Apple 官方产品，与 Apple Inc. 不存在隶属、认可、背书或赞助关系。Apple、Mac、MacBook、macOS、访达及相关商标和界面资产归各自权利人所有。



## 独立部署

正式地址：https://macsetup.orocoa.com/ 。Makers 从 main 执行 `node scripts/build-site.mjs`，输出 `.makers/site`。无运行依赖；指南数据更新后执行 `python3 scripts/generate-guides.py`，再测试和构建。源码、测试、历史资料与资源缓存不会发布。旧站进度可从 `/progress/` 明确确认后导入，原记录保留。
