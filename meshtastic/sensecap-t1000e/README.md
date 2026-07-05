# Meshtastic — SenseCAP T1000-E

> 🇬🇧 **English version below** — see [English](#english).

Firmware Meshtastic modificado para el **SenseCAP T1000-E Tracker** con acciones
personalizadas de botón. Basado en la versión estable **v2.7.26**
(tag `v2.7.26.54e0d8d`) más un commit propio con las personalizaciones.

## Archivos

| Archivo | Uso |
|---|---|
| `firmware-tracker-t1000-e-2.7.26.b5f9cf1.uf2` | Flasheo por USB (drag & drop) |
| `firmware-tracker-t1000-e-2.7.26.b5f9cf1.zip` | Actualización OTA (vía app/nRF DFU) |

## Acciones del botón

El T1000-E tiene un solo botón. Estas son las acciones según el número de clics:

| Clics | Acción | Sonido | LED |
|---|---|---|---|
| **1** | Envía actualización de posición GPS (broadcast) | No | 1 parpadeo |
| **2** | Envía `Ping YYYY-MM-DD HH:MM UTC` al canal 0 (con ACK) | No | 2 parpadeos |
| **3** | Envía alerta 🔔 con campana (BEL) al canal 0 (con ACK) | Beep | 3 parpadeos |
| **4** | Envía `roger that` al canal 0 (con ACK) | Tono ascendente | 4 parpadeos |
| **5** | Mute / unmute de notificaciones externas | Tono up/down | — |
| **Hold ~4s** | Apaga el dispositivo | Melodía | — |

Notas:

- Si el reloj del dispositivo no tiene hora válida, el ping de 2 clics envía solo `Ping` sin timestamp.
- El mensaje de 3 clics es idéntico al botón "Alert" de la app iOS: emoji 🔔 visible + carácter BEL (`\x07`) que activa buzzer/LED en nodos con `alert_bell_buzzer` configurado.
- Todos los mensajes van al **canal 0** como `TEXT_MESSAGE_APP` con `want_ack=true`, y aparecen en el historial de la app conectada.
- Se suprimieron los beeps automáticos del firmware original para 1 y 2 clics, de modo que el feedback sea solo el que se describe arriba.

## Cómo flashear

1. Conecta el T1000-E por USB y dejar presionado el botoy conectar el conector USB 2 veces y soltar esto hara que se ponga en **modo bootloader**.
2. Se monta un volumen USB llamado `T1000-E`.
3. Arrastra el archivo `.uf2` al volumen. El dispositivo se reinicia solo al terminar.

---

## English

Modified Meshtastic firmware for the **SenseCAP T1000-E Tracker** with custom
button click actions. Based on the stable release **v2.7.26**
(tag `v2.7.26.54e0d8d`) plus one custom commit with the modifications.

### Files

| File | Purpose |
|---|---|
| `firmware-tracker-t1000-e-2.7.26.b5f9cf1.uf2` | USB flashing (drag & drop) |
| `firmware-tracker-t1000-e-2.7.26.b5f9cf1.zip` | OTA update (via app/nRF DFU) |

### Button actions

The T1000-E has a single button. These are the actions by number of clicks:

| Clicks | Action | Sound | LED |
|---|---|---|---|
| **1** | Sends GPS position update (broadcast) | No | 1 blink |
| **2** | Sends `Ping YYYY-MM-DD HH:MM UTC` to channel 0 (with ACK) | No | 2 blinks |
| **3** | Sends 🔔 bell alert (BEL) to channel 0 (with ACK) | Beep | 3 blinks |
| **4** | Sends `roger that` to channel 0 (with ACK) | Rising tone | 4 blinks |
| **5** | Mute / unmute external notifications | Up/down tone | — |
| **Hold ~4s** | Powers off the device | Melody | — |

Notes:

- If the device clock has no valid time, the 2-click ping sends just `Ping` without a timestamp.
- The 3-click message is identical to the iOS app's "Alert" button: visible 🔔 emoji + BEL character (`\x07`) that triggers buzzer/LED on nodes with `alert_bell_buzzer` configured.
- All messages go to **channel 0** as `TEXT_MESSAGE_APP` with `want_ack=true`, and show up in the connected app's message history.
- The stock firmware's automatic beeps for 1 and 2 clicks were suppressed, so the only feedback is the one described above.

### How to flash

1. Connect the T1000-E via USB: press and hold the button while plugging in the USB connector twice, then release — this puts the device into **bootloader mode**.
2. A USB volume named `T1000-E` will mount.
3. Drag the `.uf2` file onto the volume. The device reboots on its own when done.

