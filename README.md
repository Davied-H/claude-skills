# claude-skills

个人 Claude Code skills 集合，专注把日常信息流和飞书工作流自动化。

## 📦 可用 Skills

| Skill | 说明 | 版本 |
|-------|------|------|
| [lark-ai-news](./lark-ai-news) | 每日 AI 资讯飞书卡片：从 36氪、钛媒体、AIbase、HackerNews、X、HuggingFace 等主流渠道聚合 AI 动态，构建带颜色折叠面板的飞书卡片，支持 cron 定时推送 | 3.1.0 |

## 🔧 安装

### 安装到 Claude Code 全局 skills 目录

```bash
# 方式一：克隆整个仓库
git clone https://github.com/Davied-H/claude-skills.git ~/.claude/skills-repo
ln -s ~/.claude/skills-repo/lark-ai-news ~/.claude/skills/lark-ai-news

# 方式二：只复制某个 skill
git clone https://github.com/Davied-H/claude-skills.git /tmp/claude-skills
cp -r /tmp/claude-skills/lark-ai-news ~/.claude/skills/
```

安装完成后，在 Claude Code 中输入 `/lark-ai-news` 即可触发。

## 📝 Skills 详情

### lark-ai-news

**用途：** 每天早上自动把 AI 行业要闻推送到你自己的飞书，按"国内/国际/论文"分区，带颜色折叠面板。

**信源（v3.1）：**
- 🇨🇳 国内：36氪 AI 频道、钛媒体、AIbase、AITOP100（WebFetch 直拉）
- 🌍 国际：HackerNews、Twitter/X、Reddit r/MachineLearning（opencli-rs）
- 📄 论文：HuggingFace Daily Papers（opencli-rs）

**触发关键词：**
- "发送今日 AI 资讯" → 立即手动发送
- "安装 AI 资讯" / "设置每日 AI 推送" → 配置 crontab 定时任务
- `/lark-ai-news` → 进入交互选择

**依赖：**
- [`lark-cli`](https://github.com/larksuite/lark-cli) — 飞书消息发送
- [`opencli-rs`](https://github.com/autocli-ai/opencli-rs) — 多源内容抓取
- `python3` — 构建卡片 JSON
- `claude` — 定时任务触发的 Claude Code CLI

**卡片示例：**
```
┌──────────────────────────────────────────┐
│  🤖 今日 AI 资讯 · 2026-04-08            │  header (blue)
│  共 22 条 · 来自 36氪/钛媒体/HN/X/HF     │  subtitle
├──────────────────────────────────────────┤
│ ╭──────────────────────────────────╮    │
│ │🇨🇳 国内动态（9 条）            ▼│    │  red-100 header
│ │ • 36氪: ...                     │    │  red-50 body
│ │ • 钛媒体: ...                    │    │
│ ╰──────────────────────────────────╯    │
│ ╭──────────────────────────────────╮    │
│ │🌍 国际要闻（8 条）             ▼│    │  blue-100 header
│ │ • HN: ...                       │    │  blue-50 body
│ ╰──────────────────────────────────╯    │
│ ╭──────────────────────────────────╮    │
│ │📄 今日热门论文（5 条）         ▶│    │  purple-100 header
│ ╰──────────────────────────────────╯    │  (默认折叠)
└──────────────────────────────────────────┘
```

完整文档见 [`lark-ai-news/SKILL.md`](./lark-ai-news/SKILL.md) 和 [`lark-ai-news/README.md`](./lark-ai-news/README.md)。

## 🤝 贡献

欢迎提 Issue 和 PR 改进现有 skills 或贡献新 skills。

## 📜 License

MIT
