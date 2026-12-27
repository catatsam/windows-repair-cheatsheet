# Windows Repair Cheatsheet 🛠️

Catatan ringkas perintah perbaikan sistem **Windows 11 & 10** yang dikurasi dari [CatatSam](https://www.catatsam.com). Semua perintah ditujukan untuk dijalankan di **Terminal / PowerShell / Command Prompt (Run as Administrator)**.

> ⚠️ **Catatan Keamanan:** Selalu buat *Restore Point* atau cadangkan data penting sebelum menjalankan skrip *debloat* atau perubahan registri.

---

## 1. Perbaikan File Sistem & Komponen
```powershell
# Cek kesehatan image Windows
DISM /Online /Cleanup-Image /CheckHealth

# Perbaikan image Windows
DISM /Online /Cleanup-Image /RestoreHealth

# Pindai & perbaiki berkas sistem
sfc /scannow
```

## 2. Reset Jaringan & DNS
```cmd
netsh winsock reset
netsh int ip reset
ipconfig /flushdns
```

## 3. Manajemen Paket dengan `winget`
```powershell
# Cek pembaruan semua aplikasi
winget upgrade

# Perbarui aplikasi terpilih (contoh)
winget upgrade --id Microsoft.Edge --silent
```

## 4. Performa & Kesehatan Perangkat
```cmd
# Buat laporan baterai (simpan ke folder aktif)
powercfg /batteryreport /output battery-report.html
```

---

## 🔗 Generator & Alat Interaktif di CatatSam

Daripada menyusun perintah manual, kamu juga bisa memakai generator berbasis *browser* di CatatSam:

* [Repair Command Generator](https://www.catatsam.com/p/repair-command-generator.html)
* [Windows Debloat Generator](https://www.catatsam.com/p/windows-debloat-generator.html)
* [Winget Generator](https://www.catatsam.com/p/winget-generator.html)
* [Power Battery Report](https://www.catatsam.com/p/power-battery-report.html)
* [Hardware ID & Driver Finder](https://www.catatsam.com/p/driver-finder.html)

## 📚 Panduan Lengkap

* **Situs Utama:** [https://www.catatsam.com](https://www.catatsam.com)
* **RSS Feed:** [https://www.catatsam.com/feeds/posts/default](https://www.catatsam.com/feeds/posts/default)
