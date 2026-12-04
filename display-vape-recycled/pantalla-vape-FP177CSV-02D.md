# Pantalla de vape FP177CSV-02D con ESP32

Pantalla TFT a color reciclada de un vape desechable y probada con ESPHome el 3 de diciembre de 2026.

## Especificaciones

| Dato | Valor |
|---|---|
| Referencia del flex | FP177CSV-02D |
| Tamaño | 1.77" |
| Resolución | 128 x 160 px |
| Controlador | ST7735 (compatible con `INITR_18BLACKTAB`) |
| Interfaz | SPI de 4 hilos |
| Alimentación | 3.3 V (**nunca 5 V**) |
| Conector | Flex soldado a una plaquita verde de 14 pads |

> No encontramos el datasheet oficial. Todo lo de este documento salió de pruebas con multímetro y con el ESP32.

## Pinout (pads de la plaquita, de izquierda a derecha)

| Pad | Función | Va al ESP32 |
|---|---|---|
| 1 | GND | GND |
| 2 | GND | GND |
| 3 | CS | GPIO15 (D15) |
| 4 | VCC / 3.3 V | 3V3 |
| 5 | VCC / 3.3 V | 3V3 |
| 6 | SCK (reloj) | GPIO14 (D14) |
| 7 | SDA / MOSI (datos) | GPIO13 (D13) |
| 8 | DC / RS (comando o dato) | GPIO27 (D27) |
| 9 | RESET | GPIO26 (D26) |
| 10 | GND | GND |
| 11 | VCC / 3.3 V | 3V3 |
| 12 | LEDK (cátodo de la luz de fondo) | GND a través de una resistencia de ~215 Ω |
| 13 | GND | GND |
| 14 | GND | GND |

Los pads 1, 2, 10, 13 y 14 están unidos entre sí, y los pads 4, 5 y 11 también. Por eso basta con un cable por grupo.

### Cableado actual

Hoy están cableados solo los pads **1, 3, 4, 6, 7, 8, 9 y 12**:

| Pad | Función | Conexión |
|---|---|---|
| 1 | GND | GND del ESP32 |
| 3 | CS | GPIO15 (D15) |
| 4 | 3.3 V | 3V3 del ESP32 |
| 6 | SCK | GPIO14 (D14) |
| 7 | SDA / MOSI | GPIO13 (D13) |
| 8 | DC | GPIO27 (D27) |
| 9 | RESET | GPIO26 (D26) |
| 12 | LEDK | GND a través de una resistencia de 215 Ω |

Los pads 2, 5, 10, 11, 13 y 14 quedan sin cablear porque están unidos internamente a los pads 1 (GND) y 4 (3.3 V).

### Diagrama de conexión

```mermaid
flowchart LR
  subgraph PANT["Pantalla FP177CSV-02D"]
    P1["Pad 1 · GND"]
    P3["Pad 3 · CS"]
    P4["Pad 4 · 3.3 V"]
    P6["Pad 6 · SCK"]
    P7["Pad 7 · SDA"]
    P8["Pad 8 · DC"]
    P9["Pad 9 · RESET"]
    P12["Pad 12 · LEDK"]
  end
  R["Resistencia 215 Ω"]
  subgraph ESP["ESP32"]
    GND["GND"]
    V33["3V3"]
    G15["D15 / GPIO15"]
    G14["D14 / GPIO14"]
    G13["D13 / GPIO13"]
    G27["D27 / GPIO27"]
    G26["D26 / GPIO26"]
    GND2["GND"]
  end
  P1 --- GND
  P4 --- V33
  P3 --- G15
  P6 --- G14
  P7 --- G13
  P8 --- G27
  P9 --- G26
  P12 --- R --- GND2
```


## Cómo lo descubrimos

1. **Continuidad:** con el multímetro encontramos el grupo de GND (pads 1, 2, 10, 13 y 14) y el de VCC (pads 4, 5 y 11).
2. **Luz de fondo:** pusimos 3.3 V en el pad 4 y GND en el pad 1, y luego tocamos cada pad suelto con una resistencia de 215 Ω conectada a GND. La pantalla se iluminó con el **pad 12**, así que ese es LEDK.
3. **Señales:** a los 5 pads restantes (3, 6, 7, 8 y 9) les asignamos el orden típico de estas pantallas: CS, SCK, SDA, DC y RESET. Funcionó al primer intento.

## Configuración de ESPHome

```yaml
spi:
  clk_pin: GPIO14
  mosi_pin: GPIO13

font:
  - file: "gfonts://Roboto"
    id: f_grande
    size: 20

display:
  - platform: st7735
    id: pantalla_vape
    model: INITR_18BLACKTAB
    cs_pin: GPIO15
    dc_pin: GPIO27
    reset_pin: GPIO26
    device_width: 128
    device_height: 160
    col_start: 0
    row_start: 0
    eight_bit_color: true
    update_interval: 5s
    lambda: |-
      it.fill(Color(0, 0, 40));
      it.print(64, 60, id(f_grande), Color(255, 255, 0), TextAlign::CENTER, "Hola");
      it.print(64, 90, id(f_grande), Color(0, 255, 255), TextAlign::CENTER, "Mundo!");
      it.rectangle(4, 4, 120, 152, Color(255, 0, 255));
```

Para probar solo los colores, se puede usar este `lambda`, que pinta la pantalla de rojo con un cuadro azul:

```yaml
    lambda: |-
      it.fill(Color(255, 0, 0));
      it.filled_rectangle(10, 10, 50, 50, Color(0, 0, 255));
```

## Notas y consejos

- La pantalla convive sin problema con el OLED SSD1306 (I2C en GPIO21/22) y con el botón en GPIO18, dentro del mismo bloque `display:`.
- Si aparecen pixeles raros en un borde, prueba con `col_start: 2` y `row_start: 1`.
- Si se ven los colores invertidos (rojo y azul cambiados), prueba con otro `model`, como `INITR_GREENTAB` o `INITR_REDTAB`.
- Los alambres esmaltados de un embobinado de motor sirven para soldar, pero hay que raspar el esmalte y estañar la punta antes.
- La resistencia de la luz de fondo no tiene polaridad. Si se usa una de menor valor (por ejemplo 100 Ω), la pantalla brilla más.
- La batería del vape se descartó porque estaba dañada.

## Luz de fondo: qué resistencia usar

| Opción | Resultado |
|---|---|
| 215 Ω (la que usamos) | Brillo suave, unos 2 a 4 mA. Muy segura. |
| 100 Ω | Más brillo, unos 5 a 8 mA. Segura: el LED de fondo suele aguantar unos 20 mA. |
| 47 a 100 Ω | Rango recomendado si se quiere más luz. |
| Sin resistencia | Puede funcionar si el flex trae su propia resistencia limitadora, pero no sabemos si esta la tiene. Sin ella, el LED consume de más, se calienta y se degrada o se quema. **No recomendado.** |

## Controlar el brillo con un transistor (PWM)

Un **transistor** es un interruptor electrónico: una señal pequeña (el GPIO del ESP32) controla una corriente mayor (la del LED de fondo). Con **PWM**, el ESP32 lo prende y lo apaga miles de veces por segundo, y el ojo lo ve como un brillo intermedio.

Transistores que sirven:
- NPN: **2N2222** o **BC547** (con una resistencia de ~1 kΩ entre el GPIO y la base)
- MOSFET de canal N: **AO3400**

Conexión con un NPN:
- Pad 12 (LEDK) → resistencia de 47 a 100 Ω → **colector** del transistor
- **Emisor** → GND
- **Base** → resistencia de 1 kΩ → GPIO del ESP32 (por ejemplo GPIO25)

Ejemplo en ESPHome:

```yaml
output:
  - platform: ledc
    pin: GPIO25
    id: luz_vape_pwm

light:
  - platform: monochromatic
    name: "Brillo pantalla vape"
    output: luz_vape_pwm
```

Así aparece en Home Assistant una luz con su control de brillo para la pantalla.
