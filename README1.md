-- Buat database jika belum ada
CREATE DATABASE IF NOT EXISTS e_health_lingkungan;

-- Wajib jalankan ini agar sistem tahu ke database mana tabel akan dibuat
USE e_health_lingkungan;

-- -------------------------------------------------------------------------
-- 1. TABEL PENGGUNA (users)
-- -------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(100) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    nama_lengkap VARCHAR(100) NOT NULL,
    role ENUM('pasien', 'nakes', 'admin_rt', 'admin_rw') NOT NULL DEFAULT 'pasien',
    no_rt VARCHAR(3) NOT NULL,
    no_rw VARCHAR(3) NOT NULL,
    kelurahan VARCHAR(50) NOT NULL,
    kecamatan VARCHAR(50) NOT NULL,
    no_telepon VARCHAR(15),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- -------------------------------------------------------------------------
-- 2. TABEL LAPORAN PENYAKIT (laporan_penyakit)
-- -------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS laporan_penyakit (
    id INT AUTO_INCREMENT PRIMARY KEY,
    pasien_id INT NOT NULL,
    keluhan_pasien TEXT NOT NULL,
    status_konfirmasi ENUM('menunggu', 'terkonfirmasi', 'ditolak') NOT NULL DEFAULT 'menunggu',
    pemeriksa_id INT NULL,
    diagnosis_final VARCHAR(150) NULL,
    penyebab_lingkungan VARCHAR(150) NULL,
    catatan_medis TEXT NULL,
    hasil_analisis_llm JSON NULL,
    lapor_rt VARCHAR(3) NOT NULL,
    lapor_rw VARCHAR(3) NOT NULL,
    tanggal_lapor DATE NOT NULL,
    tanggal_konfirmasi DATE NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (pasien_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (pemeriksa_id) REFERENCES users(id) ON DELETE SET NULL,
    INDEX idx_wilayah_penyakit (lapor_rw, lapor_rt, status_konfirmasi),
    INDEX idx_rekap_diagnosis (diagnosis_final, penyebab_lingkungan)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- -------------------------------------------------------------------------
-- 3. TABEL TINDAKAN LINGKUNGAN (tindakan_lingkungan)
-- -------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS tindakan_lingkungan (
    id INT AUTO_INCREMENT PRIMARY KEY,
    pembuat_id INT NOT NULL,
    target_rt VARCHAR(3) NOT NULL,
    target_rw VARCHAR(3) NOT NULL,
    jenis_tindakan ENUM('Kerja Bakti', 'Fogging', 'Penyuluhan Sanitasi', 'Pembagian Abate', 'Lainnya') NOT NULL,
    deskripsi_kegiatan TEXT NOT NULL,
    tanggal_rencana DATE NOT NULL,
    status_tindakan ENUM('Direncanakan', 'Berjalan', 'Selesai', 'Batal') NOT NULL DEFAULT 'Direncanakan',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (pembuat_id) REFERENCES users(id) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
