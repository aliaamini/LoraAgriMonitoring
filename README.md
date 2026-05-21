# 🌾 PERPASIF - Smart Farming IoT System

Sistem pertanian cerdas berbasis IoT menggunakan LoRa, ESP32, dan otomasi n8n untuk monitoring dan analisis kondisi lahan secara real-time.

---

## 📁 Struktur Repository

```
PERPASIF/
├── arduino/
│   ├── NODE_1/
│   │   └── LoRa32-PERPASIF_NODE_1_TX.ino   # Node sensor kelembaban tanah
│   ├── NODE_2/
│   │   └── LoRa32-PERPASIF_NODE_2_TX.ino   # Node sensor NPK, suhu & kelembaban udara
│   └── GATEWAY/
│       └── LoRa32-PERPASIF_NODE_GATEWAY.ino # Gateway penerima & pengirim ke server
└── n8n/
    ├── workflow.json                         # Export workflow n8n
    └── javascript_node.js                    # Kode node Code in JavaScript
```

---

## 🔧 Arsitektur Sistem

```
[Node 1: Soil Sensor] ──┐
                        ├──(LoRa 433MHz)──► [Gateway ESP32] ──(HTTP POST)──► [n8n Workflow]
[Node 2: NPK + DHT22] ──┘
```

### n8n Workflow
```
Webhook → HTTP Request → Code in JavaScript → AI Agent → Append row in sheet → Send a text message
```

---

## 📡 Hardware

| Node | Board | Sensor |
|------|-------|--------|
| Node 1 | TTGO T3 LoRa32 V1.6.1 | Soil Moisture |
| Node 2 | TTGO T3 LoRa32 V1.6.1 | NPK Sensor (Modbus RS485) + DHT22 |
| Gateway | TTGO T3 LoRa32 V1.6.1 | - |

---

## ⚙️ Konfigurasi

### LoRa
- Frekuensi : `433 MHz`
- SyncWord  : `0xF3`

### API yang digunakan
- **OpenWeatherMap** : Data cuaca real-time kota Makassar
- **Google Gemini**  : Analisis kondisi lahan berbasis AI
- **Google Sheets**  : Penyimpanan data log
- **Telegram Bot**   : Notifikasi hasil analisis

---

## 📊 Data yang Dikirim Gateway ke n8n

```json
{
  "gateway": "LORA_GATEWAY",
  "soil_sensor": {
    "soil_moisture": 90
  },
  "environment_sensor": {
    "nitrogen": 81,
    "phosphorus": 234,
    "potassium": 227,
    "temperature": 30.2,
    "humidity": 69.5
  }
}
```

---

## 🚀 Cara Menjalankan

### 1. Upload kode Arduino
- Upload `NODE_1` ke perangkat Node 1
- Upload `NODE_2` ke perangkat Node 2
- Upload `GATEWAY` ke perangkat Gateway

### 2. Import workflow n8n
- Buka n8n → klik **Import** → pilih file `n8n/workflow.json`
- Sesuaikan credentials (Google Sheets, Google Gemini, Telegram)

### 3. Test manual (tanpa ESP32)
Jalankan perintah berikut di CMD/Terminal:
```bash
curl -X POST "https://<your-n8n-url>/webhook/<path>" \
  -H "Content-Type: application/json" \
  -d "{\"gateway\":\"LORA_GATEWAY\",\"soil_sensor\":{\"soil_moisture\":90},\"environment_sensor\":{\"nitrogen\":81,\"phosphorus\":234,\"potassium\":227,\"temperature\":30.2,\"humidity\":69.5}}"
```

---

Tugas Akhir Semester - Perpasif Komputing
Author : Alia Amini Azhar
