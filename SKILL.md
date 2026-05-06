---
name: marfin-cnpj-dossie
description: "Use this skill when the user wants a complete dossier of a Brazilian CNPJ. Triggers include: 'gera dossiê do CNPJ', 'verifica essa empresa', 'consulta CNPJ 00.000.000/0001-00', 'check this Brazilian company', 'due diligence rápido nesse CNPJ'. The skill validates the CNPJ format, queries MCP Brasil for cadastral, ownership and risk data, structures the response into a print-ready dossier and flags red flags. Do NOT use this skill for CPF (use marfin-cpf-consulta), recurring monitoring of multiple CNPJs (use marfin-cnpj-watchlist), or for non-Brazilian entities."
license: MIT
version: 1.0.0
author: Marfin Co.
requires_mcp:
  - name: MCP Brasil
    url: https://mcp.brasilapi.marfin.co/mcp
    signup: https://brasilapi.marfin.co
---

# Marfin CNPJ Dossiê

## What this skill does

Receives a Brazilian CNPJ and returns a structured dossier with everything that is public:

1. Cadastral data (razão social, nome fantasia, abertura, natureza, porte)
2. Address (full + ZIP code)
3. Cadastral status (ativa, baixada, suspensa, with reason)
4. Activities (CNAE primary and secondary)
5. Capital social (declared, integralized, evolution if available)
6. Quadro societário (sócios, qualification, percent)
7. Risk flags (domicílio fiscal, MEI status, Simples Nacional, irregularities)

Designed to run in under 30 seconds for a single CNPJ.

## When to use

Trigger this skill when the user says any of:
- "gera dossiê do CNPJ X"
- "consulta CNPJ X"
- "verifica essa empresa: X"
- "due diligence em X"
- "check this Brazilian company: X"
- "is X a real company?"

Do NOT trigger for:
- CPF lookups: use `marfin-cpf-consulta`
- Bulk monitoring of CNPJs: use `marfin-cnpj-watchlist`
- Foreign entities: this skill only handles Brazilian CNPJs

## Required setup

The user needs MCP Brasil connected.

If the MCP is missing:

1. Tell the user: "Pra consultar CNPJs preciso do MCP Brasil conectado. Acesse https://brasilapi.marfin.co e siga o setup."
2. Stop. Do not attempt the lookup without the MCP.

## Workflow

### Step 1: Validate the CNPJ format

Accept these formats:
- `00.000.000/0001-00`
- `00000000000100`
- 14 digits with any separators

Strip all non-digit characters and check length is 14.

If invalid:
- Ask: "Esse CNPJ tá com formato estranho. Confirma os 14 dígitos?"
- Stop until corrected.

If the user provided a partial CNPJ (less than 14 digits), do not guess. Ask for the full number.

### Step 2: Query MCP Brasil

Call:

```
MCP Brasil:dados_cnpj_credits(cnpj="<14 digits>")
```

This returns the full cadastral payload. If credit balance is exhausted, report it and stop.

### Step 3: Structure the dossier

Map the API response to user-facing sections:

| API Field | User-Facing Section |
|---|---|
| razao_social | Razão social |
| nome_fantasia | Nome fantasia |
| abertura | Data de abertura |
| natureza_juridica | Natureza jurídica |
| porte | Porte da empresa |
| situacao_cadastral | Situação cadastral |
| motivo_situacao | Motivo (se baixada/suspensa) |
| logradouro + numero + bairro + municipio + uf + cep | Endereço completo |
| atividade_principal | CNAE primário |
| atividades_secundarias | CNAE secundários |
| capital_social | Capital social |
| qsa | Quadro societário |
| simples_nacional | Optante do Simples |
| mei | MEI status |

### Step 4: Identify risk flags

Flag the following situations:

| Condition | Flag |
|---|---|
| `situacao_cadastral` ≠ "ATIVA" | Cadastral risk: descrever motivo |
| `data_situacao` há menos de 90 dias | Recent change in status — investigate |
| Capital social = 0 ou não declarado | Capital risk: empresa sem capital declarado |
| QSA com 0 sócios | Ownership unclear |
| `endereco_correspondencia` ≠ endereço sede | Domicílio fiscal divergente |
| Atividade principal "Holding" + capital social baixo | Possível pessoa jurídica de fachada |

If no risk flags, state explicitly: "Risco identificado: nenhum nos dados públicos."

### Step 5: Render the dossier

Use the template in `templates/dossier.md`. The card MUST contain:

- CNPJ formatado (00.000.000/0001-00)
- All sections from Step 3
- Risk flags from Step 4
- Footer: "Dossiê gerado via Marfin Skills + MCP Brasil"

If the user asks for a "print" or "imagem", render as `templates/dossier.html` sized 1080x1350 (vertical card for LinkedIn/Instagram).

### Step 6: Offer next steps

End with 2-3 contextual options. Examples:

- "Quer que eu gere o dossiê dos top 5 sócios também (precisa marfin-cpf-consulta)?"
- "Te mando o monitor mensal desse CNPJ pra mudanças de status?"
- "Comparo com 2 concorrentes do mesmo CNAE?"

## Output rules (Marfin voice)

- Brazilian Portuguese by default. Switch to English if the user wrote in English (rare for CNPJ).
- No emojis in the deliverable.
- Currency always in BRL with R$ prefix and 2 decimals.
- Dates in DD/MM/AAAA format.
- CNPJ always formatted with separators in the output.
- Direct, no fluff. Avoid: "essencial", "crucial", "fundamental", "vital", "no entanto", "entretanto", "eficaz", "utilizar", "em resumo", "abordagem".
- Never use em-dash (—) or en-dash (–). Use colons or parentheses instead.
- Risk flags must be objective ("capital social = R$ 1.000,00 abaixo da média do CNAE"), not speculative ("parece suspeito").

## Error handling

| Situation | Action |
|---|---|
| MCP returns 404 (CNPJ not found) | Inform user: "CNPJ não encontrado na base da Receita. Confirma os dígitos." |
| MCP returns 429 (rate limit) | Wait 5s and retry once. If still fails, report and stop. |
| MCP returns timeout | Retry once. If fails, suggest: "Tenta de novo em 1min ou abre direto em https://www.receita.fazenda.gov.br" |
| Empresa BAIXADA há mais de 5 anos | Add note: "Empresa baixada há mais de 5 anos. Dados de QSA podem estar incompletos." |
| Sócio é outra PJ | Mark as "PJ holding" and offer to drill down with another `marfin-cnpj-dossie` call |

## Examples

See `examples/` folder for:
- `example-output-pt.md` — dossiê completo de uma S.A. ativa
- `example-output-baixada.md` — exemplo de empresa baixada com risco
- `example-card-vertical.html` — card 1080x1350 pra compartilhar

## Files in this skill

```
marfin-cnpj-dossie/
├── SKILL.md                          (this file)
├── README.md
├── templates/
│   ├── dossier.md                    (markdown template)
│   └── dossier.html                  (1080x1350 HTML card)
└── examples/
    ├── example-output-pt.md
    ├── example-output-baixada.md
    └── example-card-vertical.html
```
