---
description: "Cómo se organiza el repositorio de STRIDE: componente principal, plugins, dependencias y tests."
---

# 🗂️ Estructura del repositorio

```
.
├── CMakeLists.txt           # Proyecto ESP-IDF (declara los EXTRA_COMPONENT_DIRS)
├── partitions.csv           # Tabla de particiones de la flash
├── sdkconfig*               # Configuración de ESP-IDF
└── core/
    ├── src/                 # Componente principal: lógica del dispositivo
    │   ├── main.cc          # app_main(): bootstrap y creación de tareas FreeRTOS
    │   ├── blackboard.hpp   # Estado global compartido (config + observables)
    │   ├── brain/           # Subsistemas centrales (network, server, display, …)
    │   ├── handler/         # Endpoints HTTP (uno por archivo)
    │   ├── tasks/           # Funciones de tarea FreeRTOS
    │   ├── types/           # Enums y tipos compartidos
    │   └── utils/           # Helpers (parse, timer, sink, hexer)
    ├── plugin/              # Componentes reutilizables (cada uno es un IDF component)
    │   ├── io/              # Drivers de periféricos: LED, botón, buzzer (StrideBase)
    │   ├── lang/            # Lexer + parser (AST) del DSL .str
    │   ├── logger/          # Logger por subsistema
    │   ├── observer/        # StrideObservable / StrideSubscription
    │   └── locator/         # Service locator tipado
    ├── external/            # Dependencias vendored (LovyanGFX)
    └── tests/               # Tests unitarios sobre PC
```

`core/src/CMakeLists.txt` registra `core/src` como **componente principal** y declara como dependencias (`REQUIRES`) los plugins (`logger`, `io`, `observer`, `lang`, `locator`). El `CMakeLists.txt` raíz expone los tres directorios de componentes (`core/src`, `core/external`, `core/plugin`) vía `EXTRA_COMPONENT_DIRS`.
