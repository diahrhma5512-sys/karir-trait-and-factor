<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Deteksi Karier Setelah SMK — Trait & Factor</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- SheetJS untuk Ekspor .xlsx asli -->
  <script src="https://cdn.sheetjs.com/xlsx-0.20.2/package/dist/xlsx.full.min.js"></script>
  <!-- html2canvas untuk unduh kartu hasil (.png) -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
  <!-- Lucide Icons -->
  <script src="https://unpkg.com/lucide@latest"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            primary: {
              DEFAULT: '#0F766E',
              light: '#14B8A6',
              dark: '#115E59',
              50: '#F0FDFA',
              100: '#CCFBF1'
            },
            secondary: {
              DEFAULT: '#F59E0B',
              light: '#FBBF24',
              dark: '#D97706',
              50: '#FFFBEB',
              100: '#FEF3C7'
            },
            surface: '#FFFFFF',
            background: '#F4F7F6',
            ink: {
              DEFAULT: '#1F2937',
              muted: '#6B7280'
            }
          },
          fontFamily: {
            sans: ['system-ui', '-apple-system', 'Segoe UI', 'Roboto', 'sans-serif']
          }
        }
      }
    };
  </script>
  <style>
    body {
      background-color: #F4F7F6;
      color: #1F2937;
      font-family: system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif;
      -webkit-tap-highlight-color: transparent;
    }

    /* Animasi Transisi Halus */
    .fade-in {
      animation: fadeIn 0.28s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(8px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* Gaya Kartu Material Design 3 */
    .m3-card {
      background: #FFFFFF;
      border-radius: 24px;
      box-shadow: 0 2px 12px rgba(15, 118, 110, 0.06), 0 1px 3px rgba(0, 0, 0, 0.04);
      border: 1px solid rgba(229, 231, 235, 0.8);
    }

    .m3-btn-primary {
      background-color: #0F766E;
      color: #FFFFFF;
      border-radius: 9999px;
      transition: all 0.2s ease;
      box-shadow: 0 4px 12px rgba(15, 118, 110, 0.22);
    }
    .m3-btn-primary:hover:not(:disabled) {
      background-color: #115E59;
      transform: translateY(-1px);
      box-shadow: 0 6px 16px rgba(15, 118, 110, 0.3);
    }
    .m3-btn-primary:disabled {
      opacity: 0.45;
      cursor: not-allowed;
      box-shadow: none;
    }

    .m3-btn-secondary {
      background-color: #F59E0B;
      color: #FFFFFF;
      border-radius: 9999px;
      transition: all 0.2s ease;
    }
    .m3-btn-secondary:hover {
      background-color: #D97706;
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #F4F7F6;
    }
    ::-webkit-scrollbar-thumb {
      background: #CBD5E1;
      border-radius: 9999px;
    }

    /* Print Media Query untuk Cetak/PDF Kartu Hasil */
    @media print {
      body * {
        visibility: hidden;
      }
      #printable-result-card, #printable-result-card * {
        visibility: visible;
      }
      #printable-result-card {
        position: fixed;
        left: 0;
        top: 0;
        width: 100%;
        box-shadow: none !important;
        border: 1px solid #D1D5DB !important;
        margin: 0 !important;
        padding: 24px !important;
      }
      .no-print {
        display: none !important;
      }
    }
  </style>
</head>
<body class="min-h-screen flex flex-col selection:bg-primary-100 selection:text-primary-dark">

  <!-- Toast / Snackbar Notification (Pengganti alert) -->
  <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 max-w-sm w-full pointer-events-none px-4 sm:px-0"></div>

  <!-- Custom Confirm Modal (Pengganti confirm) -->
  <div id="confirm-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/50 backdrop-blur-xs p-4">
    <div class="m3-card max-w-md w-full p-6 fade-in">
      <div class="flex items-center gap-3 text-amber-600 mb-3">
        <div class="p-2.5 bg-amber-50 rounded-full">
          <i data-lucide="alert-triangle" class="w-6 h-6"></i>
        </div>
        <h3 id="confirm-title" class="text-lg font-bold text-ink">Konfirmasi Tindakan</h3>
      </div>
      <p id="confirm-message" class="text-sm text-ink-muted mb-6 leading-relaxed">Apakah Anda yakin ingin melanjutkan tindakan ini?</p>
      <div class="flex justify-end gap-3">
        <button id="confirm-cancel-btn" class="px-5 py-2.5 rounded-full text-sm font-medium text-ink-muted hover:bg-gray-100 transition">Batal</button>
        <button id="confirm-ok-btn" class="px-5 py-2.5 rounded-full text-sm font-semibold bg-red-600 text-white hover:bg-red-700 transition">Ya, Lanjutkan</button>
      </div>
    </div>
  </div>

  <!-- Top Navigation Bar (Material Design 3) -->
  <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-gray-200/80 no-print">
    <div class="max-w-6xl mx-auto px-4 sm:px-6">
      <div class="flex items-center justify-between h-16">
        <!-- Brand Logo -->
        <button onclick="navigate('home')" class="flex items-center gap-2.5 text-left group focus:outline-none">
          <div class="w-10 h-10 rounded-2xl bg-primary flex items-center justify-center text-white shadow-sm group-hover:scale-105 transition">
            <i data-lucide="compass" class="w-5 h-5"></i>
          </div>
          <div>
            <span class="font-bold text-base sm:text-lg tracking-tight text-ink block leading-none">Deteksi Karier</span>
            <span class="text-[11px] font-medium text-primary tracking-wide">SMK • Trait & Factor</span>
          </div>
        </button>

        <!-- Desktop Menu -->
        <nav class="hidden lg:flex items-center gap-1" id="desktop-nav">
          <button onclick="navigate('home')" data-nav="home" class="nav-link px-3.5 py-2 rounded-full text-sm font-medium transition">Beranda</button>
          <button onclick="navigate('bio')" data-nav="test" class="nav-link px-3.5 py-2 rounded-full text-sm font-medium transition">Tes Minat</button>
          <button onclick="navigate('learning-style')" data-nav="learning-style" class="nav-link px-3.5 py-2 rounded-full text-sm font-medium transition">Tes Gaya Belajar</button>
          <button onclick="navigate('psychotest')" data-nav="psychotest" class="nav-link px-3.5 py-2 rounded-full text-sm font-medium transition">Psikotes</button>
          <button onclick="navigate('theory')" data-nav="theory" class="nav-link px-3.5 py-2 rounded-full text-sm font-medium transition">Teori</button>
          <button onclick="navigate('profile')" data-nav="profile" class="nav-link px-3.5 py-2 rounded-full text-sm font-medium transition">Profil</button>
          <button onclick="navigate('about')" data-nav="about" class="nav-link px-3.5 py-2 rounded-full text-sm font-medium transition">Tentang</button>
        </nav>

        <!-- Right Status & Admin Action -->
        <div class="flex items-center gap-2">
          <!-- Status Online/Offline & Sync Pill -->
          <button onclick="manualSync()" id="sync-status-btn" title="Klik untuk sinkronisasi data" class="flex items-center gap-1.5 px-3 py-1.5 rounded-full text-xs font-medium border transition">
            <span id="status-dot" class="w-2 h-2 rounded-full bg-emerald-500"></span>
            <span id="status-text" class="hidden sm:inline">Online</span>
            <span id="pending-badge" class="hidden bg-secondary text-white text-[10px] font-bold px-1.5 py-0.2 rounded-full">0</span>
          </button>

          <!-- Tombol Admin -->
          <button onclick="navigate('admin')" data-nav="admin" class="nav-link flex items-center gap-1.5 px-3.5 py-2 rounded-full text-xs sm:text-sm font-semibold bg-gray-100 hover:bg-gray-200 text-ink transition">
            <i data-lucide="shield-check" class="w-4 h-4 text-primary"></i>
            <span class="hidden sm:inline">Admin</span>
          </button>

          <!-- Mobile Hamburger -->
          <button onclick="toggleMobileMenu()" class="lg:hidden p-2 rounded-xl text-ink hover:bg-gray-100 focus:outline-none" aria-label="Buka Menu">
            <i data-lucide="menu" id="mobile-menu-icon" class="w-6 h-6"></i>
          </button>
        </div>
      </div>
    </div>

    <!-- Mobile Navigation Drawer -->
    <div id="mobile-menu" class="hidden lg:hidden bg-white border-b border-gray-200 px-4 pt-2 pb-4 space-y-1 shadow-lg">
      <button onclick="navigate('home'); toggleMobileMenu()" data-nav="home" class="mobile-nav-link w-full text-left px-4 py-2.5 rounded-xl text-sm font-medium flex items-center gap-3">
        <i data-lucide="home" class="w-4 h-4"></i> Beranda
      </button>
      <button onclick="navigate('bio'); toggleMobileMenu()" data-nav="test" class="mobile-nav-link w-full text-left px-4 py-2.5 rounded-xl text-sm font-medium flex items-center gap-3">
        <i data-lucide="clipboard-check" class="w-4 h-4"></i> Tes Minat (Deteksi Karier)
      </button>
      <button onclick="navigate('learning-style'); toggleMobileMenu()" data-nav="learning-style" class="mobile-nav-link w-full text-left px-4 py-2.5 rounded-xl text-sm font-medium flex items-center gap-3">
        <i data-lucide="sparkles" class="w-4 h-4"></i> Tes Gaya Belajar
      </button>
      <button onclick="navigate('psychotest'); toggleMobileMenu()" data-nav="psychotest" class="mobile-nav-link w-full text-left px-4 py-2.5 rounded-xl text-sm font-medium flex items-center gap-3">
        <i data-lucide="brain" class="w-4 h-4"></i> Psikotes (Minat RIASEC)
      </button>
      <button onclick="navigate('theory'); toggleMobileMenu()" data-nav="theory" class="mobile-nav-link w-full text-left px-4 py-2.5 rounded-xl text-sm font-medium flex items-center gap-3">
        <i data-lucide="book-open" class="w-4 h-4"></i> Teori Trait & Factor
      </button>
      <button onclick="navigate('profile'); toggleMobileMenu()" data-nav="profile" class="mobile-nav-link w-full text-left px-4 py-2.5 rounded-xl text-sm font-medium flex items-center gap-3">
        <i data-lucide="user" class="w-4 h-4"></i> Profil & Riwayat
      </button>
      <button onclick="navigate('about'); toggleMobileMenu()" data-nav="about" class="mobile-nav-link w-full text-left px-4 py-2.5 rounded-xl text-sm font-medium flex items-center gap-3">
        <i data-lucide="info" class="w-4 h-4"></i> Tentang Aplikasi
      </button>
    </div>
  </header>

  <!-- Main Content Container (SPA Views) -->
  <main class="flex-1 max-w-5xl w-full mx-auto px-4 sm:px-6 py-6 sm:py-10">

    <!-- ==================== VIEW 1: BERANDA (HOME) ==================== -->
    <section id="view-home" class="spa-view fade-in space-y-8">
      <!-- Hero Card -->
      <div class="m3-card p-6 sm:p-10 relative overflow-hidden">
        <div class="absolute -right-16 -top-16 w-64 h-64 bg-primary-50 rounded-full opacity-70 pointer-events-none"></div>
        <div class="absolute -left-12 -bottom-16 w-48 h-48 bg-secondary-50 rounded-full opacity-70 pointer-events-none"></div>

        <div class="relative z-10 grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
          <div class="lg:col-span-7 space-y-5">
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-primary-50 text-primary text-xs font-semibold">
              <i data-lucide="graduation-cap" class="w-4 h-4"></i>
              <span>Bimbingan & Konseling Siswa SMK (Kelas X–XII)</span>
            </div>

            <h1 class="text-3xl sm:text-4xl lg:text-[42px] font-extrabold text-ink leading-tight tracking-tight">
              Deteksi Karier <span class="text-primary">Setelah SMK</span>
            </h1>

            <p class="text-ink-muted text-base sm:text-lg leading-relaxed">
              Instrumen asesmen berbasis teori <strong>Trait &amp; Factor (Frank Parsons)</strong> untuk mengukur tingkat pemahaman informasi diri, informasi dunia karier, serta kemampuan memadukan keduanya dalam menentukan pilihan <strong>kuliah atau bekerja</strong> setelah lulus SMK.
            </p>

            <div class="flex flex-wrap items-center gap-3 pt-2">
              <button onclick="navigate('bio')" class="m3-btn-primary px-7 py-3.5 font-semibold text-base flex items-center gap-2.5">
                <span>Mulai Tes Sekarang</span>
                <i data-lucide="arrow-right" class="w-5 h-5"></i>
              </button>
              <button onclick="navigate('theory')" class="px-6 py-3.5 rounded-full font-semibold text-sm text-primary bg-primary-50 hover:bg-primary-100 transition flex items-center gap-2">
                <i data-lucide="book-open" class="w-4 h-4"></i>
                <span>Pelajari Teori</span>
              </button>
            </div>

            <div class="flex items-center gap-6 pt-2 text-xs text-ink-muted">
              <span class="flex items-center gap-1.5"><i data-lucide="clock" class="w-4 h-4 text-secondary"></i> ± 5 Menit</span>
              <span class="flex items-center gap-1.5"><i data-lucide="list-checks" class="w-4 h-4 text-primary"></i> 20 Pernyataan</span>
              <span class="flex items-center gap-1.5"><i data-lucide="wifi-off" class="w-4 h-4 text-primary"></i> Siap Offline</span>
            </div>
          </div>

          <!-- Video Pengantar Google Drive -->
          <div class="lg:col-span-5">
            <div class="bg-gray-900 rounded-2xl overflow-hidden shadow-lg border border-gray-200">
              <div class="bg-gray-800 px-4 py-2.5 flex items-center justify-between text-xs text-gray-300">
                <span class="flex items-center gap-2 font-medium">
                  <i data-lucide="play-circle" class="w-4 h-4 text-secondary"></i>
                  Video Pengantar Deteksi Karier
                </span>
                <a href="https://drive.google.com/file/d/1tUpS-FJ9_iRxdNEw-X1R2WQk2aXyAjsI/view?usp=drivesdk" target="_blank" rel="noopener noreferrer" class="text-primary-light hover:underline flex items-center gap-1">
                  <span>Buka Tab Baru</span>
                  <i data-lucide="external-link" class="w-3 h-3"></i>
                </a>
              </div>
              <div class="aspect-video w-full bg-black relative">
                <iframe
                  src="https://drive.google.com/file/d/1tUpS-FJ9_iRxdNEw-X1R2WQk2aXyAjsI/preview"
                  class="w-full h-full border-0"
                  allow="autoplay; fullscreen"
                  title="Video Pengantar Deteksi Karier Setelah SMK">
                </iframe>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- 3 Aspek Utama Trait & Factor -->
      <div>
        <div class="mb-4">
          <h2 class="text-xl font-bold text-ink">3 Aspek Utama yang Diukur</h2>
          <p class="text-sm text-ink-muted">Berdasarkan kerangka pengambilan keputusan karier Frank Parsons</p>
        </div>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-5">
          <!-- Aspek 1: SI -->
          <div class="m3-card p-6 hover:border-primary/40 transition">
            <div class="w-12 h-12 rounded-2xl bg-primary-50 text-primary flex items-center justify-center mb-4">
              <i data-lucide="user-check" class="w-6 h-6"></i>
            </div>
            <div class="flex items-center justify-between mb-1">
              <h3 class="font-bold text-lg text-ink">Informasi Diri (SI)</h3>
              <span class="text-xs font-semibold px-2.5 py-0.5 rounded-full bg-primary-50 text-primary">8 Item</span>
            </div>
            <p class="text-sm text-ink-muted leading-relaxed">
              Pemahaman mendalam mengenai minat, bakat, kebutuhan masa depan, serta kesadaran terhadap peran dan tanggung jawab di keluarga.
            </p>
          </div>

          <!-- Aspek 2: CI -->
          <div class="m3-card p-6 hover:border-secondary/50 transition">
            <div class="w-12 h-12 rounded-2xl bg-secondary-50 text-secondary-dark flex items-center justify-center mb-4">
              <i data-lucide="briefcase" class="w-6 h-6"></i>
            </div>
            <div class="flex items-center justify-between mb-1">
              <h3 class="font-bold text-lg text-ink">Informasi Karier (CI)</h3>
              <span class="text-xs font-semibold px-2.5 py-0.5 rounded-full bg-secondary-50 text-secondary-dark">8 Item</span>
            </div>
            <p class="text-sm text-ink-muted leading-relaxed">
              Pengetahuan tentang peluang dunia kerja, pilihan perguruan tinggi, sumber informasi karier yang valid, dan kesiapan diri sebelum lulus.
            </p>
          </div>

          <!-- Aspek 3: INT -->
          <div class="m3-card p-6 hover:border-primary/40 transition">
            <div class="w-12 h-12 rounded-2xl bg-teal-50 text-teal-700 flex items-center justify-center mb-4">
              <i data-lucide="git-merge" class="w-6 h-6"></i>
            </div>
            <div class="flex items-center justify-between mb-1">
              <h3 class="font-bold text-lg text-ink">Integrasi SI–CI (INT)</h3>
              <span class="text-xs font-semibold px-2.5 py-0.5 rounded-full bg-teal-50 text-teal-700">4 Item</span>
            </div>
            <p class="text-sm text-ink-muted leading-relaxed">
              Kemampuan menalar dan memadukan (<em>true reasoning</em>) potensi serta kondisi diri dengan persyaratan kampus maupun kualifikasi dunia kerja.
            </p>
          </div>
        </div>
      </div>

      <!-- Eksplorasi Tambahan Banner -->
      <div class="m3-card p-6 bg-gradient-to-r from-primary to-primary-dark text-white flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4">
        <div class="space-y-1">
          <h3 class="font-bold text-lg">Lengkapi Eksplorasi Potensi Dirimu</h3>
          <p class="text-sm text-teal-100">Coba juga mini-asesmen Gaya Belajar dan Psikotes Minat RIASEC sebagai referensi pendukung.</p>
        </div>
        <div class="flex flex-wrap gap-2.5 shrink-0">
          <button onclick="navigate('learning-style')" class="px-4 py-2.5 rounded-full bg-white/15 hover:bg-white/25 text-white text-xs sm:text-sm font-semibold transition">
            Tes Gaya Belajar
          </button>
          <button onclick="navigate('psychotest')" class="px-4 py-2.5 rounded-full bg-secondary hover:bg-secondary-dark text-white text-xs sm:text-sm font-semibold transition shadow-sm">
            Psikotes RIASEC
          </button>
        </div>
      </div>
    </section>

    <!-- ==================== VIEW 2: FORMULIR BIO ==================== -->
    <section id="view-bio" class="spa-view hidden fade-in max-w-xl mx-auto">
      <div class="m3-card p-6 sm:p-8">
        <div class="flex items-center gap-3 mb-6">
          <div class="w-11 h-11 rounded-2xl bg-primary-50 text-primary flex items-center justify-center">
            <i data-lucide="user-plus" class="w-6 h-6"></i>
          </div>
          <div>
            <h2 class="text-xl sm:text-2xl font-bold text-ink">Identitas Peserta Tes</h2>
            <p class="text-xs sm:text-sm text-ink-muted">Lengkapi seluruh data diri sebelum memulai 20 pernyataan tes.</p>
          </div>
        </div>

        <form id="bio-form" onsubmit="handleBioSubmit(event)" class="space-y-4" novalidate>
          <div>
            <label for="bio-nama" class="block text-sm font-semibold text-ink mb-1.5">Nama Lengkap <span class="text-red-500">*</span></label>
            <input type="text" id="bio-nama" required placeholder="Contoh: Ahmad Fauzi Pratama"
              class="w-full px-4 py-3 rounded-2xl border border-gray-300 focus:border-primary focus:ring-2 focus:ring-primary/20 outline-none text-sm transition" />
            <p id="err-nama" class="text-xs text-red-500 mt-1 hidden">Nama lengkap wajib diisi.</p>
          </div>

          <div>
            <label for="bio-sekolah" class="block text-sm font-semibold text-ink mb-1.5">Asal Sekolah (SMK) <span class="text-red-500">*</span></label>
            <input type="text" id="bio-sekolah" required placeholder="Contoh: SMK Negeri 1 Klaten"
              class="w-full px-4 py-3 rounded-2xl border border-gray-300 focus:border-primary focus:ring-2 focus:ring-primary/20 outline-none text-sm transition" />
            <p id="err-sekolah" class="text-xs text-red-500 mt-1 hidden">Asal sekolah wajib diisi.</p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div>
              <label for="bio-kelas" class="block text-sm font-semibold text-ink mb-1.5">Kelas <span class="text-red-500">*</span></label>
              <select id="bio-kelas" required
                class="w-full px-4 py-3 rounded-2xl border border-gray-300 focus:border-primary focus:ring-2 focus:ring-primary/20 outline-none text-sm bg-white transition">
                <option value="">-- Pilih Kelas --</option>
                <option value="X">Kelas X</option>
                <option value="XI">Kelas XI</option>
                <option value="XII">Kelas XII</option>
              </select>
              <p id="err-kelas" class="text-xs text-red-500 mt-1 hidden">Silakan pilih kelas.</p>
            </div>

            <div>
              <label for="bio-jurusan" class="block text-sm font-semibold text-ink mb-1.5">Jurusan / Kompetensi Keahlian <span class="text-red-500">*</span></label>
              <input type="text" id="bio-jurusan" required placeholder="Contoh: TKJ / Akuntansi / TKR"
                class="w-full px-4 py-3 rounded-2xl border border-gray-300 focus:border-primary focus:ring-2 focus:ring-primary/20 outline-none text-sm transition" />
              <p id="err-jurusan" class="text-xs text-red-500 mt-1 hidden">Jurusan wajib diisi.</p>
            </div>
          </div>

          <div class="bg-primary-50/70 rounded-2xl p-4 text-xs text-primary-dark flex items-start gap-2.5 mt-2">
            <i data-lucide="shield" class="w-4 h-4 shrink-0 mt-0.5"></i>
            <span>Data Anda disimpan secara lokal di perangkat ini dan akan disinkronkan secara aman untuk keperluan evaluasi layanan Bimbingan Konseling.</span>
          </div>

          <div class="flex items-center justify-between pt-4 gap-3">
            <button type="button" onclick="navigate('home')" class="px-5 py-3 rounded-full text-sm font-semibold text-ink-muted hover:bg-gray-100 transition">
              Batal
            </button>
            <button type="submit" class="m3-btn-primary px-7 py-3 text-sm font-semibold flex items-center gap-2">
              <span>Lanjut ke Soal Tes</span>
              <i data-lucide="arrow-right" class="w-4 h-4"></i>
            </button>
          </div>
        </form>
      </div>
    </section>

    <!-- ==================== VIEW 3: HALAMAN TES (KUIS 20 ITEM) ==================== -->
    <section id="view-quiz" class="spa-view hidden fade-in max-w-2xl mx-auto">
      <div class="m3-card p-6 sm:p-8">
        <!-- Header Progres -->
        <div class="mb-6">
          <div class="flex items-center justify-between text-xs sm:text-sm font-semibold mb-2">
            <span id="quiz-progress-label" class="text-primary">Pernyataan 1 dari 20</span>
            <span id="quiz-percent-label" class="text-ink-muted">5%</span>
          </div>
          <div class="w-full h-2.5 bg-gray-100 rounded-full overflow-hidden">
            <div id="quiz-progress-bar" class="h-full bg-primary rounded-full transition-all duration-300" style="width: 5%"></div>
          </div>
        </div>

        <!-- Identitas Singkat Peserta -->
        <div class="flex items-center justify-between text-xs text-ink-muted bg-gray-50 px-3.5 py-2 rounded-xl mb-6">
          <span id="quiz-student-info" class="font-medium truncate">Peserta: -</span>
          <span id="quiz-aspect-badge" class="px-2 py-0.5 rounded-md bg-white border border-gray-200 text-[11px] font-semibold text-primary shrink-0">Aspek SI</span>
        </div>

        <!-- Teks Pernyataan -->
        <div class="min-h-[110px] flex items-center mb-6">
          <h2 id="quiz-question-text" class="text-lg sm:text-2xl font-bold text-ink leading-snug">
            Memuat pernyataan...
          </h2>
        </div>

        <!-- 4 Opsi Jawaban Skala Likert -->
        <div id="quiz-options" class="space-y-3 mb-8">
          <!-- Dirender dinamis oleh JS -->
        </div>

        <!-- Tombol Navigasi Soal -->
        <div class="flex items-center justify-between pt-4 border-t border-gray-100">
          <button type="button" id="quiz-prev-btn" onclick="prevQuestion()" class="px-5 py-3 rounded-full text-sm font-semibold text-ink bg-gray-100 hover:bg-gray-200 disabled:opacity-40 disabled:cursor-not-allowed transition flex items-center gap-2">
            <i data-lucide="arrow-left" class="w-4 h-4"></i>
            <span>Kembali</span>
          </button>

          <button type="button" id="quiz-next-btn" onclick="nextQuestion()" disabled class="m3-btn-primary px-7 py-3 text-sm font-semibold flex items-center gap-2">
            <span id="quiz-next-label">Lanjut</span>
            <i data-lucide="arrow-right" id="quiz-next-icon" class="w-4 h-4"></i>
          </button>
        </div>
      </div>
    </section>

    <!-- ==================== VIEW 4: HALAMAN HASIL (KARTU SKORING) ==================== -->
    <section id="view-result" class="spa-view hidden fade-in max-w-3xl mx-auto space-y-6">
      <!-- Kartu Skoring yang Dapat Diunduh & Dicetak -->
      <div id="printable-result-card" class="m3-card p-6 sm:p-9 bg-white relative overflow-hidden">
        <!-- Header Kartu -->
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 pb-6 border-b border-gray-100">
          <div class="flex items-center gap-3">
            <div class="w-11 h-11 rounded-2xl bg-primary text-white flex items-center justify-center shrink-0">
              <i data-lucide="award" class="w-6 h-6"></i>
            </div>
            <div>
              <span class="text-xs font-bold uppercase tracking-wider text-primary">Laporan Hasil Deteksi Karier</span>
              <h2 class="text-xl font-extrabold text-ink">Teori Trait &amp; Factor (Frank Parsons)</h2>
            </div>
          </div>
          <div class="text-left sm:text-right text-xs text-ink-muted">
            <div class="font-semibold text-ink" id="res-date">-</div>
            <div>ID: <span id="res-id" class="font-mono">-</span></div>
          </div>
        </div>

        <!-- Biodata & Skor Utama -->
        <div class="grid grid-cols-1 md:grid-cols-12 gap-6 py-6 border-b border-gray-100 items-center">
          <div class="md:col-span-7 space-y-2">
            <div class="text-xs text-ink-muted uppercase tracking-wider font-semibold">Identitas Siswa</div>
            <h3 id="res-nama" class="text-2xl font-bold text-ink">-</h3>
            <div class="flex flex-wrap gap-2 text-sm text-ink-muted">
              <span class="inline-flex items-center gap-1.5 bg-gray-50 px-3 py-1 rounded-full border border-gray-200/70">
                <i data-lucide="school" class="w-3.5 h-3.5 text-primary"></i>
                <span id="res-sekolah">-</span>
              </span>
              <span class="inline-flex items-center gap-1.5 bg-gray-50 px-3 py-1 rounded-full border border-gray-200/70">
                <i data-lucide="layers" class="w-3.5 h-3.5 text-secondary"></i>
                <span id="res-kelas-jurusan">-</span>
              </span>
            </div>
          </div>

          <!-- Persentase Besar & Badge Kategori -->
          <div class="md:col-span-5 bg-primary-50/70 rounded-3xl p-5 text-center border border-primary/15">
            <div class="text-xs font-semibold text-primary uppercase tracking-wider mb-1">Skor Kesiapan Karier</div>
            <div class="text-4xl sm:text-5xl font-black text-primary tracking-tight" id="res-percentage">0%</div>
            <div class="text-xs text-ink-muted mt-1 mb-2.5">Total Skor: <strong id="res-total-raw">0</strong> / 80</div>
            <span id="res-category-badge" class="inline-block px-4 py-1.5 rounded-full text-xs font-bold bg-primary text-white">
              Kategori
            </span>
          </div>
        </div>

        <!-- Interpretasi Kategori -->
        <div class="py-4 px-5 rounded-2xl bg-gray-50 border border-gray-200/60 my-6 flex items-start gap-3">
          <i data-lucide="sparkles" class="w-5 h-5 text-secondary shrink-0 mt-0.5"></i>
          <div>
            <div class="text-xs font-bold uppercase tracking-wider text-ink-muted">Interpretasi Umum</div>
            <p id="res-interpretation" class="text-sm font-medium text-ink mt-0.5">-</p>
          </div>
        </div>

        <!-- 3 Progress Bar Skor per Aspek -->
        <div class="space-y-4 mb-6">
          <h4 class="text-sm font-bold text-ink uppercase tracking-wider">Rincian Skor Per Aspek</h4>

          <!-- Bar SI -->
          <div class="space-y-1.5">
            <div class="flex justify-between text-sm">
              <span class="font-semibold text-ink">1. Informasi Diri (Self-Information / SI)</span>
              <span class="font-bold text-primary"><span id="res-si-score">0</span>/32 (<span id="res-si-pct">0%</span>)</span>
            </div>
            <div class="w-full h-3 bg-gray-100 rounded-full overflow-hidden">
              <div id="res-si-bar" class="h-full bg-primary rounded-full transition-all duration-500" style="width: 0%"></div>
            </div>
          </div>

          <!-- Bar CI -->
          <div class="space-y-1.5">
            <div class="flex justify-between text-sm">
              <span class="font-semibold text-ink">2. Informasi Karier (Career Information / CI)</span>
              <span class="font-bold text-secondary-dark"><span id="res-ci-score">0</span>/32 (<span id="res-ci-pct">0%</span>)</span>
            </div>
            <div class="w-full h-3 bg-gray-100 rounded-full overflow-hidden">
              <div id="res-ci-bar" class="h-full bg-secondary rounded-full transition-all duration-500" style="width: 0%"></div>
            </div>
          </div>

          <!-- Bar INT -->
          <div class="space-y-1.5">
            <div class="flex justify-between text-sm">
              <span class="font-semibold text-ink">3. Integrasi SI–CI (True Reasoning / INT)</span>
              <span class="font-bold text-teal-700"><span id="res-int-score">0</span>/16 (<span id="res-int-pct">0%</span>)</span>
            </div>
            <div class="w-full h-3 bg-gray-100 rounded-full overflow-hidden">
              <div id="res-int-bar" class="h-full bg-teal-600 rounded-full transition-all duration-500" style="width: 0%"></div>
            </div>
          </div>
        </div>

        <!-- Kotak Rekomendasi Otomatis (2 Aspek Terendah) -->
        <div class="rounded-2xl bg-amber-50/80 border border-amber-200/80 p-5">
          <div class="flex items-center gap-2 text-amber-800 font-bold text-sm mb-2.5">
            <i data-lucide="lightbulb" class="w-5 h-5 text-secondary"></i>
            <span>Rekomendasi Pengembangan Prioritas (2 Aspek Terendah)</span>
          </div>
          <ul id="res-recommendations" class="space-y-2.5 text-sm text-ink leading-relaxed">
            <!-- Dirender oleh JS -->
          </ul>
        </div>
      </div>

      <!-- Tombol Aksi Hasil (Non-Print) -->
      <div class="flex flex-wrap items-center justify-center gap-3 no-print">
        <button onclick="downloadResultPNG()" id="btn-download-png" class="m3-btn-primary px-6 py-3.5 text-sm font-semibold flex items-center gap-2">
          <i data-lucide="image-down" class="w-4 h-4"></i>
          <span>Unduh Kartu (.png)</span>
        </button>
        <button onclick="window.print()" class="m3-btn-secondary px-6 py-3.5 text-sm font-semibold flex items-center gap-2 shadow-sm">
          <i data-lucide="printer" class="w-4 h-4"></i>
          <span>Cetak / Simpan PDF</span>
        </button>
        <button onclick="navigate('home')" class="px-6 py-3.5 rounded-full bg-white border border-gray-300 hover:bg-gray-50 text-ink text-sm font-semibold flex items-center gap-2 transition">
          <i data-lucide="home" class="w-4 h-4"></i>
          <span>Kembali ke Beranda</span>
        </button>
      </div>
    </section>

    <!-- ==================== VIEW 5: TEORI TRAIT & FACTOR ==================== -->
    <section id="view-theory" class="spa-view hidden fade-in space-y-6">
      <div class="m3-card p-6 sm:p-8 space-y-5">
        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-primary-50 text-primary text-xs font-bold">
          <i data-lucide="book-open" class="w-4 h-4"></i>
          <span>Landasan Konseptual</span>
        </div>
        <h2 class="text-2xl sm:text-3xl font-extrabold text-ink">Teori Konseling Karier Trait &amp; Factor</h2>
        <p class="text-ink-muted leading-relaxed">
          Dikembangkan oleh <strong>Frank Parsons (1909)</strong> dalam karyanya <em>Choosing a Vocation</em>, teori Trait &amp; Factor menekankan bahwa pemilihan karier yang tepat terjadi ketika individu mampu mencocokkan karakteristik dirinya (<em>traits</em>) dengan tuntutan serta peluang dunia kerja atau pendidikan lanjutan (<em>factors</em>).
        </p>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-4 pt-2">
          <div class="p-5 rounded-2xl bg-primary-50/60 border border-primary/15 space-y-2">
            <span class="text-xs font-extrabold text-primary uppercase">Langkah 1</span>
            <h3 class="font-bold text-ink text-base">Pemahaman Diri (Self-Understanding)</h3>
            <p class="text-xs sm:text-sm text-ink-muted leading-relaxed">
              Mengenali secara objektif minat, bakat, kemampuan akademik/praktik, nilai kehidupan, serta kondisi dan tanggung jawab keluarga.
            </p>
          </div>
          <div class="p-5 rounded-2xl bg-secondary-50/70 border border-secondary/20 space-y-2">
            <span class="text-xs font-extrabold text-secondary-dark uppercase">Langkah 2</span>
            <h3 class="font-bold text-ink text-base">Informasi Karier (Career Information)</h3>
            <p class="text-xs sm:text-sm text-ink-muted leading-relaxed">
              Mengumpulkan informasi akurat mengenai syarat masuk perguruan tinggi, kualifikasi lowongan kerja, prospek industri, dan jalur pengembangan diri.
            </p>
          </div>
          <div class="p-5 rounded-2xl bg-teal-50/70 border border-teal-200/70 space-y-2">
            <span class="text-xs font-extrabold text-teal-800 uppercase">Langkah 3</span>
            <h3 class="font-bold text-ink text-base">Penalaran Nyata (True Reasoning)</h3>
            <p class="text-xs sm:text-sm text-ink-muted leading-relaxed">
              Memadukan dan menimbang kesesuaian antara potensi diri dengan syarat karier sehingga keputusan kuliah atau bekerja diambil secara rasional.
            </p>
          </div>
        </div>
      </div>

      <!-- Tabel Rubrik & Kategori Penilaian -->
      <div class="m3-card p-6 sm:p-8 space-y-4">
        <h3 class="text-lg font-bold text-ink">Skala &amp; Kategori Penilaian Deteksi Karier</h3>
        <p class="text-sm text-ink-muted">
          Instrumen terdiri dari 20 pernyataan dengan skala Likert 1–4 (Skor Total 20–80). Berikut klasifikasi hasil persentase skor:
        </p>
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse text-sm">
            <thead>
              <tr class="bg-gray-50 border-b border-gray-200 text-ink font-bold">
                <th class="py-3 px-4 rounded-tl-xl">Rentang Persentase</th>
                <th class="py-3 px-4">Kategori</th>
                <th class="py-3 px-4 rounded-tr-xl">Interpretasi &amp; Tindak Lanjut</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-gray-100">
              <tr>
                <td class="py-3.5 px-4 font-bold text-primary whitespace-nowrap">&ge; 81,25%</td>
                <td class="py-3.5 px-4"><span class="px-3 py-1 rounded-full text-xs font-bold bg-emerald-100 text-emerald-800">Sangat Baik</span></td>
                <td class="py-3.5 px-4 text-ink-muted">Pemahaman sangat matang; susun langkah konkret menuju pilihan kuliah atau kerja.</td>
              </tr>
              <tr>
                <td class="py-3.5 px-4 font-bold text-teal-700 whitespace-nowrap">62,5% – 81,24%</td>
                <td class="py-3.5 px-4"><span class="px-3 py-1 rounded-full text-xs font-bold bg-teal-100 text-teal-800">Baik</span></td>
                <td class="py-3.5 px-4 text-ink-muted">Pemahaman baik; lengkapi aspek yang masih lemah agar keputusan semakin mantap.</td>
              </tr>
              <tr>
                <td class="py-3.5 px-4 font-bold text-amber-600 whitespace-nowrap">43,75% – 62,49%</td>
                <td class="py-3.5 px-4"><span class="px-3 py-1 rounded-full text-xs font-bold bg-amber-100 text-amber-800">Cukup</span></td>
                <td class="py-3.5 px-4 text-ink-muted">Perlu eksplorasi diri dan informasi karier lebih aktif sebelum menentukan pilihan.</td>
              </tr>
              <tr>
                <td class="py-3.5 px-4 font-bold text-red-600 whitespace-nowrap">&lt; 43,75%</td>
                <td class="py-3.5 px-4"><span class="px-3 py-1 rounded-full text-xs font-bold bg-red-100 text-red-800">Perlu Dikembangkan</span></td>
                <td class="py-3.5 px-4 text-ink-muted">Perlu pendampingan intensif bersama Guru BK, dimulai dari mengenali minat dasar.</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- ==================== VIEW 6: TES GAYA BELAJAR (MINI ASESMEN) ==================== -->
    <section id="view-learning-style" class="spa-view hidden fade-in max-w-2xl mx-auto space-y-6">
      <div class="m3-card p-6 sm:p-8">
        <div class="flex items-center gap-3 mb-4">
          <div class="w-11 h-11 rounded-2xl bg-secondary-50 text-secondary-dark flex items-center justify-center">
            <i data-lucide="sparkles" class="w-6 h-6"></i>
          </div>
          <div>
            <h2 class="text-xl sm:text-2xl font-bold text-ink">Tes Gaya Belajar VAK</h2>
            <p class="text-xs sm:text-sm text-ink-muted">Kenali cara belajarmu yang paling efektif untuk persiapan kuliah maupun pelatihan kerja.</p>
          </div>
        </div>

        <form id="vak-form" onsubmit="evaluateVAK(event)" class="space-y-5 mt-6">
          <div id="vak-questions-container" class="space-y-5">
            <!-- Dirender oleh JS -->
          </div>
          <div class="pt-2 flex justify-end">
            <button type="submit" class="m3-btn-primary px-7 py-3 text-sm font-semibold flex items-center gap-2">
              <span>Analisis Gaya Belajar</span>
              <i data-lucide="check-circle" class="w-4 h-4"></i>
            </button>
          </div>
        </form>

        <!-- Hasil Gaya Belajar -->
        <div id="vak-result-box" class="hidden mt-6 p-5 rounded-2xl bg-primary-50 border border-primary/20 space-y-2 fade-in">
          <div class="text-xs font-bold uppercase text-primary">Gaya Belajar Dominan Kamu</div>
          <h3 id="vak-result-title" class="text-xl font-extrabold text-ink">-</h3>
          <p id="vak-result-desc" class="text-sm text-ink-muted leading-relaxed">-</p>
        </div>
      </div>
    </section>

    <!-- ==================== VIEW 7: PSIKOTES RIASEC (MINI ASESMEN) ==================== -->
    <section id="view-psychotest" class="spa-view hidden fade-in max-w-2xl mx-auto space-y-6">
      <div class="m3-card p-6 sm:p-8">
        <div class="flex items-center gap-3 mb-4">
          <div class="w-11 h-11 rounded-2xl bg-primary-50 text-primary flex items-center justify-center">
            <i data-lucide="brain" class="w-6 h-6"></i>
          </div>
          <div>
            <h2 class="text-xl sm:text-2xl font-bold text-ink">Psikotes Minat Karier (RIASEC)</h2>
            <p class="text-xs sm:text-sm text-ink-muted">Pilih aktivitas yang paling menggambarkan dirimu untuk mengetahui tipe lingkungan kerja/jurusan.</p>
          </div>
        </div>

        <form id="riasec-form" onsubmit="evaluateRIASEC(event)" class="space-y-4 mt-6">
          <div id="riasec-questions-container" class="space-y-3">
            <!-- Dirender oleh JS -->
          </div>
          <div class="pt-3 flex justify-end">
            <button type="submit" class="m3-btn-primary px-7 py-3 text-sm font-semibold flex items-center gap-2">
              <span>Lihat Tipe Kepribadian Karier</span>
              <i data-lucide="compass" class="w-4 h-4"></i>
            </button>
          </div>
        </form>

        <div id="riasec-result-box" class="hidden mt-6 p-5 rounded-2xl bg-secondary-50 border border-secondary/30 space-y-2 fade-in">
          <div class="text-xs font-bold uppercase text-secondary-dark">Tipe Minat Karier Utama</div>
          <h3 id="riasec-result-title" class="text-xl font-extrabold text-ink">-</h3>
          <p id="riasec-result-desc" class="text-sm text-ink-muted leading-relaxed">-</p>
        </div>
      </div>
    </section>

    <!-- ==================== VIEW 8: PROFIL & RIWAYAT TES ==================== -->
    <section id="view-profile" class="spa-view hidden fade-in space-y-6">
      <div class="m3-card p-6 sm:p-8">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-6">
          <div class="flex items-center gap-3">
            <div class="w-12 h-12 rounded-2xl bg-primary-50 text-primary flex items-center justify-center">
              <i data-lucide="history" class="w-6 h-6"></i>
            </div>
            <div>
              <h2 class="text-xl sm:text-2xl font-bold text-ink">Profil &amp; Riwayat Tes Perangkat</h2>
              <p class="text-xs sm:text-sm text-ink-muted">Daftar hasil deteksi karier yang tersimpan secara lokal di browser ini.</p>
            </div>
          </div>
          <button onclick="navigate('bio')" class="m3-btn-primary px-5 py-2.5 text-xs sm:text-sm font-semibold self-start sm:self-auto">
            + Tes Baru
          </button>
        </div>

        <div id="profile-history-list" class="space-y-3">
          <!-- Dirender oleh JS -->
        </div>
      </div>
    </section>

    <!-- ==================== VIEW 9: TENTANG APLIKASI ==================== -->
    <section id="view-about" class="spa-view hidden fade-in max-w-3xl mx-auto">
      <div class="m3-card p-6 sm:p-8 space-y-6">
        <div class="flex items-center gap-3">
          <div class="w-12 h-12 rounded-2xl bg-primary text-white flex items-center justify-center">
            <i data-lucide="compass" class="w-6 h-6"></i>
          </div>
          <div>
            <h2 class="text-2xl font-extrabold text-ink">Tentang Aplikasi</h2>
            <p class="text-xs text-primary font-semibold">Deteksi Karier Setelah SMK • Versi 1.0.0</p>
          </div>
        </div>

        <p class="text-sm sm:text-base text-ink-muted leading-relaxed">
          Aplikasi <strong>Deteksi Karier Setelah SMK</strong> dirancang sebagai media asesmen digital Bimbingan dan Konseling (BK) untuk membantu peserta didik kelas X, XI, dan XII dalam memetakan kesiapan pengambilan keputusan karier pasca-kelulusan—baik melanjutkan studi ke perguruan tinggi maupun memasuki dunia kerja/wirausaha.
        </p>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div class="p-4 rounded-2xl bg-gray-50 border border-gray-200/70 space-y-1">
            <div class="text-xs font-bold text-primary uppercase">Arsitektur Hybrid Offline-First</div>
            <p class="text-xs sm:text-sm text-ink-muted">
              Bekerja 100% tanpa koneksi internet menggunakan penyimpanan <code>localStorage</code> dan otomatis menyinkronkan data tertunda ke Google Sheets saat jaringan kembali aktif.
            </p>
          </div>
          <div class="p-4 rounded-2xl bg-gray-50 border border-gray-200/70 space-y-1">
            <div class="text-xs font-bold text-secondary-dark uppercase">Pengembang &amp; Layanan BK</div>
            <p class="text-xs sm:text-sm text-ink-muted">
              Dikembangkan untuk mendukung layanan peminatan dan perencanaan karier individual siswa SMK berbasis pendekatan ilmiah <em>Trait &amp; Factor</em>.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== VIEW 10: ADMIN DASHBOARD ==================== -->
    <section id="view-admin" class="spa-view hidden fade-in space-y-6">
      <!-- Panel Login PIN Admin -->
      <div id="admin-login-box" class="m3-card p-6 sm:p-8 max-w-md mx-auto text-center space-y-5">
        <div class="w-14 h-14 rounded-2xl bg-primary-50 text-primary flex items-center justify-center mx-auto">
          <i data-lucide="lock" class="w-7 h-7"></i>
        </div>
        <div>
          <h2 class="text-xl font-bold text-ink">Akses Dashboard Admin / Guru BK</h2>
          <p class="text-xs sm:text-sm text-ink-muted mt-1">Masukkan 6 digit PIN keamanan untuk mengelola data responden.</p>
        </div>
        <form onsubmit="handleAdminLogin(event)" class="space-y-4">
          <input type="password" id="admin-pin-input" maxlength="10" placeholder="••••••" required
            class="w-full text-center tracking-[0.5em] text-xl font-bold px-4 py-3 rounded-2xl border border-gray-300 focus:border-primary focus:ring-2 focus:ring-primary/20 outline-none" />
          <p class="text-xs text-ink-muted bg-amber-50 text-amber-800 py-2 px-3 rounded-xl">
            Petunjuk pengujian: PIN default adalah <strong>123456</strong>
          </p>
          <button type="submit" class="m3-btn-primary w-full py-3 text-sm font-semibold">
            Masuk ke Dashboard
          </button>
        </form>
      </div>

      <!-- Konten Dashboard Admin (Setelah Login) -->
      <div id="admin-dashboard-box" class="hidden space-y-6">
        <!-- Header Admin -->
        <div class="m3-card p-6 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
          <div>
            <h2 class="text-xl sm:text-2xl font-extrabold text-ink">Dashboard Konselor &amp; Admin</h2>
            <p class="text-xs sm:text-sm text-ink-muted">Rekapitulasi data asesmen siswa, sinkronisasi cloud, dan ekspor laporan.</p>
          </div>
          <div class="flex flex-wrap items-center gap-2.5">
            <button onclick="loadDemoData()" class="px-4 py-2.5 rounded-full text-xs font-semibold bg-primary-50 text-primary hover:bg-primary-100 transition flex items-center gap-1.5">
              <i data-lucide="database" class="w-3.5 h-3.5"></i>
              <span>Muat Data Demo</span>
            </button>
            <button onclick="exportToExcel()" class="m3-btn-primary px-5 py-2.5 text-xs font-semibold flex items-center gap-1.5">
              <i data-lucide="file-spreadsheet" class="w-4 h-4"></i>
              <span>Ekspor Excel (.xlsx)</span>
            </button>
            <button onclick="logoutAdmin()" class="px-4 py-2.5 rounded-full text-xs font-semibold bg-gray-100 hover:bg-gray-200 text-ink transition">
              Keluar
            </button>
          </div>
        </div>

        <!-- Statistik Ringkas -->
        <div class="grid grid-cols-2 lg:grid-cols-6 gap-3.5">
          <div class="m3-card p-4">
            <div class="text-xs text-ink-muted font-medium">Total Responden</div>
            <div id="stat-total" class="text-2xl font-black text-ink mt-1">0</div>
          </div>
          <div class="m3-card p-4">
            <div class="text-xs text-ink-muted font-medium">Rata-rata Skor</div>
            <div id="stat-avg" class="text-2xl font-black text-primary mt-1">0%</div>
          </div>
          <div class="m3-card p-4 border-l-4 border-l-emerald-500">
            <div class="text-xs text-ink-muted font-medium">Sangat Baik</div>
            <div id="stat-sb" class="text-2xl font-black text-emerald-600 mt-1">0</div>
          </div>
          <div class="m3-card p-4 border-l-4 border-l-teal-500">
            <div class="text-xs text-ink-muted font-medium">Baik</div>
            <div id="stat-b" class="text-2xl font-black text-teal-600 mt-1">0</div>
          </div>
          <div class="m3-card p-4 border-l-4 border-l-amber-500">
            <div class="text-xs text-ink-muted font-medium">Cukup</div>
            <div id="stat-c" class="text-2xl font-black text-amber-600 mt-1">0</div>
          </div>
          <div class="m3-card p-4 border-l-4 border-l-red-500">
            <div class="text-xs text-ink-muted font-medium">Perlu Dikembangkan</div>
            <div id="stat-pd" class="text-2xl font-black text-red-600 mt-1">0</div>
          </div>
        </div>

        <!-- Pengaturan Webhook Google Apps Script & PIN -->
        <div class="m3-card p-6 grid grid-cols-1 lg:grid-cols-12 gap-5 items-end">
          <div class="lg:col-span-6 space-y-1.5">
            <label class="block text-xs font-bold text-ink uppercase">URL Web App Google Apps Script (Opsional)</label>
            <input type="url" id="admin-gas-url" placeholder="https://script.google.com/macros/s/.../exec"
              class="w-full px-4 py-2.5 rounded-xl border border-gray-300 text-xs sm:text-sm focus:border-primary outline-none" />
          </div>
          <div class="lg:col-span-3 space-y-1.5">
            <label class="block text-xs font-bold text-ink uppercase">Ganti PIN Admin</label>
            <input type="text" id="admin-new-pin" placeholder="PIN baru (min 4 karakter)"
              class="w-full px-4 py-2.5 rounded-xl border border-gray-300 text-xs sm:text-sm focus:border-primary outline-none" />
          </div>
          <div class="lg:col-span-3 flex gap-2">
            <button onclick="saveAdminSettings()" class="flex-1 py-2.5 px-4 rounded-xl bg-ink text-white text-xs font-semibold hover:bg-gray-800 transition">
              Simpan Pengaturan
            </button>
            <button onclick="manualSync()" class="py-2.5 px-3.5 rounded-xl bg-primary-50 text-primary text-xs font-semibold hover:bg-primary-100 transition" title="Sinkronkan Data Tertunda">
              <i data-lucide="refresh-cw" class="w-4 h-4"></i>
            </button>
          </div>
        </div>

        <!-- Filter & Tabel Data Responden -->
        <div class="m3-card p-6 space-y-4">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
            <div class="flex flex-wrap items-center gap-2.5 flex-1">
              <div class="relative flex-1 min-w-[200px]">
                <i data-lucide="search" class="w-4 h-4 text-gray-400 absolute left-3.5 top-1/2 -translate-y-1/2"></i>
                <input type="text" id="admin-search" oninput="renderAdminTable()" placeholder="Cari nama atau sekolah..."
                  class="w-full pl-9 pr-4 py-2 rounded-full border border-gray-300 text-xs sm:text-sm focus:border-primary outline-none" />
              </div>
              <select id="admin-filter-cat" onchange="renderAdminTable()"
                class="px-4 py-2 rounded-full border border-gray-300 text-xs sm:text-sm bg-white focus:border-primary outline-none">
                <option value="ALL">Semua Kategori</option>
                <option value="Sangat Baik">Sangat Baik</option>
                <option value="Baik">Baik</option>
                <option value="Cukup">Cukup</option>
                <option value="Perlu Dikembangkan">Perlu Dikembangkan</option>
              </select>
            </div>

            <button onclick="confirmClearAllData()" class="px-4 py-2 rounded-full text-xs font-semibold bg-red-50 text-red-600 hover:bg-red-100 transition flex items-center gap-1.5 self-start sm:self-auto">
              <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>
              <span>Hapus Semua Data</span>
            </button>
          </div>

          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse text-xs sm:text-sm">
              <thead>
                <tr class="bg-gray-50 border-b border-gray-200 text-ink font-bold whitespace-nowrap">
                  <th class="py-3 px-3">Waktu</th>
                  <th class="py-3 px-3">Nama Siswa</th>
                  <th class="py-3 px-3">Sekolah</th>
                  <th class="py-3 px-3">Kelas/Jurusan</th>
                  <th class="py-3 px-3 text-center">SI</th>
                  <th class="py-3 px-3 text-center">CI</th>
                  <th class="py-3 px-3 text-center">INT</th>
                  <th class="py-3 px-3 text-center">Total (%)</th>
                  <th class="py-3 px-3">Kategori</th>
                  <th class="py-3 px-3 text-center">Sync</th>
                  <th class="py-3 px-3 text-right">Aksi</th>
                </tr>
              </thead>
              <tbody id="admin-table-body" class="divide-y divide-gray-100">
                <!-- Dirender oleh JS -->
              </tbody>
            </table>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- Footer -->
  <footer class="bg-white border-t border-gray-200/80 py-6 mt-auto no-print">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 flex flex-col sm:flex-row items-center justify-between gap-3 text-xs text-ink-muted">
      <div>
        &copy; 2026 <strong>Deteksi Karier Setelah SMK</strong> • Teori Trait &amp; Factor (Frank Parsons)
      </div>
      <div class="flex items-center gap-4">
        <button onclick="navigate('about')" class="hover:text-primary transition">Tentang</button>
        <button onclick="navigate('theory')" class="hover:text-primary transition">Teori</button>
        <button onclick="navigate('admin')" class="hover:text-primary font-semibold transition">Panel Admin</button>
      </div>
    </div>
  </footer>

  <!-- ==================== JAVASCRIPT LOGIC ==================== -->
  <script>
    // 1. KONSTANTA & BANK SOAL (20 ITEM SESUAI SPESIFIKASI)
    const STORAGE_KEYS = {
      RESULTS: 'dk_smk_results_v1',
      ADMIN_PIN: 'dk_smk_admin_pin_v1',
      GAS_URL: 'dk_smk_gas_url_v1'
    };

    const QUESTIONS = [
      { id: 1, text: "Saya tahu apa yang ingin saya dapatkan dari pilihan karier saya, baik kuliah maupun bekerja.", aspect: "SI", type: "Favorable" },
      { id: 2, text: "Saya sadar bahwa pilihan kuliah atau bekerja akan memengaruhi tugas dan peran saya di keluarga dan lingkungan sekitar.", aspect: "SI", type: "Favorable" },
      { id: 3, text: "Saya tahu bidang pekerjaan atau jurusan kuliah yang cocok dengan minat saya.", aspect: "SI", type: "Favorable" },
      { id: 4, text: "Saya mencari tahu syarat masuk kuliah dan syarat melamar kerja.", aspect: "SI", type: "Favorable" },
      { id: 5, text: "Saya sadar bahwa mencari informasi tentang kuliah dan dunia kerja itu penting sebelum lulus SMK.", aspect: "CI", type: "Favorable" },
      { id: 6, text: "Saya tertarik mempelajari informasi tentang pilihan kampus dan peluang kerja.", aspect: "CI", type: "Favorable" },
      { id: 7, text: "Saya tahu dari mana saya bisa mendapat informasi untuk membantu menentukan pilihan kuliah atau bekerja.", aspect: "CI", type: "Favorable" },
      { id: 8, text: "Saya berusaha mempersiapkan diri untuk mencapai pilihan karier yang sudah saya tentukan, baik kuliah maupun bekerja.", aspect: "CI", type: "Favorable" },
      { id: 9, text: "Saya mencari tahu kemampuan dan syarat yang diperlukan untuk kuliah atau bekerja sesuai keinginan saya.", aspect: "INT", type: "Favorable" },
      { id: 10, text: "Saya memikirkan minat, kemampuan, dan keadaan diri saya sebelum memutuskan untuk kuliah atau bekerja.", aspect: "INT", type: "Favorable" },
      { id: 11, text: "Saya menentukan pilihan setelah lulus SMK tanpa memikirkan kebutuhan saya di masa depan.", aspect: "SI", type: "Unfavorable" },
      { id: 12, text: "Saya tidak memikirkan tanggung jawab saya di keluarga saat menentukan pilihan setelah lulus SMK.", aspect: "SI", type: "Unfavorable" },
      { id: 13, text: "Saya belum tahu bidang pekerjaan atau jurusan kuliah yang cocok dengan minat saya.", aspect: "SI", type: "Unfavorable" },
      { id: 14, text: "Saya tidak mencari tahu syarat masuk kuliah maupun syarat melamar kerja.", aspect: "SI", type: "Unfavorable" },
      { id: 15, text: "Saya merasa belum perlu mencari informasi tentang kuliah atau pekerjaan sebelum lulus SMK.", aspect: "CI", type: "Unfavorable" },
      { id: 16, text: "Saya merasa mencari informasi tentang kampus dan pekerjaan tidak ada gunanya untuk masa depan saya.", aspect: "CI", type: "Unfavorable" },
      { id: 17, text: "Saya tidak tahu ke mana atau kepada siapa saya bisa mencari informasi tentang pilihan kuliah atau bekerja.", aspect: "CI", type: "Unfavorable" },
      { id: 18, text: "Saya tidak melakukan persiapan untuk kuliah atau bekerja setelah lulus SMK.", aspect: "CI", type: "Unfavorable" },
      { id: 19, text: "Saya tidak berusaha mencari tahu kemampuan dan syarat yang diperlukan untuk kuliah atau bekerja.", aspect: "INT", type: "Unfavorable" },
      { id: 20, text: "Saya menentukan pilihan kuliah atau bekerja tanpa memikirkan minat dan kemampuan saya.", aspect: "INT", type: "Unfavorable" }
    ];

    const LIKERT_OPTIONS = [
      { value: 4, code: "SS", label: "Sangat Setuju" },
      { value: 3, code: "S", label: "Setuju" },
      { value: 2, code: "TS", label: "Tidak Setuju" },
      { value: 1, code: "STS", label: "Sangat Tidak Setuju" }
    ];

    const RECOMMENDATIONS_MAP = {
      SI: "Lakukan tes minat/bakat lebih lanjut dan jadwalkan diskusi bersama Guru BK untuk mengenali potensi diri.",
      CI: "Telusuri situs resmi perguruan tinggi, ikuti job fair, dan berdiskusi dengan alumni terkait peluang kerja maupun kuliah.",
      INT: "Bandingkan syarat jurusan kuliah atau kualifikasi pekerjaan dengan minat serta kemampuan diri, lalu susun Rencana A dan Rencana B."
    };

    // Data Mini Asesmen Pendukung
    const VAK_QUESTIONS = [
      { q: "Saat mempelajari materi praktik baru di SMK, saya lebih mudah paham jika...", opts: [
        { type: "Visual", text: "Melihat diagram, gambar alur kerja, atau video demonstrasi." },
        { type: "Auditori", text: "Mendengarkan penjelasan langsung dari guru atau diskusi kelompok." },
        { type: "Kinestetik", text: "Langsung mencoba mempraktikkan alat atau simulasinya sendiri." }
      ]},
      { q: "Ketika mencari informasi tentang kampus atau lowongan kerja, saya suka...", opts: [
        { type: "Visual", text: "Membaca brosur infografis, poster, atau tabel perbandingan jurusan." },
        { type: "Auditori", text: "Bertanya langsung kepada alumni, guru BK, atau menonton podcast karier." },
        { type: "Kinestetik", text: "Mengunjungi langsung pameran pendidikan (edu fair) atau magang industri." }
      ]},
      { q: "Saat mengingat informasi penting, otak saya paling kuat merekam...", opts: [
        { type: "Visual", text: "Wajah, warna catatan, tata letak halaman, atau tampilan layar." },
        { type: "Auditori", text: "Nada suara, penjelasan lisan, atau hal yang saya ucapkan ulang." },
        { type: "Kinestetik", text: "Pengalaman praktik langsung dan gerakan langkah kerja yang dilakukan." }
      ]}
    ];

    const RIASEC_ITEMS = [
      { type: "Realistic (R)", desc: "Praktis, teknis, suka bekerja dengan mesin, alat, komputer, atau aktivitas lapangan.", text: "Saya senang merakit, memperbaiki alat/mesin, mengoperasikan perangkat teknis, atau bekerja di lapangan." },
      { type: "Investigative (I)", desc: "Analitis, kritis, suka memecahkan masalah, riset, sains, dan logika pemrograman.", text: "Saya suka menganalisis masalah kompleks, melakukan eksperimen, riset data, atau mencari penyebab kerusakan sistem." },
      { type: "Artistic (A)", desc: "Kreatif, ekspresif, menyukai desain grafis, multimedia, seni, dan ide-ide orisinal.", text: "Saya tertarik pada desain visual, editing video/foto, penulisan kreatif, atau menciptakan karya seni." },
      { type: "Social (S)", desc: "Empatik, komunikatif, suka membantu, mengajar, melayani, dan bekerja dalam tim.", text: "Saya senang membantu orang lain, bekerja sama dalam tim, mengajar teman, atau melayani pelanggan." },
      { type: "Enterprising (E)", desc: "Persuasif, berjiwa kepemimpinan, menyukai bisnis, pemasaran, dan wirausaha.", text: "Saya tertarik memimpin proyek, bernegosiasi, merancang ide bisnis, atau mempromosikan produk." },
      { type: "Conventional (C)", desc: "Teratur, teliti, menyukai administrasi, keuangan, akuntansi, dan pengelolaan data.", text: "Saya menyukai pekerjaan yang terstruktur rapi seperti pencatatan keuangan, pengarsipan, dan pengolahan data." }
    ];

    // 2. STATE APLIKASI
    let currentView = 'home';
    let currentBio = null;
    let currentQuestionIndex = 0;
    let userAnswers = new Array(20).fill(null);
    let activeResult = null;
    let isAdminLoggedIn = false;

    // 3. INISIALISASI SAAT HALAMAN DIMUAT
    window.addEventListener('DOMContentLoaded', () => {
      lucide.createIcons();
      renderMiniAssessments();
      updateNetworkAndSyncUI();
      navigate('home');

      window.addEventListener('online', () => {
        updateNetworkAndSyncUI();
        autoSyncPending();
      });
      window.addEventListener('offline', updateNetworkAndSyncUI);
    });

    // 4. NAVIGASI SPA
    function navigate(viewId) {
      currentView = viewId;
      document.querySelectorAll('.spa-view').forEach(el => el.classList.add('hidden'));

      const target = document.getElementById(`view-${viewId}`);
      if (target) {
        target.classList.remove('hidden');
        target.classList.remove('fade-in');
        void target.offsetWidth; // trigger reflow
        target.classList.add('fade-in');
      }

      // Highlight active menu
      const activeKey = (viewId === 'bio' || viewId === 'quiz' || viewId === 'result') ? 'test' : viewId;
      document.querySelectorAll('.nav-link').forEach(btn => {
        if (btn.dataset.nav === activeKey) {
          btn.classList.add('bg-primary-50', 'text-primary', 'font-bold');
          btn.classList.remove('text-ink');
        } else {
          btn.classList.remove('bg-primary-50', 'text-primary', 'font-bold');
          btn.classList.add('text-ink');
        }
      });

      if (viewId === 'profile') renderProfileHistory();
      if (viewId === 'admin') renderAdminView();

      window.scrollTo({ top: 0, behavior: 'smooth' });
      lucide.createIcons();
    }

    function toggleMobileMenu() {
      const menu = document.getElementById('mobile-menu');
      menu.classList.toggle('hidden');
    }

    // 5. FORMULIR BIO & VALIDASI
    function handleBioSubmit(e) {
      e.preventDefault();
      const nama = document.getElementById('bio-nama').value.trim();
      const sekolah = document.getElementById('bio-sekolah').value.trim();
      const kelas = document.getElementById('bio-kelas').value;
      const jurusan = document.getElementById('bio-jurusan').value.trim();

      let valid = true;
      toggleError('err-nama', !nama); if (!nama) valid = false;
      toggleError('err-sekolah', !sekolah); if (!sekolah) valid = false;
      toggleError('err-kelas', !kelas); if (!kelas) valid = false;
      toggleError('err-jurusan', !jurusan); if (!jurusan) valid = false;

      if (!valid) {
        showToast('Harap lengkapi seluruh kolom identitas sebelum memulai tes.', 'error');
        return;
      }

      currentBio = { nama, sekolah, kelas, jurusan };
      currentQuestionIndex = 0;
      userAnswers = new Array(20).fill(null);

      document.getElementById('quiz-student-info').textContent = `${nama} • Kelas ${kelas} (${jurusan})`;
      navigate('quiz');
      renderQuizQuestion();
    }

    function toggleError(id, show) {
      const el = document.getElementById(id);
      if (show) el.classList.remove('hidden');
      else el.classList.add('hidden');
    }

    // 6. HALAMAN TES (KUIS 20 PERNYATAAN)
    function renderQuizQuestion() {
      const q = QUESTIONS[currentQuestionIndex];
      const total = QUESTIONS.length;
      const currentNum = currentQuestionIndex + 1;
      const pct = Math.round((currentNum / total) * 100);

      document.getElementById('quiz-progress-label').textContent = `Pernyataan ${currentNum} dari ${total}`;
      document.getElementById('quiz-percent-label').textContent = `${pct}%`;
      document.getElementById('quiz-progress-bar').style.width = `${pct}%`;

      const aspectNames = { SI: 'Aspek: Informasi Diri (SI)', CI: 'Aspek: Informasi Karier (CI)', INT: 'Aspek: Integrasi SI–CI (INT)' };
      document.getElementById('quiz-aspect-badge').textContent = aspectNames[q.aspect];
      document.getElementById('quiz-question-text').textContent = q.text;

      const optionsContainer = document.getElementById('quiz-options');
      optionsContainer.innerHTML = '';

      LIKERT_OPTIONS.forEach(opt => {
        const isSelected = userAnswers[currentQuestionIndex] === opt.value;
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.onclick = () => selectAnswer(opt.value);
        btn.className = `w-full text-left p-4 rounded-2xl border-2 transition flex items-center justify-between gap-3 ${
          isSelected
            ? 'border-primary bg-primary-50/80 text-primary-dark shadow-xs'
            : 'border-gray-200 bg-white hover:border-primary/40 hover:bg-gray-50 text-ink'
        }`;

        btn.innerHTML = `
          <div class="flex items-center gap-3.5">
            <span class="w-9 h-9 rounded-xl flex items-center justify-center text-xs font-extrabold shrink-0 ${
              isSelected ? 'bg-primary text-white' : 'bg-gray-100 text-ink-muted'
            }">${opt.code}</span>
            <span class="font-semibold text-sm sm:text-base">${opt.label}</span>
          </div>
          <div class="w-5 h-5 rounded-full border-2 flex items-center justify-center shrink-0 ${
            isSelected ? 'border-primary bg-primary' : 'border-gray-300'
          }">
            ${isSelected ? '<div class="w-2 h-2 rounded-full bg-white"></div>' : ''}
          </div>
        `;
        optionsContainer.appendChild(btn);
      });

      // Update tombol Kembali & Lanjut
      document.getElementById('quiz-prev-btn').disabled = currentQuestionIndex === 0;
      const nextBtn = document.getElementById('quiz-next-btn');
      const nextLabel = document.getElementById('quiz-next-label');
      nextBtn.disabled = userAnswers[currentQuestionIndex] === null;

      if (currentQuestionIndex === total - 1) {
        nextLabel.textContent = 'Lihat Hasil';
      } else {
        nextLabel.textContent = 'Lanjut';
      }
      lucide.createIcons();
    }

    function selectAnswer(val) {
      userAnswers[currentQuestionIndex] = val;
      renderQuizQuestion();
    }

    function prevQuestion() {
      if (currentQuestionIndex > 0) {
        currentQuestionIndex--;
        renderQuizQuestion();
      }
    }

    function nextQuestion() {
      if (userAnswers[currentQuestionIndex] === null) return;
      if (currentQuestionIndex < QUESTIONS.length - 1) {
        currentQuestionIndex++;
        renderQuizQuestion();
      } else {
        calculateAndSaveResult();
      }
    }

    // 7. ALGORITMA SKORING & PENYIMPANAN
    function calculateAndSaveResult() {
      let scoreSI = 0;  // Maks 32 (8 item)
      let scoreCI = 0;  // Maks 32 (8 item)
      let scoreINT = 0; // Maks 16 (4 item)

      QUESTIONS.forEach((q, idx) => {
        const raw = userAnswers[idx]; // 1..4
        const itemScore = q.type === 'Favorable' ? raw : (5 - raw);
        if (q.aspect === 'SI') scoreSI += itemScore;
        else if (q.aspect === 'CI') scoreCI += itemScore;
        else if (q.aspect === 'INT') scoreINT += itemScore;
      });

      const totalScore = scoreSI + scoreCI + scoreINT; // 20..80
      const percentage = Number(((totalScore / 80) * 100).toFixed(2));

      let category = '';
      let interpretation = '';
      if (percentage >= 81.25) {
        category = 'Sangat Baik';
        interpretation = 'Pemahaman sangat matang; susun langkah konkret.';
      } else if (percentage >= 62.5) {
        category = 'Baik';
        interpretation = 'Pemahaman baik; lengkapi aspek yang masih lemah.';
      } else if (percentage >= 43.75) {
        category = 'Cukup';
        interpretation = 'Perlu eksplorasi diri dan informasi karier.';
      } else {
        category = 'Perlu Dikembangkan';
        interpretation = 'Perlu pendampingan, mulai dari mengenali minat.';
      }

      // Persentase per aspek untuk menentukan 2 aspek terendah
      const pctSI = Number(((scoreSI / 32) * 100).toFixed(1));
      const pctCI = Number(((scoreCI / 32) * 100).toFixed(1));
      const pctINT = Number(((scoreINT / 16) * 100).toFixed(1));

      const aspectsRanking = [
        { key: 'SI', name: 'Informasi Diri (SI)', pct: pctSI, rec: RECOMMENDATIONS_MAP.SI },
        { key: 'CI', name: 'Informasi Karier (CI)', pct: pctCI, rec: RECOMMENDATIONS_MAP.CI },
        { key: 'INT', name: 'Integrasi SI–CI (INT)', pct: pctINT, rec: RECOMMENDATIONS_MAP.INT }
      ].sort((a, b) => a.pct - b.pct);

      const twoLowest = aspectsRanking.slice(0, 2);

      const now = new Date();
      const resultEntry = {
        id: 'DK-' + now.getTime().toString().slice(-6),
        timestamp: now.toISOString(),
        dateFormatted: now.toLocaleDateString('id-ID', {
          day: '2-digit', month: 'short', year: 'numeric', hour: '2-digit', minute: '2-digit'
        }),
        nama: currentBio.nama,
        sekolah: currentBio.sekolah,
        kelas: currentBio.kelas,
        jurusan: currentBio.jurusan,
        scoreSI,
        scoreCI,
        scoreINT,
        pctSI,
        pctCI,
        pctINT,
        totalScore,
        percentage,
        category,
        interpretation,
        recommendations: twoLowest,
        synced: false
      };

      const allResults = getStoredResults();
      allResults.unshift(resultEntry);
      saveStoredResults(allResults);

      activeResult = resultEntry;
      displayResultCard(resultEntry);
      navigate('result');
      updateNetworkAndSyncUI();
      autoSyncPending();
    }

    function displayResultCard(res) {
      document.getElementById('res-date').textContent = res.dateFormatted;
      document.getElementById('res-id').textContent = res.id;
      document.getElementById('res-nama').textContent = res.nama;
      document.getElementById('res-sekolah').textContent = res.sekolah;
      document.getElementById('res-kelas-jurusan').textContent = `Kelas ${res.kelas} • ${res.jurusan}`;

      document.getElementById('res-percentage').textContent = `${res.percentage}%`;
      document.getElementById('res-total-raw').textContent = res.totalScore;
      document.getElementById('res-interpretation').textContent = res.interpretation;

      const badge = document.getElementById('res-category-badge');
      badge.textContent = res.category;
      badge.className = 'inline-block px-4 py-1.5 rounded-full text-xs font-bold ';
      if (res.category === 'Sangat Baik') badge.className += 'bg-emerald-600 text-white';
      else if (res.category === 'Baik') badge.className += 'bg-primary text-white';
      else if (res.category === 'Cukup') badge.className += 'bg-amber-500 text-white';
      else badge.className += 'bg-red-600 text-white';

      // Rincian Aspek
      document.getElementById('res-si-score').textContent = res.scoreSI;
      document.getElementById('res-si-pct').textContent = `${res.pctSI}%`;
      document.getElementById('res-si-bar').style.width = `${res.pctSI}%`;

      document.getElementById('res-ci-score').textContent = res.scoreCI;
      document.getElementById('res-ci-pct').textContent = `${res.pctCI}%`;
      document.getElementById('res-ci-bar').style.width = `${res.pctCI}%`;

      document.getElementById('res-int-score').textContent = res.scoreINT;
      document.getElementById('res-int-pct').textContent = `${res.pctINT}%`;
      document.getElementById('res-int-bar').style.width = `${res.pctINT}%`;

      // Rekomendasi 2 aspek terendah
      const recList = document.getElementById('res-recommendations');
      recList.innerHTML = res.recommendations.map(item => `
        <li class="flex items-start gap-2.5">
          <span class="px-2 py-0.5 rounded-md bg-amber-200/70 text-amber-900 font-bold text-xs shrink-0 mt-0.5">${item.key} (${item.pct}%)</span>
          <span>${item.rec}</span>
        </li>
      `).join('');

      lucide.createIcons();
    }

    // Unduh Kartu Skoring sebagai PNG
    async function downloadResultPNG() {
      const card = document.getElementById('printable-result-card');
      const btn = document.getElementById('btn-download-png');
      const origHTML = btn.innerHTML;
      btn.disabled = true;
      btn.innerHTML = '<span>Memproses Gambar...</span>';

      try {
        const canvas = await html2canvas(card, {
          scale: 2,
          backgroundColor: '#FFFFFF',
          useCORS: true
        });
        const link = document.createElement('a');
        const safeName = (activeResult?.nama || 'Siswa').replace(/[^a-zA-Z0-9]/g, '_');
        link.download = `Kartu_Deteksi_Karier_${safeName}.png`;
        link.href = canvas.toDataURL('image/png');
        link.click();
        showToast('Kartu hasil berhasil diunduh sebagai gambar PNG!', 'success');
      } catch (err) {
        showToast('Gagal membuat gambar PNG. Silakan gunakan tombol Cetak / PDF.', 'error');
      } finally {
        btn.disabled = false;
        btn.innerHTML = origHTML;
        lucide.createIcons();
      }
    }

    // 8. LOCALSTORAGE & SINKRONISASI HYBRID (ONLINE/OFFLINE)
    function getStoredResults() {
      try {
        return JSON.parse(localStorage.getItem(STORAGE_KEYS.RESULTS)) || [];
      } catch {
        return [];
      }
    }

    function saveStoredResults(data) {
      localStorage.setItem(STORAGE_KEYS.RESULTS, JSON.stringify(data));
    }

    function updateNetworkAndSyncUI() {
      const isOnline = navigator.onLine;
      const dot = document.getElementById('status-dot');
      const text = document.getElementById('status-text');
      const btn = document.getElementById('sync-status-btn');
      const badge = document.getElementById('pending-badge');

      const results = getStoredResults();
      const pendingCount = results.filter(r => !r.synced).length;

      if (isOnline) {
        dot.className = 'w-2 h-2 rounded-full bg-emerald-500';
        text.textContent = 'Online';
        btn.className = 'flex items-center gap-1.5 px-3 py-1.5 rounded-full text-xs font-medium border border-emerald-200 bg-emerald-50/70 text-emerald-800 transition';
      } else {
        dot.className = 'w-2 h-2 rounded-full bg-amber-500 animate-pulse';
        text.textContent = 'Offline';
        btn.className = 'flex items-center gap-1.5 px-3 py-1.5 rounded-full text-xs font-medium border border-amber-200 bg-amber-50 text-amber-800 transition';
      }

      if (pendingCount > 0) {
        badge.textContent = pendingCount;
        badge.classList.remove('hidden');
      } else {
        badge.classList.add('hidden');
      }
    }

    async function autoSyncPending() {
      if (!navigator.onLine) return;
      const gasUrl = localStorage.getItem(STORAGE_KEYS.GAS_URL) || '';
      const results = getStoredResults();
      const pending = results.filter(r => !r.synced);
      if (pending.length === 0) return;

      if (!gasUrl) {
        // Jika belum ada URL Apps Script yang dikonfigurasi, biarkan tersimpan lokal tanpa error
        return;
      }

      try {
        for (const item of pending) {
          await fetch(gasUrl, {
            method: 'POST',
            mode: 'no-cors',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(item)
          });
          item.synced = true;
        }
        saveStoredResults(results);
        updateNetworkAndSyncUI();
        if (isAdminLoggedIn) renderAdminView();
        showToast(`${pending.length} data berhasil disinkronkan ke Google Sheets.`, 'success');
      } catch (err) {
        console.warn('Sinkronisasi tertunda:', err);
      }
    }

    async function manualSync() {
      if (!navigator.onLine) {
        showToast('Perangkat sedang Offline. Data aman di penyimpanan lokal.', 'warning');
        return;
      }
      const gasUrl = localStorage.getItem(STORAGE_KEYS.GAS_URL) || '';
      const results = getStoredResults();
      const pending = results.filter(r => !r.synced);

      if (pending.length === 0) {
        showToast('Seluruh data sudah tersinkronisasi.', 'success');
        return;
      }
      if (!gasUrl) {
        showToast(`Ada ${pending.length} data lokal. Atur URL Apps Script di Panel Admin untuk sinkronisasi cloud.`, 'info');
        return;
      }
      await autoSyncPending();
    }

    // 9. MINI ASESMEN PENDUKUNG (GAYA BELAJAR & PSIKOTES)
    function renderMiniAssessments() {
      // Render VAK
      const vakContainer = document.getElementById('vak-questions-container');
      vakContainer.innerHTML = VAK_QUESTIONS.map((item, idx) => `
        <div class="p-4 rounded-2xl bg-gray-50 border border-gray-200/70 space-y-2.5">
          <div class="font-bold text-sm text-ink">${idx + 1}. ${item.q}</div>
          <div class="space-y-2">
            ${item.opts.map(o => `
              <label class="flex items-start gap-2.5 p-2.5 rounded-xl bg-white border border-gray-200 hover:border-primary/50 cursor-pointer text-xs sm:text-sm">
                <input type="radio" name="vak_${idx}" value="${o.type}" required class="mt-0.5 accent-[#0F766E]" />
                <span>${o.text}</span>
              </label>
            `).join('')}
          </div>
        </div>
      `).join('');

      // Render RIASEC
      const riasecContainer = document.getElementById('riasec-questions-container');
      riasecContainer.innerHTML = RIASEC_ITEMS.map((item, idx) => `
        <label class="flex items-start gap-3 p-4 rounded-2xl bg-gray-50 border border-gray-200/80 hover:border-primary/50 cursor-pointer transition">
          <input type="checkbox" name="riasec_chk" value="${idx}" class="mt-1 w-4 h-4 accent-[#0F766E] rounded" />
          <div>
            <div class="font-bold text-sm text-ink">${item.text}</div>
            <div class="text-xs text-primary font-medium mt-0.5">Kecenderungan: ${item.type}</div>
          </div>
        </label>
      `).join('');
    }

    function evaluateVAK(e) {
      e.preventDefault();
      const counts = { Visual: 0, Auditori: 0, Kinestetik: 0 };
      for (let i = 0; i < VAK_QUESTIONS.length; i++) {
        const checked = document.querySelector(`input[name="vak_${i}"]:checked`);
        if (checked) counts[checked.value]++;
      }
      const winner = Object.entries(counts).sort((a, b) => b[1] - a[1])[0][0];
      const descriptions = {
        Visual: "Kamu belajar paling optimal melalui tampilan visual seperti grafik, diagram, video tutorial, dan catatan berwarna. Cocok memanfaatkan simulasi visual & infografis karier.",
        Auditori: "Kamu menyerap informasi terbaik melalui diskusi, penjelasan lisan, podcast, dan tanya jawab aktif bersama guru BK maupun praktisi industri.",
        Kinestetik: "Kamu unggul dalam belajar berbasis praktik langsung (hands-on), magang/PKL, simulasi kerja nyata, dan kunjungan langsung ke kampus atau perusahaan."
      };
      document.getElementById('vak-result-title').textContent = `Gaya Belajar ${winner}`;
      document.getElementById('vak-result-desc').textContent = descriptions[winner];
      document.getElementById('vak-result-box').classList.remove('hidden');
    }

    function evaluateRIASEC(e) {
      e.preventDefault();
      const checked = Array.from(document.querySelectorAll('input[name="riasec_chk"]:checked'));
      if (checked.length === 0) {
        showToast('Pilih minimal satu pernyataan yang sesuai dengan dirimu.', 'warning');
        return;
      }
      const selectedItems = checked.map(c => RIASEC_ITEMS[Number(c.value)]);
      const titles = selectedItems.map(i => i.type).join(' • ');
      const descs = selectedItems.map(i => `<strong>${i.type}:</strong> ${i.desc}`).join('<br/>');

      document.getElementById('riasec-result-title').textContent = titles;
      document.getElementById('riasec-result-desc').innerHTML = descs;
      document.getElementById('riasec-result-box').classList.remove('hidden');
    }

    // 10. PROFIL & RIWAYAT PERANGKAT
    function renderProfileHistory() {
      const container = document.getElementById('profile-history-list');
      const results = getStoredResults();

      if (results.length === 0) {
        container.innerHTML = `
          <div class="text-center py-10 px-4 bg-gray-50 rounded-2xl border border-dashed border-gray-300">
            <p class="text-sm text-ink-muted mb-3">Belum ada riwayat tes yang tersimpan di perangkat ini.</p>
            <button onclick="navigate('bio')" class="m3-btn-primary px-5 py-2.5 text-xs font-semibold">Mulai Tes Sekarang</button>
          </div>
        `;
        return;
      }

      container.innerHTML = results.map(res => `
        <div class="p-4 rounded-2xl border border-gray-200 bg-white hover:border-primary/40 transition flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <div>
            <div class="flex items-center gap-2">
              <span class="font-bold text-ink text-base">${res.nama}</span>
              <span class="px-2.5 py-0.5 rounded-full text-[11px] font-bold bg-primary-50 text-primary">${res.category} (${res.percentage}%)</span>
            </div>
            <div class="text-xs text-ink-muted mt-0.5">${res.sekolah} • Kelas ${res.kelas} (${res.jurusan}) • ${res.dateFormatted}</div>
          </div>
          <button onclick="viewSavedResult('${res.id}')" class="px-4 py-2 rounded-full text-xs font-semibold bg-primary-50 text-primary hover:bg-primary-100 transition self-start sm:self-auto">
            Buka Kartu Hasil
          </button>
        </div>
      `).join('');
    }

    function viewSavedResult(id) {
      const found = getStoredResults().find(r => r.id === id);
      if (found) {
        activeResult = found;
        displayResultCard(found);
        navigate('result');
      }
    }

    // 11. DASHBOARD ADMIN & EKSPOR EXCEL (.XLSX)
    function handleAdminLogin(e) {
      e.preventDefault();
      const inputPin = document.getElementById('admin-pin-input').value.trim();
      const savedPin = localStorage.getItem(STORAGE_KEYS.ADMIN_PIN) || '123456';

      if (inputPin === savedPin) {
        isAdminLoggedIn = true;
        document.getElementById('admin-pin-input').value = '';
        renderAdminView();
        showToast('Berhasil masuk ke Dashboard Admin.', 'success');
      } else {
        showToast('PIN Admin salah! Coba lagi.', 'error');
      }
    }

    function logoutAdmin() {
      isAdminLoggedIn = false;
      renderAdminView();
    }

    function renderAdminView() {
      const loginBox = document.getElementById('admin-login-box');
      const dashBox = document.getElementById('admin-dashboard-box');

      if (!isAdminLoggedIn) {
        loginBox.classList.remove('hidden');
        dashBox.classList.add('hidden');
        return;
      }

      loginBox.classList.add('hidden');
      dashBox.classList.remove('hidden');

      document.getElementById('admin-gas-url').value = localStorage.getItem(STORAGE_KEYS.GAS_URL) || '';

      const results = getStoredResults();
      const total = results.length;
      const avg = total > 0 ? (results.reduce((acc, r) => acc + r.percentage, 0) / total).toFixed(1) : 0;

      document.getElementById('stat-total').textContent = total;
      document.getElementById('stat-avg').textContent = `${avg}%`;
      document.getElementById('stat-sb').textContent = results.filter(r => r.category === 'Sangat Baik').length;
      document.getElementById('stat-b').textContent = results.filter(r => r.category === 'Baik').length;
      document.getElementById('stat-c').textContent = results.filter(r => r.category === 'Cukup').length;
      document.getElementById('stat-pd').textContent = results.filter(r => r.category === 'Perlu Dikembangkan').length;

      renderAdminTable();
    }

    function renderAdminTable() {
      const tbody = document.getElementById('admin-table-body');
      const search = document.getElementById('admin-search').value.toLowerCase().trim();
      const catFilter = document.getElementById('admin-filter-cat').value;

      const filtered = getStoredResults().filter(r => {
        const matchCat = catFilter === 'ALL' || r.category === catFilter;
        const matchText = !search || r.nama.toLowerCase().includes(search) || r.sekolah.toLowerCase().includes(search) || r.jurusan.toLowerCase().includes(search);
        return matchCat && matchText;
      });

      if (filtered.length === 0) {
        tbody.innerHTML = `<tr><td colspan="11" class="py-8 text-center text-ink-muted">Tidak ada data responden yang sesuai filter.</td></tr>`;
        return;
      }

      tbody.innerHTML = filtered.map(r => `
        <tr class="hover:bg-gray-50/80 transition">
          <td class="py-3 px-3 whitespace-nowrap text-ink-muted">${r.dateFormatted}</td>
          <td class="py-3 px-3 font-bold text-ink">${r.nama}</td>
          <td class="py-3 px-3 text-ink-muted">${r.sekolah}</td>
          <td class="py-3 px-3 whitespace-nowrap">${r.kelas} • ${r.jurusan}</td>
          <td class="py-3 px-3 text-center font-semibold">${r.scoreSI}</td>
          <td class="py-3 px-3 text-center font-semibold">${r.scoreCI}</td>
          <td class="py-3 px-3 text-center font-semibold">${r.scoreINT}</td>
          <td class="py-3 px-3 text-center font-bold text-primary">${r.totalScore} (${r.percentage}%)</td>
          <td class="py-3 px-3 whitespace-nowrap">
            <span class="px-2.5 py-1 rounded-full text-[11px] font-bold bg-primary-50 text-primary">${r.category}</span>
          </td>
          <td class="py-3 px-3 text-center">
            ${r.synced
              ? '<span class="text-emerald-600 font-bold text-[11px]">Synced</span>'
              : '<span class="text-amber-600 font-bold text-[11px]">Lokal</span>'}
          </td>
          <td class="py-3 px-3 text-right whitespace-nowrap">
            <button onclick="viewSavedResult('${r.id}')" class="p-1.5 text-primary hover:bg-primary-50 rounded-lg" title="Lihat Kartu">
              <i data-lucide="eye" class="w-4 h-4"></i>
            </button>
            <button onclick="deleteSingleResult('${r.id}')" class="p-1.5 text-red-500 hover:bg-red-50 rounded-lg" title="Hapus Baris">
              <i data-lucide="trash-2" class="w-4 h-4"></i>
            </button>
          </td>
        </tr>
      `).join('');

      lucide.createIcons();
    }

    function saveAdminSettings() {
      const url = document.getElementById('admin-gas-url').value.trim();
      const newPin = document.getElementById('admin-new-pin').value.trim();

      localStorage.setItem(STORAGE_KEYS.GAS_URL, url);
      if (newPin) {
        if (newPin.length < 4) {
          showToast('PIN baru minimal 4 karakter.', 'error');
          return;
        }
        localStorage.setItem(STORAGE_KEYS.ADMIN_PIN, newPin);
        document.getElementById('admin-new-pin').value = '';
      }
      showToast('Pengaturan Admin berhasil disimpan.', 'success');
    }

    function deleteSingleResult(id) {
      openConfirmModal('Hapus Data Responden', 'Apakah Anda yakin ingin menghapus entri data siswa ini secara permanen?', () => {
        const updated = getStoredResults().filter(r => r.id !== id);
        saveStoredResults(updated);
        renderAdminView();
        updateNetworkAndSyncUI();
        showToast('Data berhasil dihapus.', 'info');
      });
    }

    function confirmClearAllData() {
      openConfirmModal('Hapus Semua Data', 'Seluruh data responden di perangkat ini akan dihapus permanen. Lanjutkan?', () => {
        saveStoredResults([]);
        renderAdminView();
        updateNetworkAndSyncUI();
        showToast('Seluruh data berhasil dibersihkan.', 'info');
      });
    }

    function loadDemoData() {
      const demoSamples = [
        {
          id: 'DK-DEMO01',
          timestamp: new Date().toISOString(),
          dateFormatted: '11 Des 2026, 07:10',
          nama: 'Nadia Putri Ramadhani',
          sekolah: 'SMK Negeri 1 Klaten',
          kelas: 'XII',
          jurusan: 'Akuntansi dan Keuangan Lembaga',
          scoreSI: 29, scoreCI: 28, scoreINT: 14,
          pctSI: 90.6, pctCI: 87.5, pctINT: 87.5,
          totalScore: 71, percentage: 88.75,
          category: 'Sangat Baik',
          interpretation: 'Pemahaman sangat matang; susun langkah konkret.',
          recommendations: [
            { key: 'CI', pct: 87.5, rec: RECOMMENDATIONS_MAP.CI },
            { key: 'INT', pct: 87.5, rec: RECOMMENDATIONS_MAP.INT }
          ],
          synced: false
        },
        {
          id: 'DK-DEMO02',
          timestamp: new Date().toISOString(),
          dateFormatted: '11 Des 2026, 07:15',
          nama: 'Rizky Aditya Saputra',
          sekolah: 'SMK Negeri 2 Surakarta',
          kelas: 'XI',
          jurusan: 'Teknik Komputer dan Jaringan',
          scoreSI: 23, scoreCI: 19, scoreINT: 10,
          pctSI: 71.9, pctCI: 59.4, pctINT: 62.5,
          totalScore: 52, percentage: 65.0,
          category: 'Baik',
          interpretation: 'Pemahaman baik; lengkapi aspek yang masih lemah.',
          recommendations: [
            { key: 'CI', pct: 59.4, rec: RECOMMENDATIONS_MAP.CI },
            { key: 'INT', pct: 62.5, rec: RECOMMENDATIONS_MAP.INT }
          ],
          synced: false
        },
        {
          id: 'DK-DEMO03',
          timestamp: new Date().toISOString(),
          dateFormatted: '11 Des 2026, 07:20',
          nama: 'Bagas Prakoso',
          sekolah: 'SMK Muhammadiyah 1',
          kelas: 'X',
          jurusan: 'Teknik Kendaraan Ringan',
          scoreSI: 15, scoreCI: 14, scoreINT: 7,
          pctSI: 46.9, pctCI: 43.8, pctINT: 43.8,
          totalScore: 36, percentage: 45.0,
          category: 'Cukup',
          interpretation: 'Perlu eksplorasi diri dan informasi karier.',
          recommendations: [
            { key: 'CI', pct: 43.8, rec: RECOMMENDATIONS_MAP.CI },
            { key: 'INT', pct: 43.8, rec: RECOMMENDATIONS_MAP.INT }
          ],
          synced: false
        }
      ];

      const existing = getStoredResults();
      saveStoredResults([...demoSamples, ...existing]);
      renderAdminView();
      updateNetworkAndSyncUI();
      showToast('3 data contoh (demo) berhasil dimuat.', 'success');
    }

    function exportToExcel() {
      const results = getStoredResults();
      if (results.length === 0) {
        showToast('Belum ada data responden untuk diekspor.', 'warning');
        return;
      }

      const rows = results.map((r, index) => ({
        'No': index + 1,
        'ID Tes': r.id,
        'Waktu Tes': r.dateFormatted,
        'Nama Lengkap': r.nama,
        'Asal Sekolah': r.sekolah,
        'Kelas': r.kelas,
        'Jurusan': r.jurusan,
        'Skor SI (Maks 32)': r.scoreSI,
        'Persentase SI (%)': r.pctSI,
        'Skor CI (Maks 32)': r.scoreCI,
        'Persentase CI (%)': r.pctCI,
        'Skor INT (Maks 16)': r.scoreINT,
        'Persentase INT (%)': r.pctINT,
        'Skor Total (Maks 80)': r.totalScore,
        'Persentase Total (%)': r.percentage,
        'Kategori': r.category,
        'Interpretasi': r.interpretation,
        'Rekomendasi Utama': r.recommendations.map(rec => `[${rec.key}] ${rec.rec}`).join(' | ')
      }));

      const worksheet = XLSX.utils.json_to_sheet(rows);
      const workbook = XLSX.utils.book_new();
      XLSX.utils.book_append_sheet(workbook, worksheet, 'Hasil Deteksi Karier');
      XLSX.writeFile(workbook, `Rekap_Deteksi_Karier_SMK_${new Date().toISOString().slice(0, 10)}.xlsx`);
      showToast('File Excel (.xlsx) berhasil diunduh!', 'success');
    }

    // 12. UI HELPERS (TOAST & CUSTOM CONFIRM MODAL)
    function showToast(message, type = 'info') {
      const container = document.getElementById('toast-container');
      const toast = document.createElement('div');
      const styles = {
        success: 'bg-emerald-800 text-white border-emerald-700',
        error: 'bg-red-700 text-white border-red-600',
        warning: 'bg-amber-600 text-white border-amber-500',
        info: 'bg-gray-900 text-white border-gray-800'
      };
      toast.className = `pointer-events-auto px-4 py-3 rounded-2xl shadow-lg border text-xs sm:text-sm font-medium flex items-center justify-between gap-3 fade-in ${styles[type] || styles.info}`;
      toast.innerHTML = `<span>${message}</span>`;
      container.appendChild(toast);

      setTimeout(() => {
        toast.style.opacity = '0';
        toast.style.transition = 'opacity 0.25s ease';
        setTimeout(() => toast.remove(), 260);
      }, 3400);
    }

    function openConfirmModal(title, message, onConfirm) {
      const modal = document.getElementById('confirm-modal');
      document.getElementById('confirm-title').textContent = title;
      document.getElementById('confirm-message').textContent = message;
      modal.classList.remove('hidden');
      modal.classList.add('flex');

      const cancelBtn = document.getElementById('confirm-cancel-btn');
      const okBtn = document.getElementById('confirm-ok-btn');

      const close = () => {
        modal.classList.add('hidden');
        modal.classList.remove('flex');
      };

      cancelBtn.onclick = close;
      okBtn.onclick = () => {
        close();
        onConfirm();
      };
    }
  </script>
</body>
</html>
