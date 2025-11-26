# web-warid
web
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Simulasi Serangan Malware</title>
    <!-- Memuat Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Konfigurasi Font Inter -->
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;800&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            transition: all 0.5s ease-in-out;
        }
        /* Custom CSS untuk efek glitch */
        .glitch-text {
            animation: glitch 1.5s infinite;
        }
        @keyframes glitch {
            0% { transform: translate(0); }
            20% { transform: translate(-2px, 2px); }
            40% { transform: translate(-2px, -2px); }
            60% { transform: translate(2px, 2px); }
            80% { transform: translate(2px, -2px); }
            100% { transform: translate(0); }
        }
        .error-popup {
            position: absolute;
            background: #ff0000;
            color: white;
            padding: 4px 8px;
            font-size: 0.75rem;
            border: 2px solid black;
            border-radius: 4px;
            pointer-events: none;
            opacity: 0.9;
        }
    </style>
</head>
<body class="bg-gray-50 flex items-center justify-center min-h-screen p-4 transition-colors duration-500" id="app-body">

    <!-- Kontainer Aplikasi Normal -->
    <div id="safe-content" class="bg-white p-8 md:p-12 rounded-xl shadow-2xl max-w-lg w-full text-center transition-opacity duration-1000">
        <h1 class="text-3xl font-bold text-gray-800 mb-4">Selamat Datang di Situs Download Gratis</h1>
        <p class="text-gray-600 mb-6">Kami menawarkan perangkat lunak canggih yang dijamin 100% aman dan legal.</p>
        
        <div class="p-4 bg-green-50 rounded-lg border border-green-200 mb-8">
            <p class="text-green-700 font-medium">✨ Perangkat Lunak Terbaru 2024 (Edisi Pro)</p>
            <p class="text-sm text-green-600">Unduh sekarang untuk mendapatkan fitur premium secara instan.</p>
        </div>

        <button id="download-button" class="bg-blue-600 hover:bg-blue-700 text-white font-extrabold py-3 px-8 rounded-full shadow-lg transform hover:scale-105 transition-all duration-300 active:ring-4 ring-blue-300">
            KLIK UNTUK MENGUNDUH SEKARANG (AMAN!)
        </button>
        
        <p class="text-xs text-gray-400 mt-6">Versi: 1.0.0.92 | Ukuran: 12.5 MB | Lisensi: Gratis</p>
    </div>

    <!-- Kontainer Pesan Malware (Awalnya Tersembunyi) -->
    <div id="malware-overlay" class="fixed inset-0 hidden items-center justify-center text-center p-4 z-50 transition-opacity duration-500">
        <div class="bg-black bg-opacity-90 p-8 rounded-lg">
            <h2 id="malware-message" class="text-5xl md:text-6xl font-extrabold text-red-600 mb-6 glitch-text" style="text-shadow: 2px 2px #00FFFF;">
                SISTEM TERKOMPROMI
            </h2>
            <p id="malware-subtitle" class="text-xl text-yellow-500 font-mono">
                [Akses Anda Telah Ditolak]
            </p>
        </div>
    </div>

    <script type="text/javascript">
        document.getElementById('download-button').addEventListener('click', startInfection);

        const body = document.getElementById('app-body');
        const safeContent = document.getElementById('safe-content');
        const overlay = document.getElementById('malware-overlay');
        const messageHeader = document.getElementById('malware-message');
        const messageSubtitle = document.getElementById('malware-subtitle');
        const totalPopups = 20; // Jumlah pop-up simulasi

        /**
         * Fungsi untuk menghasilkan angka acak dalam rentang min dan max
         * @param {number} min Nilai minimum (inklusif)
         * @param {number} max Nilai maksimum (eksklusif)
         * @returns {number} Angka acak
         */
        function getRandom(min, max) {
            return Math.floor(Math.random() * (max - min)) + min;
        }

        /**
         * Fungsi untuk membuat dan menambahkan elemen "error pop-up" secara acak
         * @param {string} text Teks yang akan ditampilkan dalam pop-up
         */
        function createErrorPopup(text) {
            const popup = document.createElement('div');
            popup.className = 'error-popup';
            popup.textContent = text;
            
            // Posisi acak relatif terhadap viewport
            const top = getRandom(0, window.innerHeight - 30);
            const left = getRandom(0, window.innerWidth - 100);

            popup.style.top = `${top}px`;
            popup.style.left = `${left}px`;
            
            document.body.appendChild(popup);

            // Hilangkan pop-up setelah beberapa saat
            setTimeout(() => {
                popup.remove();
            }, getRandom(1000, 3000));
        }

        /**
         * Fungsi utama untuk memulai simulasi serangan malware
         */
        function startInfection() {
            // 1. Matikan tombol dan ubah tampilan
            safeContent.innerHTML = '<p class="text-lg text-red-600 font-bold">Mengunduh... Tunggu sebentar...</p><div class="w-full bg-gray-200 h-2.5 rounded-full mt-4"><div class="bg-red-600 h-2.5 rounded-full" style="width: 100%"></div></div>';
            
            // 2. Tunda sebelum efek visual dimulai
            setTimeout(() => {
                // Efek visual Instan (Tahap 1: Inversi dan Perubahan Warna)
                body.style.filter = 'invert(100%) hue-rotate(180deg)';
                body.classList.remove('bg-gray-50');
                body.classList.add('bg-black');
                safeContent.classList.add('hidden'); // Sembunyikan konten aman

                // Tampilkan Overlay Malware
                overlay.classList.remove('hidden');
                overlay.style.display = 'flex';

                // 3. Efek Glitch Bertahap (Tahap 2: Pop-up dan pesan panik)
                let popupsCreated = 0;
                const interval = setInterval(() => {
                    if (popupsCreated >= totalPopups) {
                        clearInterval(interval);
                        // Tahap 3: Pesan Akhir
                        setTimeout(finalMessage, 2000);
                        return;
                    }

                    // Tambahkan efek acak ke body (noise/distorsi)
                    if (popupsCreated % 5 === 0) {
                        body.style.filter = `invert(100%) hue-rotate(${getRandom(160, 200)}deg) blur(${getRandom(0, 1)}px)`;
                    }

                    // Teks untuk pop-up acak
                    const errorTexts = [
                        'ERROR: FILE CORRUPTED', 
                        'MEMORI PENUH!', 
                        'DATA HILANG', 
                        'REBOOT GAGAL',
                        'FIREWALL DOWN',
                        'ENKRIPSI DIMULAI',
                        'SYSTEM OVERLOAD'
                    ];

                    createErrorPopup(errorTexts[getRandom(0, errorTexts.length)]);
                    popupsCreated++;
                }, 150); // Buat pop-up setiap 150ms

            }, 1500); // Tunggu 1.5 detik setelah mengklik
        }

        /**
         * Fungsi untuk menampilkan pesan akhir yang menakutkan
         */
        function finalMessage() {
            messageHeader.textContent = "DATA ANDA DIENKRIPSI";
            messageSubtitle.textContent = "Semua file telah dikunci. Hubungi [404] untuk petunjuk.";
            messageHeader.classList.remove('text-red-600');
            messageHeader.classList.add('text-red-800', 'text-shadow-none');
            messageSubtitle.classList.add('font-bold', 'text-white');
            body.style.filter = 'grayscale(100%)'; // Filter lebih statis
        }

        // Setup Firestore/Firebase variables (MANDATORY, but not used in this simulation)
        // const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
        // const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : null;
        
        // Catatan: Karena ini hanya simulasi visual, Firestore/Auth tidak diperlukan dan kode init-nya diabaikan.

    </script>
</body>
</html>

