# Rodar localmente

Há dois caminhos. O **Docker** é o mais rápido para quem quer só rodar o projeto, sem instalar Node nem PostgreSQL. O **manual** é o melhor para quem vai programar no dia a dia, porque o site atualiza sozinho a cada mudança no código.

## Com Docker

Só precisa do [Docker Desktop](https://www.docker.com/products/docker-desktop/).

```bash
git clone https://github.com/anndrelzz/Astro.git
cd Astro
docker compose up --build
```

Abra http://localhost:3000/estetica-teste. O Admin de exemplo é o usuário criado pelo `prisma/seed.ts`.

O `docker-compose.yml` sobe três serviços, nesta ordem:

| Serviço | O que faz |
|---|---|
| `banco` | PostgreSQL 18, a mesma versão da produção. Na primeira vez, `scripts/docker/criar-banco.sql` cria o usuário `astro`, dono do banco e **sem** superusuário nem `BYPASSRLS`, como no CI e na produção: assim o isolamento entre estéticas (RLS) vale |
| `migrar` | Aplica as migrations e a seed, e termina (aparece como "Exited (0)") |
| `site` | O Astro, no modo `standalone` da produção, na porta 3000. Só sobe depois que o `migrar` terminou bem |

O `Dockerfile` monta a imagem em três etapas: instala as dependências, compila (`npm run build`) e copia para a imagem final só o necessário para rodar, sem o código-fonte e sem as ferramentas de build. O site roda com o usuário `node`, não como root.

| Comando | O que faz |
|---|---|
| `docker compose up --build` | Monta as imagens e liga tudo |
| `docker compose down` | Desliga e remove os contêineres (o banco fica guardado no volume) |
| `docker compose down -v` | Desliga e apaga também o banco, para começar do zero |

Detalhes:
- **Segredos:** o `.dockerignore` deixa o `.env` fora da imagem. O compose usa só valores de teste; sem `RESEND_API_KEY` e `TELEGRAM_BOT_TOKEN`, os e-mails e as mensagens aparecem no log do serviço `site`.
- **Porta do banco:** dentro do Docker é a 5432; no computador, a **5433**, para não brigar com um PostgreSQL instalado.
- **Memória:** no Windows, o Docker Desktop roda numa máquina virtual que reserva cerca de 3 GB de RAM. Depois de usar, feche o Docker Desktop (ícone da baleia → Quit) para liberar a memória.
- **A produção não usa Docker:** ela roda no App Service da Azure (ver [[Deploy e infraestrutura|Deploy-e-infraestrutura]]). O Docker serve para rodar o projeto em qualquer máquina e mostra que ele é portátil.

## Manual (para desenvolver)

### Pré-requisitos

- Node.js 24
- PostgreSQL 16 ou mais novo, com um banco vazio
- Git

### Passo a passo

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
