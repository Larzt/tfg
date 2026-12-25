---
description: "Dispositivo IoT modular con ESP32 que se reconfigura con scripts, sin volver a programar el firmware. Trabajo de Fin de Grado, Universidad de La Laguna."
hide:
  - toc
---

# STRIDE: plataforma IoT modular con ESP32

**Un dispositivo que se reconfigura con scripts, sin volver a programar el firmware.**

![Prototipo de STRIDE encendido sobre una placa de pruebas: la pantalla muestra el menú de programas junto al ESP32, tres botones, varios LEDs, sensores y el lector de tarjetas SD](assets/stride-placa.jpg){ width="1600" height="938" }

## Qué hace

- **Ejecuta scripts `.str`** guardados en una tarjeta SD. Para cambiar lo que hace el dispositivo, se cambia el script.
- **Se programa desde el navegador.** El propio dispositivo sirve un editor web que, al guardar, señala los errores con su número de línea.
- **Controla hardware real:** LEDs, botones, zumbadores y dispositivos I2C, como los sensores.
- **Funciona sin ordenador:** en la pantalla se elige un programa y se ve lo que muestra mientras se ejecuta.

## Qué hay por dentro

- **ESP-IDF** como base del firmware, escrito en C++.
- **FreeRTOS repartido en dos núcleos:** botón de modo y tarjeta SD en uno; pantalla e intérprete en el otro.
- **Intérprete de un DSL propio**, con lexer, parser y ejecución sobre el hardware.
- **Servidor HTTP** para editar, ejecutar y consultar los scripts.
- **Pantalla TFT** gestionada con una máquina de estados.
- **Tarjeta SD** para los scripts y los registros.
- **Bus I2C de expansión** para añadir pines y sensores.

## Un ejemplo

```text
button btn on pin 32
led light on pin 17

when btn pressed
  toggle light
end
```

Cada vez que se pulsa el botón, el LED se enciende o se apaga.

## Más información

[Código en GitHub](https://github.com/Larzt/tfg){ .md-button .md-button--primary style="margin-bottom:.4rem" }
[Referencia del DSL](dsl.md){ .md-button style="margin-bottom:.4rem" }
[Arquitectura](arquitectura.md){ .md-button style="margin-bottom:.4rem" }

## Autor

**Alejandro Rodríguez**<br>
Trabajo de Fin de Grado, Universidad de La Laguna, 2026

[Web personal](https://alejandrorm.netlify.app) · [LinkedIn](https://www.linkedin.com/in/alejandro-rodriguezm/)
