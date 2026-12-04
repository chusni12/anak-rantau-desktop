# Anak Rantau Simulator 2.5D — Desktop (.exe & AppImage)

index.html, world.js, dan apps.js sudah digabung menjadi satu file: `app/index.html`.
Dibungkus dengan Electron.

## Build di komputermu (perlu Node.js 18+ dan internet)

```bash
npm install

# Windows (jalankan di Windows) -> dist/AnakRantauSimulator-1.0.0-win-x64.exe
npm run build:win

# Linux (jalankan di Linux) -> dist/AnakRantauSimulator-1.0.0-linux-x86_64.AppImage
npm run build:linux
```

Coba dulu tanpa build: `npm start`

## Build otomatis lewat GitHub Actions

Upload folder ini ke repo GitHub, lalu buka tab Actions -> "Build EXE & AppImage"
-> Run workflow. Hasil .exe dan .AppImage bisa diunduh dari bagian Artifacts.

## Catatan

- Font Figtree/JetBrains Mono dimuat dari Google Fonts; tanpa internet game tetap
  jalan memakai font bawaan sistem.
- Save game memakai IndexedDB/localStorage milik Electron (tersimpan per user).
- Tekan F11 untuk fullscreen.
- AppImage: `chmod +x *.AppImage` lalu jalankan.
