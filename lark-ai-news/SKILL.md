---
name: lark-ai-news
version: 1.1.0
description: "每日 AI 资讯飞书卡片：搜索当日最新 AI 行业动态，构建带链接的飞书 interactive 卡片，发送给自己。支持一键安装定时任务。当用户说「安装 AI 资讯」「设置每日 AI 推送」「lark-ai-news setup」时触发安装流程；当用户说「发送今日 AI 资讯」时触发发送流程。"
metadata:
  requires:
    bins: ["lark-cli", "python3", "claude"]
---

# 每日 AI 资讯飞书卡片

> **前置条件：** 先阅读 [`../lark-shared/SKILL.md`](../lark-shared/SKILL.md)，确保已完成 lark-cli 认证。

## 一键安装（推荐）

运行以下安装流程，自动完成所有配置：

### Step 1：获取当前用户 open_id

```bash
lark-cli auth status --as user 2>/dev/null | python3 -c "
import json, sys
data = json.load(sys.stdin)
print(data['userOpenId'])
"
```

记录返回的 `ou_xxx`。

### Step 2：创建执行脚本

将 `OPEN_ID` 替换为 Step 1 获取的值，创建脚本：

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

PROMPT="请执行以下任务：
1. 搜索今天（\$(date '+%Y-%m-%d')）最新的 5-8 条 AI 行业资讯，每条包含标题、摘要(1-2句)、原文链接
2. 用 python3 构建飞书 interactive 卡片 JSON（写入 /tmp/ai_news_card.json），每条新闻标题用 markdown 链接格式 [标题](url) 使其可点击，header template 用 blue
3. 执行命令发送卡片：lark-cli im +messages-send --user-id $OPEN_ID --msg-type interactive --content \\\"\\\$(cat /tmp/ai_news_card.json)\\\" --as user
4. 确认返回 ok:true 表示成功

注意：只搜索真实新闻，不捏造；JSON 中避免使用中文引号；使用 python3 生成 JSON 确保格式正确"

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

## 手动发送

无需安装，直接发送当日资讯：

### Step 1：获取当前用户 open_id

```bash
lark-cli auth status | python3 -c "import json,sys; print(json.load(sys.stdin)['userOpenId'])"
```

### Step 2：搜索今日 AI 资讯

使用 WebSearch 搜索当天最新 AI 新闻，目标 **5-8 条**，每条包含标题、1-2 句摘要、原文链接。只保留真实、可验证的新闻。

### Step 3：构建并发送卡片

```bash
python3 -c "
import json
from datetime import date

today = date.today().strftime('%Y-%m-%d')
news = [
    # {'title': '编号. 标题', 'summary': '摘要', 'url': 'https://...'},
]

elements = []
for item in news:
    content = f'**[{item[\"title\"]}]({item[\"url\"]})**\n{item[\"summary\"]}'
    elements.append({'tag': 'div', 'text': {'tag': 'lark_md', 'content': content}})
    elements.append({'tag': 'hr'})
elements.append({'tag': 'note', 'elements': [{'tag': 'plain_text', 'content': f'由 Claude Code AI Agent 整理 · {today}'}]})

card = {
    'config': {'wide_screen_mode': True},
    'header': {'title': {'tag': 'plain_text', 'content': f'今日 AI 资讯 · {today}'}, 'template': 'blue'},
    'elements': elements
}
with open('/tmp/ai_news_card.json', 'w') as f:
    json.dump(card, f, ensure_ascii=False)
print('Card JSON written')
"

lark-cli im +messages-send \
  --user-id <open_id> \
  --msg-type interactive \
  --content "$(cat /tmp/ai_news_card.json)" \
  --as user
```

## 权限

| 操作 | 所需 scope |
|------|-----------|
| 发送消息 | `im:message.send_as_user`、`im:message` |

如遇权限错误：`lark-cli auth login --scope "im:message.send_as_user im:message"`

## 卸载

```bash
# 删除 crontab 条目
(crontab -l 2>/dev/null | grep -v "daily-ai-news") | crontab -
# 删除脚本
rm -f "$HOME/.claude/scripts/daily-ai-news.sh"
```
