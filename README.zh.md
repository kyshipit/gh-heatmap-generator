🌐 语言: **中文** | [English](README.md)

# GitHub 贡献图模拟器

> **在线体验 (Live Demo)**: [https://kyshipit.github.io/gh-painter/](https://kyshipit.github.io/gh-painter/)

一个用于学习和可视化模拟 GitHub 贡献图的、教育性开源 Web 工具。

## 使用声明

- 本项目仅用于教育和研究目的。

- 本工具的主要目标是帮助开发者理解 GitHub 计算和显示贡献热力图（例如如何处理 AuthorDate、CommitDate、时区和空提交）的底层机制。

- 我们不鼓励也不支持使用本工具伪造虚假简历、误导雇主或人为夸大开发者的声誉。

- 使用本工具即表示你同意：你对自己的使用行为承担全部责任。我们公开邀请 GitHub 安全与工程团队审查本项目，并在其认为必要时修补其贡献计算逻辑中的任何底层漏洞。

## 假提交无效

许多开发者尝试使用类似 `git commit --date="..."` 的简单脚本来生成虚假的贡献图。然而，这些提交通常无法在他人可见的公开贡献图上显示。本工具针对三个主要失败点进行处理：

- **空提交（`--allow-empty`）**：GitHub 的公共 API 会积极过滤掉零文件差异的提交。

- **时区偏移**：指定日期时不带时间（或默认使用 `00:00:00`）可能会因 UTC 偏移计算而把贡献块移到前一天或后一天。

- **双时间戳**：Git 同时维护 AuthorDate 和 CommitDate。如果二者不同步，GitHub 的公共缓存系统可能会忽略历史日期。

## 功能

- **零配置在线使用**：无需下载任何代码，直接访问 [Live Demo](https://kyshipit.github.io/gh-painter/) 即可在浏览器中快速使用。
- **可视化界面**：可点击的 7×53 网格，轻松绘制并可视化你想要的贡献图。
- **真实数据拉取**：只需输入 GitHub 用户名，即可一键获取指定年份的真实贡献热力图，并直接渲染到本地网格中。**（注：此功能依赖 `corsproxy.io` 跨域代理，需在界面填入免费申请的 API Key）**
- **API Key 本地记忆**：你只需在输入框中填入一次 `corsproxy.io` 的 API Key，浏览器会自动将其保存在本地，下次打开网页无需重复输入。
- **右键快捷擦除**：左键点击循环切换提交次数（0-4），右键点击可直接清空该方格，修改更高效。
- **精准月份对齐**：实时渲染月份标签，使其与所跨越的周完美对齐并居中。
- **智能脚本生成**：使用原生函数和 for 循环生成高度优化的 Bash 脚本，使输出简洁易读。
- **时区安全**：将生成日期硬编码为 `T12:00:00`，以安全绕过不同平台上的 UTC 边界问题。
- **真实差异**：生成会修改占位文件 `activity.txt` 的脚本，确保提交被 GitHub 公共 API 计为“真实”贡献。
- **自动深色/浅色模式**：用户界面自动适配操作系统的配色方案（GitHub 浅色/深色主题）。
- **一键清空**：使用“Clear Graph”（清空图表）按钮轻松重置整个图表，重新开始。

<div align="center">
  <img src="assets/preview-dark.png" width="48%" alt="Dark Mode" />
  <img src="assets/preview-light.png" width="48%" alt="Light Mode" />
</div>


## 使用方法

**方式一：在线直接使用（推荐）**
1. **最快用法**：直接打开 [在线体验链接](https://kyshipit.github.io/gh-painter/)，填入你的 API Key 即可开始。
2. 左键点击网格选择日期和提交强度，右键点击清空。
3. 点击 “Generate Git Commit Commands”，然后复制生成的 Bash 脚本。

**方式二：本地运行与修改**
如果你想下载源码在本地运行：
1. 克隆此仓库或下载源文件（`index.html`、`style.css`、`app.js`）。
2. 在任意现代浏览器中打开 `index.html`（无需本地服务器或 Node.js）。
3. 从下拉菜单中选择目标年份。
4. **获取 API Key**：前往 [corsproxy.io](https://corsproxy.io/) 免费注册一个账号，复制你的专属 API Key。
5. **拉取真实数据**：在顶部输入框填入你的 GitHub 用户名和 API Key，点击 **Fetch Real Data** 按钮。（你也可以跳过这步，直接手动点击网格绘制）。
6. **手动微调**：**左键点击**网格选择日期和提交强度，**右键点击**可快速清空该方格。
7. 点击 “Generate Git Commit Commands”（生成 Git 提交命令）按钮。
8. 点击 “Copy to Clipboard” 复制生成的 Bash 脚本。
9. 在本地 Git 仓库中创建一个名为 `script.sh` 的新文件，粘贴复制的代码并保存。
10. 在本地 Git 终端运行该脚本并推送：

```bash
bash script.sh
git push origin main
```

## 贡献

欢迎贡献、提交 Issue 和功能请求！如果你发现 bug 或有改进该工具的想法，欢迎随时提交 Issue 或 Pull Request。

## 许可证

本项目采用 [MIT](./LICENSE) 许可证授权。