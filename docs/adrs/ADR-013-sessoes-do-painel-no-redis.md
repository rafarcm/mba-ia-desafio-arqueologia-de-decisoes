# ADR-013: Sessões do painel no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima, com Thiago Fonseca na execução
- **Relações:**
  - depends on [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)

## Contexto e problema

A sessão do painel era a padrão do Laravel, em arquivo no disco do servidor (`storage/framework/sessions`), como descreve o `docs/ARQUITETURA.md`. Quando a segunda instância entrou no balanceador (2021-08-09), usuários começaram a ser "deslogados do nada": ao trocar de instância, a sessão se perdia (Juliana e Thiago, #arquitetura, 2021-08-10). Era o mesmo problema de estado local dos anexos ([ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md)).

## Opções consideradas

- **Sessão no Redis, que já existia** desde a fila de lembretes ([ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)) e já estava no ElastiCache: a opção escolhida.
- **Needs Input:** nenhuma fonte registra outras alternativas, por exemplo sessão no banco ou afinidade de sessão no balanceador.

## Decisão

Rafael, em 2021-08-10: "e no mesmo movimento a sessão vai pro Redis, que a gente já tem no ElastiCache" e "sessão é só SESSION_DRIVER=redis, usa a conexão que já existe".

O commit `4e96d46` (2021-08-17) muda o driver de sessão para `redis`. O mesmo commit muda o driver de cache de `file` para `redis`, o que não foi discutido no Slack. **Needs Input:** se a troca do cache foi intencional e por quê.

## Consequências

### Positivas

- O painel não depende mais da instância que atende a requisição. As duas instâncias voltaram ao balanceador em 2021-08-18.
- Nenhum serviço novo: o Redis já era operado para a fila.

### Negativas

- O Redis passa a guardar fila, cache e sessões ao mesmo tempo. O README do HEAD anterior a este trabalho descreve o serviço `redis` como "filas, cache e sessão" (`dafd64b`). As fontes não registram nenhuma consequência operacional disso. A análise do risco de concentrar tudo no Redis está no [HLD](../HLD.md), risco R6.

## Evidências

- **Commits:** `4e96d46` (sessões no Redis), `dafd64b` (README descrevendo o Redis como fila, cache e sessão).
- **Arquivos:** `config/session.php`, `config/cache.php`, `.env.example`, `storage/framework/sessions` (diretório da sessão em arquivo).
- **Rastros:** [#arquitetura](../../contexto/slack/arquitetura.md), 2021-08-10 e 2021-08-18; [docs/ARQUITETURA.md](../ARQUITETURA.md), seção "Autenticação".
