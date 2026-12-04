# Electrónica (personal)

Repositorio de proyectos de pendejaditas con **ESP32** y **ESPHome**, integrados con **Home Assistant**. Incluye un monitor de energía con pantalla OLED y documentación para reutilizar una pantalla TFT sacada de un vape.

## Contenido

| Carpeta / archivo | Descripción |
|---|---|
| [`esphome/monitor-energia-casa-oled.yaml`](esphome/monitor-energia-casa-oled.yaml) | Firmware ESPHome: consumo eléctrico (casa, ducha, total), clima (DHT11) y dos pantallas (OLED I²C + TFT SPI). |
| [`display-vape-recycled/pantalla-vape-FP177CSV-02D.md`](display-vape-recycled/pantalla-vape-FP177CSV-02D.md) | Pinout, cableado y parámetros ST7735 para la pantalla **FP177CSV-02D** (1.77", 128×160). |

## Monitor de energía (`monitor-energia-casa-oled`)

- **MCU:** ESP32 (framework ESP-IDF).
- **Pantalla principal:** SSD1306 128×64 por I²C (`GPIO21` / `GPIO22`, dirección `0x3C`).
- **Sensores:** lecturas de potencia y límites desde entidades de Home Assistant; temperatura y humedad con DHT11 en `GPIO4`.
- **Interacción:** botón en `GPIO18` para alternar páginas en el OLED (energía / clima).
- **Pantalla secundaria:** ST7735 por SPI (pantalla reciclada del vape); ver la guía en `display-vape-recycled/`.

Antes de compilar o flashear, crea `esphome/secrets.yaml` (no se sube al repo) con al menos:

- `wifi_ssid` y `wifi_password`
- `sandbox_device_esphome__encryption_key` (clave API de ESPHome)

Ajusta los `entity_id` de Home Assistant en el YAML si tu instalación usa otros nombres.

## Requisitos

- [ESPHome](https://esphome.io/) ≥ 2026.4.0 (según el YAML).
- Home Assistant con el medidor de energía y las entidades referenciadas en la configuración.
- Hardware según cada documento (OLED, DHT11, botón, opcionalmente la TFT del vape a **3.3 V**).

## Compilar y subir

Desde la carpeta del proyecto:

```bash
esphome run esphome/monitor-energia-casa-oled.yaml
```

Usa el dashboard de ESPHome o OTA una vez el dispositivo esté en la red.
