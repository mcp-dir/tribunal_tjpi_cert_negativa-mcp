---
name: tribunal_tjpi_cert_negativa-mcp
description: Skill da REST API do Tribunal TJPI: Certidão Negativa na MCP.AI: 1 endpoint em /api/tribunal_tjpi_cert_negativa. Tribunal TJPI: Certidão Negativa, consulta em fonte oficial. Hospedado pela plataforma, sem credenciais da plataforma, pague por consulta com crédito pré-pago. Autentique com workspace API key (sk_live) gerada em app.mcp.ai/settings/api-keys. Use quando o usuário pedir algo coberto pelos endpoints.
---

# Tribunal TJPI: Certidão Negativa — REST API skill

Você tem acesso à **Tribunal TJPI: Certidão Negativa** REST API na MCP.AI.

> Tribunal TJPI: Certidão Negativa, consulta em fonte oficial. Hospedado pela plataforma, sem credenciais da plataforma, pague por consulta com crédito pré-pago.

## Base URL

```
https://api.mcp.ai/api/tribunal_tjpi_cert_negativa
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/tribunal_tjpi_cert_negativa/consultar \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"cep":"...","logradouro":"...","bairro":"...","uf":"...","municipio":"..."}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/tribunal_tjpi_cert_negativa/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (1)

#### `tribunal_tjpi_cert_negativa_consultar`

Tribunal TJPI: Certidão Negativa, consulta em fonte oficial. _(POST /api/tribunal_tjpi_cert_negativa/consultar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `tipo_certidao` | string | Não | Parâmetro de consulta "tipo_certidao". |
| `grau_jurisdicao` | string | Não | Parâmetro de consulta "grau_jurisdicao". |
| `nome` | string | Não | Parâmetro de consulta "nome". |
| `cpf` | string | Não | Parâmetro de consulta "cpf". |
| `rg` | string | Não | Parâmetro de consulta "rg". |
| `orgao_expedidor` | string | Não | Parâmetro de consulta "orgao_expedidor". |
| `estado_civil` | string | Não | Parâmetro de consulta "estado_civil". |
| `mae_requerente` | string | Não | Parâmetro de consulta "mae_requerente". |
| `pai_requerente` | string | Não | Parâmetro de consulta "pai_requerente". |
| `razao_social` | string | Não | Parâmetro de consulta "razao_social". |
| `representante_legal` | string | Não | Parâmetro de consulta "representante_legal". |
| `cnpj` | string | Não | Parâmetro de consulta "cnpj". |
| `cep` | string | Sim | Parâmetro de consulta "cep". |
| `logradouro` | string | Sim | Parâmetro de consulta "logradouro". |
| `bairro` | string | Sim | Parâmetro de consulta "bairro". |
| `uf` | string | Sim | Parâmetro de consulta "uf". |
| `municipio` | string | Sim | Parâmetro de consulta "municipio". |
| `numero_residencia` | string | Não | Parâmetro de consulta "numero_residencia". |
| `complemento` | string | Não | Parâmetro de consulta "complemento". |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_tribunal_tjpi_cert_negativa` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
