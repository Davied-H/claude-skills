# lark-ai-news

每日 AI 资讯飞书卡片 — 从主流渠道聚合 AI 行业动态，构建分区折叠卡片推送到飞书。

## 特性

- 🎯 **多源聚合**：从 36氪、钛媒体、AIbase、AITOP100、HackerNews、Twitter/X、HuggingFace 等 7+ 主流渠道并行拉取
- 🎨 **分区折叠**：三区折叠面板（国内/国际/论文），不同颜色边框，默认国内+国际展开，论文折叠
- 📊 **20+ 条高质量**：去重后保留 15-20 条最新资讯，每条带来源标注
- ⏰ **定时推送**：一键安装 crontab，每天 07:00 CST 自动推送
- 🔄 **可扩展**：信源可配置，支持增删渠道

## 版本历史

| 版本 | 日期 | 关键变更 |
|------|------|---------|
| **3.1.0** | 2026-04-08 | 折叠面板加颜色边框和图标，样式更醒目 |
| **3.0.0** | 2026-04-08 | 引入国内媒体（36氪、钛媒体、AIbase 等），使用 schema 2.0 折叠面板分区 |
| **2.0.0** | 2026-04-08 | 从泛搜索改为多源聚合（HN、X、Reddit、Bloomberg） |
| **1.1.0** | 2026-04-05 | 初版，基于 WebSearch 泛搜索 |

## 依赖

| 工具 | 用途 | 安装 |
|------|------|------|
| [`lark-cli`](https://github.com/larksuite/lark-cli) | 飞书消息发送 | 参考官方文档 |
| [`opencli-rs`](https://github.com/autocli-ai/opencli-rs) | 抓取 HN/X/Reddit/HF 内容 | `cargo install opencli-rs` |
| `python3` | 构建卡片 JSON | macOS 自带或 `brew install python3` |
| `claude` | 定时任务触发 Claude Code | [Claude Code CLI](https://docs.claude.com/claude-code) |

## 快速开始

### 1. 安装 skill

```bash
# 复制到全局 skills 目录
cp -r lark-ai-news ~/.claude/skills/
```

### 2. 配置 lark-cli 认证

参考 [`lark-shared`](../lark-shared) skill，或直接运行：

```bash
lark-cli auth login --scope "im:message.send_as_user im:message"
```

### 3. 手动发送

在 Claude Code 中输入：

```
/lark-ai-news
```

然后选择"手动发送今日资讯"。

### 4. 安装定时任务（可选）

选择"一键安装定时任务"，Claude 会自动：
- 创建 `~/.claude/scripts/daily-ai-news.sh` 脚本
- 添加 crontab 条目（每天 07:00 CST）
- 立即测试一次

## 信源详情

### 🇨🇳 国内媒体（WebFetch）

| 渠道 | URL | 说明 | 状态 |
|------|-----|------|------|
| 36氪 AI 频道 | https://36kr.com/information/AI/ | 创投视角，融资动态 | ✅ |
| 钛媒体 | https://www.tmtpost.com/ | 企业级 AI 落地 | ✅ |
| AIbase | https://news.aibase.cn/ | AI 垂直资讯 | ✅ |
| AITOP100 | https://www.aitop100.cn/ | AI 产品聚合 | ✅ |
| 机器之心 | https://www.jiqizhixin.com/ | AI 论文解读 | ⚠️ SPA |
| 量子位 | https://www.qbitai.com/ | 快讯+分析 | ❌ 403 |
| 新智元 | https://www.xinzhiyuan.com/ | 前沿模型动态 | ❌ 无法连接 |

### 🌍 国际渠道（opencli-rs）

| 渠道 | 命令 | 说明 |
|------|------|------|
| HackerNews | `opencli-rs hackernews top --limit 30 -f json` | 技术社区风向标 |
| Twitter/X | `opencli-rs twitter search "AI OR LLM" --limit 20 -f json` | 实时动态，大厂官宣 |
| HuggingFace | `opencli-rs hf top --limit 10 --period daily -f json` | 热门论文 |
| Reddit | `opencli-rs reddit subreddit MachineLearning --limit 15 --sort hot -f json` | 学术/工程热帖 |

### 值得关注的 X 账号

- 大厂官方：`@OpenAI`、`@AnthropicAI`、`@GoogleDeepMind`、`@MetaAI`
- KOL：`@ylecun`、`@kaborloff`、`@DrJimFan`、`@emad`
- 论文/新闻聚合：`@_akhaliq`、`@ai_pub`

## 卡片样式

使用飞书 **schema 2.0** 的 `collapsible_panel` 折叠面板：

| 区块 | body 底色 | header 底色 | border | 默认 |
|------|----------|-------------|--------|------|
| 🇨🇳 国内动态 | `red-50` | `red-100` | `red-100` + 8px 圆角 | 展开 |
| 🌍 国际要闻 | `blue-50` | `blue-100` | `blue-100` + 8px 圆角 | 展开 |
| 📄 今日热门论文 | `purple-50` | `purple-100` | `purple-100` + 8px 圆角 | 折叠 |

**样式细节：**
- Header 标题使用 `markdown` tag 加粗
- 右侧下箭头图标 `arrow_down_outlined`，展开时旋转 -180°
- 内容项之间用 `hr` 分隔
- 卡片顶部有 subtitle 显示总条数和来源列表

## 踩坑记录

### schema v2 的兼容性

- ❌ 不支持 `note` tag → 改用 `markdown` tag 做脚注
- ❌ 不支持 `div` + `lark_md` → 改用 `markdown` tag
- ✅ `collapsible_panel` 要求飞书客户端 v7.9+

### 渠道可用性

- Bloomberg RSS 接口不稳定，可能被反爬阻断
- 量子位、新智元、AI工具集 403/无法连接，暂时不纳入
- 机器之心是 SPA 应用，WebFetch 只能拿到部分导航内容

## 完整流程文档

详见 [`SKILL.md`](./SKILL.md)。

## License

MIT
