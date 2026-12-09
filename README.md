# cafeaitools.com

保定出租车司机，一天 30 块，用 AI 做产品与游戏的**全程公开记录站**。

不是技术博客——是一个「普通人每天拱一点」的实验档案：今天做了什么、砸了多少钱、收入到账了没有，全部摊开。

## 🌐 已公开发布产品与付费工具矩阵（Live Stores & Free Compliance Tools）

- **Chrome Web Store 已公开上架双扩展**：
  - **[PodProfit & Resize Guard (#1)](https://chromewebstore.google.com/detail/eenoeaknlidiefhnhkejkbecoekdgooe)** ([TryOnline](https://tryouraitools.com/)) — Etsy POD 真实净利算尺 + 300-DPI PNG 无损缩放 + 商标风险扫描
  - **[KDP Preflight & Bleed Auto-Fixer (#2)](https://chromewebstore.google.com/detail/kdp-preflight-bleed-auto/mlffdogenooamahblpjmikmamajhdhdd)** ([Web GUI](https://kdp.useaitools.net/)) — Amazon KDP 内页出血/装订线自动修复 + 300-DPI 书脊算尺（`$7.99/mo` / `$29` 终身）
- **Gumroad 海外数字工具包（4/4 已公开发售 `$9–$19` · [套件总览](https://tryouraitools.com/kit/))**：
  - [Solo Founder Agent Ops Vault ($19)](https://9062378722276.gumroad.com/l/solo-founder-agent-ops-vault) · [Etsy + KDP Seller Launch Kit ($19)](https://9062378722276.gumroad.com/l/etsy-kdp-seller-launch-kit) · [Solo Founder Rules Pack ($9)](https://9062378722276.gumroad.com/l/solo-founder-rules-pack) · [Kids Habit & Coloring Vault ($9)](https://9062378722276.gumroad.com/l/kids-habit-coloring-vault)
- **免费浏览器合规体检 & 开发者站群（`useaitools.me` / `useaitools.cn`）**：
  - **#21 EAA WCAG 2.2 + 2027 US AI Chatbot**：[合规自检台](https://useaitools.me/tools/eaa-wcag-accessibility-checker/)（[B2B `$49` 补丁包](https://www.creem.io/product/prod_5MGIC4tr37F8UicjaXZNRg) · [定制清单](https://custom.useaitools.net/pricing/#b2b-compliance)） · **#22 EU XRechnung 3.0 / EN 16931**：[XML 校验](https://useaitools.me/tools/eu-xrechnung-einvoice-checker/)（[Batch `$19`](https://www.creem.io/product/prod_2xOPgTvHQBB6O3Y2VA1qz)）
  - **#23 EU PPWR Packaging & 27 国 EPR BOM**：[包装材料与费率估算器](https://useaitools.me/tools/eu-ppwr-packaging-epr-calculator/)（[Seller Pro `$19`](https://www.creem.io/product/prod_2LkSx9q8QS7YBafa070BkU)） · **#18 EU GPSR**：[合规标签生成器](https://useaitools.me/tools/eu-gpsr-label-generator/) · **#19 AI Act Article 50**：[图片溯源体检](https://useaiimage.com/article-50-ai-provenance/) · [PromptPort](https://useaitools.me/promptport/) · [六盾官网 `useaitools.cn`](https://useaitools.cn/)

## 站点内容

| 页面 | 内容 |
|:---|:---|
| `/` | 起点：项目数、累计提交、投入产出，一眼看全貌 |
| `/projects/` | 22 个项目的花名册：能玩的给网址，公开仓库给 ZIP 直下载 |
| `/timeline/` | 按 git 时间戳排的成长线 |
| `/ledger/` | 收支账本：域名钱、联盟申请、收入（目前还是 ¥0） |
| `/growth/` | 阶段性复盘 |
| `/about/` | 我是谁、为什么这么干 |
| `/posts/` | 手写长文 + 每日流水账 |

## 每日自动更新（18:00）

仓库里挂着 `scripts/daily_sync.py`，由定时任务每天 18:00 自动执行：

1. 抓 GitHub 全部仓库与提交 → 刷新 `src/data/projects.json`（新仓库自动录入花名册）
2. 从 `devlog-private/revenue/progress.md` 重生账本 `src/data/ledger.js`
3. 汇总全站数字 → `src/data/stats.js`
4. 生成当日流水账日记（`src/content/posts/YYYY-MM-DD-daily-log.mdx`）
5. 刷新 og-image 底部数据条
6. `npm run build` 验证 → **有变化才**通过 Git Data API 单次提交推送

设计原则：幂等（重跑不重复）、无变化不推送、构建不过不推送（站点保持旧版不会坏）。

> `src/data/` 下的文件全部由脚本生成，**不要手改**。

## 本地开发

```bash
npm install
npm run dev      # 本地预览
npm run build    # 构建到 dist/
```

技术栈：Astro 4 + 内容集合（`src/content/posts/*.mdx`）+ 数据驱动（页面数字全部读 `src/data/`，无硬编码）。

## 手动跑一次同步

```bash
python3 scripts/daily_sync.py
```

需要 gh CLI 已认证（或 `GITHUB_TOKEN` 环境变量）。
