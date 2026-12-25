---
description: "Arquitectura del firmware de STRIDE: capas, patrones, subsistemas, tareas FreeRTOS y plugins."
---

# 🧠 Arquitectura del código

STRIDE es el firmware base de un **dispositivo IoT modular** desarrollado como **Trabajo de Fin de Grado (TFG)** sobre **ESP-IDF** y **ESP32**. Su objetivo es ofrecer una alternativa **versátil y reconfigurable** a los dispositivos IoT comerciales: el núcleo central integra **WiFi (AP+STA), un servidor HTTP, pantalla TFT, lector de tarjeta SD y un bus I2C de expansión**, y delega la lógica de usuario a **scripts `.str`** escritos en un **DSL propio** que se interpretan en el dispositivo.

La pieza clave de la arquitectura es que añadir hardware, endpoints, vistas o comandos del DSL **no requiere tocar el núcleo**: cada extensión vive en un módulo aislado y se conecta al sistema a través de un puñado de patrones bien definidos.

El sistema se organiza en **capas**, cada una con una responsabilidad clara y con dependencias **solo hacia abajo**:

```
                  ┌──────────────────────────────────────────────┐
                  │  main.cc  (app_main, bootstrap, FreeRTOS)    │
                  └──────────────────────────────────────────────┘
                                       │
        ┌──────────────────────────────┼──────────────────────────────┐
        ▼                              ▼                              ▼
 ┌──────────────┐             ┌──────────────┐              ┌──────────────────┐
 │   tasks/     │             │   brain/     │              │   handler/       │
 │ FreeRTOS     │ ──────────► │ Subsistemas  │ ◄──────────  │ Endpoints HTTP   │
 │ (loops)      │             │ (Network,    │              │ (Ping, Root,     │
 │              │             │  Server,     │              │  Editor, Wifi…)  │
 │              │             │  Display,    │              │                  │
 │              │             │  Interpreter)│              │                  │
 └──────────────┘             └──────────────┘              └──────────────────┘
        │                            │                              │
        └─────────────┬──────────────┴──────────────┬───────────────┘
                      ▼                             ▼
              ┌──────────────────┐         ┌────────────────────┐
              │   blackboard.hpp │         │    core/plugin/    │
              │ (estado global + │         │  io · observer ·   │
              │   observables)   │         │  logger · locator  │
              └──────────────────┘         │       · lang       │
                                           └────────────────────┘
```

## Patrones transversales

Toda la arquitectura se apoya en **cinco patrones** que conviene entender antes de tocar código:

| Patrón | Dónde vive | Para qué sirve |
|---|---|---|
| **Blackboard** | [core/src/blackboard.hpp](https://github.com/Larzt/tfg/blob/main/core/src/blackboard.hpp) | Estructura `static` con la configuración y el estado global del dispositivo (pines, puertos, IPs, modo actual…). Cualquier capa puede leerla. |
| **Observable** | [stride_observer.hpp](https://github.com/Larzt/tfg/blob/main/core/plugin/observer/include/stride_observer.hpp) | `StrideObservable<T>` envuelve un valor y notifica a sus subscriptores cuando cambia. Es la forma estándar de comunicar cambios de estado entre tareas (p. ej. `Blackboard::CurrentServerMode`). |
| **Service Locator** | [stride_locator.hpp](https://github.com/Larzt/tfg/blob/main/core/plugin/locator/include/stride_locator.hpp) | Registro tipado de servicios (`StrideLocator::Register<T>` / `Get<T>`). Evita pasar punteros a mano entre subsistemas. |
| **Handler (HTTP)** | [handler.hpp](https://github.com/Larzt/tfg/blob/main/core/src/handler/include/handler.hpp) | Interfaz común para endpoints HTTP. Cada `Handler` expone uno o varios `httpd_uri_t*` y el `Server` los registra automáticamente. |
| **Logger por subsistema** | [stride_logger.hpp](https://github.com/Larzt/tfg/blob/main/core/plugin/logger/include/stride_logger.hpp) | `StrideLogger::Log(StrideSubsystem::X, …)` produce logs con un tag estable por área (Network, Server, Interpreter…). |

## Subsistemas (`core/src/brain/`)

- **[network/](https://github.com/Larzt/tfg/tree/main/core/src/brain/network)** — Inicializa WiFi (modo AP + STA), persiste credenciales en NVS, controla el LED de red.
- **[server/](https://github.com/Larzt/tfg/tree/main/core/src/brain/server)** — Servidor HTTP. Mantiene la lista de `Handler`s y los registra en `httpd`. La función `load_handlers()` decide qué endpoints están activos según `Blackboard::CurrentServerMode` (Developer vs Production).
- **[display/](https://github.com/Larzt/tfg/tree/main/core/src/brain/display)** — Pantalla TFT (LovyanGFX) gestionada con una **máquina de estados** (`DisplayBaseState`: `Startup`, `Main`, `View`, `Running`). El singleton `Display::Instance()` posee el TFT y el estado activo; las transiciones se hacen con `Display::transition_to(...)`.
- **[interpreter/](https://github.com/Larzt/tfg/tree/main/core/src/brain/interpreter)** — Intérprete del DSL `.str`. Singleton *tree-walking* que recorre el AST producido por el parser de `lang` y ejecuta las sentencias sobre el hardware (LEDs, botones, buzzer, expansor, I2C). Registra los bloques `when`/`every` como *handlers* y, al acabar el flujo secuencial, entra en un bucle de despacho de eventos.
- **[expander/](https://github.com/Larzt/tfg/tree/main/core/src/brain/expander)** — Bus I2C maestro para los módulos expansores. La abstracción de pin lógico del expansor PCF8574 (`pin <nombre> on expander <n>` en el DSL) vive en [tasks/expander_task.cc](https://github.com/Larzt/tfg/blob/main/core/src/tasks/expander_task.cc); el intérprete los expone como dispositivos normales en su registro unificado (`turn`/`toggle`/lectura).
- **[bus/](https://github.com/Larzt/tfg/tree/main/core/src/brain/bus)** — Constantes y `spi_sd_init()` para SD y TFT.
- **[apps/](https://github.com/Larzt/tfg/tree/main/core/src/brain/apps)** — `AppManager` escanea la SD y mantiene la lista de programas disponibles.

## Tareas FreeRTOS (`core/src/tasks/`)

`app_main` ([core/src/main.cc:38](https://github.com/Larzt/tfg/blob/main/core/src/main.cc#L38)) crea las tareas y las **fija a un core concreto**:

- **Core 0** — sistema, WiFi, HTTP, monitorización: `hear_server_mode_button_task`, `open_card_task`.
- **Core 1** — UI y cómputo: `hear_program_selected_file_button_task`, `read_card_task` (intérprete), `display_task` (dueño del bus SPI2 del TFT).

!!! warning "Importante"

    Cualquier tarea que dibuje en el TFT o llame a `Display::transition_to(...)` **debe correr en el Core 1**, porque comparte la propiedad del bus SPI con `display_task`.

## Plugins (`core/plugin/`)

Cada plugin es un **componente IDF independiente** con su propio `CMakeLists.txt`. Esto los hace reusables y testeables aislados:

- **io/** — Drivers de periféricos heredados de `StrideBase` (`StrideLed`, `StrideButton`, `StrideBuzzer`). Encapsulan la API de GPIO de ESP-IDF.
- **observer/** — Plantillas `StrideObservable<T>` y `StrideSubscription` (RAII).
- **logger/** — Logger con enumerado `StrideSubsystem`.
- **locator/** — Mapa `type_index → void*` para inyección de servicios.
- **lang/** — Lenguaje del DSL: lexer (`lang::lex()`) y parser (`lang::parse()` → AST `lang::Program` + lista de errores con línea). C++ puro sin dependencias de ESP-IDF, por eso se testea en PC.

## DSL `.str` y archivos en SD

El usuario final no programa C++: escribe scripts `.str` que se almacenan en la SD y se editan vía la web (`/editor`, `/view`, `/browser`). El flujo es: `AppManager` escanea la SD → la pantalla muestra los programas → al seleccionar uno, `read_card_task` lee el archivo completo, lo parsea con `lang::parse()` y, si no hay errores, lo ejecuta con `Interpreter`. Si hay errores de sintaxis, se listan con su línea en el log y el programa no se ejecuta (el endpoint `/save` hace la misma validación al guardar). La referencia del lenguaje está en [docs/dsl.md](dsl.md).
