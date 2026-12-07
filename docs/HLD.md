# HLD: Horalis (estado atual)

Este documento é o retrato de alto nível da Horalis como ela está no HEAD do repositório (último commit de código: `989d7cc`, 2025-11-18), conferido no código. Quando uma escolha descrita aqui tem ADR vigente, ela vem linkada. O histórico de como se chegou aqui está no [índice das ADRs](adrs/README.md), e os diagramas estão em [docs/c4/](c4/).

> **Atenção:** o `docs/ARQUITETURA.md` descreve o sistema de 2019 e está desatualizado em quase tudo: schema por clínica, anexos em disco local, sessão em arquivo, lembrete síncrono por e-mail, Laravel 5.8, VPS. Para o estado atual, vale este documento.

**Fontes e limites.** O código, a configuração e o `docker-compose.yml` descrevem a aplicação e o ambiente de desenvolvimento. A topologia de produção (AWS) **não está versionada** no repositório: não há código de infraestrutura nem pipeline. O que este documento diz sobre produção vem dos rastros (#arquitetura de 2021 e postmortem de 2022) e vem marcado como tal.

## 1. Objetivo técnico

A Horalis é um SaaS multi-clínica de agendamento. Tecnicamente, o sistema precisa:

- oferecer à equipe de cada clínica (admin, recepção, profissional) um **painel web** para agenda, agendamentos, pacientes, anexos de exames, profissionais e lista de espera;
- oferecer ao **app do paciente** uma **API HTTP versionada** para consultar horários livres, marcar, reagendar, listar e cancelar agendamentos;
- enviar **lembretes automáticos** de consulta, com até 24 horas de antecedência, por WhatsApp e, como alternativa, por SMS, para reduzir faltas;
- manter os **dados de cada clínica isolados** das demais e proteger os dados sensíveis (CPF e notas clínicas), em conformidade com a LGPD;
- permitir deploy e migração de banco com um tempo que não cresça com o número de clínicas (900 clínicas ativas em 2025-02, segundo o #geral).

## 2. Arquitetura geral

É um **monólito Laravel 10 / PHP 8.2** ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md)). A mesma base de código roda em três processos: o servidor web (PHP-FPM), o worker de filas e o scheduler. Os dados ficam no **PostgreSQL** ([ADR-002](adrs/ADR-002-postgresql-como-banco-de-dados.md)), num **schema único com `tenant_id`** ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)). O **Redis** guarda fila, cache e sessões ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md), [ADR-013](adrs/ADR-013-sessoes-do-painel-no-redis.md)), e os anexos ficam num **bucket S3** ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)).

```text
Equipe da clínica (navegador) ──HTTPS──┐
App do paciente ──HTTPS/JSON (Bearer)──┤
                                       ▼
                                    nginx ──FastCGI──▶ app (PHP-FPM, Laravel)
                                                         │  ├─ SQL ───────────▶ PostgreSQL
                                                         │  ├─ sessão/cache/fila ▶ Redis
                                                         │  ├─ API S3 ─────────▶ S3 (anexos)
                                                         │  └─ HTTPS ──────────▶ Sentry
scheduler (schedule:work) ─ a cada 10 min: lembretes:enfileirar ─▶ PostgreSQL + Redis (jobs)
worker (queue:work redis) ─ consome "notificacoes" ─▶ WhatsApp Cloud API (Meta) / Twilio SMS
```

**Ambiente de desenvolvimento** (`docker-compose.yml`): `nginx` (porta 8080), `app` (PHP-FPM, que na primeira subida roda migrations e seed por `docker/entrypoint.sh`), `worker`, `scheduler`, `postgres` (16), `redis` (7.2) e `s3` (S3Mock da Adobe, com o bucket `horalis-anexos`). Os canais de lembrete usam o driver `log`, e `MAIL_MAILER=log`.

**Produção, segundo os rastros** ([ADR-011](adrs/ADR-011-migracao-da-hospedagem-da-vps-para-a-aws.md)): AWS, com RDS PostgreSQL (uma instância em 2022), ElastiCache (Redis), S3, duas ou mais instâncias da aplicação atrás de um balanceador de carga, um contêiner de worker, o scheduler em contêiner próprio e deploy por pipeline. Os detalhes de computação e da pipeline não estão nas fontes.

## 3. Componentes

### 3.1 Containers (unidades de execução)

| Container | Tecnologia | Responsabilidade |
|-----------|------------|------------------|
| `nginx` | nginx 1.27 | Serve `public/`, faz gzip, aceita uploads de até 20 MB e repassa o PHP para o `app:9000` via FastCGI. |
| `app` | PHP 8.2-FPM, Laravel 10 | Painel Blade, API `/api/v1`, `/health`. |
| `worker` | mesma imagem, `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` | Executa os jobs de lembrete ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)). |
| `scheduler` | mesma imagem, `php artisan schedule:work` | Dispara `lembretes:enfileirar` a cada 10 minutos, com `withoutOverlapping`. |
| PostgreSQL | 16 (dev); RDS em produção | Todos os dados, num schema único ([ADR-002](adrs/ADR-002-postgresql-como-banco-de-dados.md), [ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)). |
| Redis | 7.2 (dev); ElastiCache em produção | Fila (`notificacoes`, `default`), cache (incluindo travas) e sessões ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md), [ADR-013](adrs/ADR-013-sessoes-do-painel-no-redis.md)). |
| S3 | S3Mock (dev); Amazon S3 em produção | Arquivos de anexos, privados ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)). |

### 3.2 Componentes da aplicação Laravel

| Componente | Onde está | Papel |
|------------|-----------|-------|
| Controllers do painel | `app/Http/Controllers` (`AgendaController`, `AgendamentoController`, `PacienteController`, `ProfissionalController`, `ListaEsperaController`, `AnexoController`, `Auth/LoginController`) | Telas Blade (`resources/views`) e ações do painel. |
| Controllers da API v1 | `app/Http/Controllers/Api/V1` (`AuthController`, `HorarioController`, `AgendamentoController`) + `app/Http/Resources/AgendamentoResource.php` | Contrato JSON do app ([ADR-009](adrs/ADR-009-api-rest-versionada-na-url-no-monolito.md)). |
| Autenticação | guard `web` (sessão) e Sanctum (token opaco) | Login da equipe e tokens do paciente por dispositivo ([ADR-010](adrs/ADR-010-autenticacao-da-api-com-laravel-sanctum.md)). |
| Tenancy | `app/Http/Middleware/IdentificarTenant.php`, `app/Tenancy/TenantContext.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/BelongsToTenant.php` | Identifica a clínica do usuário ou do dono do token, filtra as consultas Eloquent por `tenant_id` e preenche o `tenant_id` na criação ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)). |
| Modelos de domínio | `app/Models` (`Tenant`, `User`, `Profissional`, `Servico`, `Disponibilidade`, `Bloqueio`, `Paciente`, `Agendamento`, `Anexo`, `ListaEspera`) | Entidades Eloquent. Todas, menos `Tenant`, usam `BelongsToTenant`. |
| Serviço de disponibilidade | `app/Agenda/Disponibilidade.php` | Calcula os horários livres (faixas, bloqueios, feriados de `config/feriados.php`, agendamentos não cancelados) e detecta conflito. |
| Armazenamento de anexos | `app/Anexos/ArmazenamentoAnexos.php` | Grava no S3 e gera a URL pré-assinada de 10 minutos ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)). |
| Criptografia | casts `encrypted` em `Paciente` e `Agendamento`, `app/Criptografia/HashCpf.php` | Criptografia por campo e HMAC do CPF ([ADR-014](adrs/ADR-014-criptografia-de-cpf-e-notas-clinicas-por-campo.md)). |
| Eventos | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/RegistrarMudancaDeStatus.php`, `app/Listeners/AvisarListaEspera.php` | Registra no log as mudanças de status. Num cancelamento, marca `avisado_em` nas entradas da lista de espera do mesmo dia e as registra no log. Os listeners são síncronos. |
| Lembretes | `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/*` | Seleção e enfileiramento, envio por canal com fallback ([ADR-007](adrs/ADR-007-interface-canal-lembrete-para-canais-de-envio.md), [ADR-008](adrs/ADR-008-sms-via-twilio-como-canal-dos-lembretes.md), [ADR-016](adrs/ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md)). |
| Comandos operacionais | `relatorios:faltas`, `pacientes:criptografar` | Relatório de faltas por profissional; conversão de dados antigos para o formato criptografado. |
| Tratamento de erros | `app/Exceptions/Handler.php` | Envia exceções ao Sentry. |

## 4. Fluxo de requisição

### 4.1 Painel (equipe da clínica)

1. O navegador chama `https://…/agenda`. O nginx repassa para o PHP-FPM (`app`).
2. O grupo `web` aplica cookies criptografados, inicia a sessão (no Redis) e verifica o token CSRF.
3. O middleware `auth` exige a sessão de um `User`. Em seguida, `tenant` (`IdentificarTenant`) carrega a clínica de `users.tenant_id` e a guarda no `TenantContext` (o singleton da requisição). Sem usuário, responde 401; sem clínica, 403.
4. O controller consulta os modelos. O `TenantScope` acrescenta `where tenant_id = ?` a toda consulta Eloquent dos modelos com `BelongsToTenant`.
5. A resposta é uma view Blade.

**Anexo:** o upload (`POST /agendamentos/{id}/anexos`, até 10 MB, pdf, jpg, png ou txt) grava no S3 com uma chave separada por clínica e agendamento. O download (`GET /anexos/{id}`) confere o anexo pela clínica do contexto e redireciona para uma URL pré-assinada, válida por 10 minutos.

### 4.2 API do app do paciente

1. `POST /api/v1/auth/token` com `{email, senha, clinica, dispositivo?}`. O controller localiza a clínica pelo `slug`, define o contexto, confere a senha do `Paciente` e devolve um token Sanctum (`201`). Credenciais inválidas dão `422`.
2. As demais rotas usam `Authorization: Bearer <token>`. O grupo `api` aplica um limite de 60 requisições por minuto, por usuário ou IP. O `auth:sanctum` resolve o token em `personal_access_tokens`, e o `tenant` usa o `tenant_id` do paciente dono do token.
3. **Marcar ou reagendar** (`POST /api/v1/agendamentos`), numa transação:
   - trava o profissional com `lockForUpdate`;
   - responde `409` se o horário conflita com outro agendamento;
   - responde `422` se o horário está fora da agenda;
   - senão, cria o agendamento e, se veio `reagendar_de`, cancela o anterior, o que dispara o evento de status.

### 4.3 Lembretes

1. O `scheduler` roda `lembretes:enfileirar` a cada 10 minutos, sem sobreposição.
2. O comando percorre as clínicas. Para cada uma, calcula o "agora" no fuso da clínica (`tenants.timezone`) e seleciona os agendamentos `agendado` ou `confirmado`, sem `lembrete_enviado_em`, das próximas 24 horas (`config/lembretes.php`).
3. Para cada agendamento, `Cache::add("lembretes:enfileirado:{id}")` (trava de 1 hora no Redis) evita despachar duas vezes. O job `EnviarLembreteAgendamento` vai para a fila `notificacoes`.
4. O `worker` executa o job (timeout de 30 s, 3 tentativas, backoff de 30, 120 e 300 s). O job recarrega o agendamento, confere se continua ativo e sem lembrete e chama o `CanalLembrete`, que é um `CanalComFallback` montado pela `FabricaDeCanais` com a ordem `['whatsapp', 'sms']`:
   - **WhatsApp** (Cloud API da Meta, template `lembrete_consulta`), só se o paciente tem `aceita_whatsapp` e telefone;
   - se não houver aceite ou o WhatsApp falhar, **SMS** pelo Twilio;
   - se todos falharem, lança `FalhaNoEnvioDoLembrete` e o job é reprocessado. Esgotadas as tentativas, vai para `failed_jobs`.
5. Se o envio der certo, grava `lembrete_enviado_em`.

## 5. Modelo de dados

Há um único schema (`public`). Toda tabela de clínica tem `tenant_id`, com chave estrangeira para `tenants` ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)). Os campos sensíveis são criptografados pela aplicação ([ADR-014](adrs/ADR-014-criptografia-de-cpf-e-notas-clinicas-por-campo.md)).

```mermaid
erDiagram
    tenants ||--o{ users : "equipe"
    tenants ||--o{ profissionais : ""
    tenants ||--o{ servicos : ""
    tenants ||--o{ pacientes : ""
    tenants ||--o{ agendamentos : ""
    tenants ||--o{ lista_espera : ""
    profissionais ||--o{ disponibilidades : "faixas semanais"
    profissionais ||--o{ bloqueios : "férias/folgas"
    profissionais ||--o{ agendamentos : ""
    servicos ||--o{ agendamentos : "define a duração"
    pacientes ||--o{ agendamentos : ""
    pacientes ||--o{ personal_access_tokens : "tokens do app"
    agendamentos ||--o{ anexos : "arquivos no S3"
    pacientes ||--o{ lista_espera : ""

    tenants {
        bigint id PK
        string nome
        string slug
        string timezone
    }
    users {
        bigint id PK
        bigint tenant_id
        string email
        string papel
    }
    pacientes {
        bigint id PK
        bigint tenant_id FK
        string nome
        text cpf "criptografado"
        string cpf_hash "HMAC-SHA256"
        string telefone
        string email
        string senha
        boolean aceita_whatsapp
    }
    agendamentos {
        bigint id PK
        bigint tenant_id FK
        datetime inicio
        datetime fim
        string status
        text notas_clinicas "criptografado"
        string link_teleconsulta
        string convenio
        datetime lembrete_enviado_em
    }
    anexos {
        bigint id PK
        bigint tenant_id FK
        bigint agendamento_id FK
        string caminho "chave no S3"
        string tipo
        int tamanho
    }
    lista_espera {
        bigint id PK
        bigint tenant_id FK
        date data_desejada
        datetime avisado_em
    }
```

Notas:

- `agendamentos.status` pode ser `agendado`, `confirmado`, `cancelado`, `faltou` ou `realizado`. O `fim` vem da duração do serviço.
- `bloqueios.profissional_id` nulo significa um bloqueio da clínica inteira. `data_fim` permite bloquear vários dias.
- `users.email` é único no sistema inteiro: cada usuário pertence a uma clínica. `pacientes.email` é único por clínica (`tenant_id`, `email`).
- `tenants` não tem mais a coluna `schema` (removida em `827b1b7`).
- Tabelas de infraestrutura: `personal_access_tokens` (Sanctum, com `expires_at`), `failed_jobs` (com `uuid`) e `password_resets`.

## 6. Interfaces públicas

### 6.1 API do app: `/api/v1` ([ADR-009](adrs/ADR-009-api-rest-versionada-na-url-no-monolito.md), [ADR-010](adrs/ADR-010-autenticacao-da-api-com-laravel-sanctum.md))

| Método e rota | Entrada | Saída |
|---------------|---------|-------|
| `POST /api/v1/auth/token` | `email`, `senha`, `clinica` (slug), `dispositivo?` | `201 {token, tipo: "Bearer", paciente}`; `422` |
| `GET /api/v1/horarios` | `profissional_id`, `servico_id`, `data` (AAAA-MM-DD, hoje ou depois) | `200 {data, profissional_id, servico_id, horarios: ["HH:MM"]}` |
| `GET /api/v1/agendamentos` | (paginado, 20 por página) | `200` lista de `AgendamentoResource` |
| `POST /api/v1/agendamentos` | `profissional_id`, `servico_id`, `inicio` ("AAAA-MM-DD HH:MM"), `convenio?`, `reagendar_de?` | `201`; `409` (horário ocupado); `422` (fora da agenda) |
| `DELETE /api/v1/agendamentos/{id}` | só agendamentos do próprio paciente | `204`; `404` |

O contrato só cresce por adição. Uma mudança incompatível exigiria `/api/v2`, com a `v1` mantida enquanto houver app antigo instalado.

### 6.2 Painel web (HTML)

`/login`, `/logout`, `/agenda`, `/agendamentos/novo`, `POST /agendamentos`, `PATCH /agendamentos/{id}/status`, `POST /agendamentos/{id}/anexos`, `GET /anexos/{id}`, `/pacientes`, `/pacientes/busca` (por CPF, via hash), `/pacientes/{id}`, `POST /pacientes`, `/profissionais` e `/lista-espera`.

### 6.3 Operação

- `GET /health` responde `{"status":"ok"}`.
- Comandos Artisan: `lembretes:enfileirar` (agendado), `relatorios:faltas {clinica} --mes=AAAA-MM` e `pacientes:criptografar`.

### 6.4 Integrações de saída

| Destino | Protocolo | Uso |
|---------|-----------|-----|
| WhatsApp Cloud API (Meta) | HTTPS, JSON, token Bearer, Graph API `v18.0` por padrão | Template de lembrete ([ADR-016](adrs/ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md)) |
| Twilio | HTTPS, formulário, Basic Auth | SMS de lembrete ([ADR-008](adrs/ADR-008-sms-via-twilio-como-canal-dos-lembretes.md)) |
| Amazon S3 | API S3 sobre HTTPS | Anexos ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)) |
| Sentry | HTTPS, SDK `sentry-laravel` 4 | Exceções |

O sistema **não envia e-mail** hoje: o canal de e-mail foi removido em `5b4aca3`, e `MAIL_MAILER=log`.

## 7. Escalabilidade

- **Aplicação sem estado local.** Sessões no Redis e anexos no S3 permitem várias instâncias atrás do balanceador. Eram duas em 2022, segundo o postmortem ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md), [ADR-013](adrs/ADR-013-sessoes-do-painel-no-redis.md)).
- **Migrations em tempo constante.** Com o schema único, cada migration roda uma vez, independentemente das 900 clínicas, e o deploy não tem estado misto ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)). Os índices em `tenant_id` sustentam o filtro por clínica.
- **Lembretes desacoplados.** O scheduler só seleciona e enfileira; o envio roda no worker, que pode ganhar réplicas. A trava no cache e o `lembrete_enviado_em` evitam envio duplicado ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)).
- **Limites conhecidos:**
  - o banco é uma instância única (RDS em 2022), e o limite de conexões já era uma preocupação (ata de 2022-05-20);
  - o `lembretes:enfileirar` percorre as clínicas em sequência a cada 10 minutos;
  - a busca de pacientes por nome usa `ilike '%…%'`, adequada ao volume medido em 2023 (cerca de 30 mil pacientes na maior clínica). A PoC de um buscador dedicado foi revertida (veja o índice das ADRs).

## 8. Segurança

| Tema | Como está hoje |
|------|----------------|
| Isolamento entre clínicas | `TenantScope` em todos os modelos de clínica, identificação da clínica pelo usuário ou pelo dono do token, e testes em `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php` ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)). |
| Dados sensíveis | `pacientes.cpf` e `agendamentos.notas_clinicas` com cast `encrypted` (chave `APP_KEY`). Busca por CPF via `cpf_hash` (HMAC-SHA256 com `CPF_HASH_KEY`). `cpf`, `cpf_hash` e `senha` ficam ocultos na serialização ([ADR-014](adrs/ADR-014-criptografia-de-cpf-e-notas-clinicas-por-campo.md)). Disco do RDS criptografado (e-mail da DPO). |
| Autenticação do painel | E-mail e senha (`hashed`), sessão no Redis, regeneração de sessão no login, CSRF. |
| Autenticação da API | Token opaco Sanctum por dispositivo; limite de 60 requisições por minuto ([ADR-010](adrs/ADR-010-autenticacao-da-api-com-laravel-sanctum.md)). |
| Anexos | Bucket privado, com criptografia e role restrita a put/get (rastro de 2021). Download só por URL pré-assinada de 10 minutos. Upload limitado a 10 MB e a pdf, jpg, png e txt ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)). |
| Segredos | Fora do código, no `.env` (credenciais do Twilio, da Meta, da AWS, `CPF_HASH_KEY`). O `.env.example` traz valores fixos só para desenvolvimento. |

Os pontos fracos estão na seção 10.

## 9. Observabilidade

- **Erros:** Sentry, pelo `Integration::captureUnhandledException` no `Handler`, para web, API, worker e scheduler. O `.env.example` traz `SENTRY_TRACES_SAMPLE_RATE=0`, ou seja, sem tracing de desempenho por padrão.
- **Logs:** `LOG_CHANNEL=stderr`, coletados pela plataforma de contêineres. Há registros com contexto para mudança de status (agendamento, clínica, de/para, usuário), falha de canal antes do fallback, aviso da lista de espera e envios no driver `log`.
- **Filas:** os jobs que esgotam as tentativas vão para `failed_jobs` (com `uuid`) e podem ser reprocessados com `queue:retry`.
- **Saúde:** `GET /health` só indica que o PHP responde. Não verifica banco, Redis nem S3.
- **Não verificável no repositório:** o postmortem de 2022 previa um alerta no Sentry para mais de 500 eventos iguais em 5 minutos. Nenhuma fonte confirma se ele existe. Também não há métricas nem dashboards versionados.

## 10. Riscos

Riscos e problemas observados no HEAD. São análise deste documento, não decisões registradas.

| # | Risco | Evidência | Efeito possível |
|---|-------|-----------|-----------------|
| R1 | O isolamento depende do escopo da aplicação. O `TenantScope` só filtra quando há `TenantContext` ativo: comandos e jobs rodam sem contexto, e `tenant_id` é *nullable* nas tabelas migradas em 2022. A ata previa que os jobs carregariam o `tenant_id` no payload, mas o job só carrega o `agendamentoId`. | `app/Tenancy/TenantScope.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `app/Jobs/EnviarLembreteAgendamento.php` | Código novo em job ou comando, ou com `DB::table`, enxerga todas as clínicas. A regra de "revisão obrigatória" não tem verificação automática. |
| R2 | Os papéis (`admin`, `recepcao`, `profissional`) são gravados, mas não são aplicados em nenhuma rota ou controller. | `app/Models/User.php` (`ehAdmin()` sem uso), `routes/web.php` (só `auth` e `tenant`), `app/Providers/AuthServiceProvider.php` (sem policies), `resources/views/pacientes/show.blade.php` (mostra `notas_clinicas` a qualquer usuário) | Qualquer usuário da clínica acessa tudo, incluindo notas clínicas e anexos. |
| R3 | Tokens da API não expiram (`expiration => null`) e a API não tem rota de logout ou revogação. | `config/sanctum.php`, `routes/api.php` | Um celular perdido mantém o acesso até alguém apagar o token no banco. |
| R4 | `TrustProxies` voltou a `$proxies` nulo no upgrade para Laravel 10. Em 2021 ele tinha sido configurado com `'*'` para o balanceador. | `app/Http/Middleware/TrustProxies.php`; `69b2887` → `40d1dc9` | Atrás do balanceador, o IP do cliente e o esquema HTTPS podem ser lidos errado: isso afeta URLs e redirecionamentos gerados e o limite por IP da API (que vale para `POST /api/v1/auth/token`, chamado sem usuário autenticado). O login do painel não tem limite nenhum (R5). **Needs Input:** se produção compensa isso de outro jeito. |
| R5 | O login do painel não tem limite de tentativas. | `routes/web.php` (grupo `guest` sem `throttle`) | Força bruta contra senhas da equipe. |
| R6 | O Redis concentra fila, cache, travas e sessões. | `.env.example`, `config/session.php`, `config/queue.php` | Uma queda desloga todo mundo e para os lembretes. |
| R7 | Os lembretes dependem de dois provedores externos e de um template aprovado pela Meta. O envio é "pelo menos uma vez": um timeout depois do envio efetivo pode repetir a mensagem. | `app/Lembretes/*`; incidente de 2024-03-11 (#arquitetura) | Lembretes atrasados ou duplicados. |
| R8 | As chaves `APP_KEY` e `CPF_HASH_KEY` protegem dados que não podem ser recuperados sem elas, e não há procedimento de rotação. | `app/Criptografia/HashCpf.php`, casts `encrypted` | Perder uma chave torna CPF e notas ilegíveis. Vazar uma expõe os dados. |
| R9 | A URL pré-assinada do anexo vale 10 minutos para quem a tiver. | `app/Anexos/ArmazenamentoAnexos.php` | Um link repassado expõe um exame. |
| R10 | Horários são gravados sem fuso, na hora local da clínica, e o "agora" é calculado por clínica. Já houve lembrete 3 h adiantado por mistura de UTC com hora local. | `app/Models/Tenant.php` (`agora()`), `81c9949` | Novos cálculos de horário podem repetir o erro. |
| R11 | O `/health` não verifica as dependências. | `routes/web.php` | O balanceador pode mandar tráfego para uma instância sem banco ou Redis. |
| R12 | O banco é uma instância única (2022), e o limite de conexões é uma preocupação registrada. | postmortem; ata de 2022-05-20 | Indisponibilidade total se o RDS cair, e pressão de conexões com mais instâncias. **Needs Input:** se há Multi-AZ ou réplica hoje. |
| R13 | Infraestrutura e pipeline de produção não estão no repositório. O contrato da API vive num Postman externo. | ausência de código de infraestrutura e de pipeline; #arquitetura, 2021-02-22 e 2022-01-19 | O conhecimento operacional depende de pessoas, e duas das que decidiram já saíram. |
| R14 | O `docs/ARQUITETURA.md` descreve 2019 como se fosse atual. | `docs/ARQUITETURA.md` | Pessoas e agentes de IA tratam como vigente o que já mudou: schema por clínica, disco local, e-mail síncrono. |
| R15 | O "aviso" à lista de espera só grava `avisado_em` e escreve no log. Nenhuma mensagem chega ao paciente. | `app/Listeners/AvisarListaEspera.php` | A clínica pode achar que o paciente foi avisado quando não foi. |
