# ADR-003: Isolamento dos dados de cada clínica em um schema PostgreSQL próprio

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO), Juliana Prado, Helena Duarte, por orientação do advogado da empresa
- **Relações:**
  - superseded by [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)
  - depends on [ADR-002](ADR-002-postgresql-como-banco-de-dados.md)

## Contexto e problema

O sistema guarda dados de saúde de pacientes, que a LGPD trata como dados sensíveis. O advogado da empresa recomendou que os dados de cada clínica ficassem isolados "da forma mais forte que for viável, para que um erro de programação não exponha pacientes de uma clínica para outra" (ata do kickoff, seção 3).

## Opções consideradas

1. **Um schema por clínica** no mesmo banco (`clinica_<slug>`), com as mesmas tabelas em cada um.
2. **Banco único com uma coluna `clinica_id`** em cada tabela, filtrando por ela nas consultas.

## Decisão

Opção 1. A opção 2 foi descartada "pelo risco de vazamento de dados entre clínicas: basta uma consulta sem o filtro para mostrar dados de outra clínica. Com schemas separados, uma consulta esquecida não enxerga outra clínica" (ata do kickoff).

Na implementação:

- o schema `public` guarda só a tabela `tenants` e a `users`;
- o middleware `DefinirSchemaTenant` troca o `search_path` para `clinica_<slug>, public` a cada requisição (`7a4da6a`);
- as migrations das tabelas da clínica ficam em `database/migrations/tenant` e rodam schema por schema com `php artisan tenants:migrate` (`797ec44`);
- `tenants:criar` cria o registro, o schema e o usuário admin de uma clínica nova (`47031f4`).

## Consequências

### Positivas

- Uma consulta sem filtro não alcança dados de outra clínica: o isolamento vinha da estrutura do banco, não da disciplina de quem escreve as consultas.
- Era o argumento de LGPD que a empresa precisava. O `docs/ARQUITETURA.md` o repete como motivo do desenho.

### Negativas

- No próprio kickoff, Rafael notou que seria preciso rodar as migrations em todos os schemas. O tempo de deploy passou a crescer com o número de clínicas, e por anos o comando recebeu remendos: barra de progresso (`6d40f5d`), seguir quando um schema falha (`827eee1`), tempo por schema no log (`d2bbdab`).
- Em 2022-04-12, uma migration que criava coluna e índice em `agendamentos` levou cerca de 5h30 para passar pelos 380 schemas. Durante esse tempo, as clínicas ainda não migradas tiveram erro 500 no painel, na API e nos lembretes (postmortem).
- Cada recurso novo precisava escolher um schema. Por exemplo, a tabela de tokens da API foi para o schema da clínica, e o app passou a mandar o slug da clínica no login e no header `X-Clinica` (#arquitetura, 2021-02-18).
- O número de schemas pesava em conexões e metadados no RDS (ata de 2022-05-20).

Esses problemas levaram à [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md), que substituiu esta decisão. O código do schema por clínica foi removido em `827b1b7` (2022-06-28).

## Evidências

- **Commits:** `3b304c1` (wip tenancy), `7a4da6a` (schema por clínica e `search_path` no middleware), `797ec44` (`tenants:migrate`), `47031f4` (`tenants:criar`), `d2bbdab` (tempo por schema no log), `827b1b7` (remoção do schema por clínica).
- **Arquivos:** `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Tenancy/GerenciadorSchemas.php`, `app/Console/Commands/TenantsMigrate.php`, `app/Console/Commands/CriarTenant.php`, `database/migrations/2019_05_06_140000_create_tenants_table.php`, `database/migrations/tenant` (pasta removida em `08fab1a`).
- **Rastros:** [ata do kickoff técnico de 2019-04-02](../../contexto/atas/2019-04-02-kickoff-tecnico.md), seção 3; [docs/ARQUITETURA.md](../ARQUITETURA.md), seção "Banco de dados e clínicas"; [#arquitetura](../../contexto/slack/arquitetura.md), 2019-05-14 e 2021-02-18; [postmortem de 2022-04-12](../postmortems/2022-04-12-deploy-travado.md).
