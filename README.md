<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
  <title>Biodata | Sava Nur Alifah</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Poppins', system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', sans-serif;
      background: linear-gradient(145deg, #f9f3e8 0%, #ffe6dc 100%);
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 2rem 1.5rem;
      position: relative;
    }

    /* Efek latar belakang halus */
    body::before {
      content: "";
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: radial-gradient(circle at 20% 40%, rgba(255,215,200,0.3) 0%, rgba(255,235,220,0) 70%);
      pointer-events: none;
    }

    /* Kartu Utama */
    .card {
      max-width: 1100px;
      width: 100%;
      background: rgba(255, 255, 255, 0.92);
      backdrop-filter: blur(2px);
      border-radius: 56px;
      box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.2), 0 0 0 1px rgba(255,255,240,0.5);
      overflow: hidden;
      transition: all 0.4s cubic-bezier(0.2, 0.9, 0.4, 1.1);
      animation: fadeInUp 0.8s ease-out;
    }

    .card:hover {
      transform: translateY(-6px);
      box-shadow: 0 32px 64px -16px rgba(0, 0, 0, 0.25);
    }

    /* Konten Utama - Layout Flex Responsif */
    .container {
      display: flex;
      flex-wrap: wrap;
      gap: 2rem;
      padding: 2.2rem 2rem;
    }

    /* Sisi kiri: foto + info dasar */
    .profile-side {
      flex: 1.2;
      min-width: 240px;
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
      background: rgba(253, 245, 240, 0.6);
      border-radius: 48px;
      padding: 2rem 1rem;
      transition: all 0.3s;
    }

    /* Foto profil dengan efek glamor */
    .avatar-wrapper {
      position: relative;
      width: 180px;
      height: 180px;
      margin-bottom: 1.5rem;
    }

    .avatar {
      width: 100%;
      height: 100%;
      object-fit: cover;
      border-radius: 50%;
      box-shadow: 0 20px 30px -10px rgba(0, 0, 0, 0.2), 0 0 0 4px #ffffff, 0 0 0 8px #f1bc9c;
      transition: transform 0.3s ease, box-shadow 0.3s;
    }

    .avatar:hover {
      transform: scale(1.02);
      box-shadow: 0 25px 35px -12px rgba(0, 0, 0, 0.25), 0 0 0 4px #fff, 0 0 0 10px #e7a57b;
    }

    .name {
      font-size: 1.9rem;
      font-weight: 700;
      background: linear-gradient(135deg, #a16141, #cb7b53);
      background-clip: text;
      -webkit-background-clip: text;
      color: transparent;
      letter-spacing: -0.3px;
      margin-bottom: 0.5rem;
    }

    .class-school {
      background: #f5e2d4;
      padding: 0.4rem 1rem;
      border-radius: 60px;
      display: inline-block;
      font-weight: 500;
      color: #7e4e34;
      font-size: 1rem;
      backdrop-filter: blur(4px);
      margin-bottom: 1rem;
    }

    /* Tombol link Proyek Elegan */
    .project-btn {
      margin-top: 1.2rem;
      width: 100%;
    }

    .btn-link {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      background: #2c2b28;
      color: #fff3e8;
      text-decoration: none;
      font-weight: 500;
      padding: 12px 20px;
      border-radius: 60px;
      font-size: 0.9rem;
      transition: all 0.3s;
      box-shadow: 0 4px 8px rgba(0,0,0,0.05);
      border: 1px solid rgba(255,255,210,0.2);
      width: 100%;
      backdrop-filter: blur(4px);
    }

    .btn-link i {
      font-size: 1.2rem;
      transition: transform 0.2s;
    }

    .btn-link:hover {
      background: #cb7b53;
      transform: translateY(-3px);
      box-shadow: 0 12px 18px -8px rgba(203, 123, 83, 0.4);
      gap: 12px;
    }

    .btn-link:hover i {
      transform: translateX(4px);
    }

    /* Sisi kanan: detail biodata */
    .info-side {
      flex: 2;
      min-width: 260px;
      display: flex;
      flex-direction: column;
      gap: 1.6rem;
    }

    .info-card {
      background: white;
      border-radius: 32px;
      padding: 1.2rem 1.8rem;
      transition: all 0.3s;
      box-shadow: 0 8px 18px rgba(0, 0, 0, 0.03);
      border: 1px solid rgba(255, 210, 170, 0.4);
    }

    .info-card:hover {
      transform: translateX(6px);
      background: #fffef7;
      border-color: #f3cfb5;
      box-shadow: 0 12px 22px -12px rgba(0, 0, 0, 0.1);
    }

    .info-title {
      font-size: 1.25rem;
      font-weight: 600;
      color: #b25d39;
      letter-spacing: -0.2px;
      border-left: 4px solid #e9b28b;
      padding-left: 12px;
      margin-bottom: 12px;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .info-title i {
      font-size: 1.3rem;
    }

    .info-content {
      font-size: 1.1rem;
      color: #352217;
      line-height: 1.45;
      font-weight: 500;
      padding-left: 1rem;
      word-break: break-word;
    }

    .quote-block {
      background: linear-gradient(115deg, #fce9df, #fff4ed);
      border-radius: 28px;
      padding: 1.5rem 1.8rem;
      text-align: center;
      font-style: italic;
      border: 1px solid #ffe0ce;
    }

    .motivation-text {
      font-size: 1.2rem;
      font-weight: 500;
      color: #8a4c2c;
      position: relative;
      display: inline-block;
    }

    .motivation-text::before,
    .motivation-text::after {
      content: "“";
      font-size: 2rem;
      color: #e9b28b;
      font-family: serif;
      margin-right: 5px;
      vertical-align: middle;
    }
    .motivation-text::after {
      content: "”";
      margin-left: 5px;
    }

    /* efek animasi halus */
    @keyframes fadeInUp {
      from {
        opacity: 0;
        transform: translateY(30px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    /* Hobi & Cita-cita dengan ikon animasi */
    .hobby-list, .dream-list {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 6px;
    }
    .badge {
      background: #f7e3d9;
      padding: 6px 14px;
      border-radius: 40px;
      font-weight: 500;
      font-size: 0.9rem;
      color: #9b5c3a;
      transition: all 0.2s;
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }
    .badge:hover {
      background: #e7cbbd;
      transform: scale(1.02);
      color: #5a2e18;
    }

    /* Efek hover global */
    @media (max-width: 780px) {
      .container {
        padding: 1.5rem;
        gap: 1.5rem;
      }
      .name {
        font-size: 1.6rem;
      }
      .avatar-wrapper {
        width: 140px;
        height: 140px;
      }
      .info-content {
        font-size: 1rem;
      }
      .motivation-text {
        font-size: 1rem;
      }
      .btn-link {
        padding: 10px 16px;
      }
    }

    @media (max-width: 550px) {
      body {
        padding: 1rem;
      }
      .card {
        border-radius: 44px;
      }
      .container {
        padding: 1.2rem;
      }
      .info-card {
        padding: 1rem 1.2rem;
      }
    }

    /* Ikon dibuat dengan font awesome sederhana tanpa lib: gunakan karakter unicode */
    .icon-em {
      display: inline-block;
      width: 1.6rem;
      text-align: center;
      font-weight: 400;
    }
    .fake-icon {
      font-family: 'Segoe UI', system-ui;
    }
  </style>
</head>
<body>
<div class="card">
  <div class="container">
    <!-- Bagian Kiri: Foto & Nama + Tombol -->
    <div class="profile-side">
      <div class="avatar-wrapper">
        <!-- Foto profil via placeholder bergaya ilustrasi / gambar aesthetic (dibuat dengan data gambar SVG agar selalu tampil menarik, tanpa eksternal) -->
        <img class="avatar" src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 200 200'%3E%3Cdefs%3E%3ClinearGradient id='grad' x1='0%25' y1='0%25' x2='100%25' y2='100%25'%3E%3Cstop offset='0%25' stop-color='%23e2ab87'/%3E%3Cstop offset='100%25' stop-color='%23c27954'/%3E%3C/linearGradient%3E%3C/defs%3E%3Ccircle cx='100' cy='100' r='100' fill='url(%23grad)'/%3E%3Ccircle cx='100' cy='80' r='32' fill='%23ffffffcc'/%3E%3Ccircle cx='82' cy='72' r='4' fill='%238c4b2b'/%3E%3Ccircle cx='118' cy='72' r='4' fill='%238c4b2b'/%3E%3Cpath d='M75 120 Q100 138 125 120' stroke='%23f6e0cf' stroke-width='4' fill='none' stroke-linecap='round' /%3E%3Crect x='88' y='135' width='24' height='15' rx='8' fill='%235c2e1a'/%3E%3Ctext x='100' y='180' text-anchor='middle' fill='%23fef6ea' font-size='26' font-weight='bold' font-family='monospace'%3ESAVA%3C/text%3E%3C/svg%3E"
             alt="Foto Profil Sava Nur Alifah">
      </div>
      <div class="name">Sava Nur Alifah</div>
      <div class="class-school">
        📚 Kelas 10.5 | SMAN 15 Jakarta
      </div>
      <!-- Tombol Link Proyek sesuai permintaan -->
      <div class="project-btn">
        <a href="https://sva816040-sketch.github.io/Eco-School-Adventure-Misi-Selamatkan-Sekolah-/" target="_blank" rel="noopener noreferrer" class="btn-link">
          <span>🌿</span> Proyek Eco-School Adventure
          <span>✨</span>
        </a>
      </div>
      <div style="margin-top: 16px; font-size: 0.75rem; color:#b59681;">#FutureEducator</div>
    </div>

    <!-- Bagian Kanan: Informasi Detail -->
    <div class="info-side">
      <!-- Hobi -->
      <div class="info-card">
        <div class="info-title">
          <span>📖</span> Hobi & Minat
        </div>
        <div class="info-content">
          <div class="hobby-list">
            <span class="badge">📚 Membaca Buku</span>
            <span class="badge">✍️ Menulis Catatan</span>
            <span class="badge">🌱 Belajar Hal Baru</span>
          </div>
          <div style="margin-top: 12px;">
            Membaca buku adalah jendela dunia, terutama buku fiksi inspiratif dan pengembangan diri.
          </div>
        </div>
      </div>

      <!-- Cita-cita -->
      <div class="info-card">
        <div class="info-title">
          <span>🎓</span> Cita-Cita
        </div>
        <div class="info-content">
          <div class="dream-list">
            <span class="badge">👩‍🏫 Guru Profesional</span>
            <span class="badge">🌟 Inspirator Generasi</span>
          </div>
          <div style="margin-top: 8px;">
            Menjadi guru yang tidak hanya mengajar, tetapi juga menumbuhkan semangat belajar dan karakter mulia.
          </div>
        </div>
      </div>

      <!-- Motivasi: Kutipan dengan efek -->
      <div class="quote-block">
        <div class="info-title" style="border-left-color: transparent; justify-content: center; gap: 5px;">
          <span>💭</span> Motivasi Hidup
        </div>
        <div class="motivation-text">
          Kegagalan hanya mengalahkan mereka yang menyerah.
        </div>
        <div style="margin-top: 12px; font-size: 0.85rem; opacity: 0.7;">
          — Sava Nur Alifah, terus melangkah.
        </div>
      </div>
      
      <!-- Tambahan info sekolah dan biodata singkat -->
      <div class="info-card">
        <div class="info-title">
          <span>🏫</span> Sekolah & Kelas
        </div>
        <div class="info-content">
          <div><strong>📌 SMAN 15 Jakarta</strong> — Unggul dalam prestasi & karakter</div>
          <div><strong>🎒 Kelas 10.5</strong> (Fase E, Kurikulum Merdeka)</div>
          <div style="margin-top: 8px;">📍 Jakarta, Indonesia</div>
        </div>
      </div>
    </div>
  </div>
  <!-- footer halus -->
  <div style="text-align: center; padding: 1rem 2rem 1.5rem; font-size: 0.75rem; color:#bda18b; border-top: 1px solid #ffe3d4; background: rgba(255,245,236,0.5);">
    ✨ with determination — Sava Nur Alifah ✨
  </div>
</div>

<script>
  // (opsional) Interaksi micro dan animasi tambahan untuk membuat website lebih hidup
  // Menambahkan event listener sederhana untuk efek hover pada tombol dan kartu
  // Tidak ada library tambahan, hanya sentuhan javascript ringan untuk konsol ramah
  (function() {
    // Menambahkan efek animasi saat halaman dimuat dengan microinteraction
    const card = document.querySelector('.card');
    if(card) {
      card.style.animation = 'none';
      card.offsetHeight; // reflow
      card.style.animation = 'fadeInUp 0.8s ease-out';
    }
    
    // Efek 'klik' halus pada tombol proyek untuk menunjukkan responsif
    const projectLink = document.querySelector('.btn-link');
    if(projectLink) {
      projectLink.addEventListener('click', function(e) {
        // hanya menambahkan efek visual cepat (tanpa mencegah navigasi)
        this.style.transform = 'scale(0.97)';
        setTimeout(() => {
          this.style.transform = '';
        }, 150);
      });
    }
    
    // Menambahkan sentuhan elegan: tooltip kecil pada foto? (opsional)
    const avatarImg = document.querySelector('.avatar');
    if(avatarImg) {
      avatarImg.setAttribute('title', 'Sava Nur Alifah - semangat!');
    }
    
    // Efek sederhana saat hover pada info-card akan beresonansi
    const infoCards = document.querySelectorAll('.info-card');
    infoCards.forEach(card => {
      card.addEventListener('mouseenter', (e) => {
        card.style.transition = 'transform 0.2s ease, box-shadow 0.2s';
        card.style.transform = 'translateY(-4px)';
      });
      card.addEventListener('mouseleave', (e) => {
        card.style.transform = 'translateY(0px)';
      });
    });
    
    // Menampilkan pesan motivasi di console untuk kesan developer-friendly
    console.log("%c✨ Website Biodata Sava Nur Alifah ✨", "color: #cb7b53; font-size: 14px; font-weight: bold;");
    console.log("Motivasi: Kegagalan hanya mengalahkan mereka yang menyerah.");
  })();
</script>
</body>
</html>
