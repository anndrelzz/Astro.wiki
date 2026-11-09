# Desempenho e segurança

Resultados do marco **M5 (Qualidade e Segurança)** do RFC, medidos em 09/11/2026:
- o teste de carga (RNF02 e RNF05);
- o tempo de carregamento no 4G (RNF01);
- a auditoria OWASP Top 10.

Os testes de isolamento entre estéticas (RNF06), também do M5, estão em [[Qualidade]].

## Resumo

| Requisito | Meta do RFC | Resultado | Situação |
|---|---|---|---|
| RNF05 | 100 estéticas ativas sem degradação | 100 estéticas; sem erro até 25 clientes simultâneos (cerca de 9 pedidos/s) | Atendido em ritmo real; o limite está na CPU do B1 |
| RNF02 | Horários livres em menos de 300 ms | p95 de 320 ms com 10 clientes simultâneos (mediana de 82 ms), medido no cliente, com a rede incluída | No limite |
| RNF01 | Páginas em menos de 2 s no 4G | Primeiro conteúdo em 1,0 a 1,3 s em todas as páginas; conteúdo principal entre 2,6 e 3,9 s na simulação mais exigente | Parcial |
| Segurança | Auditoria OWASP | 10 de 10 itens com proteção; as 3 lacunas encontradas foram corrigidas (#128, #129 e #130) | Atendido |

## Teste de carga (RNF02 e RNF05)

### Como foi feito

- **Ferramenta:** [k6](https://k6.io), com os scripts em `tests/carga/` (PR #127).
- **Dados:** `esteticas-de-carga.ts` cria 100 estéticas de teste (`zzcarga001` a `zzcarga100`) pela mesma função do autocadastro. Cada uma tem serviço, preço, grade de 08:00 às 18:00 e um cliente com carro. Os clientes de teste não têm e-mail confirmado nem Telegram, então nenhum aviso saiu.
- **Cenário:** `agendamento.js` faz de cada usuário virtual o cliente de uma estética. Ele entra uma vez e, em voltas sucessivas, abre a vitrine, consulta os horários de um dia e, em 25% das voltas, agenda um horário livre (PIX ou no local), com pausas de 1 a 3 s entre os passos.
- **Carga:** 1 minuto subindo até o número de clientes, 3 minutos no pico e 30 segundos descendo.
- **Onde:** na produção (`useastro.app.br`, App Service **B1** com 1 núcleo, e PostgreSQL **B1ms**), num horário sem uso real. As estéticas de teste foram apagadas ao fim de cada sessão, e a contagem final ficou em 0.

```bash
npx tsx tests/carga/esteticas-de-carga.ts criar 100
k6 run -e BASE_URL=https://useastro.app.br -e VUS=25 tests/carga/agendamento.js
npx tsx tests/carga/esteticas-de-carga.ts apagar
```

### Resultados na produção

| Clientes simultâneos | Pedidos | Falhas | Horários (mediana / p95) | Vitrine (p95) | Agendar (p95) | CPU do B1 (máx.) |
|---|---|---|---|---|---|---|
| 10 | 1.043 | 0% | 82 / 320 ms | 575 ms | 251 ms | 45% |
| 25 | 2.541 | 0% | 106 / 614 ms | 1,3 s | 1,1 s | 64% |
| 50 | 3.944 | 0,15% | 382 / 1.447 ms | 3,4 s | 1,9 s | 97% |
| 100 | 3.979 | 13% | 945 / 5.760 ms | 11,4 s | 5,3 s | 100% |

Os tempos foram medidos pelo k6 e incluem a ida e a volta pela internet até a Azure. No mesmo teste rodando no computador do desenvolvedor, com 100 clientes, não houve falhas, e os horários tiveram p95 de 226 ms.

### Onde está o limite

- **O gargalo é a CPU do App Service.** Com 50 clientes ou mais, o B1 chega a 97–100%. O PostgreSQL ficou entre 6% e 14% de CPU em todas as rodadas, com no máximo 29 conexões.
- **Os erros aparecem como `Unable to start a transaction in the given time`.** Cada pedido abre uma transação (o `withTenant`, que garante o isolamento). O site mantém até 10 conexões com o banco, e o Prisma espera no máximo 2 s por uma livre. Com a CPU saturada, as transações demoram mais, e quem espera mais de 2 s recebe o erro.
- **Na rodada de 50, os 5 erros aconteceram no primeiro minuto,** na chegada dos clientes: todos fazem login quase ao mesmo tempo, e conferir senha com bcrypt é lento de propósito.

### O que isso significa para o RNF05

Na rodada de 25 clientes, o sistema atendeu cerca de 9 pedidos por segundo sem nenhum erro. Isso equivale a uns 1,9 agendamentos completos por segundo, ou cerca de 6.800 por hora. Já 100 estéticas com 20 agendamentos por dia cada somam 2.000 agendamentos **por dia**. Em ritmo real, o B1 atende as 100 estéticas com folga. O que ele não sustenta é um pico de 50 a 100 pessoas clicando sem parar ao mesmo tempo.

Para um volume maior, o caminho é escalar o App Service (B2 ou duas instâncias), sem mudar o código: o banco e a aplicação não foram o limite.

### O teste visto pela observabilidade

O teste com 100 clientes também serviu de incidente real para a [[Observabilidade]]:

![Painel do Grafana durante o teste com 100 clientes](imagens/carga-grafana-pico.png)

![Últimos erros: a causa no log](imagens/carga-ultimos-erros.png)

O alerta disparou às 14h08, 1 minuto depois do início do teste, e se encerrou sozinho às 14h18, quando os erros saíram da janela de 5 minutos:

![Alerta disparado durante o teste](imagens/carga-alerta-firing.png)

![Alerta resolvido depois do teste](imagens/carga-alerta-resolved.png)

## Carregamento no 4G (RNF01)

### Como foi feito

- **Ferramenta:** Lighthouse 12.6.1, em modo celular, com a simulação padrão de "4G lento": 1,6 Mbps, 150 ms de latência e um celular 4 vezes mais lento que um computador.
- **Páginas públicas:** medidas na produção.
- **Páginas com login:** medidas no build de produção local, com um cliente de teste. A página de login, medida nos dois lugares, deu o mesmo resultado (2,89 s e 2,91 s).
- **Métricas:**
  - **FCP** (*First Contentful Paint*), quando aparece o primeiro conteúdo na tela;
  - **LCP** (*Largest Contentful Paint*), quando aparece o maior elemento, o conteúdo principal.

### Resultados

| Página | Onde | Nota | FCP | LCP (simulado) | LCP medido sem simulação |
|---|---|---|---|---|---|
| Inicial (landing) | Produção | 77 | 1,33 s | 3,85 s | 3,13 s |
| `/start` | Produção | 94 | 1,05 s | 2,62 s | 1,07 s |
| Login da estética | Produção | 89 | 1,16 s | 2,89 s | 1,44 s |
| Vitrine | Local | 95 | 1,24 s | 2,87 s | 0,88 s |
| Agendar | Local | 92 | 1,08 s | 3,02 s | 0,81 s |
| Histórico | Local | 91 | 1,08 s | 3,05 s | 0,84 s |

### Leitura

- **O primeiro conteúdo aparece em menos de 2 s em todas as páginas,** mesmo na simulação mais exigente.
- **Medido sem simulação, o conteúdo principal aparece junto com o primeiro** em todas as páginas do sistema (0,8 a 1,4 s). Só na simulação de 4G lento com celular lento ele passa de 2 s: o servidor responde em 0,1 a 0,5 s, mas o celular precisa baixar uns 200 KB de JavaScript, além do CSS e das fontes, com 150 ms de atraso em cada ida e volta.
- **A página inicial é a mais pesada:** a imagem principal e as animações exigem cerca de 10 s de trabalho de CPU do celular simulado. Ela é a vitrine do Astro para os donos de estética, não faz parte do fluxo de agendamento, e foi mantida como está.
- **Tentativa registrada:** carregar a biblioteca de animação só quando a tela de sucesso aparece reduziu o JavaScript do login e do `/start` em cerca de 20%, mas o LCP não mudou (mediana de 3 medições: 2,94 → 2,99 s e 2,95 → 2,84 s). A mudança foi descartada, porque o peso que segura o LCP está nas idas e voltas e no núcleo do Next.js e do React.

## Auditoria OWASP Top 10

### Como foi feita

Foi uma **revisão do código guiada pelo OWASP Top 10 (2021)**, item por item, com verificação na produção (cabeçalhos com `curl -I`) e ferramentas automáticas: `npm audit`, SonarCloud no CI e Dependabot. Não é um teste de invasão (pentest).

### Resultado

| # | Risco | Como o Astro se protege |
|---|---|---|
| A01 | Controle de acesso | Row-Level Security em todas as tabelas da estética; toda consulta passa por `withTenant`; as rotas do Admin conferem o papel; testes de isolamento no CI |
| A02 | Falhas de criptografia | Senhas com bcrypt; HTTPS obrigatório (HSTS de 2 anos); os tokens dos links de e-mail ficam só como hash SHA-256; o IP do cadastro fica só como HMAC; os segredos ficam nas variáveis do App Service |
| A03 | Injeção | Prisma com parâmetros, inclusive nas consultas escritas à mão; validação com zod; o React escapa o HTML; nenhum `dangerouslySetInnerHTML`; os e-mails passam por `escapar` |
| A04 | Design inseguro | Limite de 5 tentativas no login; campo isca e limite por conexão no autocadastro de estética e no cadastro de cliente (#130); no máximo 3 pedidos de nova senha por hora; preço calculado no servidor (RN01); trava contra dois agendamentos no mesmo horário; prazo de cancelamento conferido no servidor |
| A05 | Configuração insegura | Cabeçalhos de segurança em toda resposta: CSP `frame-ancestors`, `X-Frame-Options`, `nosniff`, `Referrer-Policy`, `Permissions-Policy` e HSTS, conferidos por teste; sem `X-Powered-By` (#129) |
| A06 | Componentes vulneráveis | Dependabot ligado; Prisma 7.10.1 e `npm audit fix` (#128): **0 vulnerabilidades** nas dependências de produção |
| A07 | Falhas de autenticação | Limite de login; regras de senha; sessão com validade; link de nova senha de 1 h e uso único; confirmação de e-mail; "esqueci a senha" com a mesma resposta, tenha conta ou não |
| A08 | Integridade do software | CI obrigatório antes do deploy; deploy do GitHub Actions por OIDC, sem senha guardada; `package-lock`; segredo no webhook do Telegram e no cron |
| A09 | Log e monitoramento | Rastros, log de erro com filtro LGPD e alerta por e-mail no Grafana Cloud ([[Observabilidade]]) |
| A10 | SSRF | O servidor nunca busca um endereço vindo do usuário; o upload do logo confere o tipo real do arquivo e limita a 2 MB |

### Lacunas encontradas e corrigidas

| Item | Lacuna | Correção |
|---|---|---|
| A06 | 8 vulnerabilidades (4 altas) nas dependências de produção, todas vindas da ferramenta do Prisma (`mysql2`, `@hono/node-server`, `deepmerge-ts` e `valibot`) | #128: Prisma 7.8 → 7.10.1, com as três partes juntas, e `npm audit fix` |
| A05 | A produção respondia `X-Powered-By: Next.js` | #129: `poweredByHeader: false`, com teste dos cabeçalhos |
| A04 | O cadastro de cliente não tinha limite contra robô | #130: campo isca e no máximo 10 contas por hora da mesma conexão em cada estética |

### Riscos aceitos

- **8 avisos moderados só em dependências de desenvolvimento**, no `minimatch` usado pelo ESLint. A única correção oferecida rebaixaria o `eslint-config-next` para a versão 15. Esse pacote roda só no CI e no computador do desenvolvedor, nunca no App Service.
- **A CSP só proíbe abrir o Astro dentro de um iframe.** Uma CSP completa exige nonce nos scripts do Next.js e ficou para depois.
- **O cadastro avisa quando o e-mail já existe** (409), para o cliente entender o erro. O limite de login e o limite de cadastro reduzem o uso disso para descobrir contas.
