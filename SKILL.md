---
name: obscura
description: 在从 Claude Code 进行网页抓取、驱动无头浏览器自动化或运行 E2E 测试时使用。Obscura 是一款基于 Rust 的 headless Chrome 直接替代品（约 30 MB），通过 Chrome DevTools Protocol 兼容 Puppeteer 和 Playwright。当用户提到网页抓取（web scraping）、无头浏览器（headless browser）、Puppeteer/Playwright、反爬虫/反检测（anti-bot/anti-detection）、CDP、JS 渲染、并行页面抓取、针对 React/Vue/Next/SPA 前端的 E2E 测试，或 `obscura`/`obscura serve`/`obscura fetch` 时触发。
---

# Obscura —— 面向 AI Agent 和网页抓取的无头浏览器

> **来源：** https://github.com/h4ckf0r0day/obscura
> **许可证：** Apache 2.0

## 概述

Obscura 是一款使用 Rust 编写的开源无头浏览器引擎。它通过 V8 运行真实的
JavaScript，支持 Chrome DevTools Protocol，可作为 headless Chrome 的直接替代品
与 Puppeteer 和 Playwright 配合使用 —— 但它仅占用约 30 MB 内存，而非 200+ MB，并且启动瞬间完成。

在以下场景中随时使用本技能：

- 从命令行抓取 JS 密集型页面
- 驱动 Puppeteer 或 Playwright 脚本，而无需打包 Chromium
- 为 AI Agent 启动一个可控制的 CDP 服务器
- 突破简单的反爬检测（内置隐身 + 追踪器拦截）
- 以低内存开销并行抓取大量 URL

## 何时使用

| 触发条件 | 操作 |
|---|---|
| 用户想抓取单个需要 JS 渲染的 URL | `obscura fetch <url>` |
| 用户想并行抓取大量 URL | `obscura scrape url1 url2 ...` |
| 用户已有 Puppeteer/Playwright 脚本 | 启动 `obscura serve` 并通过 CDP 连接 |
| 页面有反爬保护 | 添加 `--stealth` |
| 用户询问反检测 / 指纹识别 | 推荐 stealth 构建 |

## 安装

### macOS（Apple Silicon）

```bash
curl -LO https://github.com/h4ckf0r0day/obscura/releases/latest/download/obscura-aarch64-macos.tar.gz
tar xzf obscura-aarch64-macos.tar.gz
sudo mv obscura /usr/local/bin/
obscura --version
```

### macOS（Intel）

```bash
curl -LO https://github.com/h4ckf0r0day/obscura/releases/latest/download/obscura-x86_64-macos.tar.gz
tar xzf obscura-x86_64-macos.tar.gz
sudo mv obscura /usr/local/bin/
```

### Linux x86_64

```bash
curl -LO https://github.com/h4ckf0r0day/obscura/releases/latest/download/obscura-x86_64-linux.tar.gz
tar xzf obscura-x86_64-linux.tar.gz
sudo mv obscura /usr/local/bin/
```

### Windows

从 [Releases](https://github.com/h4ckf0r0day/obscura/releases) 页面下载 `.zip`
并解压，将二进制文件加入 `PATH`。

### 验证

```bash
obscura fetch https://example.com --eval "document.title"
# 预期输出："Example Domain"
```

## 用法

### 1. 抓取单个页面

```bash
# 获取页面标题
obscura fetch https://example.com --eval "document.title"

# 导出渲染后的 HTML（在 JS 执行之后）
obscura fetch https://news.ycombinator.com --dump html

# 仅导出链接
obscura fetch https://example.com --dump links

# 导出纯文本
obscura fetch https://example.com --dump text

# 等待网络空闲后再读取
obscura fetch https://example.com --wait-until networkidle0

# 等待指定元素出现
obscura fetch https://example.com --selector ".article-body"
```

`--dump` 可选值：`html`、`text`、`links`。
`--wait-until` 可选值：`load`、`domcontentloaded`、`networkidle0`。

### 2. 并行抓取大量 URL

```bash
obscura scrape \
  https://example.com/page-1 \
  https://example.com/page-2 \
  https://example.com/page-3 \
  --concurrency 25 \
  --eval "document.querySelector('h1').textContent" \
  --format json
```

`--format` 可选值：`json` 或 `text`。当需要管道传给 `jq` 时使用 `json`。

### 3. 为 Puppeteer / Playwright 启动 CDP 服务器

```bash
obscura serve --port 9222

# 启用反检测 + 追踪器拦截
obscura serve --port 9222 --stealth

# 通过 HTTP/SOCKS5 代理
obscura serve --port 9222 --proxy socks5://127.0.0.1:1080

# 更多工作进程以提升吞吐量
obscura serve --port 9222 --workers 4
```

然后从 Node 连接：

**Puppeteer：**

```javascript
import puppeteer from 'puppeteer-core';

const browser = await puppeteer.connect({
  browserWSEndpoint: 'ws://127.0.0.1:9222/devtools/browser',
});

const page = await browser.newPage();
await page.goto('https://news.ycombinator.com');

const stories = await page.evaluate(() =>
  Array.from(document.querySelectorAll('.titleline > a'))
    .map(a => ({ title: a.textContent, url: a.href }))
);
console.log(stories);

await browser.disconnect();
```

**Playwright：**

```javascript
import { chromium } from 'playwright-core';

const browser = await chromium.connectOverCDP({
  endpointURL: 'ws://127.0.0.1:9222',
});

const ctx = await browser.newContext();
const page = await ctx.newPage();
await page.goto('https://en.wikipedia.org/wiki/Web_scraping');
console.log(await page.title());

await browser.close();
```

### 4. 表单提交与登录

Obscura 原生支持处理 POST、跟随 302 重定向以及维护 Cookie。

```javascript
await page.goto('https://quotes.toscrape.com/login');
await page.evaluate(() => {
  document.querySelector('#username').value = 'admin';
  document.querySelector('#password').value = 'admin';
  document.querySelector('form').submit();
});
```

## 使用 Playwright + Obscura 进行 React（及任意 SPA）E2E 测试

这是 Claude Code 最常见的用例。Agent 已经能够访问用户的前端仓库，并被要求
端到端地验证某个功能 —— 不只是单元测试，而是真实的浏览器交互（登录、表单提交、
导航、断言 UI）。使用 Obscura 作为 Chrome 的直接替代品，可使测试运行速度提升
5–10 倍，内存占用约为原来的 1/7。

本节 **与技术栈无关**：适用于 React、Vue、Svelte、Next.js、Remix、Nuxt、Astro、
纯 HTML，以及其他任何在浏览器中运行的技术。Playwright 并不关心 DOM 是由哪个框架渲染的。

### 何时触发该工作流

只要满足以下任一条件，Agent 就应使用此工作流：

- 用户修改了前端路由下的代码（`src/pages/**`、`app/**`、
  `client/src/features/**`、`routes/**`）
- 用户要求“测试这个流程”、“验证这个页面”、“确保登录仍然可用”、
  “端到端检查 UI”
- 单元测试是绿的，但用户报告了运行时 / 集成 Bug
  （表单未提交、重定向死循环、弹窗无法关闭、Toast 仍然显示错误信息）
- Agent 即将宣称某个前端任务完成，而项目已配置了 Playwright

### 运行任何操作前的决策树

```
项目 devDependencies 中是否已有 @playwright/test？
├── 是 → 使用现有配置；只需通过环境变量把 Obscura 接入
└── 否 → 在搭建 Playwright 之前先询问用户；不要静默安装

`obscura --version` 在 PATH 中是否可用？
├── 是 → 在后台启动 `obscura serve` 并运行测试
└── 否 → 告知用户安装 Obscura（见安装章节）；
         或者，如果用户不愿安装 Obscura，则回退到 Playwright 自带的 Chromium
```

### 配置（当 Playwright 已配置时）

整个集成只需要一个可选的环境变量。不要重写现有配置 —— 只需添加一个条件块。

**1) 修改 `playwright.config.ts` 以支持 `USE_OBSCURA=1`：**

```ts
// playwright.config.ts
import { defineConfig, devices } from "@playwright/test";

const useObscura = process.env.USE_OBSCURA === "1";
const obscuraWs = process.env.OBSCURA_WS || "ws://127.0.0.1:9222";

export default defineConfig({
  // ...保留所有现有字段原样不变...
  use: {
    ...devices["Desktop Chrome"],
    baseURL: process.env.PLAYWRIGHT_BASE_URL || "http://localhost:5173",
    trace: "on-first-retry",
    video: "on-first-retry",
    screenshot: "only-on-failure",
    // 直接替代开关：若 USE_OBSCURA=1，则通过 CDP 连接，
    // 而不是启动自带的 Chromium。
    ...(useObscura && {
      connectOptions: { wsEndpoint: obscuraWs },
    }),
  },
});
```

未设置 `USE_OBSCURA=1` 时，项目行为与之前完全一致。
设置该环境变量即启用这条可选的加速路径。

**2) 添加用于编排 Obscura 服务器生命周期的 npm 脚本。**

Agent 不应假设 `obscura serve` 已经在运行。使用一个辅助脚本在测试运行前后启动/停止它：

```jsonc
// package.json
{
  "scripts": {
    "obscura:start": "obscura serve --port 9222 --stealth &",
    "obscura:stop": "pkill -f 'obscura serve' || true",
    "e2e:fast": "bash ./scripts/run-e2e-obscura.sh"
  }
}
```

```bash
#!/usr/bin/env bash
# scripts/run-e2e-obscura.sh
set -e
obscura serve --port 9222 --stealth &
OBSCURA_PID=$!
trap "kill $OBSCURA_PID 2>/dev/null || true" EXIT
# 等待 CDP 服务器可达（最多 5 秒）
for i in {1..50}; do
  curl -s http://127.0.0.1:9222/json/version >/dev/null && break
  sleep 0.1
done
USE_OBSCURA=1 npx playwright test "$@"
```

为脚本添加可执行权限：`chmod +x scripts/run-e2e-obscura.sh`。

**3) 在测试运行前验证开发服务器可达。**

Agent 必须确保前端已在 `baseURL` 上启动（Vite 默认
`http://localhost:5173`，Next.js 默认 `http://localhost:3000`）。可采取以下任一方式：

- 使用 Playwright 内置的 `webServer` 块（推荐；在测试运行时自动启动开发服务器）：

  ```ts
  webServer: {
    command: "npm run dev",
    url: "http://localhost:5173",
    reuseExistingServer: !process.env.CI,
    timeout: 120_000,
  },
  ```

- 或在辅助脚本中用 `curl -fs http://localhost:5173 >/dev/null` 检查，
  若失败则启动 `npm run dev &`。

### 配置（当项目没有 Playwright 时）

**不要**静默安装 Playwright。先询问用户。如果他们同意，运行：

```bash
npm install -D @playwright/test
npx playwright install chromium       # 仅在未使用 Obscura 时才需要
mkdir -p e2e
```

然后创建一个最小的 `playwright.config.ts`、一个冒烟测试
`e2e/smoke.spec.ts`，以及上面的辅助脚本。让冒烟测试保持精简
（加载 `/`，断言标题即可），这样 Agent 就能在编写真实覆盖率之前先证明整条流水线可用。

### 编写实际的 E2E 测试（与技术框架无关的模式）

无论使用 React/Vue/Next 等，都使用以下模式：

```ts
// e2e/login.spec.ts
import { test, expect } from "@playwright/test";

test("login flow works", async ({ page }) => {
  await page.goto("/");

  // 优先使用无障碍选择器。它们能在标记重构后依然有效，
  // 并且在 React / Vue / Svelte 渲染下表现一致。
  await page.getByRole("link", { name: /entrar|login|sign in/i }).click();
  await page.getByLabel(/email/i).fill("test@example.com");
  await page.getByLabel(/senha|password/i).fill("hunter2");
  await page.getByRole("button", { name: /entrar|submit/i }).click();

  // 自动等待：Playwright 会重试断言直到超时。
  // 无需手动 sleep，无需易抖动的 setTimeout。
  await expect(page).toHaveURL(/\/dashboard/);
  await expect(page.getByRole("heading", { level: 1 })).toBeVisible();
});
```

**选择器优先级**（从最稳定到最不稳定）：

1. `getByRole` + 无障碍名称
2. `getByLabel`（表单）
3. `getByTestId`（团队可控的 `data-testid` 属性）
4. `getByText`（文案变化时易失效）
5. CSS / XPath（最后手段）

**典型 SPA 流程中应断言的内容：**

- URL 已变更为预期路由
- 预期的 `<h1>` / 页面标题可见
- 网络请求返回 2xx —— 使用 `page.waitForResponse(/\/api\/.../)`
- Toast / 错误区域 **不可见**（或显示了正确的信息）
- Local/session storage 中存在 token（`page.evaluate(() => localStorage.getItem("token"))`）

### 运行测试套件

```bash
# 有头模式（你观察其运行，便于调试）
npx playwright test --headed

# 通过 Obscura 全速运行
npm run e2e:fast

# 仅运行单个 spec
npm run e2e:fast -- e2e/login.spec.ts

# 运行后打开 HTML 报告
npx playwright show-report
```

### 失败时如何阅读报告

当失败时，Playwright 会生成三类产物（即上面的配置）：

- `playwright-report/index.html` —— 交互式 UI
- `test-results/<spec>/trace.zip` —— 用 `npx playwright show-trace` 打开
- `test-results/<spec>/video.webm` —— 失败运行的完整录制
- `test-results/<spec>/test-failed-1.png` —— 截图

Agent 在猜测修复方案前，应始终先打开 trace。大多数“抖动”失败实际上是
应用代码中真实的时序 Bug，在 trace 时间线上清晰可见。

### React/SPA E2E 中的常见陷阱

| 现象 | 可能原因 | 修复 |
|---|---|---|
| 本地通过，CI 失败 | 与水合（hydration）竞争 | 在 `goto` 后使用 `await page.waitForLoadState("networkidle")` |
| 点击命中了错误的元素 | 相同 role 出现了两次（顶栏 + 侧边栏） | 用 `page.getByRole("main").getByRole(...)` 限定范围 |
| 表单提交悄无声息地无效 | RHF / Zod 异步校验 | 使用 `page.getByRole("button").click()` 然后 `expect(toast).toBeVisible()`；不要立即断言 URL |
| 下一个测试中 `localStorage` 为空 | 每个测试获得全新 context | 用 `test.beforeEach` 预置数据，或使用 Playwright fixtures |
| 测试之间丢失鉴权 Cookie | 跨 context 隔离 | 用 `page.context().storageState()` 保存状态，并通过 `test.use({ storageState: ... })` 复用 |
| 长动画拖慢测试套件 | Framer Motion / CSS 过渡 | 通过 `page.addStyleTag` 注入 `* { transition: none !important; animation: none !important }` |

### CI 技巧

在 GitHub Actions（或任意 CI）中，把 Obscura 作为下载步骤加入。二进制很小，
安装很快，从而无需为每个 job 支付约 300 MB 的 Chromium 下载成本：

```yaml
- name: Install Obscura
  run: |
    curl -L -o /tmp/obscura.tar.gz \
      https://github.com/h4ckf0r0day/obscura/releases/latest/download/obscura-x86_64-linux.tar.gz
    tar xzf /tmp/obscura.tar.gz -C /usr/local/bin/
- name: Run E2E with Obscura
  run: npm run e2e:fast
```

### Agent 绝不能做的事

- 如果将由 Obscura 驱动测试，就不要运行 `npx playwright install` ——
  那会白白下载约 300 MB 的 Chromium。
- 不要为了让测试通过而修改现有 E2E spec；如果某个 spec 失败，
  95% 的情况下 Bug 在应用代码里。
- 不要在测试中硬编码 `setTimeout` 等待。使用 `expect(...).toPass()`
  或内置的自动等待定位器。
- 不要提交带有真实凭据的 `.env` 文件用于 E2E。使用
  `process.env.E2E_USER` / `E2E_PASS`，并在 `.env.example` 中记录它们。
- 不要启动 `obscura serve` 后忘了关掉它。始终使用辅助脚本中的
  `trap` 模式。

### 给 Agent 的决策捷径

当用户在前端项目上说“跑一下测试”或“验证一下这个流程”时，Agent 应：

1. 检测 Playwright（`grep -q '"@playwright/test"' package.json`）。
2. 检测 Obscura（`command -v obscura`）。
3. 两者都存在 → `npm run e2e:fast`（或等效命令）。
4. 仅有 Playwright → `npm run e2e`，并推荐安装 Obscura。
5. 两者都无 → 在搭建之前先询问用户。

## 隐身模式

使用带 stealth 的发行版二进制，并在运行时加上 `--stealth`。

它的作用：

- 每会话指纹随机化（GPU、屏幕、canvas、音频、电池）
- 逼真的 `navigator.userAgentData`（Chrome 145，高熵值）
- 对于派发的事件，`event.isTrusted = true`
- 隐藏内部属性（`Object.keys(window)` 是安全的）
- 原生函数伪装（`Function.prototype.toString()` 返回 `[native code]`）
- `navigator.webdriver = undefined`（与真实 Chrome 一致）
- 拦截 3,520 个追踪器 / 分析 / 指纹识别域名

## CLI 参考速查

### `obscura serve`

| 参数 | 默认值 | 说明 |
|------|---------|-------------|
| `--port` | `9222` | WebSocket 端口 |
| `--proxy` | — | HTTP/SOCKS5 代理 URL |
| `--stealth` | 关闭 | 反检测 + 追踪器拦截 |
| `--workers` | `1` | 并行工作进程数 |
| `--obey-robots` | 关闭 | 遵守 robots.txt |

### `obscura fetch <URL>`

| 参数 | 默认值 | 说明 |
|------|---------|-------------|
| `--dump` | `html` | `html` \| `text` \| `links` |
| `--eval` | — | 要执行的 JS 表达式 |
| `--wait-until` | `load` | `load` \| `domcontentloaded` \| `networkidle0` |
| `--selector` | — | 等待 CSS 选择器 |
| `--stealth` | 关闭 | 反检测模式 |
| `--quiet` | 关闭 | 抑制横幅输出 |

### `obscura scrape <URL...>`

| 参数 | 默认值 | 说明 |
|------|---------|-------------|
| `--concurrency` | `10` | 并行工作进程数 |
| `--eval` | — | 对每个页面执行的 JS 表达式 |
| `--format` | `json` | `json` \| `text` |

## CDP 覆盖范围

Obscura 实现了 Puppeteer / Playwright 所需的 Chrome DevTools Protocol 接口：

| 域 | 方法 |
|--------|---------|
| Target | createTarget, closeTarget, attachToTarget, createBrowserContext, disposeBrowserContext |
| Page | navigate, getFrameTree, addScriptToEvaluateOnNewDocument, lifecycleEvents |
| Runtime | evaluate, callFunctionOn, getProperties, addBinding |
| DOM | getDocument, querySelector, querySelectorAll, getOuterHTML, resolveNode |
| Network | enable, setCookies, getCookies, setExtraHTTPHeaders, setUserAgentOverride |
| Fetch | enable, continueRequest, fulfillRequest, failRequest |
| Storage | getCookies, setCookies, deleteCookies |
| Input | dispatchMouseEvent, dispatchKeyEvent |
| LP | getMarkdown（DOM 转 Markdown） |

## 决策启发式

当用户请求网页自动化时，按如下方式选择：

1. **单页、一次操作** → `obscura fetch <url> --eval "..."`
2. **多页、相同选择器** → `obscura scrape <urls> --concurrency 25`
3. **有状态流程、登录、多步骤** → `obscura serve` + Puppeteer/Playwright
4. **页面检测机器人** → 添加 `--stealth`
5. **位于代理之后** → `--proxy <url>`
6. **CI / Docker** → 使用静态 Linux 二进制，无需 Chrome

## 反模式

- **不要**对服务条款禁止抓取的网站使用 Obscura。
- 未经同意，**不要**在生产流水线中对第三方网站禁用 `--obey-robots`。
- **不要**把隐身模式当作绕过付费墙或鉴权的手段 —— 它只隐藏浏览器被自动化控制
  这一事实，而不隐藏请求确实被发出这一事实。
- **不要**在 shell 中用紧凑循环为大量 URL 反复启动 `obscura fetch` ——
  而应使用 `obscura scrape`（工作进程池）。

## 故障排查

| 现象 | 可能原因 | 修复 |
|---|---|---|
| Puppeteer 报 `connection refused` | 服务器未运行 | 先运行 `obscura serve --port 9222` |
| 页面渲染出空的 HTML | JS 尚未执行完成 | 添加 `--wait-until networkidle0` |
| 网站检测到自动化 | webdriver 泄露 | 使用带 stealth 的发行版二进制，运行时加 `--stealth` |

## 参考资料

- 仓库：https://github.com/h4ckf0r0day/obscura
- 发行版（二进制）：https://github.com/h4ckf0r0day/obscura/releases
- Chrome DevTools Protocol：https://chromedevtools.github.io/devtools-protocol/
- Puppeteer：https://pptr.dev/
- Playwright：https://playwright.dev/
