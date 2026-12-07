# ADR-014: Criptografia por campo do CPF e das notas clínicas, com hash HMAC para a busca por CPF

- **Status:** Accepted
- **Data:** 2022-05-04
- **Decisores:** Rafael Lima e Helena Duarte, por orientação de Paula Mendes (DPO, consultoria externa). Juliana Prado na implementação.
- **Relações:** nenhuma

## Contexto e problema

Depois do incidente de 2022-04-12, o time passou a avaliar a unificação das bases das clínicas ([ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)) e consultou a DPO. A resposta, por e-mail em 2022-05-03, diz que unificar "não é proibido", mas "muda o nível de proteção que hoje vem 'de graça' pela separação". A pergunta era como proteger as notas clínicas (dado de saúde) e o CPF se a separação física deixasse de existir.

## Opções consideradas

1. **Confiar na criptografia de disco do banco gerenciado**, que já estava ativa na AWS.
2. **Criptografar na aplicação, campo a campo**, as notas clínicas e o CPF.

Para a busca por CPF, que a recepção usa "o tempo todo":

- a. pesquisar o próprio campo, o que não funciona com o CPF criptografado;
- b. guardar ao lado um **hash com chave** do CPF (uma "impressão digital"), com a chave fora do banco.

Para o momento da mudança:

- x. criptografar junto com a unificação, ou "criptografar depois";
- y. **criptografar antes, com os dados existentes já convertidos.**

## Decisão

Opções 2, b e y, como recomendou a DPO. Rafael aceitou por escrito em 2022-05-04: "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu".

- A opção 1 é insuficiente porque protege contra "alguém levar o disco ou um backup", mas "não protege contra acesso pela aplicação nem contra consultas", e com tudo numa base só "é exatamente esse cenário que precisamos reduzir" (DPO). A criptografia de disco "deve continuar".
- A opção x não é recomendada: "Não recomendo fazer as duas coisas ao mesmo tempo nem 'criptografar depois'" (DPO).

Implementação:

- cast `encrypted` do Laravel em `pacientes.cpf` e `agendamentos.notas_clinicas`, com o CPF virando `text` (`1be1d22`, 2022-05-10);
- coluna `cpf_hash` com HMAC-SHA256 e chave própria (`CPF_HASH_KEY`), usada na busca e na checagem de duplicidade (`98ff77d`);
- comando `pacientes:criptografar` para converter os dados existentes (`1896d92`), mais testes (`0b019de`).

A ata de 2022-05-20 registra que "os casts e o `cpf_hash` já estão em produção desde 17/05" e põe a criptografia como **condição** para a unificação.

## Consequências

### Positivas

- Quem consulta a tabela diretamente vê só texto cifrado no CPF e nas notas clínicas. Só a aplicação, com a chave, consegue ler.
- A busca exata por CPF continua funcionando pelo `cpf_hash`.
- A unificação das bases pôde começar com a proteção exigida pela DPO ([ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)).

### Negativas

- Não dá para fazer busca parcial ou por prefixo de CPF, nem consultar notas clínicas por SQL. Só a busca exata pelo hash.
- A leitura dos dados depende de duas chaves fora do banco: a chave da aplicação, usada pelo cast `encrypted`, e a `CPF_HASH_KEY`. Perder ou trocar uma delas exige reprocessar os dados.

## Needs Input

- Se o RIPD foi de fato atualizado depois da migração. A ata deixa a tarefa com o Rafael ("Avisar a Paula para atualizar o RIPD"), mas nenhuma fonte confirma.
- Onde e como as chaves são guardadas e giradas em produção.

## Evidências

- **Commits:** `1be1d22` (criptografia de CPF e notas clínicas), `98ff77d` (busca de paciente por CPF com hash), `1896d92` (comando para criptografar os dados existentes), `0b019de` (testes).
- **Arquivos:** `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`, `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`, `tests/Feature/CriptografiaTest.php`.
- **Rastros:** [e-mail da DPO de 2022-05-03 e resposta de 2022-05-04](../../contexto/emails/2022-05-03-dpo-criptografia.md); [ata de 2022-05-20](../../contexto/atas/2022-05-20-reuniao-tenancy.md), seção "Condição para a migração".
