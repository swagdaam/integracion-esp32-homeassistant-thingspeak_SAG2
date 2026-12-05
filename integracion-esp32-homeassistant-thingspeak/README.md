# Integración ESP32 + Home Assistant + ThingSpeak

Sistema IoT que mide la frecuencia cardiaca y detecta flama con un ESP32, controla 6 LEDs desde Home Assistant y publica los datos en un canal de ThingSpeak.

- **Video de demostración:** https://youtu.be/m8c1e3Gwtuk?si=b1FZ5QanN4PPa2Fk
- **Canal de ThingSpeak:** https://thingspeak.mathworks.com/channels/3610889
- **Autor:** Sebastian Agudelo Giraldo — Tecnologias de comunicacion moderna

## Objetivo

Integrar un dispositivo ESP32 programado con ESPHome a Home Assistant y enviar su información a la nube mediante peticiones HTTP POST hacia ThingSpeak, con un canal funcional y verificable.

## Arquitectura

```
[PulseSensor] ──┐
[Sensor flama] ─┼─► ESP32 (ESPHome) ── API cifrada ──► Home Assistant
[6 LEDs] ◄──────┘                                            │
                                         automatización cada 20 s
                                                             ▼
                                              script ► rest_command (HTTP POST)
                                                             ▼
                                                        ThingSpeak
```

1. El ESP32 lee los sensores y controla los LEDs. ESPHome expone las entidades a Home Assistant.
2. Una automatización de Home Assistant se ejecuta cada 20 s (ThingSpeak gratuito exige 15 s como mínimo).
3. La automatización llama a un script que lee el estado de las entidades y ejecuta un `rest_command`.
4. El `rest_command` hace un HTTP POST a la API de ThingSpeak con los 8 campos del canal.

## Hardware

| Componente | Cantidad |
|---|---|
| ESP32 WROOM-32D | 1 |
| PulseSensor (pulsesensor.com) | 1 |
| Módulo sensor de flama | 1 |
| LEDs | 6 |
| Resistencias de 220 Ω | 6 |

### Conexiones

| Elemento | Pin ESP32 |
|---|---|
| LED 1 a 6 | GPIO16, 17, 18, 19, 21, 22 (cada uno con resistencia de 220 Ω y cátodo a GND) |
| Sensor de flama (DO) | GPIO27 |
| PulseSensor (señal S) | GPIO34 (ADC1) |
| Alimentación de sensores | 3.3 V |
| Tierra | GND común |

## Procedimiento

## Nota funcionamiento sensor flama

El sensor de flama se enciende cuando este se enciende por 20 segundos o mas, de lo contrario no lo detecta como un peligro y no envia la alerta

### 1. ESPHome
1. Crear `secrets.yaml` en ESPHome con `wifi_ssid`, `wifi_password`, `api_encryption_key` y `ap_password`.
2. Compilar y subir `ESPHome/esp32_esphome.yaml` (por USB la primera vez, luego por OTA).
3. Verificar en el log la conexión WiFi y la IP asignada.

### 2. Home Assistant
1. Agregar el dispositivo en **Ajustes → Dispositivos y servicios → ESPHome**, con la clave de cifrado.
2. Copiar los archivos de `HOME_ASSISTANT/` a la configuración de Home Assistant e incluir las líneas indicadas en `configuration.yaml`.
3. Agregar en el `secrets.yaml` de Home Assistant:
   ```yaml
   thingspeak_update_url: "https://api.thingspeak.com/update.json?api_key=TU_WRITE_API_KEY"
   ```
4. Verificar en **Herramientas para desarrolladores → Estados** que los `entity_id` coincidan con los de `scripts.yaml`.
5. Reiniciar Home Assistant.

### 3. ThingSpeak
1. Crear un canal con 8 campos (BPM, Flama, LED1 a LED6). Detalle en `THINGSPEAK/channel_configuration.md`.
2. Copiar el Write API Key al `secrets.yaml` de Home Assistant.
3. Verificar la recepción en la pestaña **Private View** y con la lectura por API usando el Read API Key.

## Resultados

- El ESP32 se conecta a la red y se integra a Home Assistant con comunicación cifrada.
- Home Assistant muestra el estado de los 6 LEDs, el sensor de flama y la frecuencia cardiaca, y permite controlar los LEDs.
- ThingSpeak recibe una entrada cada 20 s con los 8 campos y las gráficas se actualizan en tiempo real.
- Las respuestas del HTTP POST fueron `HTTP 200` con el número de entrada creada.

Evidencias en `EVIDENCIAS/` y `THINGSPEAK/screenshots/`.

## Conclusiones

- La arquitectura separa responsabilidades: el ESP32 adquiere datos, Home Assistant orquesta y ThingSpeak almacena y visualiza.
- Usar `rest_command` permite enviar datos a un servicio externo sin modificar el firmware del ESP32.
- La frecuencia de envío está limitada por la cuenta gratuita de ThingSpeak (15 s mínimo), por lo que no es adecuada para señales rápidas como la forma de onda del pulso, solo para valores resumidos como los BPM.
- Las claves se mantienen fuera del repositorio mediante archivos `secrets.yaml`.

## Guía de navegación del repositorio

| Ruta | Contenido |
|---|---|
| `README.md` | Descripción, arquitectura, procedimiento, resultados y conclusiones |
| `ESPHome/esp32_esphome.yaml` | Configuración del ESP32 y definición de sensores |
| `HOME_ASSISTANT/configuration.yaml` | Modificaciones realizadas en Home Assistant |
| `HOME_ASSISTANT/automations.yaml` | Automatización que gestiona el envío periódico |
| `HOME_ASSISTANT/scripts.yaml` | Script que lee las entidades y llama al servicio HTTP |
| `HOME_ASSISTANT/rest_command.yaml` | Servicio HTTP POST hacia ThingSpeak |
| `THINGSPEAK/channel_configuration.md` | Identificación del canal, descripción de Fields y configuración de recepción |
| `THINGSPEAK/screenshots/` | Capturas del canal (4 imágenes) |
| `EVIDENCIAS/` | Capturas del funcionamiento (5 imágenes) |

## Seguridad

Los archivos `secrets.yaml` (ESPHome y Home Assistant) no forman parte del repositorio. Los API Keys de ThingSpeak se entregan por separado.
