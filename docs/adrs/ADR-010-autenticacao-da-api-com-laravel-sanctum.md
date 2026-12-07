# ADR-010: Autenticação da API com tokens opacos do Laravel Sanctum

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira, Juliana Prado
- **Relações:**
  - depends on [ADR-009](ADR-009-api-rest-versionada-na-url-no-monolito.md)

## Contexto e problema

A API do app do paciente ([ADR-009](ADR-009-api-rest-versionada-na-url-no-monolito.md)) precisava autenticar pacientes, que até então não tinham login. O painel usa sessão, e um app móvel precisa de token. Um requisito apareceu na discussão: poder derrubar o acesso de um dispositivo. "paciente perde o celular, clínica bloqueia o paciente, como derruba o token?" (Juliana, #arquitetura, 2021-02-17).

## Opções consideradas

1. **JWT com o pacote jwt-auth (do mantenedor tymon)**, que Beatriz usava no emprego anterior. Para revogar: blacklist no cache, ou token curto com refresh.
2. **Laravel Sanctum**, com token opaco guardado no banco.

## Decisão

Opção 2: "fechado: REST, /api/v1, Sanctum com um token por dispositivo" (Rafael).

- A opção 1 foi descartada porque "jwt stateless é chato de revogar" (Juliana), e as saídas propostas (blacklist ou refresh) seriam "reinventa[r] sessão em cima de jwt" (Rafael).
- A favor do Sanctum: "token opaco guardado no banco, revogar é apagar a linha" (Rafael), e "é oficial do laravel, menos uma dependência de terceiro" (Beatriz).

O commit `4381c6b` instala o Sanctum. O `e75f608` cria o login do paciente: `AuthController` valida e-mail, senha e clínica e devolve um token com o nome do dispositivo.

## Consequências

### Positivas

- Para revogar um acesso, basta apagar o registro do token na tabela `personal_access_tokens`.
- Nenhuma biblioteca de terceiros para autenticação: o Sanctum é parte do ecossistema oficial do Laravel.

### Negativas

- Cada requisição autenticada consulta o banco para validar o token.
- Com o schema por clínica ([ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)), a tabela de tokens ficava no schema da clínica. O app precisava mandar o slug da clínica no login e no header `X-Clinica`, e o middleware ajustava o `search_path` antes do Sanctum (#arquitetura, 2021-02-18). Depois da unificação ([ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)), a clínica passou a vir do dono do token (`9356b12`).
- No HEAD, `config/sanctum.php` não define expiração (`expiration => null`). Os tokens valem até serem apagados.

## Needs Input

- Se existe algum processo de revogação em uso, como apagar tokens quando a clínica bloqueia um paciente. A API não tem rota de logout, e nenhuma fonte descreve como a revogação é feita na prática.

## Evidências

- **Commits:** `4381c6b` (instala o Sanctum), `e75f608` (login do paciente por token), `9356b12` (clínica identificada pelo dono do token), `40d1dc9` (coluna `expires_at` nos tokens, no upgrade para Laravel 10).
- **Arquivos:** `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `app/Models/Paciente.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`.
- **Rastros:** [#arquitetura](../../contexto/slack/arquitetura.md), 2021-02-17 e 2021-02-18.
