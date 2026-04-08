---
name: lark-ai-news
version: 3.1.0
description: "每日 AI 资讯飞书卡片：从主流渠道（36氪、钛媒体、AIbase、AITOP100、HackerNews、Twitter/X、Hugging Face 等）聚合当日 AI 行业动态，构建带颜色边框的分区折叠卡片发送到飞书。支持一键安装定时任务。当用户说「安装 AI 资讯」「设置每日 AI 推送」「lark-ai-news setup」时触发安装流程；当用户说「发送今日 AI 资讯」时触发发送流程。"
metadata:
  requires:
    bins: ["lark-cli", "python3", "claude", "opencli-rs"]
---

# 每日 AI 资讯飞书卡片

> **前置条件：** 先阅读 [`../lark-shared/SKILL.md`](../lark-shared/SKILL.md)，确保已完成 lark-cli 认证。

---

## 信源策略

**核心原则：从主流、权威渠道直接拉取，而非泛搜索。** 分三组并行获取，目标 **15-20 条**新闻。

### 🇨🇳 国内媒体平台

| 渠道 | 抓取方式 | 说明 |
|------|---------|------|
| **36氪 AI 频道** | `WebFetch` https://36kr.com/information/AI/ | 创投视角，侧重 AI 行业分析和融资动态 |
| **钛媒体** | `WebFetch` https://www.tmtpost.com/ | 企业级 AI 落地和产业报道 |
| **AIbase** | `WebFetch` https://www.aibase.cn/ 或 https://news.aibase.cn/ | 国内较早的 AI 垂直资讯平台 |
| **AITOP100** | `WebFetch` https://www.aitop100.cn/ | 聚合 AI 产品发布和每日资讯 |
| **机器之心** | `WebFetch` https://www.jiqizhixin.com/ | AI 论文解读和技术研究（SPA 渲染，内容可能有限） |

> **注意：** 量子位(403)、新智元(无法连接)、AI工具集(403) 经测试无法直接抓取，暂不纳入。如后续恢复可重新加入。

### 🌍 国际渠道

| 渠道 | 抓取方式 | 说明 |
|------|---------|------|
| **HackerNews 热门** | `opencli-rs hackernews top --limit 30 -f json` | 技术社区风向标，筛选 AI 相关条目 |
| **Twitter/X 搜索** | `opencli-rs twitter search "AI OR LLM OR GPT OR Claude OR Gemini" --limit 20 -f json` | 实时动态，大厂官宣和 KOL 观点 |
| **Hugging Face 热门论文** | `opencli-rs hf top --limit 10 --period daily -f json` | 一手感知开源模型和学术前沿 |
| **Reddit r/MachineLearning** | `opencli-rs reddit subreddit MachineLearning --limit 15 --sort hot -f json` | 学术/工程社区热帖 |

### 值得关注的 X/Twitter AI 账号（搜索时可按需追加）

- `@OpenAI` / `@AnthropicAI` / `@GoogleDeepMind` / `@MetaAI` — 大厂官方
- `@ylecun` / `@kaborloff` / `@DrJimFan` / `@emad` — AI 领域 KOL
- `@_akhaliq` / `@ai_pub` — AI 论文/新闻聚合

---

## 卡片模板

使用飞书卡片 **schema 2.0** 的 `collapsible_panel` 折叠面板，按来源分区：

```
┌──────────────────────────────────────────┐
│  🤖 今日 AI 资讯 · 2026-04-08            │  ← header (blue)
│  共 22 条 · 来自 36氪/钛媒体/HN/X/HF     │  ← subtitle
├──────────────────────────────────────────┤
│ ╭──────────────────────────────────╮    │
│ │🇨🇳 国内动态（9 条）            ▼│    │  ← red-100 背景 + 圆角边框
│ ├──────────────────────────────────┤    │     expanded=true
│ │ • 36氪: ...                     │    │     body bg = red-50
│ │ • 钛媒体: ...                    │    │
│ │ • AIbase: ...                   │    │
│ ╰──────────────────────────────────╯    │
│ ╭──────────────────────────────────╮    │
│ │🌍 国际要闻（8 条）             ▼│    │  ← blue-100 背景 + 圆角边框
│ ├──────────────────────────────────┤    │     expanded=true
│ │ • HN: ...                       │    │     body bg = blue-50
│ │ • X: ...                        │    │
│ ╰──────────────────────────────────╯    │
│ ╭──────────────────────────────────╮    │
│ │📄 今日热门论文（5 条）         ▶│    │  ← purple-100 背景 + 圆角边框
│ ╰──────────────────────────────────╯    │     expanded=false (折叠)
│ *via 36氪/钛媒体/AIbase/HN/X/HF*        │
└──────────────────────────────────────────┘
```

### JSON 结构参考

```json
{
  "schema": "2.0",
  "config": { "wide_screen_mode": true },
  "header": {
    "title": { "tag": "plain_text", "content": "今日 AI 资讯 · {date}" },
    "subtitle": { "tag": "plain_text", "content": "共 N 条 · 来自 36氪 / 钛媒体 / AIbase / HackerNews / X / HuggingFace" },
    "template": "blue"
  },
  "body": {
    "elements": [
      {
        "tag": "collapsible_panel",
        "expanded": true,
        "background_color": "red-50",
        "header": {
          "title": { "tag": "markdown", "content": "**🇨🇳 国内动态（N 条）**" },
          "background_color": "red-100",
          "vertical_align": "center",
          "padding": "4px 0px 4px 8px",
          "icon": { "tag": "standard_icon", "token": "arrow_down_outlined", "color": "grey", "size": "16px 16px" },
          "icon_position": "right",
          "icon_expanded_angle": -180
        },
        "border": { "color": "red-100", "corner_radius": "8px" },
        "vertical_spacing": "8px",
        "padding": "4px 12px 4px 12px",
        "elements": [
          { "tag": "markdown", "content": "**[标题](url)**\n摘要 · via 36氪" },
          { "tag": "hr" }
        ]
      },
      {
        "tag": "collapsible_panel",
        "expanded": true,
        "background_color": "blue-50",
        "header": {
          "title": { "tag": "markdown", "content": "**🌍 国际要闻（N 条）**" },
          "background_color": "blue-100",
          "vertical_align": "center",
          "padding": "4px 0px 4px 8px",
          "icon": { "tag": "standard_icon", "token": "arrow_down_outlined", "color": "grey", "size": "16px 16px" },
          "icon_position": "right",
          "icon_expanded_angle": -180
        },
        "border": { "color": "blue-100", "corner_radius": "8px" },
        "vertical_spacing": "8px",
        "padding": "4px 12px 4px 12px",
        "elements": [...]
      },
      {
        "tag": "collapsible_panel",
        "expanded": false,
        "background_color": "purple-50",
        "header": {
          "title": { "tag": "markdown", "content": "**📄 今日热门论文（N 条）**" },
          "background_color": "purple-100",
          "vertical_align": "center",
          "padding": "4px 0px 4px 8px",
          "icon": { "tag": "standard_icon", "token": "arrow_down_outlined", "color": "grey", "size": "16px 16px" },
          "icon_position": "right",
          "icon_expanded_angle": -180
        },
        "border": { "color": "purple-100", "corner_radius": "8px" },
        "vertical_spacing": "8px",
        "padding": "4px 12px 4px 12px",
        "elements": [...]
      },
      {
        "tag": "markdown",
        "content": "*via 36氪 / 钛媒体 / AIbase / AITOP100 / HN / X / HuggingFace · Claude Code · {date}*"
      }
    ]
  }
}
```

### 面板样式规则

| 区块 | background_color | header 背景 | border 颜色 | 默认展开 |
|------|-----------------|-------------|-------------|---------|
| 🇨🇳 国内动态 | `red-50` | `red-100` | `red-100` | 是 |
| 🌍 国际要闻 | `blue-50` | `blue-100` | `blue-100` | 是 |
| 📄 热门论文 | `purple-50` | `purple-100` | `purple-100` | 否 |

- 每个面板标题使用 `markdown` tag 加粗
- 右侧箭头图标 `arrow_down_outlined`，展开时旋转 -180°
- 圆角 `8px`，内边距 `4px 12px`
- 内容项之间用 `hr` 分隔，使用 `markdown` tag（schema v2 不支持 `div` + `lark_md` 和 `note`）

---

## 手动发送

### Step 1：获取当前用户 open_id

```bash
lark-cli auth status | python3 -c "import json,sys; print(json.load(sys.stdin)['userOpenId'])"
```

### Step 2：并行拉取多源数据

**同时执行以下三组**（使用 Bash 并行调用或多个 Bash tool call）：

**第一组：国内媒体（WebFetch 并行）**
- `WebFetch` https://36kr.com/information/AI/ → 提取 AI 新闻标题+链接
- `WebFetch` https://www.tmtpost.com/ → 提取 AI 相关新闻
- `WebFetch` https://www.aibase.cn/ → 提取 AI 新闻
- `WebFetch` https://www.aitop100.cn/ → 提取 AI 新闻

**第二组：国际渠道（opencli-rs 并行）**
```bash
opencli-rs hackernews top --limit 30 -f json
opencli-rs twitter search "AI OR LLM OR GPT OR Claude" --limit 20 -f json
opencli-rs reddit subreddit MachineLearning --limit 15 --sort hot -f json
```

**第三组：学术论文**
```bash
opencli-rs hf top --limit 10 --period daily -f json
```

### Step 3：筛选与分区

从拉取的数据中，按以下标准筛选 **15-20 条**：

1. **相关性**：必须与 AI/ML/LLM 直接相关
2. **时效性**：优先当天或近 24 小时内的内容
3. **去重**：同一事件只保留来源最权威的一条
4. **多样性**：覆盖模型发布、产业动态、监管政策、开源项目、学术突破等
5. **来源标注**：每条标注来源（36氪 / 钛媒体 / AIbase / HN / X 等）

分三个区：
- **🇨🇳 国内动态**：5-8 条，来自 36氪/钛媒体/AIbase/AITOP100
- **🌍 国际要闻**：5-8 条，来自 HN/X/Reddit
- **📄 今日热门论文**：3-5 条，来自 Hugging Face（折叠）

### Step 4：构建并发送卡片

用 python3 构建 schema 2.0 的折叠卡片 JSON，写入 `/tmp/ai_news_card.json`，然后发送：

```bash
lark-cli im +messages-send \
  --user-id <open_id> \
  --msg-type interactive \
  --content "$(cat /tmp/ai_news_card.json)" \
  --as user
```

---

## 一键安装定时任务

### Step 1：获取当前用户 open_id

```bash
lark-cli auth status 2>/dev/null | python3 -c "
import json, sys
data = json.load(sys.stdin)
print(data['userOpenId'])
"
```

记录返回的 `ou_xxx`。

### Step 2：创建执行脚本

```bash
OPEN_ID="<上一步获取的 ou_xxx>"
SCRIPT_DIR="$HOME/.claude/scripts"
SCRIPT_PATH="$SCRIPT_DIR/daily-ai-news.sh"
CLAUDE_BIN="$(which claude)"

mkdir -p "$SCRIPT_DIR"

cat > "$SCRIPT_PATH" << SCRIPT
#!/bin/bash
# 每日 AI 资讯定时任务 - 每天 07:00 CST (23:00 UTC)
set -e

LOG_FILE="\$HOME/.claude/scripts/daily-ai-news.log"
CLAUDE_BIN="$CLAUDE_BIN"

echo "[\$(date '+%Y-%m-%d %H:%M:%S')] Starting daily AI news task..." >> "\$LOG_FILE"

export PATH="/opt/homebrew/bin:/usr/local/bin:\$HOME/.local/bin:/usr/bin:/bin:\$PATH"
export HOME=\$HOME

PROMPT="请执行 /lark-ai-news 技能的手动发送流程：
1. 并行从多源渠道拉取 AI 资讯：
   - 国内：WebFetch 36氪AI频道、钛媒体、AIbase、AITOP100
   - 国际：opencli-rs hackernews top、twitter search AI、reddit r/MachineLearning
   - 论文：opencli-rs hf top
2. 筛选去重后保留 15-20 条高质量新闻，分三区：国内动态(5-8)、国际要闻(5-8)、热门论文(3-5)
3. 用 python3 构建飞书 schema 2.0 折叠卡片 JSON，国内和国际 expanded=true，论文 expanded=false
4. 发送：lark-cli im +messages-send --user-id $OPEN_ID --msg-type interactive --content \\\"\\\$(cat /tmp/ai_news_card.json)\\\" --as user
5. 确认 ok:true

使用 opencli-rs 和 WebFetch 从主流渠道获取。只保留真实新闻，不捏造。"

"\$CLAUDE_BIN" -p "\$PROMPT" \\
  --dangerously-skip-permissions \\
  --allowedTools "Bash,WebSearch,WebFetch" \\
  >> "\$LOG_FILE" 2>&1

echo "[\$(date '+%Y-%m-%d %H:%M:%S')] Task completed." >> "\$LOG_FILE"
SCRIPT

chmod +x "$SCRIPT_PATH"
echo "Script created: $SCRIPT_PATH"
```

### Step 3：设置 crontab（每天 07:00 CST）

```bash
SCRIPT_PATH="$HOME/.claude/scripts/daily-ai-news.sh"
(crontab -l 2>/dev/null | grep -v "daily-ai-news"; \
 echo "# 每日 AI 资讯 - 07:00 CST (23:00 UTC)"; \
 echo "0 23 * * * $SCRIPT_PATH") | crontab -
crontab -l | grep daily-ai-news
```

### Step 4：立即测试

```bash
bash "$HOME/.claude/scripts/daily-ai-news.sh"
tail -f "$HOME/.claude/scripts/daily-ai-news.log"
```

---

## 权限

| 操作 | 所需 scope |
|------|-----------|
| 发送消息 | `im:message.send_as_user`、`im:message` |

如遇权限错误：`lark-cli auth login --scope "im:message.send_as_user im:message"`

## 卸载

```bash
(crontab -l 2>/dev/null | grep -v "daily-ai-news") | crontab -
rm -f "$HOME/.claude/scripts/daily-ai-news.sh"
```
