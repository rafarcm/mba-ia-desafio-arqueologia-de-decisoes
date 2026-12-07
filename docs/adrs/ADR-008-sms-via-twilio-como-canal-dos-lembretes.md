# ADR-008: SMS pelo Twilio como canal dos lembretes

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima, com Helena Duarte, Juliana Prado e Marcos Teixeira na discussão
- **Relações:**
  - amended by [ADR-016](ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md)
  - depends on [ADR-007](ADR-007-interface-canal-lembrete-para-canais-de-envio.md)

## Contexto e problema

Em março de 2020, as clínicas reclamavam que os pacientes não liam o e-mail de lembrete. Helena conversou com 6 clínicas, e a Odonto Vila Mariana mediu que as faltas subiram para 22% em fevereiro (#arquitetura, 2020-03-10). As clínicas pediam SMS, e muitas pediam WhatsApp.

## Opções consideradas

1. **Continuar só no e-mail**, melhorando o texto e o horário (24 h antes e de novo 2 h antes), como sugeriu Marcos.
2. **WhatsApp oficial.**
3. **SMS por um provedor externo.**

## Decisão

Opção 3, com o Twilio como provedor.

- A opção 1 foi descartada porque "o paciente não abre o e-mail, não é questão de horário" (Helena). Rafael concordou: "ficar só no e-mail não resolve as faltas".
- A opção 2 ficou para depois: "whatsapp oficial hoje é bem burocrático. sms dá pra fazer rápido" (Juliana). Ela veio em 2023 ([ADR-016](ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md)).
- Sobre o provedor, Rafael disse: "provedor externo, não vou inventar nada. olhei o Twilio, API simples e tem número brasileiro".

O canal `SmsTwilio` implementa a interface da [ADR-007](ADR-007-interface-canal-lembrete-para-canais-de-envio.md) (`8aad430`). Em `ecca671` (2020-03-16), o canal padrão em `config/lembretes.php` passou de `email` para `sms`, com as credenciais no `.env`. O SMS entrou primeiro nas três parceiras e, sem problemas, nas demais (#arquitetura, 2020-03-16).

## Consequências

### Positivas

- O lembrete passou a chegar por um meio que o paciente lê mais do que o e-mail, segundo as clínicas ouvidas pela Helena.
- O e-mail deixou de ser o canal configurado. O código do canal de e-mail ficou sem uso até ser removido em `5b4aca3` (2023-12-05).

### Negativas

- Custo por mensagem ("uns centavos", #arquitetura, 2020-03-11). Em 2023, o custo foi um dos motivos para trocar o canal principal (#geral, 2023-09-12).
- Dependência de um provedor externo: a instabilidade do Twilio em 2024-03-11 deixou jobs presos e gerou alguns SMS repetidos (#arquitetura, 2024-03-12).
- Foi preciso normalizar telefones sem DDD (`13eb367`, `app/Lembretes/Telefone.php`).
- No piloto de 2023, o SMS ainda tinha 18% de faltas, contra 11% do WhatsApp (#geral, 2023-09-12).

## Needs Input

- Se outros provedores de SMS foram comparados com o Twilio. Só há o "olhei o Twilio".
- O efeito medido do SMS sobre as faltas em 2020. A "planilha" de custo citada pelo Marcos não está nas fontes.

## Evidências

- **Commits:** `8aad430` (canal de SMS pelo Twilio), `ecca671` (configuração dos lembretes no env, padrão `sms`), `4c4d6a8` (testes dos canais), `13eb367` (telefone sem DDD).
- **Arquivos:** `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`, `.env.example`, `app/Lembretes/Telefone.php`.
- **Rastros:** [#arquitetura](../../contexto/slack/arquitetura.md), 2020-03-10, 2020-03-11, 2020-03-16 e 2024-03-12; [#geral](../../contexto/slack/geral.md), 2023-09-12.
