# WebGIS Kabupaten Lima Puluh Kota

Proyek WebGIS sederhana untuk menampilkan:
- Batas **Kabupaten Lima Puluh Kota** (polygon)
- Batas **kecamatan** dalam kabupaten tersebut
- Beberapa pilihan basemap:
  - Jalan (OpenStreetMap)
  - Citra Satelit (Esri World Imagery)
  - Topografi (OpenTopoMap)

Dibuat menggunakan:
- **LeafletJS** (pustaka pemetaan open source)
- Data batas administrasi dalam format **GeoJSON**

## Cara Menjalankan Secara Lokal

1. Simpan file:
   - `index.html`
   - `kecamatan.geojson`
   - `kabupaten.geojson`
   dalam satu folder.

2. Buka folder tersebut di VS Code.

3. Gunakan **Live Server**:
   - Klik kanan `index.html` → *Open with Live Server*

## Publikasi

Repo ini dikonfigurasi agar bisa dipublikasikan melalui **GitHub Pages**:
- Settings → Pages → Source: `Deploy from a branch`
- Branch: `main` → `/ (root)`
- Setelah aktif, aplikasi bisa diakses melalui:

`https://USERNAME.github.io/webgis-50kota/`
# Projek-Based-Learning
