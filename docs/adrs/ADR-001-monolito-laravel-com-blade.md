# ADR-001: Monólito Laravel com telas renderizadas no servidor (Blade)

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO), Juliana Prado (desenvolvedora), Helena Duarte (CEO)
- **Relações:** nenhuma

## Contexto e problema

Em abril de 2019 a Horalis precisava pôr um MVP em produção para três clínicas parceiras em **três meses**: agenda por profissional, cadastro de pacientes, marcação pela recepção, lembrete por e-mail e um relatório simples. A ata do kickoff registra que o prazo era "inegociável", porque a primeira mensalidade das parceiras começava a contar em julho. O time eram duas pessoas, Rafael e Juliana.

A pergunta era com que stack e em que forma construir o sistema.

## Opções consideradas

1. **Monólito em PHP com Laravel, telas renderizadas no servidor em Blade, sem front-end separado.**
2. **Back-end em Node com uma SPA em React.**

## Decisão

Opção 1. A ata do kickoff registra "**Decidido:** um monólito em PHP com Laravel, com as telas renderizadas no servidor em Blade. Sem front-end separado", pelos motivos:

- o time domina PHP e Laravel e já entregou projetos assim;
- com três meses de prazo, não há espaço para aprender uma stack nova nem para manter dois projetos (API + front);
- as telas do MVP são formulários e listagens, sem necessidade de interface muito dinâmica.

A opção 2 foi descartada porque "ninguém do time tem experiência real com essa combinação e o prazo do MVP não comporta a curva de aprendizado". Rafael ressalvou que poderia fazer sentido rever "se houver app ou front mais rico".

O código mostra a decisão no primeiro dia: `c5c258b` cria o projeto em Laravel 5.8 e `92b00f0` ("remove frontend do skeleton, vamos de blade puro") apaga `package.json`, `webpack.mix.js` e os componentes Vue do skeleton. Os dois commits são de 2019-04-01, um dia antes da reunião. O kickoff formalizou o que o CTO já tinha preparado.

## Consequências

### Positivas

- Um único projeto, um único deploy e uma única base de código para o time pequeno. O MVP entrou no ar para as três parceiras em 2019-07-01 (#arquitetura).
- O painel continua em Blade com um CSS simples (`public/css/painel.css`), sem build de JavaScript, como descreve o `docs/ARQUITETURA.md`.
- A estrutura sobreviveu às atualizações do framework feitas no próprio lugar (Laravel 5.8 → 6 → 8 → 9 → 10: `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`).

### Negativas

- Quando o app do paciente chegou, em 2021, foi preciso abrir uma API dentro do mesmo monólito ([ADR-009](ADR-009-api-rest-versionada-na-url-no-monolito.md)). O próprio kickoff já previa essa possibilidade.
- Tudo escala junto: painel, API, scheduler e worker são o mesmo código, com o mesmo ciclo de deploy.

## Needs Input

- O `docs/ARQUITETURA.md` (2019) lista como próximo passo "separar a agenda num microsserviço em 2020, quando o número de clínicas justificar". Nenhuma fonte registra se esse plano foi abandonado de propósito ou só não aconteceu. O HEAD continua um monólito.

## Evidências

- **Commits:** `c5c258b` (projeto inicial, Laravel 5.8), `92b00f0` (remove o front-end do skeleton), `5a498bb` (layout base do painel em Blade), `40d1dc9` (upgrade para Laravel 10 e PHP 8.2, ainda monólito).
- **Arquivos:** `composer.json`, `resources/views/layouts/painel.blade.php`, `public/css/painel.css`, `webpack.mix.js` (removido em `92b00f0`).
- **Rastros:** [ata do kickoff técnico de 2019-04-02](../../contexto/atas/2019-04-02-kickoff-tecnico.md), seção 2; [docs/ARQUITETURA.md](../ARQUITETURA.md), seção "Visão geral"; [#arquitetura](../../contexto/slack/arquitetura.md), 2019-07-01.
