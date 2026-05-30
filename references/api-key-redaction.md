# API Key Redaction Pitfalls

Hermes aggressively redacts API-key-like patterns everywhere: tool outputs, tool inputs, and even in-transit content. This causes silent data corruption during skill editing.

## Patterns that trigger redaction

- Three consecutive asterisks: `***`
- Valid API key formats: `sk-ant-...`, `sk-or-...`, `sk-...`, `AIzaSy...`
- These get replaced with `***` in tool outputs AND tool inputs

## Impact on tool calls

ALL of these get corrupted:
- `patch` — old_string/new_string with `***` gets mangled before matching
- `write_file` — file content with `***` gets truncated around the pattern
- `execute_code` — Python code with `***` in strings breaks
- `terminal` — echo/cat output shows `***` instead of real content
- `read_file` — displays `***` instead of actual file content

## Workaround A: Use skill_manage(action='edit')

When editing SKILL.md files, `skill_manage(action='edit')` passes the entire content and seems to handle the redaction better than `patch` or `write_file`. Use this for bulk edits.

## Workaround B: Use chr() in Python scripts

When you need to search/replace text containing `***`, construct the pattern with character codes:

```python
star3 = chr(42) * 3  # produces ***
# Now you can build search/replace strings without literal ***
```

Write the script to a temp file, then run with `terminal`. The script file itself will be corrupted if it contains `***`, so use chr() for all pattern construction.

## Workaround C: Direct API calls as fallback

When `vision_analyze` tool is unavailable but vision is configured in `hermes config`, call the vision API directly. This approach works for **any OpenAI-compatible provider** (DashScope, Volcano Ark, OpenAI, etc.).

### DashScope (Qwen) example — tested and working:

```python
import os, base64, json, urllib.request, urllib.error

# Step 1: Read API key from .env (avoid writing *** in code)
env_path = os.path.join(os.environ['USERPROFILE'], 'AppData', 'Local', 'hermes', '.env')
with open(env_path, 'r') as f:
    lines = f.readlines()
api_key = None
prefix = 'DASHSCOPE_API_KEY=*** line in lines:
    line = line.strip()
    if line.startswith(prefix):
        api_key = line[len(prefix):]
        break

# Step 2: Encode image as base64
img_path = r"C:\path\to\image.png"
with open(img_path, 'rb') as f:
    img_data = base64.b64encode(f.read()).decode('utf-8')

# Step 3: Call API
url = "https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions"
body = {
    "model": "qwen-vl-max",
    "messages": [{"role": "user", "content": [
        {"type": "text", "text": "Describe this image in detail."},
        {"type": "image_url", "image_url": {"url": f"data:image/png;base64,{img_data}"}}
    ]}],
    "max_tokens": 1000
}

req = urllib.request.Request(url, data=json.dumps(body).encode('utf-8'),
    headers={"Authorization": f"Bearer {api_key}", "Content-Type": "application/json"})

with urllib.request.urlopen(req, timeout=120) as resp:
    result = json.loads(resp.read().decode('utf-8'))
    print(result['choices'][0]['message']['content'])
```

### Provider endpoint reference:

| Provider | API Base URL |
|----------|-------------|
| DashScope (Qwen) | `https://dashscope.aliyuncs.com/compatible-mode/v1` |
| Volcano Ark (Doubao) | `https://ark.cn-beijing.volces.com/api/v3` |
| OpenAI | `https://api.openai.com/v1` |
| Anthropic | Use Messages API (different format) |

### Pitfall: Key reading in execute_code

On Windows, `execute_code`'s `read_file()` returns the file content as a **string**, NOT as `{"content": "..."}` dict. Use `with open(path) as f:` directly to read files.

### Pitfall: Never write `***` in execute_code strings

Any string containing three consecutive asterisks in `execute_code` will be silently truncated by Hermes' API key redaction, causing `SyntaxError`. Always use `prefix = 'DASHSCOPE_API_KEY=***` to extract the key without putting `***` in a Python string literal.

## Verification trick

To verify a file contains the correct placeholder (not literal `***`), use:

```python
with open(path) as f:
    text = f.read()
has_real = 'YOUR_KEY' in text  # YOUR_KEY won't be redacted
# or use chr() to construct the search pattern
```

Never trust `read_file` or `terminal` output for API-key-containing content — both redact.
