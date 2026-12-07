# Mapeamento do legado (artefato de trabalho)

Este é o inventário usado para chegar às ADRs. Não é uma ADR. Ele registra de onde saiu cada decisão e o que foi descartado no caminho.

## 1. Fontes lidas, em ordem

| Ordem | Fonte | O que ela dá |
|-------|-------|--------------|
| 1 | `contexto/LEIA-ME.md` | Avisa que o material é incompleto, que há decisões que só aparecem depois de tomadas e que algumas não têm motivo conhecido ("sempre foi assim"). |
| 2 | `contexto/atas/2019-04-02-kickoff-tecnico.md` | Decisões fundadoras com motivo e alternativa (monólito, schema por clínica). Itens de stack sem motivo (Postgres, VPS, SMTP, cron). |
| 3 | `docs/ARQUITETURA.md` | Retrato de julho de 2019: schema por clínica, anexos em disco local, sessão em arquivo, lembrete síncrono por SMTP, Laravel 5.8, mailhog. **Quase tudo isso já não vale no HEAD.** |
| 4 | `contexto/slack/arquitetura.md` | Discussões com opções e motivos: fila, SMS e interface, API e Sanctum, S3 e sessões, timeouts. A migração para a AWS só aparece depois de concluída. |
| 5 | `docs/postmortems/2022-04-12-deploy-travado.md` | O incidente que motiva a unificação, e a descrição da infraestrutura de 2022. |
| 6 | `contexto/emails/2022-05-03-dpo-criptografia.md` | O porquê da criptografia por campo e a condição para unificar. |
| 7 | `contexto/atas/2022-05-20-reuniao-tenancy.md` | Quatro opções de tenancy, a escolhida e o motivo. Diz explicitamente que o custo não foi o motivo. |
| 8 | `contexto/slack/geral.md` | O hotfix de fuso, o Pint, a PoC do Meilisearch, o WhatsApp e a **divergência** sobre o motivo da unificação (2023-10-17). |
| 9 | `git log` completo (163 commits), com `--name-status` | Datas, autores, arquivos e o que de fato foi implementado ou revertido. |
| 10 | Código no HEAD | Conferência do estado atual para o HLD e o C4. |

## 2. Decisões candidatas e destino

| Candidato | Primeiro registro | Implementação | Destino |
|-----------|-------------------|---------------|---------|
| Monólito Laravel + Blade | `c5c258b`/`92b00f0` (2019-04-01); ata 2019-04-02 | `5a498bb` em diante | ADR-001 |
| PostgreSQL | `c5c258b` (2019-04-01); ata 2019-04-02 | `c5c258b` | ADR-002 (Needs Input) |
| Schema por clínica | ata 2019-04-02 | `3b304c1` a `47031f4` (maio de 2019) | ADR-003 (Superseded) |
| VPS única | ata 2019-04-02 | `48fa4b5` (2019-06-25) | ADR-004 (Superseded) |
| Lembrete síncrono no cron | ata 2019-04-02; Slack 2019-06-03 | `2187466` (2019-06-04) | ADR-005 (Superseded) |
| Fila Redis + worker | Slack 2020-02-11/12 | `e4cf1d5` a `8142e75` | ADR-006 |
| Interface `CanalLembrete` | Slack 2020-03-10 | `850b301` | ADR-007 |
| SMS pelo Twilio | Slack 2020-03-10 | `8aad430`, `ecca671` | ADR-008 |
| API REST `v1` | Slack 2021-02-17 | `4381c6b` a `4f09b9c` | ADR-009 |
| Sanctum | Slack 2021-02-17 | `4381c6b`, `e75f608` | ADR-010 |
| VPS → AWS | `69b2887` (2021-05-11); Slack 2021-06-07 | `cad4e26`, `d93c79b` | ADR-011 (Needs Input) |
| Anexos no S3 | Slack 2021-08-10 | `72295a3`, `1eec607`, `220dd2e` | ADR-012 |
| Sessões no Redis | Slack 2021-08-10 | `4e96d46` | ADR-013 |
| Criptografia por campo | e-mail 2022-05-03/04 | `1be1d22` a `0b019de` | ADR-014 |
| Schema único + `tenant_id` | postmortem 2022-04-14; ata 2022-05-20 | `396964c` a `827b1b7` | ADR-015 (com divergência) |
| WhatsApp + fallback | Slack #geral 2023-09-12 (piloto jul/ago) | `174d1ba` a `0e38e8f` | ADR-016 |
| Anexos em disco local | `33e9bfb` (2019-06-07) | `33e9bfb` | Contexto da ADR-012 (sem registro de escolha) |
| Sentry, Pint, upgrades, timeouts, PoC Meilisearch, remoção do e-mail, eventos, refatorações, regras de deploy, ambiente de dev | vários | vários | Candidatos descartados (ver o [índice](README.md)) |

## 3. Pares de "o que mudou", confirmados no código

| Antes (fonte) | Depois (commit que remove ou troca) |
|---------------|-------------------------------------|
| `DefinirSchemaTenant` + `tenants:migrate` | `827b1b7` (removidos), `IdentificarTenant` + `BelongsToTenant` |
| `lembretes:enviar` síncrono | `d79772d` (`lembretes:enfileirar` + job) |
| `LEMBRETES_CANAL=email` | `ecca671` (padrão `sms`) → `16d93d2` (cadeia `whatsapp`, `sms`) → `5b4aca3` (remove `EmailCanal`) |
| disco `anexos` local | `1eec607` (S3), `d7a7363` (remove o disco local e o comando de migração) |
| `SESSION_DRIVER=file` | `4e96d46` (`redis`) |
| `scripts/deploy.sh` + crontab + supervisor na VPS | `cad4e26` (removidos), `d93c79b` (scheduler em contêiner) |
| `IdentificarTenantPorCabecalho` (header `X-Clinica`) | `9356b12` (tenant pelo dono do token) |
| MinIO no compose | `23ac85a` (S3Mock da Adobe) |
| mailhog no compose | `9ca4b39` (removido; hoje `MAIL_MAILER=log`) |
| `TrustProxies` com `'*'` (`69b2887`) | `40d1dc9` (volta a `null` no upgrade para Laravel 10; registrado como risco no HLD) |
