# Specroute MCP Server — Industrial 50 Hz Pump Selection

Remote **Model Context Protocol (MCP)** server and REST API for deterministic hydraulic selection of **26,800+ industrial 50 Hz pumps** by real manufacturer `H(Q)` curves, operating range, efficiency `η`, shaft power `P2`, `NPSHr`, materials, and connections.

- **Remote MCP Endpoint (Streamable HTTP, JSON-RPC 2.0):** `https://specroute.ru/mcp`
- **Web Portal:** [https://specroute.ru](https://specroute.ru)
- **Catalog:** [https://specroute.ru/catalog](https://specroute.ru/catalog) · **Analogs:** [https://specroute.ru/analogs](https://specroute.ru/analogs)
- **API & Agent Docs:** [https://specroute.ru/agents](https://specroute.ru/agents)
- **OpenAPI 3.1 Spec:** [https://specroute.ru/openapi.json](https://specroute.ru/openapi.json)
- **Discovery Files:** [`/.well-known/mcp.json`](https://specroute.ru/.well-known/mcp.json) · [`/llms.txt`](https://specroute.ru/llms.txt) · [`/llms-full.txt`](https://specroute.ru/llms-full.txt)

**Supported Brands (50 Hz):** Calpeda, CNP, Grundfos, Lowara, Purity, SAER, Wilo.  
**No API key required to start:** 10 requests/min per IP out of the box (optional `Authorization: Bearer <key>` or `X-API-Key` for 120 req/min).

---

## Available MCP Tools

| Tool | Description |
| --- | --- |
| `select_pumps` | Select up to 3 industrial 50 Hz pumps by hydraulic duty point (`flow_m3_h`, `head_m`), medium (`water` / `dirty_water`), operating range tolerance (`bep_tol_pct`: `20–40`), and 17+ technical filters (construction type, body/impeller material, `AISI 304/316`, DN, PN, IP, voltage, poles, max power, max `NPSHr`, temperature, solids passage, brand include/exclude). |
| `find_analog_pumps` | Find up to 3 cross-brand hydraulic pump analogs matching a reference model, article, or catalog ID — preserving construction type and excluding the source brand by default. |
| `lookup_pump` | Look up an exact 50 Hz pump by catalog article code or exact model name (returns full specs, operating range, and datasheet/PDF links). |
| `list_pump_filters` | List all supported filter keys, types, enums, units, construction types, and active brands. |

Every tool returns grounded catalog data with clickable Specroute datasheet URLs (`/pump/<id>`) and printable A4 PDF links.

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

# Select a clean-water pump at Q = 20 m³/h, H = 40 m
curl -sS -X POST https://specroute.ru/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "select_pumps",
      "arguments": {
        "flow_m3_h": 20,
        "head_m": 40,
        "medium": "water",
        "filters": {
          "construction_types": ["close_coupled"],
          "body_material": "чугун"
        }
      }
    }
  }'
```

### Direct REST API (Alternative to MCP)
```bash
# Hydraulic selection
curl -sS -X POST https://specroute.ru/api/v1/pumps/select \
  -H "Content-Type: application/json" \
  -d '{"flow_m3_h": 20, "head_m": 40, "medium": "water"}'

# Cross-brand analog lookup
curl -sS -X POST https://specroute.ru/api/v1/pumps/analog \
  -H "Content-Type: application/json" \
  -d '{"reference": "Grundfos CR 20-2 A-A-A-E-HQQE"}'

# Exact article lookup
curl -sS "https://specroute.ru/api/v1/pumps/lookup?article=96639169&brand=grundfos"
```

---

## Подбор промышленных насосов 50 Гц через MCP (RU)

Удалённый **MCP-сервер** `https://specroute.ru/mcp` подключается напрямую к **Claude**, **Cursor**, **ChatGPT**, **n8n** и кастомным ИИ-агентам без установки локальных зависимостей и без обязательного API-ключа.

- **26 800+ моделей 50 Гц** (Calpeda, CNP, Grundfos, Lowara, Purity, SAER, Wilo) с реальными кривыми `H(Q)`, `η(Q)`, `P2(Q)`, `NPSHr(Q)` и расчётом фактической точки по параболе сети.
- **Подбор по рабочей точке** (`select_pumps`), **подбор межбрендовых аналогов** (`find_analog_pumps`), **поиск по артикулу** (`lookup_pump`) и **схема всех фильтров** (`list_pump_filters`).
- **Ссылки на паспорта и PDF A4** возвращаются прямо в ответе инструмента.
- Для веб-интерфейса и интерактивного сравнения насосов откройте [https://specroute.ru](https://specroute.ru).

## License

MIT — this repository contains public documentation and MCP registry metadata for the hosted [Specroute](https://specroute.ru) remote MCP server.
