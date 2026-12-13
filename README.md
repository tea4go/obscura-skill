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

然后重启 Claude Code（或重新加载 skills），`obscura` 技能即可使用。

## 验证

在 Claude Code 中提问：

> “如何对 JS 很重的 SPA 做网页抓取？”

Claude 应当调用 `obscura` 技能，并推荐 `obscura fetch ... --wait-until networkidle0`（或对多步骤流程使用 `obscura serve` + Puppeteer）。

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
