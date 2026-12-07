# ADR-016: WhatsApp pela Cloud API da Meta como canal principal dos lembretes, com SMS de fallback

- **Status:** Accepted
- **Data:** 2023-09-12
- **Decisores:** Rafael Lima, com Juliana Prado, Marcos Teixeira e Beatriz Nogueira na implementação
- **Relações:**
  - amends [ADR-008](ADR-008-sms-via-twilio-como-canal-dos-lembretes.md)
  - depends on [ADR-007](ADR-007-interface-canal-lembrete-para-canais-de-envio.md)

## Contexto e problema

Desde 2020 as clínicas pediam lembretes por WhatsApp. Na época ele ficou para depois por ser "bem burocrático" ([ADR-008](ADR-008-sms-via-twilio-como-canal-dos-lembretes.md)), e Helena lembrou em 2023: "eu peço isso desde 2020". O SMS continuava sendo o único canal configurado. Um piloto com WhatsApp em 40 clínicas, em julho e agosto de 2023, reduziu as faltas de 18% para 11% (#geral, 2023-09-12).

## Opções consideradas

1. **Ficar só no SMS**, "já que funcionava" (pergunta do Thiago).
2. **WhatsApp por um BSP** (Business Solution Provider), "o caminho mais comum" segundo Thiago.
3. **WhatsApp direto pela Cloud API da Meta.**

## Decisão

Opção 3, com o SMS como fallback. Rafael anunciou em 2023-09-12: "a partir de hoje o WhatsApp é o canal principal dos lembretes em todas as clínicas. SMS fica de fallback. o whatsapp só vai pra paciente com `aceita_whatsapp` marcado. sem aceite, ou se a mensagem falhar, sai SMS como antes".

- **Opção 1, descartada:** "o SMS é o 18% do piloto. é caro por mensagem e paciente lê muito menos que whatsapp" (Rafael).
- **Opção 2, descartada:** o time olhou dois BSPs. Eles "cobram por mensagem em cima do que a meta já cobra, e seria mais um intermediário guardando dado de paciente" (Juliana).
- **Opção 3, escolhida:** "a Cloud API direta ficou simples: template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete" (Rafael).

Implementação:

- canal `WhatsAppCloud` (`174d1ba`);
- opt-in `aceita_whatsapp` no cadastro do paciente pelo painel (`e1dc55f`). No app, ficou para a versão seguinte (Beatriz);
- `CanalComFallback` e `FabricaDeCanais`, com a ordem dos canais em `config/lembretes.php` (`canais => ['whatsapp', 'sms']`). A interface ganhou `aceita()` (`16d93d2`);
- testes do fallback (`0e38e8f`).

Esta decisão **emenda** a [ADR-008](ADR-008-sms-via-twilio-como-canal-dos-lembretes.md): o SMS pelo Twilio continua em uso, mas deixa de ser o canal único e vira o segundo da cadeia.

## Consequências

### Positivas

- No piloto, as faltas caíram de 18% para 11%.
- A mudança coube na interface de 2020 ([ADR-007](ADR-007-interface-canal-lembrete-para-canais-de-envio.md)): "quase não mexemos no job".
- Sem intermediário guardando dado de paciente, nem tarifa extra por mensagem.

### Negativas

- Dois provedores externos para operar: Meta e Twilio.
- O envio depende de um template aprovado no gerenciador da Meta, e o paciente só recebe por WhatsApp se a clínica registrar o aceite.
- O contrato da interface mudou para todos os canais.

## Needs Input

- Como o piloto de julho e agosto de 2023 foi decidido e executado. Não há registro antes do anúncio, nem commits do piloto antes de `174d1ba`.
- Por que o aceite (`aceita_whatsapp`) é exigido: se é uma regra da Meta, uma orientação jurídica ou da DPO. As fontes só dizem que ele existe.
- Quais BSPs foram avaliados.

## Evidências

- **Commits:** `174d1ba` (canal de WhatsApp pela Cloud API), `e1dc55f` (opt-in de WhatsApp no cadastro), `16d93d2` (WhatsApp como canal principal com fallback para SMS), `0e38e8f` (testes do fallback).
- **Arquivos:** `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`, `tests/Unit/CanalComFallbackTest.php`.
- **Rastros:** [#geral](../../contexto/slack/geral.md), 2023-09-12; [#arquitetura](../../contexto/slack/arquitetura.md), 2020-03-10.
