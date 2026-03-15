# ENGINE-MONITORING-STATUS-CFM56-7
# Engine Health Monitoring (EHM) - Skywise Mini Dashboard

📊 **EHM Skywise Mini Dashboard** adalah aplikasi berbasis **Python + Streamlit** untuk memonitor performa engine **CFM56-7B**, menampilkan status parameter kritis, health score, rekomendasi maintenance, dan grafik tren parameter secara interaktif.

---

## **Fitur Utama**

- Input data cycle pesawat (Tanggal, Aircraft Reg, Engine, Route, Parameter).
- Analisis otomatis parameter:
  - **EGT (°C)**
  - **Oil Pressure (psid)**
  - **Oil Temperature (°C)**
  - **Vibration (IPS)**
  - **Fuel Flow (ffph)**
- Penilaian health score engine dengan status:
  - **NORMAL** ✅
  - **CAUTION** ⚠️
  - **WARNING** ❌
- Rekomendasi maintenance dan possible cause otomatis.
- Grafik tren parameter interaktif dengan color coding:
  - Hijau → Normal
  - Kuning → Caution
  - Merah → Warning
- Support multi-cycle input dan update tabel & grafik otomatis.
- Bisa dijalankan di **localhost** atau deploy di Streamlit Cloud.

---

## **Screenshot**

![Dashboard Example](screenshot.png)

---

## **Persiapan & Instalasi**

1. Pastikan Python ≥ 3.10 terinstall.  
   
