# 🏫 ARA 5774 · Curador · Archivos Escolares

[![CI](https://github.com/allyxzs/ara5774/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5774/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5774/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5774/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5774/)

## Acerca de
Agente local-first y trilingüe para **Archivos Escolares** en el rol de **Curador**. Explora tradiciones, etiqueta e ideas económicas.

- 🏫 Fundamentos de archivos escolares
- 🏫 Plan semanal de archivos escolares
- 🏫 Lista de verificación de archivos escolares
- 🏫 Notas de archivos escolares

## Captura
![ARA 5774 screenshot](docs/screenshot.png)

## Demostración
![ARA 5774 demo](docs/demo.gif)

## Cómo usar
Abre la página en vivo, elige English, Português o Español (la elección se guarda) y usa las herramientas de la página. Tus entradas se guardan automáticamente en este navegador.

## Privacidad y límites
Todo funciona localmente: los datos quedan en tu navegador (localStorage), sin cuentas y sin rastreo. Herramienta educativa: guarda los originales y respeta la privacidad y los derechos sobre archivos familiares.

## Desarrollo
Crystal is the primary language: the tested core lives in `src/ara5774.cr` with specs in `spec/ara5774_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
