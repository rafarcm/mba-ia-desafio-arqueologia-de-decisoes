# ADR-007: Canais de lembrete atrás de uma interface (`CanalLembrete`)

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima, com Juliana Prado, Marcos Teixeira e Helena Duarte na discussão
- **Relações:** nenhuma

## Contexto e problema

Em março de 2020 ficou decidido que os lembretes iriam por SMS ([ADR-008](ADR-008-sms-via-twilio-como-canal-dos-lembretes.md)). Helena pediu que o sistema já ficasse pronto para o WhatsApp: "um dia vai ter WhatsApp, deixa preparado" (#arquitetura, 2020-03-10). Até então o job de lembrete enviava o e-mail direto, por uma classe `Mailable` (`app/Mail/LembreteConsulta.php`).

A questão era como ligar o job a mais de um meio de envio.

## Opções consideradas

1. **O job chama o provedor de SMS direto**, como antes chamava o e-mail.
2. **Uma interface de canal** com `enviar($paciente, $mensagem)`, em que o e-mail, o SMS e um futuro WhatsApp são implementações.

Para escolher o canal, também houve duas opções:

- **por clínica, nas configurações**, como Juliana perguntou;
- **um canal para todas as clínicas, definido no `.env`.**

## Decisão

Rafael: "o job não chama o Twilio direto. cria uma interface `CanalLembrete` com `enviar($paciente, $mensagem)`, e o e-mail vira só uma implementação dela. O SMS é outra implementação. quando vier whatsapp é só mais uma". Sobre a escolha do canal: "por enquanto simples: um canal pra todo mundo, configurado no .env".

O commit `850b301` cria a interface e a implementação `EmailCanal`, e o container do Laravel resolve `CanalLembrete` no `AppServiceProvider`. Depois vieram o canal `log` para desenvolvimento (`8e6ba6a`) e o canal de SMS ([ADR-008](ADR-008-sms-via-twilio-como-canal-dos-lembretes.md)).

## Consequências

### Positivas

- Em 2023, o WhatsApp entrou "como mais uma implementação do `CanalLembrete`, com uma cadeia que tenta o whatsapp e cai pro sms. quase não mexemos no job". Juliana resumiu: "a interface de 2020 se pagou" (#geral, 2023-09-12). Veja a [ADR-016](ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md).
- Em desenvolvimento e nos testes, qualquer canal pode usar o driver `log`, sem chamar o provedor real (`app/Lembretes/Canais/LogCanal.php`).

### Negativas

- O canal é o mesmo para todas as clínicas. A escolha por clínica, levantada pela Juliana, não foi implementada. No HEAD, a ordem dos canais é global em `config/lembretes.php`.
- A interface mudou quando o WhatsApp entrou: ganhou `aceita(Paciente)` (`16d93d2`), o que alterou todas as implementações.

## Needs Input

- Se a escolha de canal por clínica voltou a ser discutida depois de 2020.

## Evidências

- **Commits:** `850b301` (interface de canal para os lembretes), `8e6ba6a` (canal `log` em desenvolvimento), `16d93d2` (cadeia de canais com `aceita()`).
- **Arquivos:** `app/Lembretes/CanalLembrete.php`, `app/Lembretes/Canais/EmailCanal.php` (removido em `5b4aca3`), `app/Lembretes/Canais/LogCanal.php`, `app/Providers/AppServiceProvider.php`, `app/Mail/LembreteConsulta.php`.
- **Rastros:** [#arquitetura](../../contexto/slack/arquitetura.md), 2020-03-10; [#geral](../../contexto/slack/geral.md), 2023-09-12.
