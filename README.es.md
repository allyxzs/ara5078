# Guía de Fanzines Ilustrados · ARA 5078

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5078/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5078/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Guía de Fanzines Ilustrados logo">

**Guía interactiva de fanzines ilustrados con orientación educativa, mitos y verdades y preguntas frecuentes.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Guía interactiva de fanzines ilustrados con orientación educativa, mitos y verdades y preguntas frecuentes. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Enseña el primer paso dibujable, no toda la película: quien llega aprende terminando una viñeta bien hecha, con la guía abierta junto a la mesa.
- El fanzine es libertad de fotocopiadora: dobla una maqueta primero, deja márgenes seguros para la grapadora e intercambia copias acreditando a cada colaborador.
- El progreso es información, no presión: una semana de dibujo más lenta es un dato para el plan, y el descanso de manos, ojos y espalda va antes que la prisa por el plazo.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tus páginas, escenas, referencias o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:50780> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Temas por aprender (ediciones de fanzines)** = `22.0`
- **Temas ya cubiertos** = `5.5`
- **Temas por semana** = `1.0`
- **Semanas de estudio** = `6.0`

Salidas:

- **Temas restantes**: `16.5`
- **Necesario por semana**: `2.75`
- **Proyección de cubiertos**: `11.5`
- **Progreso hasta aquí (%)**: `25.0`

```console
$ ./bin/ara5078 demo
Illustrated Fanzines Guide
{"agent": "ara5078", "name": "Illustrated Fanzines Guide", "inputs": [22.0, 5.5, 1.0, 6.0], "result": [16.5, 2.75, 11.5, 25.0]}
$ ./bin/ara5078 calculate 22.0 5.5 1.0 6.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara5078","port":50780}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus páginas, escenas y notas nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo, y obras protegidas solo en fragmentos cortos con crédito, sin redistribuir. Respeta los derechos de autor: obras protegidas solo en fragmentos cortos con crédito, sin redistribuir; dibuja y publica obra tuya o licenciada para ti. El fanzine es libertad de fotocopiadora: dobla una maqueta primero, deja márgenes seguros para la grapadora e intercambia copias acreditando a cada colaborador.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (50xx · Animación, Cómics e Ilustración).
