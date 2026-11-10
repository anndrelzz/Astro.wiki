# Astro

**Agendamento online para estéticas automotivas.** Cada estética tem o próprio endereço, com a sua marca. O cliente agenda sozinho pelo celular, paga por PIX ou no local, e recebe a confirmação e os lembretes por e-mail e Telegram. O dono acompanha tudo num painel: a agenda, os clientes, o catálogo e o financeiro.

- **No ar:** https://useastro.app.br (estética de demonstração: https://useastro.app.br/demo)
- **Código:** este repositório (Next.js, PostgreSQL e Azure)
- **Parceiro real:** EstimaCar, estética automotiva que validou as regras de preço por tipo de veículo e de acréscimo por condição do carro
- **Projeto:** Trabalho de Conclusão de Curso (Engenharia de Software, Católica SC, 2026), por André Estevão

## O problema

O agendamento nas estéticas automotivas ainda acontece pelo WhatsApp, por telefone ou num caderno. Isso gera conflito de horário, cliente que desiste porque ninguém respondeu, e nenhum controle do que entrou no caixa.

## O que o Astro faz

| Para o cliente | Para o dono da estética |
|---|---|
| Vê os serviços com o preço do carro dele | Agenda da semana, com os horários livres e ocupados |
| Agenda em poucos toques, só em horários livres | Agenda quem chamou no WhatsApp, sem a pessoa ter conta |
| Paga por PIX copia e cola ou no local | Confirma o PIX recebido com um clique |
| Recebe a confirmação e os lembretes de 24 h e 2 h | Vê os clientes, quem é novo e quem está sem voltar |
| Cancela pelo site, dentro do prazo da estética | Catálogo com preço por tipo de veículo |
| Recupera a senha pelo e-mail | Financeiro pelo dia do pagamento, com exportação para planilha |

## Mapa desta Wiki

1. [[Requisitos]]: os requisitos do RFC e o status de cada um
2. [[Casos de uso|Casos-de-uso]]: os fluxos principais, passo a passo
3. [[Arquitetura]]: os diagramas C4 e as decisões técnicas
4. [[Rodar localmente|Rodar-localmente]]: com Docker (um comando) ou manual, do clone ao `npm run dev`
5. [[Deploy e infraestrutura|Deploy-e-infraestrutura]]: Azure, CD, migrations e domínio
6. [[Qualidade]]: testes, TDD, cobertura, análise estática e revisão por pares
7. [[Observabilidade]]: rastros, logs de erro e alerta no Grafana Cloud
8. [[Desempenho e segurança|Desempenho-e-seguranca]]: teste de carga, Lighthouse e auditoria OWASP
9. [[Alterações do RFC|Alteracoes-do-RFC]]: o que mudou em relação ao RFC aprovado, e por quê
