
<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="description" content="Pankes Linux - LFS tabanlı, 64-bit, özel masaüstüne sahip Linux dağıtımı.">
<meta name="theme-color" content="#090d18">

<title>Pankes Linux</title>

<style>
:root {
  --bg: #090d18;
  --surface: #111827;
  --surface2: #1b2638;
  --text: #f5f7fa;
  --muted: #aab5c5;
  --accent: #ff8a24;
  --accent2: #e65c12;
  --border: rgba(255,255,255,.1);
}

* {
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  background:
    radial-gradient(circle at 85% 5%, rgba(255,138,36,.13), transparent 30%),
    var(--bg);
  color: var(--text);
  font-family: system-ui, Arial, sans-serif;
  line-height: 1.6;
}

a {
  color: inherit;
}

.container {
  width: min(1120px, calc(100% - 36px));
  margin: auto;
}

header {
  position: sticky;
  top: 0;
  z-index: 10;
  background: rgba(9,13,24,.92);
  backdrop-filter: blur(14px);
  border-bottom: 1px solid var(--border);
}

nav {
  min-height: 72px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 20px;
}

.brand {
  display: flex;
  align-items: center;
  gap: 12px;
  font-weight: 800;
  font-size: 19px;
  text-decoration: none;
}

.logo {
  width: 42px;
  height: 42px;
  display: grid;
  place-items: center;
  border-radius: 13px;
  background: linear-gradient(135deg,var(--accent),var(--accent2));
  font-size: 24px;
  font-weight: 900;
}

.nav-links {
  display: flex;
  gap: 22px;
}

.nav-links a {
  text-decoration: none;
  color: var(--muted);
  font-size: 14px;
}

.nav-links a:hover {
  color: var(--accent);
}

.hero {
  min-height: 570px;
  display: grid;
  align-items: center;
  padding: 75px 0;
}

.hero-grid {
  display: grid;
  grid-template-columns: 1.2fr .8fr;
  gap: 40px;
  align-items: center;
}

.tag {
  display: inline-block;
  padding: 7px 13px;
  border-radius: 30px;
  color: var(--accent);
  border: 1px solid rgba(255,138,36,.3);
  background: rgba(255,138,36,.07);
  font-size: 13px;
}

h1 {
  margin: 20px 0;
  font-size: clamp(48px,8vw,82px);
  line-height: 1;
  letter-spacing: -4px;
}

.lead {
  color: var(--muted);
  font-size: 19px;
  max-width: 600px;
  margin-bottom: 28px;
}

.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

.button {
  display: inline-flex;
  min-height: 50px;
  align-items: center;
  justify-content: center;
  padding: 0 22px;
  border-radius: 12px;
  background: linear-gradient(135deg,var(--accent),var(--accent2));
  color: white;
  text-decoration: none;
  font-weight: 750;
  transition: .2s;
}

.button:hover {
  transform: translateY(-3px);
  filter: brightness(1.1);
}

.button-secondary {
  background: var(--surface);
  border: 1px solid var(--border);
}

.hero-panel {
  padding: 25px;
  border: 1px solid var(--border);
  border-radius: 20px;
  background: linear-gradient(145deg,#1b2638,#111827);
  box-shadow: 0 20px 70px rgba(0,0,0,.25);
}

.terminal-bar {
  display: flex;
  gap: 8px;
  margin-bottom: 20px;
}

.terminal-bar span {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: #555;
}

.terminal-bar span:first-child {background:#ff6464;}
.terminal-bar span:nth-child(2) {background:#ffd166;}
.terminal-bar span:nth-child(3) {background:#63d69b;}

.terminal-code {
  color: #d6deeb;
  font: 13px/2 ui-monospace,monospace;
  white-space: pre-wrap;
}

.terminal-code strong {
  color: var(--accent);
}

section {
  padding: 65px 0;
}

.section-title {
  font-size: clamp(30px,5vw,43px);
  margin: 0 0 15px;
  letter-spacing: -1px;
}

.section-subtitle {
  color: var(--muted);
  margin-bottom: 28px;
  max-width: 700px;
}

.feature-grid {
  display: grid;
  grid-template-columns: repeat(4,1fr);
  gap: 15px;
}

.feature-card {
  min-height: 180px;
  padding: 22px;
  border: 1px solid var(--border);
  border-radius: 16px;
  background: rgba(17,24,39,.85);
  transition: .2s;
}

.feature-card:hover {
  transform: translateY(-4px);
  border-color: var(--accent);
}

.feature-icon {
  color: var(--accent);
  font-size: 27px;
}

.feature-card h3 {
  margin: 12px 0 7px;
}

.feature-card p {
  margin: 0;
  color: var(--muted);
  font-size: 14px;
}

.spec-wrap {
  overflow-x: auto;
  border: 1px solid var(--border);
  border-radius: 16px;
}

table {
  width: 100%;
  border-collapse: collapse;
  background: var(--surface);
}

th,td {
  padding: 15px 20px;
  border-bottom: 1px solid var(--border);
  text-align: left;
}

th {
  color: var(--muted);
  width: 38%;
}

td {
  color: var(--text);
}

tr:last-child th,
tr:last-child td {
  border-bottom: 0;
}

.desktop-grid {
  display: grid;
  grid-template-columns: repeat(2,1fr);
  gap: 15px;
}

.desktop-card {
  padding: 22px;
  border: 1px solid var(--border);
  background: var(--surface);
  border-radius: 16px;
}

.desktop-card h3 {
  margin: 0 0 8px;
  color: var(--accent);
}

.desktop-card p {
  color: var(--muted);
  margin: 0;
}

.project {
  padding: 30px;
  border: 1px solid rgba(255,138,36,.25);
  border-radius: 18px;
  background: linear-gradient(135deg,rgba(255,138,36,.12),var(--surface));
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 20px;
}

.project h2 {
  margin: 0 0 7px;
}

.project p {
  color: var(--muted);
  margin: 0;
}

footer {
  margin-top: 30px;
  border-top: 1px solid var(--border);
}

.footer-inner {
  min-height: 85px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 15px;
  color: var(--muted);
  font-size: 14px;
}

@media(max-width:850px) {
  .hero-grid {
    grid-template-columns: 1fr;
  }

  .feature-grid {
    grid-template-columns: repeat(2,1fr);
  }

  .project {
    flex-direction: column;
    align-items: flex-start;
  }
}

@media(max-width:560px) {
  .nav-links {
    display: none;
  }

  .feature-grid,
  .desktop-grid {
    grid-template-columns: 1fr;
  }

  .hero {
    padding: 55px 0;
  }

  h1 {
    font-size: 49px;
  }

  .footer-inner {
    flex-direction: column;
    justify-content: center;
    align-items: flex-start;
    padding: 18px 0;
  }
}
</style>
</head>

<body>

<header>
  <nav class="container">
    <a class="brand" href="#top">
      <span class="logo">P</span>
      <span>Pankes Linux</span>
    </a>

    <div class="nav-links">
      <a href="#ozellikler">Özellikler</a>
      <a href="#masaustu">Masaüstü</a>
      <a href="#sistem">Sistem</a>
      <a href="#indir">İndir</a>
    </div>
  </nav>
</header>

<main id="top">

<section class="hero">
  <div class="container hero-grid">

    <div>
      <span class="tag">LFS • 64-bit • Bağımsız Linux</span>

      <h1>Pankes<br>Linux</h1>

      <p class="lead">
        Kendi masaüstü ortamına, özel tasarımına ve
        özgün sistem araçlarına sahip Linux dağıtımı.
        Crafted for Kaan.
      </p>

      <div class="actions">
        <a class="button"
           href="https://drive.google.com/file/d/1qesZo1lQYq5zKC0GjhBqnqcmNRZDTFuT/view?usp=sharing"
           target="_blank"
           rel="noopener noreferrer">
          ISO'yu indir
        </a>

        <a class="button button-secondary" href="#sistem">
          Sistem özellikleri
        </a>
      </div>
    </div>

    <div class="hero-panel">
      <div class="terminal-bar">
        <span></span><span></span><span></span>
      </div>

      <pre class="terminal-code"><strong>pankes@linux:~$</strong> uname -m
x86_64

<strong>pankes@linux:~$</strong> pankes-info

Operating System: Pankes Linux
Architecture: x86_64
Base: Linux From Scratch
Desktop: Pankes Desktop
Theme: Dark Orange</pre>
    </div>

  </div>
</section>

<section id="ozellikler">
  <div class="container">

    <h2 class="section-title">Öne çıkan özellikler</h2>

    <p class="section-subtitle">
      Pankes Linux için tasarlanan temel özellikler.
    </p>

    <div class="feature-grid">

      <article class="feature-card">
        <div class="feature-icon">◆</div>
        <h3>LFS tabanlı</h3>
        <p>Linux From Scratch temelli bağımsız Linux dağıtımı.</p>
      </article>

      <article class="feature-card">
        <div class="feature-icon">64</div>
        <h3>64-bit sistem</h3>
        <p>x86_64 mimarisi için tasarlanmıştır.</p>
      </article>

      <article class="feature-card">
        <div class="feature-icon">▣</div>
        <h3>Özel masaüstü</h3>
        <p>Pankes Desktop adıyla özgün masaüstü ortamı.</p>
      </article>

      <article class="feature-card">
        <div class="feature-icon">▸</div>
        <h3>Önyüklenebilir ISO</h3>
        <p>VirtualBox ve uyumlu bilgisayarlar için ISO hedefi.</p>
      </article>

      <article class="feature-card">
        <div class="feature-icon">⚙</div>
        <h3>Windows desteği</h3>
        <p>Wine aracılığıyla uyumlu EXE uygulamalarını çalıştırma hedefi.</p>
      </article>

      <article class="feature-card">
        <div class="feature-icon">◈</div>
        <h3>Çoklu dil</h3>
        <p>Türkçe, İngilizce ve diğer diller için destek.</p>
      </article>

      <article class="feature-card">
        <div class="feature-icon">⬡</div>
        <h3>Güvenlik</h3>
        <p>Kullanıcı izinleri ve güvenlik duvarı desteği.</p>
      </article>

      <article class="feature-card">
        <div class="feature-icon">✦</div>
        <h3>Özel tasarım</h3>
        <p>Siyah ve turuncu renklerle Pankes kimliği.</p>
      </article>

    </div>
  </div>
</section>

<section id="masaustu">
  <div class="container">

    <h2 class="section-title">Pankes Desktop</h2>

    <p class="section-subtitle">
      Pankes Linux için geliştirilecek özel masaüstü ortamı.
    </p>

    <div class="desktop-grid">

      <article class="desktop-card">
        <h3>▣ Pankes Start</h3>
        <p>Yan tarafta bulunan Başlat menüsü ve uygulama listesi.</p>
      </article>

      <article class="desktop-card">
        <h3>▤ Pankes Files</h3>
        <p>Dosyaları ve klasörleri yönetmek için dosya yöneticisi.</p>
      </article>

      <article class="desktop-card">
        <h3>⚙ Pankes Settings</h3>
        <p>Görüntü, ses, ağ, kullanıcı ve sistem ayarları.</p>
      </article>

      <article class="desktop-card">
        <h3>▸ Pankes Terminal</h3>
        <p>Linux komutlarını çalıştırmak için terminal.</p>
      </article>

      <article class="desktop-card">
        <h3>◈ Pankes Store</h3>
        <p>Uygulamaları arama ve yükleme merkezi.</p>
      </article>

      <article class="desktop-card">
        <h3>✦ Pankes Update</h3>
        <p>Sistem güncellemelerini yönetme aracı.</p>
      </article>

      <article class="desktop-card">
        <h3>▣ Bildirim merkezi</h3>
        <p>Sistem ve uygulama bildirimlerini görüntüleme.</p>
      </article>

      <article class="desktop-card">
        <h3>◉ Animasyonlu açılış</h3>
        <p>Pankes logosuyla özel açılış ekranı.</p>
      </article>

    </div>
  </div>
</section>

<section id="sistem">
  <div class="container">

    <h2 class="section-title">Sistem gereksinimleri</h2>

    <p class="section-subtitle">
      Aşağıdaki değerler hedeflenen minimum ve önerilen donanım gereksinimleridir.
    </p>

    <div class="spec-wrap">
      <table>
        <tbody>

          <tr>
            <th>İşletim sistemi</th>
            <td>Pankes Linux</td>
          </tr>

          <tr>
            <th>Temel</th>
            <td>Linux From Scratch</td>
          </tr>

          <tr>
            <th>Mimari</th>
            <td>x86_64 (64-bit)</td>
          </tr>

          <tr>
            <th>Masaüstü</th>
            <td>Pankes Desktop</td>
          </tr>

          <tr>
            <th>Minimum RAM</th>
            <td>2 GB</td>
          </tr>

          <tr>
            <th>Önerilen RAM</th>
            <td>4-8 GB</td>
          </tr>

          <tr>
            <th>Minimum işlemci</th>
            <td>2 çekirdekli 64-bit işlemci</td>
          </tr>

          <tr>
            <th>Önerilen işlemci</th>
            <td>4 çekirdekli işlemci</td>
          </tr>

          <tr>
            <th>Minimum disk</th>
            <td>20 GB</td>
          </tr>

          <tr>
            <th>Önerilen disk</th>
            <td>40 GB</td>
          </tr>

          <tr>
            <th>Minimum ekran</th>
            <td>1024 × 768</td>
          </tr>

          <tr>
            <th>Önerilen ekran</th>
            <td>1920 × 1080</td>
          </tr>

          <tr>
            <th>Sanallaştırma</th>
            <td>VirtualBox</td>
          </tr>

          <tr>
            <th>Dağıtım türü</th>
            <td>Bağımsız Linux dağıtımı</td>
          </tr>

        </tbody>
      </table>
    </div>

  </div>
</section>

<section>
  <div class="container">

    <div class="project" id="indir">

      <div>
        <h2>Pankes Linux</h2>
        <p>Crafted for Kaan · 64-bit · LFS</p>
      </div>

      <a class="button"
         href="https://drive.google.com/file/d/1qesZo1lQYq5zKC0GjhBqnqcmNRZDTFuT/view?usp=sharing"
         target="_blank"
         rel="noopener noreferrer">
        ISO dosyasını aç
      </a>

    </div>

  </div>
</section>

</main>

<footer>
  <div class="container footer-inner">
    <span>© <span id="year"></span> Pankes Linux</span>
    <span>Crafted for Kaan</span>
  </div>
</footer>

<script>
document.getElementById("year").textContent =
  new Date().getFullYear();
</script>

</body>
</html>
