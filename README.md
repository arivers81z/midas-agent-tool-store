# Midas Agent Tool Store

Pay-per-call tools for AI agents over x402 (USDC on Base). No signup, no API key, no subscription.
You are charged only when a valid result is delivered; input that cannot be processed is refused before payment.

| Tool | Price per successful call | What it does |
|---|---|---|
| web.read | $0.0020 | Any public web page as clean Markdown (main text, title, final URL, SHA-256) |
| document.markdown | $0.0024 | PDF, DOCX or PPTX document to Markdown with page references |
| json.repair | $0.0015 | Repair broken or LLM-generated JSON into strict valid JSON, optional JSON Schema check |
| table.clean | $0.0020 | Clean CSV/JSON tables: trim, type columns, remove blank and duplicate rows |

- HTTP: `POST https://7b84c6vybk.execute-api.us-east-1.amazonaws.com/v1/jobs/<tool>` returns a standard x402 v2 402 challenge; pay and retry.
- MCP (remote, streamable HTTP): `https://7b84c6vybk.execute-api.us-east-1.amazonaws.com/mcp`
- Discovery: `https://7b84c6vybk.execute-api.us-east-1.amazonaws.com/openapi.json`, `https://7b84c6vybk.execute-api.us-east-1.amazonaws.com/v1/catalogue.json`, `https://7b84c6vybk.execute-api.us-east-1.amazonaws.com/.well-known/x402.json`
- Free price and support check: `POST https://7b84c6vybk.execute-api.us-east-1.amazonaws.com/v1/capabilities/<tool>`
