# Requisitos

Os requisitos do RFC, com o status em produção (https://useastro.app.br) em 05/11/2026 (RNF01, RNF02 e RNF05 medidos em 09/11) e onde cada um está no código. As mudanças aprovadas depois do RFC estão em [[Alterações do RFC|Alteracoes-do-RFC]].

## Requisitos funcionais

Todos os 20 estão funcionando em produção.

| ID | Requisito | Onde está |
|---|---|---|
| RF01 | O Admin cadastra serviços com preço por segmento de veículo | `app/[slug]/admin/catalogo`, `api/servicos`, `api/segmentos` |
| RF02 | O Admin configura a grade de horários e a capacidade simultânea | `app/[slug]/admin/horarios`, `api/tenant/horarios` |
| RF03 | Autenticação para ver os serviços e agendar | `proxy.ts`, `back/auth.ts` (NextAuth) |
| RF04 | Preço calculado pelo segmento do veículo | `compartilhado/precificacao.ts` |
| RF05 | PIX copia e cola configurado pelo Admin | `app/[slug]/pagamento` |
| RF06 | O Admin confirma o PIX manualmente | `api/agendamentos/[id]/confirmar-pagamento` |
| RF07 | Pagamento no local como alternativa | `api/agendamentos` (`formaPagamento: LOCAL`) |
| RF08 | Confirmação do agendamento por e-mail e Telegram | `back/notificacoes` (Resend e bot `@useastro_bot`) |
| RF09 | Lembretes de 24 h e 2 h antes | `back/notificacoes/lembretes.ts`, disparado a cada 15 min pelo GitHub Actions |
| RF10 | Cancelamento pelo Admin e pelo cliente | `api/agendamentos/[id]/cancelar` |
| RF11 | Painel com os agendamentos do dia e da semana | `app/[slug]/admin`, `app/[slug]/admin/agendamentos` |
| RF12 | Dashboard financeiro por período e por serviço | `app/[slug]/admin/financeiro`, `api/financeiro/exportar` (CSV) |
| RF13 | Identidade visual por estética (logo e cor) | `app/[slug]/admin/identidade`, `api/tenant/logo` |
| RF14 | URL pública por estética | `app/[slug]` (`useastro.app.br/<slug>`) |
| RF15 | Histórico de agendamentos e veículos do cliente | `app/[slug]/historico`, `app/[slug]/perfil` |
| RF16 | Alerta e cadastro do veículo antes de agendar | `front/cliente/home-servicos.tsx`, `front/cliente/novo-veiculo-form.tsx` |
| RF17 | O Admin configura a chave PIX | `app/[slug]/admin/configuracoes`, `api/tenant` |
| RF18 | O Admin configura a antecedência mínima de cancelamento | `app/[slug]/admin/configuracoes` (`cancelamentoHorasLimite`) |
| RF19 | O cliente não cancela dentro da janela | `api/agendamentos/[id]/cancelar` |
| RF20 | O cliente vincula o Telegram | `api/telegram/vincular`, `api/telegram/webhook` |

## Requisitos não funcionais

| ID | Requisito | Status |
|---|---|---|
| RNF01 | Páginas em menos de 2 s no 4G | Parcial (09/11, Lighthouse): primeiro conteúdo em 1,0 a 1,3 s em todas as páginas; conteúdo principal entre 2,6 e 3,9 s na simulação de 4G lento com celular lento, e entre 0,8 e 1,4 s medido sem simulação (exceto a página inicial). Ver [[Desempenho e segurança\|Desempenho-e-seguranca]] |
| RNF02 | Consulta de horários livres em menos de 300 ms | No limite (09/11, k6 na produção): p95 de 320 ms com 10 clientes simultâneos, medido no cliente e com a rede incluída (mediana de 82 ms); 614 ms com 25 |
| RNF03 | PIX confirmado manualmente pelo Admin | Atendido |
| RNF04 | Uptime de 99,5% | Site e banco no ar 24 horas desde 03/11/2026 (App Service B1 e PostgreSQL B1ms na Azure). Qualquer erro no servidor dispara o alerta por e-mail do Grafana ([[Observabilidade]]). A porcentagem de disponibilidade não foi medida formalmente. |
| RNF05 | 100 estéticas ativas sem degradação | Atendido em ritmo real (09/11, k6 na produção com 100 estéticas): sem erro até 25 clientes simultâneos (cerca de 9 pedidos/s); 0,15% de falhas com 50 e 13% com 100, quando a CPU do App Service B1 chega a 100% |
| RNF06 | Isolamento por Row-Level Security | Atendido: `FORCE ROW LEVEL SECURITY` em todas as tabelas da estética, conexão com um role sem `BYPASSRLS`, e testes de isolamento no CI |
| RNF07 | JWT com expiração | Atendido: sessão JWT do NextAuth, com o padrão de 30 dias |
| RNF08 | LGPD | Parcial: senhas com hash, dados isolados por estética, confirmação do e-mail antes de enviar dados por e-mail, e aceite dos termos no cadastro |
| RNF09 | Senhas com bcrypt | Atendido (`bcryptjs`) |
| RNF10 | Interface responsiva | Atendido: todas as telas do cliente e do Admin, testadas a partir de 375 px |
| RNF11 | `telegram_chat_id` usado só para notificações | Atendido. O webhook do bot exige o segredo do Telegram. |

## Regras de negócio

As regras RN01 a RN13 do RFC estão implementadas. Duas foram revisadas:
- **RN01** passou a aceitar o acréscimo por condição do veículo, pedido da EstimaCar;
- **RN13** passou a valer só para e-mail confirmado.

Os detalhes estão em [[Alterações do RFC|Alteracoes-do-RFC]].
