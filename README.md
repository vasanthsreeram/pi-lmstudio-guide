# Pi Agent + LM Studio Setup Guide

Run local LLMs through the [Pi coding agent](https://github.com/badlogic/pi-mono) using [LM Studio](https://lmstudio.ai) as the backend.

## Prerequisites

- **Pi CLI** installed (`v0.63+`)
- **LM Studio** installed and running
- A model downloaded in LM Studio (e.g., `qwen3.5-35b-a3b`)

---

## Step 1: Install LM Studio

Download and install LM Studio from [lmstudio.ai](https://lmstudio.ai).

## Step 2: Download a Model

1. Open LM Studio
2. Go to the **Discover** tab
3. Search for a model (e.g., `qwen3.5-35b-a3b`)
4. Click **Download**

## Step 3: Start the Local Server

1. Go to the **Developer** tab in LM Studio
2. Select your downloaded model
3. Click **Start Server**
4. By default, the server runs on `http://localhost:1234`

You can verify the server is running:

```bash
curl http://localhost:1234/v1/models
```

This should return a JSON list of loaded models with their IDs.

## Step 4: Configure Pi to Use LM Studio

Create or edit the file `~/.pi/agent/models.json`:

```json
{
  "providers": {
    "lmstudio": {
      "baseUrl": "http://localhost:1234/v1",
      "api": "openai-completions",
      "apiKey": "lm-studio",
      "models": [
        {
          "id": "qwen3.5-35b-a3b",
          "name": "Qwen3.5 35B (LM Studio)"
        }
      ]
    }
  }
}
```

**Important notes:**
- The `apiKey` is required by Pi but LM Studio ignores it — any value works.
- The model `id` must **exactly match** the ID returned by `curl http://localhost:1234/v1/models`.
- Do **not** add comments (`//`) in the JSON file — it will silently fail.
- You can add multiple models to the `models` array if you have more loaded.

## Step 5: Test It

Run Pi with the LM Studio provider:

```bash
# Non-interactive (single prompt)
pi --provider lmstudio --model qwen3.5-35b-a3b -p "Hello, are you working?"

# Interactive mode
pi --provider lmstudio --model qwen3.5-35b-a3b
```

You should see a response from your local model.

---

## Adding More Models

To add additional models, first load them in LM Studio, then add entries to the `models` array in `models.json`:

```json
{
  "providers": {
    "lmstudio": {
      "baseUrl": "http://localhost:1234/v1",
      "api": "openai-completions",
      "apiKey": "lm-studio",
      "models": [
        {
          "id": "qwen3.5-35b-a3b",
          "name": "Qwen3.5 35B (LM Studio)"
        },
        {
          "id": "qwen3.5-0.8b-mlx",
          "name": "Qwen3.5 0.8B MLX (LM Studio)"
        }
      ]
    }
  }
}
```

No restart of Pi is needed — the config reloads automatically.

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `Unknown provider "lmstudio"` | Check `models.json` for syntax errors (no comments, valid JSON) |
| Connection refused | Make sure LM Studio server is running on port 1234 |
| Model not found | Ensure the model `id` in `models.json` matches the ID from `/v1/models` |
| Slow responses | Expected for large models on local hardware — try a smaller model |

## Useful Commands

```bash
# Check what models LM Studio has loaded
curl -s http://localhost:1234/v1/models | python3 -m json.tool

# Check if port 1234 is in use
lsof -i :1234

# List models Pi can see
pi --list-models
```

## References

- [Pi Custom Provider Docs](https://github.com/badlogic/pi-mono/blob/main/packages/coding-agent/docs/models.md)
- [LM Studio Developer Docs](https://lmstudio.ai/docs/developer)
- [Pi LM Studio Auto-Provider Extension](https://github.com/vampaz/pi-custom-provider-lmstudio)
