---
description: "Cómo se conecta STRIDE a la red WiFi y cómo se gestionan los scripts desde el navegador."
---

# 🌐 Configuración de conectividad

El dispositivo arranca con un **fallback estático** (sección `ESPAP`/`LOCAL` para desarrollo) y, en cuanto el usuario guarda credenciales por la web, las **persiste en NVS** y se conecta en automático en los siguientes reinicios.

```json
{
  "ESPAP": { "SSID": "Stride", "PASS": "12345678" },
  "LOCAL": { "SSID": "Mi_Red_Pruebas", "PASS": "password_pruebas" }
}
```

Flujo del usuario final:

1. **SoftAP** — el ESP32 levanta su propia red WiFi al no encontrar credenciales válidas.
2. **Web de configuración** — el usuario se conecta a esa red e introduce SSID/PASS de su red local.
3. **NVS** — las credenciales se persisten en flash.
4. **Auto-conexión** — los siguientes arranques saltan directamente a modo STA.

## Gestión de archivos (Web UI)

- **`/browser`** — listado de los `.str` en la raíz de la SD.
- **`/editor?file=...`** — editor en navegador para modificar scripts en caliente.
- **`/view`** — visor solo lectura para depuración rápida.

!!! tip "Consejo"

    **Optimización de memoria:** los endpoints de lectura (`/view`, `/editor`) usan _chunked transfer_, así que pueden servir archivos grandes sin saturar la heap del ESP32.
