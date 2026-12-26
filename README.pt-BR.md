# Planejador de Caça ao Tesouro · ARA 4580

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4580/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4580/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Planejador de Caça ao Tesouro logo">

**Planejador local de caça ao tesouro com metas, tarefas, prazos e lembretes no aparelho.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Planejador local de caça ao tesouro com metas, tarefas, prazos e lembretes no aparelho. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Plano com prazo vira número semanal: o que falta dividido pelas semanas restantes. Ajuste o ritmo, não a diversão.
- Boa caça alterna pista difícil e fácil, termina onde todos se reúnem, e o tesouro é compartilhado ou não é tesouro.
- Progresso é informação, não pressão: uma semana mais lenta é dado para o plano, e a mesa é para as pessoas primeiro.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seus jogos ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:45800> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Caças ao tesouro planejadas** = `32.0`
- **Já feito** = `8.0`
- **Feito por semana** = `1.0`
- **Semanas do plano** = `7.0`

Saídas:

- **Falta fazer**: `24.0`
- **Necessário por semana**: `3.43`
- **Projeção no prazo**: `15.0`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara4580 demo
Treasure Hunt Planner
{"agent": "ara4580", "name": "Treasure Hunt Planner", "inputs": [32.0, 8.0, 1.0, 7.0], "result": [24.0, 3.43, 15.0, 25.0]}
$ ./bin/ara4580 calculate 32.0 8.0 1.0 7.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara4580","port":45800}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus dados de jogo nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem apostas e sem dinheiro real, sem contas e sem rastreamento. O conteúdo de dados e sorte ensina só probabilidade e nunca recomenda aposta. Boa caça alterna pista difícil e fácil, termina onde todos se reúnem, e o tesouro é compartilhado ou não é tesouro.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (45xx · Jogos de Tabuleiro, RPG & Jogos Analógicos).
