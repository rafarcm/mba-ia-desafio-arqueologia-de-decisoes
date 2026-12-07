# Arqueologia de Decisões: a Horalis reconstruída com IA

Este repositório é a minha entrega do desafio **"Arqueologia de Decisões: Reconstruindo o Porquê de um Legado com IA"**. O trabalho reconstrói as decisões arquiteturais da Horalis (2019 a 2025) e o retrato da arquitetura de hoje a partir de três fontes: o código, o histórico do git e os rastros (atas, e-mails, Slack, o documento de arquitetura de 2019 e o postmortem). A regra foi **não inventar nada**: o que as fontes não respondem está marcado como **Needs Input**.

O enunciado original está no [repositório base](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes) e no histórico deste fork (`git show 683762f:README.md`).

## Como navegar a entrega

| Parte | Onde | O que tem |
|-------|------|-----------|
| Índice das decisões | [docs/adrs/README.md](docs/adrs/README.md) | Lista das 16 ADRs com status e data, linha do tempo, grafo Mermaid das relações, lacunas (Needs Input), divergências e os 14 candidatos que **não** viraram ADR, com a justificativa pela regra dos 3 Es. |
| ADRs | [docs/adrs/ADR-001 … ADR-016](docs/adrs/) | Uma decisão por arquivo, em MADR e em português, com status, data, relações, opções, decisão, consequências e evidências (hash, arquivo e rastro). |
| HLD | [docs/HLD.md](docs/HLD.md) | A Horalis como está no HEAD: objetivo, arquitetura, componentes, fluxos, dados, interfaces, escalabilidade, segurança, observabilidade e 15 riscos. |
| C4 | [docs/c4/](docs/c4/) | `horalis-c1.puml` (contexto), `horalis-c2.puml` (containers) e `horalis-c3.puml` (componentes da aplicação Laravel), em C4-PlantUML. |
| Rascunho de trabalho | [docs/adrs/mapeamento.md](docs/adrs/mapeamento.md) | Ordem de leitura das fontes, candidatos e de onde cada um saiu, e pares "antes/depois" conferidos no código. |

**Ordem sugerida de leitura:**

1. [docs/adrs/README.md](docs/adrs/README.md): a linha do tempo dá o enredo em cinco minutos.
2. As ADRs na ordem. As substituídas (003, 004 e 005) explicam por que as vigentes existem.
3. [docs/HLD.md](docs/HLD.md), para o sistema de hoje e os riscos.
4. Os diagramas C4, do C1 ao C3.

Para conferir os diagramas: `java -jar plantuml.jar -checkonly "docs/c4/*.puml"`.

## Ferramentas de IA e o papel de cada uma

| Ferramenta | Papel |
|------------|-------|
| **Claude Code** (extensão do VS Code, modelo Claude Opus 5.5) | Ferramenta principal, com acesso ao terminal e aos arquivos. Leu os rastros e o `git log` completo, inspecionou diffs de commits específicos, conferiu o HEAD, redigiu as ADRs, o índice, o HLD, o C4 e este README, e escreveu o script de conferência de evidências. |
| Script Python de conferência (gerado pelo Claude Code, fora do repositório) | Reproduz os checks do avaliador em cada ADR: padrão de nome, numeração contínua e em ordem de data, status do curso, data AAAA-MM-DD, seções obrigatórias, `git cat-file -e` em cada hash citado e `git log main -- <caminho>` em cada caminho citado. |
| `git` (sem IA) | Fonte de verdade para datas, autores e conteúdo dos commits (`git log --name-status`, `git show <hash> -- <arquivo>`, `git log -S`). |
| PlantUML 1.2026.10 (sem IA) | Compilação dos três diagramas, rodada por mim no meu terminal com o mesmo `-checkonly` do avaliador. Terminou com código 0. |

Não usei os plugins de ADR e de C4 do marketplace do curso. O enunciado avisa que o gerador de ADRs traduz os status e a marcação Needs Input, muda o formato de data e não cita commits. Preferi dar ao Claude Code as regras do enunciado diretamente.

## Como organizei o trabalho

**1. Fontes, na ordem do enunciado.** Comecei pelo `contexto/LEIA-ME.md`, que avisa que o material é incompleto e que há decisões "que aparecem só depois de tomadas". Depois li as duas atas, o `docs/ARQUITETURA.md`, o canal #arquitetura, o postmortem, o e-mail da DPO e o #geral.

**2. Histórico completo.** Li os 163 commits em ordem cronológica e depois com `--name-status`, para saber quais arquivos cada um tocou. Nenhum commit tem corpo de mensagem: o porquê só existe nos rastros.

**3. Cruzamento.** Montei uma tabela de candidatos com o primeiro registro (discussão ou commit) e os commits de implementação de cada um ([mapeamento.md](docs/adrs/mapeamento.md)). Para cada afirmação de porquê, a pergunta era: qual trecho de qual fonte diz isso? Quando não havia trecho, a afirmação virava Needs Input.

**4. Triagem pela regra dos 3 Es.** Cada candidato passou pela regra: é estrutural, evidente e estável? Os que falharam foram para a lista de descartados do índice, com a evidência e o E que faltou.

**5. Escrita das ADRs.** Uma decisão por arquivo. Quando uma mensagem do Slack fechava duas decisões ao mesmo tempo, separei:

- "REST, /api/v1, Sanctum" virou a ADR-009 e a ADR-010;
- "anexos no S3" e "sessão no Redis" viraram a ADR-012 e a ADR-013;
- "SMS" e "interface de canal" viraram a ADR-008 e a ADR-007.

A data de cada ADR é a do rastro ou commit que registra a decisão, citado na própria ADR.

**6. Conferência das evidências.** Rodei o script de conferência depois de cada rodada de edição, até zerar os problemas.

**7. Estado atual.** Para o HLD e o C4, li o código do HEAD: rotas, kernels, middlewares, models, jobs, comandos, `config/*`, migrations, `docker-compose.yml`, Dockerfile e entrypoint. Comparei com o `docs/ARQUITETURA.md` para listar o que deixou de existir e não aparecer como atual: schema por clínica, disco local, sessão em arquivo, e-mail, mailhog, MinIO e VPS.

**8. Índice, C4 e este README,** derivados das ADRs e do HLD.

**9. Rodadas de revisão conduzidas por mim.** Com a primeira versão pronta, não aceitei o resultado direto. Fiz quatro rodadas de revisão, cada uma atacando um ponto em que a IA costuma errar:

- cobrar a fonte de cada porquê;
- questionar as escolhas de julgamento;
- compilar o C4 eu mesmo;
- conferir os riscos do HLD contra as linhas do código.

Em cada rodada, eu decidi o que ficava. As rodadas acharam mais dois erros da IA, os de número 5 e 6 abaixo. Também mudaram a justificativa do Sentry no índice e as evidências do risco R2 no HLD.

## Prompts

O trabalho teve duas fases.

- **Primeira fase:** um pedido amplo (Prompt 1) e as regras de investigação (Prompt 2) produziram a primeira versão completa.
- **Segunda fase:** revisões em rodadas (Prompts 3 a 5, mais a compilação do C4 por mim), em que eu escolhia o que atacar e decidia o que mudava. Pedi ao Claude Code que propusesse um roteiro de revisão focado nos pontos de maior risco para a avaliação. Aprovei as rodadas e mandei executá-las uma a uma, e a decisão de cada uma foi minha.

**Prompt 1: o pedido inicial ao Claude Code (escrito por mim).**

```text
Faça a leitura geral do projeto para entender a arquitetura atual, os históricos do git e de rastors incompletos, as decisões arquiteturais da Horalis e o retrato da arquitetura de hoje, sem inventar nada.
```

**Prompt 2: critérios de investigação, adaptados do enunciado.** O Claude Code seguiu estas regras durante todo o trabalho:

```text
Você vai reconstruir as decisões arquiteturais da Horalis sem inventar nada.
Fontes: código no HEAD, `git log` completo (leia também com --name-status e
use `git show <hash> -- <arquivo>` para confirmar o que cada commit mudou) e
os rastros em contexto/, docs/ARQUITETURA.md e docs/postmortems/.

Para cada decisão candidata:
1. Ache o primeiro registro (discussão ou commit) e o último commit que a
   implementa. A data da ADR tem que ser a de um commit ou rastro citado nela.
2. Toda afirmação de motivo, alternativa ou consequência precisa apontar o
   trecho da fonte. Se não houver trecho, escreva "Needs Input: <o que falta
   saber>" em vez de completar com algo plausível.
3. Se duas fontes discordam sobre o motivo, registre as duas, diga qual
   adotou e por quê.
4. Aplique a regra dos 3 Es (estrutural, evidente, estável). Experimentos
   revertidos, ferramentas de dev, upgrades, ajustes de parâmetro e correções
   de bug não viram ADR, nem como Rejected; vão para a lista de descartados.
5. Uma decisão por ADR. Se uma mensagem fecha duas decisões, separe.
6. Formato: MADR em português, nome ADR-NNN-titulo-em-kebab-case.md, status
   em inglês (Proposed, Accepted, Rejected, Deprecated, Superseded), relações
   com os termos supersedes/superseded by/amends/amended by/depends on/
   relates to e link. Substituição e emenda nas duas pontas.
7. Cite pelo menos um hash e um caminho por ADR, e confira cada um com
   `git cat-file -e` e `git log main -- <caminho>`. Não escreva entre crases
   nada com "/" que não seja um caminho do repositório.
O HLD e o C4 retratam só o HEAD: nada que deixou de existir aparece como atual.
```

**Prompt 3, rodada 1: cobrar a fonte de cada porquê.** Escolhi a ADR-013 por ser a mais curta e a mais próxima de "só uma configuração".

```text
Na ADR-013, cite o trecho exato da fonte (arquivo e data) para cada motivo,
alternativa e consequência. O que não tiver trecho deve virar Needs Input.
Depois me diga se essa decisão passa nos 3 Es ou se deveria ir para a lista
de descartados.
```

**Resultado:** dez afirmações tinham trecho de fonte, e uma não (erro 5). Decidi manter a ADR. Ela passa nos 3 Es, porque a escolha define onde fica o estado da aplicação, e isso vale mais do que o fato de ser uma linha de configuração.

**Prompt 4, rodada 2: questionar as escolhas de julgamento.**

```text
Faça o advogado do diabo: dê o melhor argumento para o Sentry virar ADR e
para a ADR-002 (PostgreSQL) sair. Com base só nas fontes, qual lado é mais
forte? Não altere nada até eu decidir.
```

**Minha decisão:** manter o Sentry fora e a ADR-002 dentro.

- O Sentry só aparece nas fontes em uso (postmortem e Slack de 2022), nunca como escolha.
- O PostgreSQL tem registro no kickoff, igual ao da VPS, e molda o sistema: `search_path`, RLS avaliado em 2022, bug do `now()` em UTC.

Pedi para reforçar no índice a justificativa do Sentry: a importância operacional que o postmortem mostra não substitui o registro de uma escolha.

**Rodada 3: compilar o C4 (feita por mim, sem prompt).** O download do PlantUML pelo agente foi bloqueado duas vezes pelo modo automático do Claude Code. Baixei o jar das releases oficiais e rodei no meu terminal:

```text
java -jar /tmp/plantuml.jar -checkonly "docs/c4/*.puml"   # código de saída: 0
```

**Prompt 5, rodada 4: conferir o HLD contra o código.**

```text
Mostre o arquivo e as linhas do código que sustentam os riscos R2 (papéis
não aplicados), R3 (tokens sem expiração) e R4 (TrustProxies). E confirme que
nada do HLD ou do C4 descreve algo que já não existe no HEAD.
```

**Resultado:**

- R2 e R3 se confirmaram linha a linha. O R2 ganhou evidências: a ausência de policies e a view que mostra notas clínicas a qualquer usuário.
- O R4 tinha uma imprecisão (erro 6).
- A busca por mecanismos extintos no HLD e no C4 só achou menções históricas ou negativas.

## Erros da IA que foram pegos, e como

**1. Classificar a remoção do canal de e-mail como decisão sem motivo.**

- **O erro:** na primeira passada pelo histórico, o commit `5b4aca3` ("remove canal de e-mail dos lembretes", 2023-12-05) entrou como candidato a ADR com Needs Input, porque nenhum rastro explica a remoção.
- **A evidência:** `git show ecca671 -- config/lembretes.php` mostra que o canal padrão já tinha passado de `email` para `sms` em 2020-03-16. `git show 5b4aca3^:config/lembretes.php` mostra que a cadeia desde `16d93d2` era só `['whatsapp', 'sms']`. O e-mail não era usado havia mais de três anos.
- **A correção:** o commit foi reclassificado como limpeza de código morto, sem escolha nova, e foi para a lista de descartados do índice. A decisão real está nas ADR-008 e ADR-016.

**2. Escolher a ADR errada para ocupar a última vaga.**

- **O erro:** o primeiro conjunto tinha uma ADR "Anexos no disco local do servidor" e deixava de fora a hospedagem em VPS.
- **A evidência:** ao reler o kickoff, a VPS aparece como escolha registrada de stack ("Hospedagem: uma VPS contratada pelo Rafael; ele cuida do servidor e dos backups") e foi substituída pela AWS. Já o disco local só existe como implementação (`33e9bfb`) e descrição (`docs/ARQUITETURA.md`), sem nenhum registro de que tenha havido uma escolha. Pela regra dos 3 Es, ele falha em "evidente".
- **A correção:** a ADR do disco local saiu, e o tema virou contexto da ADR-012 e item da lista de descartados. Entrou a ADR-004 (VPS, Superseded), com o par `supersedes`/`superseded by` registrado na ADR-011. As ADRs seguintes foram renumeradas para manter a ordem por data.

**3. Nomes de pacote e de imagem escritos como se fossem caminhos.**

- **O erro:** as ADRs citavam `tymon/jwt-auth` e `adobe/s3mock` entre crases.
- **A evidência:** o script de conferência acusou "caminho não existe" nos dois, porque `git log main -- tymon/jwt-auth` volta vazio. O avaliador extrai caminhos citados e faria o mesmo. Na mesma revisão, `storage_path('app/anexos')` e o padrão de chave do S3 foram reescritos antes de causarem o mesmo problema.
- **A correção:** os trechos foram reescritos sem barra ("o pacote jwt-auth, do mantenedor tymon"; "o S3Mock, da Adobe"). O script voltou a zero problemas.

**4. Um link para outra ADR nos metadados, sem termo de relação.**

- **O erro:** os metadados das ADR-001 e ADR-014 diziam "nenhuma (a ADR-0xx depende desta)", com link.
- **A evidência:** o critério exige que toda relação nos metadados apareça no diagrama, e vice-versa. Um link sem termo do curso nos metadados seria lido como relação que não existe no grafo.
- **A correção:** os metadados passaram a dizer só "nenhuma". As dependências ficam declaradas no lado dependente, e o grafo do índice tem exatamente as 13 relações declaradas.

**5. Uma consequência deduzida, escrita como se viesse das fontes.** Achado na rodada 1.

- **O erro:** a ADR-013 dizia que "uma indisponibilidade do Redis afeta login e lembretes juntos".
- **A evidência:** ao cobrar o trecho de cada afirmação, as outras dez apontaram para `docs/ARQUITETURA.md` (linha 59), para o #arquitetura de 2021-08-10 e 2021-08-18, para o commit `4e96d46` ou para o README em `dafd64b`. Essa não tinha fonte nenhuma: era dedução da IA. E o enunciado pede que as ADRs registrem só o que foi decidido, com riscos no HLD.
- **A correção:** a frase saiu da ADR. No lugar, ela diz que as fontes não registram consequência operacional e remete ao risco R6 do HLD, onde a análise já estava.

**6. Efeito de risco atribuído ao componente errado.** Achado na rodada 4.

- **O erro:** o risco R4 do HLD (`TrustProxies` nulo) dizia que o limite por IP "da API e do login" seria afetado.
- **A evidência:** o `routes/web.php` mostra que o login do painel não tem limite nenhum, porque o grupo `guest` não tem `throttle`; esse é justamente o risco R5. O limite por IP que existe é o do grupo `api` (`app/Providers/RouteServiceProvider.php`). Ele vale para o `POST /api/v1/auth/token`, chamado sem usuário autenticado.
- **A correção:** o R4 foi reescrito para dizer que o efeito é sobre URLs e redirecionamentos gerados e sobre o limite por IP da API, inclusive na emissão de token, e passou a remeter ao R5.

**Armadilhas das fontes, conferidas antes de escrever:**

- O Slack diz que o S3 local de desenvolvimento é MinIO. O HEAD usa S3Mock, desde `23ac85a`.
- O Slack de 2021 diz que a API identifica a clínica pelo header `X-Clinica`. Isso mudou em `9356b12`.
- O `TrustProxies` configurado para o balanceador em `69b2887` voltou a nulo no upgrade `40d1dc9`. Está registrado como risco R4 no HLD.
- O `docs/ARQUITETURA.md` descreve 2019 como atual. Está registrado como risco R14.

## O que ficou em aberto (Needs Input)

Os pontos que só quem viveu a história pode responder estão marcados nas ADRs e resumidos no [índice](docs/adrs/README.md#needs-input-e-divergências). Os principais:

- por que a Horalis migrou para a AWS, e quem decidiu (ADR-011);
- por que PostgreSQL e por que uma VPS (ADR-002 e ADR-004);
- como foi o piloto de WhatsApp e por que o aceite é exigido (ADR-016);
- se a revisão obrigatória de consultas fora do escopo de tenant é feita de algum jeito verificável (ADR-015).

## Restrições respeitadas

Tudo o que mudou está em `docs/adrs/`, `docs/HLD.md`, `docs/c4/` e neste `README.md`. Código, configuração, testes e rastros ficaram intactos. Problemas encontrados no código, como os papéis não aplicados, os tokens sem expiração e o `TrustProxies` nulo, estão registrados na seção de riscos do HLD, não corrigidos. O histórico do repositório base não foi reescrito, e todo hash citado existe nele.
