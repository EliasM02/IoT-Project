# IoT-Project
IoT Group 9 Project

# IoT-Project – Smart Office Monitoring

IoT-baserat system för realtidsövervakning av kontorsutrymmen med 
AI-baserad persondetektering och beläggningsspårning.

Utvecklat som ett kursproject inom IT-ingenjörsprogrammet 
(Digital infrastruktur och cybersäkerhet) vid Högskolan i Borås.

## Systemöversikt

- **Gateway:** Raspberry Pi 4 med Home Assistant OS 17.1
- **Kameror:** Reolink RLC-520A (×2) via RTSP
- **AI-detektion:** Frigate med YOLO-objektdetektering
- **Meddelandeprotokoll:** MQTT via Mosquitto-broker
- **Molnintegration:** Azure Event Hub → Stream Analytics → Blob Storage
- **Dörrsensorer:** Shelly BLU via BTHome/Bluetooth

## Filer

- `config_1.yml` – Frigate-konfiguration (sanerad, credentials ersatta med platshållare)

## Konfiguration

Kopiera `config_1.yml` och ersätt platshållarna med egna värden:

| Platshållare | Beskrivning |
|---|---|
| `<MQTT_HOST_IP>` | IP-adress till MQTT-broker |
| `<MQTT_USER>` | MQTT-användarnamn |
| `<MQTT_PASSWORD>` | MQTT-lösenord |
| `<CAMERA1_IP>` | IP-adress till kamera 1 |
| `<CAMERA2_IP>` | IP-adress till kamera 2 |
| `<CAMERA1_USER/PASS>` | Autentisering kamera 1 |
| `<CAMERA2_USER/PASS>` | Autentisering kamera 2 |

## Författare

Ahmed Alumari, Elias Mähler – 2026
