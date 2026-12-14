# Gatekeeper CI

Pemeriksaan keamanan dan kualitas kode siap pakai untuk pipeline CI. Tidak bergantung bahasa
pemrograman, dengan contoh setup untuk **GitLab**, **GitHub Actions**, dan **Bitbucket Pipelines**.

Penulis: 𝒲𝒾𝒿𝒶𝓎𝒶𝒹𝒾 𝒮𝒶𝓅𝓊𝓉𝓇𝒶 · Lisensi: MIT · Dokumentasi lengkap (English): [README.md](README.md)

## Isi

| Pemeriksaan | Tool | Yang dicari | Default |
|---|---|---|---|
| Secret scan | Gitleaks | Password, token, API key di riwayat git | **block** |
| Dependency scan | Trivy | CVE HIGH/CRITICAL yang sudah ada perbaikannya, laporan lisensi, SBOM | warn |
| SAST | Semgrep | SQL injection, `eval`, `shell=True`, dan sejenisnya | warn |
| IaC scan | Trivy config | Salah konfigurasi Dockerfile/Kubernetes/Compose/Terraform/Helm | warn |
| Repo hygiene (GitLab) | shell | `.env`, file biner/besar, folder IDE/build, sisa konflik merge | warn |
| Code quality (GitLab) | Lizard + jscpd | Fungsi kompleks/panjang, kode copy-paste | report |

`block` menggagalkan pipeline saat ada temuan, `warn` hanya menampilkan peringatan, `report`
tidak pernah gagal.

## Pasang

Ganti `PutraAdiJaya` dengan akun pemilik repo ini dan kunci ke tag rilis (`v1.0.0`), jangan `main`.

**GitLab**: tambahkan ke `.gitlab-ci.yml` project:

```yaml
include:
  - remote: 'https://raw.githubusercontent.com/PutraAdiJaya/gatekeeper-ci/v1.0.0/gitlab/security.gitlab-ci.yml'

variables:
  GATEKEEPER_MR_PIPELINES: "true"   # hanya kalau project memakai pipeline MR
```

Pengaturan lewat variabel `GATEKEEPER_*` (daftar lengkap ada di kepala file template).
Contoh: [examples/gitlab/.gitlab-ci.yml](examples/gitlab/.gitlab-ci.yml).

**GitHub Actions**: salin [examples/github/.github/workflows/gatekeeper.yml](examples/github/.github/workflows/gatekeeper.yml)
ke `.github/workflows/gatekeeper.yml`. Ubah mode lewat Settings > Secrets and variables > Actions >
Variables. Jadikan job sebagai required status check di branch protection bila ingin wajib lolos.

**Bitbucket**: salin [examples/bitbucket/bitbucket-pipelines.yml](examples/bitbucket/bitbucket-pipelines.yml)
ke root repo. Mode diatur lewat Repository variables. Buat jadwal mingguan untuk pipeline
`custom: full-scan` di Repository settings > Pipelines > Schedules.

## Catatan

- Secret dan SAST pada PR/push hanya memeriksa perubahan baru; scan terjadwal/manual memeriksa
  seluruh repo dan riwayat. Disarankan jadwal mingguan.
- Kalau secret asli ditemukan, menghapusnya dari kode tidak cukup: cabut atau ganti (rotate) di
  layanan asalnya.
- Pengecualian temuan palsu: `.gitleaksignore`, `.trivyignore`, `.semgrepignore` / `# nosemgrep`,
  `.gatekeeper-hygiene-ignore`, `.gatekeeper-quality-ignore`.
