# Mengaktifkan Guest Access File Sharing di Windows 11

## Deskripsi

Panduan ini digunakan untuk mengaktifkan akses **SMB Guest (tanpa username dan password)** pada Windows 11 Client agar dapat mengakses folder sharing dari server Windows 7.

Topologi:
- **Windows 7:** Server File Sharing.
- **Windows 11:** Client File Sharing.
- **Windows 10:** Client File Sharing.

## 1. Aktifkan Guest Access

Buka PowerShell dengan hak akses **Administrator**, kemudian jalankan perintah berikut:

```powershell
New-Item -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows\LanmanWorkstation" -Force

Set-ItemProperty `
    -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows\LanmanWorkstation" `
    -Name "AllowInsecureGuestAuth" `
    -Type DWord `
    -Value 1
```

## 2. Update Group Policy

Jalankan perintah:

```powershell
gpupdate /force
```

## 3. Restart Windows

Restart komputer Windows 11 agar konfigurasi diterapkan.

## 4. Mengakses File Sharing

Tekan `Win + R`, kemudian masukkan alamat IP server Windows 7:

```text
\\192.168.1.10
```

Ganti `192.168.1.10` dengan alamat IP server yang digunakan.

## 5. Verifikasi Konfigurasi

Buka PowerShell dan jalankan:

```powershell
Get-ItemProperty `
    "HKLM:\SOFTWARE\Policies\Microsoft\Windows\LanmanWorkstation" `
    -Name AllowInsecureGuestAuth
```

Hasil yang diharapkan:

```text
AllowInsecureGuestAuth : 1
```

Jika nilainya `1`, kebijakan Guest Access sudah diaktifkan.

## 6. Catatan

- Konfigurasi dilakukan pada komputer Client Windows 11.
- Windows 7 berfungsi sebagai Server File Sharing.
- Windows 10 juga dapat digunakan sebagai Client.
- SMB1 tidak perlu diaktifkan jika server mendukung SMB2.
- Guest Access memungkinkan akses tanpa username dan password.
- Gunakan hanya pada jaringan LAN yang tepercaya.

## 7. Keamanan

Insecure Guest Logons menurunkan keamanan autentikasi SMB. Sebaiknya gunakan autentikasi username dan password jika memungkinkan.

---

**Platform:** Windows 11  
**Fungsi:** Mengaktifkan SMB Guest Access  
**Metode:** PowerShell / Registry Policy
