# ADR-005: Envio síncrono dos lembretes por um comando agendado

- **Status:** Superseded
- **Data:** 2019-06-03
- **Decisores:** Juliana Prado, Rafael Lima
- **Relações:**
  - superseded by [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)

## Contexto e problema

O escopo do MVP incluía um lembrete do atendimento para o paciente por e-mail. No kickoff (2019-04-02), a stack previa "Lembretes: comando agendado no cron (detalhes com a Juliana)" e "Envio de e-mail: SMTP do provedor da VPS por enquanto". Faltava definir como o envio seria executado.

## Opções consideradas

- **Comando agendado que envia cada e-mail de forma síncrona**: a opção implementada.
- **Needs Input:** nenhuma fonte registra outra alternativa discutida. O "por enquanto síncrono mesmo" do Rafael sugere que um envio assíncrono foi lembrado, mas não há registro de que tenha sido avaliado.

## Decisão

Em 2019-06-03, Juliana anunciou: "comando `lembretes:enviar` no cron a cada 10 min, pega quem tem atendimento nas próximas 24h e manda". Rafael respondeu: "por enquanto síncrono mesmo, são 3 clínicas" (#arquitetura).

O commit `2187466` (2019-06-04) implementa o comando. Ele percorre todas as clínicas, busca os agendamentos das próximas 24 horas sem `lembrete_enviado_em`, envia o e-mail na hora pelo SMTP e grava a data do envio. O cron da VPS chama `schedule:run` a cada minuto (`scripts/crontab`, `48fa4b5`).

## Consequências

### Positivas

- Era a solução mais simples possível, sem nenhuma infraestrutura além da aplicação e do SMTP. Atendia as três clínicas do MVP.

### Negativas

- O tempo de execução crescia com o volume. Em fevereiro de 2020, uma execução levou 14 minutos. Como o cron chama a cada 10, a execução seguinte começava antes da anterior acabar, as duas pegavam os mesmos agendamentos e pacientes recebiam o lembrete duas ou três vezes (#arquitetura, 2020-02-11).
- O envio dependia da lentidão do SMTP da VPS: "uma conexão smtp por e-mail, e o smtp da VPS fica lento de tarde".
- `withoutOverlapping` foi considerado como paliativo e rejeitado como solução única: "resolve a duplicação, não o tempo".

Esses problemas levaram à [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md), que tirou o envio de dentro do comando (`d79772d`, 2020-02-17).

## Evidências

- **Commits:** `2187466` (lembrete de consulta por e-mail), `4115d91` (não lembrar agendamento cancelado), `136dc02` (testes do comando), `48fa4b5` (crontab da VPS), `d79772d` (o comando é substituído pelo `lembretes:enfileirar`).
- **Arquivos:** `app/Console/Commands/EnviarLembretes.php`, `app/Mail/LembreteConsulta.php`, `app/Console/Kernel.php`, `scripts/crontab`, `database/migrations/2019_06_04_151000_add_lembrete_enviado_em_to_agendamentos_table.php`.
- **Rastros:** [ata do kickoff técnico de 2019-04-02](../../contexto/atas/2019-04-02-kickoff-tecnico.md), seção 2; [#arquitetura](../../contexto/slack/arquitetura.md), 2019-06-03 e 2020-02-11; [docs/ARQUITETURA.md](../ARQUITETURA.md), seção "Lembretes".
