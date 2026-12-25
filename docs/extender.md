---
description: "Recetas para ampliar STRIDE: endpoints HTTP, tareas, periféricos, pantallas y comandos del DSL."
---

# ➕ Cómo añadir código nuevo

A continuación, las recetas más habituales. Todas siguen un mismo principio: **localiza la capa adecuada y respeta sus patrones** en lugar de añadir lógica al núcleo.

## 1. Añadir un endpoint HTTP

Crea un nuevo `Handler` siguiendo el patrón de [ping.hpp](https://github.com/Larzt/tfg/blob/main/core/src/handler/include/ping.hpp) / [ping.cc](https://github.com/Larzt/tfg/blob/main/core/src/handler/ping.cc).

1. **`core/src/handler/include/<nombre>.hpp`** — hereda de `Handler`, expón `uris()` y declara un handler estático `static esp_err_t handler(httpd_req_t *req)`.
2. **`core/src/handler/<nombre>.cc`** — implementa el constructor (rellena el `httpd_uri_t` con `.uri`, `.method`, `.handler` y `.user_ctx = this`) y la función estática (recupera `this` desde `req->user_ctx`).
3. **Regístralo** en `Server::load_handlers()` ([server.cc:79](https://github.com/Larzt/tfg/blob/main/core/src/brain/server/server.cc#L79)) con `this->add_handler(new MiHandler());`. Si el endpoint solo debe existir en modo desarrollador, mételo dentro del `if (Blackboard::CurrentServerMode.get() == ServerMode::Developer)`.
4. **Aumenta `Blackboard::MaxHandlers`** si te quedas sin slots (`config.max_uri_handlers`).

No hace falta tocar el `CMakeLists.txt`: el `file(GLOB_RECURSE ...)` de [core/src/CMakeLists.txt](https://github.com/Larzt/tfg/blob/main/core/src/CMakeLists.txt) recoge los `.cc` nuevos automáticamente.

## 2. Añadir una tarea FreeRTOS

1. **`core/src/tasks/include/mi_task.hpp`** — declara la firma `void mi_task(void *pvParameters);`.
2. **`core/src/tasks/mi_task.cc`** — implementa el bucle. Usa `vTaskDelay(pdMS_TO_TICKS(...))` para ceder CPU y `StrideLogger::Log(...)` para trazas.
3. **Lánzala desde `app_main`** ([core/src/main.cc](https://github.com/Larzt/tfg/blob/main/core/src/main.cc)) con `xTaskCreatePinnedToCore(...)`, eligiendo el core según la regla anterior (UI/TFT → core 1, resto → core 0). Dimensiona el stack en base a las tareas existentes (4–8 KiB es lo habitual).
4. Si la tarea reacciona a un cambio de estado, **suscríbete a un observable del Blackboard** en vez de hacer polling: `Blackboard::CurrentServerMode.subscribe([](auto& m){ ... });`.

## 3. Añadir un nuevo periférico (LED, sensor, etc.)

Los drivers viven en [core/plugin/io/](https://github.com/Larzt/tfg/tree/main/core/plugin/io) y todos derivan de [StrideBase](https://github.com/Larzt/tfg/blob/main/core/plugin/io/include/stride_base.hpp).

1. Crea `stride_<dispositivo>.hpp` en `core/plugin/io/include/` heredando de `StrideBase`, implementa `start()` y la API pública del periférico (`on/off/toggle/set/get` o equivalente).
2. Crea `stride_<dispositivo>.cc` en `core/plugin/io/`.
3. El `file(GLOB ...)` de [core/plugin/io/CMakeLists.txt](https://github.com/Larzt/tfg/blob/main/core/plugin/io/CMakeLists.txt) lo recoge solo.
4. Úsalo desde cualquier subsistema o tarea: `StrideLed led(GPIO_NUM_26);`. Si el pin debe ser configurable, **declaralo en el Blackboard** (sección "Global buttons" o similar) en vez de hardcodearlo.

Si el periférico es complejo o tiene su propio stack (p. ej. otro bus), considera crear un **plugin nuevo** (carpeta hermana de `io/`, con su `CMakeLists.txt` y su `idf_component_register`) y añadirlo al `REQUIRES` de [core/src/CMakeLists.txt:30](https://github.com/Larzt/tfg/blob/main/core/src/CMakeLists.txt#L30).

## 4. Añadir una pantalla/estado al display

La pantalla es una **máquina de estados**. Cada estado implementa [DisplayBaseState](https://github.com/Larzt/tfg/blob/main/core/src/brain/display/include/display.hpp).

1. Añade el valor al enum `StateType` en [core/src/types/enums.hpp](https://github.com/Larzt/tfg/blob/main/core/src/types/enums.hpp).
2. Crea `core/src/brain/display/include/<mi>_state.hpp` con una clase que herede de `DisplayBaseState` (`on_enter`, `on_update`, `on_exit`, `get_type`, y opcionalmente `on_input`).
3. Implementa el `.cc` correspondiente; usa `ctx.getTFT()` para dibujar.
4. Para transicionar: `Display::Instance().transition_to(std::make_unique<MiState>());` desde una tarea del **Core 1**.

## 5. Añadir un comando al DSL (`.str`)

1. **Lexer** — si el comando necesita una palabra clave nueva, añade el `TokKind` en [core/plugin/lang/include/lang_token.hpp](https://github.com/Larzt/tfg/blob/main/core/plugin/lang/include/lang_token.hpp), su entrada en el mapa `keywords` y en `tok_kind_name()` de [lexer.cc](https://github.com/Larzt/tfg/blob/main/core/plugin/lang/lexer.cc). Si la palabra solo tiene sentido dentro de tu comando (como `register` o `into`), déjala como `Name` y reconócela contextualmente en el parser (`accept_word("...")`): así sigue siendo usable como nombre de variable.
2. **Parser** — añade el `Stmt::Kind` en [lang_ast.hpp](https://github.com/Larzt/tfg/blob/main/core/plugin/lang/include/lang_ast.hpp) y una función `parse_mi_comando()` en [parser.cc](https://github.com/Larzt/tfg/blob/main/core/plugin/lang/parser.cc), enganchada al `switch` de `parse_statement_into()`. Reporta los errores con `error(line, "mensaje claro en español")`.
3. **Tests** — cubre el comando (forma válida + errores) en [core/tests/parser_test.cc](https://github.com/Larzt/tfg/blob/main/core/tests/parser_test.cc); corre `make && ./run_tests` en `core/tests` (no necesita ESP-IDF).
4. **Intérprete** — añade el caso en el `switch` de `exec_stmt()` ([interpreter_exec.cc](https://github.com/Larzt/tfg/blob/main/core/src/brain/interpreter/interpreter_exec.cc)) e implementa la ejecución. Usa `eval(expr)` para los argumentos y `runtime_error(line, ...)` para los fallos en caliente.
5. Si el comando habla con I2C, sigue el patrón de [interpreter_i2c.cc](https://github.com/Larzt/tfg/blob/main/core/src/brain/interpreter/interpreter_i2c.cc). Si opera sobre el **expansor PCF8574**, usa `expander_pin_write` / `expander_pin_read` de [expander_task.hpp](https://github.com/Larzt/tfg/blob/main/core/src/tasks/include/expander_task.hpp) — mantienen una *shadow copy* del byte del chip.
6. **Documentación** — actualiza [docs/dsl.md](dsl.md) **y** su espejo HTML embebido en [core/src/handler/librarie.cc](https://github.com/Larzt/tfg/blob/main/core/src/handler/librarie.cc).

## 6. Añadir configuración global

Si la nueva funcionalidad expone un parámetro (un pin, un timeout, un puerto…):

1. Añádelo como `static inline` en la sección correspondiente del [Blackboard](https://github.com/Larzt/tfg/blob/main/core/src/blackboard.hpp).
2. Si su cambio debe **propagarse en caliente**, declaralo como `StrideObservable<T>` y suscríbete donde haga falta.
3. Si debe persistir entre reinicios, guárdalo en **NVS** siguiendo el patrón de `Network::save_net_credentials`.

## 7. Exponer un servicio compartido entre subsistemas

Cuando dos subsistemas necesitan compartir una instancia sin acoplamiento directo, usa el **Locator** en vez de pasar punteros por constructor:

```cpp
StrideLocator::Register<MiServicio>(&instancia);   // dueño lo publica
auto* svc = StrideLocator::Get<MiServicio>();      // consumidor lo recupera
```
