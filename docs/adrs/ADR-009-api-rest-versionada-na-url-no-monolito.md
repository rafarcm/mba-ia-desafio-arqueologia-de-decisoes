# ADR-009: API REST versionada na URL, dentro do monólito, para o app do paciente

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira, com Marcos Teixeira na discussão
- **Relações:**
  - depends on [ADR-001](ADR-001-monolito-laravel-com-blade.md)

## Contexto e problema

Em fevereiro de 2021, Rafael e Beatriz fecharam o escopo da primeira versão do app do paciente: ver horários livres, marcar, ver os agendamentos e cancelar. Até então tudo era Blade ([ADR-001](ADR-001-monolito-laravel-com-blade.md)), e o app precisava de uma API.

Beatriz trouxe a restrição principal: "app de loja não dá pra forçar atualização, tem paciente que vai ficar meses com a versão velha instalada", então "a gente não pode quebrar contrato" (#arquitetura, 2021-02-17).

## Opções consideradas

1. **REST com a versão na URL** (prefixo `v1` nas rotas da API).
2. **REST com a versão num header**, que Marcos achou "mais correto".

Sobre onde a API mora, Rafael afirmou: "a api mora no mesmo monolito, em routes/api.php". Nenhuma outra opção foi discutida.

## Decisão

Opção 1. Beatriz: "na URL é mais fácil de enxergar no log e de rotear. e no app é só a base url". Rafael: "vai de URL. simples". Resumo: "REST, /api/v1". Se o contrato precisar mudar muito, ele "vira /api/v2 e a v1 continua viva até o pessoal atualizar".

A API foi construída de 2021-03-02 a 2021-03-23 (`4381c6b` a `4f09b9c`), em `routes/api.php` e nos controllers de `app/Http/Controllers/Api/V1`, e entrou em produção em 2021-03-24.

## Divergência entre fontes

O `docs/ARQUITETURA.md` (2019) lista como próximo passo um "App do paciente em React Native, consumindo uma API GraphQL". A discussão de 2021 decide por REST e não menciona GraphQL. **Fonte adotada:** a discussão de 2021 no #arquitetura, porque é posterior, registra a decisão de quem construiu a API e é o que o código implementa (`routes/api.php`). O documento de 2019 traz um plano, não uma decisão. **Needs Input:** se GraphQL chegou a ser avaliado e por que foi deixado de lado.

## Consequências

### Positivas

- O app 3.0 continuou usando a `v1`, sem precisar de uma `v2` (#arquitetura, 2023-08-01). O upgrade para Laravel 10 não mudou nada para fora (#arquitetura, 2023-07-05).
- Um único deploy e o mesmo modelo de dados atendem o painel e a API.

### Negativas

- O contrato da `v1` precisa ficar compatível enquanto houver app antigo instalado. As mudanças desde 2021 foram aditivas: paginação (`1cd87ff`), dados do profissional e do serviço (`5da94bb`), convênio (`bc6e413`), reagendamento (`09c6423`).
- O contrato foi documentado fora do repositório, num workspace do Postman. O link no README chegou a apontar para um workspace antigo (#arquitetura, 2021-02-22 e 2022-01-19).

## Needs Input

- Se uma API separada do monólito chegou a ser considerada.

## Evidências

- **Commits:** `4381c6b` (instala o Sanctum e as rotas da API), `e75f608` (login do paciente por token), `c1f87bc` (horários livres), `5d1b376` (agendamentos do paciente), `b267361` (cancelamento pelo app), `4f09b9c` (testes da v1), `09c6423` (reagendamento pelo app).
- **Arquivos:** `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Controllers/Api/V1/HorarioController.php`, `app/Http/Resources/AgendamentoResource.php`.
- **Rastros:** [#arquitetura](../../contexto/slack/arquitetura.md), 2021-02-17, 2021-02-22, 2021-03-24, 2022-01-19, 2023-07-05 e 2023-08-01; [docs/ARQUITETURA.md](../ARQUITETURA.md), seção "Próximos passos".
