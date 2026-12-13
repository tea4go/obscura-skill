# obscura-skill

一个 Claude Code 技能，教 Claude 如何使用 [**Obscura**](https://github.com/h4ckf0r0day/obscura) —— 面向 AI Agent 和网页抓取的开源、基于 Rust 的 headless Chrome 直接替代品。

> 轻量（约 30 MB）、隐蔽，并通过 Chrome DevTools Protocol 兼容 Puppeteer/Playwright。

## 这个技能做什么

加载到 Claude Code 后，只要用户提到以下内容，本技能就会自动触发：

- 网页抓取（web scraping）、无头浏览器、JS 渲染
- Puppeteer / Playwright / CDP
- 反爬虫、反检测、指纹识别
- 并行页面抓取
- 针对 React / Vue / Next / SPA 前端的 E2E 测试
- `obscura` CLI 本身

随后它会指导 Claude 如何安装 Obscura、选择合适的命令（`fetch` / `scrape` / `serve`）、启用隐身模式、通过 CDP 连接 Puppeteer 或 Playwright，并规避常见的反模式。其中还包含一套完整的 **Playwright + Obscura 前端 E2E 测试工作流**（配置接入、辅助脚本、选择器策略、CI 集成与常见陷阱）。

## 安装

### 方式一 —— `npx skills`

```bash
npx skills add git@github.com:tea4go/obscura-skill.git
```

### 方式二 —— 手动

```bash
git clone https://github.com/tea4go/obscura-skill.git ~/.claude/skills/obscura
```

### 方式三 —— 手动安装（无 git）

若本地没有 git，可直接在 GitHub 页面点击 **Code → Download ZIP** 下载本仓库，解压后把文件放入 Claude Code 技能目录：

- macOS / Linux：`~/.claude/skills/obscura/`
- Windows：`%USERPROFILE%\.claude\skills\obscura\`

确保该目录下包含 `SKILL.md`、`README.md`。

然后重启 Claude Code（或重新加载 skills），`obscura` 技能即可使用。

## 验证

在 Claude Code 中提问：

> “如何对 JS 很重的 SPA 做网页抓取？”

Claude 应当调用 `obscura` 技能，并推荐 `obscura fetch ... --wait-until networkidle0`（或对多步骤流程使用 `obscura serve` + Puppeteer）。

## 使用场景与示例提示词

以下每个场景，直接把对应提示词发给 Claude Code 即可触发 `obscura` 技能。

### 1. 抓取单个 JS 渲染页面

> 用 obscura 抓取 https://example.com，等网络空闲后把渲染出来的 HTML 保存到本地。

### 2. 提取页面中的数据

> 用 obscura 打开 https://news.ycombinator.com，取出所有标题和对应链接，输出成 JSON。

### 3. 并行批量抓取

> 用 obscura scrape 并行抓取这批商品页 URL，并发设为 25，提取每页的 `h1` 文本，结果输出 JSON。

### 4. 用 Puppeteer / Playwright 驱动浏览器

> 启动 `obscura serve --port 9222`，然后用 Puppeteer 通过 CDP 连接，模拟登录 https://quotes.toscrape.com 并抓取登录后的页面内容。

### 5. 绕过反爬 / 反检测

> 目标站点会识别无头浏览器，请用 obscura 的 stealth 模式重新抓取，避免被判定为机器人。

### 6. 前端 E2E 测试（React / Vue / SPA）

> 这个 React 项目的登录流程刚改过，用 Playwright + Obscura 跑一遍 E2E，验证登录后能跳转到 `/dashboard`。

### 7. CI 集成

> 在 GitHub Actions 里加上 Obscura 的安装步骤，让 E2E 测试使用 obscura 而不是下载 Chromium。

## 目录内容

| 文件 | 用途 |
|---|---|
| `SKILL.md` | 技能本体 —— frontmatter + 安装 + 用法 + CLI 参考 + Playwright E2E 测试工作流 |
| `README.md` | 本文件 —— 如何安装并验证技能 |
| `LICENSE` | MIT |

## 关于 Obscura

Obscura **并非**由本技能仓库构建或维护。它是 [h4ckf0r0day](https://github.com/h4ckf0r0day) 的 Apache 2.0 项目。本仓库只是打包了一个知道如何使用它的 Claude Code 技能。

- 上游仓库：https://github.com/h4ckf0r0day/obscura
- 发行版（预编译二进制）：https://github.com/h4ckf0r0day/obscura/releases

## 许可证

MIT —— 适用于本仓库中的技能文件。Obscura 本身为 Apache 2.0。
