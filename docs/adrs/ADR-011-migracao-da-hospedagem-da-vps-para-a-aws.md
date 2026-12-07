# ADR-011: Migração da hospedagem da VPS para a AWS, com serviços gerenciados

- **Status:** Accepted
- **Data:** 2021-06-07
- **Decisores:** **Needs Input.** O anúncio é do Rafael Lima (CTO), mas nenhuma fonte diz quem decidiu.
- **Relações:**
  - supersedes [ADR-004](ADR-004-hospedagem-em-uma-vps-unica.md)
  - relates to [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)

## Contexto e problema

De 2019 a 2021, a Horalis rodou numa única VPS contratada pelo Rafael, que cuidava do servidor e dos backups ([ADR-004](ADR-004-hospedagem-em-uma-vps-unica.md)). O deploy era um script que entrava por SSH e rodava as migrations (`scripts/deploy.sh`). O cron chamava o scheduler (`scripts/crontab`), e o worker rodava sob supervisor (`scripts/supervisor/horalis-worker.conf`).

Os rastros mostram sinais de limite da VPS: o Postgres "já fica apertado na VPS de tarde" (#arquitetura, 2020-02-12), e o disco chegou a 85% com dumps antigos (#arquitetura, 2020-05-06). Ao recusar o SQS em 2020, Rafael disse: "se um dia a gente for pra lá a gente revê" ([ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)).

**Needs Input:** o problema que motivou a migração. Nenhuma fonte diz por que a empresa saiu da VPS. Os sinais acima são contexto, não o motivo declarado.

## Opções consideradas

- **AWS, com banco, cache e fila em serviços gerenciados**: a opção implementada.
- **Needs Input:** nenhuma fonte registra alternativas, por exemplo uma VPS maior ou outro provedor de nuvem.

## Decisão

A decisão aparece nas fontes só depois de executada, como o `contexto/LEIA-ME.md` avisa que acontece. Em 2021-06-07, Rafael escreveu: "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30" (#arquitetura).

O que o código e os rastros mostram da execução:

- `69b2887` (2021-05-11): configuração para rodar atrás de um balanceador de carga (`TrustProxies` com `'*'`) e logs em `stderr`;
- `cad4e26` (2021-06-08): remove o script de deploy, o crontab e a configuração de supervisor da VPS;
- `d93c79b` (2021-06-15): o scheduler passa a rodar num contêiner próprio (`schedule:work`), em vez do cron do servidor;
- o postmortem de 2022 descreve o resultado: RDS com uma instância, duas instâncias da aplicação atrás de um balanceador, um contêiner de worker, ElastiCache (Redis) para fila e sessões, Sentry, e deploy por pipeline.

## Consequências

### Positivas

- Banco e Redis gerenciados (RDS e ElastiCache). O RDS tem criptografia de disco ativa (e-mail da DPO, 2022-05-03).
- Foi possível pôr uma segunda instância da aplicação atrás do balanceador (#arquitetura, 2021-08-10). Isso expôs o estado local da aplicação e levou às [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md) e [ADR-013](ADR-013-sessoes-do-painel-no-redis.md).
- O deploy saiu do script manual por SSH e passou para uma pipeline (postmortem).

### Negativas

- O limite de conexões do RDS virou preocupação: "o limite de conexões do RDS já é uma preocupação hoje" (ata de 2022-05-20).
- A infraestrutura de produção não está descrita no repositório. Não há código de infraestrutura nem a definição da pipeline. O que se sabe vem do postmortem e do Slack.
- Na migração, a fila continuou no Redis (ElastiCache). **Needs Input:** se o SQS, descartado em 2020 por não estarem na AWS, foi reavaliado.

## Needs Input (resumo)

- Motivo da migração e alternativas avaliadas.
- Data em que a decisão foi tomada e quem decidiu. A data desta ADR é a do registro mais claro (#arquitetura, 2021-06-07). O primeiro sinal no código é `69b2887`, de 2021-05-11.
- Serviço de computação usado para a aplicação e o worker, e como funciona a pipeline de deploy.
- Efeito no custo.

## Evidências

- **Commits:** `69b2887` (configuração para o balanceador de carga), `cad4e26` (remove o script de deploy da VPS), `d93c79b` (scheduler em contêiner próprio).
- **Arquivos:** `app/Http/Middleware/TrustProxies.php`, `scripts/deploy.sh`, `scripts/crontab`, `scripts/supervisor/horalis-worker.conf`, `docker-compose.yml`.
- **Rastros:** [#arquitetura](../../contexto/slack/arquitetura.md), 2020-02-12, 2020-05-06, 2021-06-07 e 2021-08-10; [postmortem de 2022-04-12](../postmortems/2022-04-12-deploy-travado.md), seção "Contexto da infraestrutura"; [ata de 2022-05-20](../../contexto/atas/2022-05-20-reuniao-tenancy.md); [LEIA-ME do contexto](../../contexto/LEIA-ME.md).
