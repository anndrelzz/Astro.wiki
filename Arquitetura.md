# Arquitetura

Os diagramas seguem o modelo C4: do sistema visto de fora (nível 1) até as partes de dentro da aplicação (nível 3).

## Nível 1: contexto

```mermaid
flowchart TB
  cliente(["Cliente da estética<br/>(celular)"])
  dono(["Dono da estética<br/>(Admin)"])
  astro["Astro<br/>agendamento online multi-estética"]
  resend["Resend<br/>envio de e-mail"]
  telegram["Telegram Bot API<br/>@useastro_bot"]
  github["GitHub Actions<br/>CI/CD e lembretes"]
  cliente -- "agenda, paga e cancela" --> astro
  dono -- "agenda, catálogo e financeiro" --> astro
  astro -- "confirmações, lembretes e links" --> resend
  astro -- "confirmações e lembretes" --> telegram
  telegram -- "webhook com /start" --> astro
  github -- "deploy e chamada dos lembretes a cada 15 min" --> astro
```

## Nível 2: containers

```mermaid
flowchart TB
  navegador["Navegador<br/>React (telas do cliente e do Admin)"]
  subgraph azure["Azure, Chile Central"]
    app["App Service useastro<br/>Next.js 16 (App Router), Node 24<br/>páginas no servidor + rotas /api"]
    db[("PostgreSQL Flexible useastro-db<br/>PostgreSQL 18, RLS forçado")]
  end
  resend["Resend"]
  telegram["Telegram Bot API"]
  gha["GitHub Actions"]
  navegador -- "HTTPS useastro.app.br" --> app
  app -- "Prisma 7 (adapter pg), role astro sem BYPASSRLS" --> db
  app --> resend
  app --> telegram
  telegram -- "webhook com secret_token" --> app
  gha -- "deploy (OIDC) + prisma migrate deploy" --> app
  gha -- "POST /api/cron/lembretes" --> app
```

## Nível 3: componentes da aplicação

O código fica separado em três partes, e a regra de dependência é: o `front` nunca importa do `back`.

| Pasta | O que tem |
|---|---|
| `src/app` | Só as rotas do Next: as páginas (`[slug]/...`) e as rotas da API (`api/...`) |
| `src/front` | Os componentes de tela: `cliente`, `admin`, `login`, `componentes` |
| `src/back` | O que só roda no servidor (todo arquivo começa com `import "server-only"`): autenticação, banco, notificações, horários livres, coringa, links por e-mail |
| `src/compartilhado` | Regras puras, usadas pelos dois lados: preço, fuso horário, financeiro, validações (Zod), domínio |

```mermaid
flowchart LR
  paginas["app/[slug]/*<br/>páginas"] --> front["front/*<br/>componentes"]
  paginas --> back
  rotas["app/api/*<br/>rotas"] --> back["back/*<br/>servidor"]
  rotas --> comp["compartilhado/*<br/>regras puras"]
  front --> comp
  back --> comp
  back --> tdb["tenant-db.ts<br/>withTenant()"]
  tdb --> prisma[("Prisma + RLS")]
```

## Decisões principais

- **Multi-estética com Row-Level Security.** Todas as tabelas da estética têm `tenantId` e `FORCE ROW LEVEL SECURITY`. Toda consulta passa por `withTenant(tenantId, ...)`, que abre uma transação e define `app.tenant_id`. Mesmo um filtro esquecido no código não alcança os dados de outra estética.
- **Horário sem conflito.** A confirmação do agendamento trava o dia da estética (`pg_advisory_xact_lock`, com `lock_timeout` de 3 s) e confere a vaga de novo antes de gravar. Duas pessoas no mesmo horário nunca passam da capacidade.
- **Notificações fora da transação.** O aviso é registrado junto com o agendamento e enviado depois do commit. O que falhar é reenviado pela rotina dos lembretes, até 3 tentativas.
- **Fuso de Brasília em todo lugar.** O servidor roda em UTC, e `compartilhado/fuso.ts` converte as datas para o horário da estética.
- **Regime de caixa no financeiro.** A receita conta pelo dia do pagamento (`pagoEm`), e não pelo dia do serviço.
- **Links por e-mail com hash.** Recuperação de senha e confirmação de e-mail usam um token aleatório que só existe no e-mail. No banco fica o sha256 dele.

## Tecnologias

Next.js 16, React 19, TypeScript, Tailwind CSS 4, Prisma 7, PostgreSQL 18, NextAuth 4 (JWT), Zod, Resend, Telegram Bot API, Vitest e Testing Library, SonarQube Cloud, GitHub Actions e Azure (App Service, PostgreSQL Flexible Server).
