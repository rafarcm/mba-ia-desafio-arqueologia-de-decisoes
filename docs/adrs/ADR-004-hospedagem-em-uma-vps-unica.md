# ADR-004: Hospedagem de produção em uma única VPS

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO)
- **Relações:**
  - superseded by [ADR-011](ADR-011-migracao-da-hospedagem-da-vps-para-a-aws.md)

## Contexto e problema

O MVP precisava estar em produção para três clínicas em três meses ([ADR-001](ADR-001-monolito-laravel-com-blade.md)), com um time de duas pessoas. Faltava definir onde rodar a aplicação, o banco e as tarefas agendadas.

## Opções consideradas

- **Uma VPS contratada pelo CTO, que cuida do servidor e dos backups**: a única opção registrada.
- **Needs Input:** nenhuma fonte registra alternativas avaliadas, por exemplo um provedor de nuvem com serviços gerenciados.

## Decisão

A ata do kickoff registra em "Outros pontos de stack": "Hospedagem: uma VPS contratada pelo Rafael; ele cuida do servidor e dos backups", e "Envio de e-mail: SMTP do provedor da VPS por enquanto".

O `docs/ARQUITETURA.md` (julho de 2019) descreve o resultado: "Produção roda numa única VPS: nginx, PHP-FPM, PostgreSQL e o cron no mesmo servidor, com backup diário do banco feito pelo provedor". O deploy era o `scripts/deploy.sh` (`48fa4b5`), que entrava por SSH, rodava `git pull`, as migrations e o `tenants:migrate`. O cron do usuário de deploy chamava o scheduler (`scripts/crontab`). Em 2020 entrou o worker da fila sob supervisor, na mesma máquina (`scripts/supervisor/horalis-worker.conf`, `e4cf1d5`).

**Needs Input:** o motivo da escolha. A ata só registra a escolha e o responsável. Nenhuma fonte explica por que uma VPS.

## Consequências

### Positivas

- Infraestrutura mínima, sob controle direto do CTO, suficiente para colocar o MVP no ar em 2019-07-01.

### Negativas

- Tudo dividia a mesma máquina. Em 2020, o Postgres "já fica apertado na VPS de tarde" (#arquitetura, 2020-02-12), e o disco chegou a 85% com dumps antigos (#arquitetura, 2020-05-06).
- O SMTP do provedor da VPS ficava lento à tarde e contribuiu para a lentidão do envio síncrono dos lembretes ([ADR-005](ADR-005-envio-sincrono-de-lembretes-por-comando-agendado.md)).
- Operação e backup dependiam de uma pessoa (Rafael), segundo a ata.
- Sem serviços gerenciados, o SQS ficou fora de questão para a fila: "a gente nem tá na aws" ([ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)).

A [ADR-011](ADR-011-migracao-da-hospedagem-da-vps-para-a-aws.md) substituiu esta decisão: a migração para a AWS terminou em junho de 2021, a VPS foi desligada no fim daquele mês, e o script de deploy, o crontab e a configuração de supervisor foram removidos em `cad4e26`.

## Evidências

- **Commits:** `48fa4b5` (script de deploy na VPS), `e4cf1d5` (worker sob supervisor na VPS), `cad4e26` (remove os scripts da VPS).
- **Arquivos:** `scripts/deploy.sh`, `scripts/crontab`, `scripts/supervisor/horalis-worker.conf`.
- **Rastros:** [ata do kickoff técnico de 2019-04-02](../../contexto/atas/2019-04-02-kickoff-tecnico.md), seção 2; [docs/ARQUITETURA.md](../ARQUITETURA.md), seção "Infraestrutura"; [#arquitetura](../../contexto/slack/arquitetura.md), 2020-02-12, 2020-05-06 e 2021-06-07.
