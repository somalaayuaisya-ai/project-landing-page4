<!--
Landing Page: Novel
File: landing-novel.html
Instructions: Save this content as `landing-novel.html` and open in a browser. Images are linked from the user's Pinterest pins (hotlinking may be blocked in some browsers; if so, download images and place them in the same folder, then update the src paths).
-->
<!doctype html>
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Novel "Gerimis di Senja" — Landing Page</title>
  <meta name="description" content="Landing page untuk novel fiksi romantis 'Gerimis di Senja'. Dapatkan sinopsis, cuplikan bab, ulasan, dan tombol pembelian." />
  <style>
    :root{--accent:#8b5cf6;--muted:#6b7280;--bg:#f8fafc}
    *{box-sizing:border-box}
    body{font-family:Inter, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;line-height:1.5;color:#111827;background:var(--bg);margin:0}
    .container{max-width:1100px;margin:0 auto;padding:32px}
    header{display:flex;align-items:center;justify-content:space-between;padding:12px 0}
    .brand{display:flex;gap:12px;align-items:center}
    .logo{width:48px;height:48px;border-radius:8px;background:linear-gradient(135deg,#f97316,#fb7185);display:flex;align-items:center;justify-content:center;color:white;font-weight:700}
    nav a{margin-left:18px;color:var(--muted);text-decoration:none}
    .hero{display:grid;grid-template-columns:1fr 420px;gap:32px;align-items:center;margin-top:28px}
    .book-card{background:white;border-radius:16px;padding:18px;box-shadow:0 6px 20px rgba(17,24,39,0.06)}
    h1{font-size:28px;margin:0 0 8px}
    p.lead{color:var(--muted);margin:0 0 18px}
    .cta{display:flex;gap:12px;margin-top:12px}
    .btn{padding:12px 18px;border-radius:10px;border:0;cursor:pointer;font-weight:600}
    .btn-primary{background:var(--accent);color:white}
    .btn-outline{background:transparent;border:1px solid #e6e9ee;color:#111827}
    .book-cover{width:100%;border-radius:10px;display:block}
    .meta{display:flex;gap:12px;color:var(--muted);font-size:14px;margin-top:12px}
    section{margin-top:36px}
    .grid-3{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
    .card{background:white;padding:16px;border-radius:12px;box-shadow:0 4px 12px rgba(17,24,39,0.04)}
    footer{margin-top:48px;padding:20px 0;color:var(--muted);text-align:center}
    @media (max-width:900px){.hero{grid-template-columns:1fr;}.grid-3{grid-template-columns:repeat(1,1fr)}nav a{display:none}.container{padding:18px}}
    /* small review style */
    .reviews{display:flex;flex-direction:column;gap:12px}
    .review{background:#fff9ff;border-radius:10px;padding:12px}
    .gallery{display:flex;gap:8px}
    .gallery img{width:100%;height:160px;object-fit:cover;border-radius:8px}
    .small{font-size:13px;color:var(--muted)}
    .badge{background:#ecfeff;color:#065f46;padding:6px 8px;border-radius:999px;font-weight:600}
    .form-row{display:flex;gap:8px}
    .input,textarea{width:100%;padding:10px;border-radius:8px;border:1px solid #e6e9ee}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="brand">
        <div class="logo">G</div>
        <div>
          <div style="font-weight:700">Gerimis di Senja</div>
          <div class="small">Novel — Fiksi Romantis</div>
        </div>
      </div>
      <nav>
        <a href="#sinopsis">Sinopsis</a>
        <a href="#cuplikan">Cuplikan</a>
        <a href="#ulasan">Ulasan</a>
        <a href="#beli" class="badge">Beli Sekarang</a>
      </nav>
    </header>

    <main>
      <section class="hero">
        <div>
          <div class="book-card">
            <h1>Gerimis di Senja</h1>
            <p class="lead">Sebuah kisah tentang bertemu, kehilangan, dan merajut harapan kembali di bawah langit senja. Cocok untuk pembaca yang menyukai novel emosional dengan karakter yang hidup.</p>
            <div class="meta">
              <div>📚 320 halaman</div>
              <div>✍️ Penulis: L. Nirmala</div>
              <div>⭐ 4.7/5 (2.4k ulasan)</div>
            </div>

            <div class="cta">
              <button class="btn btn-primary" onclick="document.getElementById('beli').scrollIntoView({behavior:'smooth'})">Beli E-book</button>
              <button class="btn btn-outline" onclick="document.getElementById('cuplikan').scrollIntoView({behavior:'smooth'})">Baca Cuplikan</button>
            </div>

            <div style="margin-top:16px" class="small">Terbit: 10 Januari 2025 • Genre: Romansa, Drama</div>
          </div>

          <section id="sinopsis">
            <h3>Sinopsis</h3>
            <p class="small">Di kota kecil yang selalu basah oleh hujan, Aira bertemu dengan Dimas — seorang fotografer yang menyimpan luka lama. Mereka belajar membuka lembar baru lewat percakapan panjang di bawah payung dan secangkir kopi hangat. Namun, rahasia dari masa lalu mengancam merobek kebahagiaan yang baru tumbuh. 'Gerimis di Senja' mengajak pembaca menapaki perjalanan penyembuhan dan keyakinan bahwa setiap gerimis membawa berkah tersendiri.</p>
          </section>

          <section id="cuplikan">
            <h3>Cuplikan Bab 1</h3>
            <div class="card">
              <p class="small">Angin membawa aroma tanah basah. Aira menatap jalan di depannya — genangan kecil memantulkan warna jingga senja. Di sana, seorang laki-laki dengan kamera tergantung di leher, sedang membidik suasana yang ia sebut 'kejujuran kota'. Mereka bertukar senyum, dan kehidupan mereka tak lagi sama.</p>
              <a href="#beli" style="display:inline-block;margin-top:10px" class="small">Lebih lanjut dalam versi lengkap...</a>
            </div>
          </section>

        </div>

        <aside>
          <div class="book-card">
            <strong>Pilihan Novel</strong>
            <div class="gallery" style="margin-top:10px; display:grid; grid-template-columns:1fr 1fr; gap:8px">
              <img src="https://i.pinimg.com/736x/b2/9f/69/b29f69ab945eec751b3eba6a0927492c.jpg" alt="Novel 1" />
              <img src="https://i.pinimg.com/1200x/d6/41/19/d64119d7b8494c198bceda5ab6574bb9.jpg" alt="Novel 2" />
              <img src="https://i.pinimg.com/736x/4b/bd/27/4bbd27399431bc5ce78e46ae0b317a31.jpg" alt="Novel 3" />
              <img src="https://i.pinimg.com/736x/39/44/54/394454a67deb54eb9025f940b2f35fa2.jpg" alt="Novel 4" />
            </div>
            <div style="margin-top:14px">
              <button class="btn btn-primary" style="width:100%" onclick="alert('Silakan pilih novel! (simulasi)')">Pilih Novel</button>
            </div>
          </div>
        </aside>

      </section>

      <section id="ulasan">
        <h3>Ulasan & Testimoni</h3>
        <div class="grid-3" style="margin-top:12px">
          <div class="card">
            <strong>Rina, 28</strong>
            <div class="small">"Bahasa yang lembut dan tokoh yang mudah disayangi. Saya menangis di bab terakhir."</div>
          </div>
          <div class="card">
            <strong>Kompas Buku</strong>
            <div class="small">"Sebuah novel pengantar empati — tata bahasa halus dan ritme yang pas."</div>
          </div>
          <div class="card">
            <strong>Anonim</strong>
            <div class="small">"Rekomendasi untuk penggemar cerita hangat dan reflektif."</div>
          </div>
        </div>
      </section>

      <section id="beli">
        <h3>Beli & Dapatkan Sample Gratis</h3>
        <div class="card" style="margin-top:12px;display:flex;gap:12px;align-items:center;flex-direction:column">
          <div style="width:100%">
            <div style="display:flex;gap:12px;align-items:center;flex-wrap:wrap">
              <div style="flex:1">
                <div style="font-weight:700">E-book — Rp 59.000</div>
                <div class="small">Format: PDF / EPUB • Pengiriman: via email</div>
              </div>
              <div>
                <button class="btn btn-primary" onclick="alert('Simulasi checkout — hubungi penjual asli untuk transaksi.')">Checkout</button>
              </div>
            </div>
          </div>

          <form id="form-newsletter" style="width:100%;margin-top:12px" onsubmit="event.preventDefault(); alert('Terima kasih! Sample akan dikirim ke email (simulasi).')">
            <div class="form-row">
              <input class="input" type="email" placeholder="Email kamu" required />
              <button class="btn btn-primary" type="submit">Kirim Sample</button>
            </div>
          </form>
        </div>
      </section>

    </main>

    <footer>
      © 2025 Gerimis di Senja — Semua hak dilindungi. Dibuat oleh Ayu Aisya.
    </footer>
  </div>

  <script>
    // Small enhancement: lazy-loading fallback for Pinterest images (their URLs sometimes redirect)
    document.addEventListener('DOMContentLoaded',()=>{
      document.querySelectorAll('img').forEach(img=>{
        if(img.complete && img.naturalWidth===0){ // failed to load
          img.style.display='none';
        }
      });
    });
  </script>
</body>
</html>
