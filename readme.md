# Nextcloud All-in-One (AIO) Setup Tutorial - Windows

Tutorial lengkap untuk setup Nextcloud AIO di Windows dengan custom data directory menggunakan Docker Compose. Tutorial ini juga mencakup setup dengan Tailscale untuk akses remote yang aman.

## Prerequisites

- Windows 10/11 dengan WSL2 atau Docker Desktop
- Docker Desktop for Windows terinstall dan berjalan
- Minimal 4GB RAM free
- Minimal 20GB disk space free
- Tailscale account untuk remote access

## Persiapan

### 1. Buat Folder Data Directory

Buat folder untuk menyimpan data Nextcloud:
```cmd
mkdir D:\Nextcloud
```

### 2. Verifikasi Docker Desktop

Pastikan Docker Desktop berjalan:
```cmd
docker --version
docker-compose --version
```

Pastikan Docker Desktop bisa akses Drive D:
- Buka **Docker Desktop**
- **Settings** → **Resources** → **File Sharing**  
- Pastikan **D drive** ada dalam daftar shared drives

## Setup Nextcloud AIO

### 1. Clone Project

```cmd
git clone https://github.com/0xabdum/nextcloud-aio-docker-tailscale.git
```

### 2. Buat Named Volume Manual

Buat volume yang akan di-map ke folder `D:\Nextcloud`:

```cmd
docker volume create --driver local --name nextcloud_aio_nextcloud_datadir --opt device="/host_mnt/d/Nextcloud" --opt type="none" --opt o="bind"
```

### 3. Verifikasi Volume

Cek apakah volume berhasil dibuat:
```cmd
docker volume ls
```

Inspect detail volume:
```cmd
docker volume inspect nextcloud_aio_nextcloud_datadir
```

### 4. Jalankan Container

```cmd
docker-compose up -d
```

### 5. Verifikasi Container Berjalan

```cmd
docker ps
```

Pastikan container `nextcloud-aio-mastercontainer` status **healthy**.

## Setup Initial Nextcloud

### Setup dengan Tailscale

#### 1. Persiapan Tailscale

1. **Install Tailscale di Server dan Client**
   - Download dari [tailscale.com](https://tailscale.com/download)
   - Install dan login di kedua device

2. **Konfigurasi DNS Tailscale**
   - Buka [Tailscale Admin Console](https://login.tailscale.com/admin/dns)
   - Aktifkan **"Override local DNS"**
   - Aktifkan **"MagicDNS"**

#### 2. Setup Tailscale Serve

Di server Windows, buka Command Prompt sebagai Administrator:

```cmd
tailscale serve --bg http://localhost:11000
```

#### 3. Akses AIO Interface via Tailscale

1. Cek Tailscale IP server Anda:
   ```cmd
   tailscale ip -4
   ```

2. Di client, buka browser ke: `http://[TAILSCALE-IP]:8080`

#### 4. Setup Domain di Nextcloud

1. Di halaman setup Nextcloud, masukkan domain Tailscale Anda
2. Format: `machine-name.tail[xxxxx].ts.net`
3. Dapatkan dari [Tailscale Dashboard](https://login.tailscale.com/admin/machines)

## Lanjutan Setup Nextcloud

### Install Nextcloud

Klik **"Download and start containers"** dan tunggu proses selesai.

Proses ini akan:
- Download semua container yang diperlukan
- Setup database PostgreSQL
- Konfigurasi Redis cache
- Setup Nextcloud aplikasi
- Generate password admin

### Catat Credentials

Setelah selesai, AIO akan menampilkan:
- Admin username
- Admin password
- URL akses Nextcloud

**⚠️ PENTING: Simpan credentials ini!**

## Keuntungan Setup dengan Tailscale

### ✅ **Kelebihan:**
- **Zero-configuration VPN**: Akses aman tanpa port forwarding
- **Automatic HTTPS**: Domain .ts.net sudah include SSL certificate
- **Easy sharing**: Bisa akses dari mana saja dengan device yang terkoneksi Tailscale
- **No firewall issues**: Tidak perlu buka port di router
- **Built-in authentication**: Hanya device di Tailnet yang bisa akses

### 📋 **Use Cases:**
- Akses file dari kantor ke rumah
- Sharing dengan keluarga/team tanpa expose ke internet
- Backup otomatis dari multiple device
- Media server pribadi yang aman

## Referensi

- [Nextcloud AIO Documentation](https://github.com/nextcloud/all-in-one)
- [Tailscale Setup Guide](https://github.com/nextcloud/all-in-one/discussions/6817)
- [Docker Compose Reference](https://docs.docker.com/compose/)
- [Docker Volume Documentation](https://docs.docker.com/storage/volumes/)
- [Tailscale Documentation](https://tailscale.com/kb/)

---

**Catatan:** Tutorial ini dibuat berdasarkan Nextcloud AIO latest version dan Tailscale setup guide dari komunitas. Selalu cek dokumentasi resmi untuk update terbaru.