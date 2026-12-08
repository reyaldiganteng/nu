# nu
ya
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Latihan Soal PSAS Ke-NUan Kelas X (50 Soal)</title>
  <style>
    :root {
      --hijau-nu: #0b6623;
      --hijau-gelap: #074718;
      --hijau-muda: #eaf6ee;
      --emas: #d4af37;
      --bg: #f4f7f5;
      --teks: #1e293b;
      --muted: #64748b;
      --benar-bg: #dcfce7;
      --benar-border: #16a34a;
      --salah-bg: #fee2e2;
      --salah-border: #dc2626;
      --kartu: #ffffff;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: "Segoe UI", Roboto, Arial, sans-serif;
    }

    body {
      background: var(--bg);
      color: var(--teks);
      line-height: 1.6;
      padding-bottom: 70px;
    }

    header {
      background: linear-gradient(135deg, var(--hijau-nu), var(--hijau-gelap));
      color: #fff;
      padding: 28px 20px;
      text-align: center;
      border-bottom: 4px solid var(--emas);
    }

    header h1 {
      font-size: 1.6rem;
      margin-bottom: 6px;
    }

    header p {
      font-size: 0.95rem;
      opacity: 0.92;
    }

    .container {
      max-width: 900px;
      margin: 24px auto;
      padding: 0 16px;
    }

    .toolbar {
      background: var(--kartu);
      padding: 16px 20px;
      border-radius: 12px;
      box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 20px;
      position: sticky;
      top: 10px;
      z-index: 20;
      border: 1px solid #e2e8f0;
    }

    .progress-info {
      font-weight: 600;
      color: var(--hijau-nu);
    }

    .btn-group {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
    }

    button {
      border: none;
      border-radius: 8px;
      padding: 10px 16px;
      font-size: 0.92rem;
      font-weight: 600;
      cursor: pointer;
      transition: 0.2s ease;
    }

    .btn-primary {
      background: var(--hijau-nu);
      color: #fff;
    }

    .btn-primary:hover {
      background: var(--hijau-gelap);
    }

    .btn-secondary {
      background: #e2e8f0;
      color: var(--teks);
    }

    .btn-secondary:hover {
      background: #cbd5e1;
    }

    #hasil-box {
      display: none;
      background: var(--kartu);
      border-radius: 14px;
      padding: 24px;
      margin-bottom: 24px;
      box-shadow: 0 4px 16px rgba(0, 0, 0, 0.08);
      border-left: 6px solid var(--hijau-nu);
    }

    .nilai-header {
      display: flex;
      flex-wrap: wrap;
      align-items: baseline;
      gap: 14px;
      margin: 6px 0 10px;
    }

    .skor-besar {
      font-size: 2.5rem;
      font-weight: 800;
      color: var(--hijau-nu);
    }

    .predikat-badge {
      display: inline-block;
      padding: 4px 12px;
      border-radius: 999px;
      font-size: 0.88rem;
      font-weight: 700;
      background: var(--hijau-muda);
      color: var(--hijau-gelap);
    }

    .ringkasan-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
      gap: 12px;
      margin-top: 16px;
    }

    .ringkasan-item {
      background: var(--hijau-muda);
      padding: 12px;
      border-radius: 10px;
      text-align: center;
    }

    .ringkasan-item span {
      display: block;
      font-size: 0.85rem;
      color: var(--muted);
    }

    .ringkasan-item strong {
      font-size: 1.25rem;
      color: var(--teks);
    }

    .soal-card {
      background: var(--kartu);
      border-radius: 12px;
      padding: 20px;
      margin-bottom: 16px;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
      border: 1px solid #e2e8f0;
    }

    .soal-card.benar {
      background: var(--benar-bg);
      border-color: var(--benar-border);
    }

    .soal-card.salah {
      background: var(--salah-bg);
      border-color: var(--salah-border);
    }

    .soal-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 10px;
      gap: 10px;
    }

    .nomor-soal {
      font-weight: 700;
      color: var(--hijau-nu);
    }

    .topik-tag {
      font-size: 0.78rem;
      background: var(--hijau-muda);
      color: var(--hijau-gelap);
      padding: 3px 10px;
      border-radius: 999px;
      font-weight: 600;
    }

    .pertanyaan {
      font-size: 1.02rem;
      font-weight: 600;
      margin-bottom: 14px;
    }

    .opsi-list {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .opsi-label {
      display: flex;
      align-items: flex-start;
      gap: 10px;
      padding: 10px 14px;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      cursor: pointer;
      background: #fff;
      transition: 0.15s ease;
    }

    .opsi-label:hover {
      border-color: var(--hijau-nu);
      background: var(--hijau-muda);
    }

    .opsi-label input {
      margin-top: 4px;
      accent-color: var(--hijau-nu);
    }

    .pembahasan {
      display: none;
      margin-top: 14px;
      padding: 12px 14px;
      border-radius: 8px;
      background: rgba(255, 255, 255, 0.92);
      border-left: 4px solid var(--hijau-nu);
      font-size: 0.92rem;
    }

    .kunci-teks {
      font-weight: 700;
      color: var(--hijau-gelap);
      margin-bottom: 4px;
    }

    .footer-submit {
      text-align: center;
      margin-top: 28px;
    }

    .footer-submit button {
      padding: 14px 28px;
      font-size: 1rem;
    }
  </style>
</head>
<body>
  <header>
    <h1>Latihan Soal PSAS Ke-NUan Kelas X</h1>
    <p>Semester 1 • 50 Soal Pilihan Ganda • Nilai Otomatis &amp; Kunci Jawaban</p>
  </header>

  <div class="container">
    <div class="toolbar">
      <div class="progress-info" id="progress-text">Terjawab: 0 / 50 soal</div>
      <div class="btn-group">
        <button class="btn-secondary" type="button" onclick="resetLatihan()">Ulangi Latihan</button>
        <button class="btn-primary" type="button" onclick="koreksiSoal()">Selesai &amp; Lihat Nilai</button>
      </div>
    </div>

    <div id="hasil-box">
      <div><strong>Nilai Kamu</strong></div>
      <div class="nilai-header">
        <div class="skor-besar" id="nilai-akhir">0 / 100</div>
        <span class="predikat-badge" id="predikat-nilai">-</span>
      </div>
      <p id="pesan-hasil"></p>
      <div class="ringkasan-grid">
        <div class="ringkasan-item">
          <span>Jawaban Benar</span>
          <strong id="jml-benar">0</strong>
        </div>
        <div class="ringkasan-item">
          <span>Jawaban Salah</span>
          <strong id="jml-salah">0</strong>
        </div>
        <div class="ringkasan-item">
          <span>Tidak Dijawab</span>
          <strong id="jml-kosong">50</strong>
        </div>
      </div>
    </div>

    <form id="form-soal"></form>

    <div class="footer-submit">
      <button class="btn-primary" type="button" onclick="koreksiSoal()">Selesai &amp; Keluarkan Nilai</button>
    </div>
  </div>

  <script>
    const bankSoal = [
      {
        topik: "Mengenal NU & Aswaja",
        q: "Secara bahasa, arti dari istilah 'Nahdlatul Ulama' adalah...",
        opsi: ["Persatuan para santri", "Kebangkitan para ulama", "Majelis para kiai", "Gerakan dakwah nusantara"],
        jawab: 1,
        bahasan: "Nahdlatul Ulama berarti 'kebangkitan para ulama', organisasi yang menjaga ajaran Ahlussunnah wal Jamaah (Aswaja)."
      },
      {
        topik: "Mengenal NU & Aswaja",
        q: "Dalam istilah Ahlussunnah wal Jamaah, kata 'Ahl' berarti...",
        opsi: ["Tuntunan Nabi", "Kelompok yang bersatu", "Pengikut atau golongan", "Jalan kebenaran"],
        jawab: 2,
        bahasan: "Ahl berarti pengikut/golongan, Sunnah berarti tuntunan Nabi Muhammad SAW, dan Jamaah berarti kelompok yang bersatu dalam kebenaran."
      },
      {
        topik: "Mengenal NU & Aswaja",
        q: "Makna kata 'Sunnah' dalam rangkaian istilah Ahlussunnah wal Jamaah adalah...",
        opsi: ["Tuntunan Nabi Muhammad SAW", "Tradisi masyarakat lokal", "Keputusan musyawarah", "Kitab fiqih klasik"],
        jawab: 0,
        bahasan: "Sunnah dalam Aswaja merujuk pada tuntunan Nabi Muhammad SAW."
      },
      {
        topik: "Mengenal NU & Aswaja",
        q: "Aswaja NU berpegang pada Al-Qur'an, Sunnah, serta tradisi para Sahabat dengan...",
        opsi: ["Tafsir bebas masing-masing individu", "Pemahaman ulama yang terpercaya", "Meninggalkan seluruh kitab terdahulu", "Mengutamakan pendapat mayoritas semata"],
        jawab: 1,
        bahasan: "Aswaja NU berpegang pada Al-Qur'an, Sunnah, dan tradisi para Sahabat dengan pemahaman ulama yang terpercaya."
      },
      {
        topik: "Mengenal NU & Aswaja",
        q: "Selain menjaga ajaran Aswaja, NU juga mengembangkan bidang berikut, kecuali...",
        opsi: ["Dakwah", "Pendidikan", "Sosial dan kemaslahatan umat", "Kompetisi partai politik tunggal"],
        jawab: 3,
        bahasan: "NU menjaga ajaran Aswaja serta mengembangkan dakwah, pendidikan, sosial, dan kemaslahatan umat."
      },
      {
        topik: "Sejarah Berdirinya NU",
        q: "Nahdlatul Ulama berdiri pada tanggal...",
        opsi: ["16 Rajab 1344 H / 31 Januari 1926 M", "20 Mei 1908 M", "17 Ramadhan 1364 H", "12 Rabiul Awal 1344 H"],
        jawab: 0,
        bahasan: "NU berdiri pada 16 Rajab 1344 H bertepatan dengan 31 Januari 1926 M."
      },
      {
        topik: "Sejarah Berdirinya NU",
        q: "Tokoh yang dikenal sebagai pendiri NU sekaligus Rais Akbar pertama adalah...",
        opsi: ["KH. Wahid Hasyim", "KH. M. Hasyim Asy'ari", "KH. Ridwan Abdullah", "KH. As'ad Syamsul Arifin"],
        jawab: 1,
        bahasan: "KH. M. Hasyim Asy'ari dikenal sebagai pendiri NU dan Rais Akbar pertama."
      },
      {
        topik: "Sejarah Berdirinya NU",
        q: "Tokoh yang mengusulkan nama 'Nahdlatul Ulama' adalah...",
        opsi: ["KH. Mas Alwi Abdul Aziz", "KH. Abdul Wahab Hasbullah", "KH. Bisri Syansuri", "Syaikhona Kholil"],
        jawab: 0,
        bahasan: "Nama 'Nahdlatul Ulama' diusulkan oleh KH. Mas Alwi Abdul Aziz."
      },
      {
        topik: "Sejarah Berdirinya NU",
        q: "Perantara santri yang menyampaikan isyarat spiritual dari Syaikhona Kholil Bangkalan adalah...",
        opsi: ["KH. M. Hasyim Asy'ari", "KH. As'ad Syamsul Arifin", "KH. Ridwan Abdullah", "KH. Mas Alwi Abdul Aziz"],
        jawab: 1,
        bahasan: "Syaikhona Kholil menyampaikan isyarat spiritual melalui santrinya, KH. As'ad Syamsul Arifin."
      },
      {
        topik: "Sejarah Berdirinya NU",
        q: "Isyarat spiritual pertama dari Syaikhona Kholil berupa tongkat dan petikan...",
        opsi: ["QS. Al-Fatihah ayat 1-7", "QS. Thaha ayat 17-18", "QS. Yasin ayat 1-5", "QS. Al-Baqarah ayat 255"],
        jawab: 1,
        bahasan: "Isyarat pertama berupa tongkat dan petikan QS. Thaha ayat 17-18; isyarat kedua berupa tasbih dan zikir 'Ya Jabbar, Ya Qahhar'."
      },
      {
        topik: "Sejarah Berdirinya NU",
        q: "Landasan atau pedoman pokok NU yang disusun oleh KH. M. Hasyim Asy'ari disebut...",
        opsi: ["Qanun Asasi", "Muqaddimah Anggaran Dasar", "Khittah Nahdliyah", "Risalah Ahlussunnah"],
        jawab: 0,
        bahasan: "KH. M. Hasyim Asy'ari menyusun Qanun Asasi sebagai landasan/pedoman pokok NU."
      },
      {
        topik: "Organisasi Sebelum NU",
        q: "Organisasi yang berdiri pada tahun 1916 dan bergerak dalam pendidikan serta semangat kebangsaan adalah...",
        opsi: ["Tashwirul Afkar", "Nahdlatul Wathan", "Nahdlatut Tujjar", "Komite Hijaz"],
        jawab: 1,
        bahasan: "Nahdlatul Wathan (1916) bergerak dalam bidang pendidikan dan semangat kebangsaan."
      },
      {
        topik: "Organisasi Sebelum NU",
        q: "Wadah diskusi dan pemikiran yang berdiri pada tahun 1918 adalah...",
        opsi: ["Nahdlatul Wathan", "Tashwirul Afkar", "Komite Hijaz", "LP Ma'arif NU"],
        jawab: 1,
        bahasan: "Tashwirul Afkar (1918) merupakan wadah diskusi dan pemikiran."
      },
      {
        topik: "Organisasi Sebelum NU",
        q: "Organisasi yang berdiri pada tahun 1918 untuk mendorong kemandirian ekonomi dan perdagangan berakhlak adalah...",
        opsi: ["Nahdlatut Tujjar", "Tashwirul Afkar", "Nahdlatul Wathan", "Komite Hijaz"],
        jawab: 0,
        bahasan: "Nahdlatut Tujjar (1918) mendorong kemandirian ekonomi dan perdagangan yang berakhlak."
      },
      {
        topik: "Organisasi Sebelum NU",
        q: "Tokoh penggerak utama Komite Hijaz (1925) adalah...",
        opsi: ["KH. Ridwan Abdullah", "KH. Abdul Wahab Hasbullah", "KH. As'ad Syamsul Arifin", "KH. Mas Alwi Abdul Aziz"],
        jawab: 1,
        bahasan: "KH. Abdul Wahab Hasbullah menjadi tokoh penggerak Komite Hijaz."
      },
      {
        topik: "Organisasi Sebelum NU",
        q: "Latar belakang terbentuknya Komite Hijaz pada tahun 1925 adalah...",
        opsi: ["Perubahan kekuasaan di Hijaz dari Syarif Husain kepada Ibnu Saud yang memicu kekhawatiran kebebasan bermazhab dan situs sejarah Islam", "Pembukaan jalur pelayaran dagang baru di Selat Malaka", "Pendirian madrasah modern pertama di Jawa", "Penyusunan kalender Hijriah nasional"],
        jawab: 0,
        bahasan: "Perubahan kekuasaan di Hijaz dari Syarif Husain kepada Ibnu Saud menimbulkan kekhawatiran atas kebebasan bermazhab dan situs sejarah Islam."
      },
      {
        topik: "Organisasi Sebelum NU",
        q: "Urutan kronologis yang tepat sebelum lahirnya NU (1926) adalah...",
        opsi: ["Komite Hijaz → Nahdlatul Wathan → Tashwirul Afkar → Nahdlatut Tujjar", "Nahdlatul Wathan → Tashwirul Afkar → Nahdlatut Tujjar → Komite Hijaz", "Nahdlatut Tujjar → Nahdlatul Wathan → Komite Hijaz → Tashwirul Afkar", "Tashwirul Afkar → Nahdlatul Wathan → Komite Hijaz → Nahdlatut Tujjar"],
        jawab: 1,
        bahasan: "Urutannya: Nahdlatul Wathan (1916) → Tashwirul Afkar (1918) → Nahdlatut Tujjar (1918) → Komite Hijaz (1925) → NU (1926)."
      },
      {
        topik: "Pedoman Keilmuan Aswaja",
        q: "Dalam bidang akidah, Aswaja NU mengikuti pemikiran...",
        opsi: ["Imam Abu Hasan al-Asy'ari dan Imam Abu Mansur al-Maturidi", "Imam Hanafi dan Imam Maliki", "Imam al-Ghazali dan Imam al-Junaid", "Imam Syafi'i dan Imam Hanbali"],
        jawab: 0,
        bahasan: "Akidah Aswaja NU mengikuti pemikiran Imam Abu Hasan al-Asy'ari dan Imam Abu Mansur al-Maturidi."
      },
      {
        topik: "Pedoman Keilmuan Aswaja",
        q: "Empat mazhab mu'tabar dalam bidang fikih Aswaja NU adalah...",
        opsi: ["Hanafi, Maliki, Syafi'i, dan Hanbali", "Asy'ari, Maturidi, Ghazali, dan Junaid", "Hanafi, Zaydi, Syafi'i, dan Zhahiri", "Maliki, Hanbali, Nawawi, dan Ghazali"],
        jawab: 0,
        bahasan: "Empat mazhab mu'tabar di bidang fikih adalah Hanafi, Maliki, Syafi'i, dan Hanbali."
      },
      {
        topik: "Pedoman Keilmuan Aswaja",
        q: "Mazhab fikih yang paling dominan di Nusantara adalah...",
        opsi: ["Mazhab Hanafi", "Mazhab Maliki", "Mazhab Syafi'i", "Mazhab Hanbali"],
        jawab: 2,
        bahasan: "Di antara empat mazhab mu'tabar, mazhab Syafi'i paling dominan di Nusantara."
      },
      {
        topik: "Pedoman Keilmuan Aswaja",
        q: "Dalam bidang tasawuf, Aswaja NU merujuk antara lain pada...",
        opsi: ["Imam al-Ghazali dan Imam al-Junaid", "Imam Abu Hasan al-Asy'ari dan Imam Hanafi", "Imam Maliki dan Imam Hanbali", "Imam Abu Mansur al-Maturidi dan Imam Syafi'i"],
        jawab: 0,
        bahasan: "Tasawuf dalam Aswaja NU merujuk antara lain pada Imam al-Ghazali dan Imam al-Junaid."
      },
      {
        topik: "Pedoman Keilmuan Aswaja",
        q: "Sikap NU terhadap perbedaan mazhab adalah...",
        opsi: ["Memaksakan satu mazhab kepada semua orang", "Menghargai perbedaan mazhab dan tidak membenarkan pemaksaan satu mazhab", "Menghapus seluruh perbedaan pendapat fikih", "Melarang mempelajari mazhab selain Syafi'i"],
        jawab: 1,
        bahasan: "NU menghargai perbedaan mazhab dan tidak membenarkan sikap memaksakan satu mazhab kepada orang lain."
      },
      {
        topik: "Prinsip Sikap NU",
        q: "Prinsip bersikap tengah atau moderat dan tidak ekstrem disebut...",
        opsi: ["Tawassuth", "Tawazun", "I'tidal", "Tasamuh"],
        jawab: 0,
        bahasan: "Tawassuth berarti bersikap tengah/moderat, tidak ekstrem."
      },
      {
        topik: "Prinsip Sikap NU",
        q: "Prinsip seimbang dalam berbagai aspek kehidupan dikenal dengan istilah...",
        opsi: ["Tawassuth", "Tawazun", "Tasamuh", "Amar ma'ruf"],
        jawab: 1,
        bahasan: "Tawazun berarti seimbang dalam berbagai aspek kehidupan."
      },
      {
        topik: "Prinsip Sikap NU",
        q: "Prinsip tegak lurus, adil, dan proporsional disebut...",
        opsi: ["Tasamuh", "Tawazun", "I'tidal", "Tawassuth"],
        jawab: 2,
        bahasan: "I'tidal berarti tegak lurus, adil, dan proporsional."
      },
      {
        topik: "Prinsip Sikap NU",
        q: "Sikap toleran dan menghargai perbedaan merupakan arti dari...",
        opsi: ["Tasamuh", "I'tidal", "Tawassuth", "Tawazun"],
        jawab: 0,
        bahasan: "Tasamuh berarti toleran dan menghargai perbedaan."
      },
      {
        topik: "Prinsip Sikap NU",
        q: "Pelaksanaan amar ma'ruf nahi munkar menurut prinsip NU dilakukan dengan cara...",
        opsi: ["Kasaran dan memaksa", "Santun, bijak, serta mengutamakan kemaslahatan", "Mengabaikan kondisi sekitar", "Menghina pihak yang berbeda"],
        jawab: 1,
        bahasan: "Amar ma'ruf nahi munkar mengajak kebaikan dan mencegah kemungkaran dengan santun, bijak, serta mengutamakan kemaslahatan."
      },
      {
        topik: "Lambang NU",
        q: "Perancang lambang Nahdlatul Ulama adalah...",
        opsi: ["KH. M. Hasyim Asy'ari", "KH. Ridwan Abdullah", "KH. Abdul Wahab Hasbullah", "KH. As'ad Syamsul Arifin"],
        jawab: 1,
        bahasan: "Lambang NU dirancang oleh KH. Ridwan Abdullah."
      },
      {
        topik: "Lambang NU",
        q: "Bintang paling besar di bagian atas lambang NU melambangkan...",
        opsi: ["Khulafaur Rasyidin", "Empat imam mazhab", "Nabi Muhammad SAW", "Wali Sanga"],
        jawab: 2,
        bahasan: "Bintang paling besar di bagian atas melambangkan Nabi Muhammad SAW."
      },
      {
        topik: "Lambang NU",
        q: "Empat bintang di bagian atas (mengapit bintang terbesar) melambangkan...",
        opsi: ["Khulafaur Rasyidin", "Empat imam mazhab", "Empat wali", "Empat rukun Islam"],
        jawab: 0,
        bahasan: "Empat bintang di bagian atas melambangkan Khulafaur Rasyidin."
      },
      {
        topik: "Lambang NU",
        q: "Empat bintang di bagian bawah lambang NU melambangkan...",
        opsi: ["Khulafaur Rasyidin", "Empat imam mazhab", "Nabi dan rasul", "Pendiri pesantren"],
        jawab: 1,
        bahasan: "Empat bintang di bagian bawah melambangkan empat imam mazhab."
      },
      {
        topik: "Lambang NU",
        q: "Sembilan bintang pada lambang NU secara keseluruhan juga mengingatkan pada...",
        opsi: ["Dakwah Wali Sanga", "Sembilan kitab hadis", "Sembilan provinsi awal", "Sembilan sahabat utama"],
        jawab: 0,
        bahasan: "Sembilan bintang secara keseluruhan juga mengingatkan pada dakwah Wali Sanga."
      },
      {
        topik: "Lambang NU",
        q: "Tali yang melingkari lambang NU melambangkan persatuan, ukhuwah, dan ketaatan, dengan warna khas...",
        opsi: ["Biru", "Merah", "Hijau", "Kuning"],
        jawab: 2,
        bahasan: "Tali melambangkan persatuan, ukhuwah, dan ketaatan, sedangkan warna hijau menjadi warna khas lambang NU."
      },
      {
        topik: "Struktur, Banom & Lembaga NU",
        q: "Kepanjangan dan tingkatan dari PBNU adalah...",
        opsi: ["Pengurus Besar NU (tingkat nasional/pusat)", "Pengurus Wilayah NU (tingkat provinsi)", "Pengurus Cabang NU (tingkat kabupaten/kota)", "Majelis Wakil Cabang NU (tingkat kecamatan)"],
        jawab: 0,
        bahasan: "PBNU adalah Pengurus Besar NU di tingkat nasional/pusat."
      },
      {
        topik: "Struktur, Banom & Lembaga NU",
        q: "Tingkatan struktur organisasi NU di tingkat kecamatan disebut...",
        opsi: ["PWNU", "PCNU", "MWCNU", "PRNU"],
        jawab: 2,
        bahasan: "MWCNU (Majelis Wakil Cabang NU) berada di tingkat kecamatan."
      },
      {
        topik: "Struktur, Banom & Lembaga NU",
        q: "Tingkatan kepengurusan NU di tingkat desa/kelurahan dan dusun/lingkungan berturut-turut adalah...",
        opsi: ["PRNU dan PARNU", "MWCNU dan PRNU", "PCNU dan MWCNU", "PARNU dan PWNU"],
        jawab: 0,
        bahasan: "PRNU (Pengurus Ranting NU) di tingkat desa/kelurahan, sedangkan PARNU (Pengurus Anak Ranting NU) di tingkat dusun/lingkungan."
      },
      {
        topik: "Struktur, Banom & Lembaga NU",
        q: "Badan otonom NU yang mewadahi pelajar dan pelajar putri adalah...",
        opsi: ["GP Ansor dan Fatayat NU", "IPNU dan IPPNU", "Muslimat NU dan Banser", "LP Ma'arif dan LAZISNU"],
        jawab: 1,
        bahasan: "IPNU (Ikatan Pelajar Nahdlatul Ulama) dan IPPNU (Ikatan Pelajar Putri Nahdlatul Ulama)."
      },
      {
        topik: "Struktur, Banom & Lembaga NU",
        q: "Banser (Barisan Ansor Serbaguna) berada di bawah badan otonom...",
        opsi: ["IPNU", "GP Ansor", "Fatayat NU", "Muslimat NU"],
        jawab: 1,
        bahasan: "GP Ansor adalah organisasi pemuda NU, dan Banser berada di bawah GP Ansor."
      },
      {
        topik: "Struktur, Banom & Lembaga NU",
        q: "Lembaga NU yang bergerak di bidang pendidikan/sekolah dan madrasah adalah...",
        opsi: ["LAZISNU", "LDNU", "LP Ma'arif NU", "LESBUMI"],
        jawab: 2,
        bahasan: "LP Ma'arif NU bergerak di bidang pendidikan/sekolah dan madrasah."
      },
      {
        topik: "Struktur, Banom & Lembaga NU",
        q: "Pasangan lembaga NU dan bidangnya yang tepat adalah...",
        opsi: ["LAZISNU: seni dan budaya", "LDNU: dakwah", "LESBUMI: zakat, infak, sedekah", "LAKPESDAM: pendidikan madrasah"],
        jawab: 1,
        bahasan: "LDNU bergerak di bidang dakwah; LAZISNU di zakat/infak/sedekah; LESBUMI di seni dan budaya; LAKPESDAM di pengembangan SDM dan masyarakat."
      },
      {
        topik: "Amaliyah & Tradisi NU",
        q: "Kegiatan membaca ayat Al-Qur'an, kalimat thayyibah, dan doa kepada Allah untuk almarhum/almarhumah disebut...",
        opsi: ["Istighotsah", "Tahlilan / yasinan", "Diba'an", "Qunut"],
        jawab: 1,
        bahasan: "Tahlilan/yasinan adalah membaca ayat Al-Qur'an, kalimat thayyibah, dan doa kepada Allah untuk almarhum/almarhumah."
      },
      {
        topik: "Amaliyah & Tradisi NU",
        q: "Doa bersama untuk memohon pertolongan kepada Allah SWT dalam tradisi NU dikenal dengan...",
        opsi: ["Istighotsah", "Tahlilan", "Ziarah", "Tarawih"],
        jawab: 0,
        bahasan: "Istighotsah adalah doa bersama untuk memohon pertolongan Allah."
      },
      {
        topik: "Amaliyah & Tradisi NU",
        q: "Membaca pujian dan kisah Nabi sebagai wujud mahabbah (cinta) kepada Rasulullah SAW terdapat dalam tradisi...",
        opsi: ["Istighotsah", "Diba'an / maulid", "Tahlilan", "Qunut"],
        jawab: 1,
        bahasan: "Diba'an/maulid adalah membaca pujian dan kisah Nabi sebagai wujud mahabbah/cinta kepada Rasulullah SAW."
      },
      {
        topik: "Amaliyah & Tradisi NU",
        q: "Arti dari kaidah NU 'Al-Muhafazhatu 'alal qadimis shalih wal akhdzu bil jadidil ashlah' adalah...",
        opsi: ["Menolak seluruh hal baru dan mempertahankan semua tradisi lama", "Menjaga tradisi lama yang baik dan mengambil hal baru yang lebih baik", "Mengganti seluruh tradisi lama dengan budaya baru", "Mengutamakan hal baru tanpa menilai manfaatnya"],
        jawab: 1,
        bahasan: "Kaidah tersebut berarti menjaga tradisi lama yang baik dan mengambil hal baru yang lebih baik."
      },
      {
        topik: "Teladan & Nilai Perjuangan",
        q: "Kitab/karya yang mengajarkan adab guru dan murid dalam menuntut serta menyampaikan ilmu adalah...",
        opsi: ["Adabul Alim wal Muta'allim", "Qanun Asasi", "Risalah Ahlussunnah", "Khittah Nahdliyah"],
        jawab: 0,
        bahasan: "Adabul Alim wal Muta'allim mengajarkan adab guru dan murid dalam menuntut serta menyampaikan ilmu."
      },
      {
        topik: "Teladan & Nilai Perjuangan",
        q: "Semboyan 'Hubbul Wathan minal Iman' bermakna...",
        opsi: ["Cinta tanah air merupakan bagian dari iman", "Berjuang hanya untuk kepentingan golongan", "Mengabaikan tanggung jawab sosial", "Mendahulukan kepentingan pribadi"],
        jawab: 0,
        bahasan: "Hubbul Wathan minal Iman bermakna cinta tanah air merupakan bagian dari iman."
      },
      {
        topik: "Teladan & Nilai Perjuangan",
        q: "Nilai dari semangat Nahdlatut Tujjar yang relevan bagi siswa SMK adalah...",
        opsi: ["Bergantung pada orang lain dan tidak disiplin", "Mandiri, terampil, beretos kerja, jujur, dan berakhlak", "Menghindari kerja sama tim", "Mengutamakan keuntungan tanpa kejujuran"],
        jawab: 1,
        bahasan: "Nilai Nahdlatut Tujjar relevan bagi siswa SMK: mandiri, terampil, beretos kerja, jujur, dan berakhlak."
      },
      {
        topik: "Penerapan Prinsip",
        q: "Berbeda pendapat dengan teman saat diskusi kelas, tetapi tetap menghormati dan berdialog santun merupakan contoh penerapan prinsip...",
        opsi: ["Tasamuh", "Tawazun", "I'tidal", "Tawassuth"],
        jawab: 0,
        bahasan: "Menghormati perbedaan pendapat dan berdialog santun mencerminkan sikap Tasamuh (toleran)."
      },
      {
        topik: "Penerapan Prinsip",
        q: "Membagi waktu secara proporsional antara belajar, ibadah, keterampilan, dan kegiatan sosial menunjukkan sikap...",
        opsi: ["Tasamuh", "Tawazun", "Tawassuth", "Amar ma'ruf"],
        jawab: 1,
        bahasan: "Membagi waktu untuk berbagai aspek kehidupan secara seimbang adalah penerapan Tawazun."
      },
      {
        topik: "Penerapan Prinsip",
        q: "Menyampaikan ketidakadilan berdasarkan fakta dan tidak memihak mencerminkan prinsip...",
        opsi: ["I'tidal", "Tasamuh", "Tawassuth", "Tawazun"],
        jawab: 0,
        bahasan: "Bersikap tegak lurus, adil berdasarkan fakta, dan tidak memihak adalah wujud I'tidal."
      }
    ];

    const formEl = document.getElementById("form-soal");
    const hurufOpsi = ["A", "B", "C", "D"];
    let sudahDikoreksi = false;

    function renderSoal() {
      formEl.innerHTML = "";
      bankSoal.forEach((item, idx) => {
        const card = document.createElement("div");
        card.className = "soal-card";
        card.id = `card-${idx}`;

        const opsiHtml = item.opsi
          .map(
            (teksOpsi, oIdx) => `
            <label class="opsi-label" id="label-${idx}-${oIdx}">
              <input type="radio" name="soal-${idx}" value="${oIdx}" onchange="handleJawab()" />
              <span><strong>${hurufOpsi[oIdx]}.</strong> ${teksOpsi}</span>
            </label>
          `
          )
          .join("");

        card.innerHTML = `
          <div class="soal-header">
            <span class="nomor-soal">Soal ${idx + 1}</span>
            <span class="topik-tag">${item.topik}</span>
          </div>
          <div class="pertanyaan">${item.q}</div>
          <div class="opsi-list">${opsiHtml}</div>
          <div class="pembahasan" id="bahasan-${idx}">
            <div class="kunci-teks">Jawaban Benar: ${hurufOpsi[item.jawab]}. ${item.opsi[item.jawab]}</div>
            <div>${item.bahasan}</div>
         </div>
        `;
        formEl.appendChild(card);
      });
      updateProgress();
    }

    function hitungTerjawab() {
      let terjawab = 0;
      for (let i = 0; i < bankSoal.length; i++) {
        if (document.querySelector(`input[name="soal-${i}"]:checked`)) {
          terjawab++;
        }
      }
      return terjawab;
    }

    function updateProgress() {
      const terjawab = hitungTerjawab();
      document.getElementById("progress-text").textContent = `Terjawab: ${terjawab} / ${bankSoal.length} soal`;
    }

    function handleJawab() {
      updateProgress();
      // Jika semua 50 soal sudah dijawab dan belum dikoreksi, otomatis keluarkan nilai
      if (hitungTerjawab() === bankSoal.length && !sudahDikoreksi) {
        koreksiSoal(true);
      }
    }

    function koreksiSoal(otomatis = false) {
      sudahDikoreksi = true;
      let benar = 0;
      let salah = 0;
      let kosong = 0;

      bankSoal.forEach((item, idx) => {
        const terpilih = document.querySelector(`input[name="soal-${idx}"]:checked`);
        const card = document.getElementById(`card-${idx}`);
        const bahasan = document.getElementById(`bahasan-${idx}`);

        card.classList.remove("benar", "salah");
        bahasan.style.display = "block";

        const labelBenar = document.getElementById(`label-${idx}-${item.jawab}`);
        if (labelBenar) {
          labelBenar.style.borderColor = "#16a34a";
          labelBenar.style.background = "#dcfce7";
        }

        if (!terpilih) {
          kosong++;
        } else {
          const val = parseInt(terpilih.value, 10);
          if (val === item.jawab) {
            benar++;
            card.classList.add("benar");
          } else {
            salah++;
            card.classList.add("salah");
            const labelSalah = document.getElementById(`label-${idx}-${val}`);
            if (labelSalah) {
              labelSalah.style.borderColor = "#dc2626";
              labelSalah.style.background = "#fee2e2";
            }
          }
        }
      });

      const nilai = Math.round((benar / bankSoal.length) * 100);
      document.getElementById("nilai-akhir").textContent = `${nilai} / 100`;
      document.getElementById("jml-benar").textContent = benar;
      document.getElementById("jml-salah").textContent = salah;
      document.getElementById("jml-kosong").textContent = kosong;

      const predikatEl = document.getElementById("predikat-nilai");
      const pesanEl = document.getElementById("pesan-hasil");

      if (nilai >= 85) {
        predikatEl.textContent = "Sangat Baik (A)";
        pesanEl.textContent = otomatis
          ? "Semua 50 soal sudah kamu jawab! Nilai kamu langsung keluar—hasilnya sangat mantap. Silakan cek kunci jawaban dan pembahasan di bawah."
          : "Mantap! Pemahaman materi Ke-NUan kamu sudah sangat baik. Cek kunci jawaban dan pembahasan di bawah.";
      } else if (nilai >= 70) {
        predikatEl.textContent = "Baik (B)";
        pesanEl.textContent = otomatis
          ? "Semua 50 soal sudah terjawab dan nilaimu sudah keluar! Pelajari kunci jawaban di bawah agar makin siap menghadapi PSAS."
          : "Bagus! Perhatikan jawaban benar dan pembahasan pada soal yang masih keliru.";
      } else {
        predikatEl.textContent = "Perlu Latihan Ulang";
        pesanEl.textContent = "Nilaimu sudah keluar. Pelajari dulu kunci jawaban dan pembahasan di setiap soal, lalu tekan 'Ulangi Latihan' untuk mencoba lagi.";
      }

      const hasilBox = document.getElementById("hasil-box");
      hasilBox.style.display = "block";
      hasilBox.scrollIntoView({ behavior: "smooth" });
    }

    function resetLatihan() {
      sudahDikoreksi = false;
      formEl.reset();
      document.getElementById("hasil-box").style.display = "none";
      bankSoal.forEach((item, idx) => {
        const card = document.getElementById(`card-${idx}`);
        const bahasan = document.getElementById(`bahasan-${idx}`);
        card.classList.remove("benar", "salah");
        bahasan.style.display = "none";

        for (let o = 0; o < item.opsi.length; o++) {
          const lbl = document.getElementById(`label-${idx}-${o}`);
          if (lbl) {
            lbl.style.borderColor = "#cbd5e1";
            lbl.style.background = "#fff";
          }
        }
      });
      updateProgress();
      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    renderSoal();
  </script>
</body>
</html>
