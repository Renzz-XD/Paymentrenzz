<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Irong Payment</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@500;700&display=swap');
    html,body{height:100%;margin:0;padding:0;overflow:hidden;touch-action:none;-webkit-user-select:none;user-select:none}
    *{box-sizing:border-box}

    body{
      font-family:'Orbitron',sans-serif;
      background:radial-gradient(circle at top,#01010a,#000);
      color:#0ff;
      display:flex;align-items:center;justify-content:center;
    }

    .bg::before,.bg::after{content:"";position:absolute;width:200%;height:200%;background:repeating-linear-gradient(90deg,rgba(0,255,255,0.05) 0,rgba(0,255,255,0.05) 2px,transparent 2px,transparent 60px),repeating-linear-gradient(0deg,rgba(0,255,255,0.05) 0,rgba(0,255,255,0.05) 2px,transparent 2px,transparent 60px);animation:moveGrid 15s linear infinite;top:-50%;left:-50%;z-index:0}
    .bg::after{animation-direction:reverse}
    @keyframes moveGrid{from{transform:translate(0,0)}to{transform:translate(60px,60px)}}

    .laser{position:absolute;width:2px;height:100%;background:linear-gradient(to bottom,transparent,#0ff,transparent);top:0;animation:laserMove 5s linear infinite;opacity:.5;z-index:0}
    @keyframes laserMove{0%{left:-10%}100%{left:110%}}

    /* particle */
    .particle{position:absolute;width:3px;height:3px;background:#0ff;border-radius:50%;opacity:.85;pointer-events:none}
    @keyframes floatParticle{from{transform:translateY(0) scale(1);opacity:1}to{transform:translateY(-200px) scale(.5);opacity:0}}

    .card{position:relative;z-index:1;width:360px;padding:24px;border-radius:18px;backdrop-filter:blur(12px);background:rgba(0,18,28,0.72);border:1px solid rgba(0,255,255,0.15);box-shadow:0 0 26px rgba(0,255,255,0.06);text-align:center}
    .avatar{width:84px;height:84px;border-radius:50%;margin:0 auto 10px;border:3px solid rgba(0,255,255,0.9);display:block}
    h1{margin:6px 0 4px;font-size:22px;color:#bff}

    /* typing hologram */
    #subtitle{font-size:14px;color:rgba(160,255,255,0.95);min-height:22px}
    .holo{color:#bff;text-shadow:0 0 6px rgba(0,255,255,0.9),0 0 18px rgba(0,255,255,0.35);}
    .cursor{display:inline-block;vertical-align:middle;margin-left:2px;color:#0ff;animation:blink 900ms steps(2) infinite}
    @keyframes blink{50%{opacity:0}}

    .methods{margin-top:14px}
    .methods button{width:100%;margin:10px 0;padding:12px;border-radius:12px;border:1px solid rgba(0,255,255,0.12);background:rgba(0,255,255,0.04);color:#bff;font-weight:700;cursor:pointer;position:relative;overflow:hidden}
    .methods button:hover{box-shadow:0 0 20px rgba(0,255,255,0.12);background:rgba(0,255,255,0.07)}
    .methods button::after{content:"";position:absolute;border-radius:50%;width:20px;height:20px;background:rgba(255,255,255,0.6);transform:scale(0);opacity:0}
    .methods button:active::after{left:var(--x);top:var(--y);transform:scale(10);opacity:0;animation:ripple .6s linear}
    @keyframes ripple{to{transform:scale(20);opacity:0}}

    .confirm{margin-top:18px;text-align:left}
    .confirm input,.confirm select{width:100%;padding:10px;margin:8px 0;border-radius:8px;border:1px solid rgba(0,255,255,0.09);background:rgba(0,255,255,0.02);color:#bff}
    .confirm button{width:100%;padding:12px;border-radius:10px;border:none;background:#bff;color:#001;cursor:pointer;font-weight:800}

    .popup{display:none;position:fixed;top:50%;left:50%;transform:translate(-50%,-50%) scale(.9);background:rgba(0,18,28,0.95);border:1px solid rgba(0,255,255,0.12);padding:18px;border-radius:12px;z-index:12;min-width:260px;text-align:center}
    .popup.qris img{max-width:220px;border-radius:8px;border:2px solid rgba(0,255,255,0.12);box-shadow:0 0 14px rgba(0,255,255,0.12);animation:scan 2s infinite}
    @keyframes scan{0%{box-shadow:0 -6px 15px rgba(0,255,255,0.08)}50%{box-shadow:0 6px 24px rgba(0,255,255,0.16)}100%{box-shadow:0 -6px 15px rgba(0,255,255,0.08)}}

    .toast{display:none;position:fixed;top:14px;left:50%;transform:translateX(-50%);padding:10px 20px;background:rgba(0,255,255,0.04);border:1px solid rgba(0,255,255,0.12);border-radius:10px;color:#bff;z-index:13}

    /* responsive */
    @media (max-width:420px){.card{width:92vw;padding:16px}.popup{min-width:84vw}}
  </style>
</head>
<body>
  <div class="bg"></div>
  <div class="laser"></div>

  <div class="card" role="main">
    <img class="avatar" src="https://files.catbox.moe/sgnjqb.jpg" alt="Makloe1">
    <h1 id="brand">Irong</h1>
    <div id="subtitle" aria-live="polite"></div>

    <div class="methods" aria-hidden="false">
      <button onclick="openPopup('DANA', event)">DANA</button>
      <button onclick="openPopup('GOPAY', event)">GOPAY</button>
      <button onclick="openPopup('QRIS', event)">QRIS</button>
    </div>

    <div class="confirm">
      <h3>Konfirmasi Pembayaran</h3>
      <input id="amount" type="number" inputmode="numeric" placeholder="Nominal Transfer">
      <select id="method"
        <option>DANA</option>
        <option>GOPAY</option>
        <option>QRIS</option>
      </select>
      <button onclick="confirmPay()">Kirim ke tele @Makloe1</button>
    </div>
  </div>

  <div id="popup" class="popup" role="dialog" aria-modal="true"></div>
  <div id="toast" class="toast">Nomor berhasil disalin ✅</div>

  <audio id="soundDANA" src="https://actions.google.com/sounds/v1/alarms/beep_short.ogg"></audio>
  <audio id="soundGOPAY" src="https://actions.google.com/sounds/v1/cartoon/wood_plank_flicks.ogg"></audio>
  <audio id="soundQRIS" src="https://actions.google.com/sounds/v1/cartoon/clang_and_wobble.ogg"></audio>
  <audio id="soundDownload" src="https://actions.google.com/sounds/v1/cartoon/wood_plank_boing.ogg"></audio>

  <script>
    // Configuration (edit if perlu)
    const CONFIG = {
      brand: 'Makloe',
      telegram: '@Makloe1',
      accounts: { DANA: {number: '085762249249'}, GOPAY: {number: '085762249249'}, QRIS: {file: 'qris minta ke tele @Makloe1'} }
    };
    document.getElementById('brand').innerText = CONFIG.brand;

    // --- prevent scrolling (touch/wheel) ---
    window.addEventListener('touchmove', function(e){ e.preventDefault(); }, {passive:false});
    window.addEventListener('wheel', function(e){ e.preventDefault(); }, {passive:false});

    // --- typing hologram effect ---
    const subtitleText = 'Silakan pilih metode pembayaran';
    const subtitleEl = document.getElementById('subtitle');
    let tIdx = 0;
    function typeHolo(){
      if(tIdx <= subtitleText.length){
        subtitleEl.innerHTML = `<span class="holo">${subtitleText.slice(0,tIdx)}</span><span class="cursor">▌</span>`;
        tIdx++;
        setTimeout(typeHolo, 45);
      } else {
        subtitleEl.innerHTML = `<span class="holo">${subtitleText}</span>`;
      }
    }

    // --- create particle sparks (kept jumlah sama) ---
    function createParticles(n){
      for(let i=0;i<n;i++){
        const p = document.createElement('div');
        p.className = 'particle';
        p.style.left = (Math.random()*100)+'%';
        p.style.top = (60 + Math.random()*40)+'%';
        p.style.animationDuration = (3 + Math.random()*6)+'s';
        p.style.animationDelay = -(Math.random()*6)+'s';
        p.style.opacity = (0.35 + Math.random()*0.8).toString();
        p.style.transform = 'translateY(0)';
        p.style.pointerEvents = 'none';
        document.body.appendChild(p);
        p.style.animationName = 'floatParticle';
      }
    }

    // initialize on DOM ready
    document.addEventListener('DOMContentLoaded', ()=>{
      typeHolo();
      createParticles(30); // jumlah tetap sesuai permintaan
    });

    // --- popup / copy / download ---
    function openPopup(method, e){
      // ripple coords for button
      try{
        const btn = e.target;
        const rect = btn.getBoundingClientRect();
        const x = (e.clientX - rect.left) + 'px';
        const y = (e.clientY - rect.top) + 'px';
        btn.style.setProperty('--x', x);
        btn.style.setProperty('--y', y);
      }catch(err){}

      const popup = document.getElementById('popup');
      popup.className = 'popup';
      if(method === 'QRIS'){
        popup.innerHTML = `<h2>${method}</h2>
          <img src="${CONFIG.accounts.QRIS.file}" alt="QRIS" />
          <div style="margin-top:10px">
            <a href="${CONFIG.accounts.QRIS.file}" download="QRIS-${CONFIG.brand}.png" onclick="playDownloadSound()"><button style='padding:8px 12px;border-radius:8px;border:none;background:#0ff;color:#001;font-weight:700;cursor:pointer'>Download QR</button></a>
          </div>
          <div style="margin-top:8px"><button onclick="closePopup()" style='padding:8px 12px;border-radius:8px;border:1px solid rgba(255,255,255,0.08);background:transparent;color:#bff;cursor:pointer'>Tutup</button></div>`;
        popup.classList.add('qris');
      } else {
        const data = CONFIG.accounts[method];
        popup.innerHTML = `<h2>${method}</h2><p style="font-size:18px;letter-spacing:1px">${data.number}</p>
          <div style="margin-top:10px"><button onclick="copyNumber('${data.number}','${method}')" style='padding:8px 12px;border-radius:8px;border:none;background:#0ff;color:#001;font-weight:700;cursor:pointer'>Salin Nomor</button></div>
          <div style="margin-top:8px"><button onclick="closePopup()" style='padding:8px 12px;border-radius:8px;border:1px solid rgba(255,255,255,0.08);background:transparent;color:#bff;cursor:pointer'>Tutup</button></div>`;
        popup.classList.add(method.toLowerCase());
      }
      popup.style.display = 'block';
    }
    function closePopup(){ document.getElementById('popup').style.display = 'none'; }

    function copyNumber(num, method){
      navigator.clipboard.writeText(num).then(()=>{
        closePopup();
        const toast = document.getElementById('toast');
        toast.style.display = 'block';
        const sound = document.getElementById('sound' + method);
        if(sound) sound.play();
        setTimeout(()=>toast.style.display = 'none',2000);
      }).catch(()=>{ alert('gas sung tf lek') });
    }

    function playDownloadSound(){ const s = document.getElementById('soundDownload'); if(s) s.play(); }

    function confirmPay(){
      const amount = document.getElementById('amount').value;
      const method = document.getElementById('method').value;
      if(!amount || Number(amount) <= 0){ alert('Masukkan nominal valid!'); return; }
      const url = `https://${CONFIG.whatsapp}?text=Konfirmasi%20Pembayaran%0AMetode:%20${method}%0ANominal:%20${amount}`;
      window.open(url,'_blank');
    }

    // expose for inline onclicks
    window.openPopup = openPopup; window.closePopup = closePopup; window.copyNumber = copyNumber; window.playDownloadSound = playDownloadSound; window.confirmPay = confirmPay;
  </script>
</body>
</html>
