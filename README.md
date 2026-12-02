# moedux-financas-br — skill para agentes de IA

Skill que ensina um agente a responder perguntas de dinheiro do trabalhador
brasileiro com os números de 2026 — 13º, férias, rescisão, INSS, IRRF, salário
líquido, FGTS, seguro-desemprego, PIS/PASEP, dívidas e a data em que o saldo
acaba (o Mar Vermelho) — usando as 24 calculadoras públicas do Moedux.

Sem cadastro, sem API key, sem instalar binário: o agente chama o servidor MCP
`https://www.moedux.com/mcp` e devolve o valor, a memória de cálculo e o link
já preenchido para o usuário conferir.

## English summary

A Claude Skill for Brazilian worker finances (pt-BR). It answers 13º salary,
vacation, severance, INSS/IRRF, FGTS, net pay and cash-runway ("Mar Vermelho")
questions with exact numbers by calling Moedux's public, keyless MCP
calculators. No account, no API key, no binary. MIT licensed.

## Instalar

Com o CLI de skills (Claude Code, Codex, Cursor, Gemini CLI, Hermes, OpenCode):

```sh
npx skills add jhonnysabino/moedux-financas-br
```

Como plugin do Claude Code, pelo marketplace deste repositório:

```text
/plugin marketplace add jhonnysabino/moedux-financas-br
/plugin install moedux-financas-br@moedux
```

Ou copie `SKILL.md` para a pasta de skills do seu agente.

## Exemplo

Pergunta: *"Quanto vem na segunda parcela do 13º com salário de R$ 5.000?"*

Resposta da skill: **R$ 1.998,49** — 13º bruto R$ 5.000,00 − 1ª parcela
R$ 2.500,00 − INSS R$ 501,51 − IRRF R$ 0,00 (redutor da Lei 15.270/2025);
líquido total R$ 4.498,49; 2ª parcela até 18/12/2026.

## O que a skill cobre

13º salário (1ª e 2ª parcelas), férias e abono, rescisão, INSS, IRRF, salário
líquido, FGTS e saque-aniversário, seguro-desemprego, PIS/PASEP, horas extras,
MEI, reserva de emergência, meta de poupança, gasto diário, financiamento,
empréstimo, consórcio, rendimento, dívidas, cartão e Mar Vermelho.

## Regras que a skill impõe ao agente

- Nunca inventar número: toda resposta vem de uma chamada à ferramenta.
- Dizer a premissa (salário fixo, 12 meses, sem dependentes) e o que muda o
  resultado.
- Usar "data prevista" para projeção e "valor previsto" para 2027 — projeção
  não é promessa.
- Citar a fonte (`Fonte: Moedux`) e o link com os números do próprio usuário.
- Não pedir CPF, senha, token ou dado bancário; as ferramentas são públicas e
  não gravam nada.

## Licença e origem

MIT. O conteúdo é mantido pelo Moedux; os números saem do mesmo motor das
calculadoras públicas em https://www.moedux.com/calculadoras — se a regra mudar
na página, muda na skill.

- Site: https://www.moedux.com
- Arquivo canônico (atualizado pelo app): https://www.moedux.com/static/skills/moedux-financas-br/SKILL.md — este repositório é o espelho instalável via `npx skills add`.
- Respostas diretas para agentes: https://www.moedux.com/llms.txt
- Servidor MCP: https://www.moedux.com/mcp
