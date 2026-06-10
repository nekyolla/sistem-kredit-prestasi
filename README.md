# Sistem Kredit Prestasi Mahasiswa (SKP)

REST API backend untuk sistem pelaporan dan verifikasi prestasi mahasiswa berbasis **Go + Fiber**, dengan dual database **PostgreSQL** (RBAC & relasional) dan **MongoDB** (data prestasi dinamis).

> Tugas UAS — Pemrograman Backend Lanjut (Praktikum)  
> DIV Teknik Informatika, Universitas Airlangga  
> **Abdillah Muharrarul — 434231053**

---

## Tech Stack

| Komponen | Teknologi |
|---|---|
| Language | Go 1.25 |
| Framework | Fiber v2 |
| Database relasional | PostgreSQL |
| Database dokumen | MongoDB |
| Auth | JWT (golang-jwt/jwt v5) |
| Dokumentasi API | Swagger (swaggo) |
| Validasi | go-playground/validator v10 |

---

## Fitur Utama

- **Autentikasi JWT** — login, refresh token, logout, profile
- **RBAC (Role-Based Access Control)** — 3 role: Admin, Mahasiswa, Dosen Wali
- **CRUD Prestasi** — data dinamis per tipe (kompetisi, publikasi, organisasi, sertifikasi, dll.)
- **Workflow verifikasi** — draft → submitted → verified / rejected
- **Manajemen pengguna** — Admin dapat CRUD user dan assign role/dosen wali
- **Statistik & laporan** — total prestasi per tipe, per periode, top mahasiswa
- **Swagger UI** — dokumentasi API interaktif

## Instalasi & Menjalankan

### Prasyarat

- Go 1.21+
- PostgreSQL
- MongoDB

### Langkah

**1. Clone repo**
```bash
git clone https://github.com/xdante68/skor-kredit-prestasi.git
cd skor-kredit-prestasi
```

**2. Salin dan isi env**
**3. Jalankan migrasi database**
**4. Install dependencies & run**
```bash
go mod tidy
go run main.go
```
Server berjalan di `http://localhost:3000`
---

## API Endpoints
Base URL: `/api/v1`  
Swagger UI: `http://localhost:3000/swagger/index.html`

### Authentication
| Method | Endpoint | Deskripsi |
|---|---|---|
| POST | `/auth/login` | Login & dapat JWT token |
| POST | `/auth/refresh` | Refresh token |
| POST | `/auth/logout` | Logout |
| GET | `/auth/profile` | Lihat profil sendiri |

### Users (Admin only)
| Method | Endpoint | Deskripsi |
|---|---|---|
| GET | `/users` | List semua user |
| POST | `/users` | Buat user baru |
| PUT | `/users/:id` | Update user |
| DELETE | `/users/:id` | Hapus user |
| PUT | `/users/:id/role` | Ganti role user |

### Achievements
| Method | Endpoint | Deskripsi |
|---|---|---|
| GET | `/achievements` | List prestasi (filter by role) |
| POST | `/achievements` | Buat prestasi baru (Mahasiswa) |
| PUT | `/achievements/:id` | Edit prestasi draft |
| DELETE | `/achievements/:id` | Hapus prestasi draft |
| POST | `/achievements/:id/submit` | Submit untuk verifikasi |
| POST | `/achievements/:id/verify` | Verifikasi (Dosen Wali) |
| POST | `/achievements/:id/reject` | Tolak dengan catatan (Dosen Wali) |
| GET | `/achievements/:id/history` | Riwayat status |
| POST | `/achievements/:id/attachments` | Upload lampiran |

### Students & Lecturers
| Method | Endpoint | Deskripsi |
|---|---|---|
| GET | `/students` | List mahasiswa |
| GET | `/students/:id/achievements` | Prestasi milik mahasiswa |
| PUT | `/students/:id/advisor` | Assign dosen wali |
| GET | `/lecturers/:id/advisees` | Daftar mahasiswa bimbingan |

### Reports & Analytics
| Method | Endpoint | Deskripsi |
|---|---|---|
| GET | `/reports/statistics` | Statistik keseluruhan |
| GET | `/reports/student/:id` | Laporan per mahasiswa |

---

## Contoh Request

**Login**
```json
POST /api/v1/auth/login
{
  "username": "mahasiswa123",
  "password": "SecurePass123!"
}
```

**Buat Prestasi**
```json
POST /api/v1/achievements
Authorization: Bearer <token>

{
  "achievementType": "competition",
  "title": "Juara 1 Hackathon Nasional 2025",
  "details": {
    "competitionName": "Indonesia Tech Innovation Challenge",
    "competitionLevel": "national",
    "rank": 1,
    "medalType": "gold",
    "eventDate": "2025-10-15",
    "location": "Jakarta"
  },
  "tags": ["teknologi", "hackathon"]
}
```

---

## Error Codes

| Code | Deskripsi |
|---|---|
| 400 | Bad Request — input tidak valid |
| 401 | Unauthorized — token tidak ada/invalid |
| 403 | Forbidden — tidak punya permission |
| 404 | Not Found — resource tidak ditemukan |
| 409 | Conflict — data duplikat |
| 422 | Unprocessable Entity — validasi gagal |
| 500 | Internal Server Error |

---
