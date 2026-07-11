<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Alexsa Official - Link Bio (JS Version)</title>
<style>
  :root{
    --bg-dark: #0b0d12;
    --card-bg: rgba(255,255,255,0.06);
    --card-border: rgba(255,255,255,0.12);
    --card-hover: rgba(255,255,255,0.12);
    --text-main: #f5f6fa;
    --text-sub: rgba(245,246,250,0.55);
    --accent: #38bdf8;
  }
  * { box-sizing: border-box; }
  body{
    margin:0;
    font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    background-color: var(--bg-dark);
    color: var(--text-main);
    min-height: 100vh;
    display:flex;
    justify-content:center;
  }
  .background{
    position: fixed;
    inset: 0;
    overflow: hidden;
    filter: brightness(0.35) saturate(0.9);
    z-index: 0;
  }
  .background video{
    position: absolute;
    top: 50%;
    left: 50%;
    min-width: 100%;
    min-height: 100%;
    width: auto;
    height: auto;
    transform: translate(-50%, -50%);
    object-fit: cover;
  }
  .page{
    position: relative;
    z-index: 1;
    width: 100%;
    max-width: 420px;
    padding: 48px 20px 60px;
    text-align: center;
  }
  .avatar-wrap{
    width: 120px;
    height: 120px;
    margin: 0 auto 20px;
    border-radius: 50%;
    padding: 4px;
    background: radial-gradient(circle at center, var(--accent), transparent 70%);
    box-shadow: 0 0 25px rgba(56,189,248,0.6);
  }
  .avatar-wrap img{
    width: 100%;
    height: 100%;
    border-radius: 50%;
    object-fit: cover;
    display: block;
    background: #111;
  }
  .name{
    font-size: 26px;
    font-weight: 700;
    display:flex;
    align-items:center;
    justify-content:center;
    gap:8px;
    margin: 0 0 6px;
  }
  .badge{ color: var(--accent); font-size: 20px; }
  .role{ font-size: 14px; color: var(--text-sub); margin: 0 0 2px; }
  .tagline{ font-size: 13px; color: var(--text-sub); margin: 0 0 32px; }
  .links{ display:flex; flex-direction: column; gap: 14px; }
  .link-item{
    display:flex;
    align-items:center;
    gap:14px;
    background: var(--card-bg);
    border: 1px solid var(--card-border);
    backdrop-filter: blur(10px);
    -webkit-backdrop-filter: blur(10px);
    border-radius: 16px;
    padding: 14px 18px;
    text-decoration: none;
    color: var(--text-main);
    transition: background 0.2s ease, transform 0.15s ease;
  }
  .link-item:hover{ background: var(--card-hover); transform: translateY(-2px); }
  .link-icon{
    width: 36px;
    height: 36px;
    border-radius: 10px;
    display:flex;
    align-items:center;
    justify-content:center;
    font-size: 18px;
    flex-shrink:0;
    overflow:hidden;
  }
  .link-icon img{ width:100%; height:100%; object-fit:cover; }
  .link-label{ flex:1; text-align:left; font-weight: 600; font-size: 15px; }
  .chevron{ color: var(--text-sub); font-size: 16px; }
  .footer{
    margin-top: 40px;
    font-size: 11px;
    letter-spacing: 1px;
    color: rgba(56,189,248,0.5);
    text-transform: uppercase;
  }
  .music-toggle{
    position: fixed;
    bottom: 20px;
    right: 20px;
    z-index: 2;
    width: 48px;
    height: 48px;
    border-radius: 50%;
    background: var(--card-bg);
    border: 1px solid var(--card-border);
    backdrop-filter: blur(10px);
    -webkit-backdrop-filter: blur(10px);
    color: var(--text-main);
    font-size: 20px;
    display:flex;
    align-items:center;
    justify-content:center;
    cursor: pointer;
  }
</style>
</head>
<body>

<div class="background" id="bg"></div>

<div class="page">
  <div class="avatar-wrap">
    <img id="avatarImg" src="" alt="Foto Profil">
  </div>
  <h1 class="name" id="nameText"></h1>
  <p class="role" id="roleText"></p>
  <p class="tagline" id="taglineText"></p>

  <div class="links" id="linksContainer">
    <!-- Link akan otomatis dibuat oleh JavaScript -->
  </div>

  <p class="footer" id="footerText"></p>
</div>

<!-- tombol kecil untuk play/pause musik, muncul otomatis lewat JS -->
<button class="music-toggle" id="musicToggle" title="Play/Pause Musik">🔇</button>

<script>
/* =========================================================
   SEMUA PENGATURAN ADA DI SINI. GANTI NILAI DI BAWAH INI SAJA.
   ========================================================= */

const CONFIG = {
  // ganti dengan link video background (url online atau file lokal, format mp4)
  background: "https://files.catbox.moe/c9ywc7.mp4",

  // ganti dengan link/file foto profil
  avatar: "https://files.catbox.moe/xzmhdq.jpg",

  name: "Alexsa Official",
  verifiedBadge: true, // true = tampilkan centang biru, false = sembunyikan
  role: "Cyber Security | Tech enthusiast",
  tagline: "Building modern innovation in the world of emerging technology",
  footer: "Made with @AlexsaLyora",

  // ganti dengan link/file musik yang mau diputar otomatis (mp3/ogg)
  music: "https://files.catbox.moe/7z8eiz.mp3",
  musicAutoplay: true, // true = coba putar otomatis saat web dibuka
  musicLoop: true,     // true = musik diulang terus menerus

  // daftar tombol link sosial media.
  // tambah baris baru untuk menambah tombol, hapus baris untuk menghapus tombol
  links: [
    {
      label: "Instagram",
      url: "https://instagram.co/thannoffc21",
      icon: "image", // "emoji" pakai teks emoji, "image" pakai file gambar
      value: "https://files.catbox.moe/m9h5h7.jpg",
      bgColor: "#facc15"
    },
    {
      label: "Github",
      url: "https://github.com/tannprtma3-sudo",
      icon: "image",
      value: "https://files.catbox.moe/vlcs5x.jpg",
      bgColor: "#000000"
    },
    {
      label: "TikTok",
      url: "https://tiktok.com/@alexsa4you",
      icon: "image",
      value: "https://files.catbox.moe/6p1315.jpg",
      bgColor: "#000000"
    },
    {
      label: "YouTube",
      url: "https://www.youtube.com/@AlexsaOfficial21",
      icon: "image",
      value: "https://files.catbox.moe/yqcpan.jpg",
      bgColor: "#ff0000"
    },
    {
      label: "WhatsApp",
      url: "https://wa.me/628981874512",
      icon: "image",
      value: "https://files.catbox.moe/b4kmpy.jpg",
      bgColor: "#25D366"
    },
    {
      label: "Telegram Channel",
      url: "https://t.me/+sjvTGh7yxadjMDU1",
      icon: "image",
      value: "https://files.catbox.moe/b6px81.jpg",
      bgColor: "#25D366"
    },
    {
      label: "Telegram",
      url: "https://t.me/AlexsaOfficial",
      icon: "image",       // pakai file gambar
      value: "https://files.catbox.moe/yoz4lf.png", // nama file gambar icon
      bgColor: "#229ED9"
    }
  ]
};

/* =========================================================
   BAGIAN DI BAWAH INI TIDAK PERLU DIUBAH
   (kode yang membaca CONFIG di atas dan menampilkannya ke halaman)
   ========================================================= */

// Membuat elemen video secara otomatis untuk background
const bgContainer = document.getElementById("bg");
bgContainer.innerHTML = `
  <video autoplay muted loop playsinline>
    <source src="${CONFIG.background}" type="video/mp4">
  </video>
`;

document.getElementById("avatarImg").src = CONFIG.avatar;

document.getElementById("nameText").innerHTML =
  CONFIG.name + (CONFIG.verifiedBadge ? ' <span class="badge">✔️</span>' : '');

document.getElementById("roleText").textContent = CONFIG.role;
document.getElementById("taglineText").textContent = CONFIG.tagline;
document.getElementById("footerText").textContent = CONFIG.footer;

const container = document.getElementById("linksContainer");

CONFIG.links.forEach(link => {
  const a = document.createElement("a");
  a.className = "link-item";
  a.href = link.url;
  a.target = "_blank";
  a.rel = "noopener noreferrer";

  const iconDiv = document.createElement("div");
  iconDiv.className = "link-icon";
  iconDiv.style.background = link.bgColor || "#333";

  if (link.icon === "image") {
    const img = document.createElement("img");
    img.src = link.value;
    img.alt = link.label;
    iconDiv.appendChild(img);
  } else {
    iconDiv.textContent = link.value;
  }

  const labelSpan = document.createElement("span");
  labelSpan.className = "link-label";
  labelSpan.textContent = link.label;

  const chevron = document.createElement("span");
  chevron.className = "chevron";
  chevron.textContent = "›";

  a.appendChild(iconDiv);
  a.appendChild(labelSpan);
  a.appendChild(chevron);

  container.appendChild(a);
});

/* =========================================================
   FITUR MUSIK AUTOPLAY
   Browser modern (Chrome, Safari, dll) memblokir audio
   autoplay dengan suara jika belum ada interaksi user.
   Solusi: coba play otomatis, kalau diblokir browser,
   musik akan otomatis mulai begitu user pertama kali
   klik/tap di mana saja pada halaman.
   ========================================================= */

const bgMusic = document.createElement("audio");
bgMusic.id = "bgMusic";
bgMusic.src = CONFIG.music;
bgMusic.loop = CONFIG.musicLoop;
bgMusic.preload = "auto";
document.body.appendChild(bgMusic);

const musicToggle = document.getElementById("musicToggle");

function updateToggleIcon(){
  musicToggle.textContent = bgMusic.paused ? "🔇" : "🔊";
}

function tryAutoplayMusic(){
  if (!CONFIG.musicAutoplay) {
    updateToggleIcon();
    return;
  }
  const playPromise = bgMusic.play();
  if (playPromise !== undefined) {
    playPromise
      .then(() => {
        updateToggleIcon();
      })
      .catch(() => {
        // Autoplay diblokir browser, tunggu interaksi pertama user
        updateToggleIcon();
        const startOnInteraction = () => {
          bgMusic.play().then(updateToggleIcon).catch(() => {});
          document.removeEventListener("click", startOnInteraction);
          document.removeEventListener("touchstart", startOnInteraction);
        };
        document.addEventListener("click", startOnInteraction, { once: true });
        document.addEventListener("touchstart", startOnInteraction, { once: true });
      });
  }
}

musicToggle.addEventListener("click", () => {
  if (bgMusic.paused) {
    bgMusic.play().then(updateToggleIcon).catch(() => {});
  } else {
    bgMusic.pause();
    updateToggleIcon();
  }
});

window.addEventListener("DOMContentLoaded", tryAutoplayMusic);
// Jaga-jaga kalau script ini dimuat setelah DOMContentLoaded
if (document.readyState === "complete" || document.readyState === "interactive") {
  tryAutoplayMusic();
}
</script>

</body>
</html>
