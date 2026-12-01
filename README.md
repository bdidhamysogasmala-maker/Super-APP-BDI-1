<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Super-App BDI Dhamysoga - Masjid Nurul Islam SMAN 5 Malang</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    <style>
        @media print {
            .no-print { display: none !important; }
            .print-only { display: block !important; }
            body { background: white !important; color: black !important; }
        }
        .print-only { display: none; }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 min-h-screen flex flex-col font-sans">

    <!-- HEADER / NAVBAR -->
    <header class="bg-gradient-to-r from-blue-900 via-indigo-900 to-purple-900 text-white shadow-md sticky top-0 z-50 no-print">
        <div class="max-w-7xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-4">
            <!-- LOGO & TITLE -->
            <div class="flex items-center gap-3">
                <div class="flex items-center gap-2 bg-white/10 p-1.5 rounded-xl border border-white/20 backdrop-blur">
                    <!-- Logo SMAN 5 Malang SVG -->
                    <svg viewBox="0 0 100 120" class="w-8 h-10 drop-shadow" title="Logo SMAN 5 Malang">
                        <rect width="100" height="120" fill="#0f172a" rx="4"/>
                        <rect x="50" y="0" width="50" height="120" fill="#0066cc"/>
                        <path d="M0 0 L50 60 L0 120 Z" fill="#000000" opacity="0.4"/>
                        <!-- Tugu/Obor & Buku -->
                        <path d="M44 20 L56 20 L55 70 L45 70 Z" fill="#facc15"/>
                        <circle cx="50" cy="15" r="8" fill="#b24bf3"/>
                        <path d="M35 55 Q50 45 65 55 L65 75 Q50 65 35 75 Z" fill="#ffffff"/>
                        <rect x="47" y="55" width="6" height="25" fill="#000"/>
                        <!-- Teks -->
                        <text x="50" y="105" fill="#fff" font-size="11" font-weight="bold" text-anchor="middle">SMAN 5</text>
                        <text x="50" y="117" fill="#fff" font-size="8" text-anchor="middle">MALANG</text>
                    </svg>
                    <!-- Logo BDI SMAN 5 Malang SVG -->
                    <svg viewBox="0 0 100 100" class="w-9 h-9 drop-shadow" title="Logo BDI Dhamysoga">
                        <circle cx="50" cy="50" r="48" fill="#ffffff" stroke="#9333ea" stroke-width="3"/>
                        <circle cx="50" cy="50" r="38" fill="#38bdf8" opacity="0.3"/>
                        <!-- Siluet Masjid -->
                        <path d="M30 65 L30 45 L35 40 L40 45 L40 65 Z M45 65 L45 30 L50 22 L55 30 L55 65 Z M60 65 L60 45 L65 40 L70 45 L70 65 Z" fill="#1e3a8a"/>
                        <!-- Teks BDI -->
                        <text x="50" y="55" fill="#0f172a" font-size="18" font-weight="bold" font-style="italic" text-anchor="middle">BDI</text>
                        <!-- Pita Ungu -->
                        <path d="M20 70 L80 70 L75 85 L25 85 Z" fill="#b24bf3"/>
                        <text x="50" y="81" fill="#fff" font-size="8" font-weight="bold" text-anchor="middle">DHAMYSOGA</text>
                    </svg>
                </div>
                <div>
                    <h1 class="font-extrabold text-lg sm:text-xl tracking-tight flex items-center gap-2">
                        BDI Dhamysoga 
                        <span class="text-xs px-2 py-0.5 rounded-full bg-amber-400 text-slate-900 font-bold">v1.0</span>
                    </h1>
                    <p class="text-xs text-indigo-200">Masjid Nurul Islam SMAN 5 Malang</p>
                </div>
            </div>

            <!-- NAVIGATION BUTTONS -->
            <nav class="flex items-center gap-2 overflow-x-auto pb-1 sm:pb-0">
                <button onclick="switchTab('beranda')" id="nav-beranda" class="px-3 py-1.5 rounded-lg text-sm font-medium bg-white text-blue-900 shadow transition">Beranda</button>
                <button onclick="switchTab('akun')" id="nav-akun" class="px-3 py-1.5 rounded-lg text-sm font-medium hover:bg-white/10 transition">Akun Anggota</button>
                <button onclick="switchTab('absensi')" id="nav-absensi" class="px-3 py-1.5 rounded-lg text-sm font-medium hover:bg-white/10 transition">Absensi & TTD</button>
                <button onclick="switchTab('divisi')" id="nav-divisi" class="px-3 py-1.5 rounded-lg text-sm font-medium hover:bg-white/10 transition">5 Divisi</button>
                <button onclick="switchTab('struktur')" id="nav-struktur" class="px-3 py-1.5 rounded-lg text-sm font-medium hover:bg-white/10 transition">Struktur & Anggota</button>
                <button onclick="switchTab('phbi')" id="nav-phbi" class="px-3 py-1.5 rounded-lg text-sm font-medium hover:bg-white/10 transition">Kepanitiaan PHBI</button>
                <button onclick="switchTab('pengurus')" id="nav-pengurus" class="px-3 py-1.5 rounded-lg text-sm font-medium bg-purple-600 hover:bg-purple-700 transition">Portal 5 BPH</button>
            </nav>
        </div>
    </header>

    <!-- MAIN CONTAINER -->
    <main class="flex-grow max-w-7xl w-full mx-auto px-4 py-6">

        <!-- 1. BERANDA TAB -->
        <section id="tab-beranda" class="space-y-6">
            <div class="bg-gradient-to-r from-blue-700 to-indigo-800 rounded-2xl p-6 text-white shadow-lg flex flex-col md:flex-row justify-between items-center gap-6">
                <div class="space-y-2">
                    <span class="bg-amber-400 text-slate-900 text-xs font-bold px-3 py-1 rounded-full">Masjid Nurul Islam SMAN 5 Malang</span>
                    <h2 class="text-2xl sm:text-3xl font-black">Selamat Datang di Super-App BDI Dhamysoga</h2>
                    <p class="text-indigo-100 text-sm max-w-xl">Pusat koordinasi dakwah, absensi digital bertanda tangan, manajemen 5 divisi, kepanitiaan PHBI, dan transparansi amal jumat terintegrasi dalam satu sistem.</p>
                </div>
                <div class="bg-white/10 backdrop-blur border border-white/20 p-4 rounded-xl text-center min-w-[220px]">
                    <div class="text-xs uppercase tracking-wider text-indigo-200">Jadwal Shalat Hari Ini</div>
                    <div id="prayer-time-widget" class="text-lg font-bold mt-1 text-amber-300">Memuat Jadwal Malang...</div>
                    <div id="countdown-widget" class="text-xs text-indigo-100 mt-1">Menghitung waktu shalat...</div>
                </div>
            </div>

            <!-- GRID MENU CEPAT -->
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
                <div onclick="switchTab('akun')" class="bg-white p-5 rounded-xl shadow-sm border border-slate-200 hover:border-indigo-500 cursor-pointer transition group">
                    <div class="w-10 h-10 rounded-lg bg-indigo-50 text-indigo-600 flex items-center justify-center font-bold text-lg mb-3 group-hover:scale-110 transition">👤</div>
                    <h3 class="font-bold text-slate-800">Akun & Jadwal Saya</h3>
                    <p class="text-xs text-slate-500 mt-1">Login anggota, sinkron kalender HP, alarm, dan pengisian slot imtaq/jumat.</p>
                </div>
                <div onclick="switchTab('absensi')" class="bg-white p-5 rounded-xl shadow-sm border border-slate-200 hover:border-indigo-500 cursor-pointer transition group">
                    <div class="w-10 h-10 rounded-lg bg-blue-50 text-blue-600 flex items-center justify-center font-bold text-lg mb-3 group-hover:scale-110 transition">✍️</div>
                    <h3 class="font-bold text-slate-800">Absensi TTD Digital</h3>
                    <p class="text-xs text-slate-500 mt-1">Isi daftar hadir kegiatan BDI lengkap dengan tanda tangan digital resmi.</p>
                </div>
                <div onclick="switchTab('divisi')" class="bg-white p-5 rounded-xl shadow-sm border border-slate-200 hover:border-indigo-500 cursor-pointer transition group">
                    <div class="w-10 h-10 rounded-lg bg-purple-50 text-purple-600 flex items-center justify-center font-bold text-lg mb-3 group-hover:scale-110 transition">📂</div>
                    <h3 class="font-bold text-slate-800">5 Divisi BDI</h3>
                    <p class="text-xs text-slate-500 mt-1">Dakwah, Pendidikan, Sarpras, Humas, dan Media. Kelola piket & jobdesk.</p>
                </div>
                <div onclick="switchTab('phbi')" class="bg-white p-5 rounded-xl shadow-sm border border-slate-200 hover:border-indigo-500 cursor-pointer transition group">
                    <div class="w-10 h-10 rounded-lg bg-amber-50 text-amber-600 flex items-center justify-center font-bold text-lg mb-3 group-hover:scale-110 transition">🎪</div>
                    <h3 class="font-bold text-slate-800">Kepanitiaan PHBI</h3>
                    <p class="text-xs text-slate-500 mt-1">Isra Mi'raj, Maulid, Ramadhan, dengan Ketupel, Waketupel, dan Sie.</p>
                </div>
            </div>

            <!-- TRANSMARANSI AMAL JUMAT & DUKA (PUBLIK) -->
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <div class="bg-white rounded-xl p-5 shadow-sm border border-slate-200">
                    <div class="flex justify-between items-center mb-4">
                        <h3 class="font-bold text-slate-800 flex items-center gap-2">💰 Saldo Amal Jum'at Masjid Nurul Islam</h3>
                        <span id="amal-jumat-total" class="px-3 py-1 bg-emerald-50 text-emerald-700 font-bold text-sm rounded-full">Rp 0</span>
                    </div>
                    <div class="overflow-x-auto">
                        <table class="w-full text-xs text-left">
                            <thead class="bg-slate-100 text-slate-600 uppercase">
                                <tr>
                                    <th class="p-2">Tanggal</th>
                                    <th class="p-2">Keterangan</th>
                                    <th class="p-2 text-right">Jumlah</th>
                                </tr>
                            </thead>
                            <tbody id="public-jumat-list" class="divide-y divide-slate-100">
                                <!-- Data rendered by JS -->
                            </tbody>
                        </table>
                    </div>
                </div>

                <div class="bg-white rounded-xl p-5 shadow-sm border border-slate-200">
                    <div class="flex justify-between items-center mb-4">
                        <h3 class="font-bold text-slate-800 flex items-center gap-2">🤲 Saldo Amal Duka</h3>
                        <span id="amal-duka-total" class="px-3 py-1 bg-blue-50 text-blue-700 font-bold text-sm rounded-full">Rp 0</span>
                    </div>
                    <div class="overflow-x-auto">
                        <table class="w-full text-xs text-left">
                            <thead class="bg-slate-100 text-slate-600 uppercase">
                                <tr>
                                    <th class="p-2">Tanggal</th>
                                    <th class="p-2">Keterangan</th>
                                    <th class="p-2 text-right">Jumlah</th>
                                </tr>
                            </thead>
                            <tbody id="public-duka-list" class="divide-y divide-slate-100">
                                <!-- Data rendered by JS -->
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </section>

        <!-- 2. AKUN ANGGOTA TAB -->
        <section id="tab-akun" class="space-y-6 hidden">
            <div class="bg-white rounded-xl p-6 shadow-sm border border-slate-200 max-w-xl mx-auto">
                <div id="member-login-box">
                    <h2 class="text-xl font-bold text-slate-800 mb-1">🔐 Login Akun Anggota BDI</h2>
                    <p class="text-xs text-slate-500 mb-6">Masukkan nama lengkap dan PIN kamu untuk mengakses jadwal piket dan slot tugas pribadi.</p>
                    
                    <div class="space-y-4">
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">Pilih Nama Kamu dari Daftar Anggota:</label>
                            <select id="login-member-name" class="w-full border border-slate-300 rounded-lg p-2.5 text-sm focus:ring-2 focus:ring-indigo-500">
                                <option value="">-- Pilih Anggota BDI SMAN 5 Malang --</option>
                            </select>
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">PIN Keamanan (Default: 1234):</label>
                            <input type="password" id="login-member-pin" placeholder="Masukkan 4 digit PIN" class="w-full border border-slate-300 rounded-lg p-2.5 text-sm focus:ring-2 focus:ring-indigo-500">
                        </div>
                        <div class="flex items-center justify-between text-xs">
                            <a href="#" onclick="alert('Silakan hubungi Sekretaris BPH (atau gunakan menu Reset PIN di Portal BPH) untuk mengatur ulang PIN kamu.'); return false;" class="text-indigo-600 hover:underline">Lupa PIN Akun?</a>
                        </div>
                        <button onclick="handleMemberLogin()" class="w-full bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-2.5 rounded-lg transition text-sm">Masuk ke Akun Saya</button>
                    </div>
                </div>

                <!-- DASHBOARD ANGGOTA (TERSEMBUNYI SEBELUM LOGIN) -->
                <div id="member-dashboard-box" class="hidden space-y-5">
                    <div class="flex items-center justify-between border-b border-slate-200 pb-4">
                        <div>
                            <h3 id="dash-member-title" class="text-lg font-bold text-slate-800">Nama Anggota</h3>
                            <p id="dash-member-meta" class="text-xs text-indigo-600 font-semibold">Kelas • Divisi • Jabatan</p>
                        </div>
                        <button onclick="handleMemberLogout()" class="px-3 py-1.5 bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold rounded-lg transition">Keluar</button>
                    </div>

                    <div class="bg-indigo-50 border border-indigo-200 rounded-xl p-4 text-xs space-y-2">
                        <div class="font-bold text-indigo-900">🔔 Pengingat & Jadwal Piket Saya</div>
                        <p id="dash-member-schedule-desc" class="text-indigo-700">Belum ada tugas terjadwal dalam waktu dekat.</p>
                        <div class="flex gap-2 pt-2">
                            <button onclick="syncGoogleCalendar()" class="px-3 py-1.5 bg-blue-600 hover:bg-blue-700 text-white font-bold rounded-lg shadow transition">📅 Sinkron ke Google Calendar</button>
                            <button onclick="downloadICSFile()" class="px-3 py-1.5 bg-indigo-600 hover:bg-indigo-700 text-white font-bold rounded-lg shadow transition">📥 Unduh File Alarm (.ICS)</button>
                        </div>
                    </div>

                    <!-- KONTROL KHUSUS KOOR/WAKOOR -->
                    <div id="koor-exclusive-panel" class="hidden bg-amber-50 border border-amber-200 rounded-xl p-4 space-y-3">
                        <div class="font-bold text-amber-900 text-xs uppercase tracking-wider flex items-center gap-1.5">
                            ⭐ Panel Khusus Koor / Wakoor Divisi
                        </div>
                        <p class="text-xs text-amber-800">Kamu terdeteksi sebagai Koordinator/Wakil Koordinator divisi. Kamu dapat menambah atau mengubah proker dan slot jadwal piket divisimu.</p>
                        <div class="flex gap-2">
                            <button onclick="openAddDivisionTaskModal()" class="px-3 py-1.5 bg-amber-600 hover:bg-amber-700 text-white text-xs font-bold rounded-lg transition">+ Tambah Tugas / Piket Divisi</button>
                        </div>
                    </div>

                    <!-- KONTROL KHUSUS KETUPEL / WAKETUPEL / KOOR SIE -->
                    <div id="phbi-exclusive-panel" class="hidden bg-purple-50 border border-purple-200 rounded-xl p-4 space-y-3">
                        <div class="font-bold text-purple-900 text-xs uppercase tracking-wider flex items-center gap-1.5">
                            🎪 Panel Pengurus / Koor Sie Kepanitiaan Aktif
                        </div>
                        <p id="phbi-role-desc" class="text-xs text-purple-800">Kamu memiliki peran khusus dalam kepanitiaan event PHBI aktif.</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- 3. ABSENSI & TTD DIGITAL TAB -->
        <section id="tab-absensi" class="space-y-6 hidden">
            <div class="bg-white rounded-xl p-6 shadow-sm border border-slate-200 max-w-2xl mx-auto space-y-6">
                <div>
                    <h2 class="text-xl font-bold text-slate-800 mb-1">✍️ Absensi Digital & Tanda Tangan</h2>
                    <p class="text-xs text-slate-500">Pilih sesi kegiatan BDI di Masjid Nurul Islam SMAN 5 Malang, pilih nama kamu, status kehadiran, lalu bubuhkan tanda tangan digital pada kotak di bawah.</p>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Pilih Sesi Kegiatan:</label>
                        <select id="abs-session" class="w-full border border-slate-300 rounded-lg p-2.5 text-sm">
                            <option value="Kajian Rutin Jumat">Kajian Rutin Jumat</option>
                            <option value="Imtaq Pagi Selasa">Imtaq Pagi Selasa</option>
                            <option value="Rapat Koordinasi BDI">Rapat Koordinasi BDI</option>
                            <option value="Piket Kebersihan Masjid Nurul Islam">Piket Kebersihan Masjid Nurul Islam</option>
                            <option value="Kepanitiaan PHBI">Kepanitiaan PHBI</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Status Kehadiran:</label>
                        <select id="abs-status" class="w-full border border-slate-300 rounded-lg p-2.5 text-sm">
                            <option value="Hadir">Hadir (Masuk)</option>
                            <option value="Sakit">Sakit</option>
                            <option value="Izin">Izin</option>
                        </select>
                    </div>
                </div>

                <div>
                    <label class="block text-xs font-semibold text-slate-600 mb-1">Nama Anggota (Pilih atau Ketik):</label>
                    <select id="abs-member-select" class="w-full border border-slate-300 rounded-lg p-2.5 text-sm">
                        <option value="">-- Pilih Anggota BDI --</option>
                    </select>
                </div>

                <!-- SIGNATURE PAD -->
                <div>
                    <label class="block text-xs font-semibold text-slate-600 mb-1 flex justify-between">
                        <span>Tanda Tangan Digital (Sentuh dengan jari atau mouse):</span>
                        <button type="button" onclick="clearSignaturePad()" class="text-rose-600 hover:underline">Hapus / Ulangi</button>
                    </label>
                    <div class="border-2 border-dashed border-slate-300 rounded-xl bg-slate-50 overflow-hidden relative touch-none">
                        <canvas id="sig-canvas" width="600" height="200" class="w-full h-40 cursor-crosshair bg-white"></canvas>
                    </div>
                </div>

                <button onclick="submitAttendance()" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 rounded-lg transition text-sm shadow">Kirim Kehadiran & Tanda Tangan</button>
            </div>
        </section>

        <!-- 4. 5 DIVISI BDI TAB -->
        <section id="tab-divisi" class="space-y-6 hidden">
            <div class="flex flex-col md:flex-row justify-between items-start md:items-center gap-4">
                <div>
                    <h2 class="text-xl font-bold text-slate-800">📂 Jobdesk & Jadwal 5 Divisi BDI</h2>
                    <p class="text-xs text-slate-500">Pilih divisi di bawah untuk melihat proker, tugas, serta slot piket di Masjid Nurul Islam.</p>
                </div>
                <!-- DIVISION TABS -->
                <div class="flex flex-wrap gap-1.5" id="div-tab-buttons">
                    <button onclick="selectDivision('Dakwah')" class="px-3 py-1.5 rounded-lg text-xs font-bold bg-indigo-600 text-white transition">Dakwah & Syiar</button>
                    <button onclick="selectDivision('Pendidikan')" class="px-3 py-1.5 rounded-lg text-xs font-bold bg-white text-slate-700 border border-slate-300 transition">Pendidikan</button>
                    <button onclick="selectDivision('Sarpras')" class="px-3 py-1.5 rounded-lg text-xs font-bold bg-white text-slate-700 border border-slate-300 transition">Sarpras</button>
                    <button onclick="selectDivision('Humas')" class="px-3 py-1.5 rounded-lg text-xs font-bold bg-white text-slate-700 border border-slate-300 transition">Humas</button>
                    <button onclick="selectDivision('Media')" class="px-3 py-1.5 rounded-lg text-xs font-bold bg-white text-slate-700 border border-slate-300 transition">Media</button>
                </div>
            </div>

            <!-- DIVISION CONTENT CONTAINER -->
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                <div class="lg:col-span-2 space-y-4">
                    <div class="bg-white rounded-xl p-5 shadow-sm border border-slate-200">
                        <div class="flex justify-between items-center mb-4">
                            <h3 id="current-div-title" class="font-bold text-slate-800 text-base">Divisi Dakwah & Syiar</h3>
                            <span id="current-div-badge" class="px-2.5 py-0.5 rounded-full bg-indigo-50 text-indigo-700 text-xs font-bold">5 Anggota</span>
                        </div>
                        <p id="current-div-desc" class="text-xs text-slate-600 mb-4">Bertanggung jawab atas kelancaran kajian, jadwal imtaq, dan pembinaan ruhiyah anggota.</p>
                        
                        <h4 class="font-bold text-xs text-slate-700 uppercase tracking-wider mb-2">Daftar Jobdesk & Slot Jadwal Piket</h4>
                        <div id="division-tasks-container" class="space-y-2">
                            <!-- Rendered by JS -->
                        </div>
                    </div>
                </div>

                <div class="space-y-4">
                    <div class="bg-white rounded-xl p-5 shadow-sm border border-slate-200 space-y-3">
                        <h3 class="font-bold text-slate-800 text-sm">👑 Pimpinan Divisi</h3>
                        <div id="div-leaders-list" class="space-y-2 text-xs">
                            <!-- Rendered by JS -->
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- 5. STRUKTUR & LIST NAMA ANGGOTA TAB -->
        <section id="tab-struktur" class="space-y-6 hidden">
            <div class="flex flex-col md:flex-row justify-between items-start md:items-center gap-4">
                <div>
                    <h2 class="text-xl font-bold text-slate-800">👥 Struktur Organisasi & List Anggota BDI</h2>
                    <p class="text-xs text-slate-500">Direktori resmi anggota BDI Dhamysoga SMAN 5 Malang (1 Anggota = 1 Data Anti-Dobel).</p>
                </div>
                <div class="flex gap-2">
                    <button onclick="openAddMemberModal()" class="px-3 py-2 bg-indigo-600 hover:bg-indigo-700 text-white font-bold text-xs rounded-lg transition">+ Tambah Anggota</button>
                    <button onclick="exportMembersCSV()" class="px-3 py-2 bg-slate-200 hover:bg-slate-300 text-slate-700 font-bold text-xs rounded-lg transition">📥 Export CSV</button>
                </div>
            </div>

            <!-- SEARCH & FILTER -->
            <div class="bg-white rounded-xl p-4 shadow-sm border border-slate-200 flex flex-wrap gap-3">
                <input type="text" id="member-search-input" oninput="renderMemberDirectory()" placeholder="🔍 Cari nama atau kelas..." class="flex-grow border border-slate-300 rounded-lg px-3 py-2 text-xs focus:ring-2 focus:ring-indigo-500">
                <select id="member-filter-div" onchange="renderMemberDirectory()" class="border border-slate-300 rounded-lg px-3 py-2 text-xs">
                    <option value="">Semua Divisi</option>
                    <option value="Dakwah">Dakwah</option>
                    <option value="Pendidikan">Pendidikan</option>
                    <option value="Sarpras">Sarpras</option>
                    <option value="Humas">Humas</option>
                    <option value="Media">Media</option>
                </select>
                <select id="member-filter-class" onchange="renderMemberDirectory()" class="border border-slate-300 rounded-lg px-3 py-2 text-xs">
                    <option value="">Semua Kelas</option>
                    <option value="X">Kelas X</option>
                    <option value="XI">Kelas XI</option>
                    <option value="XII">Kelas XII</option>
                </select>
            </div>

            <!-- MEMBER TABLE -->
            <div class="bg-white rounded-xl shadow-sm border border-slate-200 overflow-hidden">
                <div class="overflow-x-auto">
                    <table class="w-full text-xs text-left">
                        <thead class="bg-slate-100 text-slate-600 uppercase">
                            <tr>
                                <th class="p-3">No</th>
                                <th class="p-3">Nama Lengkap</th>
                                <th class="p-3">Kelas</th>
                                <th class="p-3">Ikhwat / Akhwat</th>
                                <th class="p-3">Divisi Utama</th>
                                <th class="p-3">Jabatan Utama</th>
                                <th class="p-3 text-right">Aksi</th>
                            </tr>
                        </thead>
                        <tbody id="member-table-body" class="divide-y divide-slate-100">
                            <!-- Rendered by JS -->
                        </tbody>
                    </table>
                </div>
            </div>
        </section>

        <!-- 6. KEPANITIAAN PHBI TAB -->
        <section id="tab-phbi" class="space-y-6 hidden">
            <div class="flex flex-col md:flex-row justify-between items-start md:items-center gap-4">
                <div>
                    <h2 class="text-xl font-bold text-slate-800">🎪 Kepanitiaan Event PHBI Custom</h2>
                    <p class="text-xs text-slate-500">Isra Mi'raj, Maulid Nabi, Pondok Ramadhan, dan event besar lainnya dengan Ketupel, Waketupel, dan Sie.</p>
                </div>
                <button onclick="openCreatePhbiModal()" class="px-3 py-2 bg-indigo-600 hover:bg-indigo-700 text-white font-bold text-xs rounded-lg transition">+ Buat Event PHBI Baru</button>
            </div>

            <!-- EVENT SELECTOR -->
            <div id="phbi-event-tabs" class="flex flex-wrap gap-2">
                <!-- Rendered by JS -->
            </div>

            <!-- ACTIVE EVENT CONTAINER -->
            <div id="phbi-active-container" class="space-y-6">
                <!-- Rendered by JS -->
            </div>
        </section>

        <!-- 7. PORTAL 5 BPH TAB -->
        <section id="tab-pengurus" class="space-y-6 hidden">
            <div id="pengurus-login-box" class="bg-white rounded-xl p-6 shadow-sm border border-slate-200 max-w-md mx-auto">
                <h2 class="text-xl font-bold text-slate-800 mb-1">🔐 Portal 5 Pengurus BPH</h2>
                <p class="text-xs text-slate-500 mb-6">Pilih jabatan BPH dan masukkan password rahasia untuk mengakses kendali penuh.</p>
                
                <div class="space-y-4">
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Pilih Jabatan BPH:</label>
                        <select id="bph-role-select" class="w-full border border-slate-300 rounded-lg p-2.5 text-sm">
                            <option value="Ketua Umum">Ketua Umum (Ketum)</option>
                            <option value="Ketua Ikhwat">Ketua Ikhwat</option>
                            <option value="Ketua Akhwat">Ketua Akhwat</option>
                            <option value="Sekretaris">Sekretaris</option>
                            <option value="Bendahara">Bendahara</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Password BPH (Default: bdi2026):</label>
                        <input type="password" id="bph-password-input" placeholder="Masukkan password" class="w-full border border-slate-300 rounded-lg p-2.5 text-sm">
                    </div>
                    <button onclick="handleBphLogin()" class="w-full bg-purple-600 hover:bg-purple-700 text-white font-bold py-2.5 rounded-lg transition text-sm">Masuk Portal Pengurus</button>
                </div>
            </div>

            <!-- DASHBOARD BPH (TERSEMBUNYI SEBELUM LOGIN) -->
            <div id="pengurus-dashboard-box" class="hidden space-y-6">
                <div class="bg-purple-900 text-white rounded-2xl p-6 shadow-lg flex justify-between items-center">
                    <div>
                        <span class="bg-purple-500 text-white text-xs font-bold px-3 py-1 rounded-full">Portal Terverifikasi</span>
                        <h2 id="bph-welcome-title" class="text-xl font-black mt-2">Selamat Datang, Pengurus BPH</h2>
                        <p class="text-xs text-purple-200 mt-1">Gunakan panel di bawah untuk mengelola absensi, cetak Waka Kurikulum, buku keuangan, dan reset PIN.</p>
                    </div>
                    <button onclick="handleBphLogout()" class="px-4 py-2 bg-white/10 hover:bg-white/20 text-white font-bold text-xs rounded-lg transition">Keluar Portal</button>
                </div>

                <!-- BPH TABS -->
                <div class="flex flex-wrap gap-2 border-b border-slate-200 pb-3">
                    <button onclick="switchBphTab('absensi')" id="bph-tab-absensi" class="px-3 py-1.5 rounded-lg text-xs font-bold bg-purple-600 text-white">Absensi & Cetak Waka Kurikulum</button>
                    <button onclick="switchBphTab('keuangan')" id="bph-tab-keuangan" class="px-3 py-1.5 rounded-lg text-xs font-bold bg-white text-slate-700 border border-slate-300">Buku Keuangan</button>
                    <button onclick="switchBphTab('anggota')" id="bph-tab-anggota" class="px-3 py-1.5 rounded-lg text-xs font-bold bg-white text-slate-700 border border-slate-300">Reset PIN & Database</button>
                </div>

                <!-- BPH SUB-TAB 1: ABSENSI & CETAK WAKA KURIKULUM -->
                <div id="bph-subtab-absensi" class="space-y-4 bg-white rounded-xl p-6 shadow-sm border border-slate-200">
                    <div class="flex justify-between items-center">
                        <div>
                            <h3 class="font-bold text-slate-800 text-base">📄 Lembar Daftar Hadir Resmi Waka Kurikulum</h3>
                            <p class="text-xs text-slate-500">Cetak lembar kehadiran kegiatan BDI Masjid Nurul Islam SMAN 5 Malang lengkap dengan tanda tangan pengesahan.</p>
                        </div>
                        <button onclick="triggerPrintWaka()" class="px-4 py-2 bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-xs rounded-lg shadow transition">🖨️ Cetak Lembar Waka Kurikulum (PDF/A4)</button>
                    </div>

                    <div class="overflow-x-auto">
                        <table class="w-full text-xs text-left">
                            <thead class="bg-slate-100 text-slate-600 uppercase">
                                <tr>
                                    <th class="p-2">No</th>
                                    <th class="p-2">Nama</th>
                                    <th class="p-2">Kelas</th>
                                    <th class="p-2">Sesi</th>
                                    <th class="p-2">Status</th>
                                    <th class="p-2">Waktu</th>
                                    <th class="p-2 text-right">Aksi</th>
                                </tr>
                            </thead>
                            <tbody id="bph-attendance-table" class="divide-y divide-slate-100">
                                <!-- Rendered by JS -->
                            </tbody>
                        </table>
                    </div>
                </div>

                <!-- BPH SUB-TAB 2: KEUANGAN (3 KANTONG) -->
                <div id="bph-subtab-keuangan" class="hidden space-y-6 bg-white rounded-xl p-6 shadow-sm border border-slate-200">
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                        <div class="bg-emerald-50 border border-emerald-200 p-4 rounded-xl">
                            <div class="text-xs font-bold text-emerald-800">Buku 1: Amal Jum'at & Duka</div>
                            <div id="bph-amal-total" class="text-xl font-black text-emerald-900 mt-1">Rp 0</div>
                        </div>
                        <div class="bg-blue-50 border border-blue-200 p-4 rounded-xl">
                            <div class="text-xs font-bold text-blue-800">Buku 2: Kas Rutin Internal</div>
                            <div id="bph-kas-total" class="text-xl font-black text-blue-900 mt-1">Rp 0</div>
                        </div>
                        <div class="bg-purple-50 border border-purple-200 p-4 rounded-xl">
                            <div class="text-xs font-bold text-purple-800">Buku 3: Draft Dana Acara (Privat)</div>
                            <div id="bph-draft-total" class="text-xl font-black text-purple-900 mt-1">Rp 0</div>
                        </div>
                    </div>

                    <div class="flex gap-2">
                        <button onclick="openAddFinanceModal('amal')" class="px-3 py-2 bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-xs rounded-lg">+ Catat Amal Jum'at/Duka</button>
                        <button onclick="openAddFinanceModal('kas')" class="px-3 py-2 bg-blue-600 hover:bg-blue-700 text-white font-bold text-xs rounded-lg">+ Catat Kas Rutin</button>
                        <button onclick="openAddFinanceModal('draft')" class="px-3 py-2 bg-purple-600 hover:bg-purple-700 text-white font-bold text-xs rounded-lg">+ Catat Draft Dana Acara</button>
                    </div>

                    <div class="overflow-x-auto">
                        <table class="w-full text-xs text-left">
                            <thead class="bg-slate-100 text-slate-600 uppercase">
                                <tr>
                                    <th class="p-2">Kategori Buku</th>
                                    <th class="p-2">Tanggal</th>
                                    <th class="p-2">Uraian</th>
                                    <th class="p-2 text-right">Masuk / Keluar</th>
                                    <th class="p-2 text-right">Aksi</th>
                                </tr>
                            </thead>
                            <tbody id="bph-finance-table" class="divide-y divide-slate-100">
                                <!-- Rendered by JS -->
                            </tbody>
                        </table>
                    </div>
                </div>

                <!-- BPH SUB-TAB 3: RESET PIN & DATABASE -->
                <div id="bph-subtab-anggota" class="hidden space-y-4 bg-white rounded-xl p-6 shadow-sm border border-slate-200">
                    <h3 class="font-bold text-slate-800 text-base">🔑 Manajemen Keamanan & Reset PIN Anggota</h3>
                    <p class="text-xs text-slate-500">Sekretaris atau Ketua Umum dapat mengatur ulang PIN anggota yang lupa sandi akunnya.</p>
                    
                    <div class="overflow-x-auto">
                        <table class="w-full text-xs text-left">
                            <thead class="bg-slate-100 text-slate-600 uppercase">
                                <tr>
                                    <th class="p-2">Nama Anggota</th>
                                    <th class="p-2">Kelas</th>
                                    <th class="p-2">Divisi</th>
                                    <th class="p-2">PIN Saat Ini</th>
                                    <th class="p-2 text-right">Aksi Reset PIN</th>
                                </tr>
                            </thead>
                            <tbody id="bph-reset-pin-table" class="divide-y divide-slate-100">
                                <!-- Rendered by JS -->
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- FOOTER -->
    <footer class="mt-12 border-t border-slate-200 bg-white/80 backdrop-blur py-6 px-4 text-center text-xs text-slate-500 no-print">
        <div class="max-w-7xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-4">
            <div class="font-semibold text-slate-700">
                BDI Dhamysoga — Masjid Nurul Islam SMAN 5 Malang
            </div>
            <div class="flex items-center gap-3">
                <span onclick="openDownloadModal()" class="cursor-pointer px-3 py-1 rounded-full bg-blue-50 text-blue-700 font-bold border border-blue-200 hover:bg-blue-100 transition">
                    📲 Download App (PWA / Offline)
                </span>
                <span class="px-2.5 py-0.5 rounded-full bg-indigo-50 text-indigo-700 font-bold border border-indigo-200">
                    v1.0 (Rilis Perdana)
                </span>
            </div>
        </div>
    </footer>

    <!-- === AREA CETAK WAKA KURIKULUM (HANYA MUNCUL SAAT PRINT) === -->
    <div id="print-area-waka" class="print-only p-8 bg-white text-slate-900 font-sans">
        <!-- === POSISI TEMPLATE CETAK ABSEN WAKA KURIKULUM (TEMPEL TEMPLATE ANDA DI SINI) === -->
        <div class="text-center space-y-2 mb-6 border-b-2 border-slate-900 pb-4">
            <div class="flex justify-between items-center">
                <div class="font-bold text-sm">PEMERINTAH PROVINSI JAWA TIMUR<br>DINAS PENDIDIKAN<br>SEKOLAH MENENGAH ATAS NEGERI 5 MALANG</div>
                <div class="text-xs font-semibold">Masjid Nurul Islam</div>
            </div>
            <h1 class="text-xl font-extrabold uppercase tracking-wide mt-4">LEMBAR DAFTAR HADIR KEGIATAN EKSTRAKURIKULER BDI</h1>
            <p id="print-session-title" class="text-sm font-semibold">Sesi: Kajian Rutin Jumat</p>
        </div>

        <table class="w-full text-xs border-collapse border border-slate-800 mb-8">
            <thead>
                <tr class="bg-slate-200">
                    <th class="border border-slate-800 p-2 text-center w-12">No</th>
                    <th class="border border-slate-800 p-2">Nama Lengkap Anggota</th>
                    <th class="border border-slate-800 p-2 text-center w-24">Kelas</th>
                    <th class="border border-slate-800 p-2 text-center w-32">Status</th>
                    <th class="border border-slate-800 p-2 text-center">Tanda Tangan</th>
                </tr>
            </thead>
            <tbody id="print-waka-tbody">
                <!-- Rendered by JS (Hanya Anggota Hadir) -->
            </tbody>
        </table>

        <div class="flex justify-between items-end mt-12 text-xs">
            <div class="space-y-16">
                <div>
                    <p>Mengetahui,</p>
                    <p class="font-bold">Pembina BDI SMAN 5 Malang</p>
                </div>
                <div class="font-bold underline">___________________________</div>
            </div>
            <div class="space-y-16 text-right">
                <div>
                    <p>Malang, <span id="print-current-date"></span></p>
                    <p class="font-bold">Waka Kurikulum SMAN 5 Malang</p>
                </div>
                <div class="font-bold underline">___________________________</div>
            </div>
        </div>
    </div>

    <!-- MODAL DOWNLOAD APP -->
    <div id="modal-download" class="fixed inset-0 bg-black/50 backdrop-blur-sm z-50 hidden flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl p-6 max-w-md w-full space-y-4 shadow-xl">
            <h3 class="font-bold text-lg text-slate-800">📲 Download Super-App BDI Dhamysoga</h3>
            <p class="text-xs text-slate-600">Pilih cara penggunaan aplikasi agar dapat diakses kapan saja:</p>
            <div class="space-y-3 pt-2">
                <button onclick="alert('Di browser HP (Chrome/Safari), ketuk menu titik tiga lalu pilih \"Tambahkan ke Layar Utama\" (Add to Home Screen).'); closeDownloadModal();" class="w-full p-3 bg-indigo-50 hover:bg-indigo-100 text-indigo-900 font-bold rounded-xl text-xs text-left flex items-center gap-3 transition">
                    <span class="text-lg">📱</span>
                    <div>
                        <div>Pasang ke Layar Utama HP (PWA)</div>
                        <div class="text-[10px] text-indigo-700 font-normal">Jadikan aplikasi mandiri tanpa download berulang.</div>
                    </div>
                </button>
                <button onclick="downloadOfflineHTMLFile()" class="w-full p-3 bg-blue-50 hover:bg-blue-100 text-blue-900 font-bold rounded-xl text-xs text-left flex items-center gap-3 transition">
                    <span class="text-lg">💾</span>
                    <div>
                        <div>Unduh File Aplikasi (.html)</div>
                        <div class="text-[10px] text-blue-700 font-normal">Simpan file offline untuk dijalankan tanpa internet.</div>
                    </div>
                </button>
            </div>
            <button onclick="closeDownloadModal()" class="w-full py-2.5 bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold rounded-xl text-xs">Tutup</button>
        </div>
    </div>

    <!-- MODAL TAMBAH ANGGOTA -->
    <div id="modal-add-member" class="fixed inset-0 bg-black/50 backdrop-blur-sm z-50 hidden flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl p-6 max-w-md w-full space-y-4 shadow-xl">
            <h3 class="font-bold text-lg text-slate-800">➕ Tambah Anggota BDI Baru</h3>
            <div class="space-y-3 text-xs">
                <div>
                    <label class="block font-semibold text-slate-600 mb-1">Nama Lengkap:</label>
                    <input type="text" id="new-member-name" placeholder="Nama lengkap siswa" class="w-full border border-slate-300 rounded-lg p-2">
                </div>
                <div class="grid grid-cols-2 gap-2">
                    <div>
                        <label class="block font-semibold text-slate-600 mb-1">Kelas:</label>
                        <select id="new-member-class" class="w-full border border-slate-300 rounded-lg p-2">
                            <option value="X">Kelas X</option>
                            <option value="XI">Kelas XI</option>
                            <option value="XII">Kelas XII</option>
                        </select>
                    </div>
                    <div>
                        <label class="block font-semibold text-slate-600 mb-1">Ikhwat / Akhwat:</label>
                        <select id="new-member-gender" class="w-full border border-slate-300 rounded-lg p-2">
                            <option value="Ikhwat">Ikhwat (Putra)</option>
                            <option value="Akhwat">Akhwat (Putri)</option>
                        </select>
                    </div>
                </div>
                <div class="grid grid-cols-2 gap-2">
                    <div>
                        <label class="block font-semibold text-slate-600 mb-1">Divisi Utama:</label>
                        <select id="new-member-div" class="w-full border border-slate-300 rounded-lg p-2">
                            <option value="Dakwah">Dakwah</option>
                            <option value="Pendidikan">Pendidikan</option>
                            <option value="Sarpras">Sarpras</option>
                            <option value="Humas">Humas</option>
                            <option value="Media">Media</option>
                        </select>
                    </div>
                    <div>
                        <label class="block font-semibold text-slate-600 mb-1">Jabatan Utama:</label>
                        <select id="new-member-role" class="w-full border border-slate-300 rounded-lg p-2">
                            <option value="Anggota">Anggota</option>
                            <option value="Koordinator">Koordinator Divisi</option>
                            <option value="Wakil Koordinator">Wakil Koordinator</option>
                            <option value="BPH">BPH</option>
                        </select>
                    </div>
                </div>
            </div>
            <div class="flex gap-2 pt-2">
                <button onclick="saveNewMember()" class="flex-1 bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-2 rounded-xl text-xs">Simpan Anggota</button>
                <button onclick="closeAddMemberModal()" class="py-2 px-4 bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold rounded-xl text-xs">Batal</button>
            </div>
        </div>
    </div>

    <!-- MAIN APP SCRIPT -->
    <script>
        // --- INITIAL APP STATE & DATA ---
        let appState = {
            currentTab: 'beranda',
            currentDivision: 'Dakwah',
            loggedInMember: null,
            loggedInBph: null,
            activePhbiEventId: 'ev-1',
            members: [
                { id: 1, name: "Ahmad Fauzan", kelas: "XI", gender: "Ikhwat", divisi: "Dakwah", role: "Koordinator", pin: "1234" },
                { id: 2, name: "Siti Aisyah", kelas: "XI", gender: "Akhwat", divisi: "Pendidikan", role: "Koordinator", pin: "1234" },
                { id: 3, name: "Muhammad Al Fatih", kelas: "X", gender: "Ikhwat", divisi: "Sarpras", role: "Anggota", pin: "1234" },
                { id: 4, name: "Fatimah Zahra", kelas: "XII", gender: "Akhwat", divisi: "Humas", role: "Wakil Koordinator", pin: "1234" },
                { id: 5, name: "Zaid bin Tsabit", kelas: "XI", gender: "Ikhwat", divisi: "Media", role: "Anggota", pin: "1234" }
            ],
            attendance: [
                { id: 1, name: "Ahmad Fauzan", kelas: "XI", session: "Kajian Rutin Jumat", status: "Hadir", time: "2026-06-05 07:30", sig: "" },
                { id: 2, name: "Siti Aisyah", kelas: "XI", session: "Kajian Rutin Jumat", status: "Hadir", time: "2026-06-05 07:32", sig: "" }
            ],
            amalJumat: [
                { id: 1, date: "2026-06-05", desc: "Amal Jumat Masjid Nurul Islam Pekan 1", amount: 450000, type: "masuk" },
                { id: 2, date: "2026-05-29", desc: "Amal Jumat Masjid Nurul Islam Pekan 4", amount: 380000, type: "masuk" }
            ],
            amalDuka: [
                { id: 1, date: "2026-05-15", desc: "Kotak Amal Duka BDI", amount: 250000, type: "masuk" }
            ],
            kasRutin: [
                { id: 1, date: "2026-06-01", desc: "Iuran Kas Pengurus BDI", amount: 50000, type: "masuk" }
            ],
            draftDana: [
                { id: 1, date: "2026-06-03", desc: "Estimasi Proposal Isra Mi'raj (Belum Fix)", amount: 1500000, type: "keluar" }
            ],
            divisions: {
                Dakwah: { title: "Divisi Dakwah & Syiar", desc: "Bertanggung jawab atas kajian rutin, jadwal imtaq, dan pembinaan keislaman di Masjid Nurul Islam.", leaders: ["Ahmad Fauzan (Koor)", "Zaid (Wakoor)"], tasks: [{ id: 1, name: "Petugas Imtaq Pagi Selasa", assignee: "Ahmad Fauzan", scope: "Semua Anggota BDI" }, { id: 2, name: "Petugas Khatib / Imam Jumat", assignee: "Slot Kosong (Isi Mandiri)", scope: "Semua Anggota BDI" }] },
                Pendidikan: { title: "Divisi Pendidikan", desc: "Mengelola halaqah tahfidz, mentoring belajar agama, dan literasi islami.", leaders: ["Siti Aisyah (Koor)"], tasks: [{ id: 1, name: "Pendamping Halaqah Tahfidz", assignee: "Siti Aisyah", scope: "Khusus Divisi" }] },
                Sarpras: { title: "Divisi Sarana & Prasarana", desc: "Merawat kebersihan dan inventaris Masjid Nurul Islam SMAN 5 Malang.", leaders: ["Muhammad Al Fatih (Koor)"], tasks: [{ id: 1, name: "Piket Kebersihan Masjid Jumat Sore", assignee: "Muhammad Al Fatih", scope: "Semua Anggota BDI" }] },
                Humas: { title: "Divisi Hubungan Masyarakat", desc: "Menjalin komunikasi antar ekstrakurikuler dan informasi kegiatan dakwah.", leaders: ["Fatimah Zahra (Koor)"], tasks: [{ id: 1, name: "Koordinasi Antar Ekstrakurikuler", assignee: "Fatimah Zahra", scope: "Khusus Divisi" }] },
                Media: { title: "Divisi Media & Kreatif", desc: "Mengelola dokumentasi galeri, poster dakwah, dan publikasi media sosial BDI Dhamysoga.", leaders: ["Zaid bin Tsabit (Koor)"], tasks: [{ id: 1, name: "Desain Poster Kajian Jumat", assignee: "Zaid bin Tsabit", scope: "Khusus Divisi" }] }
            },
            phbiEvents: [
                {
                    id: 'ev-1',
                    title: 'Peringatan Isra Mi\'raj Nabi Muhammad SAW 1447 H',
                    date: '2026-07-20',
                    location: 'Masjid Nurul Islam SMAN 5 Malang',
                    ketupel: 'Ahmad Fauzan',
                    waketupel: 'Siti Aisyah',
                    sies: [
                        { name: 'Sie Acara & Imtaq', koor: 'Fatimah Zahra', tasks: [{ name: 'Menyusun susunan acara & teks MC', done: true }] },
                        { name: 'Sie Perkap & Perlengkapan', koor: 'Muhammad Al Fatih', tasks: [{ name: 'Menyiapkan sound system masjid', done: false }] }
                    ]
                }
            ]
        };

        // --- LOCAL STORAGE PERSISTENCE ---
        function saveToStorage() {
            try { localStorage.setItem('bdi_dhamysoga_state', JSON.stringify(appState)); } catch(e) {}
        }
        function loadFromStorage() {
            try {
                const saved = localStorage.getItem('bdi_dhamysoga_state');
                if (saved) { appState = JSON.parse(saved); }
            } catch(e) {}
        }

        // --- NAVIGATION ---
        function switchTab(tabId) {
            appState.currentTab = tabId;
            const tabs = ['beranda', 'akun', 'absensi', 'divisi', 'struktur', 'phbi', 'pengurus'];
            tabs.forEach(t => {
                const el = document.getElementById(`tab-${t}`);
                const btn = document.getElementById(`nav-${t}`);
                if (el) el.classList.toggle('hidden', t !== tabId);
                if (btn) {
                    if (t === tabId) {
                        btn.className = "px-3 py-1.5 rounded-lg text-sm font-medium bg-white text-blue-900 shadow transition";
                    } else {
                        btn.className = "px-3 py-1.5 rounded-lg text-sm font-medium hover:bg-white/10 transition";
                    }
                }
            });
            renderCurrentTab();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function renderCurrentTab() {
            if (appState.currentTab === 'beranda') renderBeranda();
            else if (appState.currentTab === 'akun') renderAkun();
            else if (appState.currentTab === 'absensi') renderAbsensi();
            else if (appState.currentTab === 'divisi') renderDivisi();
            else if (appState.currentTab === 'struktur') renderMemberDirectory();
            else if (appState.currentTab === 'phbi') renderPhbiEvents();
            else if (appState.currentTab === 'pengurus') renderPengurus();
        }

        // --- BERANDA WIDGETS ---
        function renderBeranda() {
            // Prayer times Malang simulation
            document.getElementById('prayer-time-widget').innerText = "Dzuhur: 11:38 • Ashar: 14:58 • Maghrib: 17:22";
            document.getElementById('countdown-widget').innerText = "Menuju Ashar: 1 jam 20 menit lagi";

            // Amal Jumat Public List
            let totalJumat = 0;
            let jumatHtml = '';
            appState.amalJumat.forEach(item => {
                totalJumat += item.amount;
                jumatHtml += `<tr><td class="p-2">${item.date}</td><td class="p-2">${item.desc}</td><td class="p-2 text-right font-bold text-emerald-600">Rp ${item.amount.toLocaleString()}</td></tr>`;
            });
            document.getElementById('public-jumat-total').innerText = `Rp ${totalJumat.toLocaleString()}`;
            document.getElementById('public-jumat-list').innerHTML = jumatHtml || '<tr><td colspan="3" class="p-3 text-center text-slate-400">Belum ada catatan amal jumat.</td></tr>';

            // Amal Duka Public List
            let totalDuka = 0;
            let dukaHtml = '';
            appState.amalDuka.forEach(item => {
                totalDuka += item.amount;
                dukaHtml += `<tr><td class="p-2">${item.date}</td><td class="p-2">${item.desc}</td><td class="p-2 text-right font-bold text-blue-600">Rp ${item.amount.toLocaleString()}</td></tr>`;
            });
            document.getElementById('amal-duka-total').innerText = `Rp ${totalDuka.toLocaleString()}`;
            document.getElementById('public-duka-list').innerHTML = dukaHtml || '<tr><td colspan="3" class="p-3 text-center text-slate-400">Belum ada catatan amal duka.</td></tr>';
        }

        // --- AKUN ANGGOTA ---
        function renderAkun() {
            const select = document.getElementById('login-member-name');
            select.innerHTML = '<option value="">-- Pilih Anggota BDI SMAN 5 Malang --</option>';
            appState.members.forEach(m => {
                select.innerHTML += `<option value="${m.name}">${m.name} (${m.kelas} - Divisi ${m.divisi})</option>`;
            });

            if (appState.loggedInMember) {
                document.getElementById('member-login-box').classList.add('hidden');
                document.getElementById('member-dashboard-box').classList.remove('hidden');
                document.getElementById('dash-member-title').innerText = appState.loggedInMember.name;
                document.getElementById('dash-member-meta').innerText = `Kelas ${appState.loggedInMember.kelas} • ${appState.loggedInMember.gender} • Divisi ${appState.loggedInMember.divisi} (${appState.loggedInMember.role})`;
                document.getElementById('dash-member-schedule-desc').innerText = `Jadwal piket aktif: ${appState.loggedInMember.name} bertugas di Masjid Nurul Islam pekan ini.`;

                // Show koor panel if koor/wakoor
                const isKoor = ['Koordinator', 'Wakil Koordinator'].includes(appState.loggedInMember.role);
                document.getElementById('koor-exclusive-panel').classList.toggle('hidden', !isKoor);
            } else {
                document.getElementById('member-login-box').classList.remove('hidden');
                document.getElementById('member-dashboard-box').classList.add('hidden');
            }
        }

        function handleMemberLogin() {
            const name = document.getElementById('login-member-name').value;
            const pin = document.getElementById('login-member-pin').value;
            if (!name) { alert('Silakan pilih nama anggota terlebih dahulu.'); return; }
            const member = appState.members.find(m => m.name === name);
            if (member && member.pin === pin) {
                appState.loggedInMember = member;
                renderAkun();
                alert(`Selamat datang kembali, ${member.name}!`);
            } else {
                alert('PIN salah! Default PIN untuk akun baru adalah 1234.');
            }
        }

        function handleMemberLogout() {
            appState.loggedInMember = null;
            renderAkun();
        }

        function syncGoogleCalendar() {
            alert('Membuka Sinkronisasi Google Calendar untuk Masjid Nurul Islam SMAN 5 Malang...');
            window.open('https://calendar.google.com/calendar/render?action=TEMPLATE&text=Jadwal+Piket+BDI+Dhamysoga&details=Piket+masjid+dan+tugas+imtaq+BDI+SMAN+5+Malang', '_blank');
        }

        function downloadICSFile() {
            const icsContent = `BEGIN:VCALENDAR\nVERSION:2.0\nPRODID:-//BDI Dhamysoga//Jadwal Piket//ID\nBEGIN:VEVENT\nSUMMARY:Jadwal Piket BDI Masjid Nurul Islam\nDESCRIPTION:Tugas piket dan imtaq rutin BDI SMAN 5 Malang\nDTSTART:20260610T060000Z\nDTEND:20260610T070000Z\nBEGIN:VALARM\nTRIGGER:-PT30M\nACTION:DISPLAY\nDESCRIPTION:Pengingat: 30 menit lagi jadwal piket BDI\nEND:VALARM\nEND:VEVENT\nEND:VCALENDAR`;
            const blob = new Blob([icsContent], { type: 'text/calendar;charset=utf-8' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = 'Jadwal_BDI_Dhamysoga.ics';
            a.click();
        }

        // --- ABSENSI & TTD ---
        let sigCanvas, sigCtx, isDrawing = false;
        function renderAbsensi() {
            const select = document.getElementById('abs-member-select');
            select.innerHTML = '<option value="">-- Pilih Anggota BDI --</option>';
            appState.members.forEach(m => {
                select.innerHTML += `<option value="${m.name}">${m.name} (${m.kelas} - Divisi ${m.divisi})</option>`;
            });

            // Init canvas
            sigCanvas = document.getElementById('sig-canvas');
            if (sigCanvas) {
                sigCtx = sigCanvas.getContext('2d');
                sigCtx.strokeStyle = '#000';
                sigCtx.lineWidth = 2;
                sigCtx.lineCap = 'round';

                sigCanvas.onmousedown = startDraw;
                sigCanvas.onmousemove = draw;
                window.onmouseup = stopDraw;

                sigCanvas.ontouchstart = (e) => { startDraw(e.touches[0]); e.preventDefault(); };
                sigCanvas.ontouchmove = (e) => { draw(e.touches[0]); e.preventDefault(); };
                window.ontouchend = stopDraw;
            }
        }

        function startDraw(e) {
            isDrawing = true;
            const rect = sigCanvas.getBoundingClientRect();
            sigCtx.beginPath();
            sigCtx.moveTo(e.clientX - rect.left, e.clientY - rect.top);
        }

        function draw(e) {
            if (!isDrawing) return;
            const rect = sigCanvas.getBoundingClientRect();
            sigCtx.lineTo(e.clientX - rect.left, e.clientY - rect.top);
            sigCtx.stroke();
        }

        function stopDraw() { isDrawing = false; }

        function clearSignaturePad() {
            if (sigCtx) sigCtx.clearRect(0, 0, sigCanvas.width, sigCanvas.height);
        }

        function submitAttendance() {
            const session = document.getElementById('abs-session').value;
            const status = document.getElementById('abs-status').value;
            const name = document.getElementById('abs-member-select').value;
            if (!name) { alert('Silakan pilih nama anggota terlebih dahulu.'); return; }

            const member = appState.members.find(m => m.name === name);
            const kelas = member ? member.kelas : 'X';
            const now = new Date().toISOString().replace('T', ' ').substring(0, 16);
            const sigData = sigCanvas.toDataURL();

            appState.attendance.push({
                id: Date.now(),
                name: name,
                kelas: kelas,
                session: session,
                status: status,
                time: now,
                sig: sigData
            });
            saveToStorage();
            alert(`Absensi ${status} untuk ${name} berhasil disimpan!`);
            clearSignaturePad();
        }

        // --- 5 DIVISI BDI ---
        function selectDivision(divName) {
            appState.currentDivision = divName;
            const div = appState.divisions[divName];
            document.getElementById('current-div-title').innerText = div.title;
            document.getElementById('current-div-desc').innerText = div.desc;

            let leadersHtml = '';
            div.leaders.forEach(l => { leadersHtml += `<div class="p-2 bg-slate-50 rounded-lg border border-slate-200 font-semibold text-slate-700">👤 ${l}</div>`; });
            document.getElementById('div-leaders-list').innerHTML = leadersHtml;

            let tasksHtml = '';
            div.tasks.forEach((t, idx) => {
                tasksHtml += `
                    <div class="p-3 bg-slate-50 rounded-xl border border-slate-200 flex items-center justify-between">
                        <div>
                            <div class="font-bold text-slate-800 text-xs">${t.name}</div>
                            <div class="text-[10px] text-indigo-600 mt-0.5">Petugas: <b>${t.assignee}</b> (${t.scope})</div>
                        </div>
                        <button onclick="takeDivisionSlot('${divName}', ${idx})" class="px-2.5 py-1 bg-indigo-600 hover:bg-indigo-700 text-white font-bold text-[10px] rounded-lg transition">✍️ Isi Slot Ini</button>
                    </div>
                `;
            });
            document.getElementById('division-tasks-container').innerHTML = tasksHtml;
        }

        function takeDivisionSlot(divName, taskIdx) {
            if (!appState.loggedInMember) {
                alert('Silakan login terlebih dahulu melalui menu "Akun Anggota" untuk mengambil slot tugas.');
                switchTab('akun');
                return;
            }
            appState.divisions[divName].tasks[taskIdx].assignee = appState.loggedInMember.name;
            saveToStorage();
            selectDivision(divName);
            alert(`Berhasil! Kamu (${appState.loggedInMember.name}) telah mengisi slot tugas ini.`);
        }

        // --- STRUKTUR & MEMBER DIRECTORY ---
        function renderMemberDirectory() {
            const search = document.getElementById('member-search-input').value.toLowerCase();
            const filterDiv = document.getElementById('member-filter-div').value;
            const filterClass = document.getElementById('member-filter-class').value;

            const tbody = document.getElementById('member-table-body');
            tbody.innerHTML = '';

            let count = 1;
            appState.members.forEach((m, idx) => {
                if (search && !m.name.toLowerCase().includes(search)) return;
                if (filterDiv && m.divisi !== filterDiv) return;
                if (filterClass && m.kelas !== filterClass) return;

                tbody.innerHTML += `
                    <tr>
                        <td class="p-3">${count++}</td>
                        <td class="p-3 font-bold text-slate-800">${m.name}</td>
                        <td class="p-3">${m.kelas}</td>
                        <td class="p-3">${m.gender}</td>
                        <td class="p-3"><span class="px-2 py-0.5 bg-indigo-50 text-indigo-700 font-bold rounded-full text-[10px]">${m.divisi}</span></td>
                        <td class="p-3">${m.role}</td>
                        <td class="p-3 text-right">
                            <button onclick="deleteMember(${idx})" class="text-rose-600 hover:underline font-bold">Hapus</button>
                        </td>
                    </tr>
                `;
            });
        }

        function openAddMemberModal() { document.getElementById('modal-add-member').classList.remove('hidden'); }
        function closeAddMemberModal() { document.getElementById('modal-add-member').classList.add('hidden'); }

        function saveNewMember() {
            const name = document.getElementById('new-member-name').value.trim();
            const kelas = document.getElementById('new-member-class').value;
            const gender = document.getElementById('new-member-gender').value;
            const divisi = document.getElementById('new-member-div').value;
            const role = document.getElementById('new-member-role').value;

            if (!name) { alert('Nama lengkap wajib diisi.'); return; }
            if (appState.members.some(m => m.name.toLowerCase() === name.toLowerCase())) {
                alert('Nama anggota sudah terdaftar! (Aturan 1 Anggota = 1 Data Anti-Dobel)');
                return;
            }

            appState.members.push({ id: Date.now(), name, kelas, gender, divisi, role, pin: '1234' });
            saveToStorage();
            closeAddMemberModal();
            renderMemberDirectory();
            alert(`Anggota ${name} berhasil ditambahkan! PIN default: 1234`);
        }

        function deleteMember(idx) {
            if (confirm('Yakin ingin menghapus anggota ini?')) {
                appState.members.splice(idx, 1);
                saveToStorage();
                renderMemberDirectory();
            }
        }

        function exportMembersCSV() {
            let csv = 'No,Nama,Kelas,Gender,Divisi,Jabatan\n';
            appState.members.forEach((m, i) => {
                csv += `${i+1},"${m.name}",${m.kelas},${m.gender},${m.divisi},${m.role}\n`;
            });
            const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = 'Daftar_Anggota_BDI_Dhamysoga.csv';
            a.click();
        }

        // --- KEPANITIAAN PHBI ---
        function renderPhbiEvents() {
            const tabsContainer = document.getElementById('phbi-event-tabs');
            tabsContainer.innerHTML = '';
            appState.phbiEvents.forEach(ev => {
                const active = ev.id === appState.activePhbiEventId;
                tabsContainer.innerHTML += `<button onclick="switchPhbiEvent('${ev.id}')" class="px-3 py-1.5 rounded-lg text-xs font-bold ${active ? 'bg-indigo-600 text-white' : 'bg-white text-slate-700 border border-slate-300'}">${ev.title}</button>`;
            });

            const ev = appState.phbiEvents.find(e => e.id === appState.activePhbiEventId);
            if (!ev) return;

            let siesHtml = '';
            ev.sies.forEach((s, sIdx) => {
                let tasksHtml = '';
                s.tasks.forEach((t, tIdx) => {
                    tasksHtml += `<div class="flex items-center gap-2 text-xs py-1"><input type="checkbox" ${t.done ? 'checked' : ''} onclick="togglePhbiTask('${ev.id}', ${sIdx}, ${tIdx})"><span class="${t.done ? 'line-through text-slate-400' : 'text-slate-700'}">${t.name}</span></div>`;
                });

                siesHtml += `
                    <div class="bg-white rounded-xl p-5 shadow-sm border border-slate-200 space-y-3">
                        <div class="flex justify-between items-center">
                            <h4 class="font-bold text-slate-800 text-sm">📌 ${s.name}</h4>
                            <span class="text-xs text-indigo-600 font-semibold">Koor: ${s.koor}</span>
                        </div>
                        <div class="space-y-1">${tasksHtml}</div>
                        <div class="pt-2 flex gap-2">
                            <input type="text" id="new-task-${ev.id}-${sIdx}" placeholder="Tambah jobdesk..." class="flex-grow border border-slate-300 rounded-lg px-2 py-1 text-xs">
                            <button onclick="addPhbiTask('${ev.id}', ${sIdx})" class="px-3 py-1 bg-indigo-600 text-white text-xs font-bold rounded-lg">+ Tambah</button>
                        </div>
                    </div>
                `;
            });

            document.getElementById('phbi-active-container').innerHTML = `
                <div class="bg-gradient-to-r from-purple-800 to-indigo-900 rounded-2xl p-6 text-white space-y-3 shadow-lg">
                    <span class="px-3 py-1 bg-amber-400 text-slate-900 text-xs font-bold rounded-full">Event Aktif</span>
                    <h3 class="text-xl font-black">${ev.title}</h3>
                    <div class="text-xs text-purple-200 grid grid-cols-1 sm:grid-cols-3 gap-2 pt-2">
                        <div>📅 Tanggal: <b>${ev.date}</b></div>
                        <div>📍 Lokasi: <b>${ev.location}</b></div>
                        <div>👑 Ketupel: <b>${ev.ketupel}</b> | Waketupel: <b>${ev.waketupel}</b></div>
                    </div>
                </div>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-4">${siesHtml}</div>
            `;
        }

        function switchPhbiEvent(id) {
            appState.activePhbiEventId = id;
            renderPhbiEvents();
        }

        function togglePhbiTask(evId, sIdx, tIdx) {
            const ev = appState.phbiEvents.find(e => e.id === evId);
            if (ev) {
                ev.sies[sIdx].tasks[tIdx].done = !ev.sies[sIdx].tasks[tIdx].done;
                saveToStorage();
                renderPhbiEvents();
            }
        }

        function addPhbiTask(evId, sIdx) {
            const input = document.getElementById(`new-task-${evId}-${sIdx}`);
            const val = input.value.trim();
            if (!val) return;
            const ev = appState.phbiEvents.find(e => e.id === evId);
            if (ev) {
                ev.sies[sIdx].tasks.push({ name: val, done: false });
                saveToStorage();
                renderPhbiEvents();
            }
        }

        function openCreatePhbiModal() {
            const title = prompt('Masukkan Nama Event PHBI (Contoh: Maulid Nabi 1448 H):');
            if (!title) return;
            const newEv = {
                id: 'ev-' + Date.now(),
                title: title,
                date: '2026-10-15',
                location: 'Masjid Nurul Islam SMAN 5 Malang',
                ketupel: 'Ahmad Fauzan',
                waketupel: 'Siti Aisyah',
                sies: [
                    { name: 'Sie Acara', koor: 'Fatimah Zahra', tasks: [{ name: 'Menyusun rundown acara', done: false }] }
                ]
            };
            appState.phbiEvents.push(newEv);
            appState.activePhbiEventId = newEv.id;
            saveToStorage();
            renderPhbiEvents();
        }

        // --- PORTAL 5 BPH ---
        function renderPengurus() {
            if (appState.loggedInBph) {
                document.getElementById('pengurus-login-box').classList.add('hidden');
                document.getElementById('pengurus-dashboard-box').classList.remove('hidden');
                document.getElementById('bph-welcome-title').innerText = `Selamat Datang, ${appState.loggedInBph}`;
                renderBphAttendanceTable();
                renderBphFinanceTable();
                renderBphResetPinTable();
            } else {
                document.getElementById('pengurus-login-box').classList.remove('hidden');
                document.getElementById('pengurus-dashboard-box').classList.add('hidden');
            }
        }

        function handleBphLogin() {
            const role = document.getElementById('bph-role-select').value;
            const pass = document.getElementById('bph-password-input').value;
            if (pass === 'bdi2026' || pass === 'admin') {
                appState.loggedInBph = role;
                renderPengurus();
                alert(`Login berhasil sebagai ${role}!`);
            } else {
                alert('Password BPH salah! Default: bdi2026');
            }
        }

        function handleBphLogout() {
            appState.loggedInBph = null;
            renderPengurus();
        }

        function switchBphTab(subTab) {
            ['absensi', 'keuangan', 'anggota'].forEach(t => {
                document.getElementById(`bph-subtab-${t}`).classList.toggle('hidden', t !== subTab);
                const btn = document.getElementById(`bph-tab-${t}`);
                if (t === subTab) {
                    btn.className = "px-3 py-1.5 rounded-lg text-xs font-bold bg-purple-600 text-white";
                } else {
                    btn.className = "px-3 py-1.5 rounded-lg text-xs font-bold bg-white text-slate-700 border border-slate-300";
                }
            });
        }

        function renderBphAttendanceTable() {
            const tbody = document.getElementById('bph-attendance-table');
            tbody.innerHTML = '';
            appState.attendance.forEach((a, idx) => {
                tbody.innerHTML += `
                    <tr>
                        <td class="p-2">${idx+1}</td>
                        <td class="p-2 font-bold">${a.name}</td>
                        <td class="p-2">${a.kelas}</td>
                        <td class="p-2">${a.session}</td>
                        <td class="p-2"><span class="px-2 py-0.5 rounded bg-emerald-50 text-emerald-700 font-bold">${a.status}</span></td>
                        <td class="p-2">${a.time}</td>
                        <td class="p-2 text-right">
                            <button onclick="deleteAttendance(${idx})" class="text-rose-600 hover:underline">Hapus</button>
                        </td>
                    </tr>
                `;
            });
        }

        function deleteAttendance(idx) {
            appState.attendance.splice(idx, 1);
            saveToStorage();
            renderBphAttendanceTable();
        }

        function triggerPrintWaka() {
            // Hanya masukkan siswa Hadir ke tabel cetak Waka Kurikulum
            const printTbody = document.getElementById('print-waka-tbody');
            printTbody.innerHTML = '';
            let count = 1;
            appState.attendance.forEach(a => {
                if (a.status === 'Hadir') {
                    printTbody.innerHTML += `
                        <tr>
                            <td class="border border-slate-800 p-2 text-center">${count++}</td>
                            <td class="border border-slate-800 p-2 font-bold">${a.name}</td>
                            <td class="border border-slate-800 p-2 text-center">${a.kelas}</td>
                            <td class="border border-slate-800 p-2 text-center">${a.status}</td>
                            <td class="border border-slate-800 p-2 text-center h-10">
                                ${a.sig ? `<img src="${a.sig}" class="h-8 mx-auto">` : 'Hadir'}
                            </td>
                        </tr>
                    `;
                }
            });
            document.getElementById('print-current-date').innerText = new Date().toLocaleDateString('id-ID', { day: 'numeric', month: 'long', year: 'numeric' });
            window.print();
        }

        function renderBphFinanceTable() {
            let totalAmal = 0; appState.amalJumat.forEach(i => totalAmal += i.amount); appState.amalDuka.forEach(i => totalAmal += i.amount);
            let totalKas = 0; appState.kasRutin.forEach(i => totalKas += i.amount);
            let totalDraft = 0; appState.draftDana.forEach(i => totalDraft += i.amount);

            document.getElementById('bph-amal-total').innerText = `Rp ${totalAmal.toLocaleString()}`;
            document.getElementById('bph-kas-total').innerText = `Rp ${totalKas.toLocaleString()}`;
            document.getElementById('bph-draft-total').innerText = `Rp ${totalDraft.toLocaleString()}`;

            const tbody = document.getElementById('bph-finance-table');
            tbody.innerHTML = '';
            
            const allFin = [
                ...appState.amalJumat.map(i => ({...i, cat: 'Amal Jum\'at'})),
                ...appState.amalDuka.map(i => ({...i, cat: 'Amal Duka'})),
                ...appState.kasRutin.map(i => ({...i, cat: 'Kas Rutin'})),
                ...appState.draftDana.map(i => ({...i, cat: 'Draft Dana Acara'}))
            ];

            allFin.forEach(f => {
                tbody.innerHTML += `
                    <tr>
                        <td class="p-2 font-semibold text-indigo-600">${f.cat}</td>
                        <td class="p-2">${f.date}</td>
                        <td class="p-2">${f.desc}</td>
                        <td class="p-2 text-right font-bold ${f.type === 'masuk' ? 'text-emerald-600' : 'text-rose-600'}">Rp ${f.amount.toLocaleString()}</td>
                        <td class="p-2 text-right">-</td>
                    </tr>
                `;
            });
        }

        function openAddFinanceModal(category) {
            const desc = prompt(`Masukkan uraian untuk kategori ${category}:`);
            if (!desc) return;
            const amount = parseInt(prompt('Masukkan jumlah nominal (angka):', '0'));
            if (isNaN(amount) || amount <= 0) return;
            const type = prompt('Tipe transaksi (masuk / keluar):', 'masuk') || 'masuk';
            const now = new Date().toISOString().substring(0, 10);

            const item = { id: Date.now(), date: now, desc, amount, type };
            if (category === 'amal') appState.amalJumat.push(item);
            else if (category === 'kas') appState.kasRutin.push(item);
            else if (category === 'draft') appState.draftDana.push(item);

            saveToStorage();
            renderBphFinanceTable();
            renderBeranda();
            alert('Catatan keuangan berhasil ditambahkan!');
        }

        function renderBphResetPinTable() {
            const tbody = document.getElementById('bph-reset-pin-table');
            tbody.innerHTML = '';
            appState.members.forEach((m, idx) => {
                tbody.innerHTML += `
                    <tr>
                        <td class="p-2 font-bold">${m.name}</td>
                        <td class="p-2">${m.kelas}</td>
                        <td class="p-2">${m.divisi}</td>
                        <td class="p-2 font-mono font-bold">${m.pin || '1234'}</td>
                        <td class="p-2 text-right">
                            <button onclick="resetMemberPin(${idx})" class="px-2.5 py-1 bg-amber-500 hover:bg-amber-600 text-white font-bold rounded text-[10px]">Reset PIN ke 1234</button>
                        </td>
                    </tr>
                `;
            });
        }

        function resetMemberPin(idx) {
            appState.members[idx].pin = '1234';
            saveToStorage();
            renderBphResetPinTable();
            alert(`PIN untuk ${appState.members[idx].name} telah direset menjadi 1234.`);
        }

        // --- DOWNLOAD APP MODALS ---
        function openDownloadModal() { document.getElementById('modal-download').classList.remove('hidden'); }
        function closeDownloadModal() { document.getElementById('modal-download').classList.add('hidden'); }

        function downloadOfflineHTMLFile() {
            const htmlContent = document.documentElement.outerHTML;
            const blob = new Blob([htmlContent], { type: 'text/html;charset=utf-8' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = 'BDI_Dhamysoga_SuperApp.html';
            a.click();
            closeDownloadModal();
        }

        // --- INITIALIZE ON LOAD ---
        window.onload = function() {
            loadFromStorage();
            renderCurrentTab();
        };
    </script>
</body>
</html>
