# View — Multi-Model Vision for Hermes Agent

[![Version](https://img.shields.io/badge/version-2.2.0-blue)](SKILL.md)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Hermes](https://img.shields.io/badge/Hermes-Agent-6c5ce7)](https://hermes-agent.nousresearch.com)

> Give Hermes eyes without switching models. 让 Hermes 看懂图片，主模型不变。

**View** is a Hermes Agent skill that enables image analysis by routing images to a dedicated vision model. Your main conversation model (e.g., DeepSeek) stays unchanged — only vision calls go to the auxiliary model.

Supports **9 vision models across 6 providers**: Google Gemini (free), OpenAI, Anthropic, OpenRouter, Qwen, and Doubao.

---

## Quick Install

```bash
# Option 1: Hermes Skill Store (recommended)
hermes skills install view

# Option 2: Git clone from GitHub
# Windows:
git clone https://github.com/Xiao1752/hermes-view-skill.git "%USERPROFILE%\AppData\Local\hermes\skills\hermes\view"
# macOS/Linux:
git clone https://github.com/Xiao1752/hermes-view-skill.git ~/.hermes/skills/hermes/view

# Option 3: Tell your Agent
```

> 帮我安装 view 技能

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
│  Agent   │     │   (router)    │     │ (Gemini/GPT/…)│
│(DeepSeek)│◀────│               │◀────│               │
└──────────┘     └──────────────┘     └───────────────┘
   ▲                                        │
   │           result injected              │
   └────────────────────────────────────────┘
```

1. Agent calls `vision_analyze` with an image path
2. Image is sent to your chosen vision model
3. Analysis result is injected into the conversation
4. Your main model (DeepSeek/Claude/etc.) sees the result

---

## Full Documentation

See [SKILL.md](SKILL.md) for:

- Complete setup for all 8 providers (Google, OpenAI, Anthropic, OpenRouter, Qwen, Doubao)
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

**Q: Why is my API key showing as `***` after writing it?**
Hermes redacts API keys in terminal output. Use `execute_code` (Python) to write keys — see the code snippets in SKILL.md.

---

## License

MIT — see [LICENSE](LICENSE)
