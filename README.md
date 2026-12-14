# LineageOS 19.0 GSI build

Build GSI LineageOS 19.0 (Android 12, SDK 31) di GitHub Actions memakai
[AndyYan's unified GSI builder](https://github.com/AndyCGYan/lineage_build_unified).

## Cara pakai

1. Buka tab **Actions** → **Build LineageOS 19.0 GSI** → **Run workflow**
2. Pilih target:
   - `64B`  = arm64 A/B, vanilla
   - `64BG` = arm64 A/B, with GApps
   - `A64B` = arm32 binder64 A/B, vanilla
   - `A64BG`= arm32 binder64 A/B, with GApps
3. Setelah selesai, download artifact `lineage-19.0-gsi-<target>` (file `.img.xz`)
4. Decompress: `xz -d lineage-*.img.xz`

## Catatan

- Runner gratis punya disk terbatas; kalau build gagal karena `No space left on device`,
  coba self-hosted runner atau kurangi cakupan sync.
- Butuh sekitar 2–4 jam untuk satu target.
- Source: LineageOS `lineage-19.0`, patches & builder dari AndyCGYan.
