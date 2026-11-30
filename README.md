## Struktur
- `app/`, `src/` : aplikasi React Native (Expo Router + Redux Toolkit)
- `backend/` : REST API Express.js + MySQL (lihat backend/README.md)# diary-app8 — Modul Praktikum 08: React Redux Toolkit pada React Native

Diary App dengan global state management (Redux Toolkit + React-Redux + Expo Router).
Belum menggunakan backend/REST API/MySQL.

## Menjalankan
```bash
npm install
npx expo install --fix   # menyelaraskan versi paket dengan SDK Expo Anda
npx expo start
```
Tekan `a` (Android), `i` (iOS), atau scan QR dengan Expo Go.

## Alternatif: dari template resmi
```bash
npx create-expo-app@latest diary-app8 --template tabs
cd diary-app8
npm install @reduxjs/toolkit react-redux
```
Lalu salin folder `app/` dan `src/` dari zip ini (timpa file yang ada).
Hapus file template yang tidak dipakai (mis. `app/(tabs)/explore.tsx`, `app/+not-found.tsx` bila menimbulkan error).

## Struktur
- `src/app/store.ts` – configureStore, RootState, AppDispatch
- `src/app/hooks.ts` – useAppDispatch, useAppSelector
- `src/features/diary/diarySlice.ts` – addDiary, toggleFavorite, deleteDiary, setFilter
- `app/_layout.tsx` – `<Provider store={store}>`
- `app/(tabs)/` – Home, Tambah, Favorite
- `app/detail/[id].tsx` – Detail + Delete

## Catatan konsep (isi untuk tugas README)
- **Local state**: isi TextInput form (`useState`).
- **Global Redux state**: daftar diary & status favorit (memory, hilang saat reload).
- **Persistent database**: penyimpanan permanen (dibahas di pertemuan berikutnya).
