# Alterações do RFC

O que mudou em relação ao RFC aprovado, quem pediu e por quê.

| Data | Mudança | Origem | Por quê |
|---|---|---|---|
| 09/2026 | **Segmentos de veículo editáveis** pela estética, no lugar da lista fixa (hatch, sedan, SUV, pickup e van) | EstimaCar | Cada estética divide os carros do seu jeito. Uma separa picape pequena de grande, outra nem atende picape. |
| 10/2026 | **Acréscimo de até X% por condição do veículo** (RN01 revisada), avisado ao cliente antes de agendar e cobrado no local | EstimaCar | Um carro muito sujo dá mais trabalho. O cliente vê o teto antes, e a diferença nunca entra no PIX. |
| 10/2026 | **Hospedagem na Azure** (App Service e PostgreSQL), com o CD pelo GitHub Actions e o domínio `useastro.app.br` | Playbook | A Vercel ficou vedada. A URL do RFC (`astro.app/<slug>`) virou `useastro.app.br/<slug>`. |
| 11/2026 | **Financeiro em regime de caixa:** a receita conta pelo dia do pagamento | Teste em produção | Um PIX pago hoje para um serviço futuro já é dinheiro no caixa da estética. |
| 11/2026 | **Aba Clientes** no painel do Admin | Orientador | O dono precisa ver quem são os clientes, quem é novo e quem parou de voltar. |
| 11/2026 | **Agendamento pelo Admin**, pelo cliente "coringa", para quem chama no WhatsApp ou no Instagram, sem notificação | Orientador | A maior parte dos clientes ainda chama pelo WhatsApp. O RFC só previa o cliente agendando. |
| 11/2026 | **Confirmação do e-mail** (RN13 revisada: e-mail só para endereço confirmado, Telegram como antes) | Segurança e LGPD | Um e-mail digitado errado mandaria os dados do agendamento para um estranho. |
| 11/2026 | **Sem testes E2E (Cypress)** | Orientador | A cobertura com Vitest (75% e 25%) é a exigência. Os fluxos são demonstrados ao vivo. |
| 11/2026 | **Ambientes:** local e produção, sem staging | Orientador | Para o tamanho do projeto, os dois bastam. |

## Previstas, ainda não feitas

- **Autocadastro de estética** (decisão do orientador): a estética se cadastra sozinha, com o slug sugerido a partir do nome e uma lista de slugs proibidos. Isso tira o item "provisionamento manual" do fora do escopo.
- **Login com Google:** opcional, se sobrar tempo.
