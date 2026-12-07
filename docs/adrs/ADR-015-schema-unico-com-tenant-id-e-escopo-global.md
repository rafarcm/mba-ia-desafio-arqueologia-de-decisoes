# ADR-015: Schema único com coluna `tenant_id` e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **Decisores:** Rafael Lima, Marcos Teixeira, Juliana Prado, Thiago Fonseca, Beatriz Nogueira
- **Relações:**
  - supersedes [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)
  - depends on [ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas-por-campo.md)

## Contexto e problema

No deploy de 2022-04-12, o `tenants:migrate` levou cerca de 5h30 para passar pelos 380 schemas. Enquanto isso, as clínicas não migradas tiveram erro 500 no painel, na API e nos lembretes (postmortem). Uma das ações do postmortem foi "Avaliar o modelo de multi-tenancy". A reunião de 2022-05-20 cumpriu essa ação. Rafael abriu com os dois problemas que qualquer opção precisava resolver:

1. o tempo de migration cresce com o número de clínicas: eram 380, e a previsão comercial era passar de 600 até o fim de 2023;
2. durante o deploy existe um estado misto, com parte das clínicas no schema novo e parte no antigo.

## Opções consideradas

1. **Manter um schema por clínica, rodando as migrations em paralelo.** O protótipo da Juliana, com 8 processos, levaria de 5h30 para cerca de 50 minutos.
2. **Um banco por clínica.**
3. **Schema único com Row Level Security (RLS) do PostgreSQL.**
4. **Schema único com coluna `tenant_id` e escopo global na aplicação.**

## Decisão

Opção 4, proposta por Rafael e Marcos. Com ela, "a migration passa a rodar uma vez só, independentemente do número de clínicas, e o deploy deixa de ter estado misto" (ata).

- **Opção 1, descartada:** "Só reduz o tempo; não muda a natureza do problema". O tempo continua crescendo, o estado misto continua existindo, e o paralelismo é limitado pela carga que o banco aguenta. Criar índices em paralelo pode derrubar o desempenho para todos (Thiago).
- **Opção 2, descartada:** piora a migração, com 380 bancos e uma conexão para cada, e complica custo e conexões, num momento em que "o limite de conexões do RDS já é uma preocupação".
- **Opção 3, descartada:** conflita com o pool de conexões. Uma requisição poderia herdar a variável de sessão da anterior e ver dados de outra clínica. Além disso, "ninguém do time domina RLS". Rafael registrou que a ideia "pode ser revisitada se o time ganhar experiência".

Implementação, conforme os responsáveis da ata:

- trait `BelongsToTenant`, `TenantScope` e `TenantContext` (`396964c`);
- middleware `IdentificarTenant` (`e75b0d0`);
- tabelas da clínica no schema `public` com `tenant_id` (`08fab1a`);
- comando de cópia dos schemas para o schema único, com conferência de contagem (`f60eb60`);
- testes de isolamento entre clínicas (`f61f605`);
- remoção do schema por clínica e do `tenants:migrate` (`827b1b7`).

A migração em produção foi feita numa janela de sábado. Em 2022-06-27, Thiago anunciou "contagens batendo em todas as tabelas". Na API, a clínica passou a vir do dono do token (`9356b12`), e os comandos de migração foram removidos depois de executados (`d7a7363`).

A decisão tinha uma condição: a unificação só começaria depois que a criptografia por campo estivesse em produção e os dados existentes convertidos ([ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas-por-campo.md)).

## Divergência entre fontes sobre o motivo

- **Ata de 2022-05-20:** o motivo é o deploy, ou seja, o tempo de migration e o estado misto. A ata cita a economia no RDS como "efeito colateral bem-vindo" e diz em negrito: "**Não foi motivo da escolha**". Rafael "pediu para não vender a mudança internamente como economia, porque o motivo é o deploy".
- **#geral, 2023-10-17:** ao montar uma apresentação para o conselho, Helena escreveu: "a unificação do banco foi pra economizar no RDS". Thiago respondeu: "sim, a conta caiu bastante depois disso".

**Fonte adotada: a ata.** Ela foi escrita no dia da decisão (por Marcos Teixeira), por quem decidiu, cumpre uma ação formal do postmortem e trata o custo de forma explícita, descartando-o como motivo. A mensagem de 2023 é uma lembrança de 17 meses depois, de quem não estava na reunião (Helena), num contexto de montar um slide. A resposta do Thiago confirma que o custo caiu, o que é uma consequência, e não contradiz a ata, onde ele mesmo previu a economia como efeito colateral. Por isso a queda de custo aparece abaixo como consequência, e não como motivo.

## Consequências

### Positivas

- A migration roda uma vez, com `php artisan migrate`, independentemente do número de clínicas, e o deploy não tem mais estado misto. Em 2025 eram 900 clínicas ativas (#geral, 2025-02-03).
- Menos conexões e metadados no banco. O custo de infraestrutura caiu depois da mudança (#geral, 2023-10-17). Foi um efeito, não o motivo.

### Negativas

- Uma consulta que fuja do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica. A ata definiu como mitigação os testes de isolamento e a revisão obrigatória de qualquer uso desses recursos.
- A separação física deixou de existir, o que aumentou o peso dos dados sensíveis em texto claro. Daí a condição da [ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas-por-campo.md).
- A reescrita do `lembretes:enfileirar` na unificação passou a comparar horários com o `now()` do Postgres, em UTC. Os lembretes saíram 3 horas adiantados até a correção de 2022-11-08 (`81c9949`; #geral, 2022-11-08).

## Needs Input

- Se a revisão obrigatória de `withoutGlobalScopes` e `DB::table` é feita de algum jeito verificável, como um checklist de PR ou uma regra de lint. Nenhuma fonte diz.

## Evidências

- **Commits:** `396964c` (escopo global de tenant nos models), `e75b0d0` (middleware `IdentificarTenant`), `08fab1a` (tabelas da clínica no schema `public` com `tenant_id`), `f60eb60` (comando de cópia dos schemas), `f61f605` (testes de isolamento), `827b1b7` (remove o schema por clínica), `9356b12` (tenant pelo dono do token), `81c9949` (correção do fuso dos lembretes).
- **Arquivos:** `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`, `app/Console/Commands/UnificarSchemas.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
- **Rastros:** [ata de 2022-05-20](../../contexto/atas/2022-05-20-reuniao-tenancy.md); [postmortem de 2022-04-12](../postmortems/2022-04-12-deploy-travado.md); [#arquitetura](../../contexto/slack/arquitetura.md), 2022-05-20 e 2022-06-27; [#geral](../../contexto/slack/geral.md), 2022-11-08, 2023-10-17 e 2025-02-03.
