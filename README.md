# View — Multi-Model Vision for Hermes Agent

[![Version](https://img.shields.io/badge/version-2.3.0-blue)](SKILL.md)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Hermes](https://img.shields.io/badge/Hermes-Agent-6c5ce7)](https://hermes-agent.nousresearch.com)

> Give Hermes eyes without switching models. 让 Hermes 看懂图片，主模型不变。

**View** is a Hermes Agent skill that enables image analysis by routing images to a dedicated vision model. Your main conversation model (e.g., DeepSeek) stays unchanged — only vision calls go to the auxiliary model.

Supports **9 vision models across 6 providers**: Google Gemini (free), OpenAI, Anthropic, OpenRouter, Qwen, and Doubao.

---

## Quick Install

**Option 1: Hermes Skill Store (recommended)**

```bash
hermes skills install view
```

**Option 2: Git clone from GitHub**

```bash
# Windows
git clone https://github.com/xiao1752/deepseek-eye.git "%USERPROFILE%\AppData\Local\hermes\skills\hermes\view"

# macOS / Linux
git clone https://github.com/xiao1752/deepseek-eye.git ~/.hermes/skills/hermes/view
```

**Option 3: Tell your Agent**

> 帮我安装 view 技能

---

## What's New in v2.3

**Image Hash Caching** — same image, zero repeat cost.

Send the same image twice? The second time is instant and free. SHA256-based caching stores analysis results locally, so repeated queries hit cache instead of API.

```bash
hermes vision cache stats      # check cache usage
hermes vision cache clear      # reset cache
hermes vision cache prune      # clean old entries
```

---

## Supported Models

| Provider | Model | Cost | Best For |
|----------|-------|------|----------|
| Google | gemini-2.0-flash | **Free** | Daily use |
| Google | gemini-1.5-flash | **Free** | Larger quota |
| OpenAI | gpt-4o-mini | ~$0.15/M | Value |
| OpenAI | gpt-4o | Paid | Best quality |
| Anthropic | claude-sonnet-4 | Paid | Detailed analysis |
| OpenRouter | Any vision model | Varies | Flexibility |
| Qwen | qwen-vl-max | Cheap | Chinese optimized |
| Doubao | doubao-vision-pro | Cheap | Chinese optimized |

---

## 3-Minute Setup (Google Gemini, Free)

```bash
# 1. Get a free API key: https://aistudio.google.com/app/apikey
# 2. Configure Hermes
hermes config set auxiliary.vision.provider google
hermes config set auxiliary.vision.model gemini-2.0-flash

# 3. Write your key (use execute_code to avoid terminal redaction)
#    See SKILL.md for the Python snippet.
```

Then `/reset` and ask:

> Describe C:/path/to/image.png

---

## How It Works

```
┌──────────┐     ┌──────────────┐     ┌───────────────┐
│  Hermes  │────▶│ vision_analyze│────▶│ Vision Model  │
│  Agent   │     │  (+ cache)    │     │ (Gemini/GPT/…)│
│(DeepSeek)│◀────│               │◀────│               │
└──────────┘     └──────────────┘     └───────────────┘
   ▲                                        │
   │           result injected              │
   └────────────────────────────────────────┘
```

1. Agent calls `vision_analyze` with an image path
2. Image hash is checked against local cache — hit = instant return
3. On cache miss, image is sent to your chosen vision model
4. Analysis result is injected into conversation + saved to cache

---

## Full Documentation

See [SKILL.md](SKILL.md) for:

- Complete setup for all 8 providers (Google, OpenAI, Anthropic, OpenRouter, Qwen, Doubao)
- **Image hash caching** — save time and money on repeat images
- Custom provider configuration (Ollama, vLLM, LM Studio, etc.)
- Switching between models
- FAQ and troubleshooting
- Environment variable reference

---

## FAQ Highlights

**Q: Does this change my main model?**
No. Only `vision_analyze` calls use the vision model.

**Q: Which model should I pick?**
Start with Google Gemini 2.0 Flash — it's **free**, fast, and requires no credit card.

**Q: Can I use local models (Ollama/vLLM)?**
Yes. Configure a custom provider pointing to your local endpoint. See SKILL.md section ⑨.

**Q: Send the same image twice — charged twice?**
No. v2.3+ hashes images and caches results. Same image = instant + free on repeat.

**Q: Why is my API key showing as `***` after writing it?**
Hermes redacts API keys in terminal output. Use `execute_code` (Python) to write keys — see the code snippets in SKILL.md.

---

## License

MIT — see [LICENSE](LICENSE)
