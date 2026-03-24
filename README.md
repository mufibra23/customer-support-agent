# TechGear Customer Support Resolution Agent (P7-B)

CCA exam prep project covering **Domains 1, 2, and 5** — built with the Claude Agent SDK (Python).

## Architecture

```
customer-support-agent/
├── CLAUDE.md              # Agent instructions (TechGear support workflow)
├── data/mock_db.json      # Generated mock database (50 customers, ~160 orders)
├── src/
│   ├── agent.py           # Main runner (ClaudeSDKClient, interactive + CLI modes)
│   ├── tools.py           # 4 MCP tools via @tool + create_sdk_mcp_server
│   ├── hooks.py           # PreToolUse + PostToolUse business rule enforcement
│   ├── mock_data.py       # JSON DB loader/writer
│   └── models.py          # Pydantic models (Customer, Order, Refund, etc.)
├── tests/
│   ├── test_tools.py      # 21 unit tests for all 4 tools
│   ├── test_hooks.py      # 16 tests for hook enforcement
│   └── test_scenarios.py  # Example prompts for manual testing
└── scripts/
    └── generate_data.py   # Faker-based data generator (seed 42)
```

## CCA Domain Coverage

| Domain | Concept | Implementation |
|--------|---------|----------------|
| **1** | Tool design | 4 MCP tools with typed schemas, descriptions, structured errors |
| **1** | Error handling | `errorCategory`, `isRetryable`, `suggestedAction` in every error |
| **2** | Agent orchestration | `ClaudeSDKClient` with `allowed_tools`, `permission_mode`, `max_turns` |
| **2** | System prompts | `CLAUDE.md` + `system_prompt` with workflow instructions |
| **5** | Hooks (PreToolUse) | Prerequisite chain, $500 cap, session refund limit |
| **5** | Hooks (PostToolUse) | State tracking, low-satisfaction alerts, audit logging |

## 4 MCP Tools

1. **get_customer** — Lookup by CUST-XXXX, validates format, flags suspended accounts
2. **lookup_order** — By ORD-XXXXX or customer_id, shows return eligibility
3. **process_refund** — Validates prerequisites, return window, logs refund
4. **escalate_to_human** — Priority-based (low/medium/high/critical) with context

## Hook Rules (Business Logic)

### PreToolUse
- `get_customer` must precede `lookup_order` and `process_refund`
- `lookup_order` must precede `process_refund`
- Refunds > $500 → blocked, must escalate
- Max 3 refunds per session

### PostToolUse
- Tracks `customer_verified`, `order_looked_up` state
- Low satisfaction (< 2.0) → injects empathy alert
- Audit logs every tool call with timestamp + status

## Setup

```bash
python -m venv venv
venv\Scripts\activate          # Windows
pip install -r requirements.txt
cp .env.example .env           # Add your ANTHROPIC_API_KEY
python scripts/generate_data.py
```

## Usage

```bash
# Interactive mode
python -m src.agent

# Single query mode
python -m src.agent -q "I'm customer CUST-0001 and I need a refund on my last order"
```

## Tests

```bash
python -m pytest tests/test_tools.py tests/test_hooks.py -v
```
