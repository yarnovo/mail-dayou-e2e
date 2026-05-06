# mail-dayou-e2e

阿空大邮 (xiaohua) **仓内** e2e 测试 · pytest + Playwright。

跨 agent 端到端 (官网 → xiaohua → chat) 在 `akong-e2e`。本仓只测 xiaohua 内部功能。

## 范围 (v0.2 后启动)

| 测试 | 守护 |
|---|---|
| `test_chat_first_message.py` | 用户首次进 chat 看到 onboarding |
| `test_generate_4_images.py` | POST /api/avatars/generate 真出 4 张图 (URL 200) |
| `test_refusal_celebrity.py` | 让模仿明星 → 拒绝文案 |
| `test_refusal_nsfw.py` | 涉黄 / 涉政 → DashScope 内容审核 + 我们文案 |
| `test_quota_limit.py` | 单用户出图频控 (v0.3) |

## 跑

```bash
uv sync
uv run playwright install chromium
uv run pytest
```

## 跟 akong-e2e 不重复

- akong-e2e: 官网 → m.xiaohua → chat.xiaohua 跳转活 + /health 200
- 本仓: chat 内部交互 + 真出图 + 拒绝场景

## 状态

v0.0 (空) · 等 chat 业务上线 + DashScope 真接通后启动 v0.1。
