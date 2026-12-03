<!DOCTYPE html>
<html lang="id">
<head>
    <!-- Pengaturan karakter dan tampilan responsif untuk ponsel maupun laptop -->
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Seru Biologi Kelas X - Peranan Virus</title>

    <!-- Gaya CSS Mandiri Bertema Laboratorium Sains Modern -->
    <style>
        /* Variabel warna tema sains biologi yang segar, cerah, dan nyaman di mata */
        :root {
            --warna-utama: #0d9488;          /* Hijau Teal Laboratorium */
            --warna-utama-gelap: #0f766e;    /* Teal Gelap untuk interaksi hover */
            --warna-utama-muda: #ccfbf1;     /* Teal lembut untuk sorotan */
            --warna-aksen: #2563eb;          /* Biru Sains Cerah */
            --warna-aksen-muda: #dbeafe;     /* Biru lembut */
            --warna-kombo: #f59e0b;          /* Emas/Oranye api kombo */
            --warna-kombo-latar: #fef3c7;    /* Latar kuning hangat */
            --warna-latar: #f0f9ff;          /* Latar langit/lab sangat terang */
            --warna-kartu: #ffffff;          /* Putih bersih */
            --warna-teks-utama: #0f172a;     /* Biru gelap tajam untuk keterbacaan */
            --warna-teks-sekunder: #475569;  /* Abu-abu kebiruan */
            --warna-batas: #cbd5e1;          /* Garis batas lembut */
            --warna-benar: #16a34a;          /* Hijau sukses */
            --warna-benar-latar: #dcfce7;    /* Latar hijau lembut */
            --warna-salah: #dc2626;          /* Merah peringatan */
            --warna-salah-latar: #fee2e2;    /* Latar merah lembut */
            --radius-sudut: 18px;
            --bayangan-kartu: 0 14px 30px -6px rgba(15, 23, 42, 0.08), 0 4px 12px -4px rgba(13, 148, 136, 0.08);
        }

        /* Reset dasar */
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            background: radial-gradient(circle at top right, #e0f2fe 0%, #f0fdfa 45%, #f8fafc 100%);
            color: var(--warna-teks-utama);
            line-height: 1.6;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 16px;
            overflow-x: hidden;
        }

        /* Kanvas konfeti layar penuh (hanya aktif saat selebrasi skor >= 70) */
        #kanvas-konfeti {
            position: fixed;
            inset: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 100;
        }

        /* Tombol kendali audio (Mute/Unmute) mengambang di pojok kanan atas */
        .tombol-audio-mengambang {
            position: fixed;
            top: 14px;
            right: 14px;
            z-index: 60;
            display: inline-flex;
            align-items: center;
            gap: 6px;
            background-color: rgba(255, 255, 255, 0.92);
            backdrop-filter: blur(6px);
            border: 1.5px solid var(--warna-batas);
            color: var(--warna-teks-utama);
            padding: 8px 14px;
            border-radius: 999px;
            font-size: 0.85rem;
            font-weight: 700;
            cursor: pointer;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
            transition: all 0.2s ease;
        }

        .tombol-audio-mengambang:hover {
            border-color: var(--warna-utama);
            transform: translateY(-1px);
        }

        .tombol-audio-mengambang.bisu {
            background-color: #f1f5f9;
            color: var(--warna-teks-sekunder);
        }

        /* Kontainer utama aplikasi */
        .kontainer-utama {
            width: 100%;
            max-width: 840px;
            margin: 36px auto auto auto;
        }

        /* Kartu utama */
        .kartu {
            background-color: var(--warna-kartu);
            border-radius: var(--radius-sudut);
            box-shadow: var(--bayangan-kartu);
            padding: 30px;
            border: 1px solid rgba(203, 213, 225, 0.7);
            animation: munculHalus 0.35s ease-out;
        }

        @keyframes munculHalus {
            from {
                opacity: 0;
                transform: translateY(10px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* Kelas utilitas penyembunyi */
        .tersembunyi {
            display: none !important;
        }

        /* =========================================
           1. GAYA HALAMAN AWAL (START SCREEN)
           ========================================= */
        .header-awal {
            text-align: center;
            margin-bottom: 24px;
        }

        /* Ilustrasi SVG virus berputar lembut */
        .wadah-ikon-virus {
            width: 76px;
            height: 76px;
            margin: 0 auto 14px auto;
            background: linear-gradient(135deg, #ccfbf1, #dbeafe);
            border-radius: 22px;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 8px 18px rgba(13, 148, 136, 0.16);
        }

        .ikon-virus-svg {
            width: 48px;
            height: 48px;
            animation: melayang 3.2s ease-in-out infinite;
        }

        @keyframes melayang {
            0%, 100% { transform: translateY(0) rotate(0deg); }
            50% { transform: translateY(-4px) rotate(8deg); }
        }

        .lencana-mapel {
            display: inline-block;
            background-color: var(--warna-utama-muda);
            color: var(--warna-utama-gelap);
            font-weight: 800;
            font-size: 0.8rem;
            padding: 5px 14px;
            border-radius: 999px;
            margin-bottom: 10px;
            letter-spacing: 0.6px;
            text-transform: uppercase;
        }

        .judul-kuis {
            font-size: 1.85rem;
            font-weight: 800;
            color: var(--warna-teks-utama);
            margin-bottom: 10px;
            line-height: 1.25;
        }

        .deskripsi-kuis {
            color: var(--warna-teks-sekunder);
            font-size: 1rem;
            max-width: 640px;
            margin: 0 auto;
        }

        /* Pilihan jumlah soal interaktif (5, 10, 12 soal) */
        .label-bagian {
            display: block;
            font-weight: 700;
            font-size: 0.95rem;
            margin-bottom: 10px;
            color: var(--warna-teks-utama);
        }

        .pilihan-jumlah-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 12px;
            margin-bottom: 22px;
        }

        .kartu-mode {
            border: 2px solid var(--warna-batas);
            border-radius: 14px;
            padding: 14px 10px;
            text-align: center;
            background-color: #f8fafc;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .kartu-mode:hover {
            border-color: var(--warna-utama);
            background-color: #f0fdfa;
        }

        .kartu-mode.aktif {
            border-color: var(--warna-utama);
            background-color: #f0fdfa;
            box-shadow: 0 4px 12px rgba(13, 148, 136, 0.16);
            transform: translateY(-2px);
        }

        .kartu-mode .angka-mode {
            display: block;
            font-size: 1.3rem;
            font-weight: 800;
            color: var(--warna-utama);
        }

        .kartu-mode .waktu-mode {
            display: block;
            font-size: 0.82rem;
            font-weight: 600;
            color: var(--warna-teks-sekunder);
            margin-top: 2px;
        }

        /* Form input nama siswa */
        .grup-input {
            margin-bottom: 24px;
        }

        .input-teks {
            width: 100%;
            padding: 13px 16px;
            border: 2px solid var(--warna-batas);
            border-radius: 12px;
            font-size: 1rem;
            transition: all 0.2s;
            outline: none;
            background-color: #ffffff;
        }

        .input-teks:focus {
            border-color: var(--warna-utama);
            box-shadow: 0 0 0 3px rgba(13, 148, 136, 0.15);
        }

        /* Tombol standar */
        .tombol {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            padding: 14px 24px;
            font-size: 1rem;
            font-weight: 700;
            border-radius: 12px;
            border: none;
            cursor: pointer;
            transition: all 0.2s ease;
            user-select: none;
        }

        .tombol-utama {
            background: linear-gradient(135deg, var(--warna-utama), var(--warna-aksen));
            color: #ffffff;
            width: 100%;
            font-size: 1.08rem;
            box-shadow: 0 6px 16px rgba(13, 148, 136, 0.28);
        }

        .tombol-utama:hover {
            filter: brightness(1.06);
            transform: translateY(-2px);
        }

        .tombol-utama:active {
            transform: translateY(0);
        }

        /* =========================================
           2. GAYA HALAMAN KUIS (QUIZ SCREEN)
           ========================================= */
        .header-kuis {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 10px;
            margin-bottom: 14px;
        }

        .info-kiri-kuis {
            display: flex;
            align-items: center;
            gap: 10px;
            flex-wrap: wrap;
        }

        .info-nomor {
            font-weight: 800;
            font-size: 1.05rem;
            color: var(--warna-utama-gelap);
        }

        /* Indikator Combo Streak (Api Beruntun) */
        .lencana-kombo {
            display: inline-flex;
            align-items: center;
            gap: 5px;
            background-color: var(--warna-kombo-latar);
            color: #b45309;
            border: 1.5px solid #fcd34d;
            padding: 4px 12px;
            border-radius: 999px;
            font-size: 0.85rem;
            font-weight: 800;
            transition: transform 0.25s cubic-bezier(0.34, 1.56, 0.64, 1);
        }

        .lencana-kombo.loncat {
            transform: scale(1.16);
        }

        /* Kotak Timer Hitung Mundur */
        .kotak-timer {
            display: inline-flex;
            align-items: center;
            gap: 7px;
            background-color: #f0fdfa;
            color: var(--warna-utama-gelap);
            border: 1.5px solid #5eead4;
            padding: 7px 14px;
            border-radius: 999px;
            font-weight: 800;
            font-variant-numeric: tabular-nums;
            font-size: 1rem;
            transition: all 0.3s ease;
        }

        .kotak-timer.peringatan {
            background-color: #fef3c7;
            color: #b45309;
            border-color: #fbbf24;
        }

        .kotak-timer.kritis {
            background-color: var(--warna-salah-latar);
            color: var(--warna-salah);
            border-color: #f87171;
            animation: denyutKritis 0.8s infinite;
        }

        @keyframes denyutKritis {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.06); }
        }

        /* Bilah progres waktu menyusut secara visual */
        .wadah-bar-waktu {
            width: 100%;
            height: 7px;
            background-color: #e2e8f0;
            border-radius: 999px;
            overflow: hidden;
            margin-bottom: 18px;
        }

        .isi-bar-waktu {
            height: 100%;
            width: 100%;
            background: linear-gradient(90deg, var(--warna-utama), var(--warna-aksen));
            transition: width 1s linear, background-color 0.3s ease;
        }

        .isi-bar-waktu.peringatan {
            background: #f59e0b;
        }

        .isi-bar-waktu.kritis {
            background: #dc2626;
        }

        /* Peta nomor soal */
        .peta-soal {
            display: flex;
            flex-wrap: wrap;
            gap: 7px;
            margin-bottom: 22px;
        }

        .tombol-nomor {
            width: 36px;
            height: 36px;
            border-radius: 9px;
            border: 1.5px solid var(--warna-batas);
            background-color: #ffffff;
            color: var(--warna-teks-sekunder);
            font-weight: 700;
            font-size: 0.88rem;
            cursor: pointer;
            transition: all 0.18s;
        }

        .tombol-nomor:hover {
            border-color: var(--warna-utama);
            color: var(--warna-utama);
        }

        .tombol-nomor.aktif {
            border-color: var(--warna-utama);
            background-color: var(--warna-utama);
            color: #ffffff;
            box-shadow: 0 3px 8px rgba(13, 148, 136, 0.3);
        }

        .tombol-nomor.terjawab:not(.aktif) {
            background-color: var(--warna-utama-muda);
            border-color: #5eead4;
            color: var(--warna-utama-gelap);
        }

        /* Area teks soal dengan animasi geser halus saat ganti soal */
        .kontainer-pertanyaan-animasi {
            animation: geserMasuk 0.25s ease-out;
        }

        @keyframes geserMasuk {
            from {
                opacity: 0;
                transform: translateX(8px);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        }

        .kategori-soal {
            display: inline-block;
            font-size: 0.8rem;
            font-weight: 700;
            color: var(--warna-aksen);
            background-color: var(--warna-aksen-muda);
            padding: 4px 12px;
            border-radius: 8px;
            margin-bottom: 10px;
        }

        .teks-pertanyaan {
            font-size: 1.15rem;
            font-weight: 700;
            color: var(--warna-teks-utama);
            margin-bottom: 20px;
            line-height: 1.55;
        }

        /* Daftar pilihan jawaban A - E */
        .daftar-pilihan {
            display: flex;
            flex-direction: column;
            gap: 11px;
            margin-bottom: 26px;
        }

        .item-pilihan {
            display: flex;
            align-items: flex-start;
            gap: 14px;
            padding: 14px 16px;
            border: 2px solid var(--warna-batas);
            border-radius: 13px;
            background-color: #ffffff;
            cursor: pointer;
            text-align: left;
            transition: all 0.18s ease;
            width: 100%;
        }

        .item-pilihan:hover {
            border-color: var(--warna-utama);
            background-color: #f8fafc;
            transform: translateX(3px);
        }

        .item-pilihan.dipilih {
            border-color: var(--warna-utama);
            background-color: #f0fdfa;
            box-shadow: 0 4px 12px rgba(13, 148, 136, 0.14);
        }

        .huruf-pilihan {
            flex-shrink: 0;
            width: 32px;
            height: 32px;
            border-radius: 9px;
            background-color: #f1f5f9;
            color: var(--warna-teks-utama);
            font-weight: 800;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.95rem;
            transition: all 0.18s;
        }

        .item-pilihan.dipilih .huruf-pilihan {
            background-color: var(--warna-utama);
            color: #ffffff;
        }

        .teks-pilihan {
            font-size: 1rem;
            color: var(--warna-teks-utama);
            padding-top: 3px;
            line-height: 1.45;
        }

        /* Navigasi tombol bawah */
        .navigasi-bawah {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 12px;
            padding-top: 16px;
            border-top: 1px solid var(--warna-batas);
        }

        .tombol-sekunder {
            background-color: #f1f5f9;
            color: var(--warna-teks-utama);
            border: 1.5px solid var(--warna-batas);
        }

        .tombol-sekunder:hover:not(:disabled) {
            background-color: #e2e8f0;
        }

        .tombol-sekunder:disabled {
            opacity: 0.45;
            cursor: not-allowed;
        }

        .tombol-lanjut {
            background-color: var(--warna-utama);
            color: #ffffff;
        }

        .tombol-lanjut:hover {
            background-color: var(--warna-utama-gelap);
        }

        .tombol-selesai {
            background: linear-gradient(135deg, var(--warna-aksen), #1d4ed8);
            color: #ffffff;
            box-shadow: 0 4px 12px rgba(37, 99, 235, 0.25);
        }

        .tombol-selesai:hover {
            filter: brightness(1.08);
        }

        /* Kotak dialog konfirmasi kustom */
        .overlay-modal {
            position: fixed;
            inset: 0;
            background-color: rgba(15, 23, 42, 0.6);
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 16px;
            z-index: 80;
            backdrop-filter: blur(3px);
        }

        .kotak-modal {
            background-color: #ffffff;
            border-radius: var(--radius-sudut);
            padding: 26px;
            max-width: 420px;
            width: 100%;
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.18);
            text-align: center;
            animation: munculHalus 0.2s ease-out;
        }

        .judul-modal {
            font-size: 1.25rem;
            font-weight: 800;
            margin-bottom: 10px;
            color: var(--warna-teks-utama);
        }

        .pesan-modal {
            color: var(--warna-teks-sekunder);
            margin-bottom: 22px;
            font-size: 0.98rem;
        }

        .aksi-modal {
            display: flex;
            gap: 12px;
        }

        .aksi-modal .tombol {
            flex: 1;
        }

        /* =========================================
           3. GAYA HALAMAN HASIL & SERTIFIKAT MINI
           ========================================= */
        .sertifikat-mini {
            background: linear-gradient(180deg, #f0fdfa 0%, #ffffff 100%);
            border: 2px solid #99f6e4;
            border-radius: 16px;
            padding: 24px 20px;
            text-align: center;
            margin-bottom: 26px;
            position: relative;
        }

        .label-sertifikat {
            font-size: 0.78rem;
            font-weight: 800;
            letter-spacing: 1px;
            text-transform: uppercase;
            color: var(--warna-utama);
            margin-bottom: 6px;
        }

        .nama-peserta-hasil {
            font-size: 1.35rem;
            font-weight: 800;
            color: var(--warna-teks-utama);
            margin-bottom: 16px;
        }

        .lingkaran-skor {
            width: 132px;
            height: 132px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--warna-utama), var(--warna-aksen));
            color: #ffffff;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            margin: 0 auto 14px auto;
            box-shadow: 0 10px 24px rgba(13, 148, 136, 0.28);
        }

        .nilai-skor {
            font-size: 2.65rem;
            font-weight: 800;
            line-height: 1;
        }

        .label-skor {
            font-size: 0.8rem;
            opacity: 0.92;
            margin-top: 4px;
            font-weight: 700;
            letter-spacing: 0.5px;
        }

        .predikat-hasil {
            font-size: 1.3rem;
            font-weight: 800;
            color: var(--warna-teks-utama);
            margin-bottom: 6px;
        }

        .umpan-balik-teks {
            color: var(--warna-teks-sekunder);
            max-width: 560px;
            margin: 0 auto 18px auto;
            font-size: 0.96rem;
        }

        /* Lencana Pencapaian (Gamification Badges) */
        .wadah-lencana {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 10px;
            margin-bottom: 20px;
        }

        .item-lencana {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            background-color: #ffffff;
            border: 1.5px solid #fcd34d;
            background: linear-gradient(135deg, #fffbeb, #fef3c7);
            color: #92400e;
            padding: 8px 14px;
            border-radius: 12px;
            font-size: 0.88rem;
            font-weight: 700;
            box-shadow: 0 2px 6px rgba(245, 158, 11, 0.14);
        }

        /* Statistik 4 kolom (Benar, Salah, Waktu, Kombo Tertinggi) */
        .statistik-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 10px;
            max-width: 600px;
            margin: 0 auto 22px auto;
        }

        .kotak-stat {
            padding: 12px 8px;
            border-radius: 12px;
            font-weight: 700;
        }

        .stat-benar {
            background-color: var(--warna-benar-latar);
            color: var(--warna-benar);
        }

        .stat-salah {
            background-color: var(--warna-salah-latar);
            color: var(--warna-salah);
        }

        .stat-waktu {
            background-color: var(--warna-aksen-muda);
            color: var(--warna-aksen);
        }

        .stat-kombo {
            background-color: var(--warna-kombo-latar);
            color: #b45309;
        }

        .stat-angka {
            display: block;
            font-size: 1.3rem;
            font-weight: 800;
        }

        .stat-label {
            font-size: 0.78rem;
        }

        /* Daftar Pembahasan Soal */
        .judul-pembahasan {
            font-size: 1.25rem;
            font-weight: 800;
            margin-bottom: 16px;
            color: var(--warna-teks-utama);
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .daftar-pembahasan {
            display: flex;
            flex-direction: column;
            gap: 14px;
        }

        .kartu-pembahasan {
            border: 1.5px solid var(--warna-batas);
            border-radius: 13px;
            padding: 18px;
            background-color: #ffffff;
        }

        .kartu-pembahasan.benar {
            border-left: 6px solid var(--warna-benar);
        }

        .kartu-pembahasan.salah {
            border-left: 6px solid var(--warna-salah);
        }

        .kartu-pembahasan.kosong {
            border-left: 6px solid #94a3b8;
        }

        .header-item-pembahasan {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 8px;
            margin-bottom: 8px;
            flex-wrap: wrap;
        }

        .nomor-soal-pembahasan {
            font-weight: 700;
            font-size: 0.9rem;
            color: var(--warna-teks-sekunder);
        }

        .status-jawaban {
            font-size: 0.8rem;
            font-weight: 800;
            padding: 4px 11px;
            border-radius: 999px;
        }

        .status-jawaban.benar {
            background-color: var(--warna-benar-latar);
            color: var(--warna-benar);
        }

        .status-jawaban.salah {
            background-color: var(--warna-salah-latar);
            color: var(--warna-salah);
        }

        .status-jawaban.kosong {
            background-color: #f1f5f9;
            color: var(--warna-teks-sekunder);
        }

        .soal-pembahasan-teks {
            font-weight: 700;
            margin-bottom: 10px;
            color: var(--warna-teks-utama);
        }

        .detail-jawaban {
            font-size: 0.93rem;
            margin-bottom: 12px;
            display: flex;
            flex-direction: column;
            gap: 4px;
        }

        .kotak-penjelasan {
            background-color: #f8fafc;
            border: 1px solid #e2e8f0;
            border-radius: 9px;
            padding: 12px 14px;
            font-size: 0.92rem;
            color: var(--warna-teks-sekunder);
        }

        .kotak-penjelasan strong {
            color: var(--warna-utama-gelap);
        }

        .footer-aplikasi {
            text-align: center;
            margin-top: 20px;
            font-size: 0.84rem;
            color: var(--warna-teks-sekunder);
        }

        /* Responsif layar ponsel */
        @media (max-width: 600px) {
            body {
                padding: 10px;
            }
            .kontainer-utama {
                margin-top: 44px;
            }
            .kartu {
                padding: 20px 16px;
            }
            .judul-kuis {
                font-size: 1.45rem;
            }
            .pilihan-jumlah-grid {
                gap: 8px;
            }
            .kartu-mode {
                padding: 10px 6px;
            }
            .kartu-mode .angka-mode {
                font-size: 1.1rem;
            }
            .statistik-grid {
                grid-template-columns: repeat(2, 1fr);
            }
            .navigasi-bawah .tombol {
                flex: 1;
                padding: 12px 12px;
                font-size: 0.92rem;
            }
        }
    </style>
</head>
<body>

    <!-- Kanvas untuk Animasi Konfeti Kemenangan -->
    <canvas id="kanvas-konfeti"></canvas>

    <!-- Tombol Kendali Efek Suara (Mute / Unmute) di Pojok Kanan Atas -->
    <button type="button" id="tombol-suara" class="tombol-audio-mengambang" aria-label="Atur Efek Suara">
        <span id="ikon-suara">&#128266;</span>
        <span id="label-suara">Suara Aktif</span>
    </button>

    <main class="kontainer-utama">

        <!-- =======================================================
             1. HALAMAN AWAL (START SCREEN)
             ======================================================= -->
        <section id="layar-awal" class="kartu">
            <div class="header-awal">
                <!-- Ilustrasi SVG Partikel Virus Bertema Laboratorium -->
                <div class="wadah-ikon-virus" aria-hidden="true">
                    <svg class="ikon-virus-svg" viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg">
                        <circle cx="32" cy="32" r="16" fill="#0D9488"/>
                        <circle cx="27" cy="28" r="3" fill="#99F6E4"/>
                        <circle cx="37" cy="35" r="2.5" fill="#99F6E4"/>
                        <circle cx="33" cy="24" r="2" fill="#5EEAD4"/>
                        <!-- Paku glikoprotein (spike) virus -->
                        <line x1="32" y1="8" x2="32" y2="16" stroke="#0F766E" stroke-width="3" stroke-linecap="round"/>
                        <circle cx="32" cy="7" r="3" fill="#2563EB"/>
                        <line x1="32" y1="48" x2="32" y2="56" stroke="#0F766E" stroke-width="3" stroke-linecap="round"/>
                        <circle cx="32" cy="57" r="3" fill="#2563EB"/>
                        <line x1="8" y1="32" x2="16" y2="32" stroke="#0F766E" stroke-width="3" stroke-linecap="round"/>
                        <circle cx="7" cy="32" r="3" fill="#2563EB"/>
                        <line x1="48" y1="32" x2="56" y2="32" stroke="#0F766E" stroke-width="3" stroke-linecap="round"/>
                        <circle cx="57" cy="32" r="3" fill="#2563EB"/>
                        <line x1="15" y1="15" x2="21" y2="21" stroke="#0F766E" stroke-width="3" stroke-linecap="round"/>
                        <circle cx="14" cy="14" r="3" fill="#F59E0B"/>
                        <line x1="43" y1="43" x2="49" y2="49" stroke="#0F766E" stroke-width="3" stroke-linecap="round"/>
                        <circle cx="50" cy="50" r="3" fill="#F59E0B"/>
                        <line x1="49" y1="15" x2="43" y2="21" stroke="#0F766E" stroke-width="3" stroke-linecap="round"/>
                        <circle cx="50" cy="14" r="3" fill="#F59E0B"/>
                        <line x1="15" y1="49" x2="21" y2="43" stroke="#0F766E" stroke-width="3" stroke-linecap="round"/>
                        <circle cx="14" cy="50" r="3" fill="#F59E0B"/>
                    </svg>
                </div>

                <span class="lencana-mapel">Biologi SMA Kelas X &bull; Fase E</span>
                <h1 class="judul-kuis">Tantangan Virologi: Peranan Virus</h1>
                <p class="deskripsi-kuis">
                    Uji ketajaman analisismu mengenai peranan virus yang menguntungkan maupun merugikan bagi manusia, hewan, dan tumbuhan!
                </p>
            </div>

            <!-- Pilihan Jumlah Soal -->
            <div>
                <span class="label-bagian">1. Pilih Tantangan Jumlah Soal:</span>
                <div class="pilihan-jumlah-grid" id="grup-mode-soal">
                    <button type="button" class="kartu-mode" data-jumlah="5" data-waktu="300">
                        <span class="angka-mode">5 Soal</span>
                        <span class="waktu-mode">Kilat &bull; 5 Menit</span>
                    </button>
                    <button type="button" class="kartu-mode aktif" data-jumlah="10" data-waktu="600">
                        <span class="angka-mode">10 Soal</span>
                        <span class="waktu-mode">Standar &bull; 10 Menit</span>
                    </button>
                    <button type="button" class="kartu-mode" data-jumlah="12" data-waktu="720">
                        <span class="angka-mode">12 Soal</span>
                        <span class="waktu-mode">Lengkap &bull; 12 Menit</span>
                    </button>
                </div>
            </div>

            <!-- Input Nama Siswa -->
            <div class="grup-input">
                <label class="label-bagian" for="input-nama-siswa">2. Nama Peneliti Muda / Siswa (Untuk Sertifikat Hasil):</label>
                <input
                    type="text"
                    id="input-nama-siswa"
                    class="input-teks"
                    placeholder="Ketik namamu di sini, misal: Nadia Putri - X.2"
                    maxlength="50"
                >
            </div>

            <!-- Tombol Mulai -->
            <button type="button" id="tombol-mulai" class="tombol tombol-utama">
                &#128300; Mulai Tantangan Sekarang
            </button>
        </section>

        <!-- =======================================================
             2. HALAMAN KUIS (QUIZ SCREEN)
             ======================================================= -->
        <section id="layar-kuis" class="kartu tersembunyi">
            <!-- Header Kuis: Nomor Soal, Combo Streak, dan Timer -->
            <div class="header-kuis">
                <div class="info-kiri-kuis">
                    <span class="info-nomor" id="teks-nomor-soal">Soal 1 dari 10</span>
                    <span class="lencana-kombo tersembunyi" id="lencana-kombo" title="Jawaban benar beruntun!">
                        &#128293; <span id="teks-kombo">2x Kombo!</span>
                    </span>
                </div>

                <div class="kotak-timer" id="wadah-timer" title="Sisa Waktu Pengerjaan">
                    <span>&#9201;</span>
                    <span id="teks-timer">10:00</span>
                </div>
            </div>

            <!-- Bilah Progres Waktu yang Menyusut Visual -->
            <div class="wadah-bar-waktu" title="Indikator Sisa Waktu">
                <div class="isi-bar-waktu" id="bar-waktu"></div>
            </div>

            <!-- Peta Lompat Nomor Soal -->
            <div class="peta-soal" id="wadah-peta-soal" aria-label="Navigasi Nomor Soal"></div>

            <!-- Area Pertanyaan dan Pilihan Jawaban -->
            <div id="area-konten-soal" class="kontainer-pertanyaan-animasi">
                <span class="kategori-soal" id="teks-kategori-soal">Kategori</span>
                <h2 class="teks-pertanyaan" id="teks-pertanyaan">Memuat pertanyaan...</h2>

                <!-- Daftar Pilihan Jawaban A - E -->
                <div class="daftar-pilihan" id="wadah-pilihan"></div>
            </div>

            <!-- Navigasi Bawah -->
            <div class="navigasi-bawah">
                <button type="button" id="tombol-sebelumnya" class="tombol tombol-sekunder">
                    &larr; Sebelumnya
                </button>
                <button type="button" id="tombol-berikutnya" class="tombol tombol-lanjut">
                    Berikutnya &rarr;
                </button>
                <button type="button" id="tombol-selesai" class="tombol tombol-selesai tersembunyi">
                    &#127942; Selesai &amp; Lihat Hasil
                </button>
            </div>
        </section>

        <!-- =======================================================
             3. HALAMAN HASIL & PEMBAHASAN (RESULT SCREEN)
             ======================================================= -->
        <section id="layar-hasil" class="kartu tersembunyi">
            <!-- Kartu Sertifikat Mini & Skor -->
            <div class="sertifikat-mini">
                <div class="label-sertifikat" id="label-status-selesai">Sertifikat Pencapaian Kuis Biologi</div>
                <h2 class="nama-peserta-hasil" id="teks-nama-peserta">Siswa Hebat SMA Kelas X</h2>

                <div class="lingkaran-skor">
                    <span class="nilai-skor" id="teks-skor-akhir">0</span>
                    <span class="label-skor">SKOR AKHIR</span>
                </div>

                <h3 class="predikat-hasil" id="teks-predikat">Luar Biasa!</h3>
                <p class="umpan-balik-teks" id="teks-umpan-balik">
                    Selamat! Kamu telah menyelesaikan kuis dengan sangat baik.
                </p>

                <!-- Lencana Gamifikasi (Badges) -->
                <div class="wadah-lencana" id="wadah-lencana"></div>

                <!-- Statistik Ringkas 4 Kotak -->
                <div class="statistik-grid">
                    <div class="kotak-stat stat-benar">
                        <span class="stat-angka" id="stat-jumlah-benar">0</span>
                        <span class="stat-label">Benar</span>
                    </div>
                    <div class="kotak-stat stat-salah">
                        <span class="stat-angka" id="stat-jumlah-salah">0</span>
                        <span class="stat-label">Salah / Kosong</span>
                    </div>
                    <div class="kotak-stat stat-waktu">
                        <span class="stat-angka" id="stat-waktu-pengerjaan">00:00</span>
                        <span class="stat-label">Durasi Kerja</span>
                    </div>
                    <div class="kotak-stat stat-kombo">
                        <span class="stat-angka" id="stat-kombo-tertinggi">0x</span>
                        <span class="stat-label">Kombo Terbaik</span>
                    </div>
                </div>

                <!-- Tombol Main Lagi -->
                <button type="button" id="tombol-ulangi" class="tombol tombol-utama" style="max-width: 340px;">
                    &#8635; Main Lagi (Soal &amp; Opsi Diacak Baru)
                </button>
            </div>

            <!-- Daftar Review & Pembahasan Setiap Soal -->
            <div>
                <h3 class="judul-pembahasan">&#128214; Pembahasan Lengkap Setiap Soal</h3>
                <div class="daftar-pembahasan" id="wadah-pembahasan"></div>
            </div>
        </section>

        <footer class="footer-aplikasi">
            Media Pembelajaran Interaktif Biologi SMA Kelas X &bull; Materi Peranan Virus dalam Kehidupan
        </footer>
    </main>

    <!-- Modal Konfirmasi Kustom (Menggantikan confirm() Bawaan Browser) -->
    <div id="modal-konfirmasi" class="overlay-modal tersembunyi" role="dialog" aria-modal="true">
        <div class="kotak-modal">
            <h3 class="judul-modal">Kumpulkan Jawaban Sekarang?</h3>
            <p class="pesan-modal" id="teks-pesan-modal">
                Apakah kamu yakin ingin mengakhiri kuis dan melihat hasil nilaimu?
            </p>
            <div class="aksi-modal">
                <button type="button" id="tombol-batal-selesai" class="tombol tombol-sekunder">
                    Periksa Lagi
                </button>
                <button type="button" id="tombol-konfirmasi-selesai" class="tombol tombol-selesai">
                    Ya, Selesai
                </button>
            </div>
        </div>
    </div>

    <!-- =======================================================
         LOGIKA JAVASCRIPT MANDIRI (WEB AUDIO API + KUIS + KONFETI)
         ======================================================= -->
    <script>
        /**
         * =========================================================================
         * 1. GENERATOR EFEK SUARA SINTETIS MANDIRI (WEB AUDIO API)
         * Menghasilkan efek suara langsung dari browser tanpa file MP3/WAV eksternal.
         * =========================================================================
         */
        class MesinSuaraKuis {
            constructor() {
                this.konteksAudio = null;
                this.suaraAktif = true;
            }

            // Menginisialisasi AudioContext saat interaksi pertama pengguna (aturan browser)
            siapkanKonteks() {
                if (!this.konteksAudio) {
                    const AudioCtx = window.AudioContext || window.webkitAudioContext;
                    if (AudioCtx) {
                        this.konteksAudio = new AudioCtx();
                    }
                }
                if (this.konteksAudio && this.konteksAudio.state === "suspended") {
                    this.konteksAudio.resume();
                }
            }

            // Mengubah status aktif/bisu (mute/unmute)
            ubahStatusSuara() {
                this.suaraAktif = !this.suaraAktif;
                if (this.suaraAktif) {
                    this.siapkanKonteks();
                    this.bunyiKlik();
                }
                return this.suaraAktif;
            }

            // Fungsi dasar pembangkit nada tunggal
            mainkanNada(frekuensi, tipeGelombang, durasiDetik, volume = 0.15, tundaDetik = 0) {
                if (!this.suaraAktif) return;
                this.siapkanKonteks();
                if (!this.konteksAudio) return;

                const waktuMulai = this.konteksAudio.currentTime + tundaDetik;
                const osilator = this.konteksAudio.createOscillator();
                const pengaturVolume = this.konteksAudio.createGain();

                osilator.type = tipeGelombang;
                osilator.frequency.setValueAtTime(frekuensi, waktuMulai);

                // Amplop volume halus (attack & decay) agar suara renyah dan tidak pecah
                pengaturVolume.gain.setValueAtTime(0.001, waktuMulai);
                pengaturVolume.gain.exponentialRampToValueAtTime(volume, waktuMulai + 0.015);
                pengaturVolume.gain.exponentialRampToValueAtTime(0.0001, waktuMulai + durasiDetik);

                osilator.connect(pengaturVolume);
                pengaturVolume.connect(this.konteksAudio.destination);

                osilator.start(waktuMulai);
                osilator.stop(waktuMulai + durasiDetik + 0.02);
            }

            // Efek suara klik tombol yang renyah
            bunyiKlik() {
                this.mainkanNada(620, "sine", 0.07, 0.14, 0);
                this.mainkanNada(930, "triangle", 0.05, 0.08, 0.02);
            }

            // Efek suara ding/chord ceria saat memilih opsi jawaban
            bunyiPilihJawaban(komboSaatIni = 0) {
                // Nada dasar meningkat sedikit mengikuti panjang kombo beruntun
                const pengaliKombo = Math.min(komboSaatIni, 6) * 28;
                this.mainkanNada(523.25 + pengaliKombo, "sine", 0.16, 0.14, 0);
                this.mainkanNada(659.25 + pengaliKombo, "triangle", 0.22, 0.12, 0.06);
            }

            // Efek suara tik-tok / detak jantung halus saat waktu <= 15 detik terakhir
            bunyiDetakWaktu(sisaDetik) {
                if (sisaDetik <= 5) {
                    // Detak ganda lebih tegang pada 5 detik terakhir
                    this.mainkanNada(880, "sine", 0.08, 0.16, 0);
                    this.mainkanNada(740, "sine", 0.08, 0.12, 0.12);
                } else {
                    // Tik-tok halus pada sisa 6 - 15 detik
                    const frekuensi = sisaDetik % 2 === 0 ? 780 : 660;
                    this.mainkanNada(frekuensi, "sine", 0.07, 0.11, 0);
                }
            }

            // Efek suara fanfare / trompet kemenangan saat menyelesaikan kuis
            bunyiFanfareKemenangan(skorTinggi = true) {
                if (skorTinggi) {
                    // Akor mayor megah (C5 - E5 - G5 - C6)
                    this.mainkanNada(523.25, "triangle", 0.18, 0.18, 0.00);
                    this.mainkanNada(659.25, "triangle", 0.18, 0.18, 0.12);
                    this.mainkanNada(783.99, "triangle", 0.18, 0.18, 0.24);
                    this.mainkanNada(1046.50, "triangle", 0.55, 0.22, 0.36);
                    this.mainkanNada(783.99, "sine", 0.55, 0.12, 0.36);
                } else {
                    // Melodi penutup lembut jika skor perlu ditingkatkan
                    this.mainkanNada(440.00, "sine", 0.22, 0.15, 0.00);
                    this.mainkanNada(493.88, "sine", 0.22, 0.15, 0.16);
                    this.mainkanNada(523.25, "sine", 0.40, 0.16, 0.32);
                }
            }
        }

        const mesinSuara = new MesinSuaraKuis();

        /**
         * =========================================================================
         * 2. BANK SOAL BIOLOGI SMA KELAS X (12 SOAL LENGKAP)
         * Mencakup peranan menguntungkan (vaksin, interferon, bakteriofag,
         * biopestisida Baculovirus, vektor terapi gen, antitoksin) serta peranan
         * merugikan pada manusia, hewan, dan tumbuhan.
         * =========================================================================
         */
        const BANK_SOAL_VIRUS = [
            {
                id: 1,
                kategori: "Peranan Menguntungkan • Vaksinasi",
                pertanyaan: "Vaksin polio (Salk) dan vaksin campak dibuat menggunakan virus yang telah dilemahkan atau dimatikan. Tujuan utama pemberian vaksin tersebut ke dalam tubuh manusia adalah...",
                pilihan: [
                    { teks: "Merangsang sistem imun membentuk antibodi dan sel memori spesifik tanpa menimbulkan penyakit berat", benar: true },
                    { teks: "Menghancurkan dinding sel bakteri patogen di dalam aliran darah menggunakan enzim lisozim", benar: false },
                    { teks: "Menggantikan fungsi sel limfosit T dalam mengikat oksigen selama tubuh mengalami demam", benar: false },
                    { teks: "Menonaktifkan seluruh gen pembawa sifat keturunan di dalam inti sel darah putih", benar: false },
                    { teks: "Mengubah virus ganas yang masuk ke tubuh menjadi bakteri probiotik penghasil vitamin", benar: false }
                ],
                pembahasan: "Vaksin mengandung antigen virus yang dilemahkan (atenuasi) atau dimatikan (inaktif) sehingga memicu respons kekebalan primer dan membentuk sel memori tanpa menyebabkan sakit parah."
            },
            {
                id: 2,
                kategori: "Peranan Menguntungkan • Interferon",
                pertanyaan: "Ketika sel tubuh manusia terinfeksi virus, sel tersebut akan menghasilkan protein antivirus alami yang disebut interferon. Mekanisme kerja utama interferon adalah...",
                pilihan: [
                    { teks: "Memberi sinyal pada sel-sel sehat di sekitarnya agar memproduksi enzim penghambat replikasi virus", benar: true },
                    { teks: "Melarutkan kapsid protein virus di luar tubuh sebelum virus menempel pada reseptor membran", benar: false },
                    { teks: "Membekukan cairan plasma darah agar partikel virus tidak dapat berpindah antarorgan", benar: false },
                    { teks: "Mengubah materi genetik RNA virus menjadi molekul glukosa yang aman bagi sel", benar: false },
                    { teks: "Mempercepat pembelahan sel yang sudah terinfeksi agar virus keluar lebih cepat", benar: false }
                ],
                pembahasan: "Interferon bekerja sebagai sistem peringatan dini antar-sel: sel yang terinfeksi melepaskan interferon untuk merangsang sel tetangga yang masih sehat agar kebal terhadap infeksi virus."
            },
            {
                id: 3,
                kategori: "Peranan Menguntungkan • Biopestisida",
                pertanyaan: "Dalam pertanian ramah lingkungan, kelompok virus Baculovirus dimanfaatkan sebagai biopestisida alami pembasmi ulat hama tanaman. Keunggulan utama penggunaan Baculovirus dibandingkan pestisida kimia adalah...",
                pilihan: [
                    { teks: "Inangnya sangat spesifik pada serangga hama tertentu sehingga aman bagi manusia dan organisme non-target", benar: true },
                    { teks: "Mampu membasmi seluruh jenis gulma, jamur parasit, dan tikus sawah dalam sekali semprot", benar: false },
                    { teks: "Menyuburkan tanah karena mampu mengikat unsur nitrogen dan fosfor secara langsung dari udara", benar: false },
                    { teks: "Dapat memperbanyak diri di air hujan tanpa memerlukan sel inang hidup sama sekali", benar: false },
                    { teks: "Mengubah daun tanaman pangan menjadi beracun bagi semua jenis burung pemakan serangga", benar: false }
                ],
                pembahasan: "Baculovirus hanya menginfeksi spesies arthropoda (terutama larva ulat hama) dan tidak membahayakan manusia, hewan ternak, maupun serangga penyerbuk seperti lebah."
            },
            {
                id: 4,
                kategori: "Peranan Menguntungkan • Terapi Gen",
                pertanyaan: "Dalam teknologi rekayasa genetika dan terapi gen, Retrovirus atau Adenovirus yang sifat patogennya telah dihilangkan sering dimanfaatkan sebagai...",
                pilihan: [
                    { teks: "Vektor pembawa gen sehat ke dalam sel target pasien yang mengalami kelainan genetik", benar: true },
                    { teks: "Enzim restriksi untuk memotong rantai ganda DNA pada urutan basa nitrogen tertentu", benar: false },
                    { teks: "Bahan pengawet alami pada industri makanan kaleng untuk mencegah pembusukan", benar: false },
                    { teks: "Sumber energi ATP bagi sel otot selama proses pemulihan pascaoperasi", benar: false },
                    { teks: "Indikator biologis untuk mendeteksi pencemaran logam berat di perairan sungai", benar: false }
                ],
                pembahasan: "Virus memiliki kemampuan alami menyisipkan materi genetik ke dalam sel inang. Setelah gen penyebab penyakitnya dibuang, virus digunakan sebagai kurir (vektor) untuk mengantar gen sehat."
            },
            {
                id: 5,
                kategori: "Peranan Menguntungkan • Bakteriofag & Antitoksin",
                pertanyaan: "Pemanfaatan bakteriofag dalam dunia medis dan bioteknologi semakin berkembang pesat, salah satunya dalam terapi fag (phage therapy) dan pembuatan antitoksin. Peranan bakteriofag dalam terapi fag adalah...",
                pilihan: [
                    { teks: "Menginfeksi dan melisiskan bakteri patogen yang sudah kebal (resisten) terhadap antibiotik", benar: true },
                    { teks: "Menempel pada sel epitel paru-paru untuk menghalangi masuknya partikel debu dan asap", benar: false },
                    { teks: "Merangsang bakteri patogen membentuk endospora agar tidak aktif selamanya", benar: false },
                    { teks: "Mengubah racun bakteri menjadi hormon insulin di dalam pankreas manusia", benar: false },
                    { teks: "Menghancurkan sel darah putih yang mengalami peradangan akibat infeksi jamur", benar: false }
                ],
                pembahasan: "Bakteriofag adalah virus pemakan bakteri. Pada terapi fag, bakteriofag menyerang dan menghancurkan bakteri penyebab infeksi secara spesifik melalui siklus litik tanpa merusak sel tubuh manusia."
            },
            {
                id: 6,
                kategori: "Peranan Merugikan • Penyakit Manusia (HIV/AIDS)",
                pertanyaan: "HIV (Human Immunodeficiency Virus) menyebabkan penyakit AIDS yang sangat berbahaya karena melumpuhkan sistem kekebalan tubuh manusia. Jenis sel yang menjadi target utama infeksi HIV adalah...",
                pilihan: [
                    { teks: "Sel limfosit T helper (sel T CD4+)", benar: true },
                    { teks: "Sel eritrosit (sel darah merah) matang", benar: false },
                    { teks: "Sel saraf motorik pada sumsum tulang belakang", benar: false },
                    { teks: "Sel trombosit (keping darah) pembeku luka", benar: false },
                    { teks: "Sel epitel silindris pada dinding lambung", benar: false }
                ],
                pembahasan: "HIV secara spesifik berikatan dengan reseptor CD4 pada permukaan sel limfosit T helper. Penurunan drastis jumlah sel T CD4+ membuat tubuh rentan terhadap infeksi oportunistik."
            },
            {
                id: 7,
                kategori: "Peranan Merugikan • Penyakit Manusia (DBD & COVID-19)",
                pertanyaan: "Demam Berdarah Dengue (DBD) disebabkan oleh virus Dengue yang ditularkan nyamuk Aedes aegypti, sedangkan COVID-19 disebabkan oleh SARS-CoV-2. Perbedaan utama cara penularan dan dampak klinis kedua penyakit tersebut adalah...",
                pilihan: [
                    { teks: "DBD menular lewat vektor nyamuk dan menurunkan trombosit darah, sedangkan COVID-19 menular lewat droplet pernapasan dan menyerang saluran respirasi", benar: true },
                    { teks: "DBD menular lewat udara bebas dan menyerang sel saraf otak, sedangkan COVID-19 menular lewat gigitan kutu dan merusak sel hati", benar: false },
                    { teks: "DBD disebabkan oleh bakteriofag usus, sedangkan COVID-19 disebabkan oleh viroid yang menginfeksi kulit", benar: false },
                    { teks: "Keduanya sama-sama ditularkan melalui vektor nyamuk Anopheles betina pada malam hari", benar: false },
                    { teks: "DBD menyerang kelenjar ludah di bawah telinga, sedangkan COVID-19 hanya menyebabkan kelumpuhan otot kaki", benar: false }
                ],
                pembahasan: "Virus Dengue masuk melalui gigitan nyamuk Aedes aegypti dan memicu kebocoran plasma serta penurunan trombosit. Sementara SARS-CoV-2 menyebar lewat percikan saluran napas (droplet/aerosol) dan menginfeksi reseptor ACE2 di saluran pernapasan."
            },
            {
                id: 8,
                kategori: "Peranan Merugikan • Penyakit Manusia (Rabies & Polio)",
                pertanyaan: "Virus Rabies (Rhabdovirus) dan virus Polio (Poliovirus) sama-sama merupakan virus neurotropik yang menyerang sistem saraf manusia. Gejala khas yang muncul pada penderita Rabies akibat kerusakan saraf pusat adalah...",
                pilihan: [
                    { teks: "Hidrofobia (takut air) akibat kejang otot tenggorokan yang hebat saat menelan cairan", benar: true },
                    { teks: "Munculnya bintik-bintik merah pendarahan di kulit disertai mimisan hebat", benar: false },
                    { teks: "Pembengkakan kelenjar parotis di kedua sisi pipi yang disertai nyeri mengunyah", benar: false },
                    { teks: "Menguningnya bagian putih mata (sklera) dan kuku akibat penumpukan bilirubin", benar: false },
                    { teks: "Lepuh-lepuh berisi cairan bening yang gatal di seluruh permukaan kulit tubuh", benar: false }
                ],
                pembahasan: "Virus rabies merambat melalui saraf tepi menuju otak (ensefalitis) dan menyebabkan kejang menyakitkan pada otot faring/laring saat menelan, sehingga penderita tampak takut air (hidrofobia)."
            },
            {
                id: 9,
                kategori: "Peranan Merugikan • Penyakit Hewan (Tetelo / NCD)",
                pertanyaan: "Peternak ayam sering mengalami kerugian besar akibat wabah penyakit Tetelo atau Newcastle Disease (NCD) yang disebabkan oleh Paramyxovirus. Ciri khas ayam yang terserang virus NCD adalah...",
                pilihan: [
                    { teks: "Leher terpuntir (tortikolis), gangguan pernapasan, diare kehijauan, dan kehilangan keseimbangan", benar: true },
                    { teks: "Munculnya lepuh-lepuh berisi cairan pada teracak kuku kaki dan selaput lendir mulut", benar: false },
                    { teks: "Pembengkakan tumor jinak berbentuk kutil keras di seluruh permukaan jengger dan kaki", benar: false },
                    { teks: "Bulu rontok total tanpa disertai gangguan saraf maupun gangguan saluran pernapasan", benar: false },
                    { teks: "Perubahan warna paruh menjadi biru tua disertai pendarahan hebat pada cakar", benar: false }
                ],
                pembahasan: "Virus Newcastle Disease (NCD) menyerang sistem pernapasan, pencernaan, dan sistem saraf pusat unggas sehingga menimbulkan gejala khas kepala/leher terpuntir (tortikolis)."
            },
            {
                id: 10,
                kategori: "Peranan Merugikan • Penyakit Hewan (PMK / FMD)",
                pertanyaan: "Penyakit Mulut dan Kuku (PMK / Foot and Mouth Disease) yang menyerang hewan ternak berkuku belah seperti sapi, kambing, dan kerbau disebabkan oleh Aphthovirus. Dampak langsung infeksi PMK pada ternak adalah...",
                pilihan: [
                    { teks: "Timbul lepuh dan luka pada lidah, gusi, serta celah kuku kaki sehingga ternak pincang dan sulit makan", benar: true },
                    { teks: "Kelumpuhan total pada sayap dan leher terpuntir akibat radang pada otak kecil", benar: false },
                    { teks: "Kerusakan permanen pada kloroplas sel kulit sehingga bulu ternak berubah menjadi hijau", benar: false },
                    { teks: "Pembengkakan kelenjar ludah di bawah telinga yang menular lewat gigitan nyamuk", benar: false },
                    { teks: "Pengerasan tulang rusuk yang menyebabkan jantung berhenti berdetak dalam hitungan menit", benar: false }
                ],
                pembahasan: "Aphthovirus menyebabkan demam tinggi disertai lepuh-lepuh menyakitkan (vesikel) di rongga mulut, lidah, puting susu, dan teracak kuku hewan berkuku belah sehingga menurunkan produktivitas susu dan daging secara drastis."
            },
            {
                id: 11,
                kategori: "Peranan Merugikan • Penyakit Tumbuhan (TMV)",
                pertanyaan: "Daun tanaman tembakau, tomat, dan cabai yang terinfeksi Tobacco Mosaic Virus (TMV) memperlihatkan bercak-bercak belang kuning kehijauan (mosaik) dan pertumbuhannya terhambat. Secara fisiologis, bercak kuning pada daun terjadi karena...",
                pilihan: [
                    { teks: "Virus merusak kloroplas pada sel mesofil daun sehingga sintesis klorofil dan fotosintesis terganggu", benar: true },
                    { teks: "Pembuluh xilem akar tersumbat total sehingga daun tidak menerima pasokan air dari tanah", benar: false },
                    { teks: "Stomata daun menutup permanen sehingga tanaman tidak dapat melepaskan gas karbon dioksida", benar: false },
                    { teks: "Kapsid virus melapisi permukaan epidermis daun dan memantulkan seluruh cahaya matahari", benar: false },
                    { teks: "Jaringan floem berubah menjadi jaringan gabus keras yang menghentikan respirasi sel", benar: false }
                ],
                pembahasan: "TMV menyerang sel-sel mesofil daun dan merusak struktur kloroplas, memicu degradasi klorofil (klorosis) berbentuk pola mosaik kuning-hijau dan menurunkan laju fotosintesis."
            },
            {
                id: 12,
                kategori: "Peranan Merugikan • Penyakit Tumbuhan (Tungro & CVPD)",
                pertanyaan: "Penyakit Tungro pada tanaman padi (daun menguning jingga dari ujung dan tanaman kerdil) serta penyakit CVPD (Citrus Vein Phloem Degeneration) pada jeruk sama-sama disebarkan oleh serangga vektor. Pasangan vektor yang tepat bagi Tungro dan CVPD secara berurutan adalah...",
                pilihan: [
                    { teks: "Wereng hijau (Nephotettix virescens) dan kutu loncat jeruk (Diaphorina citri)", benar: true },
                    { teks: "Nyamuk Aedes aegypti dan lalat buah (Drosophila melanogaster)", benar: false },
                    { teks: "Kumbang tanduk (Oryctes rhinoceros) dan belalang kembara (Locusta migratoria)", benar: false },
                    { teks: "Kutu loncat jeruk (Diaphorina citri) dan wereng hijau (Nephotettix virescens)", benar: false },
                    { teks: "Lebah madu (Apis cerana) dan kupu-kupu gajah (Attacus atlas)", benar: false }
                ],
                pembahasan: "Virus Tungro pada tanaman padi ditularkan oleh wereng hijau (Nephotettix virescens), sedangkan penyakit degenerasi pembuluh tapis jeruk (CVPD) ditularkan oleh vektor kutu loncat jeruk (Diaphorina citri)."
            }
        ];

        /**
         * =========================================================================
         * 3. VARIABEL STATUS (STATE) APLIKASI KUIS
         * =========================================================================
         */
        let jumlahSoalDipilih = 10;     // Default 10 soal
        let durasiDetikDipilih = 600;   // Default 600 detik (10 menit)
        let daftarSoalAktif = [];       // Soal & pilihan jawaban hasil pengacakan Fisher-Yates
        let indeksSoalSekarang = 0;     // Indeks soal yang sedang dilihat siswa
        let jawabanSiswa = [];          // Menyimpan indeks pilihan siswa per soal
        let sisaWaktuDetik = 600;
        let intervalTimer = null;
        let namaSiswa = "";
        let animasiKonfetiId = null;

        // Referensi Elemen DOM
        const tombolSuara = document.getElementById("tombol-suara");
        const ikonSuara = document.getElementById("ikon-suara");
        const labelSuara = document.getElementById("label-suara");

        const layarAwal = document.getElementById("layar-awal");
        const layarKuis = document.getElementById("layar-kuis");
        const layarHasil = document.getElementById("layar-hasil");

        const grupModeSoal = document.getElementById("grup-mode-soal");
        const inputNamaSiswa = document.getElementById("input-nama-siswa");
        const tombolMulai = document.getElementById("tombol-mulai");

        const teksNomorSoal = document.getElementById("teks-nomor-soal");
        const lencanaKombo = document.getElementById("lencana-kombo");
        const teksKombo = document.getElementById("teks-kombo");
        const wadahTimer = document.getElementById("wadah-timer");
        const teksTimer = document.getElementById("teks-timer");
        const barWaktu = document.getElementById("bar-waktu");
        const wadahPetaSoal = document.getElementById("wadah-peta-soal");
        const areaKontenSoal = document.getElementById("area-konten-soal");
        const teksKategoriSoal = document.getElementById("teks-kategori-soal");
        const teksPertanyaan = document.getElementById("teks-pertanyaan");
        const wadahPilihan = document.getElementById("wadah-pilihan");

        const tombolSebelumnya = document.getElementById("tombol-sebelumnya");
        const tombolBerikutnya = document.getElementById("tombol-berikutnya");
        const tombolSelesai = document.getElementById("tombol-selesai");

        const modalKonfirmasi = document.getElementById("modal-konfirmasi");
        const teksPesanModal = document.getElementById("teks-pesan-modal");
        const tombolBatalSelesai = document.getElementById("tombol-batal-selesai");
        const tombolKonfirmasiSelesai = document.getElementById("tombol-konfirmasi-selesai");
        const tombolUlangi = document.getElementById("tombol-ulangi");

        /**
         * =========================================================================
         * 4. FUNGSI PENGACAKAN FISHER-YATES & PENGELOLAAN SOAL
         * =========================================================================
         */
        function acakArrayFisherYates(arrayAsli) {
            const salinan = [...arrayAsli];
            for (let i = salinan.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [salinan[i], salinan[j]] = [salinan[j], salinan[i]];
            }
            return salinan;
        }

        function siapkanSoalAcak() {
            // Acak seluruh bank soal lalu ambil sebanyak jumlah yang dipilih siswa (5, 10, atau 12)
            const semuaSoalAcak = acakArrayFisherYates(BANK_SOAL_VIRUS).slice(0, jumlahSoalDipilih);

            // Pada setiap soal, acak juga urutan ke-5 pilihan jawabannya (A - E)
            daftarSoalAktif = semuaSoalAcak.map((soal) => ({
                ...soal,
                pilihan: acakArrayFisherYates(soal.pilihan)
            }));

            jawabanSiswa = new Array(daftarSoalAktif.length).fill(null);
            indeksSoalSekarang = 0;
        }

        // Menghitung panjang jawaban benar beruntun saat ini dan rekor tertinggi
        function hitungStatistikKombo() {
            let komboBerjalan = 0;
            let komboTertinggi = 0;

            for (let i = 0; i < daftarSoalAktif.length; i++) {
                const pilihanIdx = jawabanSiswa[i];
                if (pilihanIdx !== null && daftarSoalAktif[i].pilihan[pilihanIdx].benar) {
                    komboBerjalan++;
                    if (komboBerjalan > komboTertinggi) {
                        komboTertinggi = komboBerjalan;
                    }
                } else if (pilihanIdx !== null) {
                    komboBerjalan = 0;
                }
            }
            return { komboBerjalan, komboTertinggi };
        }

        // Memperbarui lencana kombo api beruntun di header kuis
        function perbaruiTampilanKombo() {
            const { komboBerjalan } = hitungStatistikKombo();
            if (komboBerjalan >= 2) {
                teksKombo.textContent = `${komboBerjalan}x Beruntun!`;
                lencanaKombo.classList.remove("tersembunyi");
                lencanaKombo.classList.remove("loncat");
                void lencanaKombo.offsetWidth; // Memicu ulang animasi CSS
                lencanaKombo.classList.add("loncat");
            } else {
                lencanaKombo.classList.add("tersembunyi");
            }
        }

        /**
         * =========================================================================
         * 5. FUNGSI TIMER HITUNG MUNDUR & BILAH WAKTU
         * =========================================================================
         */
        function formatWaktu(totalDetik) {
            const menit = Math.floor(totalDetik / 60);
            const detik = totalDetik % 60;
            return `${String(menit).padStart(2, "0")}:${String(detik).padStart(2, "0")}`;
        }

        function mulaiTimer() {
            if (intervalTimer) clearInterval(intervalTimer);
            sisaWaktuDetik = durasiDetikDipilih;
            perbaruiTampilanTimer();

            intervalTimer = setInterval(() => {
                sisaWaktuDetik--;
                perbaruiTampilanTimer();

                // Bunyi efek suara tik-tok / detak jantung pada 15 detik terakhir
                if (sisaWaktuDetik > 0 && sisaWaktuDetik <= 15) {
                    mesinSuara.bunyiDetakWaktu(sisaWaktuDetik);
                }

                // Jika waktu habis, kuis otomatis terkumpul
                if (sisaWaktuDetik <= 0) {
                    clearInterval(intervalTimer);
                    selesaikanKuis(true);
                }
            }, 1000);
        }

        function perbaruiTampilanTimer() {
            const detikAman = Math.max(0, sisaWaktuDetik);
            teksTimer.textContent = formatWaktu(detikAman);

            // Hitung persentase bilah waktu yang menyusut
            const persenWaktu = (detikAman / durasiDetikDipilih) * 100;
            barWaktu.style.width = `${persenWaktu}%`;

            wadahTimer.classList.remove("peringatan", "kritis");
            barWaktu.classList.remove("peringatan", "kritis");

            if (detikAman <= 15) {
                wadahTimer.classList.add("kritis");
                barWaktu.classList.add("kritis");
            } else if (detikAman <= 60) {
                wadahTimer.classList.add("peringatan");
                barWaktu.classList.add("peringatan");
            }
        }

        /**
         * =========================================================================
         * 6. RENDER PERTANYAAN, PILIHAN JAWABAN & NAVIGASI
         * =========================================================================
         */
        function renderPetaSoal() {
            wadahPetaSoal.innerHTML = "";
            daftarSoalAktif.forEach((_, idx) => {
                const btn = document.createElement("button");
                btn.type = "button";
                btn.className = "tombol-nomor";
                btn.textContent = idx + 1;
                btn.setAttribute("aria-label", `Nomor ${idx + 1}`);

                if (idx === indeksSoalSekarang) btn.classList.add("aktif");
                if (jawabanSiswa[idx] !== null) btn.classList.add("terjawab");

                btn.addEventListener("click", () => {
                    mesinSuara.bunyiKlik();
                    indeksSoalSekarang = idx;
                    tampilkanSoal(true);
                });

                wadahPetaSoal.appendChild(btn);
            });
        }

        function tampilkanSoal(denganAnimasi = false) {
            const soal = daftarSoalAktif[indeksSoalSekarang];
            const totalSoal = daftarSoalAktif.length;

            if (denganAnimasi) {
                areaKontenSoal.classList.remove("kontainer-pertanyaan-animasi");
                void areaKontenSoal.offsetWidth;
                areaKontenSoal.classList.add("kontainer-pertanyaan-animasi");
            }

            teksNomorSoal.textContent = `Soal ${indeksSoalSekarang + 1} dari ${totalSoal}`;
            teksKategoriSoal.textContent = soal.kategori;
            teksPertanyaan.textContent = soal.pertanyaan;

            renderPetaSoal();
            perbaruiTampilanKombo();

            wadahPilihan.innerHTML = "";
            const labelHuruf = ["A", "B", "C", "D", "E"];

            soal.pilihan.forEach((opsi, idxPilihan) => {
                const tombolOpsi = document.createElement("button");
                tombolOpsi.type = "button";
                tombolOpsi.className = "item-pilihan";

                if (jawabanSiswa[indeksSoalSekarang] === idxPilihan) {
                    tombolOpsi.classList.add("dipilih");
                }

                tombolOpsi.innerHTML = `
                    <span class="huruf-pilihan">${labelHuruf[idxPilihan]}</span>
                    <span class="teks-pilihan">${opsi.teks}</span>
                `;

                tombolOpsi.addEventListener("click", () => {
                    jawabanSiswa[indeksSoalSekarang] = idxPilihan;
                    const { komboBerjalan } = hitungStatistikKombo();
                    mesinSuara.bunyiPilihJawaban(komboBerjalan);
                    tampilkanSoal(false);
                });

                wadahPilihan.appendChild(tombolOpsi);
            });

            tombolSebelumnya.disabled = indeksSoalSekarang === 0;

            if (indeksSoalSekarang === totalSoal - 1) {
                tombolBerikutnya.classList.add("tersembunyi");
                tombolSelesai.classList.remove("tersembunyi");
            } else {
                tombolBerikutnya.classList.remove("tersembunyi");
                tombolSelesai.classList.add("tersembunyi");
            }
        }

        function mulaiSesiKuis() {
            hentikanKonfeti();
            mesinSuara.siapkanKonteks();
            mesinSuara.bunyiKlik();

            namaSiswa = inputNamaSiswa.value.trim();
            siapkanSoalAcak();

            layarAwal.classList.add("tersembunyi");
            layarHasil.classList.add("tersembunyi");
            layarKuis.classList.remove("tersembunyi");

            mulaiTimer();
            tampilkanSoal(true);
            window.scrollTo({ top: 0, behavior: "smooth" });
        }

        function bukaModalKonfirmasi() {
            mesinSuara.bunyiKlik();
            const jumlahKosong = jawabanSiswa.filter((j) => j === null).length;
            if (jumlahKosong > 0) {
                teksPesanModal.textContent = `Masih ada ${jumlahKosong} soal yang belum dijawab. Yakin ingin mengakhiri kuis sekarang?`;
            } else {
                teksPesanModal.textContent = "Semua soal sudah terjawab! Siap melihat skor, lencana pencapaian, dan pembahasan lengkap?";
            }
            modalKonfirmasi.classList.remove("tersembunyi");
        }

        /**
         * =========================================================================
         * 7. PERHITUNGAN SKOR, LENCANA PENCAPAIAN, DAN PEMBAHASAN AKHIR
         * =========================================================================
         */
        function selesaikanKuis(karenaWaktuHabis = false) {
            if (intervalTimer) clearInterval(intervalTimer);
            modalKonfirmasi.classList.add("tersembunyi");

            const durasiTerpakai = Math.max(1, durasiDetikDipilih - Math.max(0, sisaWaktuDetik));
            const { komboTertinggi } = hitungStatistikKombo();

            let jumlahBenar = 0;
            let jumlahSalah = 0;
            let jumlahKosong = 0;

            const wadahPembahasan = document.getElementById("wadah-pembahasan");
            wadahPembahasan.innerHTML = "";
            const labelHuruf = ["A", "B", "C", "D", "E"];

            daftarSoalAktif.forEach((soal, idx) => {
                const indeksDipilih = jawabanSiswa[idx];
                const indeksKunciBenar = soal.pilihan.findIndex((p) => p.benar === true);
                const teksKunciBenar = `${labelHuruf[indeksKunciBenar]}. ${soal.pilihan[indeksKunciBenar].teks}`;

                let statusKelas = "";
                let labelStatus = "";
                let teksJawabanSiswa = "";

                if (indeksDipilih === null) {
                    jumlahKosong++;
                    statusKelas = "kosong";
                    labelStatus = "Tidak Dijawab";
                    teksJawabanSiswa = "<em>Belum memilih jawaban</em>";
                } else if (indeksDipilih === indeksKunciBenar) {
                    jumlahBenar++;
                    statusKelas = "benar";
                    labelStatus = "Benar";
                    teksJawabanSiswa = `${labelHuruf[indeksDipilih]}. ${soal.pilihan[indeksDipilih].teks}`;
                } else {
                    jumlahSalah++;
                    statusKelas = "salah";
                    labelStatus = "Kurang Tepat";
                    teksJawabanSiswa = `${labelHuruf[indeksDipilih]}. ${soal.pilihan[indeksDipilih].teks}`;
                }

                const kartu = document.createElement("article");
                kartu.className = `kartu-pembahasan ${statusKelas}`;
                kartu.innerHTML = `
                    <div class="header-item-pembahasan">
                        <span class="nomor-soal-pembahasan">Soal ${idx + 1} &bull; ${soal.kategori}</span>
                        <span class="status-jawaban ${statusKelas}">${labelStatus}</span>
                    </div>
                    <p class="soal-pembahasan-teks">${soal.pertanyaan}</p>
                    <div class="detail-jawaban">
                        <div><strong>Jawaban Kamu:</strong> ${teksJawabanSiswa}</div>
                        <div style="color: var(--warna-benar);"><strong>Kunci Jawaban:</strong> ${teksKunciBenar}</div>
                    </div>
                    <div class="kotak-penjelasan">
                        <strong>Pembahasan:</strong> ${soal.pembahasan}
                    </div>
                `;
                wadahPembahasan.appendChild(kartu);
            });

            const totalSoal = daftarSoalAktif.length;
            const skorAkhir = Math.round((jumlahBenar / totalSoal) * 100);

            // Bunyikan efek suara kemenangan
            mesinSuara.bunyiFanfareKemenangan(skorAkhir >= 70);

            // Isi data sertifikat mini
            document.getElementById("label-status-selesai").textContent = karenaWaktuHabis
                ? "Waktu Habis • Evaluasi Otomatis Biologi Kelas X"
                : "Sertifikat Pencapaian • Biologi SMA Kelas X";
            document.getElementById("teks-nama-peserta").textContent = namaSiswa || "Peneliti Muda Biologi";
            document.getElementById("teks-skor-akhir").textContent = skorAkhir;

            // Statistik 4 kolom
            document.getElementById("stat-jumlah-benar").textContent = jumlahBenar;
            document.getElementById("stat-jumlah-salah").textContent = jumlahSalah + jumlahKosong;
            document.getElementById("stat-waktu-pengerjaan").textContent = formatWaktu(durasiTerpakai);
            document.getElementById("stat-kombo-tertinggi").textContent = `${komboTertinggi}x`;

            // Predikat & Umpan Balik
            const predikatEl = document.getElementById("teks-predikat");
            const umpanBalikEl = document.getElementById("teks-umpan-balik");

            if (skorAkhir >= 90) {
                predikatEl.textContent = "Sempurna! Pakar Virologi Kelas X";
                umpanBalikEl.textContent = "Luar biasa! Kamu menguasai konsep peranan virus yang menguntungkan maupun merugikan dengan akurasi sangat tinggi.";
            } else if (skorAkhir >= 70) {
                predikatEl.textContent = "Hebat! Lulus Tantangan Virologi";
                umpanBalikEl.textContent = "Kerja bagus! Pemahamanmu sudah melampaui standar ketuntasan. Simak pembahasan di bawah untuk menyempurnakan nilaimu.";
            } else if (skorAkhir >= 50) {
                predikatEl.textContent = "Cukup Baik, Ayo Tingkatkan Lagi!";
                umpanBalikEl.textContent = "Kamu sudah memahami sebagian dasar materi virus. Pelajari pembahasan singkat di bawah, lalu coba tantangan ulang!";
            } else {
                predikatEl.textContent = "Tetap Semangat Eksplorasi!";
                umpanBalikEl.textContent = "Jangan menyerah! Baca setiap pembahasan di bawah untuk mengenali jenis-jenis virus dan peranannya, lalu mainkan ulang.";
            }

            // Bangun Lencana Gamifikasi (Badges) berdasarkan performa siswa
            const wadahLencana = document.getElementById("wadah-lencana");
            wadahLencana.innerHTML = "";
            const daftarLencana = [];

            if (skorAkhir === 100) {
                daftarLencana.push("&#128081; Skor Sempurna 100");
            } else if (skorAkhir >= 80) {
                daftarLencana.push("&#129516; Ahli Virologi Muda");
            }

            if (komboTertinggi >= 3) {
                daftarLencana.push(`&#128293; Kombo ${komboTertinggi}x Tanpa Putus`);
            }

            // Jika selesai kurang dari separuh waktu yang disediakan dan skor >= 70
            if (durasiTerpakai <= durasiDetikDipilih * 0.5 && skorAkhir >= 70) {
                daftarLencana.push("&#9889; Peneliti Kilat");
            }

            if (daftarLencana.length === 0) {
                daftarLencana.push("&#128300; Pejuang Laboratorium");
            }

            daftarLencana.forEach((teksLencana) => {
                const badge = document.createElement("div");
                badge.className = "item-lencana";
                badge.innerHTML = teksLencana;
                wadahLencana.appendChild(badge);
            });

            // Pindah ke layar hasil
            layarKuis.classList.add("tersembunyi");
            layarHasil.classList.remove("tersembunyi");
            window.scrollTo({ top: 0, behavior: "smooth" });

            // Jalankan animasi konfeti meriah jika skor >= 70
            if (skorAkhir >= 70) {
                mulaiKonfeti();
            }
        }

        /**
         * =========================================================================
         * 8. ANIMASI KONFETI KEMENANGAN PADA CANVAS
         * =========================================================================
         */
        function mulaiKonfeti() {
            const kanvas = document.getElementById("kanvas-konfeti");
            const ctx = kanvas.getContext("2d");
            kanvas.width = window.innerWidth;
            kanvas.height = window.innerHeight;

            const warnaPartikel = ["#0d9488", "#2563eb", "#f59e0b", "#16a34a", "#ec4899", "#8b5cf6"];
            const partikel = [];

            for (let i = 0; i < 110; i++) {
                partikel.push({
                    x: Math.random() * kanvas.width,
                    y: Math.random() * kanvas.height - kanvas.height,
                    ukuran: Math.random() * 8 + 5,
                    warna: warnaPartikel[Math.floor(Math.random() * warnaPartikel.length)],
                    kecepatanY: Math.random() * 3 + 2,
                    kecepatanX: Math.random() * 2 - 1,
                    sudut: Math.random() * 360,
                    putar: Math.random() * 6 - 3
                });
            }

            let bingkai = 0;
            function gambarKonfeti() {
                ctx.clearRect(0, 0, kanvas.width, kanvas.height);
                bingkai++;

                partikel.forEach((p) => {
                    p.y += p.kecepatanY;
                    p.x += p.kecepatanX;
                    p.sudut += p.putar;

                    ctx.save();
                    ctx.translate(p.x, p.y);
                    ctx.rotate((p.sudut * Math.PI) / 180);
                    ctx.fillStyle = p.warna;
                    ctx.fillRect(-p.ukuran / 2, -p.ukuran / 2, p.ukuran, p.ukuran * 0.6);
                    ctx.restore();

                    if (p.y > kanvas.height && bingkai < 220) {
                        p.y = -10;
                        p.x = Math.random() * kanvas.width;
                    }
                });

                if (bingkai < 320) {
                    animasiKonfetiId = requestAnimationFrame(gambarKonfeti);
                } else {
                    ctx.clearRect(0, 0, kanvas.width, kanvas.height);
                }
            }

            gambarKonfeti();
        }

        function hentikanKonfeti() {
            if (animasiKonfetiId) {
                cancelAnimationFrame(animasiKonfetiId);
                animasiKonfetiId = null;
            }
            const kanvas = document.getElementById("kanvas-konfeti");
            const ctx = kanvas.getContext("2d");
            ctx.clearRect(0, 0, kanvas.width, kanvas.height);
        }

        /**
         * =========================================================================
         * 9. PENDAFTARAN EVENT LISTENER INTERAKSI PENGGUNA
         * =========================================================================
         */
        // Tombol Mute / Unmute Suara
        tombolSuara.addEventListener("click", () => {
            const aktif = mesinSuara.ubahStatusSuara();
            if (aktif) {
                ikonSuara.innerHTML = "&#128266;";
                labelSuara.textContent = "Suara Aktif";
                tombolSuara.classList.remove("bisu");
            } else {
                ikonSuara.innerHTML = "&#128263;";
                labelSuara.textContent = "Suara Bisu";
                tombolSuara.classList.add("bisu");
            }
        });

        // Pemilihan Mode Jumlah Soal (5, 10, atau 12 Soal)
        grupModeSoal.querySelectorAll(".kartu-mode").forEach((kartu) => {
            kartu.addEventListener("click", () => {
                mesinSuara.bunyiKlik();
                grupModeSoal.querySelectorAll(".kartu-mode").forEach((k) => k.classList.remove("aktif"));
                kartu.classList.add("aktif");
                jumlahSoalDipilih = parseInt(kartu.dataset.jumlah, 10);
                durasiDetikDipilih = parseInt(kartu.dataset.waktu, 10);
            });
        });

        // Tombol Mulai & Navigasi Kuis
        tombolMulai.addEventListener("click", mulaiSesiKuis);

        tombolSebelumnya.addEventListener("click", () => {
            if (indeksSoalSekarang > 0) {
                mesinSuara.bunyiKlik();
                indeksSoalSekarang--;
                tampilkanSoal(true);
            }
        });

        tombolBerikutnya.addEventListener("click", () => {
            if (indeksSoalSekarang < daftarSoalAktif.length - 1) {
                mesinSuara.bunyiKlik();
                indeksSoalSekarang++;
                tampilkanSoal(true);
            }
        });

        tombolSelesai.addEventListener("click", bukaModalKonfirmasi);

        tombolBatalSelesai.addEventListener("click", () => {
            mesinSuara.bunyiKlik();
            modalKonfirmasi.classList.add("tersembunyi");
        });

        tombolKonfirmasiSelesai.addEventListener("click", () => {
            selesaikanKuis(false);
        });

        tombolUlangi.addEventListener("click", mulaiSesiKuis);
    </script>
</body>
</html>
