# 🎨 ARA 6133 · Guia · Hobbies Criativos

[![CI](https://github.com/allyxzs/ara6133/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6133/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara6133/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara6133/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara6133/)

## Sobre
Agent local-first e trilíngue de lazer para **Hobbies Criativos** no papel de **Guia**. **Função:** Técnicas para começar um hobby novo. Orientações amigáveis, boas práticas e perguntas frequentes.

- 🎨 Técnicas para começar um hobby novo
- 🎨 Hobbies Criativos: comece simples, depois adicione equipamentos e distância
- 🎨 Confira antes o tempo, horários e regras locais
- 🎨 Deixe espaço no plano para descanso e surpresas

## Print
![ARA 6133 screenshot](docs/screenshot.png)

## Demonstração
![ARA 6133 demo](docs/demo.gif)

## Como usar
Abra a página ao vivo, escolha English, Português ou Español (a escolha fica salva) e use as ferramentas da página. Suas entradas são salvas automaticamente neste navegador — dados de viagem, localização, fotos e família nunca saem deste aparelho.

## Privacidade e limites
Privado por desenho: dados de viagem, localização, fotos e família nunca saem deste aparelho. Sem contas e sem rastreamento — tudo fica salvo só no seu navegador (localStorage). Ferramenta educativa de lazer: confira sempre previsões oficiais de tempo e maré, regras do parque e orientações de segurança antes de ir, e respeite as regras locais e a natureza.

## Desenvolvimento
Crystal is the primary language: the tested core lives in `src/ara6133.cr` with specs in `spec/ara6133_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
