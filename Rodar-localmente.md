# Rodar localmente

## Pré-requisitos

- Node.js 24
- PostgreSQL 16 ou mais novo, com um banco vazio
- Git

## Passo a passo

1. Clonar e instalar:
   ```bash
   git clone https://github.com/anndrelzz/Astro.git
   cd Astro
   npm ci
   ```
2. Criar o `.env` a partir do modelo e preencher pelo menos `DATABASE_URL`, `NEXTAUTH_SECRET` e `NEXTAUTH_URL=http://localhost:3000`:
   ```bash
   cp .env.example .env
   ```
   O `NEXTAUTH_SECRET` pode ser gerado com `openssl rand -base64 32`.
3. Criar as tabelas, com o RLS, e os dados de exemplo:
   ```bash
   npx prisma migrate deploy
   npx prisma db seed
   ```
4. Subir o site:
   ```bash
   npm run dev
   ```
   Abra http://localhost:3000/estetica-teste. O Admin de exemplo é o usuário criado pelo `prisma/seed.ts`.

## Sem as contas externas

Sem `RESEND_API_KEY`, os e-mails só aparecem no terminal (modo log). Sem `TELEGRAM_BOT_TOKEN`, o mesmo vale para o Telegram. Assim dá para usar o sistema inteiro sem nenhuma conta externa.

## Comandos úteis

| Comando | O que faz |
|---|---|
| `npm run dev` | Site em modo de desenvolvimento |
| `npm test` | Todos os testes (back e front) |
| `npm run test:back` / `npm run test:front` | Só uma parte |
| `npm run test:cobertura` | Testes com a cobertura e as metas |
| `npm run test:rls` | Testes de isolamento entre estéticas |
| `npm run lint` | ESLint |
| `npx tsc --noEmit` | Checagem de tipos |

## RLS no banco local

As policies de RLS só valem para um role sem superusuário e sem `BYPASSRLS`. Para os testes de isolamento valerem de verdade, a `DATABASE_URL` deve usar um role comum, dono do banco, como no CI e em produção. Com o usuário `postgres`, que é superusuário, o RLS é ignorado.
