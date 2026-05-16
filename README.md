# Hermes SOUL Guide — Agent Setup

> Panduan membuat AI agent yang **pintar, otonom, mandiri, punya akun sendiri, punya akses sendiri, dan tetap punya batas**.
>
> Based on: https://guide.mahiru.my.id/id/

---

## 3 Pilar Agent Mandiri

| Pilar | Penjelasan |
|-------|-----------|
| **Konteks** | Agent tahu siapa dirinya, siapa owner-nya, gaya komunikasi, dan workflow |
| **Akses** | Agent punya akun sendiri (wallet, email, GitHub, Discord, browser, server) |
| **Batas** | Agent tahu kapan boleh jalan sendiri, kapan log, kapan minta izin |

---

## Struktur Repository

```
.
├── SOUL.md                          # Identitas permanen agent (file pertama yang dibaca)
├── .agent/
│   ├── config.yaml                  # Konfigurasi Hermes (model, behavior, tools)
│   └── credentials/                 # Credential files (NEVER commit actual secrets)
│       ├── .gitignore               # Auto-ignore semua *.env, *.json, *.key
│       └── .gitkeep                 # Placeholder + daftar expected files
└── README.md                        # File ini
```

---

## Cara Setup

### 1. Clone & Personalisasi SOUL.md

```bash
git clone <repo-url>
cd Aligned-
```

Edit `SOUL.md` — ganti semua placeholder `[...]` dengan data agent kamu:
- Nama, role, bahasa, owner
- Communication style
- Daftar akses yang dimiliki
- Level otonomi per aksi

### 2. Simpan Credentials

Buat file credential di `.agent/credentials/`:

```bash
# Contoh
echo "WALLET_PRIVATE_KEY=0x..." > .agent/credentials/wallet.env
echo "GITHUB_PAT=ghp_..." > .agent/credentials/github-pat.env
echo "EMAIL_USER=agent@domain.com" > .agent/credentials/email.env
echo "EMAIL_PASS=..." >> .agent/credentials/email.env
```

> **PENTING**: File `.gitignore` sudah mengecualikan semua `*.env`, `*.json`, `*.key`, `*.txt` di folder credentials. Jangan pernah commit credential asli.

### 3. Konfigurasi config.yaml

Edit `.agent/config.yaml`:
- Set model & provider
- Atur approval mode (`yolo` / `smart` / `always`)
- Enable/disable fitur sesuai kebutuhan

### 4. Testing (Jangan Dilewati)

| Step | Aksi |
|------|------|
| 1 | Mulai dari task **read-only / low-risk**: cek balance, baca repo, rangkum email |
| 2 | Nilai: terlalu pasif? agresif? verbose? salah konteks? |
| 3 | Koreksi → simpan ke SOUL.md (aturan umum) atau memory (preferensi spesifik) |

### 5. Iterasi

```
Task kecil → koreksi → simpan koreksi → task lebih besar → repeat
```

Agent yang bagus **tumbuh dari koreksi berulang**, bukan dari 1 prompt sempurna.

---

## Level Otonomi

| Level | Kapan | Contoh |
|-------|-------|--------|
| **Fully Autonomous** | Risiko rendah, milik agent | Swap crypto, push branch, posting akun sendiri |
| **Autonomous + Log** | Otonom tapi perlu transparansi | Cron job, update terjadwal |
| **Wajib Konfirmasi** | Risiko tinggi / irreversible | Payment baru, delete repo, force push |

---

## Credential Management

```
User memberikan credential
  → Agent simpan ke ~/.agent/credentials/
    → Agent tulis behavior di SOUL.md
      → Agent reference by path, BUKAN isinya
```

**Rules:**
- Jangan taruh credential di SOUL.md
- Jangan paste credential di output/chat
- Selalu mask: `ghp_***abc`
- Reference by path: "PAT tersimpan di `~/.agent/credentials/github-pat.env`"

---

## Autonomous Login (Opsional)

### Google
- Simpan email + password di `credentials/google-auth.txt`
- Simpan TOTP secret key (bukan 6-digit code) untuk 2FA otonom
- Gunakan `pyotp` untuk generate code

### X/Twitter
- **Utama**: Cookie-based (export setelah login manual 1x)
- **Fallback**: Username + password + backup code

---

## Tanda Behavior Perlu Diperbaiki

| Gejala | Solusi |
|--------|--------|
| Terlalu pasif | Kurangi "wajib izin" di SOUL.md |
| Terlalu agresif | Tambah batas yang jelas |
| Terlalu verbose | Tambah aturan panjang jawaban |
| Salah konteks | Tambah aturan domain-spesifik |

---

## Memory vs Skills vs Session

| Tipe | Fungsi |
|------|--------|
| **Memory** | Always-on: preferensi, fakta, konvensi, koreksi |
| **Skills** | Procedural: workflow reusable (auto-generated setelah task kompleks) |
| **Session Search** | Recall: task progress, outcomes dari session lalu |

---

## Prinsip Utama

1. **Akun sendiri mengubah segalanya** — Otonomi naik karena konsekuensi milik agent
2. **Memory adalah investasi** — 1 koreksi mencegah ratusan kesalahan serupa
3. **Behavior tumbuh dari koreksi** — Bukan ditulis sekaligus
4. **Mulai kecil** — 1 akses → test → tambah. Jangan sekaligus.

---

## License

MIT
