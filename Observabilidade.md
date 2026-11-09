# Observabilidade

Como saber, sem esperar um cliente reclamar, se o Astro em produção está funcionando, quanto tempo ele leva para responder e o que deu errado quando algo falha.

## Visão geral

O Astro manda três tipos de dado para o **Grafana Cloud** (região São Paulo), pelo **OpenTelemetry**:

| Dado | Para que serve | Onde fica no Grafana |
|---|---|---|
| **Rastros** | Cada página e rota da API: método, rota, status (200, 404, 500) e tempo de resposta | Tempo |
| **Métricas** | Contagens e tempos calculados a partir dos rastros, para os gráficos | Prometheus |
| **Logs de erro** | A mensagem, o tipo e a pilha de cada falha do servidor | Loki |

```
Astro (App Service) ──OpenTelemetry──▶ Grafana Cloud ──▶ Painel "Astro — Produção"
                                                     └──▶ Alerta por e-mail
```

**Por que o Grafana Cloud:** o orientador pediu Grafana. Na versão em nuvem não é preciso instalar nem manter nada na Azure, e o plano grátis cobre o volume do Astro com folga. A consulta dos painéis e dos alertas roda no Grafana, sem custo no App Service.

**Liga só em produção.** O envio depende de duas variáveis de ambiente do App Service, `OTEL_EXPORTER_OTLP_ENDPOINT` e `OTEL_EXPORTER_OTLP_HEADERS`. Sem elas, no computador do desenvolvedor, nos testes e no CI, nada é enviado e nada quebra. Cada dado leva o ambiente (`deployment_environment_name`: `producao` ou `teste`), e o alerta olha só a produção.

## Onde está no código

| Arquivo | O que faz |
|---|---|
| `src/instrumentation.ts` | Liga a telemetria quando o servidor sobe (`register`) e recebe todo erro que escapa de uma página, rota da API ou server action (`onRequestError`) |
| `src/back/telemetria.ts` | Configura o envio dos rastros, das métricas e dos logs. Tira dos rastros a parte do endereço depois do `?`, onde ficam os tokens dos links de e-mail |
| `src/back/log-de-erro.ts` | `registrarFalha`: escreve o erro no terminal e manda para o Loki, já limpo |

Além do `onRequestError`, chamam `registrarFalha` os pontos que capturam a falha de propósito, para não derrubar o fluxo do cliente:
- o login, quando o banco falha;
- o envio de e-mail (Resend) e de Telegram;
- o registro das notificações;
- as rotas do cron dos lembretes e do webhook do Telegram, quando falta o segredo no servidor.

Sem isso, uma falha no envio dos lembretes não apareceria em tela nenhuma.

## LGPD

Antes de sair do servidor, a mensagem e a pilha de cada erro passam pelo `limparTexto`, que troca:
- e-mail por `[e-mail]`;
- endereço do banco (que traz usuário e senha) por `[banco]`;
- token longo por `[token]`;
- a parte depois do `?` dos endereços.

Os cabeçalhos do pedido, como o cookie da sessão, não são enviados. Nos rastros vão só o método, a rota, o status e o tempo, sem nome, e-mail ou placa.

## O painel "Astro — Produção"

![Painel Astro — Produção](imagens/observabilidade-painel.png)

| Quadro | O que mostra |
|---|---|
| Pedidos no período | Quantos pedidos o site recebeu |
| Pedidos com erro do servidor | Quantos terminaram em erro 500. Fica verde em 0 |
| Tempo de resposta (p95) | O tempo em que 95% dos pedidos respondem |
| Horários (`/api/slots`) p95 | O tempo da consulta de horários livres (RNF02: menos de 300 ms) |
| Pedidos por rota | Volume de cada página e rota da API |
| Tempo de resposta (p95) por rota | Qual rota está lenta |
| **Últimos erros** | As mensagens de erro do Loki, com a hora, de onde vieram e a pilha |
| Respostas por código HTTP | 200, 400, 404 e 500 ao longo do tempo |
| Últimos pedidos com erro | Os rastros dos pedidos que falharam, para abrir no Tempo |
| Pedidos lentos (mais de 1 s) | Os rastros dos pedidos mais demorados |

No print acima, o quadro "Últimos erros" mostra três falhas provocadas em 09/11/2026, no ambiente `teste`, para validar o caminho completo:
- um envio pela Resend para um endereço inválido (`[email:ERRO]`);
- uma mensagem do bot para um chat que não existe (`[telegram:ERRO]`);
- um erro de teste.

Repare que nenhuma das três mudou o "Pedidos com erro do servidor": são falhas que não derrubam tela nenhuma, e por isso só o log as mostra.

![Respostas por código HTTP, últimos pedidos com erro e pedidos lentos](imagens/observabilidade-rastros.png)

## Alerta por e-mail

![Regra de alerta Astro: erro na produção](imagens/observabilidade-alerta.png)

| | |
|---|---|
| **Regra** | Astro: erro na produção (pasta e grupo `Astro`) |
| **Consulta** | `sum(count_over_time({service_name="astro"} \| detected_level="error" \| deployment_environment_name="producao" [5m]))` |
| **Condição** | Maior que 0: basta um erro da produção nos últimos 5 minutos |
| **Frequência** | A cada 1 minuto, sem período de espera |
| **Sem dados** | `Normal`: sem erro, a consulta não devolve nada, e isso não é motivo de alerta |
| **Destino** | E-mail do desenvolvedor, com um link para o quadro "Últimos erros" |

O Grafana Cloud só manda alerta por e-mail para membros da organização no Grafana. Por isso o destino é o e-mail da conta do desenvolvedor.

![E-mail de teste do Grafana](imagens/observabilidade-email-alerta.png)

O print acima é o e-mail de teste do Grafana, enviado ao criar o destino. Um alerta real chega com o título **[FIRING:1] Astro: erro na produção**. Quando o erro sai da janela de 5 minutos, chega outro e-mail com **[RESOLVED]**.

## Como investigar um erro

1. Chega o e-mail do alerta. O botão do e-mail abre o painel "Astro — Produção".
2. No quadro **Últimos erros**, a linha mostra de onde veio o erro (`[pedido]`, `[login]`, `[email:ERRO]`, `[telegram:ERRO]`…), a mensagem e a hora.
3. Clicando na linha, aparecem os campos, entre eles `exception_stacktrace`, com o arquivo e a linha do código.
4. Se o erro veio de um pedido (`[pedido]`), o quadro **Últimos pedidos com erro** traz o rastro do mesmo pedido, com a rota e o tempo de cada etapa.
5. Para procurar à mão: **Explore**, fonte `grafanacloud-chipperpig1332-logs`, consulta `{service_name="astro"} | detected_level="error"`.

Os logs de texto completos do servidor continuam disponíveis na Azure: `az webapp log tail --resource-group astro-rg --name useastro` (ver [[Deploy e infraestrutura|Deploy-e-infraestrutura]]).

## Limites

- **Retenção:** no plano grátis, os logs e os rastros ficam cerca de 14 dias.
- **Escopo do log:** vão para o Loki só os erros (nível `ERROR`). Os pedidos que deram certo aparecem nos rastros, não no log.
- **Erros de uso não são falhas:** senha errada, campo inválido e horário ocupado (400, 404, 409) são respostas esperadas do sistema e não disparam alerta.
