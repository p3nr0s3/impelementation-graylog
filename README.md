# Panduan Setup Graylog SIEM End-to-End — Home Lab

> **Tujuan:** Panduan eksekusi langkah-demi-langkah, dari instalasi stack kosong sampai SIEM siap pakai dengan log masuk, parsing aktif, dashboard, dan alerting berjalan. Disusun untuk dieksekusi via WSL2/Docker Desktop di Windows, **berjalan paralel dengan home lab Wazuh yang sudah ada di host yang sama**.
>
> **Versi dokumen ini sudah di-update** berdasarkan implementasi nyata — termasuk semua error yang ditemukan saat eksekusi dan cara fix-nya. Bagian yang ditandai 🔧 adalah hasil troubleshooting real, bukan teori.

---


## 0. Prasyarat

| Item | Minimum |
|---|---|
| RAM tersedia untuk stack | 6-8 GB (Wazuh stack juga jalan di host yang sama — kalau resource ketat, jalankan bergantian) |
| Storage kosong | 20 GB+ |
| Docker Desktop + WSL2 | Sudah terinstall & integrasi WSL2 aktif |
| Port yang harus free | 9000 (UI), 1515/UDP+1516/TCP (Syslog, **sudah di-offset**), 12201/UDP (GELF), 5044/TCP (Beats) |

⚠️ **Port 1514 (Syslog default) dipakai Wazuh agent.** Semua konfigurasi di dokumen ini sudah pakai port offset `1515`/`1516` supaya dua stack bisa hidup berdampingan di host yang sama tanpa konflik.

Cek Docker jalan dengan benar dari terminal WSL2:

```bash
docker --version
docker compose version
```

---

## 1. Instalasi & Deployment Stack

### 1.1 Buat folder kerja

```bash
mkdir -p ~/graylog-lab && cd ~/graylog-lab
```

### 1.2 Generate password secret & root password hash

```bash
# Password secret (acak, untuk enkripsi internal Graylog — bukan password login)
openssl rand -hex 32

# Root password hash (ganti password contoh dengan password pilihanmu)
echo -n "PasswordPilihanmu123!" | sha256sum
```

🔧 **Catatan penting soal kedua variable ini (sumber kebingungan paling umum):**

| Variable | Fungsi | Dipakai untuk login? |
|---|---|---|
| `GRAYLOG_PASSWORD_SECRET` | Secret key internal buat enkripsi data sensitif di MongoDB (credential input/output, dll) | ❌ Tidak — random string, tidak perlu dihafal |
| `GRAYLOG_ROOT_PASSWORD_SHA2` | Hash SHA256 dari password user `admin` | ✅ Ini yang dipakai login |

⚠️ Jangan ubah `GRAYLOG_PASSWORD_SECRET` setelah Graylog pertama kali jalan — data terenkripsi yang sudah tersimpan bisa gagal di-decrypt.

🔧 **Aturan password buat `GRAYLOG_ROOT_PASSWORD_SHA2`:** minimal 8 karakter, harus ada uppercase, lowercase, digit, dan karakter spesial — ini sebenarnya validasi dari OpenSearch (lihat bagian 1.4), bukan dari Graylog langsung, tapi baik dipraktikkan juga di sini.

### 1.3 Buat file `.env`

Isi `.env` di folder `~/graylog-lab`:

```
GRAYLOG_PASSWORD_SECRET=<paste-hasil-openssl-step-1.2>
GRAYLOG_ROOT_PASSWORD_SHA2=<paste-hasil-sha256-step-1.2>
GRAYLOG_HTTP_EXTERNAL_URI=http://127.0.0.1:9000/
OPENSEARCH_INITIAL_ADMIN_PASSWORD=<password-opensearch-internal>
```

🔧 **`OPENSEARCH_INITIAL_ADMIN_PASSWORD` ini WAJIB diisi** (bukan opsional!). OpenSearch 2.12+ akan **quit dan restart loop terus-menerus** kalau env var ini tidak diset, walaupun `plugins.security.disabled=true` sudah aktif. Ini bug/perilaku yang gak kelihatan dari dokumentasi awal dan jadi sumber error paling lama waktu setup.

Aturan password untuk var ini:
- Minimal 8 karakter
- Harus ada uppercase, lowercase, digit, karakter spesial
- **Tidak boleh mengandung kata `admin`** (akan ditolak dengan pesan "Password is similar to user name")

Contoh aman: `Kr1pt0Lab#2026` (hindari kata admin/opensearch di dalamnya).

### 1.4 Buat `docker-compose.yml`

```yaml
services:
  mongodb:
    image: mongo:6
    restart: unless-stopped
    volumes:
      - mongo_data:/data/db

  opensearch:
    image: opensearchproject/opensearch:2
    restart: unless-stopped
    environment:
      - "OPENSEARCH_JAVA_OPTS=-Xms1g -Xmx1g"
      - "discovery.type=single-node"
      - "plugins.security.disabled=true"
      - "bootstrap.memory_lock=true"
      - "OPENSEARCH_INITIAL_ADMIN_PASSWORD=${OPENSEARCH_INITIAL_ADMIN_PASSWORD}"
    ulimits:
      memlock:
        soft: -1
        hard: -1
    volumes:
      - opensearch_data:/usr/share/opensearch/data

  graylog:
    image: graylog/graylog:6.1
    restart: unless-stopped
    depends_on:
      - mongodb
      - opensearch
    environment:
      - GRAYLOG_PASSWORD_SECRET=${GRAYLOG_PASSWORD_SECRET}
      - GRAYLOG_ROOT_PASSWORD_SHA2=${GRAYLOG_ROOT_PASSWORD_SHA2}
      - GRAYLOG_HTTP_EXTERNAL_URI=${GRAYLOG_HTTP_EXTERNAL_URI}
      - GRAYLOG_MONGODB_URI=mongodb://mongodb:27017/graylog
      - GRAYLOG_ELASTICSEARCH_HOSTS=http://opensearch:9200
    ports:
      - "9000:9000"        # Web UI
      - "1515:1514/udp"    # Syslog UDP -> di-offset, 1514 dipakai Wazuh agent
      - "1516:1514/tcp"    # Syslog TCP -> di-offset juga
      - "12201:12201/udp"  # GELF UDP
      - "5044:5044/tcp"    # Beats input
    volumes:
      - graylog_data:/usr/share/graylog/data

volumes:
  mongo_data:
  opensearch_data:
  graylog_data:
```

> 🔧 Atribut `version:` di awal file **sengaja dihapus** — Compose v2 sudah auto-detect format dan akan kasih warning "obsolete" kalau atribut ini masih ada. Aman dihapus.
>
> Cek tag image `graylog/graylog` terbaru di Docker Hub sebelum deploy, sesuaikan versi jika ada rilis lebih baru dari `6.1`.

### 1.5 Jalankan stack

```bash
docker compose up -d
docker compose ps
```

Tunggu 1-2 menit, lalu pantau log sampai status `(healthy)` di `docker compose ps`, atau cek log langsung:

```bash
docker compose logs -f graylog
```

🔧 **Kalau OpenSearch restart loop** dengan pesan log:
```
No custom admin password found. Please provide a password via the environment variable OPENSEARCH_INITIAL_ADMIN_PASSWORD.
```
Berarti `.env` belum punya `OPENSEARCH_INITIAL_ADMIN_PASSWORD` (lihat bagian 1.3), atau container belum di-recreate setelah `.env` diedit. Fix:
```bash
docker compose down
docker compose up -d --force-recreate
```

### 1.6 Login pertama

- Buka `http://localhost:9000`
- Username: `admin`
- Password: plaintext password yang kamu set di step 1.2 (bukan hash-nya)

🔧 **Kalau muncul "invalid credentials" padahal yakin passwordnya benar:**

1. Verifikasi hash yang ter-load di container sama persis dengan yang di `.env`:
   ```bash
   docker exec -it graylog-lab-graylog-1 env | grep GRAYLOG_ROOT_PASSWORD_SHA2
   ```
2. Kalau beda atau ragu, **generate ulang** dengan password yang pasti diketahui, update `.env`, lalu:
   ```bash
   docker compose down
   docker compose up -d --force-recreate
   ```
3. Tunggu status container `(healthy)` dulu sebelum coba login lagi — kalau masih `health: starting`, auth backend belum sepenuhnya inisialisasi.
4. Ketik password manual di form login (jangan paste) untuk pastikan tidak ada karakter clipboard yang nyangkut.

---

## 2. Konfigurasi Dasar Pasca-Install

### 2.1 Cek index set default

`System > Indices` → pastikan `Default index set` ada dengan setting:
- Rotation strategy: **Time-based**, contoh harian
- Retention: **Delete index**, retain 7-30 hari (cukup untuk lab)

### 2.2 Set timezone

`System > Configuration` → set timezone server, misal `Asia/Jakarta`, agar timestamp event sesuai.

### 2.3 Buat user tambahan (opsional, latihan RBAC)

`System > Users and Teams` → buat user dengan role terbatas, hanya akses ke stream tertentu, sebagai latihan prinsip least-privilege.

### 2.4 🔧 Timezone & root user `admin` yang immutable

Default timezone profile selalu `UTC`, dan tampilan timestamp di Search/Dashboard ikut timezone **profile user**, bukan cuma `System > Configuration`.

**Temuan penting:** root user `admin` (yang dibuat dari `GRAYLOG_ROOT_PASSWORD_SHA2`) punya field `read_only: true` di levelnya — **tidak bisa diedit** lewat UI maupun lewat API (`PUT /api/users/admin` akan selalu balas `500 Internal Server Error: "state should be: hexString has 24 characters"`, bahkan setelah field `id` di payload dihapus). Ini bukan bug, tapi behavior sengaja dari Graylog: root user cuma untuk emergency access, bukan dipakai operasional harian.

**Solusi & best practice:** buat user Admin baru buat dipakai sehari-hari, set timezone di situ:

1. `System / Users and Teams` → **Create User**
2. Isi Username, Full name, Password
3. **Timezone**: langsung pilih `Asia/Jakarta` di form create (gak ada masalah read-only di jalur ini)
4. Roles: centang **Admin**
5. Save → logout dari `admin`, login pakai user baru ini

Simpan `admin` cuma sebagai emergency access (misal kalau user lain ke-lockout), jangan dihapus.

---

## 3. Setup Input (Channel Penerima Log)

Masuk ke `System > Inputs`.

### 3.1 Syslog UDP Input

1. Pilih **Syslog UDP** → **Launch new input**
2. Title: `syslog-udp-lab`, Bind address: `0.0.0.0`, Port: `1514` (port internal container — tetap `1514`, karena offset terjadi di level Docker port mapping, bukan di config Graylog)
3. Save

Test dari terminal (pakai port **eksternal** `1515`, sesuai mapping):

```bash
logger -n localhost -P 1515 -d "Test syslog message dari lab"
```

Cek di menu `Search` Graylog — pesan harus muncul dalam beberapa detik.

### 3.2 GELF UDP Input

1. Pilih **GELF UDP** → **Launch new input**
2. Title: `gelf-udp-lab`, Port: `12201`
3. Save

### 3.3 Beats Input (Filebeat/Winlogbeat)

1. Pilih **Beats** → **Launch new input**
2. Title: `winlogbeat-endpoint`, Port: `5044`
3. TLS bisa di-skip untuk lab, tapi catat ini bukan praktik production-grade
4. Save, pastikan status jadi **Running** (hijau)

🔧 **Penting:** kalau input ini belum dibuat/belum Running, agent (Winlogbeat/Filebeat) yang coba konek akan dapat error seperti `connection aborted`/`EOF` meskipun TCP handshake awal sukses — karena Docker tetap menerima koneksi di port-nya, tapi tidak ada listener Graylog beneran di belakangnya. Selalu pastikan Input **Running** dulu sebelum debug dari sisi agent.

---

## 4. Forward Log dari Source

### 4.1 Linux Auth Log via Filebeat

Install Filebeat di mesin/VM target (sesuaikan versi paket dengan rilis Elastic terbaru):

```bash
curl -L -O https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-amd64.deb
sudo dpkg -i filebeat-amd64.deb
```

Edit `/etc/filebeat/filebeat.yml`:

```yaml
filebeat.inputs:
  - type: log
    paths:
      - /var/log/auth.log
    fields:
      log_type: linux_auth
    fields_under_root: true

output.logstash:
  hosts: ["<IP-host-graylog>:5044"]
```

Jalankan:

```bash
sudo systemctl enable filebeat
sudo systemctl start filebeat
```

### 4.2 Windows Security + Sysmon via Winlogbeat (sudah divalidasi end-to-end)

**Skenario nyata:** Sysmon + Winlogbeat jalan **native di PC Windows host** — PC yang sama dengan Docker Desktop tempat Graylog jalan. Karena itu, `127.0.0.1:5044` cukup, tidak perlu cari IP WSL2.

#### 4.2.1 Install Sysmon (PowerShell, run as Administrator)

```powershell
Invoke-WebRequest -Uri "https://download.sysinternals.com/files/Sysmon.zip" -OutFile "$env:USERPROFILE\Downloads\Sysmon.zip"
Expand-Archive "$env:USERPROFILE\Downloads\Sysmon.zip" -DestinationPath "$env:USERPROFILE\Downloads\Sysmon"
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/SwiftOnSecurity/sysmon-config/master/sysmonconfig-export.xml" -OutFile "$env:USERPROFILE\Downloads\Sysmon\sysmonconfig.xml"

cd "$env:USERPROFILE\Downloads\Sysmon"
.\Sysmon64.exe -accepteula -i sysmonconfig.xml
```

Verifikasi:
```powershell
sc query Sysmon64
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 5
```

#### 4.2.2 Install Winlogbeat & edit config

Download dari elastic.co, extract ke `C:\Program Files\Winlogbeat\`.

🔧 **Config default Winlogbeat 8.x sudah include `Security` dan `Microsoft-Windows-Sysmon/Operational`** di bagian `winlogbeat.event_logs` — bahkan plus `Windows PowerShell` dan `Microsoft-Windows-PowerShell/Operational` (bagus untuk deteksi T1059.001 nanti). **Tidak perlu diubah** bagian ini.

Yang **wajib diubah** adalah bagian output — default-nya mengarah ke Elasticsearch, harus dialihkan ke Logstash/Graylog:

```yaml
# ---------------------------- Elasticsearch Output ----------------------------
#output.elasticsearch:
  #hosts: ["localhost:9200"]
  #pipeline: "winlogbeat-%{[agent.version]}-routing"

# ------------------------------ Logstash Output -------------------------------
output.logstash:
  hosts: ["127.0.0.1:5044"]
```

🔧 **Error paling umum di tahap ini:** log Winlogbeat menunjukkan `"elasticsearch url: http://localhost:9200"` dan error `connection refused` ke port 9200 — artinya file config yang dieksekusi **masih versi default** (output Elasticsearch belum benar-benar dimatikan). Pastikan dengan:
```powershell
Select-String -Path .\winlogbeat.yml -Pattern "^output\."
```
Harus muncul `output.logstash:`, **tidak boleh** ada `output.elasticsearch:` tanpa `#` di depannya.

#### 4.2.3 Install & jalankan sebagai service

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process -Force
.\install-service-winlogbeat.ps1
Start-Service winlogbeat
Get-Service winlogbeat
```

🔧 **Error Execution Policy** (`cannot be loaded because running scripts is disabled`) → fix dengan `Set-ExecutionPolicy` di atas, `-Scope Process` artinya cuma berlaku untuk sesi PowerShell ini saja (aman, tidak mengubah policy sistem permanen).

🔧 **Kalau `Stop-Service winlogbeat` menggantung** (`WARNING: Waiting for service to stop...` berulang) → service stuck, force kill:
```powershell
Get-Process winlogbeat | Stop-Process -Force
```

#### 4.2.4 Debug manual (kalau ada error koneksi)

Jalankan di foreground untuk lihat log real-time:
```powershell
.\winlogbeat.exe -e -c winlogbeat.yml
```

Yang dicari:
- ✅ `Connecting to backoff(async(tcp://127.0.0.1:5044))` lalu `... established` dan **tidak ada error setelahnya** → berhasil
- ❌ `established` tapi langsung diikuti `client is not connected` / `EOF` / `connection aborted` → Beats Input di Graylog **belum dibuat atau belum Running** (lihat bagian 3.3)

🔧 **Catatan lokasi log berbeda antara mode manual vs mode service:**

| Mode jalan | Lokasi log |
|---|---|
| Manual (`.\winlogbeat.exe -e -c winlogbeat.yml`) | Langsung ke console (stderr), tidak ada file |
| Sebagai Windows Service (`install-service-winlogbeat.ps1`) | `C:\ProgramData\winlogbeat\logs\winlogbeat-<tanggal>.ndjson` (**bukan** di folder install `C:\Program Files\Winlogbeat\...\logs\`) |

Cek log service:
```powershell
Get-Content "C:\ProgramData\winlogbeat\logs\winlogbeat-<tanggal>.ndjson" -Tail 50
```

🔧 **Soal status service & auto-restart:** pastikan `StartType` adalah `Automatic`, bukan `Manual` (default dari script install kadang `Automatic` sudah benar, tapi tetap cek):
```powershell
Get-Service winlogbeat | Select-Object Name, Status, StartType
```

Kalau ketemu entry Event Log System `"The winlogbeat service terminated unexpectedly"` — **cek dulu apakah itu bertepatan dengan momen kamu force-kill proses manual** (`Stop-Process -Force`) waktu debugging. Force-kill memang tercatat sebagai "terminated unexpectedly" walau bukan crash sungguhan. Validasi service sehat dengan cek log ndjson terbaru — kalau bersih dari error berulang, service stabil.

### 4.3 Validasi penerimaan

Di Graylog `Search`, query:
```
gl2_source_input:*
```

🔧 **Catatan penting soal nama field:** Graylog otomatis mengganti titik (`.`) jadi underscore (`_`) di nama field. Jadi field ECS standar Winlogbeat seperti `winlog.event_id` akan muncul sebagai **`winlogbeat_winlog_event_id`** di Graylog. Ini normal, bukan error.

Karena Winlogbeat 8.x sudah auto-parsing ke struktur ECS, **Pipeline Rule GROK manual untuk Sysmon (bagian 5) jadi tidak diperlukan** untuk source ini — field sudah terstruktur otomatis dari agent-nya. GROK pipeline tetap relevan untuk source yang kirim raw syslog tanpa Beats (misal firewall, custom app log).

---

## 5. Parsing — Extractor & Pipeline Rule

> Bagian ini relevan untuk source yang **belum** auto-parsing (raw syslog, GELF custom). Untuk Winlogbeat/Filebeat modern, field sudah ter-struktur otomatis lewat ECS — skip ke bagian 6.

### 5.1 Extractor sederhana (berbasis UI, untuk field tunggal)

`System > Inputs > pilih input > Manage extractors > Add extractor` — contoh extract `source_ip` dari field `message` pakai Regex.

### 5.2 Pipeline Rule (untuk parsing kompleks, contoh raw syslog)

`System > Pipelines > Rules > Create Rule`:

```
rule "parse_generic_event"
when
  has_field("message") AND contains(to_string($message.message), "EventID=1")
then
  let extracted = grok(
    pattern: "EventID=%{NUMBER:event_id} Image=%{NOTSPACE:process_image} CommandLine=%{GREEDYDATA:command_line}",
    value: to_string($message.message)
  );
  set_fields(extracted);
end
```

### 5.3 Pipeline + Stage

`System > Pipelines > Pipelines > Create Pipeline` → tambahkan rule di atas pada **Stage 0** → connect pipeline ke stream target.

---

## 6. Stream Setup (Routing & Isolasi) — Sudah Divalidasi

🔧 **Cara paling praktis (terbukti jalan)**, lebih mudah dari sekadar tulis rule manual berdasar Input ID:

1. `Streams > Create Stream` → Title `windows-endpoint`, Description bebas, Index Set default → **Update stream**
   - Checkbox "Remove matches from 'Default Stream'" **biarkan tidak dicentang dulu** selama testing, supaya event tetap juga kelihatan di Default Stream sebagai jaga-jaga. Centang setelah rule terbukti benar.
2. Masuk ke **Manage Rules** stream tersebut
3. Di bagian **"1. Load a message to test rules"** → pilih Input dari dropdown (misal `winlogbeat-endpoint`) → **Load Message**. Ini ambil 1 message asli terbaru dari input itu sebagai bahan test.
4. Klik **Add stream rule**:
   - **Field**: `source` (lebih mudah dibaca/divalidasi dibanding `gl2_source_input` yang berupa ID panjang)
   - **Type**: **match exactly**
   - **Value**: hostname endpoint, misal `DESKTOP-F33GPPM`
5. Save → sistem otomatis cek apakah message yang di-load tadi match dengan rule
6. Klik **"I'm done!"**
7. Validasi final: buka `Search`, filter ke stream `windows-endpoint` (dropdown stream di search bar) → event harus muncul real-time

Ulangi pola ini untuk source lain (`linux-auth`, `firewall-logs`, dst) — field pembeda bisa `source`, `gl2_source_input`, atau field custom lain tergantung source-nya.

### 6.1 🔧 Index Set Terpisah per Stream

Secara default, semua stream nulis ke **Default index set**. Untuk isolasi storage & retention yang lebih rapi (mirip prinsip isolasi per-client/kategori di MSSP), pisahkan tiap kategori log ke Index Set-nya sendiri.

**Konsep:** Index Set = grup index OpenSearch dengan setting rotation/retention sendiri. Tiap Stream nulis ke satu Index Set.

🔧 **Catatan versi:** Graylog 6.1 sudah pindah dari model lama (`Rotation period` + `Max number of indices`) ke model **Data Tiering** sebagai default (model lama tetap ada di tab "Legacy (Deprecated)" kalau dibutuhkan).

**Buat Index Set baru** — `System > Indices > Index Sets` → **Create index set**, isi:

**Configuration Information:**
| Field | Isi |
|---|---|
| Title | `windows-endpoint-indices` |
| Description | `Index set untuk log endpoint Windows (Security & Sysmon) dari stream windows-endpoint` |

**Details:**
| Field | Isi | Alasan |
|---|---|---|
| Index prefix | `windows` | Wajib unik & lowercase — jadi nama index `windows_0`, `windows_1`, dst. **Field ini sering kelupaan diisi dan jadi alasan tombol Create disabled.** |
| Analyzer | `standard` | Default, gak perlu diubah |
| Index Shards | `1` | Single-node lab, nambah shard cuma nambah overhead tanpa manfaat |
| Index Replica | `0` | **Wajib 0** — kalau >0, cluster health jadi Yellow karena gak ada node lain buat replica |
| Maximum Number of Segments | `1` | Default, cukup untuk volume lab |
| Disable Index Optimization after Rotation | Jangan dicentang | Biarkan optimization jalan, bantu compress index lama |
| Field Type Refresh Interval | `5 seconds` | Default |

**Rotation & Retention (tab Data Tiering, default):**
| Field | Isi | Alasan |
|---|---|---|
| Min. days in storage | `7` | Data dijamin tersimpan minimal 7 hari buat investigasi |
| Max. days in storage | `14` | Auto-delete setelah 14 hari, jaga storage lab |

**Field Type Profile:** biarkan kosong (`Select index field type profile`) — fitur lanjutan, belum perlu di tahap ini.

Klik **Create index set**.

**Pindahkan Stream ke Index Set baru:**
1. `Streams` → pilih `windows-endpoint` → **Edit**
2. Ganti **Index Set**: `Default index set` → `windows-endpoint-indices`
3. **Update stream**

⚠️ Index lama yang sudah terbentuk di Default index set **tidak ikut pindah** — ini cuma mengatur ke mana data **baru** masuk mulai sekarang.

---

## 7. Eksplorasi Search Sebelum Bikin Alert

> Validasi data dulu sebelum nentuin threshold alert — biar gak asal tebak.

### Syntax dasar

| Query | Fungsi |
|---|---|
| `winlogbeat_winlog_event_id:1` | Filter exact EventID (1 = Process Create) |
| `winlogbeat_winlog_event_id:(1 OR 3 OR 11)` | Multiple EventID (Process Create, Network Connect, File Create) |
| `source:DESKTOP-F33GPPM` | Filter by hostname |
| `message:*powershell*` | Free text search |
| `_exists_:winlogbeat_process_command_line` | Cari message yang punya field tertentu |
| `NOT winlogbeat_winlog_event_id:1` | Exclude EventID 1 (biar gak ke-flood Process Create) |

### Langkah eksplorasi yang berguna

1. **Distribusi EventID** — search `*` di stream `windows-endpoint`, klik field `winlogbeat_winlog_event_id` di sidebar → **Quick Values** untuk breakdown persentase
2. **Baseline proses normal** — `winlogbeat_winlog_event_id:1`, lihat `winlogbeat_process_executable`/`winlogbeat_process_command_line`
3. **Aktivitas PowerShell** (warming up untuk use case T1059.001):
   ```
   winlogbeat_winlog_channel:"Microsoft-Windows-PowerShell/Operational" OR winlogbeat_winlog_channel:"Windows PowerShell"
   ```
4. **Network Connection** (Sysmon EventID 3, kalau config-nya enable): `winlogbeat_winlog_event_id:3`

---

## 8. Dashboard

`Dashboards > Create dashboard`:

- Widget 1: **Message count over time** (semua stream)
- Widget 2: **Top values** untuk field `source`/`winlogbeat_process_executable`
- Widget 3: **Pie chart** breakdown `winlogbeat_winlog_event_id` (stream Windows)
- Widget 4: **Data table** untuk top 10 pesan dengan severity tinggi

---

## 9. Alerting

### 9.1 Event Definition

`Alerts > Event Definitions > Create Event Definition`:

- Condition type: **Filter & Aggregation**
- Search query contoh: `winlogbeat_winlog_event_id:4625` (failed logon Windows), threshold `count() > 5` dalam window 5 menit
- Search within: Stream `windows-endpoint`
- Field grouping: `source` atau field `TargetUserName` (kalau tersedia) untuk deteksi brute force per akun

### 9.2 Notification

`Notifications > Create Notification`:

- Tipe: HTTP Webhook (paling fleksibel untuk lab, bisa diarahkan ke endpoint test seperti webhook.site) atau Email (jika SMTP lab tersedia)
- Hubungkan notification ini ke Event Definition di atas

### 9.3 Test trigger

Generate kondisi pemicu (misal beberapa kali login gagal lewat RDP/SSH ke target), lalu cek `Alerts > Alerts & Events` apakah event tercatat dan notifikasi terkirim.

---

## 10. Use Case Validation (MITRE ATT&CK-mapped)

| Use Case | MITRE ATT&CK | Data Source | Cara Validasi |
|---|---|---|---|
| Brute force SSH/RDP | T1110 | Auth log / Security EID 4625 | Simulasi login gagal berulang |
| Suspicious PowerShell encoded command | T1059.001 | Sysmon EID 1 / PowerShell Operational | Atomic Red Team T1059.001 |
| DNS tunneling | T1071.004 | DNS query log | Generate volume query tinggi via tool simulasi |
| Lateral movement SMB | T1021.002 | Windows Security | Atomic Red Team T1021 |
| New local admin account | T1098 | Security EID 4732 | `net localgroup administrators user /add` |

---

## 11. Tuning & Operasional

- [ ] Review false positive mingguan selama 2-4 minggu pertama, sebelum perketat threshold
- [ ] Catat baseline volume log normal per source sebelum menetapkan correlation rule (lihat bagian 7)
- [ ] Audit ulang index retention setelah storage lab terisi, sesuaikan rotation policy
- [ ] Dokumentasikan setiap stream rule & pipeline rule (tujuan, field hasil, stream tujuan) agar mudah ditelusuri saat troubleshooting

---

## 12. Troubleshooting Umum (Hasil Real Implementasi)

| Gejala | Kemungkinan Sebab | Cek / Fix |
|---|---|---|
| OpenSearch restart loop terus, pesan "No custom admin password found" | `OPENSEARCH_INITIAL_ADMIN_PASSWORD` belum diset di `.env`/compose | Tambahkan env var (lihat 1.3), `docker compose down && up -d --force-recreate` |
| Password OpenSearch ditolak: "Password is similar to user name" | Password mengandung kata `admin` | Pakai password yang tidak mengandung kata `admin`/`opensearch` |
| Login Graylog "invalid credentials" padahal yakin password benar | Hash di `.env` tidak sinkron dengan yang ter-load di container, atau container belum di-recreate | `docker exec -it graylog-lab-graylog-1 env \| grep GRAYLOG_ROOT_PASSWORD_SHA2`, bandingkan; `--force-recreate` kalau beda |
| Winlogbeat log: `"elasticsearch url: http://localhost:9200"`, connection refused | File `winlogbeat.yml` masih default, output Elasticsearch belum dimatikan | `Select-String -Path .\winlogbeat.yml -Pattern "^output\."` → pastikan `output.logstash:` aktif |
| Winlogbeat: koneksi `established` tapi langsung `client is not connected`/`EOF` | Beats Input di Graylog belum dibuat atau belum status Running | `System > Inputs` → pastikan ada input Beats, status hijau Running |
| `install-service-winlogbeat.ps1` error "running scripts is disabled" | PowerShell Execution Policy | `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process -Force` |
| `Stop-Service winlogbeat` menggantung lama | Service stuck | `Get-Process winlogbeat \| Stop-Process -Force` |
| Field Winlogbeat tidak sesuai ekspektasi (mis. `winlog.event_id` tidak ketemu) | Graylog mengganti `.` jadi `_` di nama field | Cari sebagai `winlogbeat_winlog_event_id`, bukan `winlog.event_id` |
| Timezone profile tetap `UTC` walau sudah diganti di form Edit (atau gak ada tombol Edit muncul) | Root user `admin` bersifat `read_only`, tidak bisa diedit via UI/API | Buat user Admin baru khusus operasional harian, set timezone di situ (lihat 2.4) |
| `Get-Content` ke folder `logs` di dalam folder install Winlogbeat selalu "path not found" | Service Windows nulis log ke lokasi berbeda dari mode manual | Cek `C:\ProgramData\winlogbeat\logs\winlogbeat-<tanggal>.ndjson`, bukan folder install |
| Event Log System: "winlogbeat service terminated unexpectedly" | Bisa jadi efek `Stop-Process -Force` manual saat debugging, bukan crash asli | Cek log ndjson terbaru — kalau bersih, service sebenarnya stabil |
| Log tidak masuk sama sekali (general) | Port tertutup / firewall host | `docker compose ps`, test `nc -uvz <host> <port>` |
| Field tidak ter-parse (GROK) | Pattern salah / nama field typo | Test pattern di `System > Pipelines > Simulate` |
| UI lambat / search timeout | Index terlalu besar untuk resource lab | Perkecil retention atau tambah resource Docker Desktop |

---

## 13. Referensi

- Graylog Official Documentation (instalasi, pipeline rules, GROK reference)
- OpenSearch Documentation — `OPENSEARCH_INITIAL_ADMIN_PASSWORD` requirement (2.12+)
- MITRE ATT&CK Navigator — mapping use case
- Atomic Red Team — validasi teknik deteksi
- SwiftOnSecurity Sysmon config — baseline konfigurasi Sysmon untuk endpoint visibility
- Elastic Winlogbeat Documentation — referensi field ECS
