# Backend Diary API (Express.js + MySQL)

1. Jalankan `schema.sql` di MySQL (Workbench / phpMyAdmin).
2. Salin `.env.example` menjadi `.env`, sesuaikan DB_USER / DB_PASSWORD.
3. `npm install`
4. `npm run dev` -> "API berjalan di port 3000"
5. Tes: http://localhost:3000/api/diaries

| CRUD | Method | URL |
|------|--------|-----|
| Read semua | GET | /api/diaries |
| Read satu | GET | /api/diaries/:id |
| Create | POST | /api/diaries |
| Update | PUT | /api/diaries/:id |
| Delete | DELETE | /api/diaries/:id |
