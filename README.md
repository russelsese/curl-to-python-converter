# Curl to Python Converter

A simple browser-based tool that converts cURL commands into Python `requests` code, with optional PowerShell and Bash environment variable setup scripts.

## Features

- Converts cURL commands to Python `requests` code
- Supports GET, POST, PUT, and DELETE methods
- Parses headers and request body (JSON and raw data)
- Option to replace hardcoded Bearer tokens with an environment variable (`BEARER_TOKEN`)
- When env var mode is enabled, generates companion PowerShell and Bash scripts to export the token
- One-click copy button for all output panels
- Built-in example commands for quick testing

## Usage

1. Open `index.html` in your browser
2. Paste a cURL command into the input panel, or click one of the example links (GET, POST, PUT, DELETE)
3. The Python code is generated instantly in the output panel
4. Optionally check **Use Bearer Token from Environment Variable** to replace the token with `os.getenv("BEARER_TOKEN")` and generate shell export scripts
5. Click **Copy** to copy the output to your clipboard

## Example

**Input:**
```
curl -X POST "https://api.example.com/v1/data" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer mytoken123" \
  -d '{"name": "John"}'
```

**Output:**
```python
import requests

headers = {
    "Content-Type": "application/json",
    "Authorization": "Bearer mytoken123",
}

data = {"name": "John"}

response = requests.post("https://api.example.com/v1/data", headers=headers, json=data)

print(response.text)
```

## No Dependencies

This is a single self-contained HTML file with no external dependencies or build steps required.
