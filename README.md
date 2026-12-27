# HappyWan (`happywan`) 4–45s Multi-Reference Video Starter

Batch render continuous **4–45 second** AI videos with native audio, start/end frames, and multi-reference image pipelines (up to 70 total reference assets: 50 images, 10 videos, 10 audios) via [ClipRelay AI](https://cliprelayai.com/models/happywan) — **42% below reference pricing**, `$0/mo`, `0%` top-up fee, `100%` auto-refund on failure.

- **Live model page & pricing:** https://cliprelayai.com/models/happywan
- **Long-take tutorial:** https://cliprelayai.com/blog/wan-4-preview-45-second-ai-video-api-tutorial
- **Remote MCP server:** `https://cliprelayai.com/mcp`

## Specs & Pricing

| Resolution | Rate / Second | 6s Clip | 15s Clip |
| --- | ---: | ---: | ---: |
| `480p` | **$0.029 / s** | $0.174 | $0.435 |
| `720p` | **$0.058 / s** | $0.348 | $0.870 |
| `1080p` | **$0.116 / s** | $0.696 | $1.740 |

- Duration: **4–45 seconds** continuous integer
- Max prompt length: **20,000 characters**
- Aspect ratios: `16:9`, `9:16`, `1:1`, `4:3`, `3:4`, `21:9`
- Reference limits: up to **50 images, 10 videos, 10 audios** (max 70 total)

## Quickstart

```bash
pip install requests
export CLIPRELAY_API_KEY="sk-your-key"
python batch_generate.py --csv shots.csv --dry-run
python batch_generate.py --csv shots.csv --out ./outputs
```

## Remote MCP (Cursor / Claude Code / Windsurf)

Copy `mcp-config.json` into your MCP client settings and replace `YOUR_CLIPRELAY_API_KEY`.

## License

MIT — see [LICENSE](./LICENSE).
