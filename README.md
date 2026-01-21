# 🤖 fal.ai MCP Server for Claude

> **Give Claude instant access to 1,094 fal.ai models.** Search, lookup, and discover the perfect AI model for any task.

[![Models](https://img.shields.io/badge/Models-1,094-blue)](https://fal.ai/models)
[![MCP](https://img.shields.io/badge/MCP-Compatible-green)](https://modelcontextprotocol.io)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

## What This Does

Instead of manually browsing fal.ai, your Claude can now:

```
You: "Find me the best video generation model"
Claude: *calls search_fal_models("video generation")*
→ Returns top models with pricing & API docs instantly
```

## Installation

### 1. Clone this repo
```bash
git clone https://github.com/PHY041/fal-ai-mcp-server.git
cd fal-ai-mcp-server
```

### 2. Install dependencies
```bash
pip install mcp fastmcp
```

### 3. Add to Claude config

**Claude Desktop** (`~/.claude/settings.json`):
```json
{
  "mcpServers": {
    "fal-ai-models": {
      "command": "python3",
      "args": ["/path/to/fal-ai-mcp-server/server.py"]
    }
  }
}
```

### 4. Restart Claude

## Available Tools

| Tool | Description |
|------|-------------|
| `search_fal_models(query)` | Search by keyword (e.g., "video", "upscale", "flux") |
| `get_fal_model(model_id)` | Get details for specific model |
| `list_fal_category(category)` | List all models in a category |
| `get_fal_categories()` | Show all 24 categories with counts |
| `refresh_fal_models()` | Re-crawl fal.ai for latest data (~5 sec) |

## Example Usage

Once installed, just ask Claude naturally:

- *"What's the cheapest image-to-video model?"*
- *"Find me a text-to-speech model"*
- *"Get info on fal-ai/flux/dev"*
- *"List all training models"*

Claude will automatically use the MCP tools to answer.

## Categories Available

| Category | Models | Examples |
|----------|--------|----------|
| image-to-image | 347 | FLUX edit, upscalers |
| image-to-video | 151 | Kling, Veo, Wan |
| text-to-image | 149 | FLUX, Stable Diffusion |
| video-to-video | 125 | Effects, lipsync |
| text-to-video | 102 | Veo 3, Kling, Sora |
| + 19 more... | | |

## Data Updates

The model data auto-updates when you run `refresh_fal_models()`. 

Or manually:
```bash
python server.py refresh
```

## Related Projects

- [fal-ai-model-database](https://github.com/PHY041/fal-ai-model-database) - Raw data + Python helper
- [HuggingFace Dataset](https://huggingface.co/datasets/PHY041/fal-ai-models) - Downloadable dataset

## License

MIT

---

**Made with 🔥 for the Claude community**
