# Qualidade

## Testes

Vitest, com dois projetos:
- **`back`:** regras, rotas da API e banco, em ambiente Node. As rotas rodam de verdade contra um PostgreSQL com as migrations aplicadas, com o RLS valendo.
- **`front`:** componentes de tela, com Testing Library e jsdom.

| | Linhas cobertas | Meta do Playbook |
|---|---|---|
| Back (`src/back`, `src/compartilhado`, `src/app/api`, `src/proxy.ts`) | 98% | 75% |
| Front (`src/front`) | 34% | 25% |

As metas ficam travadas em `vitest.config.mts` (`coverage.thresholds`): abaixo delas, o CI falha. Ficam fora da medição as páginas de servidor assíncronas (`page.tsx` e `layout.tsx`), que a Testing Library não renderiza.

Alguns testes que valem citar:
- **isolamento entre estéticas** (`tests/back/rls-isolamento.test.ts`): sem `app.tenant_id`, nenhuma linha; uma estética não lê, não cria, não altera e não apaga dados de outra;
- **agendamentos simultâneos** (`tests/back/agendamento-concorrente.test.ts`): duas confirmações para o último horário, e só uma passa;
- **notificação fora da transação**: um envio lento ou que falha não desfaz o agendamento.

## TDD

Desde novembro de 2026, toda funcionalidade e correção entra com o **commit do teste antes do commit do código**. A descrição do PR traz a seção "Evidência de TDD", com a saída do teste falhando e os dois commits. Exemplos: #94, #96, #98, #100, #101, #103 e #104.

## Análise estática e CI

- **ESLint** e **TypeScript** (`tsc --noEmit`) em todo PR.
- **SonarQube Cloud** (`anndrelzz_Astro`), com o Quality Gate em todo PR e a cobertura medida no mesmo recorte do Vitest.
- **Dependabot**, com alertas e correções de segurança.

## Revisão por pares

Os PRs são revisados por colegas da turma, e as sugestões aplicadas ficam registradas no próprio PR. Por exemplo:
- **#44:** a trava do horário e o `lock_timeout`;
- **#93:** a meta de cobertura do proxy e o teste da fronteira do cancelamento;
- **#103:** o `onDelete: Cascade` nos links por e-mail.
