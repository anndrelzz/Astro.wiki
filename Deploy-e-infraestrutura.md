# Deploy e infraestrutura

Produção em https://useastro.app.br, na Azure. O passo a passo completo e os scripts de criação estão em [`infra/README.md`](https://github.com/anndrelzz/Astro/blob/main/infra/README.md).

## Ambientes

| Ambiente | Onde | Banco |
|---|---|---|
| Desenvolvimento | máquina do desenvolvedor (`npm run dev`) | PostgreSQL local |
| Produção | Azure App Service `useastro` | Azure PostgreSQL Flexible `useastro-db` |

## Recursos na Azure (grupo `astro-rg`, Chile Central)

| Recurso | Nome | Para que serve |
|---|---|---|
| App Service (plano B1 Linux) | `useastro` | O site Next.js (Node 24, `node server.js`) |
| PostgreSQL Flexible Server | `useastro-db` | O banco (PostgreSQL 18, B1ms) |
| Identidade gerenciada | `astro-deploy` | O login do GitHub Actions no deploy, por OIDC, sem senha |
| Orçamento | `astro-orcamento` | Aviso por e-mail em 30%, 60% e 90% de US$ 100 |

A região é Chile Central porque a assinatura Azure for Students não permite Brazil South. É a região permitida mais perto do Brasil.

## Pipeline

```mermaid
flowchart LR
  pr["Pull request"] --> ci["CI<br/>lint, tipos, build,<br/>testes com cobertura,<br/>RLS, Sonar"]
  ci -- "merge na main" --> ci2["CI na main"]
  ci2 -- "passou" --> cd["Deploy"]
  cd --> b["build standalone"]
  b --> m["libera o IP do runner no banco<br/>prisma migrate deploy<br/>fecha o banco"]
  m --> z["envia o pacote .zip<br/>(clean deploy)"]
  z --> s["confere se o site respondeu"]
```

- **CI** (`.github/workflows/ci.yml`): roda em todo PR e na `main`. Inclui as metas de cobertura e o banco PostgreSQL de serviço para os testes de rota e de RLS.
- **CD** (`.github/workflows/deploy.yml`): roda sozinho quando o CI da `main` passa, ou na mão em Actions → Deploy → Run workflow. As migrations do Prisma são aplicadas antes da versão nova subir.
- **Lembretes** (`.github/workflows/lembretes.yml`): a cada 15 minutos, chama `POST /api/cron/lembretes` com o `CRON_SECRET`.

## Segurança da infraestrutura

- O banco não aceita conexão da internet. O deploy libera só o IP da máquina do GitHub, durante as migrations.
- A aplicação conecta com um role sem superusuário e sem `BYPASSRLS`, então o RLS vale de verdade.
- Os segredos ficam nas configurações do App Service e nos secrets do GitHub, nunca no código. O pacote do deploy não leva `.env`.
- O site só aceita HTTPS (TLS 1.2 ou maior), com o certificado gerenciado pela Azure, e o FTP está desligado.

## Domínio e e-mail

- **`useastro.app.br`**, no Registro.br: registro A para o App Service e TXT `asuid` para a verificação na Azure.
- **E-mail pelo Resend**, enviado de `nao-responda@useastro.app.br`, com DKIM, SPF e DMARC no Registro.br, e recebimento (MX) ligado para as contas do domínio.
- **Telegram:** o bot `@useastro_bot`, com o webhook em `/api/telegram/webhook` protegido por `secret_token`.

## Operação

- **O banco fica ligado 24 horas.** O B1ms é gratuito no Azure for Students (750 horas por mês, mais que as 744 de um mês de 31 dias, e 32 GB de disco). Pausar o banco não economiza crédito: o App Service B1 é cobrado por hora enquanto o plano existir, com o banco ligado ou não. Com o banco parado, o site não carrega dados e os lembretes não saem.
- **Créditos:** portal → Gerenciamento de custo + cobrança → perfil de cobrança. O orçamento `astro-orcamento` avisa por e-mail em 30%, 60% e 90% dos US$ 100.
- **Ver os logs:** `az webapp log tail --resource-group astro-rg --name useastro`.
