# Specroute MCP Server — Industrial Pump Selection (50 & 60 Hz)

Remote **Model Context Protocol (MCP)** server, **A2A** agent endpoint, and **REST API** for deterministic hydraulic selection of **38,900+ industrial pumps** (`33,300+` 50 Hz EU/CIS + `5,600+` 60 Hz North America/US) across **12 brands** by real manufacturer `H(Q)` curves, operating range (`ISO 9906` / `ANSI/HI 9.6.3`), efficiency `η`, shaft power `P2`, `NPSHr`, materials, and connections.

- **Remote MCP Endpoint (Streamable HTTP, JSON-RPC 2.0):** `https://specroute.ru/mcp`
- **A2A Agent Endpoint (JSON-RPC 2.0):** `https://specroute.ru/a2a` (`/.well-known/agent-card.json`)
- **Web Portal:** [https://specroute.ru/en](https://specroute.ru/en) (EN · 50/60 Hz) · [https://specroute.ru](https://specroute.ru) (RU · 50 Hz)
- **Catalog & Hubs:** [Catalog](https://specroute.ru/en/catalog) · [31 Analog Hubs](https://specroute.ru/en/analogs) · [Curated Selections](https://specroute.ru/en/selection) · [Brand Comparisons](https://specroute.ru/en/compare) · [Engineering Guides](https://specroute.ru/en/guides)
- **API & Agent Docs:** [https://specroute.ru/en/agents](https://specroute.ru/en/agents) (EN) · [https://specroute.ru/agents](https://specroute.ru/agents) (RU)
- **OpenAPI 3.1 Spec:** [https://specroute.ru/openapi.json](https://specroute.ru/openapi.json) · [YAML](https://specroute.ru/openapi.yaml)
- **Discovery Files:** [`/.well-known/mcp/server-card.json`](https://specroute.ru/.well-known/mcp/server-card.json) · [`/.well-known/mcp.json`](https://specroute.ru/.well-known/mcp.json) · [`/llms.txt`](https://specroute.ru/llms.txt) · [`/llms-full.txt`](https://specroute.ru/llms-full.txt)

**Supported Brands (12):** AIKON, Calpeda (50 & 60 Hz), CNP, Grundfos, LEO, Lowara, Masdaf, Purity (50 & 60 Hz), SAER, Vandjord, Wellmix, Wilo.  
**No API key required to start:** 10 requests/min per IP out of the box (optional `Authorization: Bearer <key>` or `X-API-Key` for 120+ req/min).

---

## Available MCP Tools, Resources & Prompts

| Tool | Description |
| --- | --- |
| `select_pumps` | Select up to 3 industrial 50 Hz or 60 Hz pumps by hydraulic duty point (`flow_m3_h` + `head_m` SI, or `flow_gpm` + `head_ft` US), medium (`water` / `dirty_water`), operating range tolerance (`bep_tol_pct`: `20–40`), and **24 technical filters** (construction type, body/impeller material in EN or RU, `AISI 304/316`, DN, PN, IP, voltage `115/230/400/460 V`, poles, power, max `NPSHr`, temperature, solids passage, brand include/exclude, frequency). |
| `find_analog_pumps` | Find up to 3 cross-brand hydraulic pump analogs matching a reference model, article, or catalog ID (including KSB, DAB, Ebara, Pedrollo, Goulds, Bell & Gossett, Flygt) — preserving construction type and excluding the source brand by default. |
| `lookup_pump` | Look up an exact 50 Hz or 60 Hz pump by catalog article code or exact model name (`lang: "en" | "ru"`). |
| `list_pump_filters` | List all 24 supported filter keys, types, EN/RU enums, SI & US units, frequencies `[50, 60]`, construction types, and 12 active brands. |

- **MCP Resources:** `specroute://catalog/summary`, `specroute://filters/schema`
- **MCP Prompts:** `size_pump_by_duty`, `find_pump_analog`

Every tool is annotated `readOnlyHint: true` and returns grounded catalog data with clickable Specroute datasheet URLs (`/pump/<id>` or `/en/pump/<id>`) and direct A4 PDF links (`pdf_url`).

---

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http specroute https://specroute.ru/mcp
```

### Cursor (`.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "specroute": {
      "url": "https://specroute.ru/mcp"
    }
  }
}
```

### Claude Desktop / Windsurf / VS Code / Generic MCP Client
```json
{
  "mcpServers": {
    "specroute": {
      "type": "streamable-http",
      "url": "https://specroute.ru/mcp"
    }
  }
}
```

*(If your MCP client only supports stdio servers, bridge it with `mcp-remote`:)*
```json
{
  "mcpServers": {
    "specroute": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://specroute.ru/mcp"]
    }
  }
}
```

### Verify via `curl`
```bash
# List MCP tools
curl -sS -X POST https://specroute.ru/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'

# Select a 60 Hz US pump at 100 GPM, 120 ft
curl -sS -X POST https://specroute.ru/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "select_pumps",
      "arguments": {
        "flow_gpm": 100,
        "head_ft": 120,
        "frequency_hz": 60,
        "lang": "en",
        "filters": {
          "construction_types": ["close_coupled"],
          "body_material": "cast iron"
        }
      }
    }
  }'
```

---

## Подбор промышленных насосов 50 и 60 Гц через MCP (RU)

Удалённый **MCP-сервер** `https://specroute.ru/mcp` и **A2A-эндпоинт** `https://specroute.ru/a2a` подключаются напрямую к **Claude**, **Cursor**, **ChatGPT**, **n8n** и кастомным ИИ-агентам без установки локальных зависимостей и без обязательного API-ключа.

- **38 900+ моделей** (`33 300+` на 50 Гц + `5 600+` на 60 Гц) по **12 брендам** (AIKON, Calpeda, CNP, Grundfos, LEO, Lowara, Masdaf, Purity, SAER, Vandjord, Wellmix, Wilo) с реальными кривыми `H(Q)`, `η(Q)`, `P2(Q)`, `NPSHr(Q)` и проверкой рабочей области по ISO 9906.
- **24 технических фильтра**, **31 аналоговый хаб**, **489+ серий** и **прямые ссылки на паспорта PDF A4** в ответе инструмента.
- Для веб-интерфейса и интерактивного сравнения насосов откройте [https://specroute.ru](https://specroute.ru).

## License

MIT — public documentation and MCP registry metadata for the hosted [Specroute](https://specroute.ru) remote MCP server.
