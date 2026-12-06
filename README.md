# GodotQuest Runtime

Runtime **Godot 4.7.2 WebAssembly** untuk [GodotQuest](https://godotquest.marsanix.web.id), disajikan di origin terpisah:

**https://godotquest-runtime.marsanix.web.id**

Repo ini hanya berisi artefak runtime. Aplikasi utama—landing, dashboard, pelajaran, simulator, dan demo canvas—tidak ada di sini.

## Isi repo

```text
host.html     # wrapper runtime + relay postMessage
build/        # hasil export Godot Web: index.html/js/wasm/pck
.nojekyll     # menonaktifkan Jekyll di GitHub Pages
```

Path berikut wajib tetap sama karena dipakai aplikasi:

- `/godot-runner/host.html`
- `/godot-runner/build/index.html`
- `/godot-runner/build/index.wasm` — MIME `application/wasm`
- `/godot-runner/build/index.pck` — MIME `application/octet-stream`

Aplikasi memuat `host.html` dari origin ini; wrapper kemudian menyematkan `build/index.html`.

## Cara kerja

1. App mengirim kode ke wrapper via `postMessage({ type: 'lgo-run', code }, origin runtime)`.
2. `host.html` memvalidasi `event.source`, origin parent (dari `document.referrer`/`ancestorOrigins`), dan tipe pesan.
3. Wrapper meneruskan kode ke engine melalui `frame.contentWindow.lgoReceiveCode`.
4. Engine mengirim `ready` / `running` / `ran` / `output` / `error`; wrapper meneruskannya ke parent.
5. App memvalidasi `event.origin` dan `event.source` sebelum menampilkan output.

Kode user tidak dapat membaca DOM atau `localStorage` aplikasi karena berbeda origin. Ini **bukan** sandbox komputasi: belum ada loop guard, batas CPU, atau grader server.

## Deploy (GitHub Pages)

1. Push repo ini ke `https://github.com/marsanix/GodotQuest-runtime`.
2. **Settings → Pages → Deploy from a branch → `main` / `(root)`**.
3. Custom domain: `godotquest-runtime.marsanix.web.id`.
4. Di Cloudflare, buat CNAME `godotquest-runtime` → `marsanix.github.io` dengan proxy **DNS only** sampai sertifikat HTTPS GitHub aktif. Ikuti verifikasi TXT jika GitHub memintanya.
5. Aktifkan **Enforce HTTPS** setelah sertifikat terbit.
6. Setelah sertifikat aktif, proxy Cloudflare boleh diaktifkan (orange cloud) agar Transform Rules bisa menambahkan header.

Jangan memasang custom domain ini di repo aplikasi. App dan runtime harus tetap berbeda origin.

## Header production

GitHub Pages tidak mengirim security header. Tambahkan lewat **Cloudflare → Rules → Transform Rules → Modify Response Header** untuk hostname runtime:

```http
Content-Security-Policy: default-src 'self'; base-uri 'self'; object-src 'none'; frame-ancestors 'self' https://godotquest.marsanix.web.id; form-action 'none'; script-src 'self' 'unsafe-inline' 'wasm-unsafe-eval' blob:; style-src 'self' 'unsafe-inline'; img-src 'self' data: blob:; font-src 'self' data:; connect-src 'self'; worker-src 'self' blob:; frame-src 'self'; media-src 'self' blob:
X-Content-Type-Options: nosniff
X-XSS-Protection: 0
Referrer-Policy: no-referrer
Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=(), usb=()
Cross-Origin-Resource-Policy: cross-origin
```

- Jangan menambahkan `X-Frame-Options` di runtime; gunakan `frame-ancestors`.
- `frame-ancestors` harus memuat origin app: `https://godotquest.marsanix.web.id`.
- Referensi lengkap ada di [SECURITY.md](https://github.com/marsanix/GodotQuest/blob/main/SECURITY.md).

Disarankan juga memblokir `/godot-runner/*` di origin app lewat Cloudflare WAF, sehingga app hanya menyajikan `index.html` dan `assets/`.

## Verifikasi

```bash
curl -I https://godotquest-runtime.marsanix.web.id/godot-runner/host.html
curl -I https://godotquest-runtime.marsanix.web.id/godot-runner/build/index.wasm
curl -I https://godotquest-runtime.marsanix.web.id/godot-runner/build/index.pck
```

Harapan: status `200`, wasm `application/wasm`, pck `application/octet-stream`.

Uji fungsional dari app: buka `https://godotquest.marsanix.web.id/#/playground/godot`, tekan **Jalankan**, lalu jalankan ulang script tanpa memuat ulang engine.

## Rebuild runtime

Source dan project Godot ada di repo utama: [godot-runner/](https://github.com/marsanix/GodotQuest/tree/main/godot-runner). Jangan mengedit `build/index.*` secara manual karena akan tertimpa saat export.

```bash
godot --headless --path godot-runner --export-release "Web" godot-runner/build/index.html
```

Setelah export, salin ulang `godot-runner/build/` dan `godot-runner/host.html` ke repo ini, lalu commit dan push. Dibutuhkan Godot **4.7.2** dan Web export templates.

## Batasan

- Kode user tetap berjalan di perangkat pengguna; belum ada sandbox komputasi atau loop guard.
- Script hanya ditempelkan ke `Node2D`; belum ada pemilihan scene/asset atau API whitelist.
- Wasm berukuran ±38 MB; boot pertama lebih lama, terutama di mobile.
- Belum ada grader atau penilaian otomatis di server.

## Lisensi & kredit

Godot Engine © Godot Engine contributors, lisensi MIT. "Godot" adalah merek dagang Godot Foundation. Repo ini adalah bagian dari GodotQuest dan tidak berafiliasi resmi dengan Godot Foundation.
