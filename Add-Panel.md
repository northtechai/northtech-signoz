## 📊 SigNoz'da Log Panelleri Oluşturma:

### 1️⃣ Dashboard Oluşturma:

1. SigNoz UI'da sol menüden **"Dashboards"** sekmesine gidin
2. Sağ üstteki **"+ New Dashboard"** butonuna tıklayın
3. Dashboard'a bir isim verin (örn: "Northtech API Logs")

### 2️⃣ Log Panel Ekleme:

1. Dashboard içinde **"+ Add Panel"** butonuna tıklayın
2. Panel tipini seçin:
   - **"Time Series"** - Zaman içinde log sayısı grafiği
   - **"Table"** - Log kayıtlarını tablo olarak gösterir
   - **"List"** - Terminal Gibi çıktı verir.
   Biz burada list ekleyebilirz

3. Data Source olarak **"Logs"** seçin
4. Query builder'da filtreleri ayarlayın:

### 3️⃣ Container-Specific Panel Örnekleri:

#### **Panel 1: Northsales API Service Logs**
Container hash almamız lazım inspect'den alabilirz onu
```
Query: 
- container_id = '4bb0578eb877da21ebea150317b7ba0ecd65288de60f29e2f41511edbeb37b11'

```

#### **Panel 2: Northscore API Service Logs**
```
Query:
- container_id = '4bb0578eb877da21ebea150317b7ba0ecd65288de60f29e2f41511edbeb37b11'
```

#### **Panel 3: Error Logs**
```
Query:
- severity: error
veya
- log content contains: "ERROR"
```

Click house search 

```
SELECT
   formatDateTime(timestamp, '%Y-%m-%d %H:%i:%s') || ' ' || severity_text || ' ' || body AS log
FROM logs
WHERE container_id LIKE '4bb0578eb877%'
ORDER BY timestamp DESC
LIMIT 100
```

#### **Panel 4: Log Rate Over Time**
```
Panel Type: Time Series
Query: Count of logs
Group by: container_id
```

### 4️⃣ Alternatif: Saved Views Kullanma

Logs Explorer'da:
1. Filtrelerinizi ayarlayın (container, severity, vb.)
2. Sağ üstten **"Save View"** butonuna tıklayın
3. View'a bir isim verin
4. Daha sonra hızlıca bu view'a dönebilirsiniz

### 5️⃣ Alerts Oluşturma (Bonus)

Belirli log pattern'leri için alert de oluşturabilirsiniz:
1. Sol menüden **"Alerts"** → **"+ New Alert"**
2. Data Source: **Logs**
3. Condition: Örn: "ERROR" içeren logların sayısı > 10
4. Notification channel ekleyin

## 💡 Dashboard için önerdiğim paneller:

1. **Log Volume by Service** (Time Series)
2. **Error Rate** (Time Series)  
3. **Recent Errors** (Table)
4. **Top Log Levels** (Pie Chart)
5. **Response Time Distribution** (Histogram - eğer loglarınızda varsa)

Dashboard'ları oluşturduktan sonra bunları **favorite** olarak işaretleyebilir ve hızlı erişim için pinleyebilirsiniz!
