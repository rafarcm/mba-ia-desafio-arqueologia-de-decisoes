# ADR-002: PostgreSQL como banco de dados

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO)
- **Relações:** nenhuma

## Contexto e problema

O MVP precisava de um banco relacional para agenda, pacientes e agendamentos ([ADR-001](ADR-001-monolito-laravel-com-blade.md)). A escolha não aparece como item discutido no kickoff. Na ata, ela está em "Outros pontos de stack": "Banco: Postgres (o Rafael já deixou configurado)". Ou seja, quando a reunião aconteceu a escolha já estava feita.

## Opções consideradas

- **PostgreSQL**: a única opção registrada.
- **Needs Input:** nenhuma fonte registra outra alternativa avaliada.

## Decisão

PostgreSQL. O commit inicial (`c5c258b`, 2019-04-01) já traz `DB_CONNECTION=pgsql` no `.env.example` e um serviço `postgres:11` no `docker-compose.yml`. O kickoff de 2019-04-02 registra a escolha como parte da stack.

**Needs Input:** o motivo da escolha. A ata diz apenas que o Rafael "já deixou configurado". Nenhum rastro explica por que PostgreSQL, nem se outro banco foi considerado.

## Consequências

### Positivas

- O isolamento por schema decidido no mesmo dia ([ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)) usa recursos do PostgreSQL: um schema por clínica e a troca do `search_path` por requisição.
- O banco foi levado para um serviço gerenciado (RDS) na migração para a AWS ([ADR-011](ADR-011-migracao-da-hospedagem-da-vps-para-a-aws.md)), com criptografia de disco ativa (e-mail da DPO de 2022-05-03).
- O código usa recursos específicos do PostgreSQL, como a busca por nome com `ilike` em `app/Http/Controllers/PacienteController.php`.

### Negativas

- O uso de recursos específicos (schemas, `ilike`) prende a aplicação ao PostgreSQL.
- As versões do banco precisam ser acompanhadas: o ambiente de desenvolvimento passou por 11 → 13 → 15 → 16 (`ea99585`, `3962b4f`, `c83bd4a`).

## Needs Input

- Por que PostgreSQL, e quais alternativas foram consideradas.
- Se a escolha considerou desde o início o isolamento por schema, que só é decidido na mesma reunião.

## Evidências

- **Commits:** `c5c258b` (projeto inicial com `pgsql`), `ea99585` (Postgres 13), `3962b4f` (Postgres 15), `c83bd4a` (Postgres 16).
- **Arquivos:** `.env.example`, `docker-compose.yml`, `config/database.php`.
- **Rastros:** [ata do kickoff técnico de 2019-04-02](../../contexto/atas/2019-04-02-kickoff-tecnico.md), seção 2 ("Outros pontos de stack"); [docs/ARQUITETURA.md](../ARQUITETURA.md), seção "Banco de dados e clínicas".
