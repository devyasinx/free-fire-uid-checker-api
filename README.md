# Free Fire UID Checker API (Free & Unlimited)

[![API Status](https://img.shields.io/badge/API-Free%20%26%20Unlimited-brightgreen)](#api-reference)
[![Auth](https://img.shields.io/badge/Auth-No%20API%20Key-blue)](#api-reference)
[![License: MIT](https://img.shields.io/badge/License-MIT-white)](./LICENSE)

Free, unlimited **Garena Free Fire UID Checker REST API** with **no API key required**. Returns **100+ live player data fields** including Battle Royale & Clash Squad ranks, guild & leader info, pet stats, armory/fashion IDs, and raw database properties — bundled with a **ready-to-host HTML frontend** and a **complete AI builder prompt**.

<p align="center">
  <img src="./preview.png" alt="Free Fire UID Checker Ready-Made HTML Preview" width="340" />
</p>

---

## What's Included

| File | Description |
| --- | --- |
| [`index.html`](./index.html) | **Ready-Made Web App** — Single self-contained HTML file. Upload to any web hosting (cPanel, Netlify, Vercel, GitHub Pages) and it works immediately with zero configuration. |
| [`ai-prompt.txt`](./ai-prompt.txt) | **AI Website Builder Prompt** — Complete technical specification and JS logic. Paste into ChatGPT, Claude, Gemini, or any AI agent to build your own custom UID Checker website. |
| [`preview.png`](./preview.png) | **UI Preview** — Visual preview of the ready-made `index.html` monochrome glass interface. |
| [`llms.txt`](./llms.txt) | **AI Agent Guide** — Concise machine-readable API reference for LLMs and autonomous coding agents. |
| [`openapi.json`](./openapi.json) | **OpenAPI 3.0 Spec** — Structured REST schema for Postman, Swagger, SDK generators, and AI tools. |

---

## API Reference

**Base URL:** `https://auraffxserverinfocheckerapi.onrender.com`

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/health` | Wake up the server and check availability |
| `GET` | `/api/player?uid={UID}` | Fetch complete player profile JSON (numeric UID, 5+ digits) |

### Quick Examples

**cURL**
```bash
curl -s -H "Accept: application/json" \
  "https://auraffxserverinfocheckerapi.onrender.com/api/player?uid=123456789"
```

**JavaScript (`fetch`)**
```javascript
const API_BASE = "https://auraffxserverinfocheckerapi.onrender.com";

// Optional: wake server on page load
fetch(`${API_BASE}/health`).catch(() => {});

async function getFreeFirePlayer(uid) {
  const res = await fetch(`${API_BASE}/api/player?uid=${encodeURIComponent(uid)}`, {
    headers: { Accept: "application/json" }
  });
  if (res.status === 429) throw new Error("High traffic. Wait 3 seconds and retry.");
  const data = await res.json();
  if (!res.ok || data.success === false) throw new Error(data.error || "Player not found");
  return data.player || data;
}
```

**Python (`requests`)**
```python
import requests

res = requests.get(
    "https://auraffxserverinfocheckerapi.onrender.com/api/player",
    params={"uid": "123456789"},
    headers={"Accept": "application/json"},
    timeout=70,
)
print(res.json())
```

> **Note:** On cold start, the first request may take a few seconds while the server wakes up. Calling `GET /health` on page load and using a `70s` timeout is recommended. If status `429` occurs during traffic spikes, retry after 3 seconds.

---

## Returned Data Fields (100+ Properties)

| Category | Key Fields |
| --- | --- |
| **Profile** | `name`/`nickname`, `uid`, `level`, `region_name`, `region_flag`, `likes`, `exp`, `signature`/`bio`, `prime_level`, `celebrity_status` |
| **Battle Royale** | `battle_royale`: `tier`, `points`, `current_rank`, `max_rank`, `show_rank` |
| **Clash Squad** | `clash_squad`: `tier`, `points`, `current_rank`, `max_rank`, `peak_points`, `show_rank` |
| **Account Meta** | `season_id`, `account_type`, `credit_score`, `release_version`, `gender`, `language`, `mode_prefer`, `time_active` |
| **Pet** | `pet`: `id`, `name`, `level`, `exp`, `skin_id`, `skill_id`, `is_selected` |
| **Guild & Leader** | `guild`: `id`, `name`, `level`, `member_count`, `capacity`, `owner_id`, `leader_uid`, `leader_name`, `leader_level`, `leader_likes`, `leader_region`, `leader_br_rank`, `leader_cs_rank`, `leader_created_at`, `leader_last_login` |
| **Armory & Fashion** | `equipment`: `weapons[]`, `outfits[]`, `skills[]`, `avatar_id`, `banner_id`, `bp_id`, `bp_badges`, `pin_id`, `badge_id`, `head_id`, `mask_id`, `face_paint_id`, `top_id`, `bottom_id`, `shoe_id`, `animation_id`, `transform_animation_id` |
| **Raw Export** | `all_fields` / `full_properties` (every raw field returned by the server) |

---

## Quick Deployment

1. **Use Ready-Made Site:** Download [`index.html`](./index.html) and upload it to any static web host (GitHub Pages, Netlify, Vercel, Cloudflare Pages, or cPanel). No backend or build step needed.
2. **Build Custom UI with AI:** Copy [`ai-prompt.txt`](./ai-prompt.txt) and paste it into any AI coding assistant to generate a customized version instantly.

---

## Free Access, Maintenance & Updates

This API is **100% free and unlimited** for everyone to use. If any issue or downtime occurs, it is typically resolved within **24–48 hours**. All service updates, maintenance notices, and fixes are announced first on our official Telegram channel — join **[t.me/auraffxofficial](https://t.me/auraffxofficial)** to stay informed.

---

## Author & Community

Created and maintained by **Dev Yasin X**

- **Website:** https://devyasin.online/
- **YouTube:** https://youtube.com/@devyasin
- **Telegram:** https://t.me/auraffxofficial
- **Discord:** https://discord.com/invite/HnYMABuAPj
- **TikTok:** https://www.tiktok.com/@devxyasin

## License

Released under the [MIT License](./LICENSE) — free to use in personal and public projects.
