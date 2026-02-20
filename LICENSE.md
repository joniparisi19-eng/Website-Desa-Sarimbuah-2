<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sistem Informasi Desa Digital | Desa Mandiri</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;600;700;800&display=swap" rel="stylesheet">
    <style>
        /* Mengaktifkan scroll halus saat menekan link navigasi */
        html {
            scroll-behavior: smooth;
        }
        body { font-family: 'Plus Jakarta Sans', sans-serif; background-color: #f8fafc; }
        .glass-nav { background: rgba(255, 255, 255, 0.9); backdrop-filter: blur(10px); }
        .hero-gradient { background: linear-gradient(135deg, #065f46 0%, #047857 100%); }
        .stat-card:hover { transform: translateY(-5px); transition: all 0.3s ease; }
        
        /* Memberikan offset agar section tidak tertutup navbar saat di-scroll */
        section {
            scroll-margin-top: 100px;
        }
    </style>
</head>
<body class="text-slate-900">

    <!-- Navigation -->
    <nav class="glass-nav sticky top-0 z-50 border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between h-20 items-center">
                <div class="flex items-center gap-2">
                    <div class="w-10 h-10 bg-emerald-600 rounded-lg flex items-center justify-center text-white font-bold">D</div>
                    <div>
                        <span class="text-xl font-extrabold tracking-tight text-emerald-800 uppercase">DESA<span class="text-slate-700">MANDIRI</span></span>
                        <p class="text-[10px] text-slate-500 font-semibold uppercase tracking-widest">Kecamatan Teladan</p>
                    </div>
                </div>
                <!-- Link Navigasi -->
                <div class="hidden md:flex space-x-8 text-sm font-bold text-slate-600">
                    <a href="#profil" class="hover:text-emerald-600 transition">Profil</a>
                    <a href="#statistik" class="hover:text-emerald-600 transition">Statistik</a>
                    <a href="#anggaran" class="hover:text-emerald-600 transition">Anggaran</a>
                    <a href="#potensi" class="hover:text-emerald-600 transition">Potensi</a>
                    <a href="#layanan" class="bg-emerald-600 text-white px-5 py-2 rounded-full hover:bg-emerald-700 transition">Layanan Online</a>
                </div>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="profil" class="hero-gradient text-white py-24 relative overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 text-center relative z-10">
            <span class="inline-block bg-emerald-500/30 text-emerald-100 text-xs font-bold px-4 py-2 rounded-full mb-6 uppercase tracking-widest">Selamat Datang di Portal Resmi</span>
            <h1 class="text-4xl md:text-6xl font-extrabold mb-6 leading-tight">Menuju Desa Digital yang <br><span class="text-emerald-300">Transparan & Mandiri</span></h1>
            <p class="text-lg md:text-xl text-emerald-50/80 max-w-2xl mx-auto mb-10 leading-relaxed">
                Akses informasi publik, data kependudukan, dan layanan administrasi desa dalam satu genggaman.
            </p>
            <div class="flex flex-wrap justify-center gap-4">
                <a href="#layanan" class="bg-white text-emerald-700 px-8 py-4 rounded-2xl font-bold shadow-xl hover:bg-emerald-50 transition">Ajukan Surat Online</a>
                <a href="#anggaran" class="bg-emerald-800/40 border border-emerald-400/30 backdrop-blur-sm px-8 py-4 rounded-2xl font-bold hover:bg-emerald-800/60 transition">Lihat Realisasi APBDes</a>
            </div>
        </div>
        <!-- Dekorasi Abstrak -->
        <div class="absolute top-0 right-0 w-96 h-96 bg-emerald-400/20 rounded-full blur-3xl -mr-48 -mt-48"></div>
        <div class="absolute bottom-0 left-0 w-96 h-96 bg-emerald-900/40 rounded-full blur-3xl -ml-48 -mb-48"></div>
    </section>

    <!-- Statistik Section -->
    <section id="statistik" class="py-12 -mt-12 max-w-7xl mx-auto px-4">
        <div class="grid grid-cols-2 md:grid-cols-4 gap-4 md:gap-8">
            <div class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100 stat-card">
                <p class="text-slate-500 text-sm font-semibold mb-2">Total Penduduk</p>
                <h3 class="text-3xl font-extrabold text-emerald-600">4.281</h3>
                <p class="text-xs text-slate-400 mt-2">Jiwa</p>
            </div>
            <div class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100 stat-card">
                <p class="text-slate-500 text-sm font-semibold mb-2">Kepala Keluarga</p>
                <h3 class="text-3xl font-extrabold text-emerald-600">1.120</h3>
                <p class="text-xs text-slate-400 mt-2">KK</p>
            </div>
            <div class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100 stat-card">
                <p class="text-slate-500 text-sm font-semibold mb-2">Luas Wilayah</p>
                <h3 class="text-3xl font-extrabold text-emerald-600">850</h3>
                <p class="text-xs text-slate-400 mt-2">Hektar</p>
            </div>
            <div class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100 stat-card">
                <p class="text-slate-500 text-sm font-semibold mb-2">Indeks Desa</p>
                <h3 class="text-3xl font-extrabold text-emerald-600">Maju</h3>
                <p class="text-xs text-slate-400 mt-2">IDM 2024</p>
            </div>
        </div>
    </section>

    <!-- Transparansi Anggaran -->
    <section id="anggaran" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4">
            <div class="flex flex-col md:flex-row justify-between items-end mb-12 gap-6">
                <div class="max-w-xl">
                    <h2 class="text-3xl font-extrabold text-slate-900 mb-4 tracking-tight">Transparansi Dana Desa 2025</h2>
                    <p class="text-slate-500 leading-relaxed">Keterbukaan informasi publik mengenai Anggaran Pendapatan dan Belanja Desa (APBDes) adalah komitmen kami untuk tata kelola yang bersih.</p>
                </div>
            </div>

            <div class="grid md:grid-cols-2 gap-12 items-center">
                <div class="space-y-6">
                    <div>
                        <div class="flex justify-between text-sm font-bold mb-2">
                            <span>Dana Desa (DD)</span>
                            <span class="text-emerald-600">Rp 1.200.000.000</span>
                        </div>
                        <div class="w-full bg-slate-100 h-3 rounded-full overflow-hidden">
                            <div class="bg-emerald-500 h-full w-[100%]"></div>
                        </div>
                    </div>
                    <div>
                        <div class="flex justify-between text-sm font-bold mb-2">
                            <span>Alokasi Dana Desa (ADD)</span>
                            <span class="text-emerald-600">Rp 850.000.000</span>
                        </div>
                        <div class="w-full bg-slate-100 h-3 rounded-full overflow-hidden">
                            <div class="bg-emerald-400 h-full w-[100%]"></div>
                        </div>
                    </div>
                    <div class="pt-6 border-t border-slate-100 mt-6">
                        <div class="flex justify-between items-center bg-emerald-50 p-4 rounded-2xl">
                            <span class="font-bold text-emerald-800">Total APBDes 2025</span>
                            <span class="text-xl font-black text-emerald-700 text-center">Rp 2.170.000.000</span>
                        </div>
                    </div>
                </div>
                <div class="bg-slate-900 rounded-[2.5rem] p-10 text-white relative overflow-hidden group">
                    <div class="relative z-10">
                        <h4 class="text-2xl font-bold mb-4 leading-tight">Prioritas Penggunaan Dana Desa</h4>
                        <ul class="space-y-4 text-slate-400">
                            <li class="flex items-start gap-3">
                                <span class="w-6 h-6 bg-emerald-500 rounded-full flex items-center justify-center text-[10px] text-white shrink-0 mt-1">1</span>
                                <span>Pembangunan Jalan Produksi Pertanian (Dusun 2)</span>
                            </li>
                            <li class="flex items-start gap-3">
                                <span class="w-6 h-6 bg-emerald-500 rounded-full flex items-center justify-center text-[10px] text-white shrink-0 mt-1">2</span>
                                <span>Digitalisasi Layanan Administrasi Balai Desa</span>
                            </li>
                        </ul>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Potensi & Wisata -->
    <section id="potensi" class="py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4">
            <div class="text-center mb-16">
                <h2 class="text-3xl font-extrabold text-slate-900 mb-4">Jelajahi Potensi Desa</h2>
                <p class="text-slate-500 max-w-2xl mx-auto">Mengenal lebih dekat kekayaan alam dan produk lokal yang menjadi penggerak ekonomi Desa Mandiri.</p>
            </div>
            
            <div class="grid md:grid-cols-3 gap-8">
                <div class="group bg-white rounded-[2rem] overflow-hidden shadow-sm border border-slate-100 hover:shadow-xl transition-all">
                    <div class="h-64 bg-slate-200 overflow-hidden relative">
                        <img src="https://images.unsplash.com/photo-1500382017468-9049fed747ef?auto=format&fit=crop&q=80&w=600" alt="Sawah Desa" class="w-full h-full object-cover group-hover:scale-110 transition duration-500">
                        <div class="absolute top-4 left-4 bg-emerald-600 text-white text-[10px] font-bold px-3 py-1 rounded-full uppercase tracking-widest">Pertanian</div>
                    </div>
                    <div class="p-8">
                        <h4 class="text-xl font-bold mb-3">Agrowisata Sawah Terasering</h4>
                        <p class="text-sm text-slate-500 leading-relaxed mb-6">Nikmati keasrian alam pedesaan dengan sistem irigasi tradisional.</p>
                    </div>
                </div>
                <div class="group bg-white rounded-[2rem] overflow-hidden shadow-sm border border-slate-100 hover:shadow-xl transition-all">
                    <div class="h-64 bg-slate-200 overflow-hidden relative">
                        <img src="https://images.unsplash.com/photo-1542831371-29b0f74f9713?auto=format&fit=crop&q=80&w=600" alt="UMKM Desa" class="w-full h-full object-cover group-hover:scale-110 transition duration-500">
                        <div class="absolute top-4 left-4 bg-orange-600 text-white text-[10px] font-bold px-3 py-1 rounded-full uppercase tracking-widest">Produk Lokal</div>
                    </div>
                    <div class="p-8">
                        <h4 class="text-xl font-bold mb-3">Kerajinan Anyaman Bambu</h4>
                        <p class="text-sm text-slate-500 leading-relaxed mb-6">Produk UMKM unggulan yang dikerjakan oleh pengrajin lokal.</p>
                    </div>
                </div>
                <div class="group bg-white rounded-[2rem] overflow-hidden shadow-sm border border-slate-100 hover:shadow-xl transition-all">
                    <div class="h-64 bg-slate-200 overflow-hidden relative">
                        <img src="https://images.unsplash.com/photo-1516259762381-22954d7d3ad2?auto=format&fit=crop&q=80&w=600" alt="Digital Desa" class="w-full h-full object-cover group-hover:scale-110 transition duration-500">
                        <div class="absolute top-4 left-4 bg-blue-600 text-white text-[10px] font-bold px-3 py-1 rounded-full uppercase tracking-widest">Digital</div>
                    </div>
                    <div class="p-8">
                        <h4 class="text-xl font-bold mb-3">Pusat Literasi Digital</h4>
                        <p class="text-sm text-slate-500 leading-relaxed mb-6">Ruang publik untuk belajar teknologi bagi warga desa.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Layanan Online Section -->
    <section id="layanan" class="py-24">
        <div class="max-w-7xl mx-auto px-4 bg-emerald-900 rounded-[3rem] p-12 md:p-20 text-white flex flex-col md:flex-row items-center gap-16 overflow-hidden relative text-center md:text-left">
            <div class="md:w-1/2 relative z-10">
                <h2 class="text-3xl md:text-5xl font-extrabold mb-6 leading-tight">Layanan Mandiri <br>Warga Desa</h2>
                <p class="text-emerald-100/70 text-lg mb-10">Urus surat pengantar atau sampaikan aspirasi Anda tanpa perlu datang ke balai desa.</p>
                <div class="flex flex-wrap justify-center md:justify-start gap-4">
                    <button class="bg-white text-emerald-900 px-8 py-4 rounded-2xl font-black shadow-2xl hover:bg-emerald-50 transition">Dashboard Warga</button>
                </div>
            </div>
            <div class="md:w-1/2 relative">
                <div class="bg-white/5 backdrop-blur-3xl rounded-3xl p-8 border border-white/10 shadow-2xl">
                    <h4 class="font-bold mb-6 text-xl">Statistik Layanan</h4>
                    <div class="space-y-4">
                        <div class="flex justify-between items-center">
                            <span class="text-sm">Surat Selesai</span>
                            <span class="bg-emerald-500 text-[10px] px-3 py-1 rounded-full font-bold">142 Berkas</span>
                        </div>
                        <div class="flex justify-between items-center">
                            <span class="text-sm">Aspirasi Masuk</span>
                            <span class="bg-orange-500 text-[10px] px-3 py-1 rounded-full font-bold">12 Laporan</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-white border-t border-slate-200 py-10">
        <div class="max-w-7xl mx-auto px-4 text-center">
            <div class="flex items-center justify-center gap-2 mb-6">
                <div class="w-8 h-8 bg-emerald-600 rounded flex items-center justify-center text-white font-bold">D</div>
                <span class="text-lg font-extrabold text-emerald-800">DESA MANDIRI</span>
            </div>
            <p class="text-slate-400 text-xs uppercase tracking-widest font-bold">Hak Cipta &copy; 2026 Pemerintah Desa Mandiri.</p>
        </div>
    </footer>

</body>
</html>
