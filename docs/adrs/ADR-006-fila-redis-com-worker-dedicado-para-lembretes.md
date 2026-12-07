# ADR-006: Fila no Redis com worker dedicado para o envio dos lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Decisores:** Rafael Lima, Marcos Teixeira, Juliana Prado
- **Relações:**
  - supersedes [ADR-005](ADR-005-envio-sincrono-de-lembretes-por-comando-agendado.md)

## Contexto e problema

Com o envio síncrono ([ADR-005](ADR-005-envio-sincrono-de-lembretes-por-comando-agendado.md)), o comando de lembretes levou 14 minutos numa tarde de fevereiro de 2020. Execuções se sobrepuseram e pacientes receberam o mesmo lembrete duas ou três vezes (#arquitetura, 2020-02-11). Ficou combinado "tirar o envio de dentro do comando, e o withoutOverlapping entra junto". Restava escolher o mecanismo.

## Opções consideradas

1. **Só `withoutOverlapping` no schedule**: resolve a duplicação, mas "a execução seguinte só pula e os lembretes atrasam. resolve a duplicação, não o tempo" (Juliana).
2. **Fila com driver `database`**: a mais fácil, "não precisa subir nada novo, só a tabela jobs" (Marcos).
3. **Fila no Amazon SQS**.
4. **Fila no Redis, com o worker num contêiner separado.**

## Decisão

Opção 4, fechada por Rafael em 2020-02-12: "redis + worker dedicado". A opção 1 entrou como complemento, não como solução.

- A opção 2 foi descartada porque "o worker fica fazendo polling e lock na tabela jobs o tempo todo, isso pesaria no Postgres, que já fica apertado na VPS de tarde", e porque havia "a dúvida de em qual schema essa tabela ficaria" ([ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)).
- A opção 3 foi descartada porque o time não estava na AWS: "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê".

O desenho combinado no Slack, como está no código:

- o comando vira `lembretes:enfileirar`, que só seleciona os lembretes devidos e despacha um job `EnviarLembreteAgendamento` por lembrete (`d79772d`);
- os jobs vão para a fila `notificacoes`, separada da `default` "pq vai ter outras coisas lá" (`2fb26b9`);
- uma trava no cache por agendamento impede despachar o mesmo lembrete duas vezes (`8142e75`);
- o worker roda num contêiner próprio e, na VPS, sob supervisor (`e4cf1d5`).

## Consequências

### Positivas

- O `lembretes:enfileirar` passou a rodar em 3 segundos, e as reclamações de duplicidade pararam (#arquitetura, 2020-02-17 e 2020-02-18).
- Jobs que falham vão para a tabela `failed_jobs` (`6252025`) e podem ser reprocessados. Isso permitiu reenviar os lembretes no incidente de 2022-04-12 (postmortem, "O que funcionou").
- O Redis passou a existir na infraestrutura e foi reaproveitado depois para sessões e cache ([ADR-013](ADR-013-sessoes-do-painel-no-redis.md)).
- O envio pôde trocar de canal sem mexer no agendamento do comando ([ADR-007](ADR-007-interface-canal-lembrete-para-canais-de-envio.md)).

### Negativas

- Mais dois componentes para operar: o Redis e o worker.
- Os tempos de job, worker e conexão precisam ser coerentes entre si. Em 2024-03-11, com o Twilio instável, o job tinha timeout de 120 s e 5 tentativas, e o worker o default de 60 s. O worker matava o job, ele voltava à fila e às vezes o SMS já tinha saído. O ajuste veio em `83763e2` (#arquitetura, 2024-03-12).
- Num deploy com migration, o worker continua processando e acumula falhas. No incidente de 2022 ele precisou ser pausado à mão (postmortem).

## Evidências

- **Commits:** `e4cf1d5` (Redis e worker no docker-compose), `2fb26b9` (job de envio do lembrete), `d79772d` (`lembretes:enviar` vira `lembretes:enfileirar`), `6252025` (tabela de failed jobs), `8142e75` (evita lembrete duplicado na fila), `83763e2` (ajuste de timeout, tries e backoff).
- **Arquivos:** `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php`, `config/queue.php`, `scripts/supervisor/horalis-worker.conf`, `docker-compose.yml`.
- **Rastros:** [#arquitetura](../../contexto/slack/arquitetura.md), 2020-02-11 a 2020-02-18 e 2024-03-12; [postmortem de 2022-04-12](../postmortems/2022-04-12-deploy-travado.md).
