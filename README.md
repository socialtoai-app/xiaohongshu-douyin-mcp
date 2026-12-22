# Xiaohongshu (RedNote / 小红书) & Douyin (抖音) MCP Server

[![Website](https://img.shields.io/badge/Setup-socialagentapi.com-ea580c?style=flat-square)](https://socialagentapi.com/zh/start/?utm_source=github&utm_medium=repo&utm_campaign=xhs-douyin-mcp)
[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-2563eb?style=flat-square)](https://socialagentapi.com/mcp)
[![Live Endpoints](https://img.shields.io/badge/Live%20Endpoints-244%2B-16a34a?style=flat-square)](https://socialagentapi.com/v1/capabilities)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](./LICENSE)

**让 Claude、Claude Code、Codex、Cursor、Windsurf、Antigravity 和 ChatGPT 直接读取小红书（RedNote）与抖音实时公开数据——无需自建爬虫、无需配 Cookie、一条命令免建 API Key 接入。**

**Let Claude, Claude Code, Codex, Cursor, Windsurf, Antigravity & ChatGPT read live public Xiaohongshu (RedNote) & Douyin data — no scrapers, no cookies, 1-command zero-key setup.**

> **品牌升级 / Brand Upgrade：** 原 **SocialToAI**（socialtoai.app）已升级为 **SocialAgentAPI**（socialagentapi.com）；原有 socialtoai.app/mcp 地址继续可用，无需改配置。

Powered by [SocialAgentAPI](https://socialagentapi.com/zh/?utm_source=github&utm_medium=repo&utm_campaign=xhs-douyin-mcp) · Full 18-platform repo: [`socialtoai-app/mcp`](https://github.com/socialtoai-app/mcp)

---

## 一条命令 30 秒接入 / 1-Command Setup (No Manual API Keys)

不用找配置文件、不用手改 JSON、也不用复制 API Key。在终端运行下面一条命令，浏览器点一下「授权此设备」，自动检测并配置本机已安装的 **Claude Desktop / Claude Code / Cursor / Windsurf / Antigravity**：

```bash
# macOS / Linux
curl -fsSL https://socialagentapi.com/install.sh | bash
```

```powershell
# Windows (PowerShell)
irm https://socialagentapi.com/install.ps1 | iex
```

交互式接入向导（支持 Cursor / VS Code 一键拉起 & Claude 网页版 OAuth）：
- 中文：[socialagentapi.com/zh/start/](https://socialagentapi.com/zh/start/?utm_source=github&utm_medium=repo&utm_campaign=xhs-douyin-mcp)
- English: [socialagentapi.com/start/](https://socialagentapi.com/start/?utm_source=github&utm_medium=repo&utm_campaign=xhs-douyin-mcp)

### Remote MCP URL (OAuth 2.0 / Bearer)

```
https://socialagentapi.com/mcp
```

---

## 真实高频用法 / Real-World Prompt Examples

接好之后，直接在 AI 对话框里问就行：

1. **爆款选题与竞品博主拆解**
   > 帮我搜最近 7 天小红书和抖音上关于「家居收纳」点赞最高的视频和笔记，整理出前 15 个值得对标的博主，并看他们最近 10 条作品的数据表现。
2. **求职面经 + 视频逐字稿汇总**
   > 帮我查小红书上「大模型推理 / AI Infra 面试经验」最新帖子，同时去 B 站找 2 条相关高赞视频拉取字幕，整理成复习提纲。
3. **旅游攻略 / 消费避坑**
   > 帮我搜小红书上最近 1 个月「上海 Citywalk / 咖啡机推荐」高收藏笔记，去掉硬广，总结出最真实的优缺点和避坑点。
4. **评论区痛点洞察**
   > 帮我读这条小红书笔记 `https://xhslink.cn/o/...` 和抖音视频 `https://v.douyin.com/...` 的评论区，按用户抱怨、追问、购买意向归类并附上原话引用。

---

## 支持的小红书 & 抖音核心能力 / Supported Tools

| 平台 | 能力 | 说明 |
|---|---|---|
| **小红书 (RedNote)** | `search` / `detail` / `comments` / `user_profile` / `user_posts` | 支持关键词/视频/图文筛选、多路自动兜底、`xhslink.cn` 短链解析、楼中楼评论、博主资料与作品、蒲公英达人分析、视频转文字 |
| **抖音 (Douyin)** | `search` / `detail` / `comments` / `user_profile` / `user_posts` / `trending` | 支持综合/视频/账号搜索、热榜、`v.douyin.com` 短链解析、无水印媒体、星图/巨量算数指数、评论洞察 |
| **跨平台研究工具** | `viral_finder` / `find_creators` / `comment_insights` / `brand_buzz` / `account_watch` | 一键挖掘爆款、筛选细分赛道达人、评论聚类、品牌舆情、定时监控推送至飞书/企业微信/Slack |

除此之外，同一个 MCP 还打通了 **微信公众号、视频号、B 站、微博、知乎、快手、TikTok、Instagram、X (Twitter)、Reddit、YouTube、Facebook、Pinterest、LinkedIn、Threads、Telegram、Meta/Google 广告库** 等共 18 个平台（244+ 实时接口）。

---

## 透明计费 / Pricing (No Subscription)

- **新账号注册送 50 免费积分**（邮箱验证码或 Google 登录，免绑卡，积分永久有效）
- **调用失败 0 计费**：上游超时或失败自动重试兜底，失败不扣积分
- **按量充值无月费**（支持 **支付宝 & 银行卡**）：
  - `$5` → `1,500` 积分（入门尝鲜）
  - `$10` → `3,000` 积分
  - `$50` → `20,000` 积分（**+33% 加赠 · 推荐**）
  - `$200` → `100,000` 积分（**+67% 加赠 · 最划算**）

---

## 相关链接 / Links

- 小红书 API 与 MCP 文档：[socialagentapi.com/zh/platforms/xiaohongshu/](https://socialagentapi.com/zh/platforms/xiaohongshu/?utm_source=github&utm_medium=repo&utm_campaign=xhs-douyin-mcp)
- 抖音 API 与 MCP 文档：[socialagentapi.com/zh/platforms/douyin/](https://socialagentapi.com/zh/platforms/douyin/?utm_source=github&utm_medium=repo&utm_campaign=xhs-douyin-mcp)
- 爆款发现工具：[socialagentapi.com/zh/tools/viral-finder/](https://socialagentapi.com/zh/tools/viral-finder/?utm_source=github&utm_medium=repo&utm_campaign=xhs-douyin-mcp)
- 全平台主仓库：[github.com/socialtoai-app/mcp](https://github.com/socialtoai-app/mcp)
- 支持邮箱：`contact@socialagentapi.com`
