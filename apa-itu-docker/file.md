# Apa Itu Docker? Kapan dan Emang Harus Pakai Docker?

Kenalan sama Docker dari nol: apa itu container, kenapa banyak banget yang pakai, kapan kamu butuh, plus cara install dan perintah dasarnya.

- **Canonical:** https://untrustnova.github.io/blog/apa-itu-docker
- **Published:** 2026-12-12T05:00:00.000Z
- **Author:** @novarsity-posts, @ernestoyoofi
- **Reading time:** 15 min read
- **Category:** devops
- **Tags:** docker, devops, container, tutorial

---

Pernah nggak sih, kode kamu jalan mulus di laptop, tapi begitu dipindah ke server langsung error dengan pesan yang bikin bingung? Atau kamu baru join tim, disuruh "tinggal clone terus jalanin" tapi butuh tiga jam buat install Node, Python, database, dan entah apa lagi?

Nah, di sinilah Docker sering muncul sebagai penyelamat. Tapi sebelum kamu ikut-ikutan install dan bikin `Dockerfile` karena melihat tutorial di internet, ada baiknya kita pahami dulu: **sebenarnya Docker itu apa, kenapa dia populer, dan apakah kamu benar-benar butuh?**

Artikel ini bakal bahas dari nol, santai, tapi tetap detail. Gas.

## Kenapa Docker Populer Banget?

Docker bukan sekadar tool hype yang ramai di LinkedIn. Angkanya cukup gila.

Menurut [laporan State of Application Development 2025 dari Docker](https://www.docker.com/blog/2025-docker-state-of-app-dev/), penggunaan container di kalangan profesional IT sudah mencapai **92%**, naik dari 80% di tahun sebelumnya. Kalau dilihat dari semua industri, angkanya sekitar **30%** - artinya container memang paling banyak dipakai di dunia yang berhubungan langsung dengan software.

Lalu menurut [artikel "A Decade of Docker Containers" di Communications of the ACM (Maret 2026)](https://mags.acm.org/communications/march_2026/MobilePagedArticle.action?articleId=2113502), Docker Hub sekarang menyimpan **lebih dari 14 juta image** dan melayani **lebih dari 11 miliar image pull per bulan**. Itu bukan angka kecil.

Bahkan di [survei Stack Overflow 2024](https://survey.stackoverflow.co/2024/), Docker masih jadi salah satu tool yang paling banyak dipakai developer, dengan sekitar **55,7% responden** mengaku memakainya. Dan di [data 6sense](https://www.6sense.com/tech/containerization), Docker memegang sekitar **87,7% pangsa pasar** di kategori tool containerization.

Kenapa bisa sebesar itu? Karena Docker menyelesaikan satu masalah yang sangat menyakitkan dan sangat universal: **"di komputermu jalan, di komputerkku nggak."**

Dulu, aplikasi butuh versi bahasa pemrograman tertentu, library tertentu, konfigurasi sistem tertentu. Kalau ada satu saja yang beda, aplikasi bisa gagal jalan. Docker membungkus aplikasi beserta seluruh dependensinya ke dalam satu paket standar, lalu paket itu bisa jalan di mana saja asalkan ada Docker.

Sederhananya: Docker bikin aplikasi jadi **portable**. Kayak kamu pindah kos dan bawa satu koper yang isinya semua barang penting, bukan bongkar-pasang lemari tiap kali pindah.

## Jadi, Wajib Nggak Sih Pakai Docker?

Jawaban jujurnya: **nggak wajib.**

Docker itu tool, bukan agama. Kamu nggak harus pakai Docker untuk bikin website portfolio satu halaman atau script Python yang cuma jalan di laptop sendiri. Kalau project kamu simpel, satu bahasa, satu server, dan nggak ada kebutuhan deploy yang ribet, Docker bisa jadi tambahan kompleksitas yang malah bikin repot.

Tapi, ada beberapa kondisi di mana Docker berasa kayak cheat code:

- **Kamu kerja di tim.** Semua orang bisa jalanin project yang sama tanpa drama "kok di aku error?".
- **Project kamu punya banyak service.** Frontend, backend, database, cache, queue - semuanya bisa dinyalakan dengan satu perintah.
- **Kamu sering deploy ke server atau cloud.** Image yang sama bisa dipakai di laptop, staging, dan production.
- **Kamu butuh environment yang konsisten di CI/CD.** Build dan test jalan di environment yang sama setiap kali.
- **Kamu mau coba software tanpa mengotori sistem.** Jalankan database atau tool tertentu, lalu hapus tanpa sisa.
- **Kamu butuh beberapa versi berbeda.** Misalnya project A pakai Node 18, project B pakai Node 22.

Kalau salah satu poin di atas terasa familiar, Docker kemungkinan besar layak dipelajari. Kalau nggak, kamu tetap boleh belajar buat menambah skill - tapi jangan merasa "gagal" karena belum pakai Docker.

Satu hal yang perlu diluruskan: **Docker bukan pengganti Kubernetes.** Docker fokus ke membangun dan menjalankan container di satu mesin (atau beberapa mesin dengan bantuan orchestrator). Kubernetes fokus ke mengelola banyak container di banyak server. Keduanya bisa dipakai bareng, bukan saling meniadakan.

## Apa Itu Docker?

Secara teknis, **Docker adalah platform terbuka untuk membangun, mengirim, dan menjalankan aplikasi di dalam container.**

Kata "container" di sini bukan kontainer kapal, ya - walaupun analoginya memang mirip. Dalam dunia software, container adalah **proses terisolasi yang dikemas bersama seluruh dependensinya**, dan berjalan di atas kernel sistem operasi host.

Docker pertama kali didemokan oleh **Solomon Hykes** di PyCon pada **Maret 2013**, awalnya sebagai proyek internal dotCloud. Sejak itu, Docker membantu mempopulerkan teknologi container yang sebenarnya sudah ada di Linux lewat fitur seperti *namespaces* dan *cgroups*.

Ada beberapa istilah yang bakal sering kamu dengar. Biar nggak bingung, kita bedah satu per satu:

| Istilah | Artinya |
|---|---|
| **Image** | Template atau cetak biru read-only yang berisi aplikasi dan dependensinya. |
| **Container** | Instance yang berjalan dari sebuah image. Satu image bisa jadi banyak container. |
| **Dockerfile** | File teks berisi instruksi untuk membangun image. |
| **Registry** | Tempat menyimpan dan membagikan image, contohnya Docker Hub. |
| **Docker Engine** | Mesin yang menjalankan container, terdiri dari daemon dan CLI. |
| **Docker Compose** | Tool untuk menjalankan beberapa container sekaligus lewat file YAML. |

Cara kerjanya secara garis besar:

1. Kamu menulis `Dockerfile`.
2. `docker build` membaca Dockerfile dan menghasilkan **image**.
3. Image disimpan di registry lewat `docker push` (opsional).
4. Di mesin lain, image diambil dengan `docker pull`.
5. `docker run` menjalankan image menjadi **container**.

Di balik layar, Docker CLI mengirim perintah ke **Docker daemon** (`dockerd`) lewat REST API, biasanya melalui socket `/var/run/docker.sock`. Daemon inilah yang mengurus image, container, network, dan volume. Untuk menjalankan container, Docker memakai `containerd` dan `runc` di bawahnya.

### Docker vs Virtual Machine

Ini pertanyaan yang paling sering muncul. Bedanya apa dengan VM biasa?

| Aspek | Container (Docker) | Virtual Machine |
|---|---|---|
| Yang di-virtualisasi | Sistem operasi (level aplikasi) | Hardware |
| Kernel | Berbagi kernel host | Punya kernel sendiri |
| Ukuran | Biasanya puluhan MB | Biasanya puluhan GB |
| Waktu start | Sekitar satu detik | Bisa hitungan menit |
| Isolasi | Lebih ringan, berbagi kernel | Lebih kuat, terpisah penuh |
| Jumlah per mesin | Banyak | Lebih sedikit |

Analogi gampangnya: VM itu seperti **rumah sendiri** - kamu punya dapur, kamar mandi, dan listrik sendiri, aman dan terisolasi, tapi boros. Container itu seperti **kamar kos** - kamu punya ruang privat, tapi dapur dan airnya sharing. Lebih hemat dan cepat, tapi isolasinya nggak sekuat rumah sendiri.

Karena berbagi kernel, container **bukan batas keamanan yang sekuat VM**. Jangan asal menjalankan image sembarangan dari internet, apalagi dengan akses root.

Oh iya, di macOS dan Windows, Docker Desktop sebenarnya menjalankan **VM Linux kecil** di belakang layar, karena container Linux butuh kernel Linux. Jadi kamu tetap pakai VM, tapi kamu nggak perlu mengurusnya manual.

## Perumpamaan Buat Orang Awam: Docker Itu Kayak...

Kalau kamu harus menjelaskan Docker ke teman yang bukan programmer, pakai tiga analogi ini.

### 1. Kontainer pelabuhan

Bayangkan kamu punya barang yang mau dikirim ke luar negeri. Kalau kamu bungkus sendiri dengan kardus berbeda-beda, tiap kapal dan truk bisa punya cara bongkar-muat yang beda. Ribet.

Kontainer pelabuhan menyelesaikan itu dengan **satu kotak standar**. Truk, kapal, dan crane mana pun bisa mengangkatnya karena ukurannya sama. Isinya mau sepatu, mesin, atau makanan - nggak peduli.

Docker melakukan hal yang sama untuk aplikasi. Kamu bungkus aplikasi + dependency-nya ke dalam "kotak" standar. Selama mesin tujuan punya Docker, kotak itu bisa jalan.

### 2. Resep dan kue

- **Dockerfile** = resep lengkap: bahan apa saja, urutannya bagaimana.
- **Image** = adonan atau kue yang sudah jadi dan disimpan di freezer.
- **Container** = potongan kue yang sedang disajikan dan dimakan.

Kamu bisa bikin banyak potongan kue dari satu resep yang sama. Kamu juga bisa mengirim resep atau kue bekunya ke orang lain, dan hasilnya tetap sama.

### 3. Kos-kosan

VM = rumah sendiri. Container = kamar kos.

Semua penghuni kos berbagi dapur, listrik, dan air (kernel), tapi tiap kamar tetap punya pintu dan aturan sendiri (namespace dan cgroup). Lebih murah, lebih cepat, tapi kalau dapur bersama bermasalah, semua penghuni kena imbasnya.

## Kapan Kamu Butuh Docker dan Kapan Nggak

### Pakai Docker kalau...

- **Kamu punya lebih dari satu service.** Backend, database, Redis, dan frontend bisa dinyalakan bareng pakai Docker Compose.
- **Kamu sering pindah environment.** Laptop, server staging, dan production memakai image yang sama.
- **Kamu mau onboarding tim jadi cepat.** Cukup install Docker, clone repo, jalankan `docker compose up`.
- **Kamu butuh reproducibility.** Hasil build dan test konsisten di CI/CD.
- **Kamu ingin mencoba tool tanpa install permanen.** Contoh: jalankan PostgreSQL versi tertentu, lalu hapus.
- **Kamu deploy ke cloud atau VPS.** Banyak platform mendukung container sebagai unit deploy.

### Belum perlu Docker kalau...

- **Project kamu masih hello world.** Nggak ada gunanya bikin Dockerfile untuk satu file `index.html`.
- **Kamu belum paham dasar sistem operasi dan networking.** Docker bisa terasa seperti magic yang bikin bingung saat error. Pelajari dulu dasar Linux, port, dan environment variable.
- **Aplikasimu sangat terikat ke GUI atau hardware tertentu.** Bisa, tapi sering lebih repot daripada manfaatnya.
- **Resource mesin sangat terbatas.** Docker punya overhead, walaupun kecil. Di perangkat dengan RAM pas-pasan, VM atau container bisa saling rebutan resource.
- **Kamu cuma butuh menjalankan satu script sederhana.** Pakai virtual environment atau package manager biasa saja.

Intinya: **Docker itu memperbesar manfaat seiring kompleksitas project.** Semakin banyak service, semakin banyak orang, dan semakin sering deploy - semakin terasa gunanya.

## Cara Install Docker

Ada dua jalur utama:

- **Docker Desktop** - paket lengkap dengan GUI, cocok untuk Windows dan macOS. Di Linux juga tersedia, tapi banyak orang lebih memilih Docker Engine langsung.
- **Docker Engine** - mesin Docker tanpa GUI, umum dipakai di server Linux. Gratis dan open source.

### Windows

1. Pastikan kamu memakai **Windows 10/11 64-bit** versi terbaru.
2. Aktifkan **WSL 2**. Buka PowerShell sebagai Administrator, lalu jalankan:

   ```powershell
wsl --install
```

3. Restart komputer kalau diminta.
4. Download **Docker Desktop for Windows** dari [situs resmi Docker](https://docs.docker.com/desktop/setup/install/windows-install/), lalu jalankan installer.
5. Buka Docker Desktop, setujui license agreement, dan tunggu sampai statusnya running.
6. Verifikasi di terminal:

   ```bash
docker --version
docker run hello-world
```

Kalau muncul pesan "Hello from Docker!", instalasi kamu berhasil.

> **Catatan lisensi**
>
> Docker Desktop gratis untuk penggunaan personal, edukasi, open source non-komersial, dan usaha kecil dengan **kurang dari 250 karyawan dan pendapatan tahunan kurang dari 10 juta USD**. Perusahaan yang lebih besar, termasuk instansi pemerintah, perlu langganan berbayar. Docker Engine di Linux tetap open source dan gratis. Cek [halaman lisensi resmi](https://docs.docker.com/subscription/desktop-license/) untuk detail terbaru.

### macOS

1. Download Docker Desktop untuk Mac dari [halaman resmi Docker](https://docs.docker.com/desktop/setup/install/mac-install/). Pilih versi Apple Silicon atau Intel sesuai chip Mac kamu.
2. Buka file `.dmg`, lalu drag Docker ke folder Applications.
3. Jalankan Docker Desktop dan setujui license agreement.
4. Tunggu sampai ikon paus di menu bar menunjukkan status running.
5. Verifikasi:

   ```bash
docker --version
docker run hello-world
```

### Linux (Ubuntu/Debian)

Bagian ini mengikuti [dokumentasi resmi Docker untuk Ubuntu](https://docs.docker.com/engine/install/ubuntu/). Contoh di bawah untuk Ubuntu 24.04, tapi langkahnya mirip untuk versi yang didukung.

1. Hapus paket Docker bawaan distro kalau ada, supaya nggak bentrok:

   ```bash
sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-compose-v2 docker-doc docker-buildx podman-docker containerd runc | cut -f1)
```

2. Install dependensi dan tambahkan GPG key resmi Docker:

   ```bash
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

3. Tambahkan repository Docker:

   ```bash
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
```

4. Install Docker Engine beserta plugin-nya:

   ```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

5. Cek service Docker:

   ```bash
sudo systemctl status docker
```

6. Supaya nggak perlu `sudo` setiap kali, tambahkan user kamu ke grup `docker`:

   ```bash
sudo usermod -aG docker $USER
newgrp docker
```

   Setelah itu logout dan login lagi kalau masih diminta password.

7. Verifikasi:

   ```bash
docker --version
docker run hello-world
```

> **Peringatan**
>
> Menambahkan user ke grup `docker` memberi akses setara root ke mesin tersebut. Lakukan hanya di mesin yang kamu percaya.

## Perintah Dasar Docker yang Wajib Hafal

Sekarang bagian yang paling ditunggu. Kita akan bahas perintah yang paling sering dipakai, lengkap dengan contoh dan penjelasannya.

### 1. `docker pull` - ambil image dari registry

`docker pull` mengunduh image dari registry ke mesin lokal.

```bash
docker pull nginx
```

Perintah di atas mengambil image `nginx` dengan tag `latest`. Kalau mau versi tertentu:

```bash
docker pull nginx:1.27-alpine
```

Penjelasan:

- `nginx` adalah nama image.
- `1.27-alpine` adalah **tag**. Tag menunjukkan versi atau varian image.
- Kalau tag nggak ditulis, Docker otomatis memakai `latest`.

Hati-hati: `latest` **bukan jaminan versi paling baru**. Itu cuma nama tag default yang ditentukan pembuat image. Untuk production, selalu pakai tag versi yang spesifik supaya build kamu reproducible.

Kamu juga bisa pull dari registry lain:

```bash
docker pull ghcr.io/username/nama-app:1.0.0
```

Kalau kena rate limit Docker Hub, login dulu:

```bash
docker login
```

### 2. `docker images` - lihat daftar image

```bash
docker images
```

Output-nya berisi `REPOSITORY`, `TAG`, `IMAGE ID`, `CREATED`, dan `SIZE`.

Beberapa variasi yang berguna:

```bash
docker images -a                 # tampilkan semua image, termasuk intermediate
docker images -q                 # hanya ID image
docker images --filter dangling=true   # image tanpa tag
docker image inspect nginx       # detail lengkap image dalam format JSON
```

Untuk menghapus image:

```bash
docker rmi nginx:1.27-alpine
```

Kalau image masih dipakai container, hapus containernya dulu atau pakai `-f`. Untuk membersihkan image yang nggak terpakai:

```bash
docker image prune
```

### 3. `docker ps` - lihat container yang berjalan

```bash
docker ps
```

Secara default, perintah ini hanya menampilkan container yang **sedang berjalan**. Kalau mau melihat semua container, termasuk yang sudah berhenti:

```bash
docker ps -a
```

Variasi lain:

```bash
docker ps -q                  # hanya ID container
docker ps -l                  # container terakhir dibuat
docker ps --filter status=exited
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

Kolom penting yang perlu kamu pahami:

- `CONTAINER ID` - ID unik container.
- `IMAGE` - image yang dipakai.
- `STATUS` - status dan durasi berjalan.
- `PORTS` - mapping port dari host ke container.
- `NAMES` - nama container.

### 4. `docker run` - bikin dan jalankan container

`docker run` adalah perintah yang menggabungkan "buat container" dan "jalankan container".

```bash
docker run -d --name web -p 8080:80 nginx
```

Penjelasan:

- `-d` atau `--detach` - jalankan di background.
- `--name web` - beri nama container `web`.
- `-p 8080:80` - map port `8080` di host ke port `80` di container.
- `nginx` - image yang dipakai.

Setelah itu, buka `http://localhost:8080` di browser. Kamu akan melihat halaman default Nginx.

Beberapa flag penting lainnya:

```bash
docker run -it ubuntu bash              # masuk ke shell interaktif
docker run --rm hello-world             # hapus container otomatis setelah selesai
docker run -e DATABASE_URL=postgres://... my-app   # set environment variable
docker run -v $(pwd)/data:/app/data my-app         # mount folder host ke container
docker run --name db -d postgres:16     # jalankan database di background
```

Container bersifat **ephemeral**. Kalau container dihapus, data di dalamnya ikut hilang. Untuk data yang perlu bertahan, gunakan **volume**:

```bash
docker run -d --name db -v pgdata:/var/lib/postgresql/data postgres:16
```

### 5. `docker start`, `docker stop`, dan `docker restart`

Kalau container sudah ada tapi sedang berhenti, kamu nggak perlu `docker run` lagi. Pakai:

```bash
docker start web
docker stop web
docker restart web
```

Penjelasan:

- `docker start` menyalakan container yang sudah ada.
- `docker stop` menghentikan container dengan mengirim `SIGTERM`, lalu `SIGKILL` kalau tidak berhenti dalam batas waktu.
- `docker restart` melakukan stop lalu start.

Bedanya dengan `docker run`:

- `docker run` **membuat container baru** dari image.
- `docker start` **menjalankan container lama** yang sudah pernah dibuat.

Untuk menghentikan paksa:

```bash
docker kill web
```

Untuk menghapus container:

```bash
docker rm web
docker rm -f web      # paksa, walau sedang berjalan
```

### 6. `docker build` - bikin image dari Dockerfile

Sebelum build, siapkan `Dockerfile`. Contoh untuk aplikasi Node.js:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --omit=dev

COPY . .

EXPOSE 3000

CMD ["node", "server.js"]
```

Penjelasan tiap baris:

- `FROM` - image dasar yang dipakai.
- `WORKDIR` - folder kerja di dalam container.
- `COPY` - menyalin file dari host ke image.
- `RUN` - menjalankan perintah saat build.
- `EXPOSE` - mendokumentasikan port yang dipakai aplikasi.
- `CMD` - perintah default saat container dijalankan.

Build image-nya:

```bash
docker build -t username/my-app:1.0.0 .
```

Penjelasan:

- `-t` atau `--tag` - memberi nama dan tag image.
- `.` - **build context**, yaitu folder yang dikirim ke Docker untuk diproses.

Variasi yang sering dipakai:

```bash
docker build -f Dockerfile.prod -t my-app:prod .
docker build --no-cache -t my-app:1.0.1 .
docker build --platform linux/amd64 -t my-app:amd64 .
```

Supaya build nggak mengirim file sampah seperti `node_modules` atau `.git`, buat file `.dockerignore`:

```text
node_modules
.git
.env
dist
```

Ini bikin build lebih cepat dan image lebih kecil.

### 7. `docker tag` dan `docker push` - upload image ke registry

Sebelum push, image harus diberi nama sesuai format registry:

```text
[registry/][username/]repository:tag
```

Contoh untuk Docker Hub:

```bash
docker login
docker tag my-app:1.0.0 username/my-app:1.0.0
docker push username/my-app:1.0.0
```

Penjelasan:

- `docker login` - masuk ke Docker Hub. Kamu akan diminta username dan password atau access token.
- `docker tag` - membuat alias baru untuk image yang sudah ada. Image aslinya nggak berubah.
- `docker push` - mengunggah image ke registry.

Kalau repository-nya belum ada, buat dulu di [Docker Hub](https://hub.docker.com/), atau push ke registry lain seperti GitHub Container Registry:

```bash
docker tag my-app:1.0.0 ghcr.io/username/my-app:1.0.0
docker push ghcr.io/username/my-app:1.0.0
```

Untuk keluar dari akun:

```bash
docker logout
```

Setelah image ada di registry, orang lain bisa mengambilnya dengan `docker pull username/my-app:1.0.0`.

### Bonus: perintah yang bakal sering kamu pakai

```bash
docker logs -f web              # lihat log container secara real-time
docker exec -it web sh          # masuk ke container yang sedang berjalan
docker stats                    # lihat penggunaan CPU, memory, dan network
docker inspect web              # detail container dalam format JSON
docker cp file.txt web:/app/    # salin file dari host ke container
docker system df                # lihat pemakaian disk Docker
docker system prune             # bersihkan resource yang nggak terpakai
```

Kalau project kamu punya banyak service, pakai Docker Compose:

```yaml
services:
  app:
    build: .
    ports:
      - "3000:3000"
    depends_on:
      - db

  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: secret
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

Jalankan dengan:

```bash
docker compose up -d
docker compose ps
docker compose logs -f
docker compose down
```

## Alur Lengkap: Dari Kode sampai Jalan di Server

Biar makin kebayang, ini urutan praktisnya:

```bash
# 1. Tulis Dockerfile di root project

# 2. Build image
docker build -t username/my-app:1.0.0 .

# 3. Cek image sudah ada
docker images

# 4. Jalankan container untuk testing
docker run -d --name my-app -p 3000:3000 username/my-app:1.0.0

# 5. Lihat log kalau ada masalah
docker logs -f my-app

# 6. Masuk ke container kalau perlu debug
docker exec -it my-app sh

# 7. Stop dan hapus container testing
docker stop my-app
docker rm my-app

# 8. Login ke registry
docker login

# 9. Push image
docker push username/my-app:1.0.0

# 10. Di server tujuan, pull dan jalankan
docker pull username/my-app:1.0.0
docker run -d --name my-app -p 3000:3000 username/my-app:1.0.0
```

Itu inti workflow Docker. Sisanya adalah variasi dan kombinasi dari perintah-perintah di atas.

## Cheat Sheet Perintah Docker

| Perintah | Fungsi |
|---|---|
| `docker pull <image>:<tag>` | Mengunduh image dari registry |
| `docker images` | Melihat daftar image lokal |
| `docker ps` | Melihat container yang berjalan |
| `docker ps -a` | Melihat semua container |
| `docker run -d -p 8080:80 nginx` | Membuat dan menjalankan container |
| `docker start <container>` | Menjalankan container yang sudah ada |
| `docker stop <container>` | Menghentikan container |
| `docker restart <container>` | Restart container |
| `docker rm <container>` | Menghapus container |
| `docker rmi <image>` | Menghapus image |
| `docker build -t nama:tag .` | Membangun image dari Dockerfile |
| `docker tag <image> <repo>:<tag>` | Memberi nama/tag baru pada image |
| `docker push <repo>:<tag>` | Mengunggah image ke registry |
| `docker login` | Login ke registry |
| `docker logs -f <container>` | Melihat log secara real-time |
| `docker exec -it <container> sh` | Masuk ke container |
| `docker compose up -d` | Menjalankan semua service di Compose |
| `docker compose down` | Menghentikan dan menghapus service Compose |

## Error yang Sering Muncul (dan Cara Ngatasinnya)

**1. `port is already allocated`**

Port yang kamu mau pakai sudah dipakai proses lain. Ganti port di sisi host, misalnya `-p 8081:80`, atau cari proses yang menempati port tersebut.

**2. Container langsung exit**

Cek log-nya dulu:

```bash
docker logs <container>
```

Biasanya penyebabnya perintah `CMD` salah, file nggak ketemu, atau environment variable belum di-set.

**3. Data hilang setelah container dihapus**

Container memang ephemeral. Gunakan volume atau bind mount untuk data yang perlu bertahan.

**4. `permission denied` saat akses Docker socket**

Di Linux, kemungkinan user kamu belum masuk grup `docker`. Tambahkan dengan `sudo usermod -aG docker $USER`, lalu login ulang.

**5. Image terlalu besar**

Gunakan image dasar yang lebih ringan seperti `alpine` atau `slim`, tambahkan `.dockerignore`, dan pertimbangkan multi-stage build.

**6. Aplikasi jalan di laptop tapi nggak di server**

Pastikan image yang dipakai sama persis, cek environment variable, dan perhatikan perbedaan arsitektur CPU (misalnya Apple Silicon vs server AMD64). Gunakan `--platform` saat build kalau perlu.

**7. Bingung Docker vs VM**

Ingat lagi: container berbagi kernel host, VM punya kernel sendiri. Container lebih ringan, VM isolasinya lebih kuat.

## Jadi, Harus Mulai dari Mana?

Kalau kamu baru mau mulai, ini urutan yang paling masuk akal:

1. **Install Docker Desktop** kalau kamu pakai Windows atau macOS. Kalau di Linux, install Docker Engine.
2. **Jalankan `docker run hello-world`** untuk memastikan semuanya bekerja.
3. **Coba jalankan Nginx** dengan `docker run -d -p 8080:80 nginx`, lalu buka `localhost:8080`.
4. **Buat Dockerfile sederhana** untuk project kamu sendiri.
5. **Build, run, dan debug** sampai aplikasinya jalan di container.
6. **Pelajari Docker Compose** kalau project kamu mulai punya lebih dari satu service.
7. **Push ke registry** supaya bisa dipakai di server lain.

Docker itu bukan skill yang bisa dikuasai dalam satu malam, tapi juga nggak seseram yang dibayangkan. Mulai dari satu container, satu Dockerfile, satu perintah. Setelah beberapa kali coba, konsep image, container, port, dan volume bakal terasa natural.

Yang paling penting: **jangan pakai Docker cuma karena FOMO.** Pahami masalah yang mau kamu selesaikan. Kalau Docker memang jawabannya, gas. Kalau belum, nggak masalah - kamu tetap bisa jadi developer yang keren tanpa memaksa semua project masuk ke container.

## Sumber & Bacaan Lanjut

- [Docker Docs - What is a container?](https://docs.docker.com/learn/content/what-is-a-container)
- [Docker Docs - Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [Docker Docs - Install Docker Desktop on Windows](https://docs.docker.com/desktop/setup/install/windows-install/)
- [Docker Docs - Docker Desktop license agreement](https://docs.docker.com/subscription/desktop-license/)
- [Docker - What is a Container?](https://www.docker.com/resources/what-container/)
- [Docker - 2025 State of Application Development Report](https://www.docker.com/blog/2025-docker-state-of-app-dev/)
- [Docker - 11 Years of Docker: Shaping the Next Decade of Development](https://www.docker.com/blog/docker-11-year-anniversary/)
- [Communications of the ACM - A Decade of Docker Containers (Maret 2026)](https://mags.acm.org/communications/march_2026/MobilePagedArticle.action?articleId=2113502)
- [Stack Overflow Developer Survey 2024](https://survey.stackoverflow.co/2024/)
- [6sense - Containerization Software Market Share](https://www.6sense.com/tech/containerization)
- [Docker Hub](https://hub.docker.com/)
- [Open Container Initiative](https://opencontainers.org/)
- [CNCF Annual Survey 2023](https://www.cncf.io/reports/cncf-annual-survey-2023/)
