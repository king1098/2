# مشروع منصة الإشارات - جميع الملفات

## هيكل المشروع

```
indicators-platform/
│── backend/
│   ├── server.js
│   ├── package.json
│   └── routes/
│       └── signals.js
│
│── frontend/
│   ├── index.html
│   ├── script.js
│   └── style.css
│
│── database/
│   └── migration.sql
│
└── setup.sh
```

---

## 1. backend/package.json

```json
{
  "name": "indicators-platform",
  "version": "1.0.0",
  "main": "server.js",
  "type": "module",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "cors": "^2.8.5",
    "express": "^4.18.2",
    "sqlite3": "^5.1.6"
  }
}
```

---

## 2. backend/server.js

```js
import express from "express";
import cors from "cors";
import sqlite3 from "sqlite3";
import { open } from "sqlite";

const app = express();
const PORT = 4000;

app.use(cors());
app.use(express.json());

// افتح قاعدة البيانات
const dbPromise = open({
  filename: "./database/signals.db",
  driver: sqlite3.Database
});

// API: جلب جميع الإشارات
app.get("/api/signals", async (req, res) => {
  const db = await dbPromise;
  const rows = await db.all("SELECT * FROM signals ORDER BY created_at DESC LIMIT 50");
  res.json(rows);
});

// API: إضافة إشارة جديدة
app.post("/api/signals", async (req, res) => {
  const { pair, signal_type, timeframe, sl, tp1, tp2 } = req.body;
  const db = await dbPromise;
  await db.run(
    "INSERT INTO signals (pair, signal_type, timeframe, sl, tp1, tp2, created_at) VALUES (?, ?, ?, ?, ?, ?, datetime('now'))",
    [pair, signal_type, timeframe, sl, tp1, tp2]
  );
  res.json({ status: "ok" });
});

app.listen(PORT, () => {
  console.log(`🚀 Backend running on http://localhost:${PORT}`);
});
```

---

## 3. database/migration.sql

```sql
CREATE TABLE IF NOT EXISTS signals (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    pair TEXT NOT NULL,
    signal_type TEXT NOT NULL,
    timeframe TEXT NOT NULL,
    sl REAL,
    tp1 REAL,
    tp2 REAL,
    created_at TEXT DEFAULT CURRENT_TIMESTAMP
);
```

---

## 4. frontend/index.html

```html
<!DOCTYPE html>
<html lang="ar">
<head>
  <meta charset="UTF-8">
  <title>📊 منصة الإشارات</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <h1>📊 إشارات B0TRADER</h1>
  <div id="chart"></div>
  <div id="signals"></div>

  <script src="https://cdn.jsdelivr.net/npm/lightweight-charts@4.2.1/dist/lightweight-charts.standalone.production.js"></script>
  <script src="script.js"></script>
</body>
</html>
```

---

## 5. frontend/style.css

```css
body {
  font-family: Arial, sans-serif;
  background: #121212;
  color: white;
  text-align: center;
}

#chart {
  width: 80%;
  height: 400px;
  margin: 20px auto;
  border: 1px solid #333;
}

#signals {
  width: 80%;
  margin: 20px auto;
  text-align: left;
}
```

---

## 6. frontend/script.js

```js
const chart = LightweightCharts.createChart(document.getElementById("chart"), {
  width: 800,
  height: 400,
  layout: { background: { color: "#121212" }, textColor: "#fff" },
  grid: { vertLines: { color: "#444" }, horzLines: { color: "#444" } }
});
const candleSeries = chart.addCandlestickSeries();

// جلب بيانات وهمية للشارت (ممكن لاحقاً نربط API)
async function loadData() {
  const data = [
    { time: "2025-09-20", open: 100, high: 110, low: 95, close: 105 },
    { time: "2025-09-21", open: 106, high: 115, low: 101, close: 112 },
    { time: "2025-09-22", open: 113, high: 118, low: 108, close: 115 }
  ];
  candleSeries.setData(data);
}
loadData();

// جلب إشارات من السيرفر
async function loadSignals() {
  const res = await fetch("http://localhost:4000/api/signals");
  const signals = await res.json();
  const div = document.getElementById("signals");
  div.innerHTML = "<h2>📢 آخر الإشارات:</h2>";
  signals.forEach(s => {
    div.innerHTML += `<p>Pair: ${s.pair} | Type: ${s.signal_type} | TF: ${s.timeframe} | SL: ${s.sl} | TP1: ${s.tp1} | TP2: ${s.tp2}</p>`;
  });
}
loadSignals();
setInterval(loadSignals, 5000);
```

---

## 7. setup.sh

```bash
#!/bin/bash

echo "🚀 تثبيت المشروع..."

# تثبيت backend
cd backend
npm install
cd ..

# إنشاء قاعدة البيانات
mkdir -p database
sqlite3 database/signals.db < database/migration.sql

echo "✅ تم تجهيز المنصة!"
```

---

## طريقة التشغيل

### 1. إنشاء هيكل المشروع

```bash
mkdir indicators-platform
cd indicators-platform
mkdir backend frontend database
mkdir backend/routes
```

### 2. إنشاء الملفات

انسخ كل كود في الملف المناسب حسب الهيكل الموضح أعلاه.

### 3. تشغيل المشروع

```bash
# 1) تشغيل سكربت الإعداد
bash setup.sh

# 2) تشغيل السيرفر
cd backend
npm start

# 3) افتح frontend/index.html في المتصفح
```

---

## ملاحظات إضافية

- **Backend**: يعمل على البورت 4000
- **Database**: SQLite database يحفظ الإشارات
- **Frontend**: واجهة مستخدم بسيطة تعرض الشارت والإشارات
- **API Endpoints**:
  - `GET /api/signals`: جلب آخر 50 إشارة
  - `POST /api/signals`: إضافة إشارة جديدة

المشروع جاهز للعمل بمجرد نسخ الأكواد في الملفات المناسبة وتشغيل الأوامر المذكورة.