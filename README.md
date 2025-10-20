<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Şeyma'nın Doğum Günü</title>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap" rel="stylesheet">
<style>
  * { box-sizing: border-box; margin:0; padding:0; font-family: 'Poppins', sans-serif; }
  body {
    height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    overflow-x: hidden;
    color: #fff;
    position: relative;
    background: linear-gradient(120deg,#ff4b5c,#ff758f,#ff6f61);
    background-size: 600% 600%;
    animation: gradientBG 15s ease infinite;
  }

  @keyframes gradientBG {
    0%{background-position:0% 50%}
    50%{background-position:100% 50%}
    100%{background-position:0% 50%}
  }

  .container {
    width: 90%;
    max-width: 500px;
    text-align: center;
    position: relative;
  }

  h1 {
    font-size: 2rem;
    margin-bottom: 15px;
    text-shadow: 2px 2px 5px rgba(0,0,0,0.3);
  }

  .subtitle {
    font-size: 1.2rem;
    margin-bottom: 30px;
    text-shadow: 1px 1px 3px rgba(0,0,0,0.2);
  }

  .button {
    display: block;
    width: 100%;
    margin: 10px 0;
    padding: 15px 10px;
    font-size: 1rem;
    font-weight: 600;
    border-radius: 12px;
    border: none;
    cursor: pointer;
    transition: all 0.3s ease;
    background: rgba(255,255,255,0.15);
    color: #fff;
  }
  .button:hover { background: rgba(255,255,255,0.35); }

  /* Yanlış uyarı */
  .wrong {
    position: fixed;
    top:0; left:0; right:0; bottom:0;
    display:flex;
    justify-content:center;
    align-items:center;
    background: rgba(255,0,0,0.4);
    font-size: 2rem;
    font-weight: 700;
    z-index: 999;
    animation: fadeOut 2s forwards 2s;
  }

  @keyframes fadeOut {
    0% {opacity:1;}
    100% {opacity:0;}
  }

  /* Metin kutusu */
  .text-box {
    position: fixed;
    top:50%; left:50%;
    transform: translate(-50%,-50%);
    background: rgba(255,255,255,0.95);
    color:#333;
    padding: 20px;
    border-radius: 15px;
    width: 90%;
    max-width: 450px;
    display:none;
    flex-direction: column;
    z-index: 1000;
    text-align:left;
    animation: pop 0.5s ease;
  }
  .text-box.show { display:flex; }
  .text-box .close {
    align-self:flex-end;
    cursor:pointer;
    font-size:1.5rem;
    font-weight:bold;
    color:#ff4b5c;
  }

  @keyframes pop {
    0% { transform: translate(-50%, -60%) scale(0.5); opacity:0; }
    100% { transform: translate(-50%, -50%) scale(1); opacity:1; }
  }

</style>
</head>
<body>

<div class="container">
  <h1>Bugün Kimin Doğum Günü?</h1>
  <p class="subtitle" id="subtitle">Seni Çok Seviyorum Sevgilim🌹🌼</p>

  <!-- Başlangıç seçenekleri -->
  <button class="button" id="btnWrong">Fermanın</button>
  <button class="button" id="btnRight">Fermanın Hayatının Anlamının</button>

  <!-- Metin seçim kutuları -->
  <div class="text-box" id="text1">
    <span class="close" onclick="closeText('text1')">&times;</span>
    <p>Bugün doğum günün, asla unutmadım, unutacağımıda sanmıyorum. Seni ilk gördüğümden beri seviyordum. Silgiyi de konu açmak için sana yavaşça atmıştım, iyiki de atmışım. Sevgili olduk. Seni her gördüğümde elim ayağıma dolaşıyor olabilir ama bil ki seni ben çok seviyorum...</p>
  </div>

  <div class="text-box" id="text2">
    <span class="close" onclick="closeText('text2')">&times;</span>
    <p>Ufak tüyolar vereceğim sadece. Aldığım şey baya yumuşak. Senin sevdiğin şeylerden bir tanesi. Anlaman çok kolay olacak. O yüzden başka tüyo veremem😍</p>
  </div>

  <div class="text-box" id="text3">
    <span class="close" onclick="closeText('text3')">&times;</span>
    <p>Bazen biri gelir, hiçbir şey söylemeden bile her şeyi değiştirir ya… sen tam olarak öylesin. Sadece 12 gün oldu ama sanki seni yıllardır tanıyormuşum gibi hissediyorum. Hayatıma öyle bir huzur, öyle bir mutluluk getirdin ki, anlatmak bazen kelimelere sığmıyor...</p>
  </div>

</div>

<!-- Yanlış uyarısı -->
<div class="wrong" id="wrongMsg" style="display:none;">YANLIŞ 😝</div>

<script>
  const btnWrong = document.getElementById('btnWrong');
  const btnRight = document.getElementById('btnRight');
  const wrongMsg = document.getElementById('wrongMsg');
  const subtitle = document.getElementById('subtitle');

  let wrongClicked = 0;

  btnWrong.addEventListener('click', ()=>{
    wrongClicked++;
    wrongMsg.style.background='rgba(255,0,0,0.3)';
    if(wrongClicked===1){
      wrongMsg.style.display='flex';
      setTimeout(()=>{ wrongMsg.style.display='none'; }, 2000);
    } else if(wrongClicked===2){
      wrongMsg.innerText = "Yanlış Seçme ama :(";
      btnWrong.style.display='none';
      wrongMsg.style.display='flex';
      setTimeout(()=>{ wrongMsg.style.display='none'; }, 2000);
    }
  });

  btnRight.addEventListener('click', ()=>{
    // İlk iki buton kaybolsun
    btnWrong.style.display='none';
    btnRight.style.display='none';

    // Alt yazı değişsin
    subtitle.innerText = "Aşağıda senin için 3 tane metin hazırladım, hepsini okursan çok sevinirim💖";

    // Yeni seçenek butonları
    const container = document.querySelector('.container');

    const btn1 = document.createElement('button');
    btn1.className='button';
    btn1.innerText='Ferman Special Yazı';
    btn1.onclick = ()=>{ openText('text1') };
    container.appendChild(btn1);

    const btn2 = document.createElement('button');
    btn2.className='button';
    btn2.innerText='Yarınki Hediyen Hakkında Bilgi';
    btn2.onclick = ()=>{ openText('text2') };
    container.appendChild(btn2);

    const btn3 = document.createElement('button');
    btn3.className='button';
    btn3.innerText='İyi ki Hayatıma Girdin';
    btn3.onclick = ()=>{ openText('text3') };
    container.appendChild(btn3);
  });

  function openText(id){
    // Önce tüm metinleri kapat
    document.getElementById('text1').classList.remove('show');
    document.getElementById('text2').classList.remove('show');
    document.getElementById('text3').classList.remove('show');
    // Sonra seçilen açılır
    document.getElementById(id).classList.add('show');
  }
  function closeText(id){
    document.getElementById(id).classList.remove('show');
  }

</script>

</body>
</html>
