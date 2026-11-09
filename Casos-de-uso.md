# Casos de uso

Os 16 casos de uso do RFC estão implementados. Esta página descreve os fluxos completos de negócio, como funcionam hoje em produção.

![Diagrama de casos de uso do Astro](imagens/casos-de-uso.png)

## Fluxo 1: o cliente agenda e paga (UC01 a UC04, UC07)

1. O cliente abre o endereço da estética (`useastro.app.br/<slug>`). Sem login, vai para a tela de entrar (RN02).
2. Cria a conta (nome, e-mail, telefone e senha) e recebe o e-mail "Confirme seu e-mail".
3. Na vitrine, toca num serviço. Sem carro cadastrado, o cadastro do veículo abre num pop-up (RN04), e depois de salvar ele segue direto para o agendamento.
4. Escolhe o dia e um dos horários livres (RN06: a capacidade da estética nunca é ultrapassada).
5. Escolhe PIX ou no local. O horário fica reservado na hora (RN05).
6. No PIX, copia o código. O agendamento fica "PIX pendente" até o Admin confirmar.
7. Recebe a confirmação por e-mail (se o e-mail estiver confirmado) e pelo Telegram (se vinculado). Depois, os lembretes de 24 h e 2 h.

## Fluxo 2: o Admin confirma e acompanha (UC10, UC11, UC16)

1. No Dashboard, o dono vê o faturamento, a agenda de hoje e o bloco "Esperando você", com os PIX a confirmar.
2. Depois de conferir no app do banco, clica em "Confirmar PIX". O agendamento vira "Confirmado".
3. Para o pagamento no local, "Recebi no local" confirma, com o acréscimo por condição do carro, se houver.
4. No Financeiro, a receita conta pelo dia em que o dinheiro entrou, por serviço, forma de pagamento e origem, e pode ser exportada em CSV.

## Fluxo 3: o cliente cancela (UC06)

1. No histórico, o cliente vê os agendamentos por situação (próximos, concluídos e cancelados).
2. "Cancelar" só aparece fora da janela configurada pela estética (RN11). Dentro dela, a tela orienta a falar com a estética.
3. O cancelamento libera o horário e avisa por e-mail e Telegram. O Admin cancela sem restrição de janela.

## Fluxo 4: o Admin agenda quem chamou no WhatsApp

Pedido do orientador: o cliente chama no WhatsApp ou no Instagram, e o Admin agenda por ele, sem criar conta.

1. Em Agendamentos, "Novo agendamento" abre o formulário: serviço, tipo de veículo (o preço aparece na hora), o carro (só o modelo é obrigatório), o nome e o telefone de quem chamou, o dia e um horário livre.
2. O agendamento é feito pelo cliente interno "coringa" da estética, pago no local, e aparece na agenda com o selo "Agendado pelo Admin".
3. Nenhuma notificação sai, porque o coringa não tem e-mail real.
4. Na aba Clientes, esses contatos aparecem agrupados por telefone. No Financeiro, entram na "Origem: Agendado pelo Admin".

## Fluxo 5: a estética se cadastra

Pedido do orientador: no RFC, o desenvolvedor cadastrava cada estética à mão.

1. O dono abre `useastro.app.br/start`, pelo botão "Assinar o Astro" da página inicial.
2. Preenche o nome da estética, e o endereço do site aparece sugerido. Pode trocar, e a tela avisa na hora se já é de outra estética.
3. Preenche o nome, o WhatsApp, o e-mail e a senha, e aceita os termos.
4. O sistema cria a estética, o Admin e os quatro tipos de veículo iniciais de uma vez, entra sozinho e abre o painel.
5. No Dashboard, o aviso "Configure sua grade de horários" fica até ele cadastrar os horários. Sem grade, o cliente não vê horário livre.

## Outros fluxos

- **Esqueci minha senha (RFC 6.2):** o link por e-mail vale 1 hora e funciona uma vez só, e usá-lo também confirma o e-mail.
- **Vincular Telegram (UC15):** o Perfil gera o link `t.me/useastro_bot?start=<token>`, e o bot vincula a conta e responde.
- **Clientes:** a lista com a busca por nome, telefone, e-mail ou placa, os filtros "Novos", "Sem voltar" e "Nunca agendaram", e o detalhe com o histórico e os carros.
