# ADR-012: Anexos no Amazon S3, com download por URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima, com Thiago Fonseca e Juliana Prado na execução
- **Relações:**
  - depends on [ADR-011](ADR-011-migracao-da-hospedagem-da-vps-para-a-aws.md)

## Contexto e problema

Em 2021-08-09, Thiago pôs uma segunda instância da aplicação atrás do balanceador. No dia seguinte, uma clínica relatou que "o anexo sumiu": o exame enviado de manhã dava 404, uma vez sim, outra não. A causa: os anexos ficavam no disco local de cada servidor, então o upload caía numa instância e o download na outra. A segunda instância foi retirada até a correção (#arquitetura, 2021-08-10).

Esse armazenamento vinha do MVP. O commit `33e9bfb` (2019-06-07) criou o disco `anexos` no `config/filesystems.php`, apontando para uma pasta dentro de `storage/app`, e o `docs/ARQUITETURA.md` registra que o download passava pela aplicação, "que confere o login antes de entregar o arquivo". Não há registro de discussão sobre essa escolha. Por isso ela não tem ADR própria, e entra aqui como contexto. Veja a seção de candidatos do [índice](README.md).

## Opções consideradas

- **Voltar a uma instância só**: feito como medida temporária, não como solução.
- **Armazenamento de objetos (S3), com download por URL pré-assinada**: a opção escolhida.
- **Needs Input:** nenhuma fonte registra outras alternativas, por exemplo um sistema de arquivos compartilhado entre as instâncias.

## Decisão

Rafael, em 2021-08-10: "anexos vão pro S3. download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos. o arquivo nunca fica público".

- **Infraestrutura** (Thiago): bucket com bloqueio de acesso público e criptografia, e uma role da aplicação "só com put/get nele".
- **Código** (Juliana, `1eec607`): a classe `ArmazenamentoAnexos` grava cada arquivo com uma chave separada por clínica e por agendamento, com nome aleatório (UUID), e gera a URL temporária. No HEAD a validade é de 10 minutos (`VALIDADE_MINUTOS`).
- **Desenvolvimento** (`72295a3`): um S3 local no docker-compose, que era MinIO em 2021. Em 2025 virou o S3Mock, da Adobe (`23ac85a`).
- **Migração** (`220dd2e`): o comando `anexos:migrar-para-s3` copiou cerca de 41 mil arquivos. Os originais foram apagados em 2021-08-19, depois de conferidas as contagens, e o comando foi removido em `d7a7363`.

## Consequências

### Positivas

- Os anexos não dependem mais da instância que atendeu o upload. Desde 2021-08-18 há duas instâncias de volta no balanceador, com upload e download testados alternando instâncias (#arquitetura).
- O arquivo nunca fica público. Ele só é entregue por uma URL assinada, de validade curta, gerada depois que a aplicação confere o login e a clínica.

### Negativas

- Os anexos dependem de um serviço da AWS ([ADR-011](ADR-011-migracao-da-hospedagem-da-vps-para-a-aws.md)), e o desenvolvimento local precisa de um emulador de S3.
- Durante a validade, a URL pré-assinada dá acesso a quem a tiver, sem login.
- A troca exigiu ajustes posteriores: o content-type dos anexos (`6ac7756`) e a atualização para o Flysystem 3 (`d83fcc2`).

## Evidências

- **Commits:** `33e9bfb` (anexos no disco local, estado anterior), `72295a3` (disco S3 e serviço S3 local no compose), `1eec607` (anexos no S3 com URL temporária), `220dd2e` (comando para migrar os anexos locais), `6ac7756` (content-type), `d7a7363` (remove os comandos de migração já executados), `23ac85a` (bucket criado na subida do S3 local).
- **Arquivos:** `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `app/Console/Commands/MigrarAnexosParaS3.php`, `docker-compose.yml`.
- **Rastros:** [#arquitetura](../../contexto/slack/arquitetura.md), 2021-08-10 a 2021-08-19; [docs/ARQUITETURA.md](../ARQUITETURA.md), seção "Anexos".
