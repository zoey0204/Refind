<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ReFind — Smart Lost & Found</title>
<style>
:root{
  --deep:#003f43; --deep2:#07575a; --mint:#56e0bd; --mint2:#baf5e4;
  --bg:#effaf7; --ink:#142b3b; --muted:#647783; --white:#fff;
  --line:#e2efec; --shadow:0 5px 18px rgba(22,75,74,.10);
}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);font-family:Inter,ui-sans-serif,system-ui,-apple-system,"Segoe UI",Arial,sans-serif;color:var(--ink)}
button,input{font:inherit}
.app{display:grid;grid-template-columns:245px minmax(0,1fr);gap:24px;max-width:1600px;margin:auto;padding:0 16px 18px;min-height:100vh}
.sidebar{background:linear-gradient(160deg,#003d42,#004b4e 72%,#063c42);color:white;border-radius:0 0 38px 38px;padding:28px 16px 22px;display:flex;flex-direction:column;min-height:100vh;position:sticky;top:0;height:100vh;overflow:hidden}
.brand{text-align:center;padding:8px 5px 28px}
.brand-icon{width:76px;height:76px;border:5px solid #43d7b3;border-radius:50%;display:grid;place-items:center;margin:0 auto 12px;font-size:38px;box-shadow:0 0 0 8px #ffffff12}
.brand h1{font-size:38px;letter-spacing:-2px;margin:0;font-weight:850}.brand h1 span{color:#55e3bd}
.brand p{font-size:15px;line-height:1.45;margin:10px 0 0;color:#e2f6f1}
.nav{display:grid;gap:7px}
.nav button{border:0;background:transparent;color:#e6f4f2;text-align:left;padding:13px 14px;border-radius:15px;font-size:16px;cursor:pointer;transition:.2s}
.nav button:hover,.nav button.active{background:var(--mint);color:#003b3e}
.nav .ico{display:inline-block;width:28px;font-size:19px}
.side-bottom{margin-top:auto;padding:22px 8px 0;color:#b8e8dc;font-style:italic;font-size:15px;text-align:center}
.main{min-width:0;padding:18px 0 10px}
.topbar{display:flex;align-items:center;gap:20px;margin:0 0 18px}
.searchbox{height:54px;max-width:620px;flex:1;background:white;border-radius:30px;box-shadow:var(--shadow);display:flex;align-items:center;padding:0 22px;gap:13px}
.searchbox span{font-size:24px}.searchbox input{border:0;outline:0;width:100%;font-size:15px;color:var(--ink)}
.profile{margin-left:auto;display:flex;align-items:center;gap:15px;font-weight:650}
.bell{font-size:23px;position:relative}.dot{position:absolute;width:9px;height:9px;background:#ef5252;border-radius:50%;right:-2px;top:0}
.avatar{width:43px;height:43px;border-radius:50%;background:#e8d7f5;display:grid;place-items:center;font-size:24px}
.hero{background:linear-gradient(105deg,#a9f1df,#c8f8eb 56%,#65d7bb);border-radius:28px;min-height:235px;padding:28px 36px;display:flex;align-items:center;justify-content:space-between;overflow:hidden;position:relative;box-shadow:var(--shadow)}
.hero:after{content:"";position:absolute;width:370px;height:210px;border-radius:50%;background:#ffffff30;right:17%;bottom:-130px}
.hero-copy{position:relative;z-index:1;max-width:520px}
.hero h2{font-size:clamp(40px,5vw,65px);letter-spacing:-3px;line-height:1;margin:0 0 12px;color:#061b25}
.hero h3{font-size:24px;line-height:1.2;margin:0 0 18px;max-width:480px}
.tagline{display:inline-block;border:1px solid #69cdb0;background:#eafff7;border-radius:30px;padding:9px 15px;font-weight:650;font-size:14px}
.hero-art{position:relative;z-index:1;display:flex;align-items:center;gap:28px;padding-right:8%}
.magnify{width:170px;height:170px;border:12px solid #174a5d;border-radius:50%;background:linear-gradient(145deg,#e9fffa,#8ddbcf);display:grid;place-items:center;font-size:72px;box-shadow:inset 0 0 0 7px #fff9,0 8px 15px #164d5540;transform:rotate(-8deg)}
.bag{font-size:115px;filter:drop-shadow(0 12px 5px #15564b30)}
.stats{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:14px;margin:16px 0}
.stat{background:white;border:1px solid var(--line);border-radius:23px;box-shadow:var(--shadow);padding:16px;display:flex;align-items:center;gap:14px;min-width:0}
.stat-icon{width:72px;height:72px;border-radius:50%;display:grid;place-items:center;font-size:31px;flex:none}
.stat:nth-child(1) .stat-icon{background:#c7f7eb;color:#008d79}.stat:nth-child(2) .stat-icon{background:#ffead6;color:#d87924}.stat:nth-child(3) .stat-icon{background:#eee0ff;color:#7046a4}.stat:nth-child(4) .stat-icon{background:#e1f4c9;color:#428a43}
.stat strong{display:block;font-size:29px;line-height:1.1;white-space:nowrap}.stat small{font-size:14px;color:var(--muted)}
.content-grid{display:grid;grid-template-columns:1.45fr 1fr 1.28fr;gap:14px;align-items:stretch}
.panel{background:white;border:1px solid var(--line);border-radius:25px;box-shadow:var(--shadow);padding:18px;min-width:0}
.panel-title{display:flex;align-items:center;justify-content:space-between;gap:8px;margin:0 0 15px;font-size:19px}
.panel-title a{font-size:13px;color:#38566a;text-decoration:none}
.report{display:grid;grid-template-columns:82px minmax(0,1fr) auto;gap:12px;align-items:center;padding:10px 0;border-top:1px solid var(--line)}
.item-pic{width:82px;height:78px;border-radius:14px;display:grid;place-items:center;font-size:40px;background:linear-gradient(135deg,#eee7dd,#d6e9e4)}
.report h4{margin:0 0 5px;font-size:15px}.report p{margin:3px 0;color:#536674;font-size:12px}
.status{font-size:12px;font-weight:700;padding:9px 11px;border-radius:24px;white-space:nowrap;background:#e5f3ff;color:#1475c7}
.status.claimed{background:#e0f8e9;color:#20965b}.status.matched{background:#f0e7ff;color:#7850a7}
.ai-panel{text-align:center;display:flex;flex-direction:column;align-items:center}
.ai-panel .panel-title{width:100%;text-align:left}
.ai-circle{width:150px;height:150px;border:9px solid #d5f8ee;border-radius:50%;display:grid;place-items:center;font-size:70px;margin:4px auto 8px;box-shadow:inset 0 0 0 5px #f4fffc}
.ai-panel h3{font-size:18px;margin:4px 0}.ai-panel p{font-size:14px;color:var(--muted);line-height:1.45;margin:4px 0 15px}
.primary{border:0;border-radius:28px;background:var(--deep);color:white;padding:13px 24px;font-weight:700;cursor:pointer;width:100%;margin-top:auto}
.primary:hover{background:#08716d}
.right-stack{display:grid;gap:14px;grid-template-rows:1fr 1fr}
.sdg-row{display:flex;gap:12px;align-items:center}
.sdg{width:94px;height:84px;border-radius:14px;background:#ed9b22;color:white;display:flex;flex-direction:column;justify-content:center;align-items:center;text-align:center;font-weight:800;font-size:11px;padding:5px}
.sdg b{font-size:25px}.sdg.two{background:#c88a22}
.sdg-copy{font-size:13px;line-height:1.45}
.feature-list{list-style:none;padding:0;margin:10px 0 0;display:grid;gap:8px;font-size:13px}
.feature-list li:before{content:"✓";display:inline-grid;place-items:center;background:#85c849;color:white;font-weight:900;width:18px;height:18px;border-radius:50%;margin-right:8px}
.toast{position:fixed;right:20px;bottom:20px;background:#003f43;color:white;padding:13px 18px;border-radius:12px;box-shadow:var(--shadow);display:none;z-index:10}
@media(max-width:1100px){.app{grid-template-columns:205px minmax(0,1fr);gap:16px}.content-grid{grid-template-columns:1fr 1fr}.right-stack{grid-column:1/-1;grid-template-columns:1fr 1fr;grid-template-rows:auto}.stats{grid-template-columns:repeat(2,1fr)}.hero-art{padding-right:0}.magnify{width:130px;height:130px;font-size:58px}.bag{font-size:85px}}
@media(max-width:720px){.app{display:block;padding:0 12px}.sidebar{position:relative;height:auto;min-height:0;border-radius:0 0 24px 24px;padding:12px}.brand{padding:5px 0 12px}.brand-icon{width:48px;height:48px;font-size:24px;margin-bottom:5px}.brand h1{font-size:28px}.brand p,.side-bottom{display:none}.nav{display:flex;overflow-x:auto;gap:5px}.nav button{white-space:nowrap;padding:9px 11px;font-size:13px}.nav .ico{width:20px}.main{padding-top:14px}.topbar{gap:10px}.searchbox{height:46px;padding:0 14px}.profile{gap:8px;font-size:13px}.avatar{width:36px;height:36px}.hero{min-height:190px;padding:22px}.hero h2{font-size:43px}.hero h3{font-size:17px}.hero-art{gap:5px}.magnify{width:85px;height:85px;border-width:7px;font-size:38px}.bag{font-size:55px}.stats{gap:9px}.stat{padding:11px;gap:9px}.stat-icon{width:48px;height:48px;font-size:23px}.stat strong{font-size:22px}.stat small{font-size:11px}.content-grid{grid-template-columns:1fr}.right-stack{grid-column:auto;grid-template-columns:1fr;grid-template-rows:auto}.panel{padding:15px}.report{grid-template-columns:64px minmax(0,1fr) auto;gap:8px}.item-pic{width:64px;height:64px}.status{font-size:10px;padding:7px}.sdg{width:82px}.ai-circle{width:125px;height:125px}}
</style>
</head>
<body>
<div class="app">
  <aside class="sidebar">
    <div class="brand">
      <div class="brand-icon">📦</div>
      <h1>Re<span>Find</span></h1>
      <p>Lost something?<br>Let technology help<br>you find it.</p>
    </div>
    <nav class="nav" aria-label="Main navigation">
      <button class="active" data-section="Home"><span class="ico">⌂</span>Home</button>
      <button data-section="Report Item"><span class="ico">▣</span>Report Item</button>
      <button data-section="Search"><span class="ico">⌕</span>Search</button>
      <button data-section="My Posts"><span class="ico">▤</span>My Posts</button>
      <button data-section="Notifications"><span class="ico">♧</span>Notifications</button>
      <button data-section="Messages"><span class="ico">✉</span>Messages</button>
      <button data-section="Profile"><span class="ico">♙</span>Profile</button>
      <button data-section="Settings"><span class="ico">⚙</span>Settings</button>
    </nav>
    <div class="side-bottom">Find · Reconnect · Care<br>♡</div>
  </aside>

  <main class="main">
    <header class="topbar">
      <label class="searchbox"><span>⌕</span><input id="search" type="search" placeholder="Search for lost or found items..." aria-label="Search items"></label>
      <div class="profile"><span class="bell">♧<i class="dot"></i></span><span style="color:#c8d8d4">|</span><div class="avatar">👩🏻</div><span>Zoey⌄</span></div>
    </header>

    <section class="hero">
      <div class="hero-copy">
        <h2>ReFind</h2>
        <h3>A Smart Lost &amp; Found Platform<br>powered by AI</h3>
        <span class="tagline">Solving real problems, together ♡</span>
      </div>
      <div class="hero-art" aria-hidden="true"><div class="magnify">📦</div><div class="bag">🎒</div></div>
    </section>

    <section class="stats" aria-label="Platform overview">
      <article class="stat"><div class="stat-icon">▣</div><div><strong>248</strong><small>Total Reports　<span style="color:#20a878">↑ 12%</span></small></div></article>
      <article class="stat"><div class="stat-icon">⌕</div><div><strong>132</strong><small>Found Items　<span style="color:#20a878">↑ 8%</span></small></div></article>
      <article class="stat"><div class="stat-icon">♟</div><div><strong>5.2K</strong><small>Active Users　<span style="color:#20a878">↑ 20%</span></small></div></article>
      <article class="stat"><div class="stat-icon">🌱</div><div><strong>2.1T</strong><small>Items Saved<br>from Replacement</small></div></article>
    </section>

    <section class="content-grid">
      <article class="panel">
        <h3 class="panel-title">📣 Recent Reports <a href="#" data-action="view">View All →</a></h3>
        <div id="reports">
          <div class="report" data-name="lost earbuds college library">
            <div class="item-pic">🎧</div><div><h4>Lost – Earbuds</h4><p>⌖ College Library</p><p>▦ Nov 28, 2026</p></div><span class="status">◌ Searching...</span>
          </div>
          <div class="report" data-name="found wallet main block">
            <div class="item-pic">👛</div><div><h4>Found – Wallet</h4><p>⌖ Main Block</p><p>▦ Nov 27, 2026</p></div><span class="status claimed">✓ Claimed</span>
          </div>
          <div class="report" data-name="lost water bottle hostel block b">
            <div class="item-pic">🧴</div><div><h4>Lost – Water Bottle</h4><p>⌖ Hostel Block B</p><p>▦ Nov 26, 2026</p></div><span class="status matched">♧ Matched</span>
          </div>
        </div>
      </article>

      <article class="panel ai-panel">
        <h3 class="panel-title">▥ AI Matching <span class="status claimed">98%</span></h3>
        <div class="ai-circle">🔎</div>
        <h3>Find Your Item Faster!</h3>
        <p>Upload an image and let AI<br>find possible matches.</p>
        <button class="primary" id="searchNow">Search Now →</button>
      </article>

      <div class="right-stack">
        <article class="panel">
          <h3 class="panel-title">🌱 Our Impact (SDG Goals)</h3>
          <div class="sdg-row">
            <div class="sdg"><b>11</b>SUSTAINABLE CITIES<br>&amp; COMMUNITIES</div>
            <div class="sdg two"><b>12</b>RESPONSIBLE<br>CONSUMPTION</div>
            <div class="sdg-copy">Supporting Sustainable Cities and Responsible Consumption.</div>
          </div>
        </article>
        <article class="panel">
          <h3 class="panel-title">★ Key Features</h3>
          <ul class="feature-list">
            <li>AI-Powered Image Matching</li><li>Secure &amp; Private</li><li>Real-Time Notifications</li><li>User-Friendly Interface</li>
          </ul>
        </article>
      </div>
    </section>
  </main>
</div>
<div class="toast" id="toast" role="status"></div>
<script>
const toast = document.getElementById('toast');
function notify(message){
  toast.textContent = message;
  toast.style.display = 'block';
  clearTimeout(window.toastTimer);
  window.toastTimer = setTimeout(()=>toast.style.display='none',2600);
}
document.querySelectorAll('.nav button').forEach(button=>{
  button.addEventListener('click',()=>{
    document.querySelectorAll('.nav button').forEach(b=>b.classList.remove('active'));
    button.classList.add('active');
    notify(button.dataset.section + ' section selected');
  });
});
document.getElementById('search').addEventListener('input',e=>{
  const query=e.target.value.trim().toLowerCase();
  let shown=0;
  document.querySelectorAll('.report').forEach(row=>{
    const match=row.dataset.name.includes(query);
    row.style.display=match?'grid':'none';
    if(match) shown++;
  });
  if(query && shown===0) notify('No matching reports found');
});
document.getElementById('searchNow').addEventListener('click',()=>notify('AI matching demo: upload and matching can be connected in the next development phase.'));
document.querySelectorAll('[data-action="view"]').forEach(a=>a.addEventListener('click',e=>{e.preventDefault();notify('Showing the latest sample reports');}));
</script>
</body>
</html>
