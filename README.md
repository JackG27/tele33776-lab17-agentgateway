# tele33776-lab17-agentgateway

## Security controls

| Control | What it does |
|---|---|
| Virtual keys | Each client gets its own key; only the hash is stored in config.yaml |
| Budgets | Per-key token or USD limits return 429 when exceeded |
| PII masking | Credit card, SSN, email and phone are masked before the model sees them |
| MCP token isolation | The gateway holds the GitHub token; harnesses only hold an MCP key |
| Least-privilege PAT | The token is limited to this one repo |