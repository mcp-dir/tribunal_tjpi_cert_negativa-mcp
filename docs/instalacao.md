# Instalação detalhada

Tribunal TJPI: Certidão Negativa é um servidor MCP remoto. Aponte seu cliente pra `https://api.mcp.ai/p_tribunal_tjpi_cert_negativa`. Snippets rápidos: [INSTALL.md](../INSTALL.md).

| Cliente | URL | Auth |
|---|---|---|
| Claude Desktop | `https://api.mcp.ai/p_tribunal_tjpi_cert_negativa` | OAuth 2.1 ou agent-auth |
| Cursor | `https://api.mcp.ai/p_tribunal_tjpi_cert_negativa` | OAuth 2.1 ou agent-auth |
| VS Code (Copilot) | `https://api.mcp.ai/p_tribunal_tjpi_cert_negativa` | OAuth 2.1 ou agent-auth |

A config JSON é a mesma em todos: só a URL, sem headers.

## Desinstalar

Remova o bloco `mcpServers.tribunal_tjpi_cert_negativa` (ou `servers.tribunal_tjpi_cert_negativa` no VS Code) do config do cliente e reinicie.
