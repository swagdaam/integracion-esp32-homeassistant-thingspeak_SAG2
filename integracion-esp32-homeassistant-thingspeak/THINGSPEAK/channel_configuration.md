# Configuración del canal de ThingSpeak

## 1. Identificación del canal

| Dato | Valor |
|---|---|
| Nombre del canal | Monitor ESP32 pruebasss |
| Channel ID | `<CHANNEL_ID>` |
| URL del canal | `https://thingspeak.com/channels/<CHANNEL_ID>` |
| Visibilidad | `<Pública / Privada>` |
| Write API Key | Se entrega por el medio indicado en la actividad (no se publica en el repositorio) |
| Read API Key | Se entrega por el medio indicado en la actividad (no se publica en el repositorio) |

## 2. Descripción de los Fields

| Field | Nombre | Descripción | Valores |
|---|---|---|---|
| Field 1 | BPM | Frecuencia cardiaca medida con el PulseSensor | 0 si no hay latidos recientes; 40 a 200 en operación |
| Field 2 | Flama | Estado del sensor de flama | 1 = flama detectada, 0 = sin flama |
| Field 3 | LED1 | Estado del LED 1 (GPIO16) | 1 = encendido, 0 = apagado |
| Field 4 | LED2 | Estado del LED 2 (GPIO17) | 1 = encendido, 0 = apagado |
| Field 5 | LED3 | Estado del LED 3 (GPIO18) | 1 = encendido, 0 = apagado |
| Field 6 | LED4 | Estado del LED 4 (GPIO19) | 1 = encendido, 0 = apagado |
| Field 7 | LED5 | Estado del LED 5 (GPIO21) | 1 = encendido, 0 = apagado |
| Field 8 | LED6 | Estado del LED 6 (GPIO22) | 1 = encendido, 0 = apagado |

## 3. Configuración de recepción de datos

- **Origen de los datos:** Home Assistant, mediante la automatización `ThingSpeak - Envío periódico cada 20 s`.
- **Método:** HTTP POST (`rest_command.thingspeak_update`, ver `HOME_ASSISTANT/rest_command.yaml`).
- **Endpoint:** `https://api.thingspeak.com/update.json`
- **Formato:** `application/x-www-form-urlencoded`, con `api_key` y los campos `field1` a `field8`.
- **Frecuencia de envío:** cada 20 s (el mínimo de la cuenta gratuita es 15 s).
- **Respuesta esperada:** HTTP 200 y el número de la entrada creada. Si devuelve `0`, el envío fue rechazado (por ejemplo, por superar la frecuencia permitida).

Ejemplo de escritura:

```
POST https://api.thingspeak.com/update.json?api_key=<WRITE_API_KEY>
field1=75&field2=0&field3=1&field4=0&field5=0&field6=0&field7=0&field8=0
```

Ejemplo de lectura de las últimas 5 entradas:

```
GET https://api.thingspeak.com/channels/<CHANNEL_ID>/feeds.json?api_key=<READ_API_KEY>&results=5
```

## 4. Visualizaciones configuradas

- Gráficas de línea para cada uno de los 8 campos.
- Widget *Gauge* para BPM.
- Widget *Lamp Indicator* para el estado de la flama.

## 5. Capturas de pantalla

Las evidencias están en la carpeta `screenshots/`:

| Archivo | Contenido |
|---|---|
| `01_channel_configuration.png` | Configuración general del canal |
| `02_channel_fields.png` | Fields definidos |
| `03_data_visualization.png` | Gráficas y widgets con datos |
| `04_data_history.png` | Historial de datos recibidos |
