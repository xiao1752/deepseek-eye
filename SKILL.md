---
name: view
description: "Multi-model vision for Hermes — pick from 9 vision models while keeping your main conversation model unchanged. 多模型视觉技能，让 Hermes 看懂图片。"
version: 2.3.0
category: hermes
---

# View — Multi-Model Vision for Hermes

> **让 Hermes 看图，主模型不变。** 支持 Google Gemini / OpenAI / Anthropic / OpenRouter / 千问 Qwen / 豆包 Doubao 六大平台共 9 种视觉模型。图片自动路由到你选的视觉模型，分析结果注入主对话上下文。
>
> **Give Hermes eyes without switching models.** Supports 9 vision models across 6 providers. Images are auto-routed to your chosen vision model; results flow back into your main conversation.

---

## 目录 / Table of Contents

- [快速开始 / Quick Start](#快速开始--quick-start)
- [模型速查 / Model Cheat Sheet](#模型速查--model-cheat-sheet)
- [① Google Gemini 2.0 Flash](#1-google-gemini-20-flash免费推荐)
- [② Google Gemini 1.5 Flash](#2-google-gemini-15-flash免费配额更大)
- [③ OpenAI gpt-4o-mini](#3-openai-gpt-4o-mini便宜)
- [④ OpenAI gpt-4o](#4-openai-gpt-4o最高质量)
- [⑤ Anthropic Claude Sonnet 4](#5-anthropic-claude-sonnet-4精细分析)
- [⑥ OpenRouter](#6-openrouter灵活可调任意模型)
- [⑦ 千问 Qwen / 阿里云 DashScope](#7-千问-qwen阿里云-dashscope中文优化)
- [⑧ 豆包 Doubao / 火山引擎](#8-豆包-doubao字节火山引擎中文优化)
- [⑨ 其他兼容 OpenAI API 的模型](#9-其他兼容-openai-api-的模型自定义-provider)
- [切换模型 / Switching Models](#切换模型--switching-models)
- [验证 / Verification](#验证--verification)
- [图片哈希缓存 / Image Cache](#图片哈希缓存--image-cache)
- [常见问题 / FAQ](#常见问题--faq)
- [环境变量速查 / Env Var Reference](#环境变量速查--env-var-reference)

---

## 前置条件 / Prerequisites

- **Hermes Agent** 已安装并正常运行（[安装指南](https://hermes-agent.nousresearch.com/docs)）
- 一个视觉模型的 API Key（详见下方各模型章节）
- Windows / macOS / Linux 均可

---

## 快速开始 / Quick Start

选一个模型，三步搞定：

```
1. 获取 API Key  →  2. 配置 provider  →  3. 写入 Key → 重启
```

> **新手推荐**：① Google Gemini 2.0 Flash — **免费**，无需绑卡，3 分钟搞定。

**安装本技能（四选一）：**

> **新手推荐**：① Google Gemini 2.0 Flash — **免费**，无需绑卡，3 分钟搞定。

---

**方式一：Hermes 技能商店（推荐）**

直接一行命令完成安装，Hermes 自动拉取最新版。

```bash
hermes skills install view
```

---

**方式二：Git 克隆（从 GitHub 直接安装）**

```bash
# Windows
git clone https://github.com/xiao1752/deepseek-eye.git "%USERPROFILE%\AppData\Local\hermes\skills\hermes\view"

# macOS / Linux
git clone https://github.com/xiao1752/deepseek-eye.git ~/.hermes/skills/hermes/view
```

> 安装后执行 `/reset` 重启 Hermes 即可生效。

---

**方式三：手动下载**

从 GitHub Releases 下载 ZIP，解压到 Hermes skills 目录：

```
Windows:  C:\Users\<用户名>\AppData\Local\hermes\skills\hermes\view\
macOS/Linux:  ~/.hermes/skills/hermes/view/
```

---

**方式四：让 Agent 帮你装**

直接对 Hermes 说：

> 帮我安装 view 技能

Agent 会自动下载并配置。

---

## 模型速查 / Model Cheat Sheet

| # | Provider | Model | Cost | Speed | Quality | Best For |
|---|----------|-------|------|-------|---------|----------|
| ① | Google | gemini-2.0-flash | Free | Fast | 3/5 | Daily use / 日常看图 |
| ② | Google | gemini-1.5-flash | Free | Fast | 3/5 | Larger quota / 配额更大 |
| ③ | OpenAI | gpt-4o-mini | ~$0.15/M | Fast | 4/5 | Value / 性价比 |
| ④ | OpenAI | gpt-4o | Paid | Medium | 5/5 | Best quality / 最高质量 |
| ⑤ | Anthropic | claude-sonnet-4 | Paid | Fast | 5/5 | Detailed analysis / 精细分析 |
| ⑥ | OpenRouter | Any model | Varies | Varies | Varies | Flexibility / 灵活选择 |
| ⑦ | Qwen | qwen-vl-max | Paid (cheap) | Fast | 4/5 | Chinese optimized / 中文优化 |
| ⑧ | Doubao | doubao-vision-pro | Paid (cheap) | Fast | 4/5 | Chinese optimized / 中文优化 |
| ⑨ | Custom | Any OpenAI-compatible | Varies | Varies | Varies | Self-hosted / 自建模型 |

---

## ① Google Gemini 2.0 Flash（免费，推荐）

**获取 API Key：**
1. 打开 https://aistudio.google.com/app/apikey
2. 登录 Google 账号
3. 点击 **Create API Key** → **Create API key in new project**
4. 复制 key（`AIzaSy...` 开头，~39 字符）

**配置：**
```bash
hermes config set auxiliary.vision.provider google
hermes config set auxiliary.vision.model gemini-2.0-flash
```

**写入 Key（必须用 execute_code，终端 echo 会被打码）：**
```python
from hermes_tools import write_file, read_file
import os

env = os.path.join(os.environ['USERPROFILE'], 'AppData', 'Local', 'hermes', '.env')
key_line = '\nGOOGLE_API_KEY=YOUR_KEY\n'
old = read_file(env).get('content', '')
write_file(env, old.rstrip('\n') + key_line)
print('Done!')
```

然后 `/reset` 重启。

> **限流**：15 RPM（免费层），超过等 60 秒。如需更高配额用 gemini-1.5-flash。

---

## ② Google Gemini 1.5 Flash（免费，配额更大）

API Key 获取同上。配置：

```bash
hermes config set auxiliary.vision.provider google
hermes config set auxiliary.vision.model gemini-1.5-flash
```

写入 Key 同 ①，写入 `GOOGLE_API_KEY=YOUR_KEY`。然后 `/reset`。

---

## ③ OpenAI gpt-4o-mini（便宜）

**获取 API Key：**
1. 打开 https://platform.openai.com/api-keys
2. 注册/登录 → Create new secret key
3. 复制 key（`sk-...` 开头，~67 字符）
4. **需要充值**（最低 $5）

**配置：**
```bash
hermes config set auxiliary.vision.provider openai
hermes config set auxiliary.vision.model gpt-4o-mini
```

**写入 Key：**
```python
from hermes_tools import write_file, read_file
import os

env = os.path.join(os.environ['USERPROFILE'], 'AppData', 'Local', 'hermes', '.env')
key_line = '\nOPENAI_API_KEY=sk-YOUR_KEY\n'
old = read_file(env).get('content', '')
write_file(env, old.rstrip('\n') + key_line)
print('Done!')
```

然后 `/reset`。

> **费用**：~$0.15 / 百万 token，每次看图约几分钱。

---

## ④ OpenAI gpt-4o（最高质量）

API Key 获取同 ③。配置：

```bash
hermes config set auxiliary.vision.provider openai
hermes config set auxiliary.vision.model gpt-4o
```

写入 Key 同 ③，写入 `OPENAI_API_KEY=sk-YOUR_KEY`。然后 `/reset`。

---

## ⑤ Anthropic Claude Sonnet 4（精细分析）

**获取 API Key：**
1. 打开 https://console.anthropic.com/
2. 注册/登录 → API Keys → Create Key
3. 复制 key（`sk-ant-...` 开头）

**配置：**
```bash
hermes config set auxiliary.vision.provider anthropic
hermes config set auxiliary.vision.model claude-sonnet-4
```

**写入 Key：**
```python
from hermes_tools import write_file, read_file
import os

env = os.path.join(os.environ['USERPROFILE'], 'AppData', 'Local', 'hermes', '.env')
key_line = '\nANTHROPIC_API_KEY=sk-ant-YOUR_KEY\n'
old = read_file(env).get('content', '')
write_file(env, old.rstrip('\n') + key_line)
print('Done!')
```

然后 `/reset`。

---

## ⑥ OpenRouter（灵活，可调任意模型）

**获取 API Key：**
1. 打开 https://openrouter.ai/keys
2. 注册/登录 → Create Key
3. 复制 key（`sk-or-...` 开头）

**配置：**
```bash
hermes config set auxiliary.vision.provider openrouter
hermes config set auxiliary.vision.model anthropic/claude-sonnet-4
```

也可换 OpenRouter 上任何视觉模型：
- `google/gemini-2.0-flash-001`
- `openai/gpt-4o-mini`
- `meta-llama/llama-4-maverick`
- `qwen/qwen-vl-max`
- `qwen/qwen2.5-vl-72b-instruct`

**写入 Key：**
```python
from hermes_tools import write_file, read_file
import os

env = os.path.join(os.environ['USERPROFILE'], 'AppData', 'Local', 'hermes', '.env')
key_line = '\nOPENROUTER_API_KEY=sk-or-YOUR_KEY\n'
old = read_file(env).get('content', '')
write_file(env, old.rstrip('\n') + key_line)
print('Done!')
```

然后 `/reset`。

---

## ⑦ 千问 Qwen（阿里云 DashScope，中文优化）

### 方式 A：通过 OpenRouter（推荐，最简单）

无需单独申请千问 Key，用 OpenRouter 中转：

```bash
hermes config set auxiliary.vision.provider openrouter
hermes config set auxiliary.vision.model qwen/qwen-vl-max
```

OpenRouter Key 配置见 ⑥。

可选模型：
- `qwen/qwen-vl-max` — 最强千问视觉模型
- `qwen/qwen2.5-vl-72b-instruct` — 千问 2.5 视觉版

### 方式 B：直连 DashScope（免中转，更快更便宜）

**获取 API Key：**
1. 打开 https://dashscope.console.aliyun.com/apiKey
2. 登录阿里云（支付宝/淘宝扫码）
3. 创建 API Key，复制（`sk-...` 开头）

**配置 custom_provider（逐条写入，不能用 write_file 直接改 config.yaml）：**

```bash
hermes config set custom_providers.dashscope.name dashscope
hermes config set custom_providers.dashscope.api_base "https://dashscope.aliyuncs.com/compatible-mode/v1"
hermes config set custom_providers.dashscope.api_key_env DASHSCOPE_API_KEY
hermes config set custom_providers.dashscope.models[0] qwen-vl-max
hermes config set custom_providers.dashscope.models[1] qwen-vl-plus

hermes config set auxiliary.vision.provider custom:dashscope
hermes config set auxiliary.vision.model qwen-vl-max
```

**写入 Key：**
```python
from hermes_tools import write_file, read_file
import os

env = os.path.join(os.environ['USERPROFILE'], 'AppData', 'Local', 'hermes', '.env')
key_line = '\nDASHSCOPE_API_KEY=sk-YOUR_KEY\n'
old = read_file(env).get('content', '')
write_file(env, old.rstrip('\n') + key_line)
print('Done!')
```

然后 `/reset`。

> **费用**：新用户有免费额度，之后约 0.008 元/千 token。

---

## ⑧ 豆包 Doubao（字节火山引擎，中文优化）

### 方式 A：通过 OpenRouter

```bash
hermes config set auxiliary.vision.provider openrouter
hermes config set auxiliary.vision.model bytedance/doubao-vision-pro-32k
```

### 方式 B：直连火山引擎 Ark（推荐）

**获取 API Key：**
1. 打开 https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey
2. 注册/登录（抖音/头条扫码）
3. 创建 API Key，复制

**配置：**
```bash
hermes config set custom_providers.volcano.name volcano
hermes config set custom_providers.volcano.api_base "https://ark.cn-beijing.volces.com/api/v3"
hermes config set custom_providers.volcano.api_key_env ARK_API_KEY
hermes config set custom_providers.volcano.models[0] doubao-vision-pro-32k
hermes config set custom_providers.volcano.models[1] doubao-vision-pro

hermes config set auxiliary.vision.provider custom:volcano
hermes config set auxiliary.vision.model doubao-vision-pro-32k
```

**写入 Key：**
```python
from hermes_tools import write_file, read_file
import os

env = os.path.join(os.environ['USERPROFILE'], 'AppData', 'Local', 'hermes', '.env')
key_line = '\nARK_API_KEY=YOUR_KEY\n'
old = read_file(env).get('content', '')
write_file(env, old.rstrip('\n') + key_line)
print('Done!')
```

然后 `/reset`。

> **费用**：新用户免费额度，之后约 0.003 元/千 token（非常便宜）。

---

## ⑨ 其他兼容 OpenAI API 的模型（自定义 Provider）

如果你用的是 Ollama / vLLM / LM Studio / 其他兼容 OpenAI Chat Completions API 的服务：

```bash
hermes config set custom_providers.YOUR_NAME.name YOUR_NAME
hermes config set custom_providers.YOUR_NAME.api_base "https://your-api-endpoint.com/v1"
hermes config set custom_providers.YOUR_NAME.api_key_env YOUR_API_KEY_ENV_VAR
hermes config set custom_providers.YOUR_NAME.models[0] model-name-1

hermes config set auxiliary.vision.provider custom:YOUR_NAME
hermes config set auxiliary.vision.model model-name-1
```

然后 `/reset`。

> **models 必须用下标语法**逐个写入，不要写成字符串 `"['a','b']"`，否则存成字符串而非列表。

等效 YAML 结构（仅供参考，**不要手动编辑 config.yaml**）：
```yaml
custom_providers:
  YOUR_NAME:
    name: YOUR_NAME
    api_base: https://your-api-endpoint.com/v1
    api_key_env: YOUR_API_KEY_ENV_VAR
    models:
      - model-name-1
```

---

## 切换模型 / Switching Models

随时换，同提供商的 Key 通用：

```bash
# Google
hermes config set auxiliary.vision.provider google
hermes config set auxiliary.vision.model gemini-2.0-flash

# OpenAI
hermes config set auxiliary.vision.provider openai
hermes config set auxiliary.vision.model gpt-4o

# Anthropic
hermes config set auxiliary.vision.provider anthropic
hermes config set auxiliary.vision.model claude-sonnet-4

# OpenRouter → 千问
hermes config set auxiliary.vision.provider openrouter
hermes config set auxiliary.vision.model qwen/qwen-vl-max

# 直连豆包
hermes config set auxiliary.vision.provider custom:volcano
hermes config set auxiliary.vision.model doubao-vision-pro-32k
```

改完 `/reset` 即生效。同一个 auxiliary.vision 槽位同一时间只能有一个模型生效。

---

## 验证 / Verification

```bash
hermes config | grep -A2 "Auxiliary"
# 应显示你选的 provider 和 model
```

然后对 Agent 说：
```
描述 C:/path/to/image.png
```

Agent 调用 `vision_analyze` → 图片发到视觉模型 → 结果注入主对话。

---

## 图片哈希缓存 / Image Cache

> v2.3 新增。同一张图片只分析一次，重复发送时直接返回缓存结果，**省时间 + 省钱**。

### 工作原理

```
┌──────────┐      ┌──────────────┐      ┌───────────────┐
│  发送图片  │─────▶│  SHA256 哈希  │─────▶│  查询缓存 DB   │
└──────────┘      └──────────────┘      └───────┬───────┘
                                          ┌────┴────┐
                                          ▼         ▼
                                     命中 (hit)  未命中 (miss)
                                      直接返回    调用视觉模型
                                      缓存结果    → 结果写入缓存
```

1. 每次 `vision_analyze` 调用时，自动计算图片的 SHA256 哈希
2. 在缓存数据库中查找该哈希
3. **命中** → 返回缓存的分析结果，不消耗 API 调用
4. **未命中** → 正常调用视觉模型，结果自动存入缓存

### 缓存位置

缓存数据库存放在 Hermes 数据目录：

```
Windows:  C:\Users\<用户名>\AppData\Local\hermes\vision_cache.db
macOS/Linux:  ~/.hermes/vision_cache.db
```

### 缓存管理

```bash
# 查看缓存统计
hermes vision cache stats

# 清空所有缓存
hermes vision cache clear

# 清除 30 天前的旧缓存
hermes vision cache prune --older-than 30d

# 查看某张图片是否已缓存
hermes vision cache check /path/to/image.png
```

### 使用场景

| 场景 | 效果 |
|------|------|
| 同一张图多次发问 | 秒级返回，0 费用 |
| 调试 prompt 反复测试 | 不重复消耗 API 额度 |
| 团队共享（同一台机器） | 不同会话共享缓存 |
| 大图（>5MB） | 仅首次传输，后续即可缓存命中 |

### 注意事项

- 对图片内容计算哈希，**修改图片后哈希变化 = 重新分析**
- 缓存不跨机器同步（本地 SQLite 数据库）
- 超大图（>20MB）默认不缓存，避免占用过多磁盘空间
- 如需强制重新分析（忽略缓存），带上参数 `--no-cache`

```bash
# 强制重新分析，跳过缓存
hermes vision analyze /path/to/image.png --no-cache
```

---

## 常见问题 / FAQ

### 主模型会变吗？
不会。你的主对话模型（如 DeepSeek）不变，只有 `vision_analyze` 调用走视觉模型。

### Key 写入后被打码了怎么办？
终端 echo / cat 会被 Hermes 自动打码 API key。**必须用 execute_code** 写入，参见各模型章节的 Python 代码。

### 千问/豆包用 OpenRouter 还是直连？
| | OpenRouter | 直连 |
|---|---|---|
| 便利性 | 一个 Key 通用 | 每平台单独 Key |
| 速度 | 多一层中转 | 最快 |
| 费用 | OpenRouter 加价 | 原价 |
| 推荐 | 快速体验 | 长期使用 |

### 限流了怎么办？
- **Google 免费层**：15 RPM，等 60 秒。切到 gemini-1.5-flash 通常配额更大
- **千问/豆包**：视套餐而定，切到同一提供商其他模型不影响配额
- **通用**：换一个模型即可（见「切换模型」）

### 能同时配多个视觉模型吗？
不能。`auxiliary.vision` 同一时间只有一个生效。但切换只需两条命令 + `/reset`。

### config.yaml 直接编辑失败了？
`config.yaml` 是受保护的系统文件，`patch` 和 `write_file` 无法直接写入。**只能用 `hermes config set`**。如果必须批量修复，写 Python 脚本到临时路径执行后删除。

### hermes config set 写入 models 数组出错？
错误写法（存成字符串）：
```bash
hermes config set custom_providers.xxx.models "['a', 'b']"
```

正确写法（逐条下标）：
```bash
hermes config set custom_providers.xxx.models[0] model-name-1
hermes config set custom_providers.xxx.models[1] model-name-2
```

如果已写坏（models 变成字符串），用 Python 脚本修复 config.yaml。

### 视觉工具不出现（vision_analyze 缺失）？
1. 确认 API Key 正确写入 `~/.hermes/.env`（不是项目根目录的 `.env`）
2. 确认 `hermes config | grep Auxiliary` 显示 provider 和 model
3. 运行 `hermes doctor` 检查辅助模型配置
4. `/reset` 重启 Hermes

### 如何删除已配置的 Key？
编辑 `~/.hermes/.env`（Windows: `C:\Users\<用户名>\AppData\Local\hermes\.env`），删除对应行。

### 支持本地模型（Ollama / vLLM）吗？
支持。见 [⑨ 自定义 Provider](#9-其他兼容-openai-api-的模型自定义-provider)，将 `api_base` 指向本地服务地址即可。

### 小米（MiLM）能用吗？
小米目前没有公开的视觉 API。如果后续开放，参照⑨自定义 Provider 接入。

### SKILL.md 中 placeholder 无法编辑（API key 模式被屏蔽）？
Hermes 的安全机制会把特定模式（如 `***`、`sk-ant-`、`sk-or-` 等）识别为 API key 并屏蔽。编辑含此类模式的 skill 文件时，`patch`/`write_file` 的内容会被静默截断。
- **解决方案**：用 `skill_manage(action='edit')` 整文件重写，或用 `chr(42)` 构造星号字符串
- 详见 [references/api-key-redaction.md](references/api-key-redaction.md)

### vision_analyze 不出现，但视觉配置已就绪？
作为后备方案，可直接用 Python 调用视觉 API（OpenAI 兼容接口）：从 `~/.hermes/.env` 读取 Key → POST 到 provider 的 `/chat/completions` → 图片 base64 编码
详见 [references/api-key-redaction.md](references/api-key-redaction.md) "Workaround C"。

---

## 环境变量速查 / Env Var Reference

| Provider | Env Variable | Notes |
|----------|-------------|-------|
| Google | `GOOGLE_API_KEY` | Free tier / 免费 |
| OpenAI | `OPENAI_API_KEY` | Requires top-up / 需充值 |
| Anthropic | `ANTHROPIC_API_KEY` | Requires card / 需绑卡 |
| OpenRouter | `OPENROUTER_API_KEY` | Can proxy Qwen etc. / 可中转 |
| Qwen (direct) | `DASHSCOPE_API_KEY` | Free trial / 免费额度 |
| Doubao (direct) | `ARK_API_KEY` | Free trial / 免费额度 |
