# Organizador de Vida na Roça · ARA 5996

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5996/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5996/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Organizador de Vida na Roça logo">

**Lista de compras da cidade para a roça.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Lista de compras da cidade para a roça. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Tudo no seu lugar: talhões, registros e responsabilidades nomeados uma vez, e a estação para de começar com busca em cadernos.
- A semana na roça tem ritmo próprio: planeje idas à cidade, lista de compras e diário por estação, não por pressa.
- Progresso é informação, não pressão: uma semana de campo mais lenta é dado para o plano, e a estação dita o ritmo antes de qualquer prazo. Para decisões de animais, pragas, saúde ou emergência, procure profissional habilitado ou serviços de emergência.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre sua propriedade, animais, clientes ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:59960> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Itens a organizar (tarefas da semana na roça)** = `54.0`
- **Já organizados** = `13.5`
- **Organizados por semana** = `2.0`
- **Semanas disponíveis** = `10.0`

Saídas:

- **Falta organizar**: `40.5`
- **Necessário por semana**: `4.05`
- **Projeção de organizados**: `33.5`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara5996 demo
Life in the Countryside Organizer
{"agent": "ara5996", "name": "Life in the Countryside Organizer", "inputs": [54.0, 13.5, 2.0, 10.0], "result": [40.5, 4.05, 33.5, 25.0]}
$ ./bin/ara5996 calculate 54.0 13.5 2.0 10.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara5996","port":59960}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Sua propriedade, culturas, animais e notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho e não substitui agrônomo, veterinário ou serviços de emergência, não dá recomendação agronômica ou veterinária personalizada e não promete produtividade nem preço. Manejo animal, pragas, saúde e emergência são só educativos. A semana na roça tem ritmo próprio: planeje idas à cidade, lista de compras e diário por estação, não por pressa.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (59xx · Campo, Agricultura & Vida Rural).
