<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kalkulator Bryan Renaldo</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        body {
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            /* ✅ Latar belakang luar: Gambar Killua */
            background: url('https://i.imgur.com/JZ7Qy9L.jpg') no-repeat center center fixed;
            background-size: cover;
            position: relative;
        }

        body::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(10, 20, 40, 0.4);
            z-index: 0;
        }

        .kalkulator {
            position: relative;
            z-index: 1;
            /* ✅ Latar belakang kotak utama: Gambar Killua */
            background: url('https://i.imgur.com/JZ7Qy9L.jpg') no-repeat center center;
            background-size: cover;
            padding: 20px;
            border-radius: 15px;
            box-shadow: 0 0 25px rgba(20, 40, 80, 0.8);
            border: 2px solid #a0c8ff;
        }

        /* ✅ LAYAR KALKULATOR: Gambar Killua JELAS */
        .layar {
            width: 100%;
            height: 90px;
            background: url('https://i.imgur.com/JZ7Qy9L.jpg') no-repeat center center;
            background-size: cover;
            border: none;
            border-radius: 8px;
            text-align: right;
            padding: 10px 15px;
            font-size: 26px;
            color: #ffffff;
            font-weight: bold;
            margin-bottom: 18px;
            text-shadow: 1px 1px 3px #000000, 0 0 8px #5088e0;
            position: relative;
            z-index: 2;
            background-color: rgba(20, 30, 60, 0.5);
            background-blend-mode: darken;
            overflow: hidden;
            white-space: nowrap;
        }

        .tombol {
            display: grid;
            grid-template-columns: repeat(4, 62px);
            grid-template-rows: repeat(8, 62px);
            gap: 10px;
            position: relative;
            z-index: 2;
            /* ✅ Latar belakang area tombol: Gambar Killua */
            background: url('https://i.imgur.com/JZ7Qy9L.jpg') no-repeat center center;
            background-size: cover;
            padding: 8px;
            border-radius: 10px;
            background-color: rgba(0,0,0,0.2);
            background-blend-mode: darken;
        }

        button {
            width: 100%;
            height: 100%;
            border: none;
            border-radius: 8px;
            font-size: 16px;
            cursor: pointer;
            color: white;
            transition: all 0.2s ease;
            font-weight: 500;
            /* ✅ SETIAP TOMBOL PUNYA GAMBAR KILLUA DI BELAKANGNYA */
            background: url('https://i.imgur.com/JZ7Qy9L.jpg') no-repeat center center;
            background-size: cover;
            background-color: rgba(25, 35, 70, 0.75);
            background-blend-mode: darken;
            backdrop-filter: blur(1px);
            border: 1px solid rgba(160, 200, 255, 0.2);
        }

        button:hover {
            transform: scale(1.08);
            opacity: 0.9;
            box-shadow: 0 0 8px rgba(160, 200, 255, 0.5);
        }

        /* ✅ Warna tombol tetap terlihat jelas di atas gambar */
        .memori-kuning { background-color: rgba(200, 200, 100, 0.85); color: #000; font-weight: bold; }
        .fungsi-biru { background-color: rgba(80, 120, 200, 0.85); }
        .hapus-merah { background-color: rgba(180, 40, 60, 0.85); }
        .operator-biru-muda { background-color: rgba(60, 140, 220, 0.85); }
        .angka-hitam { background-color: rgba(30, 40, 70, 0.75); }
        .sama-hijau { background-color: rgba(40, 100, 120, 0.85); }

        /* ✅ Ukuran khusus tombol */
        .lebar-2 { grid-column: span 2; }
        .tinggi-2 { grid-row: span 2; }

    </style>
</head>
<body>
    <div class="kalkulator">
        <input type="text" class="layar" id="layar" readonly>
        <div class="tombol">
            <!-- Baris 1: Memori -->
            <button class="memori-kuning" onclick="memoriSimpan()">M+</button>
            <button class="memori-kuning" onclick="memoriPanggil()">MR</button>
            <button class="memori-kuning" onclick="memoriHapus()">MC</button>
            <button class="fungsi-biru" onclick="tambahSimbol('%')">Mod</button>

            <!-- Baris 2: Fungsi Matematika -->
            <button class="fungsi-biru" onclick="bilanganPi()">π</button>
            <button class="fungsi-biru" onclick="logaritma()">Log</button>
            <button class="fungsi-biru" onclick="akarKuadrat()">√</button>
            <button class="fungsi-biru" onclick="pangkatDua()">x²</button>

            <!-- Baris 3: Fungsi Tambahan -->
            <button class="fungsi-biru" onclick="pangkatTiga()">x³</button>
            <button class="fungsi-biru" onclick="invers()">1/x</button>
            <button class="fungsi-biru" onclick="negatifPositif()">±</button>
            <button class="fungsi-biru" onclick="desimalKePersen()">→%</button>

            <!-- Baris 4: Hapus & Bagi Kali -->
            <button class="hapus-merah" onclick="hapusSemua()">C</button>
            <button class="hapus-merah" onclick="hapusSatu()">&#8592;</button>
            <button class="operator-biru-muda" onclick="tambahSimbol('/')">/</button>
            <button class="operator-biru-muda" onclick="tambahSimbol('*')">×</button>

            <!-- Baris 5: Angka 7 8 9 & Kurang -->
            <button class="angka-hitam" onclick="tambahAngka(7)">7</button>
            <button class="angka-hitam" onclick="tambahAngka(8)">8</button>
            <button class="angka-hitam" onclick="tambahAngka(9)">9</button>
            <button class="operator-biru-muda" onclick="tambahSimbol('-')">-</button>

            <!-- Baris 6: Angka 4 5 6 & Tambah -->
            <button class="angka-hitam" onclick="tambahAngka(4)">4</button>
            <button class="angka-hitam" onclick="tambahAngka(5)">5</button>
            <button class="angka-hitam" onclick="tambahAngka(6)">6</button>
            <button class="operator-biru-muda" onclick="tambahSimbol('+')">+</button>

            <!-- Baris 7: Angka 1 2 3 & Sama Dengan -->
            <button class="angka-hitam" onclick="tambahAngka(1)">1</button>
            <button class="angka-hitam" onclick="tambahAngka(2)">2</button>
            <button class="angka-hitam" onclick="tambahAngka(3)">3</button>
            <button class="sama-hijau tinggi-2" onclick="hitung()">=</button>

            <!-- Baris 8: Angka 0, Titik, Kurung -->
            <button class="angka-hitam lebar-2" onclick="tambahAngka(0)">0</button>
            <button class="angka-hitam" onclick="tambahSimbol('.')">.</button>
            <button class="fungsi-biru" onclick="tambahSimbol('(')">(</button>
            <button class="fungsi-biru" onclick="tambahSimbol(')')">)</button>

        </div>
    </div>

    <script>
        const layar = document.getElementById('layar');
        let memori = 0;

        function tambahAngka(angka) {
            layar.value += angka;
        }

        function tambahSimbol(simbol) {
            layar.value += simbol;
        }

        function hapusSemua() {
            layar.value = '';
        }

        function hapusSatu() {
            layar.value = layar.value.slice(0, -1);
        }

        // =================== FITUR LENGKAP ===================
        function memoriSimpan() { if (layar.value !== '') memori = eval(layar.value); }
        function memoriPanggil() { layar.value = memori.toString(); }
        function memoriHapus() { memori = 0; }

        function bilanganPi() { layar.value += Math.PI.toFixed(8); }
        function logaritma() {
            if (layar.value !== '') {
                let n = eval(layar.value);
                layar.value = n > 0 ? Math.log10(n) : 'Error';
            }
        }
        function akarKuadrat() {
            if (layar.value !== '') {
                let n = eval(layar.value);
                layar.value = n >= 0 ? Math.sqrt(n) : 'Error';
            }
        }
        function pangkatDua() { if (layar.value !== '') layar.value = Math.pow(eval(layar.value), 2); }
        function pangkatTiga() { if (layar.value !== '') layar.value = Math.pow(eval(layar.value), 3); }
        function invers() {
            if (layar.value !== '') {
                let n = eval(layar.value);
                layar.value = n !== 0 ? 1 / n : 'Error';
            }
        }
        function negatifPositif() {
            if (layar.value !== '') {
                layar.value = layar.value.startsWith('-') ? layar.value.slice(1) : '-' + layar.value;
            }
        }
        function desimalKePersen() { if (layar.value !== '') layar.value = eval(layar.value) * 100; }

        // =================== HITUNG ===================
        function hitung() {
            try {
                let hasil = eval(layar.value.replace('×', '*'));
                layar.value = Number.isInteger(hasil) ? hasil : hasil.toFixed(8).replace(/\.?0+$/, '');
            } catch (e) {
                layar.value = 'Error';
            }
        }
    </script>
</body>
</html>
