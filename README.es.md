# Dron y foto aérea · Estimador de almacenamiento · ARA 3592

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Estima tarjetas y copias para fotogramas aéreos: gigabytes, carga por tarjeta y total del archivo.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Estima tarjetas y copias para fotogramas aéreos: gigabytes, carga por tarjeta y total del archivo. La demo es offline y determinista: misma entrada, misma salida, siempre.

- El tamaño en GB es fotogramas por MB: sin misterio, solo multiplicación.
- Dos tarjetas y dos copias son un mínimo, no un lujo, para fotogramas irremplazables.
- Formatea las tarjetas en la cámara que las usará, tras verificar la copia.
- Tus fotos se quedan en tu máquina aquí: nada se sube, nunca.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:35920> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Fotogramas / fotos** = `120.0`
- **MB por fotograma** = `20.0`
- **Tarjetas** = `2.0`
- **Copias de seguridad** = `2.0`

Salidas:

- **Tamaño total (GB)**: `2.4`
- **GB por tarjeta**: `1.2`
- **Fotogramas por tarjeta de 64 GB**: `3200.0`
- **Total del archivo con copias (GB)**: `7.2`

```console
$ ./bin/ara3592 demo
Drone & Aerial Photo Storage Estimator
{"agent": "ara3592", "name": "Drone & Aerial Photo Storage Estimator", "inputs": [120.0, 20.0, 2.0, 2.0], "result": [2.4, 1.2, 3200.0, 7.2]}
$ ./bin/ara3592 calculate 120.0 20.0 2.0 2.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3592","port":35920}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Ayuda de planificación, no fotómetro: la matemática de exposición es exacta para el modelo (EV, pasos, pares equivalentes), pero la escena real, la medición y el gusto deciden el fotograma. Almacenamiento e impresión son estimaciones: verifica copias e impresiones de prueba. Tus fotos nunca salen de esta máquina.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (35xx · Photography, Light & Image).
