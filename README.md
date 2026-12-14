# artdock-registry

Repository pusat registri aplikasi untuk **ArtDock Station** (`artdock-registry.json`) sekaligus penyedia Reusable GitHub Workflow [`.github/workflows/reusable-expo-artdock.yml`](.github/workflows/reusable-expo-artdock.yml) untuk membangun APK Android secara lokal via EAS CLI, mempublikasikan GitHub Release, dan mendaftarkan atau memperbarui entri aplikasi secara otomatis ke `artdock-registry.json`.

---

## 1. Checklist Konfigurasi `app.json` dan `eas.json`

Pastikan repository aplikasi Expo / React Native Anda sudah memenuhi checklist berikut sebelum memanggil workflow:

### Checklist `app.json`

- [ ] `expo.name` — Nama aplikasi yang ditampilkan di ArtDock Station.
- [ ] `expo.description` — Deskripsi singkat aplikasi *(opsional; jika kosong akan memakai deskripsi fallback otomatis)*.
- [ ] `expo.version` — Versi aplikasi berformat semver, misalnya `"1.0.0"`.
- [ ] `expo.android.package` — Application ID / package name Android yang valid dan unik (misalnya `"com.abvshel.namaapp"`). Nilai ini menjadi `id` unik entri di `artdock-registry.json`.
- [ ] `expo.android.versionCode` — Bilangan bulat positif (`1`, `2`, `3`, ...) yang digunakan sebagai `buildNumber`. Naikkan nilainya di setiap rilis baru.
- [ ] `expo.icon` — Path lokal ikon aplikasi (misalnya `"./assets/images/icon.png"`). Jika `expo.icon` tidak diisi, workflow akan membaca `expo.android.adaptiveIcon.foregroundImage`. Prefix `./` akan dinormalisasi otomatis menjadi `iconUrl`.
- [ ] `expo.extra.eas.projectId` — ID proyek EAS (bisa didapatkan dengan menjalankan `npx eas init` atau dari dashboard Expo) agar `eas build --local` berjalan non-interaktif di CI.

Contoh `app.json`:

```json
{
  "expo": {
    "name": "NamaAplikasi",
    "slug": "nama-aplikasi",
    "description": "Deskripsi singkat fungsi utama aplikasi Anda.",
    "version": "1.0.0",
    "icon": "./assets/images/icon.png",
    "android": {
      "package": "com.abvshel.namaaplikasi",
      "versionCode": 1,
      "adaptiveIcon": {
        "foregroundImage": "./assets/images/adaptive-icon.png",
        "backgroundColor": "#ffffff"
      }
    },
    "extra": {
      "eas": {
        "projectId": "00000000-0000-0000-0000-000000000000"
      }
    }
  }
}
```

### Checklist `eas.json`

- [ ] File `eas.json` tersedia di root repository.
- [ ] Profile yang dipilih pada input `eas_profile` (default: `preview`) dikonfigurasi menghasilkan **APK** (`"android": { "buildType": "apk" }`), bukan `.aab`.

Contoh `eas.json`:

```json
{
  "cli": {
    "version": ">= 12.0.0"
  },
  "build": {
    "preview": {
      "distribution": "internal",
      "android": {
        "buildType": "apk"
      }
    },
    "production": {
      "android": {
        "buildType": "apk"
      }
    }
  }
}
```

---

## 2. Setup GitHub Secrets

Tambahkan dua secret berikut pada **repository aplikasi Expo Anda** melalui menu **Settings -> Secrets and variables -> Actions -> New repository secret**:

1. **`EXPO_TOKEN`** (wajib)
   - Buka [expo.dev](https://expo.dev) -> **Account Settings** -> **Access Tokens** -> **Create Token**.
   - Salin token tersebut dan simpan sebagai secret `EXPO_TOKEN`.
   - Digunakan oleh `eas-cli` untuk autentikasi saat menjalankan build Android lokal di runner GitHub Actions.

2. **`REGISTRY_REPO_TOKEN`** (wajib)
   - Token `GITHUB_TOKEN` bawaan repository aplikasi hanya bisa menulis ke repository itu sendiri dan tidak memiliki izin push ke `abVshel/artdock-registry`.
   - Buat **Personal Access Token** di GitHub (**GitHub Settings -> Developer settings -> Personal access tokens**):
     - **Fine-grained token** *(disarankan)*: atur **Repository access** ke **Only select repositories** -> pilih `abVshel/artdock-registry`, lalu berikan izin **Repository permissions -> Contents: Read and write**.
     - **Classic token**: centang scope **`repo`**.
   - Salin token tersebut dan simpan di repository aplikasi Anda sebagai secret `REGISTRY_REPO_TOKEN`.

---

## 3. Contoh File `.github/workflows/publish-artdock.yml`

Buat file `.github/workflows/publish-artdock.yml` di repository aplikasi Expo Anda dengan isi berikut (siap salin, sesuaikan nilai `apk_filename` dan `app_status` bila perlu):

```yaml
name: Publish APK to ArtDock

on:
  push:
    tags:
      - 'v*'

jobs:
  publish:
    permissions:
      contents: write
    uses: abVshel/artdock-registry/.github/workflows/reusable-expo-artdock.yml@main
    with:
      apk_filename: 'nama-aplikasi.apk'
      app_status: 'stable'
      eas_profile: 'preview'
      # whats_new: |
      #   - Tambah fitur baru A
      #   - Perbaikan bug B
    secrets:
      EXPO_TOKEN: ${{ secrets.EXPO_TOKEN }}
      REGISTRY_REPO_TOKEN: ${{ secrets.REGISTRY_REPO_TOKEN }}
```

> **Catatan `permissions: contents: write`**: Menyertakan blok `permissions` pada job pemanggil memastikan `GITHUB_TOKEN` tetap diizinkan membuat GitHub Release dan mengunggah file APK meskipun pengaturan bawaan Actions di repository Anda bersifat *read-only*.

### Referensi Input Reusable Workflow

| Input | Tipe | Wajib | Default | Keterangan |
| --- | --- | --- | --- | --- |
| `apk_filename` | `string` | Tidak | `'app-release.apk'` | Nama file APK hasil build lokal dan aset yang diunggah ke GitHub Release. |
| `app_status` | `string` | Tidak | `'stable'` | Status aplikasi di `artdock-registry.json` (misalnya `stable`, `beta`, `development`). |
| `eas_profile` | `string` | Tidak | `'preview'` | Nama profile build di `eas.json` yang dipakai untuk `eas build --local`. |
| `whats_new` | `string` | Tidak | `''` | Ringkasan fitur/perbaikan manual (dipisah baris baru atau `;`). Jika kosong, diambil otomatis dari riwayat commit `feat:` / `fix:`. |

---

## 4. Panduan Pesan Commit & Merilis Versi Pertama

### Panduan Menulis Pesan Commit (`feat:` / `fix:`)

Jika input `whats_new` dikosongkan, workflow otomatis menyusun hingga **4 poin `whatsNew`** (dan daftar `changelog`) dari riwayat commit sejak tag `v*` sebelumnya:

- **Gunakan awalan `feat:` atau `fix:`** (boleh disertai scope, misalnya `feat(map): ...` atau `fix(auth): ...`) untuk perubahan yang layak dibaca pengguna. Awalan akan dibersihkan dan huruf pertamanya dikapitalkan otomatis.
- **Pesan teknis otomatis disaring** dari `whatsNew`, termasuk `bump version`, `update workflow`, `merge branch`, `chore(release):`, `ci:`, dan `build:`.
- Jika tidak ada commit `feat:` / `fix:` yang lolos saringan, workflow akan mengisi pesan fallback:
  `Pembaruan stabilitas dan peningkatan performa aplikasi <name> <version>.`

Contoh pesan commit:

```text
# Muncul di What's New (bersih & ramah pengguna)
feat: tambah mode gelap otomatis
fix(player): perbaiki audio berhenti saat layar terkunci

# Otomatis disaring dari What's New
chore(release): bump version to 1.0.1
ci: update workflow cache
build: upgrade gradle wrapper
```

### Cara Merilis Versi Pertama (`v1.0.0`)

1. Pastikan `app.json`, `eas.json`, dan `.github/workflows/publish-artdock.yml` sudah tersimpan dan ter-push ke branch `main`:

   ```bash
   git add app.json eas.json .github/workflows/publish-artdock.yml
   git commit -m "feat: inisialisasi rilis aplikasi untuk ArtDock"
   git push origin main
   ```

2. Buat tag versi pertama dan push ke GitHub untuk memicu workflow:

   ```bash
   git tag v1.0.0
   git push origin v1.0.0
   ```

3. Pantau progress di tab **Actions** pada repository aplikasi Anda. Setelah selesai:
   - GitHub Release `v1.0.0` berisi file APK akan terbit otomatis di repository aplikasi Anda.
   - Entri aplikasi Anda akan terdaftar otomatis di [`artdock-registry.json`](artdock-registry.json).

> **Untuk rilis berikutnya (misalnya `v1.0.1`)**: Naikkan `expo.version` dan `expo.android.versionCode` di `app.json`, commit perubahan ke `main`, lalu buat dan push tag baru (`git tag v1.0.1 && git push origin v1.0.1`).
