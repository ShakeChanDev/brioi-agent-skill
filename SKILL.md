---
name: brioi-multimodal-api
description: Check live Brioi multimodal AI API pricing (LLMs, Muse Video 2.0/Kling 4.5/Seedance/PixVerse/Wan/Sora video, Muse Image 2.0/Nano Banana/GPT Image/Midjourney image), estimate token/video/image workload budgets, and configure OpenAI, Anthropic, Gemini, and unified /v1/videos SDK calls.
---

# Brioi Multimodal AI API Skill

Use this skill when a developer or coding agent needs to:
1. Look up live USD/CNY pricing across flagship LLMs (`claude-opus-5-5`, `claude-sonnet-5-5`, `gpt-6.3-astra`, `gpt-6.2-sol`, `gemini-4-neon`, `deepseek-v4.1-flash-1214`), commercial video APIs (`muse-video-2.0`, `kling-4.5-preview`, `pixverse-v7`, `seedance-2-5`, `kling-4.0`, `wan3.0-video`, `sora`, `magi-2`), image APIs (`muse-image-2.0`, `nano-banana-3`, `nano-banana-pro`, `gpt-image-2.6-flare`, `seedream-5.5`, `mj_imagine`), and audio/multimodal models (`seed-audio-1.5`);
2. Estimate workload costs deterministically before running batch jobs;
3. Configure OpenAI SDK, Anthropic native `/v1/messages` (preserving Claude Code prompt caching), Gemini native endpoints, or Brioi's unified async video endpoint (`POST /v1/videos`).

## 1. Always Read Live Pricing (Never Guess Static Rates)

Brioi publishes a public, no-key-required JSON rate catalog synced daily:

```bash
curl -s https://brioi.com/pricing/data.json | jq '{asOfDate, usdExchangeRate, count: (.models | length)}'
```

Filter specific models:

```bash
curl -s https://brioi.com/pricing/data.json | jq '.models[] | select(.id == "seedance-2-5" or .id == "claude-sonnet-5-5")'
```

Human-readable live pricing table: `https://brioi.com/en/pricing/`  
Machine-readable docs index (`llms.txt`): `https://brioi.com/en/llms.txt` and `https://brioi.com/en/docs/llms.txt`

## 2. SDK Endpoint Configuration

All endpoints share one prepaid balance with 0% top-up fees and non-expiring credits (`https://brioi.com/en/terms/`).

### OpenAI-Compatible Chat & Responses

```bash
export OPENAI_BASE_URL="https://vip.brioi.com/v1"
export OPENAI_API_KEY="<your-brioi-api-key>"
```

### Anthropic Native Messages & Claude Code (Preserves Prompt Caching)

Set `ANTHROPIC_BASE_URL` **without** `/v1` so clients hit `/v1/messages` natively and preserve `cache_read_input_tokens`:

```bash
export ANTHROPIC_BASE_URL="https://vip.brioi.com"
export ANTHROPIC_AUTH_TOKEN="<your-brioi-api-key>"
```

Verify prompt caching by sending two identical long-context requests and confirming `usage.cache_read_input_tokens > 0` on the second response.

### Unified Async Video Generation (`Muse Video 2.0`, `Kling 4.5 Preview`, `PixVerse V7`, `Seedance 2.5`, `Kling 4.0`, `Wan 3.0`, `Sora`, `MAGI-2`)

Submit a text-to-video or multimodal job over `POST https://vip.brioi.com/v1/videos` (e.g., `muse-video-2.0` supports `4–30s`, native `21:9`, and up to 20 images + 5 videos + 5 audio refs in `ref[]` with output-only billing; `seedance-2-5` uses `resolution` + `aspect_ratio`, **not** `size`):

```bash
curl -sS -X POST "https://vip.brioi.com/v1/videos" \
  -H "Authorization: Bearer $BRIOI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "seedance-2-5",
    "prompt": "A slow tracking shot of rain falling on neon-lit asphalt at dusk",
    "duration": 5,
    "resolution": "720p",
    "aspect_ratio": "16:9"
  }'
```

For image-to-video, audio/video reference, or strict first/last frame control on Seedance 2.5, pass public HTTPS URLs via the unified `ref` array (`type`: `"image" | "video" | "audio"`, optional `role`: `"first_frame"` / `"last_frame"` for images).

Poll until `status` reaches `completed` (or `failed`):

```bash
curl -sS "https://vip.brioi.com/v1/videos/<task_id>" \
  -H "Authorization: Bearer $BRIOI_API_KEY"
```

### Async & Sync Image Generation

Long-running image jobs run at `https://vip.brioi.com/v1/images/async/generations` alongside OpenAI-compatible sync endpoints (`/v1/images/generations` & `/v1/images/edits` — both supported by `muse-image-2.0` native 2K with up to 10 free reference images) and Gemini native `/v1beta` image interfaces (`nano-banana-3` 1K–8K).

## 3. MCP Companion Server

For zero-dependency MCP tool access (`list_brioi_models`, `get_brioi_model_price`, `estimate_brioi_cost`) inside Claude Desktop, Cursor, or Claude Code, pair this skill with [`brioi-mcp-server`](https://github.com/ShakeChanDev/brioi-mcp-server).

## 4. Reference Links

- Documentation: https://brioi.com/en/docs/
- Live Pricing & Cost Calculator: https://brioi.com/en/pricing/ · https://brioi.com/en/tools/cost-calculator/
- Integrations: https://brioi.com/en/integrations/
- APIs.json Discovery: https://brioi.com/apis.json
- Enterprise Procurement & Commercial Invoicing: https://brioi.com/en/enterprise/
