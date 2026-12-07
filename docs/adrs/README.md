# Decisões arquiteturais da Horalis (2019 a 2025)

Esta pasta reúne as decisões arquiteturais da Horalis, reconstruídas a partir do código, do histórico do git e dos rastros (`contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`). Cada ADR segue o MADR em português e traz:

- **status:** Accepted, Superseded etc.;
- **data da decisão:** sustentada por um commit ou rastro citado na própria ADR;
- **relações com outras ADRs;**
- **evidências:** hashes de commit, arquivos e rastros.

Duas marcações aparecem no texto:

- **Needs Input** marca o que as fontes não respondem. Nada foi preenchido por suposição.
- **Divergência entre fontes** aparece quando as fontes discordam sobre um motivo, e diz qual fonte foi adotada e por quê.

O retrato do sistema de hoje está no [HLD](../HLD.md) e nos [diagramas C4](../c4/).

## Lista das ADRs

| Nº | Título | Status | Data |
|----|--------|--------|------|
| [ADR-001](ADR-001-monolito-laravel-com-blade.md) | Monólito Laravel com telas renderizadas no servidor (Blade) | Accepted | 2019-04-02 |
| [ADR-002](ADR-002-postgresql-como-banco-de-dados.md) | PostgreSQL como banco de dados | Accepted | 2019-04-02 |
| [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md) | Isolamento dos dados de cada clínica em um schema PostgreSQL próprio | Superseded | 2019-04-02 |
| [ADR-004](ADR-004-hospedagem-em-uma-vps-unica.md) | Hospedagem de produção em uma única VPS | Superseded | 2019-04-02 |
| [ADR-005](ADR-005-envio-sincrono-de-lembretes-por-comando-agendado.md) | Envio síncrono dos lembretes por um comando agendado | Superseded | 2019-06-03 |
| [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md) | Fila no Redis com worker dedicado para o envio dos lembretes | Accepted | 2020-02-12 |
| [ADR-007](ADR-007-interface-canal-lembrete-para-canais-de-envio.md) | Canais de lembrete atrás de uma interface (`CanalLembrete`) | Accepted | 2020-03-10 |
| [ADR-008](ADR-008-sms-via-twilio-como-canal-dos-lembretes.md) | SMS pelo Twilio como canal dos lembretes | Accepted | 2020-03-10 |
| [ADR-009](ADR-009-api-rest-versionada-na-url-no-monolito.md) | API REST versionada na URL, dentro do monólito, para o app do paciente | Accepted | 2021-02-17 |
| [ADR-010](ADR-010-autenticacao-da-api-com-laravel-sanctum.md) | Autenticação da API com tokens opacos do Laravel Sanctum | Accepted | 2021-02-17 |
| [ADR-011](ADR-011-migracao-da-hospedagem-da-vps-para-a-aws.md) | Migração da hospedagem da VPS para a AWS, com serviços gerenciados | Accepted | 2021-06-07 |
| [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md) | Anexos no Amazon S3, com download por URL pré-assinada | Accepted | 2021-08-10 |
| [ADR-013](ADR-013-sessoes-do-painel-no-redis.md) | Sessões do painel no Redis | Accepted | 2021-08-10 |
| [ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas-por-campo.md) | Criptografia por campo do CPF e das notas clínicas, com hash HMAC para a busca por CPF | Accepted | 2022-05-04 |
| [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md) | Schema único com coluna `tenant_id` e escopo global na aplicação | Accepted | 2022-05-20 |
| [ADR-016](ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md) | WhatsApp pela Cloud API da Meta como canal principal dos lembretes, com SMS de fallback | Accepted | 2023-09-12 |

**Vigentes hoje:** 001, 002, 006, 007, 008 (emendada pela 016), 009, 010, 011, 012, 013, 014, 015 e 016.
**Substituídas:** 003 (pela 015), 004 (pela 011) e 005 (pela 006).

## Linha do tempo

| Ano | Data | ADR | O que aconteceu |
|-----|------|-----|-----------------|
| 2019 | 04-02 | [001](ADR-001-monolito-laravel-com-blade.md), [002](ADR-002-postgresql-como-banco-de-dados.md), [003](ADR-003-isolamento-por-schema-por-clinica.md), [004](ADR-004-hospedagem-em-uma-vps-unica.md) | Kickoff técnico: monólito Laravel com Blade, PostgreSQL, um schema por clínica e uma VPS. |
| 2019 | 06-03 | [005](ADR-005-envio-sincrono-de-lembretes-por-comando-agendado.md) | Lembretes por e-mail enviados de forma síncrona por um comando agendado. |
| 2020 | 02-12 | [006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md) | Lembretes duplicados levam à fila no Redis com worker dedicado. **Substitui a 005.** |
| 2020 | 03-10 | [007](ADR-007-interface-canal-lembrete-para-canais-de-envio.md), [008](ADR-008-sms-via-twilio-como-canal-dos-lembretes.md) | Faltas altas: interface de canal e SMS pelo Twilio. |
| 2021 | 02-17 | [009](ADR-009-api-rest-versionada-na-url-no-monolito.md), [010](ADR-010-autenticacao-da-api-com-laravel-sanctum.md) | App do paciente: API REST `v1` no monólito e tokens do Sanctum. |
| 2021 | 06-07 | [011](ADR-011-migracao-da-hospedagem-da-vps-para-a-aws.md) | Migração concluída para a AWS (RDS, ElastiCache). **Substitui a 004.** |
| 2021 | 08-10 | [012](ADR-012-anexos-no-s3-com-url-pre-assinada.md), [013](ADR-013-sessoes-do-painel-no-redis.md) | Segunda instância no balanceador: anexos no S3 e sessões no Redis. |
| 2022 | 04-12 | (incidente) | Deploy travado por 5h30 no `tenants:migrate` ([postmortem](../postmortems/2022-04-12-deploy-travado.md)). |
| 2022 | 05-04 | [014](ADR-014-criptografia-de-cpf-e-notas-clinicas-por-campo.md) | Orientação da DPO: criptografia por campo antes de unificar as bases. |
| 2022 | 05-20 | [015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md) | Schema único com `tenant_id` (em produção em 2022-06-25/27). **Substitui a 003.** |
| 2023 | 09-12 | [016](ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md) | WhatsApp pela Cloud API como canal principal, com SMS de fallback. **Emenda a 008.** |
| 2024 e 2025 | | | Nenhuma decisão arquitetural nova nas fontes. Só manutenção, correções e ajustes (veja os candidatos abaixo). |

## Relações entre as ADRs

Cada seta corresponde a uma relação declarada nos metadados das ADRs, no sentido "origem → destino". As ADRs substituídas aparecem tracejadas.

```mermaid
flowchart LR
    ADR001["ADR-001<br/>Monólito Laravel + Blade"]
    ADR002["ADR-002<br/>PostgreSQL"]
    ADR003["ADR-003<br/>Schema por clínica"]
    ADR004["ADR-004<br/>VPS única"]
    ADR005["ADR-005<br/>Lembretes síncronos"]
    ADR006["ADR-006<br/>Fila Redis + worker"]
    ADR007["ADR-007<br/>Interface CanalLembrete"]
    ADR008["ADR-008<br/>SMS via Twilio"]
    ADR009["ADR-009<br/>API REST /api/v1"]
    ADR010["ADR-010<br/>Sanctum"]
    ADR011["ADR-011<br/>Migração para AWS"]
    ADR012["ADR-012<br/>Anexos no S3"]
    ADR013["ADR-013<br/>Sessões no Redis"]
    ADR014["ADR-014<br/>Criptografia por campo"]
    ADR015["ADR-015<br/>Schema único + tenant_id"]
    ADR016["ADR-016<br/>WhatsApp + fallback SMS"]

    ADR003 -->|depends on| ADR002
    ADR015 -->|supersedes| ADR003
    ADR015 -->|depends on| ADR014
    ADR011 -->|supersedes| ADR004
    ADR011 -->|relates to| ADR006
    ADR006 -->|supersedes| ADR005
    ADR008 -->|depends on| ADR007
    ADR016 -->|amends| ADR008
    ADR016 -->|depends on| ADR007
    ADR009 -->|depends on| ADR001
    ADR010 -->|depends on| ADR009
    ADR012 -->|depends on| ADR011
    ADR013 -->|depends on| ADR006

    classDef superseded fill:#f2f2f2,stroke:#999999,stroke-dasharray:5 5,color:#666666
    classDef vigente fill:#e8f4ea,stroke:#2e7d32,color:#1b3d1f
    class ADR003,ADR004,ADR005 superseded
    class ADR001,ADR002,ADR006,ADR007,ADR008,ADR009,ADR010,ADR011,ADR012,ADR013,ADR014,ADR015,ADR016 vigente
```

As mesmas relações, em tabela, como estão nos metadados:

| Origem | Relação | Destino | Recíproca registrada no destino |
|--------|---------|---------|---------------------------------|
| ADR-003 | depends on | ADR-002 | (não se aplica) |
| ADR-015 | supersedes | ADR-003 | ADR-003: superseded by ADR-015 |
| ADR-015 | depends on | ADR-014 | (não se aplica) |
| ADR-011 | supersedes | ADR-004 | ADR-004: superseded by ADR-011 |
| ADR-011 | relates to | ADR-006 | (não se aplica) |
| ADR-006 | supersedes | ADR-005 | ADR-005: superseded by ADR-006 |
| ADR-008 | depends on | ADR-007 | (não se aplica) |
| ADR-016 | amends | ADR-008 | ADR-008: amended by ADR-016 |
| ADR-016 | depends on | ADR-007 | (não se aplica) |
| ADR-009 | depends on | ADR-001 | (não se aplica) |
| ADR-010 | depends on | ADR-009 | (não se aplica) |
| ADR-012 | depends on | ADR-011 | (não se aplica) |
| ADR-013 | depends on | ADR-006 | (não se aplica) |

## Needs Input e divergências

**Lacunas mais relevantes (Needs Input):**

- **ADR-011:** por que a empresa migrou para a AWS, quais alternativas foram avaliadas, quando e por quem foi decidido. A decisão só aparece nas fontes depois de executada.
- **ADR-002 e ADR-004:** por que PostgreSQL e por que uma VPS. O kickoff só registra as escolhas.
- **ADR-005, ADR-012 e ADR-013:** quais alternativas foram avaliadas, se é que foram.
- **ADR-013:** se a troca do driver de cache no mesmo commit foi intencional.
- **ADR-016:** como foi o piloto e por que o aceite de WhatsApp é exigido.

**Divergências entre fontes:**

- **[ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md), motivo da unificação:** a ata de 2022-05-20 diz que o motivo foi o deploy. A conversa do #geral de 2023-10-17 diz que foi economizar no RDS. A ADR adota a ata e justifica a escolha.
- **[ADR-009](ADR-009-api-rest-versionada-na-url-no-monolito.md), estilo da API:** o `docs/ARQUITETURA.md` de 2019 planejava GraphQL, e a discussão de 2021 decidiu por REST. A ADR adota a discussão de 2021 e justifica a escolha.

## Candidatos avaliados que não viraram ADR

Critério: a **regra dos 3 Es**. Uma decisão só pede ADR se for **estrutural** (molda a arquitetura, e trocá-la custa caro), **evidente** (há registro de que houve uma escolha deliberada, não só uma implementação ou um default) e **estável** (foi feita para durar, não como experimento ou parâmetro de ajuste).

| Candidato | Evidência | Estrutural | Evidente | Estável | Por que ficou de fora |
|-----------|-----------|:---:|:---:|:---:|------------------------|
| Busca de pacientes com Laravel Scout + Meilisearch | `a08461f`, `0494bd3`, `8629f57`; reverts `a9de541`, `307e564`, `c99efbb`; [#geral](../../contexto/slack/geral.md) de 2023-05-09 a 2023-06-07 | ✗ | ✓ | ✗ | Foi uma prova de conceito com prazo ("é teste. duas semanas e a gente decide"), revertida por completo. Nada dela existe no HEAD. O resultado ("não compensou") manteve a busca no banco, que já existia, sem nenhuma escolha nova. Também não é uma ADR Rejected: o curso não pede ADR para experimento descartado. |
| Troca do php-cs-fixer pelo Pint | `d179407`, `97ab0bf`; [#geral](../../contexto/slack/geral.md), 2023-01-10 | ✗ | ✓ | ✓ | É ferramenta de formatação de código. Não afeta componentes, dados nem integrações do sistema. |
| Atualizações de Laravel e PHP (6, 8, 9, 10) | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`; [#arquitetura](../../contexto/slack/arquitetura.md), 2023-07-05 | ✗ | ✓ | ✓ | É manutenção da decisão da [ADR-001](ADR-001-monolito-laravel-com-blade.md), sem escolha entre alternativas. A própria discussão diz que "a api não mudou nada pra fora". Versionar o `composer.lock`, citado na mesma conversa, é prática de build. |
| Ajuste de timeout, tries e backoff do job de lembrete | `83763e2`; [#arquitetura](../../contexto/slack/arquitetura.md), 2024-03-12 | ✗ | ✓ | ✗ | São parâmetros operacionais da fila da [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md), ajustados depois de um incidente e feitos para mudar de novo quando preciso. O registro certo é o próprio código e o commit. |
| Remoção do canal de e-mail dos lembretes | `5b4aca3`; antes, `ecca671` (padrão `sms`) e `16d93d2` (cadeia sem e-mail) | ✗ | ✗ | ✓ | É limpeza de código morto. O e-mail deixou de ser o canal configurado em 2020 ([ADR-008](ADR-008-sms-via-twilio-como-canal-dos-lembretes.md)) e ficou fora da cadeia em 2023 ([ADR-016](ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md)). Não há discussão nem escolha nova. |
| Anexos no disco local do servidor (2019) | `33e9bfb`; [docs/ARQUITETURA.md](../ARQUITETURA.md), seção "Anexos" | ✓ | ✗ | ✓ | Não há registro de que tenha havido uma escolha: nem discussão, nem alternativa, só a implementação usando o armazenamento padrão do framework. Entra como contexto da [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md), que o substituiu. |
| Sentry para monitorar erros | `2bc64ae`, `4e03756` | ✗ | ✗ | ✓ | Não há rastro de escolha (o commit se chama só "sentry"), e a integração se resume ao handler de exceções e a uma configuração, sem moldar a estrutura do sistema. O [postmortem](../postmortems/2022-04-12-deploy-travado.md) mostra que ele é importante na operação (detectou o incidente em dois minutos), mas importância operacional não substitui o registro de uma escolha. Aparece no [HLD](../HLD.md), em Observabilidade. |
| Correção do fuso dos lembretes ("3h adiantados") | `81c9949`; [#geral](../../contexto/slack/geral.md), 2022-11-08 | ✗ | ✓ | ✓ | É correção de bug, não escolha de arquitetura. Aparece como consequência na [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md). |
| Evento de mudança de status do agendamento, com listeners | `8aad4ed`, `9c5c3ab`, `3f24942` | ✗ | ✗ | ✓ | É um mecanismo interno e síncrono do Laravel para desacoplar código, sem discussão registrada nem efeito nos containers e integrações. É detalhe de design de baixo nível. |
| Extração do serviço de disponibilidade | `e3b2252`, `8cd4f7d` | ✗ | ✗ | ✓ | É refatoração interna: o comportamento e a arquitetura não mudam. |
| Regras de deploy (não fazer deploy na sexta, congelamento de fim de ano, janela fora do horário comercial) | [#arquitetura](../../contexto/slack/arquitetura.md), 2020-02-14 e 2022-12-15; [#geral](../../contexto/slack/geral.md), 2024-12-13; [postmortem](../postmortems/2022-04-12-deploy-travado.md), seção "Ações"; `a3612e0` | ✗ | ✓ | ✓ | É processo de trabalho, não arquitetura do software. |
| Padrão de nome de branch (`feat/`, `fix/`) | [#arquitetura](../../contexto/slack/arquitetura.md), 2021-07-14 | ✗ | ✗ | ✗ | É convenção de equipe, que "ninguém segue muito". Não afeta o sistema. |
| Ambiente de desenvolvimento (entrypoint com migrate e seed, S3Mock, remoção do mailhog, banco de testes, imagens com tag fixa) | `eff7ee9`, `23ac85a`, `9ca4b39`, `5bedfc9`, `989d7cc`; [#arquitetura](../../contexto/slack/arquitetura.md), 2025-03-11 | ✗ | ✓ | ✓ | Só afeta o ambiente local de desenvolvimento, não o sistema em produção. |
| Clínica na API identificada pelo dono do token, e não pelo header `X-Clinica` | `9356b12` | ✗ | ✓ | ✓ | É um ajuste de implementação previsto na própria [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md) (a ata já dizia "ou do token, na API"), não uma decisão independente. |

## Artefatos de trabalho

- [mapeamento.md](mapeamento.md): o inventário usado na investigação, com fontes, decisões candidatas e a ligação entre commits e rastros. Não é avaliado como ADR.
