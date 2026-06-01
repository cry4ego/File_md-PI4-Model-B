# Hướng dẫn hoàn thiện hệ thống IoT + RFID + Pi cho học phần Dịch vụ Kết nối

> Tài liệu dành cho giảng viên triển khai hạ tầng. Áp dụng cho case study Smart Campus Ecosystem, 7 microservice, 3 nhóm consumer (IoT, Camera, Access Gate).

---

## Mục lục

1. [Kiến trúc tổng thể](#1-kiến-trúc-tổng-thể)
2. [Phần A — Mua sắm và chuẩn bị vật lý](#phần-a--mua-sắm-và-chuẩn-bị-vật-lý)
3. [Phần B — Đấu nối phần cứng](#phần-b--đấu-nối-phần-cứng)
4. [Phần C — Cấu hình phần mềm trên Pi](#phần-c--cấu-hình-phần-mềm-trên-pi)
5. [Phần D — Lập trình firmware ESP32](#phần-d--lập-trình-firmware-esp32)
6. [Phần E — Public ra Internet qua Cloudflare](#phần-e--public-ra-internet-qua-cloudflare)
7. [Phần F — Kiểm thử end-to-end](#phần-f--kiểm-thử-end-to-end)
8. [Phần G — Vận hành và phục hồi sự cố](#phần-g--vận-hành-và-phục-hồi-sự-cố)
9. [Phụ lục — Checklist trước Buổi 1](#phụ-lục--checklist-trước-buổi-1)

---

## 1. Kiến trúc tổng thể

```
[ESP32 + DHT22 + RC522]
        │
        │ MQTT pub (LAN, port 1883)
        ▼
[Raspberry Pi 4]
  ├─ Mosquitto MQTT broker (1883 TCP, 9001 WebSocket)
  ├─ Camera Pi → MJPEG stream (port 8080)
  ├─ FastAPI REST bridge (port 8000)
  │   └─ SQLite buffer 24h
  └─ Cloudflared tunnel agent
        │
        │ HTTPS/WSS qua Cloudflare
        ▼
[Sinh viên 7 nhóm]
  ├─ wss://mqtt.labaiotdnu.app  (real-time)
  ├─ https://api.labaiotdnu.app  (REST fallback)
  └─ https://camera.labaiotdnu.app  (video)
```

**Nguyên tắc thiết kế:**

- Pi là **edge gateway**, không phải nơi xử lý nghiệp vụ. Pi chỉ ingest từ thiết bị và expose ra cho sinh viên.
- 3 đường truy cập song song (MQTT/REST/dataset dump) để có fallback khi 1 đường hỏng.
- Mọi service trên Pi chạy dưới `systemd` để tự khởi động lại khi crash.

---

## Phần A — Mua sắm và chuẩn bị vật lý

### A.1. Danh sách mua sắm chính thức

| STT | Hạng mục | Số lượng | Giá tham khảo (VNĐ) | Ghi chú |
|---|---|---:|---:|---|
| 1 | Raspberry Pi 4 Model B (4GB) | 1 | 2.200.000 | Pi 5 nếu có ngân sách |
| 2 | Nguồn USB-C 5V/3A chính hãng | 1 | 350.000 | Không dùng sạc điện thoại |
| 3 | Thẻ MicroSD 64GB SanDisk Extreme | 2 | 250.000 × 2 | 1 dùng + 1 backup |
| 4 | Vỏ tản nhiệt + quạt cho Pi | 1 | 300.000 | Bắt buộc nếu chạy 24/7 |
| 5 | Camera Pi Module 3 | 1 | 800.000 | Hoặc USB webcam Logitech C270 (450k) |
| 6 | ESP32 DevKit V1 (CP2102) | 3 | 180.000 × 3 | Mua dư phòng cháy |
| 7 | Cảm biến DHT22 (loại module 3 chân) | 2 | 90.000 × 2 | Có sẵn pull-up resistor |
| 8 | Module RFID RC522 + 5 thẻ Mifare | 2 | 70.000 × 2 | Mua kèm thẻ trắng |
| 9 | Breadboard 830 lỗ + jumper wire | 1 bộ | 100.000 | M-M, M-F, F-F mỗi loại 20 sợi |
| 10 | UPS mini cho Pi (Geekworm/PiSugar) | 1 | 1.200.000 | Quan trọng, tránh hỏng SD |
| 11 | Cáp Ethernet Cat6 3m | 1 | 80.000 | Ưu tiên hơn WiFi |
| 12 | Hộp đựng Pi có lỗ thoát khí | 1 | 200.000 | Bảo vệ vật lý |

**Tổng dự toán: ~6.5 triệu VNĐ** (chưa tính phí ship và phụ kiện vặt).

### A.2. Tài khoản và đăng ký dịch vụ

| Dịch vụ | Mục đích | Phí | Thời gian setup |
|---|---|---|---|
| Cloudflare account | Tunnel + DNS | Free | 10 phút |
| Domain `.app` hoặc `.id.vn` | Subdomain cho tunnel | 250k/năm | 1 ngày chờ kích hoạt |
| GitHub Organization | Repo lớp | Free | 5 phút |
| Docker Hub account | Push image | Free | 5 phút |
| Telegram Bot (BotFather) | Cho service Alert | Free | 5 phút |

### A.3. Làm việc với phòng CNTT trường

Gửi đơn xin **trước ít nhất 2 tuần**, nội dung cần có:

- IP tĩnh nội bộ cho Pi (ví dụ `10.0.50.100/24`)
- Cho phép Pi outbound HTTPS port 443 ra Internet (cho Cloudflare Tunnel)
- Xác nhận sinh viên WiFi truy cập được Internet HTTPS bình thường (không bị proxy chặn WebSocket)
- Quyền đặt camera tại vị trí lab (cam kết dữ liệu chỉ phục vụ giảng dạy, không lưu mặt sinh viên ra ngoài kỳ học)
- Ổ cắm điện 24/7 tại vị trí Pi

---

## Phần B — Đấu nối phần cứng

### B.1. Sơ đồ wiring ESP32 → DHT22 + RC522

```
ESP32 DevKit V1            DHT22 (module 3 chân)
─────────────              ─────────────────────
3V3      ──────────────────► VCC
GPIO 4   ──────────────────► DATA
GND      ──────────────────► GND


ESP32 DevKit V1            RC522 (MFRC522)
─────────────              ────────────────
3V3      ──────────────────► VCC  (TUYỆT ĐỐI KHÔNG cắm 5V)
GND      ──────────────────► GND
GPIO 22  ──────────────────► RST
GPIO 19  ──────────────────► MISO
GPIO 23  ──────────────────► MOSI
GPIO 18  ──────────────────► SCK
GPIO 21  ──────────────────► SDA (SS)
(bỏ trống)                   IRQ
```

### B.2. Các lỗi đấu nối hay gặp

| Triệu chứng | Nguyên nhân | Xử lý |
|---|---|---|
| RC522 không đọc thẻ | Cắm VCC vào 5V → cháy chip | Thay module mới, cắm đúng 3.3V |
| DHT22 đọc NaN liên tục | Thiếu pull-up resistor 10kΩ | Mua loại module có sẵn pull-up, hoặc gắn thêm |
| ESP32 reset liên tục khi quẹt RFID | Không đủ dòng | Cấp nguồn ESP32 bằng adapter 5V/2A thay vì cổng USB laptop |
| Đọc được thẻ nhưng UID khác mỗi lần | Lỗi nguồn / nhiễu SPI | Rút ngắn dây jumper, dây dài >20cm dễ nhiễu |
| ESP32 không nạp được code | Driver CP2102 chưa cài | Cài driver Silicon Labs trên Windows |

### B.3. Test phần cứng độc lập

**Trước khi viết code phức tạp**, test từng module riêng:

```cpp
// test_dht22.ino - chỉ test cảm biến nhiệt độ
#include <DHT.h>
DHT dht(4, DHT22);
void setup() { Serial.begin(115200); dht.begin(); }
void loop() {
  Serial.printf("T=%.1f°C, H=%.1f%%\n", 
                dht.readTemperature(), dht.readHumidity());
  delay(2000);
}
```

```cpp
// test_rc522.ino - chỉ test RFID
#include <SPI.h>
#include <MFRC522.h>
MFRC522 rfid(21, 22);
void setup() { Serial.begin(115200); SPI.begin(); rfid.PCD_Init(); }
void loop() {
  if (rfid.PICC_IsNewCardPresent() && rfid.PICC_ReadCardSerial()) {
    for (byte i = 0; i < rfid.uid.size; i++) {
      Serial.printf("%02X ", rfid.uid.uidByte[i]);
    }
    Serial.println();
    rfid.PICC_HaltA();
  }
}
```

Cả 2 sketch phải chạy ổn định trước khi gộp vào firmware chính.

---

## Phần C — Cấu hình phần mềm trên Pi

### C.1. Flash OS và setup cơ bản

```bash
# Trên máy tính của bạn, dùng Raspberry Pi Imager
# Chọn: Raspberry Pi OS Lite (64-bit) - không cần Desktop GUI
# Trong Advanced Options của Imager:
#   - Set hostname: pi-smartcampus
#   - Enable SSH với password authentication
#   - Configure WiFi (backup nếu Ethernet hỏng)
#   - Set locale: Asia/Ho_Chi_Minh
```

SSH vào Pi lần đầu:

```bash
ssh pi@pi-smartcampus.local
# hoặc ssh pi@<IP_LAN>

# Update system
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl wget vim htop tmux \
    mosquitto mosquitto-clients python3-pip python3-venv \
    sqlite3 nginx
```

### C.2. Cấu hình Mosquitto MQTT Broker

```bash
# Tạo file user/password cho 7 nhóm + ESP32
sudo mosquitto_passwd -c /etc/mosquitto/passwd admin
sudo mosquitto_passwd /etc/mosquitto/passwd esp32_lab1
sudo mosquitto_passwd /etc/mosquitto/passwd esp32_lab2
sudo mosquitto_passwd /etc/mosquitto/passwd esp32_lab3
sudo mosquitto_passwd /etc/mosquitto/passwd group_iot
sudo mosquitto_passwd /etc/mosquitto/passwd group_camera
sudo mosquitto_passwd /etc/mosquitto/passwd group_access
sudo mosquitto_passwd /etc/mosquitto/passwd group_ai
sudo mosquitto_passwd /etc/mosquitto/passwd group_business
sudo mosquitto_passwd /etc/mosquitto/passwd group_alert
sudo mosquitto_passwd /etc/mosquitto/passwd group_dashboard
sudo mosquitto_passwd /etc/mosquitto/passwd bridge

# Tạo file cấu hình
sudo tee /etc/mosquitto/conf.d/default.conf > /dev/null <<EOF
# Listener TCP cho ESP32 trong LAN
listener 1883 0.0.0.0
protocol mqtt

# Listener WebSocket cho sinh viên qua Cloudflare
listener 9001 0.0.0.0
protocol websockets

# Auth
allow_anonymous false
password_file /etc/mosquitto/passwd
acl_file /etc/mosquitto/acl.conf

# Performance
max_connections 200
max_inflight_messages 50
max_queued_messages 1000
persistent_client_expiration 1h
persistence true
persistence_location /var/lib/mosquitto/

# Logging
log_dest file /var/log/mosquitto/mosquitto.log
log_dest stdout
log_type error
log_type warning
log_type notice
EOF

# Tạo ACL phân quyền topic
sudo tee /etc/mosquitto/acl.conf > /dev/null <<EOF
# Admin có toàn quyền
user admin
topic readwrite #

# Bridge có toàn quyền (subscribe để lưu DB)
user bridge
topic read campus/#

# ESP32 chỉ publish, không subscribe
user esp32_lab1
topic write campus/sensors/+
topic write campus/access/+

user esp32_lab2
topic write campus/sensors/+
topic write campus/access/+

user esp32_lab3
topic write campus/sensors/+
topic write campus/access/+

# Nhóm IoT
user group_iot
topic read campus/sensors/#
topic readwrite campus/iot/#

# Nhóm Camera
user group_camera
topic read campus/camera/#
topic readwrite campus/camera/processed/#

# Nhóm Access Gate
user group_access
topic read campus/access/#
topic read campus/sensors/#
topic readwrite campus/access/decision/#

# Nhóm AI Vision
user group_ai
topic read campus/camera/processed/#
topic readwrite campus/ai/#

# Nhóm Core Business
user group_business
topic read campus/ai/#
topic read campus/access/#
topic readwrite campus/business/#

# Nhóm Alert
user group_alert
topic read campus/business/#
topic readwrite campus/alert/#

# Nhóm Dashboard - chỉ đọc
user group_dashboard
topic read campus/#
EOF

# Khởi động
sudo systemctl restart mosquitto
sudo systemctl enable mosquitto
sudo systemctl status mosquitto
```

**Test ngay trên Pi:**

```bash
# Terminal 1
mosquitto_sub -h localhost -u admin -P <password> -t '$SYS/#' -v

# Terminal 2
mosquitto_pub -h localhost -u admin -P <password> \
  -t 'campus/sensors/test' -m '{"hello":"world"}'
```

### C.3. REST API Bridge (FastAPI + SQLite)

```bash
# Tạo working directory
sudo mkdir -p /opt/campus-bridge
sudo chown pi:pi /opt/campus-bridge
cd /opt/campus-bridge

# Virtual env
python3 -m venv venv
source venv/bin/activate
pip install fastapi uvicorn paho-mqtt python-dotenv
```

Tạo file `/opt/campus-bridge/bridge.py`:

```python
"""
REST API Bridge - Pi gateway
Subscribe MQTT, lưu SQLite, expose REST API cho sinh viên fallback
"""
import sqlite3
import json
import time
import os
from threading import Thread
from contextlib import contextmanager
from fastapi import FastAPI, HTTPException, Query
from fastapi.middleware.cors import CORSMiddleware
import paho.mqtt.client as mqtt
import uvicorn

DB_PATH = "/var/lib/campus/data.db"
MQTT_HOST = "localhost"
MQTT_PORT = 1883
MQTT_USER = "bridge"
MQTT_PASS = os.getenv("BRIDGE_PASS", "change_me")

app = FastAPI(title="Smart Campus Data Bridge", version="1.0")

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_methods=["GET"],
    allow_headers=["*"],
)


@contextmanager
def db_conn():
    conn = sqlite3.connect(DB_PATH, timeout=5)
    conn.row_factory = sqlite3.Row
    try:
        yield conn
    finally:
        conn.close()


def init_db():
    os.makedirs(os.path.dirname(DB_PATH), exist_ok=True)
    with db_conn() as conn:
        conn.executescript("""
            CREATE TABLE IF NOT EXISTS sensors (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                ts INTEGER NOT NULL,
                device_id TEXT NOT NULL,
                temperature REAL,
                humidity REAL,
                received_at INTEGER DEFAULT (strftime('%s','now')*1000)
            );
            CREATE INDEX IF NOT EXISTS idx_sensors_ts ON sensors(ts DESC);
            CREATE INDEX IF NOT EXISTS idx_sensors_device ON sensors(device_id);

            CREATE TABLE IF NOT EXISTS rfid_events (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                ts INTEGER NOT NULL,
                device_id TEXT NOT NULL,
                card_uid TEXT NOT NULL,
                event TEXT,
                received_at INTEGER DEFAULT (strftime('%s','now')*1000)
            );
            CREATE INDEX IF NOT EXISTS idx_rfid_ts ON rfid_events(ts DESC);
            CREATE INDEX IF NOT EXISTS idx_rfid_card ON rfid_events(card_uid);
        """)
        conn.commit()


def on_mqtt_message(client, userdata, msg):
    try:
        payload = json.loads(msg.payload.decode())
        with db_conn() as conn:
            if msg.topic.startswith("campus/sensors/"):
                conn.execute(
                    """INSERT INTO sensors (ts, device_id, temperature, humidity)
                       VALUES (?, ?, ?, ?)""",
                    (payload.get("timestamp"), payload.get("device_id"),
                     payload.get("temperature"), payload.get("humidity"))
                )
            elif msg.topic.startswith("campus/access/rfid"):
                conn.execute(
                    """INSERT INTO rfid_events (ts, device_id, card_uid, event)
                       VALUES (?, ?, ?, ?)""",
                    (payload.get("timestamp"), payload.get("device_id"),
                     payload.get("card_uid"), payload.get("event", "detected"))
                )
            conn.commit()
    except Exception as e:
        print(f"[MQTT] Error processing {msg.topic}: {e}")


def mqtt_worker():
    client = mqtt.Client(client_id="bridge-pi")
    client.username_pw_set(MQTT_USER, MQTT_PASS)
    client.on_message = on_mqtt_message
    client.on_connect = lambda c, u, f, rc: print(f"[MQTT] Connected rc={rc}")
    client.connect(MQTT_HOST, MQTT_PORT, keepalive=60)
    client.subscribe("campus/sensors/#")
    client.subscribe("campus/access/#")
    client.loop_forever()


@app.get("/")
def root():
    return {
        "service": "Smart Campus Data Bridge",
        "endpoints": [
            "/sensors/latest", "/sensors/by-device/{id}",
            "/access/recent", "/access/by-card/{uid}",
            "/health", "/stats"
        ]
    }


@app.get("/health")
def health():
    try:
        with db_conn() as conn:
            row = conn.execute("SELECT COUNT(*) as n FROM sensors").fetchone()
            sensor_count = row["n"]
            row = conn.execute("SELECT COUNT(*) as n FROM rfid_events").fetchone()
            rfid_count = row["n"]
        return {
            "status": "ok",
            "uptime_check": time.time(),
            "sensor_records": sensor_count,
            "rfid_records": rfid_count
        }
    except Exception as e:
        raise HTTPException(503, str(e))


@app.get("/stats")
def stats():
    with db_conn() as conn:
        sensor_24h = conn.execute(
            "SELECT COUNT(*) as n FROM sensors WHERE ts > ?",
            (int((time.time() - 86400) * 1000),)
        ).fetchone()["n"]
        rfid_24h = conn.execute(
            "SELECT COUNT(*) as n FROM rfid_events WHERE ts > ?",
            (int((time.time() - 86400) * 1000),)
        ).fetchone()["n"]
        latest_sensor = conn.execute(
            "SELECT * FROM sensors ORDER BY id DESC LIMIT 1"
        ).fetchone()
    return {
        "sensors_24h": sensor_24h,
        "rfid_events_24h": rfid_24h,
        "latest_sensor_age_seconds": (
            (time.time() * 1000 - latest_sensor["ts"]) / 1000
            if latest_sensor else None
        )
    }


@app.get("/sensors/latest")
def sensors_latest(
    limit: int = Query(10, ge=1, le=100),
    device_id: str | None = None
):
    """Lấy N bản ghi sensor mới nhất"""
    with db_conn() as conn:
        if device_id:
            rows = conn.execute(
                """SELECT ts, device_id, temperature, humidity
                   FROM sensors WHERE device_id=? ORDER BY id DESC LIMIT ?""",
                (device_id, limit)
            ).fetchall()
        else:
            rows = conn.execute(
                """SELECT ts, device_id, temperature, humidity
                   FROM sensors ORDER BY id DESC LIMIT ?""",
                (limit,)
            ).fetchall()
    return [dict(r) for r in rows]


@app.get("/access/recent")
def access_recent(
    minutes: int = Query(5, ge=1, le=1440),
    device_id: str | None = None
):
    """Lấy các RFID event trong X phút gần nhất"""
    cutoff = int((time.time() - minutes * 60) * 1000)
    with db_conn() as conn:
        if device_id:
            rows = conn.execute(
                """SELECT ts, device_id, card_uid, event
                   FROM rfid_events WHERE ts > ? AND device_id=?
                   ORDER BY id DESC""",
                (cutoff, device_id)
            ).fetchall()
        else:
            rows = conn.execute(
                """SELECT ts, device_id, card_uid, event
                   FROM rfid_events WHERE ts > ? ORDER BY id DESC""",
                (cutoff,)
            ).fetchall()
    return [dict(r) for r in rows]


@app.get("/access/by-card/{card_uid}")
def access_by_card(card_uid: str, limit: int = 20):
    """Lịch sử của 1 thẻ RFID"""
    with db_conn() as conn:
        rows = conn.execute(
            """SELECT ts, device_id, event FROM rfid_events
               WHERE card_uid=? ORDER BY id DESC LIMIT ?""",
            (card_uid.upper(), limit)
        ).fetchall()
    return [dict(r) for r in rows]


if __name__ == "__main__":
    init_db()
    Thread(target=mqtt_worker, daemon=True).start()
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

Tạo systemd service `/etc/systemd/system/campus-bridge.service`:

```ini
[Unit]
Description=Smart Campus Data Bridge
After=network.target mosquitto.service
Requires=mosquitto.service

[Service]
Type=simple
User=pi
WorkingDirectory=/opt/campus-bridge
Environment="BRIDGE_PASS=<password_bridge_user>"
ExecStart=/opt/campus-bridge/venv/bin/python bridge.py
Restart=always
RestartSec=10
StandardOutput=append:/var/log/campus-bridge.log
StandardError=append:/var/log/campus-bridge.log

[Install]
WantedBy=multi-user.target
```

Kích hoạt:

```bash
sudo systemctl daemon-reload
sudo systemctl enable campus-bridge
sudo systemctl start campus-bridge
sudo systemctl status campus-bridge

# Test
curl http://localhost:8000/health
curl http://localhost:8000/stats
```

### C.4. Dump dataset hàng ngày (fallback đường 3)

Tạo script `/opt/campus-bridge/dump_daily.sh`:

```bash
#!/bin/bash
DATE=$(date +%Y-%m-%d)
OUTPUT_DIR=/var/www/html/datasets
mkdir -p $OUTPUT_DIR

sqlite3 -json /var/lib/campus/data.db \
  "SELECT * FROM sensors WHERE ts > (strftime('%s','now','-1 day')*1000)" \
  > $OUTPUT_DIR/sensors-$DATE.json

sqlite3 -json /var/lib/campus/data.db \
  "SELECT * FROM rfid_events WHERE ts > (strftime('%s','now','-1 day')*1000)" \
  > $OUTPUT_DIR/rfid-$DATE.json

# Xóa file cũ hơn 30 ngày
find $OUTPUT_DIR -name "*.json" -mtime +30 -delete
```

Cron job:

```bash
chmod +x /opt/campus-bridge/dump_daily.sh
echo "5 0 * * * pi /opt/campus-bridge/dump_daily.sh" | sudo tee /etc/cron.d/campus-dump
```

---

## Phần D — Lập trình firmware ESP32

### D.1. Thiết lập Arduino IDE

1. Cài Arduino IDE 2.x từ arduino.cc
2. Thêm board manager URL: `https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json`
3. Cài board: Tools → Board Manager → "esp32" by Espressif
4. Cài thư viện qua Library Manager:
   - `DHT sensor library` (Adafruit)
   - `Adafruit Unified Sensor`
   - `MFRC522` (GithubCommunity)
   - `PubSubClient` (Nick O'Leary)
   - `ArduinoJson` (Benoit Blanchon)

### D.2. Firmware production

File `esp32_firmware/main.ino`:

```cpp
#include <WiFi.h>
#include <PubSubClient.h>
#include <DHT.h>
#include <SPI.h>
#include <MFRC522.h>
#include <ArduinoJson.h>

// ========== CẤU HÌNH ==========
const char* WIFI_SSID = "TenWiFi";
const char* WIFI_PASS = "MatKhauWiFi";
const char* MQTT_BROKER = "192.168.1.100";  // IP Pi trong LAN
const int   MQTT_PORT = 1883;
const char* MQTT_USER = "esp32_lab1";
const char* MQTT_PASS = "matkhau_esp32";
const char* DEVICE_ID = "esp32-lab1";

// Pin
#define DHT_PIN     4
#define DHT_TYPE    DHT22
#define RFID_SS     21
#define RFID_RST    22

// Topic
const char* TOPIC_TELEMETRY = "campus/sensors/telemetry";
const char* TOPIC_RFID      = "campus/access/rfid";
const char* TOPIC_STATUS    = "campus/sensors/status";

// Timing
const unsigned long TELEMETRY_INTERVAL = 5000;
const unsigned long WIFI_CHECK_INTERVAL = 30000;
const unsigned long RFID_DEBOUNCE = 2000;

// ========== OBJECTS ==========
DHT dht(DHT_PIN, DHT_TYPE);
MFRC522 rfid(RFID_SS, RFID_RST);
WiFiClient wifiClient;
PubSubClient mqtt(wifiClient);

unsigned long lastTelemetry = 0;
unsigned long lastWifiCheck = 0;
unsigned long lastRfidRead = 0;
String lastCardUid = "";

// ========== WIFI ==========
void connectWiFi() {
  Serial.print("[WiFi] Connecting to ");
  Serial.println(WIFI_SSID);
  WiFi.mode(WIFI_STA);
  WiFi.begin(WIFI_SSID, WIFI_PASS);
  
  int retry = 0;
  while (WiFi.status() != WL_CONNECTED && retry < 30) {
    delay(500);
    Serial.print(".");
    retry++;
  }
  
  if (WiFi.status() == WL_CONNECTED) {
    Serial.println("\n[WiFi] Connected. IP: " + WiFi.localIP().toString());
  } else {
    Serial.println("\n[WiFi] FAILED. Restarting...");
    ESP.restart();
  }
}

void checkWiFi() {
  if (WiFi.status() != WL_CONNECTED) {
    Serial.println("[WiFi] Lost connection, reconnecting...");
    WiFi.disconnect();
    delay(1000);
    connectWiFi();
  }
}

// ========== MQTT ==========
void connectMQTT() {
  while (!mqtt.connected()) {
    Serial.print("[MQTT] Connecting...");
    
    // Last Will - báo offline nếu mất kết nối đột ngột
    if (mqtt.connect(DEVICE_ID, MQTT_USER, MQTT_PASS,
                     TOPIC_STATUS, 1, true, "{\"status\":\"offline\"}")) {
      Serial.println(" OK");
      
      // Báo online
      StaticJsonDocument<128> doc;
      doc["device_id"] = DEVICE_ID;
      doc["status"] = "online";
      doc["ip"] = WiFi.localIP().toString();
      char buf[128];
      serializeJson(doc, buf);
      mqtt.publish(TOPIC_STATUS, buf, true);
    } else {
      Serial.printf(" FAILED rc=%d, retry in 5s\n", mqtt.state());
      delay(5000);
    }
  }
}

// ========== SENSOR ==========
void publishTelemetry() {
  float temp = dht.readTemperature();
  float humid = dht.readHumidity();
  
  if (isnan(temp) || isnan(humid)) {
    Serial.println("[DHT] Read failed");
    return;
  }
  
  StaticJsonDocument<256> doc;
  doc["device_id"] = DEVICE_ID;
  doc["timestamp"] = (long long)time(nullptr) * 1000 + (millis() % 1000);
  doc["temperature"] = round(temp * 100) / 100.0;
  doc["humidity"] = round(humid * 100) / 100.0;
  doc["rssi"] = WiFi.RSSI();
  
  char payload[256];
  size_t n = serializeJson(doc, payload);
  
  if (mqtt.publish(TOPIC_TELEMETRY, payload, n)) {
    Serial.printf("[PUB] %s\n", payload);
  } else {
    Serial.println("[PUB] Failed");
  }
}

// ========== RFID ==========
void checkRFID() {
  if (!rfid.PICC_IsNewCardPresent()) return;
  if (!rfid.PICC_ReadCardSerial()) return;
  
  String uid = "";
  for (byte i = 0; i < rfid.uid.size; i++) {
    if (rfid.uid.uidByte[i] < 0x10) uid += "0";
    uid += String(rfid.uid.uidByte[i], HEX);
  }
  uid.toUpperCase();
  
  // Debounce: không gửi lại cùng UID trong 2 giây
  if (uid == lastCardUid && (millis() - lastRfidRead) < RFID_DEBOUNCE) {
    rfid.PICC_HaltA();
    return;
  }
  
  lastCardUid = uid;
  lastRfidRead = millis();
  
  StaticJsonDocument<256> doc;
  doc["device_id"] = DEVICE_ID;
  doc["timestamp"] = (long long)time(nullptr) * 1000 + (millis() % 1000);
  doc["card_uid"] = uid;
  doc["event"] = "card_detected";
  
  char payload[256];
  size_t n = serializeJson(doc, payload);
  mqtt.publish(TOPIC_RFID, payload, n);
  Serial.printf("[RFID] %s\n", payload);
  
  rfid.PICC_HaltA();
  rfid.PCD_StopCrypto1();
}

// ========== MAIN ==========
void setup() {
  Serial.begin(115200);
  delay(1000);
  
  Serial.println("\n=== Smart Campus ESP32 Node ===");
  Serial.println("Device: " + String(DEVICE_ID));
  
  dht.begin();
  SPI.begin();
  rfid.PCD_Init();
  
  connectWiFi();
  
  // Sync NTP để có timestamp đúng
  configTime(7 * 3600, 0, "pool.ntp.org", "time.google.com");
  delay(2000);
  
  mqtt.setServer(MQTT_BROKER, MQTT_PORT);
  mqtt.setKeepAlive(60);
  mqtt.setBufferSize(512);
  connectMQTT();
}

void loop() {
  // Health check WiFi
  if (millis() - lastWifiCheck > WIFI_CHECK_INTERVAL) {
    checkWiFi();
    lastWifiCheck = millis();
  }
  
  // Health check MQTT
  if (!mqtt.connected()) {
    connectMQTT();
  }
  mqtt.loop();
  
  // RFID liên tục
  checkRFID();
  
  // Telemetry định kỳ
  if (millis() - lastTelemetry > TELEMETRY_INTERVAL) {
    publishTelemetry();
    lastTelemetry = millis();
  }
  
  delay(50);
}
```

### D.3. Quy trình nạp và verify

```
1. Cắm ESP32 vào laptop qua USB
2. Arduino IDE → Tools → Board → ESP32 Dev Module
3. Tools → Port → /dev/ttyUSB0 (Linux) hoặc COM3 (Windows)
4. Sửa WIFI_SSID, WIFI_PASS, MQTT_BROKER trong code
5. Upload (Ctrl+U)
6. Mở Serial Monitor (115200 baud)
7. Verify thấy:
   - [WiFi] Connected. IP: 192.168.x.x
   - [MQTT] Connecting... OK
   - [PUB] {"device_id":...} mỗi 5s
```

---

## Phần E — Public ra Internet qua Cloudflare

### E.1. Cài Cloudflared

```bash
# Trên Pi (arm64)
curl -L --output cloudflared.deb \
  https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-arm64.deb
sudo dpkg -i cloudflared.deb

# Login (mở browser link, đăng nhập Cloudflare, chọn domain)
cloudflared tunnel login

# Tạo tunnel
cloudflared tunnel create smartcampus
# Ghi nhớ Tunnel ID, ví dụ: a1b2c3d4-...
```

### E.2. Cấu hình tunnel

File `/etc/cloudflared/config.yml`:

```yaml
tunnel: <TUNNEL_ID_CUA_BAN>
credentials-file: /root/.cloudflared/<TUNNEL_ID>.json

ingress:
  # Camera stream
  - hostname: camera.labaiotdnu.app
    service: http://localhost:8080
    originRequest:
      noTLSVerify: true
      connectTimeout: 30s

  # REST API Bridge
  - hostname: api.labaiotdnu.app
    service: http://localhost:8000
    originRequest:
      noTLSVerify: true

  # MQTT over WebSocket
  - hostname: mqtt.labaiotdnu.app
    service: http://localhost:9001
    originRequest:
      noTLSVerify: true
      keepAliveTimeout: 90s

  # Dataset download
  - hostname: dataset.labaiotdnu.app
    service: http://localhost:80
    originRequest:
      noTLSVerify: true

  - service: http_status:404
```

### E.3. Đăng ký DNS

```bash
cloudflared tunnel route dns smartcampus camera.labaiotdnu.app
cloudflared tunnel route dns smartcampus api.labaiotdnu.app
cloudflared tunnel route dns smartcampus mqtt.labaiotdnu.app
cloudflared tunnel route dns smartcampus dataset.labaiotdnu.app
```

### E.4. Chạy như systemd service

```bash
sudo cloudflared service install
sudo systemctl enable cloudflared
sudo systemctl start cloudflared
sudo systemctl status cloudflared

# Xem log
sudo journalctl -u cloudflared -f
```

### E.5. (Tuỳ chọn) Bảo vệ bằng Cloudflare Access

Trên Cloudflare Dashboard → Zero Trust → Access → Applications:

1. Tạo Application cho mỗi hostname
2. Set policy: chỉ cho phép email kết thúc bằng `@school.edu.vn`
3. Sinh viên truy cập sẽ phải đăng nhập Google Workspace của trường

Cách này tốt hơn nhiều so với truyền key qua query string.

---

## Phần F — Kiểm thử end-to-end

### F.1. Script verify tự động

Tạo file `verify_pipeline.py` chạy trên laptop bạn (KHÔNG phải Pi):

```python
"""
Verify toàn bộ pipeline trước khi cho sinh viên dùng
Chạy: python verify_pipeline.py
"""
import requests
import paho.mqtt.client as mqtt
import time
import sys
from datetime import datetime

# CẤU HÌNH - sửa theo domain của bạn
DOMAIN = "labaiotdnu.app"
API_URL = f"https://api.{DOMAIN}"
MQTT_HOST = f"mqtt.{DOMAIN}"
CAMERA_URL = f"https://camera.{DOMAIN}"
TEST_USER = "group_dashboard"
TEST_PASS = "your_password"

results = {"pass": [], "fail": []}

def check(name, ok, detail=""):
    if ok:
        results["pass"].append(name)
        print(f"  ✓ {name}")
    else:
        results["fail"].append((name, detail))
        print(f"  ✗ {name} -- {detail}")

print(f"\n=== Verify Pipeline @ {datetime.now()} ===\n")

# === Test 1: REST API ===
print("[1] REST API Bridge")
try:
    r = requests.get(f"{API_URL}/health", timeout=10)
    check("Health endpoint", r.status_code == 200, f"HTTP {r.status_code}")
    
    r = requests.get(f"{API_URL}/sensors/latest?limit=1", timeout=10)
    data = r.json()
    check("Sensor data có sẵn", len(data) > 0,
          "DB rỗng - ESP32 chưa publish?")
    
    if data:
        last = data[0]
        age = (time.time() * 1000 - last['ts']) / 1000
        check("Sensor data tươi (<60s)", age < 60, f"Age = {age:.0f}s")
        check("Schema đúng",
              all(k in last for k in ['ts', 'device_id', 'temperature', 'humidity']),
              f"Missing keys")
    
    r = requests.get(f"{API_URL}/access/recent?minutes=60", timeout=10)
    check("RFID endpoint hoạt động", r.status_code == 200, f"HTTP {r.status_code}")
    
except Exception as e:
    check("REST API connectivity", False, str(e))

# === Test 2: MQTT WebSocket ===
print("\n[2] MQTT WebSocket via Cloudflare")
received = []
connected = [False]

def on_connect(c, u, f, rc):
    connected[0] = (rc == 0)

def on_message(c, u, msg):
    received.append((msg.topic, msg.payload.decode()[:80]))

try:
    client = mqtt.Client(transport="websockets")
    client.username_pw_set(TEST_USER, TEST_PASS)
    client.tls_set()
    client.on_connect = on_connect
    client.on_message = on_message
    client.connect(MQTT_HOST, 443, keepalive=60)
    client.loop_start()
    
    time.sleep(3)
    check("MQTT connect qua WSS", connected[0], "Không connect được")
    
    if connected[0]:
        client.subscribe("campus/sensors/#")
        client.subscribe("campus/access/#")
        print("  ... chờ 20s để nhận message ...")
        time.sleep(20)
        
        check("Nhận được sensor message",
              any("sensors" in t for t, _ in received),
              f"Received topics: {[t for t,_ in received]}")
    
    client.loop_stop()
    client.disconnect()
except Exception as e:
    check("MQTT WebSocket", False, str(e))

# === Test 3: Camera ===
print("\n[3] Camera stream")
try:
    r = requests.get(f"{CAMERA_URL}/snapshot", timeout=10)
    ct = r.headers.get('content-type', '')
    check("Camera snapshot trả JPEG", ct.startswith('image/'),
          f"Content-Type: {ct}")
    check("Frame > 1KB", len(r.content) > 1024,
          f"Size: {len(r.content)} bytes")
except Exception as e:
    check("Camera connectivity", False, str(e))

# === Test 4: Latency ===
print("\n[4] Latency")
latencies = []
for _ in range(5):
    start = time.time()
    try:
        requests.get(f"{API_URL}/health", timeout=5)
        latencies.append((time.time() - start) * 1000)
    except:
        pass

if latencies:
    avg = sum(latencies) / len(latencies)
    p95 = sorted(latencies)[int(len(latencies) * 0.95)]
    check(f"Latency trung bình < 500ms", avg < 500, f"{avg:.0f}ms")
    check(f"Latency p95 < 1000ms", p95 < 1000, f"{p95:.0f}ms")

# === Tổng kết ===
print(f"\n{'='*50}")
total = len(results['pass']) + len(results['fail'])
print(f"Kết quả: {len(results['pass'])}/{total} PASS")

if results['fail']:
    print("\nCác lỗi cần fix:")
    for name, detail in results['fail']:
        print(f"  • {name}")
        print(f"    {detail}")
    sys.exit(1)
else:
    print("\nTất cả pass. Sẵn sàng cho sinh viên.")
    sys.exit(0)
```

### F.2. Soak test 24h

Trước khi cho sinh viên dùng, chạy soak test 1 ngày để phát hiện memory leak, disconnect ngẫu nhiên:

```bash
# Trên laptop bạn
nohup python verify_pipeline.py > soak.log 2>&1 &
# Hoặc dùng watch
watch -n 600 python verify_pipeline.py  # chạy mỗi 10 phút
```

Sau 24h, kiểm tra log: nếu có lần nào fail → tìm hiểu nguyên nhân trước khi vào lớp.

---

## Phần G — Vận hành và phục hồi sự cố

### G.1. Monitoring sống

Mở 3 terminal trên Pi qua tmux để giám sát:

```bash
tmux new -s monitor

# Window 1: MQTT broker stats
mosquitto_sub -h localhost -u admin -P <pass> -t '$SYS/broker/#' -v

# Window 2: Bridge log
sudo journalctl -u campus-bridge -f

# Window 3: Tunnel log
sudo journalctl -u cloudflared -f
```

### G.2. Bảng tra cứu sự cố

| Triệu chứng | Kiểm tra | Hành động |
|---|---|---|
| Sinh viên không subscribe được MQTT | `systemctl status mosquitto` | `sudo systemctl restart mosquitto` |
| REST API trả 502 | `systemctl status campus-bridge` | `sudo systemctl restart campus-bridge` |
| Tunnel không trả response | `systemctl status cloudflared` | `sudo systemctl restart cloudflared` |
| ESP32 ngừng publish | Serial Monitor có lỗi WiFi? | Power cycle ESP32, kiểm tra WiFi |
| Sensor data cũ trong DB | `curl localhost:8000/stats` | Check ESP32, check Mosquitto log |
| SD card đầy | `df -h` | Xoá log cũ: `sudo journalctl --vacuum-time=7d` |
| Pi nóng, throttle | `vcgencmd measure_temp` | Tăng tản nhiệt, hạ tải |

### G.3. Backup định kỳ

```bash
# /opt/campus-bridge/backup.sh
#!/bin/bash
BACKUP_DIR=/home/pi/backups
mkdir -p $BACKUP_DIR
DATE=$(date +%Y%m%d-%H%M)

# Backup DB
sqlite3 /var/lib/campus/data.db ".backup $BACKUP_DIR/data-$DATE.db"

# Backup config
tar czf $BACKUP_DIR/config-$DATE.tar.gz \
    /etc/mosquitto/ \
    /etc/cloudflared/ \
    /opt/campus-bridge/bridge.py \
    /etc/systemd/system/campus-bridge.service

# Giữ 7 ngày
find $BACKUP_DIR -mtime +7 -delete
```

Cron mỗi 6 tiếng:

```bash
echo "0 */6 * * * pi /opt/campus-bridge/backup.sh" | sudo tee -a /etc/crontab
```

### G.4. Phương án dự phòng khi sự cố giữa buổi học

| Sự cố | Plan B | Thời gian phục hồi |
|---|---|---|
| Pi sập nguồn | UPS giữ 5-10 phút, kịp shutdown sạch | 0s nếu có UPS |
| Pi crash | systemd restart tự động | 30s |
| WiFi trường sập | Hotspot 4G điện thoại bạn | 2 phút |
| Cloudflare Tunnel sập | Sinh viên dùng dataset dump tĩnh | 0s, link sẵn |
| ESP32 cháy | Cắm con dự phòng, code đã nạp sẵn | 5 phút |
| Camera Pi hỏng | Dùng USB webcam dự phòng | 10 phút |
| SD card hỏng | Cắm SD backup, image đã chuẩn bị | 15 phút |

---

## Phụ lục — Checklist trước Buổi 1

### Checklist T-2 tuần

- [ ] Đã đặt mua đủ phần cứng (Phần A.1)
- [ ] Đã gửi đơn phòng CNTT về IP/port/camera
- [ ] Đã mua/sở hữu domain
- [ ] Đã tạo Cloudflare account và verify domain
- [ ] Đã tạo GitHub Organization cho lớp

### Checklist T-1 tuần

- [ ] Pi đã flash OS, SSH được
- [ ] Mosquitto chạy, test pub/sub local OK
- [ ] FastAPI Bridge chạy, `curl localhost:8000/health` OK
- [ ] ESP32 #1 nạp firmware, publish vào Pi OK
- [ ] Cloudflared tunnel chạy, 4 hostname phân giải đúng
- [ ] Verify script chạy 100% pass
- [ ] Camera Pi stream được qua tunnel
- [ ] Đã chuẩn bị tài khoản MQTT cho 7 nhóm
- [ ] Đã chuẩn bị 2 ESP32 dự phòng (nạp sẵn code)
- [ ] Đã backup image SD card sang thẻ thứ 2

### Checklist T-1 ngày

- [ ] Đặt Pi vào vị trí cố định ở lab
- [ ] Cắm điện, Ethernet, kiểm tra status đèn
- [ ] Chạy verify script lần cuối từ mạng trường
- [ ] Soak test 24h không có fail
- [ ] In sẵn bảng tra cứu sự cố để mang đến lớp
- [ ] Chuẩn bị hotspot 4G phòng hờ
- [ ] Mở sẵn tmux monitor session

### Checklist 30 phút đầu Buổi 1

- [ ] Mỗi nhóm `curl https://api.labaiotdnu.app/health` thành công
- [ ] Mỗi nhóm subscribe được MQTT topic của mình
- [ ] Camera stream xem được trên trình duyệt sinh viên
- [ ] Quẹt thử thẻ RFID, sinh viên thấy event xuất hiện

---

## Liên hệ và tài liệu liên quan

- Repo nguồn: `<sẽ tạo sau khi chốt cấu trúc>`
- Tài liệu sinh viên: `STUDENT_GUIDE.md` (build sau khi pipeline ổn định)
- OpenAPI specs: `openapi/` folder trong repo
- MQTT topic registry: `MQTT_TOPICS.md` trong repo

