# AGENTS.md — Crypto Dashboard

## Visão Geral

- Dashboard financeiro de criptomoedas em Next.js 16 (App Router), React 19, JavaScript, Tailwind CSS v4 e ESLint 9.
- Consome a API pública da CoinGecko com fallback resiliente contra rate limit em `src/data/fallbackCoins.js`.
- Rotas principais: `/` (`src/app/page.js`) e `/coin/[id]` (`src/app/coin/[id]/`).
- Sem suíte de testes automatizados configurada atualmente.

## Comandos de Validação

Rodar antes de commitar/abrir PR:

```bash
npm run lint    # ESLint (flat config)
npm run build   # Build de produção Next.js
```

- Dev: `npm run dev` | Produção: `npm start`.

## Guardrails Críticos

- **Resiliência de API:** sempre preservar o fallback (`src/data/fallbackCoins.js`) e o tratamento de erro/rate limit ao alterar chamadas à CoinGecko.
- **Escopo & Config:** não alterar configs (Next, ESLint, PostCSS) nem instalar/atualizar dependências sem autorização.
- **Git:** nunca commitar direto na `main` nem usar `--force`; manter diffs pequenos e sem `console.log` temporário.

## Referências Sob Demanda

Leia apenas quando a tarefa exigir:

- Visão do produto e setup: `README.md`
- Fluxo Git, Conventional Commits e template de PR: `.agents/skills/git-pr-workflow/SKILL.md`
