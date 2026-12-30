# LogiqTek RAG, n8n & MCP Toolkit (Webpage, PDF/Excel to Markdown & HTML-to-PDF)

Ready-to-import **production n8n workflow templates**, **Claude Desktop / Cursor MCP configs**, and **Python / Node.js examples** powered by the **LogiqTek AI-Ready Micro-API Suite** (`https://api.logiqtek.com/docs`).

- **Static & JS SPA Webpages → Clean Markdown:** ~200ms static (HTTP + Trafilatura), <1s React/Next.js SPA (warm persistent Chromium pool, auto SPA-shell escalation), Redis cache.
- **PDF / Word (`.docx`) / Excel (`.xlsx`) → Structured Markdown Tables:** ~10–100ms parsing, multi-sheet Excel tables preserved, ZIP-bomb safe.
- **HTML/CSS & URLs → Print-Ready PDF & Full-Page Screenshots:** Gotenberg 8 + Chromium without managing Puppeteer containers.
- **Zero-Trust Security:** Strict SSRF guards + kernel-level Kubernetes NetworkPolicies + Hard Quota Caps (no surprise overage bills).

---

## 1. Quick Start — Apify Store MCP (Claude Desktop & Cursor)

Run directly as **Pay-Per-Event MCP tools** (`~0.0003 CU/run`, failed URLs never charged):

| MCP Actor | Pricing (Free → Business) | Link |
| :--- | :--- | :--- |
| **Webpage & Document to Markdown Reader** | `$2.00 → $1.40 / 1k pages`, `$5.00 → $3.50 / 1k docs` | https://apify.com/logiqtek/ai-ready-web-and-doc-to-markdown |
| **HTML to PDF Invoice & Website Screenshot** | `$4.00 → $2.80 / 1k PDFs`, `$3.00 → $2.10 / 1k shots` | https://apify.com/logiqtek/fast-html-to-pdf-and-screenshot |
| **Batch PDF, Word & Excel Table Extractor** | `$5.00 → $3.50 / 1k docs` | https://apify.com/logiqtek/fast-pdf-docx-excel-to-markdown |

Add to `claude_desktop_config.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "logiqtek-rag-toolkit": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "logiqtek/ai-ready-web-and-doc-to-markdown,logiqtek/fast-pdf-docx-excel-to-markdown,logiqtek/fast-html-to-pdf-and-screenshot"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

---

## 2. Quick Start — RapidAPI Hub (Free 100 req/mo, Pro $5/mo, Hard Quota Caps)

- **URL to Clean Markdown API (Fast + JS Render):** https://rapidapi.com/logiqtek-logiqtek-default/api/url-to-clean-markdown-api-for-ai-and-rag-fast-js-render
- **Fast PDF, DOCX & Excel to Markdown API:** https://rapidapi.com/logiqtek-logiqtek-default/api/fast-pdf-docx-excel-to-markdown-api
- **Fast HTML to PDF & Website Screenshot API:** https://rapidapi.com/logiqtek-logiqtek-default/api/fast-html-to-pdf-and-website-screenshot-api

---

## 3. Free Production n8n Workflow Templates (`n8n-templates/`)

Import any JSON file below into n8n (**Workflows → Import from File**):

1. [`n8n-templates/01-url-to-markdown-rag-agent.json`](./n8n-templates/01-url-to-markdown-rag-agent.json) — 8-node batch RAG pipeline (Manual + Webhook trigger → Split Out URLs → LogiqTek URL-to-Markdown → Error IF branch → Overlapping 1,200-char Markdown Chunker).
2. [`n8n-templates/02-pdf-invoice-to-markdown-json.json`](./n8n-templates/02-pdf-invoice-to-markdown-json.json) — 8-node PDF/Word/Excel Table Extractor (Manual + Webhook → Split Out → LogiqTek Doc-to-Markdown → Error IF branch → Table line counter & LLM prompt packager).
3. [`n8n-templates/03-html-to-pdf-invoice-screenshot.json`](./n8n-templates/03-html-to-pdf-invoice-screenshot.json) — 7-node Automated Invoice PDF & Website Screenshot generator (Dynamic HTML invoice calculator → Parallel binary PDF + PNG screenshot → Merge deliverables).

---

## 4. Machine-Readable Discovery
- OpenAPI Docs: https://api.logiqtek.com/docs
- Agentic Resource Discovery Catalog: https://api.logiqtek.com/.well-known/ai-catalog.json
- `llms.txt`: https://api.logiqtek.com/llms.txt

## License
MIT
