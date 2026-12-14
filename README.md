# arXiv Computational Linguistics & Agent Papers — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://export.arxiv.org/api/query?search_query=cat:cs.CL&sortBy=submittedDate&sortOrder=descending&max_results=25` in seconds — with **zero headless browser overhead** (`xml-feed` engine) and **Pay-Per-Event** pricing (`$0.005` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/arxiv-cs-cl-nlp-papers
- **Apify Actor ID:** `furkan_orbeyi/arxiv-cs-cl-nlp-papers`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-arxiv-cs-cl-nlp-papers": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/arxiv-cs-cl-nlp-papers"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "title": "True Friends: Cross-Lingual Alignment for Similar Words in Subword, Character-Based and PIXEL Models",
  "link": "https://arxiv.org/abs/2612.19027v1",
  "updated": "2026-12-11T18:58:56Z",
  "summary": "Subword tokenizers often split closely related word forms into entirely different tokens. This has motivated the development of alternative input representations such as characters or visually rendered text. We study how the input representations affect the alignment of words with high surface similarity across languages, both within a script and across the Latin and Cyrillic scripts. To this end, we build a dataset of \\textit{true friends}: word pairs with similar form and shared meaning across",
  "_sourceUrl": "https://export.arxiv.org/api/query?search_query=cat:cs.CL&sortBy=submittedDate&sortOrder=descending&max_results=25",
  "_extractedAt": "2026-12-14T21:25:44.703Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~arxiv-cs-cl-nlp-papers/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
