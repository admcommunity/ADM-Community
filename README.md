<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ADM Community | Karate Event Organizer</title>
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700&display=swap" rel="stylesheet">
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Montserrat', sans-serif; }
    body { background: #0b1120; color: #e5e7eb; line-height: 1.6; }
    header { background: linear-gradient(135deg, #000000, #7f1d1d); padding: 90px 20px; text-align: center; }
    header h1 { font-size: 3.2rem; font-weight: 700; letter-spacing: 3px; }
    header p { margin-top: 15px; font-size: 1.1rem; color: #fecaca; }
    nav { background: #020617; display: flex; flex-wrap: wrap; justify-content: center; gap: 25px; padding: 15px; position: sticky; top: 0; z-index: 10; }
    nav a { color: #e5e7eb; text-decoration: none; font-weight: 600; transition: 0.3s; }
    nav a:hover { color: #ef4444; }
    section { padding: 90px 20px; max-width: 1200px; margin: auto; }
    section h2 { text-align: center; margin-bottom: 40px; font-size: 2.3rem; color: #f87171; }

    .about p { max-width: 900px; margin: auto; text-align: center; font-size: 1.05rem; }

    .services { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 25px; }
    .card { background: #020617; padding: 30px; border-radius: 16px; box-shadow: 0 10px 30px rgba(0,0,0,0.4); transition: 0.3s; }
    .card:hover { transform: translateY(-10px); }
    .card h3 { margin-bottom: 15px; color: #fca5a5; }

    .events ul { max-width: 800px; margin: auto; list-style: none; }
    .events li { background: #020617; padding: 25px; border-radius: 14px; margin-bottom: 18px; border-left: 4px solid #dc2626; }

    .gallery { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 20px; }
    .gallery div { background: #020617; height: 160px; border-radius: 14px; display: flex; align-items: center; justify-content: center; color: #9ca3af; font-size: 0.9rem; }

    .register { max-width: 700px; margin: auto; }
    .register iframe { width: 100%; height: 520px; border: none; border-radius: 16px; }

    .contact { text-align: center; }
    .contact a { display: inline-block; margin-top: 20px; background: #dc2626; color: white; padding: 16px 34px; border-radius: 30px; text-decoration: none; font-weight: 600; transition: 0.3s; }
    .contact a:hover { background: #b91c1c; }

    footer { background: #020617; text-align: center; padding: 25px; color: #9ca3af; font-size: 0.9rem; }

    .lang { text-align: center; margin-top: 30px; font-size: 0.95rem; color: #d1d5db; }
  </style>
</head>
<body>

<header>
  <h1>ADM COMMUNITY</h1>
  <p>Karate Event Organizer • Championship • Training Camp • Community</p>
</header>

<nav>
  <a href="#about">Tentang</a>
  <a href="#services">Layanan</a>
  <a href="#events">Event</a>
  <a href="#gallery">Galeri</a>
  <a href="#register">Pendaftaran</a>
  <a href="#contact">Kontak</a>
</nav>

<section id="about" class="about">
  <h2>Tentang ADM Community</h2>
  <p>
    <strong>ADM Community</strong> adalah event organizer profesional di bidang karate yang berfokus pada
    penyelenggaraan kejuaraan, training camp, sertifikasi, dan pengembangan komunitas.
    Kami mengusung nilai <em>Sportivitas, Profesionalisme, dan Bushido Spirit</em> dalam setiap event.
  </p>
</section>

<section id="services">
  <h2>Layanan Kami</h2>
  <div class="services">
    <div class="card">
      <h3>Kejuaraan Karate</h3>
      <p>Turnamen daerah, nasional, dan open championship dengan sistem pertandingan profesional.</p>
    </div>
    <div class="card">
      <h3>Training Camp</h3>
      <p>Pelatihan atlet, pelatih, dan dojo untuk peningkatan teknik dan mental juara.</p>
    </div>
    <div class="card">
      <h3>Sertifikasi Wasit & Pelatih</h3>
      <p>Program peningkatan kualitas SDM karate sesuai standar organisasi.</p>
    </div>
    <div class="card">
      <h3>Community & Exhibition</h3>
      <p>Event komunitas, uji tanding, dan ekshibisi karate.</p>
    </div>
  </div>
</section>

<section id="events" class="events">
  <h2>Event Unggulan</h2>
  <ul>
    <li><strong>ADM Open Karate Championship</strong><br/>Kejuaraan terbuka dengan sistem nasional.</li>
    <li><strong>National Karate Training Camp</strong><br/>Pelatihan intensif atlet dan pelatih.</li>
    <li><strong>Referee & Coach Certification</strong><br/>Sertifikasi resmi wasit dan pelatih.</li>
  </ul>
</section>

<section id="gallery">
  <h2>Galeri Kegiatan</h2>
  <div class="gallery">
    <div>Foto Event 1</div>
    <div>Foto Event 2</div>
    <div>Foto Event 3</div>
    <div>Foto Event 4</div>
  </div>
</section>

<section id="register" class="register">
  <h2>Pendaftaran Event</h2>
  <p style="text-align:center; margin-bottom:20px;">Daftarkan dojo atau atlet Anda melalui form resmi kami.</p>
  <iframe src="https://docs.google.com/forms/d/e/1FAIpQLSfDummyForm/viewform?embedded=true">Loading…</iframe>
</section>

<section id="contact" class="contact">
  <h2>Hubungi Kami</h2>
  <p>Kerja sama, sponsorship, atau informasi event:</p>
  <a href="https://wa.me/628000000000" target="_blank">WhatsApp ADM Community</a>
  <div class="lang">
    <p><strong>English Version (Preview)</strong><br/>
    ADM Community is a professional karate event organizer focusing on championships, training camps,
    and karate community development.</p>
  </div>
</section>

<footer>
  © 2026 ADM Community • Karate Event Organizer
</footer>

</body>
</html>
