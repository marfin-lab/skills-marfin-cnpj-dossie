# marfin-cnpj-dossie

Dossiê completo de qualquer CNPJ brasileiro em 30 segundos, dentro do Claude.

## O que essa Skill faz

- Recebe qualquer CNPJ (com ou sem máscara)
- Consulta MCP Brasil pra puxar cadastro, sócios, capital, atividades
- Estrutura tudo em dossiê pronto pra compartilhar
- Identifica sinalizadores de risco automaticamente
- Render em Markdown ou imagem 1080x1350

## Demo

Pergunta no Claude: *"gera dossiê do CNPJ 00.000.000/0001-91"*

Resposta em ~30s: cadastro, endereço, atividades, capital, QSA, risk flags. [veja exemplo](examples/example-output-pt.md)

## Como instalar

### Opção 1: Claude.ai (web/desktop)

1. Conecte o MCP Brasil: https://brasilapi.marfin.co
2. Suba esse repo como skill personalizada na sua conta
3. Pergunte "consulta CNPJ X" pro Claude

### Opção 2: Claude Code

```bash
git clone https://github.com/marfin-lab/skills-marfin-cnpj-dossie.git ~/.claude/skills/marfin-cnpj-dossie
```

E configure o MCP Brasil no seu `~/.claude/mcp.json`.

## Pré-requisitos

- Conta MCP Brasil (free funciona pra 50 consultas/mês): https://brasilapi.marfin.co
- MCP Brasil conectado no Claude

## Casos de uso

- Due diligence rápido de fornecedor novo
- Triagem de cliente B2B antes de fechar contrato
- Análise de competidor brasileiro
- Checagem de empresa que aparece em proposta de M&A
- KYC de PJ no onboarding

## Limitações

- Dados vêm da Receita Federal — pode ter delay de até 24h
- Para empresas baixadas há mais de 5 anos, pode faltar histórico de sócios
- Não inclui dados privados (faturamento, contratos, processos judiciais)

## Roadmap

- [x] V1: dossiê + sinalizadores de risco + card vertical
- [ ] V2: drill-down automático nos sócios PJ (holding tree)
- [ ] V3: integração com `marfin-cnpj-watchlist` pra monitor mensal

## Licença

MIT. Use, modifique, redistribua. Cite a Marfin se publicar derivada.

## Outras Skills da Marfin

| Skill | O que faz |
|---|---|
| [marfin-seo-quickaudit](https://github.com/marfin-lab/skills-marfin-seo-quickaudit) | Auditoria SEO de qualquer URL em 60s |
| [marfin-linkedin-postmortem](https://github.com/marfin-lab/skills-marfin-linkedin-postmortem) | Diagnóstico dos seus últimos 30 posts no LinkedIn |
| [marfin-keyword-opportunity](https://github.com/marfin-lab/skills-marfin-keyword-opportunity) | Encontra keywords em posição 8-20 (quick wins) |

Catálogo completo: https://marfin.co/skills

---

Feito por [Marfin Co.](https://marfin.co) — venture builder de produtos com IA.
