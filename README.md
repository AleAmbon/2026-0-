
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SISTEM_MASA_DEPAN_2026</title>
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            background-color: #000;
            color: #00f2ff;
            font-family: 'Courier New', Courier, monospace;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow-x: hidden;
            padding: 20px;
        }

        /* Background Hujan Kode Matrix */
        #matrix {
            position: fixed;
            top: 0;
            left: 0;
            z-index: -1;
            opacity: 0.2;
        }

        .container {
            background: rgba(0, 10, 20, 0.9);
            border: 2px solid #00f2ff;
            padding: 30px;
            border-radius: 15px;
            text-align: center;
            box-shadow: 0 0 30px rgba(0, 242, 255, 0.4);
            width: 100%;
            max-width: 550px;
        }

        /* Judul Glitch */
        .judul-glitch {
            font-size: clamp(2.2rem, 8vw, 3.8rem);
            font-weight: bold;
            color: #fff;
            text-shadow: 3px 3px #ff0077, -3px -3px #00f2ff;
            margin-bottom: 10px;
            animation: getar 0.2s infinite alternate;
        }

        @keyframes getar {
            from { transform: translate(1px, 1px); }
            to { transform: translate(-1px, -1px); }
        }

        /* Indikator Panah */
        .panah {
            font-size: 2.5rem;
            color: #ff0077;
            margin: 15px 0;
            animation: lompat 0.8s infinite alternate;
            text-shadow: 0 0 15px #ff0077;
        }

        @keyframes lompat {
            from { transform: translateY(0); }
            to { transform: translateY(20px); }
        }

        /* Tombol Cyber */
        .btn-cyber {
            background: #00f2ff;
            color: #000;
            border: none;
            padding: 18px 45px;
            font-size: 1.2rem;
            font-weight: bold;
            text-transform: uppercase;
            cursor: pointer;
            transition: 0.3s;
            clip-path: polygon(10% 0, 100% 0, 90% 100%, 0 100%);
            margin-top: 10px;
            box-shadow: 0 0 20px #00f2ff;
        }

        .btn-cyber:hover {
            background: #ff0077;
            color: #fff;
            box-shadow: 0 0 40px #ff0077;
            transform: scale(1.05);
        }

        /* Konten Utama */
        #konten-utama {
            display: none;
            animation: muncul 1.2s ease-out;
        }

        @keyframes muncul {
            from { opacity: 0; scale: 0.8; }
            to { opacity: 1; scale: 1; }
        }

        .bingkai-foto {
            border: 3px solid #ff0077;
            margin: 20px 0;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 0 25px rgba(255, 0, 119, 0.5);
        }

        .bingkai-foto img {
            width: 100%;
            display: block;
        }

        .teks-sabar {
            color: #ff0077;
            font-weight: bold;
            font-size: 1.3rem;
            margin-bottom: 15px;
            text-shadow: 1px 1px 2px #000;
        }

        .teks-harapan {
            color: #fff;
            font-size: 1rem;
            line-height: 1.7;
            margin-bottom: 25px;
            padding: 15px;
            border-top: 1px solid rgba(0, 242, 255, 0.4);
        }

        .peringatan-uas {
            background: #ff0077;
            color: #fff;
            padding: 15px;
            font-weight: bold;
            border-radius: 10px;
            animation: kedip 0.5s linear infinite;
            border: 2px solid #fff;
        }

        @keyframes kedip {
            50% { opacity: 0.2; }
        }
    </style>
</head>
<body>

    <canvas id="matrix"></canvas>

    <div class="container">
        <div id="halaman-awal">
            <h1 class="judul-glitch">MASUK.2026</h1>
            <p style="letter-spacing: 2px;">[ MEMULAI EPISODE BARU... ]</p>
            <div class="panah">⬇️</div>
            <button class="btn-cyber" onclick="jalankanSistem()">BUKA SEKARANG</button>
        </div>

        <div id="konten-utama">
            <h2 style="color: #00f2ff; margin-bottom: 10px;">> SISTEM BERHASIL DIJALANKAN!</h2>
            
            <div class="bingkai-foto">
                <img src="foto-bersama.jpg" alt="Foto Bersama Kami" onerror="this.src='https://images.unsplash.com/photo-1522071820081-009f0129c71c?auto=format&fit=crop&w=600&q=80'">
            </div>
            
            <p class="teks-sabar">"Tuhan bersama orang-orang sabar.."</p>
            
            <p class="teks-harapan">
                BESAR HARAPAN PADA EPISODE PERJALANAN KALI INI, <br>
                SEMOGA LANGIT MENGANTARKAN BANYAK <br>
                <span style="color: #00f2ff; font-weight: bold; font-size: 1.2rem;">KABAR-KABAR BAIK YAAA,,</span>
            </p>

            <div class="peringatan-uas">
                ⚠️ PERINGATAN SISTEM: <br>
                TANGGAL 05-12 KITA UAS! <br>
                SIAPKAN TUGASMU YA KAWAN!
            </div>
            
            <p style="margin-top: 20px; font-size: 0.8rem; opacity: 0.5;">Diprogram khusus untuk momen 2026</p>
        </div>
    </div>

    <script>
        // Efek Background Matrix (Angka 0 & 1)
        const canvas = document.getElementById('matrix');
        const ctx = canvas.getContext('2d');
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;
        const biner = "0101010101010101";
        const fontSize = 16;
        const columns = canvas.width / fontSize;
        const drops = Array(Math.floor(columns)).fill(1);

        function gambarMatrix() {
            ctx.fillStyle = "rgba(0, 0, 0, 0.05)";
            ctx.fillRect(0, 0, canvas.width, canvas.height);
            ctx.fillStyle = "#00f2ff";
            ctx.font = fontSize + "px monospace";
            for (let i = 0; i < drops.length; i++) {
                const teks = biner.charAt(Math.floor(Math.random() * biner.length));
                ctx.fillText(teks, i * fontSize, drops[i] * fontSize);
                if (drops[i] * fontSize > canvas.height && Math.random() > 0.975) drops[i] = 0;
                drops[i]++;
            }
        }
        setInterval(gambarMatrix, 40);

        // Fungsi Tombol Klik
        function jalankanSistem() {
            document.getElementById('halaman-awal').style.display = 'none';
            document.getElementById('konten-utama').style.display = 'block';
            
            // Efek Kembang Api Meriah
            var durasi = 4 * 1000;
            var akhir = Date.now() + durasi;

            (function bingung() {
              confetti({ particleCount: 7, angle: 60, spread: 60, origin: { x: 0 }, colors: ['#00f2ff', '#ff0077', '#ffffff'] });
              confetti({ particleCount: 7, angle: 120, spread: 60, origin: { x: 1 }, colors: ['#00f2ff', '#ff0077', '#ffffff'] });
              if (Date.now() < akhir) requestAnimationFrame(bingung);
            }());
        }
    </script>
</body>
</html>
