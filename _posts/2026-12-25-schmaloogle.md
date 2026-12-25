---
title: "Shmaloogleville — Mini-Shrine"
date: 2026-12-25 16:20:00 -0300
categories: [Shrines]
tags: [shrine, smiling-friends, shmaloogles]
---

<style>
  .shmaloogle-shrine {
    position: relative;
    overflow: hidden;
    margin: 1.5rem 0;
    padding: 1.25rem;
    border: 4px ridge #ff69b4;
    background:
      radial-gradient(circle at 20% 25%, rgba(255, 230, 0, 0.18), transparent 40%),
      radial-gradient(circle at 80% 75%, rgba(0, 245, 212, 0.18), transparent 40%),
      linear-gradient(135deg, #1b0a33, #2e1065, #0f3b3e, #3b0d3f);
    background-size: 100% 100%, 100% 100%, 300% 300%;
    animation: shm-bg 16s ease infinite;
    color: #fff6d6;
    font-family: "Courier New", Courier, monospace;
    box-shadow: 0 0 20px rgba(255, 105, 180, 0.35), inset 0 0 18px rgba(0, 255, 170, 0.14);
    transition: filter 0.3s ease;
  }
  .shmaloogle-shrine::after {
    content: "";
    position: absolute;
    inset: 0;
    pointer-events: none;
    background: repeating-linear-gradient(
      to bottom,
      rgba(255, 255, 255, 0.025) 0px,
      rgba(255, 255, 255, 0.025) 1px,
      transparent 2px,
      transparent 4px
    );
  }
  @keyframes shm-bg {
    0% { background-position: 0 0, 0 0, 0% 50%; }
    50% { background-position: 0 0, 0 0, 100% 50%; }
    100% { background-position: 0 0, 0 0, 0% 50%; }
  }
  @keyframes shm-marquee {
    0% { transform: translateX(0); }
    100% { transform: translateX(-100%); }
  }
  @keyframes shm-bounce {
    0%, 100% { transform: translateY(0) rotate(-1deg); }
    50% { transform: translateY(-4px) rotate(1deg); }
  }
  @keyframes shm-hue {
    0% { filter: hue-rotate(0deg); }
    100% { filter: hue-rotate(360deg); }
  }
  .shm-marquee {
    overflow: hidden;
    white-space: nowrap;
    border: 2px dashed #ffe600;
    background: rgba(0, 0, 0, 0.48);
    padding: 0.28rem 0;
    margin-bottom: 1rem;
    font-size: 0.78rem;
    color: #ffe600;
  }
  .shm-marquee span {
    display: inline-block;
    padding-left: 100%;
    animation: shm-marquee 18s linear infinite;
  }
  .shm-marquee:hover span {
    animation-play-state: paused;
  }
  .shm-header {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 0.8rem;
    margin-bottom: 1rem;
  }
  .shm-title {
    margin: 0 !important;
    font-size: 1.6rem !important;
    font-weight: 700;
    letter-spacing: 0.05em;
    color: #7cffcb !important;
    text-shadow: 2px 2px #ff4fd8, -1px -1px #ffe600;
    animation: shm-bounce 2.6s ease-in-out infinite;
    border: none !important;
  }
  .shm-badge {
    font-size: 0.74rem;
    padding: 0.22rem 0.6rem;
    border: 2px solid #ffe600;
    background: rgba(255, 79, 216, 0.28);
    color: #fff;
    font-weight: 700;
  }
  .shm-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 0.9rem;
    margin-bottom: 0.9rem;
  }
  .shm-card {
    border: 2px outset #ff85c0;
    background: rgba(14, 4, 28, 0.76);
    padding: 0.85rem;
    font-size: 0.86rem;
    line-height: 1.5;
  }
  .shm-card h3 {
    margin: 0 0 0.45rem 0 !important;
    font-size: 0.86rem !important;
    color: #ffe600 !important;
    text-transform: uppercase;
    border-bottom: 1px dotted #7cffcb;
    padding-bottom: 0.2rem;
  }
  .shm-meter {
    background: #130721;
    border: 1px solid #7cffcb;
    height: 12px;
    margin-top: 0.35rem;
  }
  .shm-meter-fill {
    height: 100%;
    width: 100%;
    background: linear-gradient(90deg, #ff69b4, #ffe600, #7cffcb, #ff69b4);
    animation: shm-hue 3.5s linear infinite;
  }
  .shm-actions {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 0.7rem;
    border-top: 2px dashed #7cffcb;
    padding-top: 0.85rem;
  }
  .shm-btn {
    background: #ffe600;
    color: #1b0a33;
    border: 3px outset #ff69b4;
    padding: 0.38rem 0.9rem;
    font-family: inherit;
    font-size: 0.8rem;
    font-weight: 700;
    text-transform: uppercase;
    cursor: pointer;
  }
  .shm-btn:active {
    border-style: inset;
  }
  .shm-status {
    font-size: 0.8rem;
    color: #7cffcb;
    font-style: italic;
  }
  .shm-stamps {
    display: flex;
    flex-wrap: wrap;
    gap: 0.4rem;
    margin-top: 0.85rem;
  }
  .shm-stamp {
    font-size: 0.7rem;
    padding: 0.15rem 0.45rem;
    border: 1px solid #ff85c0;
    background: rgba(255, 105, 180, 0.14);
    color: #fff6d6;
  }
</style>

<div class="shmaloogle-shrine" id="shm-box">
  <div class="shm-marquee">
    <span>★ BEM-VINDO A SHMALOOGLEVILLE ★ PROIBIDO BOOGLAR A MÁQUINA ★ CUIDADO COM O MAGO CALVO ★ PARADA OBRIGATÓRIA NO WAWA ★</span>
  </div>
  <div class="shm-header">
    <h2 class="shm-title">Shmaloogles</h2>
    <div class="shm-badge">S3E07 • SMILING FRIENDS</div>
  </div>
  <div class="shm-grid">
    <div class="shm-card">
      <h3>Moradores ilustres</h3>
      <ul style="margin:0; padding-left:1.2rem;">
        <li><strong>King Shmaloogle</strong></li>
        <li><strong>Princess Shmaloogle</strong></li>
        <li><strong>Mechanic Shmaloogle</strong></li>
        <li><strong>Chill Shmaloogle</strong></li>
      </ul>
    </div>
    <div class="shm-card">
      <h3>Ficha da vila</h3>
      <div><strong>Lar:</strong> Shmaloogleville</div>
      <div><strong>Aliados:</strong> Pim e Charlie</div>
      <div><strong>Vibe:</strong> cantar, dançar e shmalooglar</div>
      <div><strong>Inimigo (ex):</strong> Mago querendo creme capilar</div>
      <div class="shm-meter"><div class="shm-meter-fill"></div></div>
    </div>
  </div>
  <div class="shm-card" style="margin-bottom:0.9rem;">
    <h3>Coisas que importam</h3>
    <ul style="margin:0; padding-left:1.2rem;">
      <li><strong>Gostam:</strong> shmalooglar, glooglar, wooglar, nadar e ficar presos em bolhas.</li>
      <li><strong>Odeiam:</strong> quando a Máquina Shmaloogle resolve booglar.</li>
      <li><strong>Final feliz:</strong> todo mundo sobrevive ao castelo e vai lanchar no Wawa.</li>
    </ul>
  </div>
  <div class="shm-actions">
    <button type="button" class="shm-btn" id="shm-btn">Shmalooglar agora</button>
    <span class="shm-status" id="shm-status">A máquina está estável... por enquanto.</span>
  </div>
  <div class="shm-stamps">
    <span class="shm-stamp">SHMALOOGLEVILLE</span>
    <span class="shm-stamp">NO WIZARDS ALLOWED</span>
    <span class="shm-stamp">PUPILAS RABISCADAS</span>
    <span class="shm-stamp">WAWA APPROVED</span>
  </div>
</div>

<script>
(function () {
  var box = document.getElementById("shm-box");
  var btn = document.getElementById("shm-btn");
  var status = document.getElementById("shm-status");
  if (!box || !btn || !status) return;
  var frases = [
    "Shmalooglando em 4K...",
    "A máquina começou a booglar!",
    "O mago só queria recuperar o cabelo.",
    "Pausa rápida pro sanduíche no Wawa.",
    "Nível de gloogling acima do permitido."
  ];
  var hue = 0;
  btn.addEventListener("click", function () {
    hue = (hue + 55) % 360;
    box.style.filter = "hue-rotate(" + hue + "deg)";
    status.textContent = frases[Math.floor(Math.random() * frases.length)];
  });
})();
</script>
