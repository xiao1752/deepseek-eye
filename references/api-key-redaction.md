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

When `vision_analyze` tool is unavailable but vision is configured in `hermes config`, you can call the vision API directly:

```python
import base64, json, urllib.request
# Read API key from ~/.hermes/.env
# POST to provider's chat/completions endpoint
# Encode images as base64 data URIs
```

See the DashScope example path: `https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions`

## Verification trick

To verify a file contains the correct placeholder (not literal `***`), use:

```python
with open(path) as f:
    text = f.read()
has_real = 'YOUR_KEY' in text  # YOUR_KEY won't be redacted
# or use chr() to construct the search pattern
```

Never trust `read_file` or `terminal` output for API-key-containing content — both redact.
