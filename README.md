# Raycool Sensor Data Processor API

AWS Lambda service ที่รับข้อมูลจาก sensor แล้วบันทึกลง **DynamoDB** และ **S3 Data Lake**

---

## Endpoint

```
POST https://6cq2hsx83h.execute-api.ap-southeast-1.amazonaws.com/data/raycool-in
```

| Item           | Value                        |
| -------------- | ---------------------------- |
| **Method**     | `POST`                       |
| **Content-Type** | `application/json`         |
| **Region**     | `ap-southeast-1` (Singapore) |

---

## Request Body

รองรับข้อมูล sensor 3 ประเภท:

### 1. `temp_humid` — อุณหภูมิและความชื้น

```json
{
  "sensor_id": "sensor_th_001",
  "type": "temp_humid",
  "payload": {
    "temp": 27.5,
    "humid": 68.2
  }
}
```

| Field            | Type   | Description          |
| ---------------- | ------ | -------------------- |
| `payload.temp`   | number | อุณหภูมิ (°C)        |
| `payload.humid`  | number | ความชื้นสัมพัทธ์ (%) |

### 2. `surface_temp` — อุณหภูมิพื้นผิว

```json
{
  "sensor_id": "sensor_st_001",
  "type": "surface_temp",
  "payload": {
    "temp": 31.8
  }
}
```

| Field          | Type   | Description              |
| -------------- | ------ | ------------------------ |
| `payload.temp` | number | อุณหภูมิพื้นผิว (°C)     |

### 3. `meter` — มิเตอร์ไฟฟ้า

```json
{
  "sensor_id": "sensor_meter_001",
  "type": "meter",
  "payload": {
    "current": 4.25,
    "voltage": 228.6,
    "instantenous_electricPower": 971.55,
    "integrated_electricPower": 12450.8
  }
}
```

| Field                               | Type   | Description                  |
| ----------------------------------- | ------ | ---------------------------- |
| `payload.current`                   | number | กระแสไฟฟ้า (A)               |
| `payload.voltage`                   | number | แรงดันไฟฟ้า (V)              |
| `payload.instantenous_electricPower`| number | กำลังไฟฟ้าขณะนั้น (W)        |
| `payload.integrated_electricPower`  | number | กำลังไฟฟ้าสะสม (Wh)          |

---

## Common Fields

| Field       | Type   | Required | Description                                          |
| ----------- | ------ | -------- | ---------------------------------------------------- |
| `sensor_id` | string | ✅       | รหัสเซ็นเซอร์ เช่น `sensor_th_001`                   |
| `type`      | string | ✅       | ประเภทเซ็นเซอร์: `temp_humid`, `surface_temp`, `meter` |
| `payload`   | object | ✅       | ข้อมูลจากเซ็นเซอร์ (แตกต่างตาม type)                 |

---

## Response

### ✅ Success — `200 OK`

```json
{
  "status": "ok"
}
```

### ❌ Error — `500 Internal Server Error`

```json
{
  "status": "error",
  "message": "Invalid payload: missing sensor_id, type, or payload"
}
```

---

## Data Storage

### DynamoDB — Table: `telemetry`

| Attribute    | Type   | Key | Description                                      |
| ------------ | ------ | --- | ------------------------------------------------ |
| `systemID`   | String | PK  | ค่าจาก `sensor_id`                                |
| `timestamp`  | Number | SK  | Unix timestamp (milliseconds)                    |
| `data`       | String | —   | JSON string ของ `{ type, ...payload }`           |
| `location`   | String | —   | ค่าเริ่มต้น `"rangsit"`                           |
| `sensorID`   | String | —   | ค่าจาก `type`                                    |
| `sensorName` | String | —   | ค่าจาก `type`                                    |
| `ttl`        | Number | —   | Unix timestamp (seconds) — หมดอายุหลัง **90 วัน** |

**ตัวอย่าง item ใน DynamoDB:**

```json
{
  "systemID": "sensor_th_001",
  "timestamp": 1741585200000,
  "data": "{\"type\":\"temp_humid\",\"temp\":27.5,\"humid\":68.2}",
  "location": "rangsit",
  "sensorID": "temp_humid",
  "sensorName": "temp_humid",
  "ttl": 1749361200
}
```

### S3 — Bucket: `iam-datalake`

ข้อมูลจะถูกเก็บแบบ partitioned path:

```
s3://iam-datalake/systemID={sensor_id}/year=YYYY/month=MM/day=DD/{type}_{timestamp}.json
```

**ตัวอย่าง path:**

```
s3://iam-datalake/systemID=sensor_th_001/year=2026/month=03/day=10/temp_humid_1741585200000.json
```

---

## cURL Examples

### ส่งข้อมูล temp_humid

```bash
curl -X POST https://6cq2hsx83h.execute-api.ap-southeast-1.amazonaws.com/data/raycool-in \
  -H "Content-Type: application/json" \
  -d '{
    "sensor_id": "sensor_th_001",
    "type": "temp_humid",
    "payload": { "temp": 27.5, "humid": 68.2 }
  }'
```

### ส่งข้อมูล surface_temp

```bash
curl -X POST https://6cq2hsx83h.execute-api.ap-southeast-1.amazonaws.com/data/raycool-in \
  -H "Content-Type: application/json" \
  -d '{
    "sensor_id": "sensor_st_001",
    "type": "surface_temp",
    "payload": { "temp": 31.8 }
  }'
```

### ส่งข้อมูล meter

```bash
curl -X POST https://6cq2hsx83h.execute-api.ap-southeast-1.amazonaws.com/data/raycool-in \
  -H "Content-Type: application/json" \
  -d '{
    "sensor_id": "sensor_meter_001",
    "type": "meter",
    "payload": {
      "current": 4.25,
      "voltage": 228.6,
      "instantenous_electricPower": 971.55,
      "integrated_electricPower": 12450.8
    }
  }'
```

---

## Environment Variables

| Variable      | Default        | Description             |
| ------------- | -------------- | ----------------------- |
| `TABLE_NAME`  | `telemetry`    | ชื่อ DynamoDB Table     |
| `BUCKET_NAME` | `iam-datalake` | ชื่อ S3 Bucket          |

---

## Architecture

```
Sensor → API Gateway (POST) → Lambda (index.js) → DynamoDB (telemetry)
                                                 → S3 (iam-datalake)
```
