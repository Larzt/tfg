![tests](https://github.com/Larzt/tfg/actions/workflows/tests.yml/badge.svg)
![ESP-IDF Build](https://github.com/Larzt/tfg/actions/workflows/esp-idf-build.yml/badge.svg)

# STRIDE: plataforma IoT modular con ESP32

**Un dispositivo que se reconfigura con scripts, sin volver a programar el firmware.**

![Prototipo de STRIDE encendido, con el menú de programas en la pantalla](docs/assets/stride-placa.jpg)

STRIDE ejecuta scripts `.str` guardados en una tarjeta SD, que se editan desde el navegador. Está hecho con ESP-IDF y FreeRTOS, e integra un intérprete de un DSL propio, un servidor HTTP, una pantalla TFT y un bus I2C de expansión.

```text
button btn on pin 32
led light on pin 17

when btn pressed
  toggle light
end
```

## Documentación

Web: **https://larzt.github.io/tfg/**

- [Referencia del DSL](docs/dsl.md)
- [Estructura del repositorio](docs/estructura.md)
- [Arquitectura del código](docs/arquitectura.md)
- [Cómo añadir código nuevo](docs/extender.md)
- [Conectividad y archivos](docs/conectividad.md)

## Autor

Alejandro Rodríguez. Trabajo de Fin de Grado, Universidad de La Laguna, 2026.
[Web personal](https://alejandrorm.netlify.app) · [LinkedIn](https://www.linkedin.com/in/alejandro-rodriguezm/)
