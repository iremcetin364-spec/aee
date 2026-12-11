# aee
<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>EKİNOVA · AGRO-MATRIX AR</title>
<style>
/* ============================================================
   EKİNOVA — Premium AgriTech SaaS Tasarım Sistemi
   Referans: Stripe Dashboard + Linear + Vercel
   ============================================================ */
:root{
  /* Renkler */
  --bg:#fafbf9;
  --surface:#ffffff;
  --surface-2:#f5f7f3;
  --border:#e8ece6;
  --border-strong:#d4dbd0;
  --text:#0f1a14;
  --text-muted:#5f6f64;
  --text-subtle:#8a978f;
  --brand:#1a6b42;
  --brand-hover:#145535;
  --brand-soft:#e8f2ec;
  --accent:#c47a00;
  --success:#2d8a5c;
  --warning:#b87600;
  --danger:#b83a3a;

  /* Gölgeler */
  --shadow-sm:0 1px 2px rgba(15,26,20,.04);
  --shadow-md:0 4px 12px rgba(15,26,20,.06);
  --shadow-lg:0 12px 32px rgba(15,26,20,.08);

  /* Geçiş */
  --t:.18s ease;
}

*{box-sizing:border-box;margin:0;padding:0}
html,body{height:100%}
body{
  font-family:'Inter',system-ui,-apple-system,'Segoe UI',sans-serif;
  background:var(--bg);
  color:var(--text);
  font-size:15px;
  line-height:1.6;
  -webkit-font-smoothing:antialiased;
  text-rendering:optimizeLegibility;
}
button{font-family:inherit;cursor:pointer}
input{font-family:inherit}
.hidden{display:none!important}

/* ---------- HEADER ---------- */
header{
  height:64px;
  background:var(--surface);
  border-bottom:1px solid var(--border);
  display:flex;
  align-items:center;
  justify-content:space-between;
  padding:0 24px;
  position:sticky;
  top:0;
  z-index:50;
}
.brand-lockup{display:flex;align-items:center;gap:10px}
.brand-mark{
  width:32px;height:32px;border-radius:8px;
  background:linear-gradient(135deg,var(--brand),#2d8a5c);
  display:flex;align-items:center;justify-content:center;
  color:#fff;font-weight:700;font-size:15px;
  box-shadow:var(--shadow-sm);
}
.brand-name{font-size:15px;font-weight:600;letter-spacing:-.01em;line-height:1.1}
.brand-sub{font-size:11px;color:var(--text-subtle);font-weight:500;letter-spacing:.04em;text-transform:uppercase}

.header-actions{display:flex;align-items:center;gap:12px}

/* Segmented dil switch */
.lang-switch{
  display:inline-flex;
  background:var(--surface-2);
  border:1px solid var(--border);
  border-radius:8px;
  padding:3px;
  gap:2px;
}
.lang-switch button{
  border:none;background:transparent;
  color:var(--text-muted);
  padding:5px 12px;border-radius:6px;
  font-size:12px;font-weight:600;
  transition:var(--t);
}
.lang-switch button.active{
  background:var(--surface);
  color:var(--text);
  box-shadow:var(--shadow-sm);
}

.icon-btn{
  height:36px;min-width:36px;padding:0 12px;
  border:1px solid var(--border);background:var(--surface);
  border-radius:8px;color:var(--text-muted);
  font-size:13px;font-weight:500;
  display:inline-flex;align-items:center;gap:6px;
  transition:var(--t);
}
.icon-btn:hover{background:var(--surface-2);border-color:var(--border-strong);color:var(--text)}

/* ---------- MAIN ---------- */
main{
  max-width:1120px;
  margin:0 auto;
  padding:32px 24px 64px;
}

/* ---------- LOGIN ---------- */
#loginView{
  min-height:calc(100vh - 64px);
  display:flex;align-items:center;justify-content:center;
  padding:32px 24px;
  background:
    radial-gradient(circle at 20% 20%, rgba(26,107,66,.06), transparent 40%),
    radial-gradient(circle at 80% 80%, rgba(45,138,92,.05), transparent 45%);
  margin:-32px -24px;
}
.login-card{
  width:100%;max-width:400px;
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:16px;
  padding:36px 32px;
  box-shadow:var(--shadow-lg);
}
.login-logo{
  width:48px;height:48px;border-radius:12px;
  background:linear-gradient(135deg,var(--brand),#2d8a5c);
  display:flex;align-items:center;justify-content:center;
  color:#fff;font-weight:700;font-size:20px;
  margin:0 auto 16px;box-shadow:var(--shadow-md);
}
.login-title{text-align:center;font-size:22px;font-weight:600;letter-spacing:-.01em}
.login-sub{text-align:center;color:var(--text-muted);font-size:13px;margin-top:4px;margin-bottom:24px}
.field{margin-bottom:14px}
.field label{display:block;font-size:13px;font-weight:500;color:var(--text-muted);margin-bottom:6px}
.field input{
  width:100%;height:44px;
  padding:0 14px;
  border:1px solid var(--border);
  border-radius:8px;
  font-size:14px;
  background:var(--surface);
  color:var(--text);
  transition:var(--t);
}
.field input:focus{
  outline:none;
  border-color:var(--brand);
  box-shadow:0 0 0 3px var(--brand-soft);
}
.btn{
  height:44px;padding:0 18px;
  border-radius:8px;border:1px solid transparent;
  font-size:14px;font-weight:500;
  display:inline-flex;align-items:center;justify-content:center;gap:6px;
  transition:var(--t);
}
.btn-primary{background:var(--brand);color:#fff}
.btn-primary:hover{background:var(--brand-hover);transform:translateY(-1px);box-shadow:var(--shadow-md)}
.btn-primary:active{transform:translateY(0)}
.btn-secondary{background:var(--surface);color:var(--text);border-color:var(--border)}
.btn-secondary:hover{background:var(--surface-2);border-color:var(--border-strong)}
.btn-ghost{background:transparent;color:var(--text-muted)}
.btn-ghost:hover{background:var(--surface-2);color:var(--text)}
.btn-w-full{width:100%}
.login-actions{display:flex;flex-direction:column;gap:8px;margin-top:16px}
.login-hint{
  text-align:center;font-size:12px;color:var(--text-subtle);
  margin-top:16px;padding-top:16px;border-top:1px solid var(--border);
}
.login-hint b{color:var(--text-muted);font-weight:600}
.login-error{
  color:var(--danger);font-size:13px;
  background:rgba(184,58,58,.06);
  border:1px solid rgba(184,58,58,.2);
  border-radius:8px;padding:8px 12px;margin-top:12px;
}

/* ---------- APP ---------- */
.welcome-card{
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:12px;
  padding:24px;
  display:flex;justify-content:space-between;align-items:flex-start;gap:16px;
  flex-wrap:wrap;
  margin-bottom:24px;
}
.welcome-card h2{font-size:20px;font-weight:600;letter-spacing:-.01em}
.welcome-card p{font-size:13px;color:var(--text-muted);margin-top:4px}
.badge{
  display:inline-flex;align-items:center;gap:6px;
  font-size:11px;font-weight:600;
  padding:5px 10px;border-radius:999px;
  background:var(--brand-soft);color:var(--brand);
  text-transform:uppercase;letter-spacing:.05em;
}
.badge-dot{width:6px;height:6px;border-radius:999px;background:var(--success)}

/* ---------- TABS (underline stili) ---------- */
.tabs{
  display:flex;gap:32px;
  border-bottom:1px solid var(--border);
  margin-bottom:24px;
  overflow-x:auto;
}
.tab-btn{
  background:none;border:none;
  padding:12px 0;
  font-size:14px;font-weight:500;
  color:var(--text-muted);
  border-bottom:2px solid transparent;
  margin-bottom:-1px;
  white-space:nowrap;
  transition:var(--t);
}
.tab-btn:hover{color:var(--text)}
.tab-btn.active{color:var(--text);border-bottom-color:var(--brand)}
.tab-pane{display:none;animation:fadeIn .2s ease}
.tab-pane.active{display:block}
@keyframes fadeIn{from{opacity:0;transform:translateY(4px)}to{opacity:1;transform:translateY(0)}}

/* ---------- LAYOUT GRID ---------- */
.grid-2{display:grid;grid-template-columns:1fr 1fr;gap:20px}
@media(max-width:820px){.grid-2{grid-template-columns:1fr}}

.panel{
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:12px;
  padding:24px;
}
.panel-title{
  font-size:16px;font-weight:600;letter-spacing:-.01em;
  margin-bottom:16px;display:flex;align-items:center;justify-content:space-between;
}

/* ---------- SENARYO KARTLARI ---------- */
.scenario-list{display:flex;flex-direction:column;gap:8px;margin-bottom:24px}
.scenario-item{
  display:flex;gap:14px;align-items:center;
  padding:14px 16px;
  border:1px solid var(--border);
  border-radius:10px;
  background:var(--surface);
  cursor:pointer;
  transition:var(--t);
  position:relative;
  overflow:hidden;
}
.scenario-item::before{
  content:"";position:absolute;left:0;top:0;bottom:0;width:3px;
  background:var(--brand);
  transform:scaleY(0);transform-origin:center;transition:var(--t);
}
.scenario-item:hover{background:var(--surface-2);border-color:var(--border-strong)}
.scenario-item.active{
  background:var(--brand-soft);
  border-color:var(--brand);
}
.scenario-item.active::before{transform:scaleY(1)}
.scenario-ico{
  width:40px;height:40px;border-radius:50%;
  background:var(--brand-soft);
  display:flex;align-items:center;justify-content:center;
  font-size:19px;flex-shrink:0;
  transition:var(--t);
}
.scenario-item.active .scenario-ico{background:#fff}
.scenario-meta{flex:1;min-width:0}
.scenario-meta h4{font-size:14px;font-weight:600;margin-bottom:2px}
.scenario-meta p{font-size:12px;color:var(--text-muted);line-height:1.4}

/* ---------- SLIDER ---------- */
.slider-row{margin-bottom:20px}
.slider-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:10px}
.slider-label{font-size:13px;font-weight:500;color:var(--text-muted)}
.slider-value{
  font-size:14px;font-weight:600;color:var(--text);
  font-variant-numeric:tabular-nums;
  padding:2px 8px;border-radius:6px;background:var(--surface-2);
  transition:var(--t);
}
.slider-hint{font-size:11px;color:var(--text-subtle);margin-top:6px}
input[type=range]{
  -webkit-appearance:none;appearance:none;
  width:100%;height:6px;border-radius:999px;
  background:var(--border);outline:none;
  transition:var(--t);
}
input[type=range]::-webkit-slider-thumb{
  -webkit-appearance:none;appearance:none;
  width:20px;height:20px;border-radius:50%;
  background:#fff;border:2px solid var(--brand);
  box-shadow:var(--shadow-sm);
  cursor:pointer;transition:var(--t);
}
input[type=range]::-webkit-slider-thumb:hover{transform:scale(1.1);box-shadow:var(--shadow-md)}
input[type=range]::-moz-range-thumb{
  width:20px;height:20px;border-radius:50%;
  background:#fff;border:2px solid var(--brand);
  box-shadow:var(--shadow-sm);cursor:pointer;
}
input[type=range]::-moz-range-track{
  height:6px;border-radius:999px;background:var(--border);
}

/* ---------- SONUÇ KUTUSU ---------- */
.result-box{
  background:var(--surface-2);
  border:1px solid var(--border);
  border-radius:12px;
  padding:20px;
  margin-top:8px;
}
.result-caption{
  font-size:11px;font-weight:600;
  color:var(--text-subtle);
  text-transform:uppercase;letter-spacing:.06em;
  margin-bottom:14px;
}
.result-grid{
  display:grid;grid-template-columns:1fr 1fr;gap:16px;
}
.metric-item{}
.metric-label{font-size:12px;color:var(--text-muted);margin-bottom:4px}
.metric-value{
  font-size:24px;font-weight:600;
  font-variant-numeric:tabular-nums;
  color:var(--text);
  letter-spacing:-.02em;
  display:flex;align-items:baseline;gap:6px;
}
.metric-delta{
  font-size:12px;font-weight:600;
  font-variant-numeric:tabular-nums;
}
.metric-delta.up{color:var(--success)}
.metric-delta.down{color:var(--danger)}
.metric-delta.flat{color:var(--text-subtle)}
.result-note{
  font-size:11px;color:var(--text-subtle);
  margin-top:16px;padding-top:12px;
  border-top:1px dashed var(--border);
  font-style:italic;
}

/* ---------- AR GÖRSELİ ---------- */
.ar-view{
  position:relative;
  aspect-ratio:16/9;
  border-radius:12px;
  overflow:hidden;
  border:1px solid var(--border);
  background:
    linear-gradient(180deg,#b8dbe8 0%,#d8ead8 45%,#a3c98a 75%,#7fa862 100%);
  margin-top:16px;
}
/* AR tarama çizgileri */
.ar-view::after{
  content:"";position:absolute;inset:0;
  background:repeating-linear-gradient(
    0deg,
    rgba(255,255,255,.12) 0px,
    rgba(255,255,255,.12) 1px,
    transparent 1px,
    transparent 26px
  );
  pointer-events:none;
  mix-blend-mode:overlay;
}
.ar-badge{
  position:absolute;top:12px;right:12px;
  background:rgba(0,0,0,.6);
  color:#fff;font-size:10px;font-weight:600;
  padding:4px 8px;border-radius:6px;
  text-transform:uppercase;letter-spacing:.06em;
  z-index:3;
}
.ar-chips{
  position:absolute;top:12px;left:12px;
  display:flex;gap:6px;flex-wrap:wrap;
  z-index:3;
}
.ar-chip{
  background:rgba(255,255,255,.92);
  backdrop-filter:blur(8px);
  -webkit-backdrop-filter:blur(8px);
  border-radius:999px;
  padding:5px 11px;
  font-size:11px;font-weight:600;
  color:var(--text);
  box-shadow:var(--shadow-sm);
}
.ar-plant{
  position:absolute;
  font-size:28px;
  filter:drop-shadow(0 3px 4px rgba(0,0,0,.25));
  z-index:2;
  transition:var(--t);
  animation:sway 3s ease-in-out infinite;
}
@keyframes sway{
  0%,100%{transform:rotate(-2deg)}
  50%{transform:rotate(2deg)}
}
.ar-plant-label{
  position:absolute;
  bottom:12px;left:12px;right:12px;
  font-size:11px;
  color:#fff;
  text-shadow:0 1px 3px rgba(0,0,0,.5);
  font-weight:500;
  z-index:3;
}

/* ---------- CHATBOT ---------- */
.chat-window{
  height:420px;
  overflow-y:auto;
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:12px;
  padding:16px;
  display:flex;flex-direction:column;gap:10px;
  scroll-behavior:smooth;
}
.chat-window::-webkit-scrollbar{width:6px}
.chat-window::-webkit-scrollbar-thumb{background:var(--border-strong);border-radius:3px}
.msg{
  max-width:80%;
  padding:10px 14px;
  font-size:14px;
  line-height:1.5;
  white-space:pre-line;
  animation:fadeIn .2s ease;
}
.msg.bot{
  background:var(--surface-2);
  color:var(--text);
  align-self:flex-start;
  border-radius:12px 12px 12px 4px;
}
.msg.user{
  background:var(--brand);
  color:#fff;
  align-self:flex-end;
  border-radius:12px 12px 4px 12px;
}
.chat-input-row{display:flex;gap:8px;margin-top:12px}
.chat-input-row input{
  flex:1;height:44px;padding:0 14px;
  border:1px solid var(--border);border-radius:8px;
  font-size:14px;background:var(--surface);color:var(--text);
  transition:var(--t);
}
.chat-input-row input:focus{outline:none;border-color:var(--brand);box-shadow:0 0 0 3px var(--brand-soft)}
.quick-replies{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}
.quick-reply{
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:999px;
  padding:7px 14px;
  font-size:12px;font-weight:500;
  color:var(--text-muted);
  transition:var(--t);
}
.quick-reply:hover{
  background:var(--brand-soft);
  border-color:var(--brand);
  color:var(--brand);
}

/* ---------- ACCORDION ---------- */
.acc-item{
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:10px;
  margin-bottom:8px;
  overflow:hidden;
  transition:var(--t);
}
.acc-item:hover{border-color:var(--border-strong)}
.acc-head{
  width:100%;
  display:flex;align-items:center;justify-content:space-between;
  padding:16px 20px;
  background:transparent;border:none;
  font-size:15px;font-weight:500;
  color:var(--text);
  text-align:left;
  transition:var(--t);
}
.acc-head:hover{background:var(--surface-2)}
.acc-head-left{display:flex;align-items:center;gap:12px}
.acc-chevron{
  transition:transform .2s ease;
  color:var(--text-subtle);
  font-size:12px;
}
.acc-item.open .acc-chevron{transform:rotate(180deg)}
.acc-item.open .acc-head{background:var(--surface-2)}
.acc-body{
  max-height:0;
  overflow:hidden;
  transition:max-height .25s ease;
  border-top:1px solid transparent;
}
.acc-item.open .acc-body{
  max-height:900px;
  border-top-color:var(--border);
}
.acc-body-inner{
  padding:16px 20px;
  font-size:14px;
  color:var(--text-muted);
  line-height:1.7;
}
.acc-body-inner ul{margin:8px 0;padding-left:20px}
.acc-body-inner li{margin-bottom:4px}
.acc-body-inner b{color:var(--text);font-weight:600}
.faq-q{font-weight:600;color:var(--text);margin-top:12px;margin-bottom:2px;font-size:14px}
.faq-a{font-size:13px;color:var(--text-muted);margin:0}

footer{
  text-align:center;
  font-size:11px;
  color:var(--text-subtle);
  padding:32px 16px;
  border-top:1px solid var(--border);
  margin-top:48px;
}

/* Erişilebilirlik: focus-visible */
button:focus-visible,
input:focus-visible,
.scenario-item:focus-visible{
  outline:2px solid var(--brand);
  outline-offset:2px;
}

@media (prefers-reduced-motion:reduce){
  *,*::before,*::after{animation:none!important;transition:none!important}
}

@media(max-width:600px){
  header{padding:0 16px}
  .brand-sub{display:none}
  main{padding:20px 16px 48px}
  .panel{padding:20px}
  .welcome-card{padding:20px}
  .tabs{gap:20px}
  .result-grid{grid-template-columns:1fr 1fr}
  .metric-value{font-size:20px}
}
</style>
</head>
<body>

<!-- ============ HEADER ============ -->
<header>
  <div class="brand-lockup">
    <div class="brand-mark">E</div>
    <div>
      <div class="brand-name">EKİNOVA</div>
      <div class="brand-sub">AGRO-MATRIX AR</div>
    </div>
  </div>
  <div class="header-actions">
    <div class="lang-switch" id="langSwitch">
      <button data-lang="tr" class="active">TR</button>
      <button data-lang="en">EN</button>
    </div>
    <button class="icon-btn hidden" id="logoutBtn">
      <span>↩</span><span data-i18n="logout">Çıkış</span>
    </button>
  </div>
</header>

<main>

  <!-- ============ LOGIN ============ -->
  <section id="loginView">
    <div class="login-card">
      <div class="login-logo">E</div>
      <h1 class="login-title" data-i18n="login_title">EKİNOVA</h1>
      <p class="login-sub" data-i18n="login_sub">Drone tabanlı Dijital İkiz & AR Tarımsal Karar Destek</p>

      <div class="field">
        <label for="userInput" data-i18n="username">Kullanıcı adı</label>
        <input type="text" id="userInput" placeholder="ciftci" autocomplete="username" />
      </div>
      <div class="field">
        <label for="passInput" data-i18n="password">Şifre</label>
        <input type="password" id="passInput" placeholder="••••" autocomplete="current-password" />
      </div>

      <div class="login-actions">
        <button class="btn btn-primary btn-w-full" id="loginBtn" data-i18n="login">Giriş Yap</button>
        <button class="btn btn-secondary btn-w-full" id="registerBtn" data-i18n="register">Kayıt Ol (Demo)</button>
      </div>

      <div class="login-error hidden" id="loginError"></div>

      <p class="login-hint">
        <span data-i18n="login_hint_pre">Demo hesap:</span>
        <b>ciftci</b> / <b>1234</b>
      </p>
    </div>
  </section>

  <!-- ============ APP ============ -->
  <section id="appView" class="hidden">

    <div class="welcome-card">
      <div>
        <h2><span data-i18n="hi">Merhaba</span>, <span id="userName">Çiftçi</span> 👋</h2>
        <p data-i18n="welcome_sub">Tarlanızı sanal ortamda deneyin, kararınızı sahaya taşımadan önce sonuçlarını görün.</p>
      </div>
      <span class="badge">
        <span class="badge-dot"></span>
        <span data-i18n="badge">DaaS · Living Lab Pilot</span>
      </span>
    </div>

    <!-- TABS -->
    <div class="tabs" role="tablist">
      <button class="tab-btn active" data-tab="scenarios" role="tab" data-i18n="tab_scenarios">Senaryolar</button>
      <button class="tab-btn" data-tab="chat" role="tab" data-i18n="tab_chat">Chatbot</button>
      <button class="tab-btn" data-tab="learn" role="tab" data-i18n="tab_learn">Meraklısına</button>
    </div>

    <!-- ===== TAB: SENARYOLAR ===== -->
    <div id="tab-scenarios" class="tab-pane active">
      <div class="grid-2">

        <!-- SOL: senaryo listesi + slider -->
        <div class="panel">
          <h3 class="panel-title" data-i18n="scenarios_title">Saha Senaryoları</h3>
          <div class="scenario-list" id="scenarioList"></div>

          <div class="slider-row">
            <div class="slider-head">
              <span class="slider-label" data-i18n="slider_water">Sulama (%)</span>
              <span class="slider-value" id="valWater">100%</span>
            </div>
            <input type="range" id="sliderWater" min="40" max="120" value="100" />
            <p class="slider-hint" data-i18n="slider_water_hint">Normal sulama miktarına göre yüzde</p>
          </div>

          <div class="slider-row">
            <div class="slider-head">
              <span class="slider-label" data-i18n="slider_fert">Gübre (%)</span>
              <span class="slider-value" id="valFert">100%</span>
            </div>
            <input type="range" id="sliderFert" min="40" max="120" value="100" />
            <p class="slider-hint" data-i18n="slider_fert_hint">Normal gübre miktarına göre yüzde</p>
          </div>

          <div class="slider-row" style="margin-bottom:0">
            <div class="slider-head">
              <span class="slider-label" data-i18n="slider_temp">Sıcaklık Anomalisi (°C)</span>
              <span class="slider-value" id="valTemp">+0°C</span>
            </div>
            <input type="range" id="sliderTemp" min="-3" max="6" value="0" />
            <p class="slider-hint" data-i18n="slider_temp_hint">Mevsim normaline göre sapma</p>
          </div>
        </div>

        <!-- SAĞ: sonuç + AR -->
        <div class="panel">
          <h3 class="panel-title" id="scenarioName">Kuraklık Senaryosu</h3>
          <p id="scenarioDesc" style="font-size:13px;color:var(--text-muted);margin-bottom:16px">
            Kuraklık koşullarında sulama ve gübre kararlarının verim üzerindeki etkisi.
          </p>

          <!-- SONUÇ KUTUSU -->
          <div class="result-box">
            <div class="result-caption" data-i18n="result_caption">Tahmini Sonuç</div>
            <div class="result-grid">
              <div class="metric-item">
                <div class="metric-label" data-i18n="m_yield">Verim</div>
                <div class="metric-value"><span id="mYield">100</span>% <span class="metric-delta up" id="dYield">↑ 0</span></div>
              </div>
              <div class="metric-item">
                <div class="metric-label" data-i18n="m_water">Su Tasarrufu</div>
                <div class="metric-value"><span id="mWater">0</span>% <span class="metric-delta flat" id="dWater">—</span></div>
              </div>
              <div class="metric-item">
                <div class="metric-label" data-i18n="m_fert">Gübre Tasarrufu</div>
                <div class="metric-value"><span id="mFert">0</span>% <span class="metric-delta flat" id="dFert">—</span></div>
              </div>
              <div class="metric-item">
                <div class="metric-label" data-i18n="m_profit">Kâr Değişimi</div>
                <div class="metric-value"><span id="mProfit">0</span>% <span class="metric-delta flat" id="dProfit">—</span></div>
              </div>
            </div>
            <p class="result-note" data-i18n="result_note">Simülasyon sonucudur; kesin verim için saha ölçümü gerekir.</p>
          </div>

          <!-- AR GÖRSEL -->
          <div class="ar-view" id="arView">
            <span class="ar-badge" data-i18n="ar_badge">AR Önizleme</span>
            <div class="ar-chips">
              <span class="ar-chip" id="arChip1">NDVI 0.72</span>
              <span class="ar-chip" id="arChip2">Toprak Nemi %48</span>
            </div>
            <div id="plantField"></div>
            <div class="ar-plant-label" data-i18n="ar_label">Parsel 12 · 4.2 dekar · Buğday</div>
          </div>
        </div>
      </div>
    </div>

    <!-- ===== TAB: CHATBOT ===== -->
    <div id="tab-chat" class="tab-pane">
      <div class="panel">
        <h3 class="panel-title">
          <span data-i18n="chat_title">EKİNOVA Asistan</span>
          <span class="badge"><span class="badge-dot"></span><span data-i18n="chat_badge">Çevrimdışı</span></span>
        </h3>
        <div class="chat-window" id="chatWindow"></div>
        <div class="chat-input-row">
          <input type="text" id="chatInput" data-i18n-ph="chat_placeholder" placeholder="Sorunuzu yazın…" />
          <button class="btn btn-primary" id="chatSend" data-i18n="send">Gönder</button>
        </div>
        <div class="quick-replies" id="quickReplies"></div>
      </div>
    </div>

    <!-- ===== TAB: MERAKLISINA ===== -->
    <div id="tab-learn" class="tab-pane">
      <div class="panel">
        <h3 class="panel-title" data-i18n="learn_title">Meraklısına · Teknoloji Rehberi</h3>

        <div class="acc-item">
          <button class="acc-head">
            <span class="acc-head-left"><span>🎯</span><span data-i18n="acc1_title">AR nasıl çalışır?</span></span>
            <span class="acc-chevron">▾</span>
          </button>
          <div class="acc-body"><div class="acc-body-inner" data-i18n-html="acc1_body">
            Artırılmış gerçeklik (AR), telefonunuzun kamerasıyla gerçek tarlanızın üzerine dijital bilgi katmanları yerleştirir. EKİNOVA'da drone ile çekilen görüntüler işlenir, dijital ikiz oluşturulur ve telefonunuzda tarlanızın üzerine "bu parselde su stresi var", "bu bölgede azot eksik" gibi etiketler bindirilir. Özel gözlük gerekmez — mevcut telefonunuz yeterlidir.
          </div></div>
        </div>

        <div class="acc-item">
          <button class="acc-head">
            <span class="acc-head-left"><span>📊</span><span data-i18n="acc2_title">NDVI / multispektral / termal kamera nedir?</span></span>
            <span class="acc-chevron">▾</span>
          </button>
          <div class="acc-body"><div class="acc-body-inner" data-i18n-html="acc2_body">
            <ul>
              <li><b>NDVI (Normalized Difference Vegetation Index):</b> Bitkinin yeşilliğini ve sağlığını ölçen 0–1 arası bir değer. 0.7 üzeri sağlıklı, 0.4 altı stresli demektir.</li>
              <li><b>Multispektral kamera:</b> Gözle görülmeyen dalga boylarını (kırmızı kenar, yakın kızılötesi) yakalar; NDVI hesabı için gereklidir.</li>
              <li><b>Termal kamera:</b> Bitki yüzey sıcaklığını ölçer. Su stresi olan bitkiler daha sıcak görünür — sulama ihtiyacını erken gösterir.</li>
            </ul>
          </div></div>
        </div>

        <div class="acc-item">
          <button class="acc-head">
            <span class="acc-head-left"><span>🛰️</span><span data-i18n="acc3_title">Dijital ikiz nedir?</span></span>
            <span class="acc-chevron">▾</span>
          </button>
          <div class="acc-body"><div class="acc-body-inner" data-i18n-html="acc3_body">
            Dijital ikiz, gerçek bir tarlanın üç boyutlu dijital kopyasıdır. Drone görüntülerinden fotogrametri ile üretilir; yükseklik, eğim, bitki yoğunluğu gibi bilgileri taşır. Bu ikiz üzerinde "eğer 2 gün sonra sulamazsam ne olur?" gibi senaryolar deneyebilirsiniz — tarlaya zarar vermeden.
          </div></div>
        </div>

        <div class="acc-item">
          <button class="acc-head">
            <span class="acc-head-left"><span>🗄️</span><span data-i18n="acc4_title">Veri kaynakları (TİGEM, TAGEM, MGM, DSİ)</span></span>
            <span class="acc-chevron">▾</span>
          </button>
          <div class="acc-body"><div class="acc-body-inner" data-i18n-html="acc4_body">
            <ul>
              <li><b>TİGEM:</b> Üretim ve bitki koruma verileri</li>
              <li><b>TAGEM:</b> Bitki ve toprak araştırma verileri</li>
              <li><b>MGM:</b> 10 yıllık iklim serileri</li>
              <li><b>DSİ:</b> Su ve sulama verileri</li>
            </ul>
            Bu kurumların açık verileriyle dijital ikiz zenginleştirilir; öneriler iklim gerçeklerinize göre kalibre edilir.
          </div></div>
        </div>

        <div class="acc-item">
          <button class="acc-head">
            <span class="acc-head-left"><span>❓</span><span data-i18n="acc5_title">Sık Sorulan Sorular</span></span>
            <span class="acc-chevron">▾</span>
          </button>
          <div class="acc-body"><div class="acc-body-inner">
            <p class="faq-q" data-i18n="faq1_q">Sistemi kullanmak için neye ihtiyacım var?</p>
            <p class="faq-a" data-i18n="faq1_a">Standart bir akıllı telefon veya tablet yeterli. Özel gözlük veya drone satın almanız gerekmez; drone hizmeti DaaS modeliyle sağlanır.</p>
            <p class="faq-q" data-i18n="faq2_q">İnternet olmadan çalışır mı?</p>
            <p class="faq-a" data-i18n="faq2_a">Evet, temel AR katmanları cihazınızda önbelleğe alınır; sahada çevrimdışı kullanabilirsiniz.</p>
            <p class="faq-q" data-i18n="faq3_q">Önerilere uymazsam ne olur?</p>
            <p class="faq-a" data-i18n="faq3_a">Sistem yalnızca karar destek ve eğitim aracıdır. Nihai karar her zaman sizin ve ziraat mühendisinindir.</p>
            <p class="faq-q" data-i18n="faq4_q">Verilerim güvende mi?</p>
            <p class="faq-a" data-i18n="faq4_a">Tüm veriler şifreli saklanır; üçüncü taraflarla paylaşılmaz. KVKK/GDPR uyumludur.</p>
            <p class="faq-q" data-i18n="faq5_q">Maliyeti ne kadar?</p>
            <p class="faq-a" data-i18n="faq5_a">Pilot aşamasında ücretsizdir. Ticari abonelik 24. aydan sonra dekar başına başlar.</p>
            <p class="faq-q" data-i18n="faq6_q">Hangi ürünler için çalışır?</p>
            <p class="faq-a" data-i18n="faq6_a">Buğday, mısır, ayçiçeği, pamuk, bağ ve birçok sebze için kalibre edilmiştir.</p>
          </div></div>
        </div>

      </div>
    </div>

    <footer data-i18n="footer">EKİNOVA · AGRO-MATRIX AR · Living Lab Pilot · 2026</footer>
  </section>

</main>

<script>
/* ============================================================
   EKİNOVA — Uygulama Mantığı
   ============================================================ */

/* ---------- 1) DİL SÖZLÜĞÜ ---------- */
const I18N = {
  tr: {
    logout: "Çıkış",
    login_title: "EKİNOVA",
    login_sub: "Drone tabanlı Dijital İkiz & AR Tarımsal Karar Destek",
    username: "Kullanıcı adı",
    password: "Şifre",
    login: "Giriş Yap",
    register: "Kayıt Ol (Demo)",
    login_hint_pre: "Demo hesap:",
    hi: "Merhaba",
    welcome_sub: "Tarlanızı sanal ortamda deneyin, kararınızı sahaya taşımadan önce sonuçlarını görün.",
    badge: "DaaS · Living Lab Pilot",
    tab_scenarios: "Senaryolar",
    tab_chat: "Chatbot",
    tab_learn: "Meraklısına",
    scenarios_title: "Saha Senaryoları",
    slider_water: "Sulama (%)",
    slider_water_hint: "Normal sulama miktarına göre yüzde",
    slider_fert: "Gübre (%)",
    slider_fert_hint: "Normal gübre miktarına göre yüzde",
    slider_temp: "Sıcaklık Anomalisi (°C)",
    slider_temp_hint: "Mevsim normaline göre sapma",
    result_caption: "Tahmini Sonuç",
    m_yield: "Verim",
    m_water: "Su Tasarrufu",
    m_fert: "Gübre Tasarrufu",
    m_profit: "Kâr Değişimi",
    result_note: "Simülasyon sonucudur; kesin verim için saha ölçümü gerekir.",
    ar_badge: "AR Önizleme",
    ar_label: "Parsel 12 · 4.2 dekar · Buğday",
    chat_title: "EKİNOVA Asistan",
    chat_badge: "Çevrimdışı",
    chat_placeholder: "Sorunuzu yazın…",
    send: "Gönder",
    learn_title: "Meraklısına · Teknoloji Rehberi",
    acc1_title: "AR nasıl çalışır?",
    acc2_title: "NDVI / multispektral / termal kamera nedir?",
    acc3_title: "Dijital ikiz nedir?",
    acc4_title: "Veri kaynakları (TİGEM, TAGEM, MGM, DSİ)",
    acc5_title: "Sık Sorulan Sorular",
    faq1_q: "Sistemi kullanmak için neye ihtiyacım var?",
    faq1_a: "Standart bir akıllı telefon veya tablet yeterli. Özel gözlük veya drone satın almanız gerekmez; drone hizmeti DaaS modeliyle sağlanır.",
    faq2_q: "İnternet olmadan çalışır mı?",
    faq2_a: "Evet, temel AR katmanları cihazınızda önbelleğe alınır; sahada çevrimdışı kullanabilirsiniz.",
    faq3_q: "Önerilere uymazsam ne olur?",
    faq3_a: "Sistem yalnızca karar destek ve eğitim aracıdır. Nihai karar her zaman sizin ve ziraat mühendisinindir.",
    faq4_q: "Verilerim güvende mi?",
    faq4_a: "Tüm veriler şifreli saklanır; üçüncü taraflarla paylaşılmaz. KVKK/GDPR uyumludur.",
    faq5_q: "Maliyeti ne kadar?",
    faq5_a: "Pilot aşamasında ücretsizdir. Ticari abonelik 24. aydan sonra dekar başına başlar.",
    faq6_q: "Hangi ürünler için çalışır?",
    faq6_a: "Buğday, mısır, ayçiçeği, pamuk, bağ ve birçok sebze için kalibre edilmiştir.",
    footer: "EKİNOVA · AGRO-MATRIX AR · Living Lab Pilot · 2026",
    acc1_body: "Artırılmış gerçeklik (AR), telefonunuzun kamerasıyla gerçek tarlanızın üzerine dijital bilgi katmanları yerleştirir. EKİNOVA'da drone ile çekilen görüntüler işlenir, dijital ikiz oluşturulur ve telefonunuzda tarlanızın üzerine \"bu parselde su stresi var\", \"bu bölgede azot eksik\" gibi etiketler bindirilir. Özel gözlük gerekmez — mevcut telefonunuz yeterlidir.",
    acc2_body: "<ul><li><b>NDVI:</b> Bitkinin yeşilliğini ve sağlığını ölçen 0–1 arası bir değer. 0.7 üzeri sağlıklı, 0.4 altı stresli demektir.</li><li><b>Multispektral kamera:</b> Gözle görülmeyen dalga boylarını yakalar; NDVI hesabı için gereklidir.</li><li><b>Termal kamera:</b> Bitki yüzey sıcaklığını ölçer. Su stresi olan bitkiler daha sıcak görünür.</li></ul>",
    acc3_body: "Dijital ikiz, gerçek bir tarlanın üç boyutlu dijital kopyasıdır. Drone görüntülerinden fotogrametri ile üretilir; yükseklik, eğim, bitki yoğunluğu gibi bilgileri taşır. Bu ikiz üzerinde \"eğer 2 gün sonra sulamazsam ne olur?\" gibi senaryolar deneyebilirsiniz — tarlaya zarar vermeden.",
    acc4_body: "<ul><li><b>TİGEM:</b> Üretim ve bitki koruma verileri</li><li><b>TAGEM:</b> Bitki ve toprak araştırma verileri</li><li><b>MGM:</b> 10 yıllık iklim serileri</li><li><b>DSİ:</b> Su ve sulama verileri</li></ul>Bu kurumların açık verileriyle dijital ikiz zenginleştirilir; öneriler iklim gerçeklerinize göre kalibre edilir.",
    err_empty: "Lütfen kullanıcı adı ve şifre girin.",
    err_wrong: "Kullanıcı adı veya şifre hatalı.",
    welcome_user: "Çiftçi",
    sc_drought: "Kuraklık",
    sc_drought_d: "Su kısıtı altında sulama ve gübre kararları.",
    sc_health: "Bitki Sağlığı",
    sc_health_d: "Hastalık ve zararlı baskısı altında müdahale.",
    sc_econ: "Üretim Ekonomisi",
    sc_econ_d: "Girdi maliyeti ve kâr optimizasyonu.",
    chat_greet: "Merhaba! EKİNOVA asistanıyım. Sulama, gübre, NDVI, kuraklık veya drone hakkında soru sorabilirsiniz.",
    chat_fallback: "Bunu tam anlayamadım. Şunları deneyebilirsiniz: \"NDVI nedir?\", \"Ne kadar sularım?\", \"Kuraklıkta ne yapmalıyım?\"",
    q1: "NDVI nedir?",
    q2: "Ne kadar sularım?",
    q3: "Kuraklıkta ne yapmalıyım?",
    q4: "Drone nasıl çalışır?"
  },
  en: {
    logout: "Sign out",
    login_title: "EKİNOVA",
    login_sub: "UAV-based Digital Twin & AR Agricultural Decision Support",
    username: "Username",
    password: "Password",
    login: "Sign In",
    register: "Sign Up (Demo)",
    login_hint_pre: "Demo account:",
    hi: "Hello",
    welcome_sub: "Test your field virtually and see the outcome before applying it.",
    badge: "DaaS · Living Lab Pilot",
    tab_scenarios: "Scenarios",
    tab_chat: "Chatbot",
    tab_learn: "Learn More",
    scenarios_title: "Field Scenarios",
    slider_water: "Irrigation (%)",
    slider_water_hint: "Percentage of normal irrigation",
    slider_fert: "Fertilizer (%)",
    slider_fert_hint: "Percentage of normal fertilizer",
    slider_temp: "Temperature Anomaly (°C)",
    slider_temp_hint: "Deviation from seasonal normal",
    result_caption: "Estimated Result",
    m_yield: "Yield",
    m_water: "Water Savings",
    m_fert: "Fertilizer Savings",
    m_profit: "Profit Change",
    result_note: "Simulation result; field measurement is required for exact yield.",
    ar_badge: "AR Preview",
    ar_label: "Parcel 12 · 4.2 decares · Wheat",
    chat_title: "EKİNOVA Assistant",
    chat_badge: "Offline",
    chat_placeholder: "Type your question…",
    send: "Send",
    learn_title: "Learn More · Technology Guide",
    acc1_title: "How does AR work?",
    acc2_title: "What are NDVI / multispectral / thermal cameras?",
    acc3_title: "What is a digital twin?",
    acc4_title: "Data sources (TİGEM, TAGEM, MGM, DSİ)",
    acc5_title: "Frequently Asked Questions",
    faq1_q: "What do I need to use the system?",
    faq1_a: "A standard smartphone or tablet is enough. No special glasses or drone purchase needed; drone service is provided via DaaS.",
    faq2_q: "Does it work without internet?",
    faq2_a: "Yes, core AR layers are cached on your device and can be used offline in the field.",
    faq3_q: "What if I don't follow the recommendations?",
    faq3_a: "The system is only a decision-support and training tool. The final decision is always yours and your agricultural engineer's.",
    faq4_q: "Is my data safe?",
    faq4_a: "All data is stored encrypted and not shared with third parties. KVKK/GDPR compliant.",
    faq5_q: "How much does it cost?",
    faq5_a: "Free during the pilot phase. Commercial subscription starts per decare after month 24.",
    faq6_q: "Which crops does it support?",
    faq6_a: "Calibrated for wheat, corn, sunflower, cotton, vineyards and many vegetables.",
    footer: "EKİNOVA · AGRO-MATRIX AR · Living Lab Pilot · 2026",
    acc1_body: "Augmented reality (AR) overlays digital information layers on your real field via your phone's camera. EKİNOVA processes drone imagery, builds a digital twin, and overlays labels like \"water stress in this parcel\" or \"nitrogen deficiency here\" on your field through your phone. No special glasses required — your existing phone is enough.",
    acc2_body: "<ul><li><b>NDVI:</b> A 0–1 value measuring plant greenness and health. Above 0.7 healthy, below 0.4 stressed.</li><li><b>Multispectral camera:</b> Captures invisible wavelengths (red-edge, near-infrared) needed for NDVI.</li><li><b>Thermal camera:</b> Measures plant surface temperature. Stressed plants appear hotter.</li></ul>",
    acc3_body: "A digital twin is a three-dimensional digital copy of a real field. It is generated via photogrammetry from drone imagery and carries information like elevation, slope and plant density. On this twin you can test scenarios like \"what if I don't irrigate for 2 days?\" — without harming the field.",
    acc4_body: "<ul><li><b>TİGEM:</b> Production and crop protection data</li><li><b>TAGEM:</b> Crop and soil research data</li><li><b>MGM:</b> 10-year climate series</li><li><b>DSİ:</b> Water and irrigation data</li></ul>Open data from these institutions enriches the digital twin and calibrates recommendations to your climate realities.",
    err_empty: "Please enter username and password.",
    err_wrong: "Username or password is incorrect.",
    welcome_user: "Farmer",
    sc_drought: "Drought",
    sc_drought_d: "Irrigation and fertilizer decisions under water constraint.",
    sc_health: "Plant Health",
    sc_health_d: "Intervention under disease and pest pressure.",
    sc_econ: "Production Economics",
    sc_econ_d: "Input cost and profit optimization.",
    chat_greet: "Hello! I'm the EKİNOVA assistant. Ask me about irrigation, fertilizer, NDVI, drought or drones.",
    chat_fallback: "I didn't fully understand that. Try: \"What is NDVI?\", \"How much should I irrigate?\", \"What to do in drought?\"",
    q1: "What is NDVI?",
    q2: "How much should I irrigate?",
    q3: "What to do in drought?",
    q4: "How does the drone work?"
  }
};

/* ---------- 2) DURUM ---------- */
const state = {
  lang: localStorage.getItem('ek_lang') || 'tr',
  user: localStorage.getItem('ek_user') || null,
  tab: 'scenarios',
  scenario: 'drought',
  water: 100,
  fert: 100,
  temp: 0,
  chat: []
};

/* ---------- 3) SENARYOLAR ---------- */
const SCENARIOS = {
  drought: { icon: "☀️", key: "sc_drought", dkey: "sc_drought_d" },
  health:  { icon: "🌿", key: "sc_health",  dkey: "sc_health_d"  },
  econ:    { icon: "📈", key: "sc_econ",    dkey: "sc_econ_d"    }
};

/* ---------- 4) DİL FONKSİYONLARI ---------- */
function t(key){ return (I18N[state.lang] && I18N[state.lang][key]) || key; }

function applyLang(){
  document.querySelectorAll('[data-i18n]').forEach(el => {
    el.textContent = t(el.getAttribute('data-i18n'));
  });
  document.querySelectorAll('[data-i18n-html]').forEach(el => {
    el.innerHTML = t(el.getAttribute('data-i18n-html'));
  });
  document.querySelectorAll('[data-i18n-ph]').forEach(el => {
    el.placeholder = t(el.getAttribute('data-i18n-ph'));
  });
  document.querySelectorAll('#langSwitch button').forEach(b => {
    b.classList.toggle('active', b.dataset.lang === state.lang);
  });
  document.documentElement.lang = state.lang;
  renderScenarios();
  renderChat();
  renderQuickReplies();
}

/* ---------- 5) LOGIN ---------- */
function showError(msg){
  const el = document.getElementById('loginError');
  el.textContent = msg;
  el.classList.remove('hidden');
}

function tryLogin(){
  const u = document.getElementById('userInput').value.trim();
  const p = document.getElementById('passInput').value.trim();
  if(!u || !p){ showError(t('err_empty')); return; }
  if(u === 'ciftci' && p === '1234'){
    state.user = u;
    localStorage.setItem('ek_user', u);
    enterApp();
  } else {
    showError(t('err_wrong'));
  }
}

function tryRegister(){
  const u = document.getElementById('userInput').value.trim() || 'ciftci';
  state.user = u;
  localStorage.setItem('ek_user', u);
  enterApp();
}

function enterApp(){
  document.getElementById('loginView').classList.add('hidden');
  document.getElementById('appView').classList.remove('hidden');
  document.getElementById('logoutBtn').classList.remove('hidden');
  document.getElementById('userName').textContent = state.user || t('welcome_user');
  document.getElementById('loginError').classList.add('hidden');
  document.getElementById('userInput').value = '';
  document.getElementById('passInput').value = '';
  initApp();
}

function logout(){
  state.user = null;
  localStorage.removeItem('ek_user');
  document.getElementById('appView').classList.add('hidden');
  document.getElementById('loginView').classList.remove('hidden');
  document.getElementById('logoutBtn').classList.add('hidden');
}

/* ---------- 6) TABS ---------- */
function setupTabs(){
  document.querySelectorAll('.tab-btn').forEach(btn => {
    btn.addEventListener('click', () => {
      state.tab = btn.dataset.tab;
      document.querySelectorAll('.tab-btn').forEach(b => b.classList.toggle('active', b === btn));
      document.querySelectorAll('.tab-pane').forEach(p => p.classList.remove('active'));
      document.getElementById('tab-' + state.tab).classList.add('active');
    });
  });
}

/* ---------- 7) SENARYOLAR ---------- */
function renderScenarios(){
  const list = document.getElementById('scenarioList');
  list.innerHTML = '';
  Object.entries(SCENARIOS).forEach(([id, s]) => {
    const el = document.createElement('div');
    el.className = 'scenario-item' + (state.scenario === id ? ' active' : '');
    el.tabIndex = 0;
    el.innerHTML = `
      <div class="scenario-ico">${s.icon}</div>
      <div class="scenario-meta">
        <h4>${t(s.key)}</h4>
        <p>${t(s.dkey)}</p>
      </div>`;
    el.addEventListener('click', () => {
      state.scenario = id;
      renderScenarios();
      updateResult();
    });
    list.appendChild(el);
  });
  document.getElementById('scenarioName').textContent = t(SCENARIOS[state.scenario].key);
  document.getElementById('scenarioDesc').textContent = t(SCENARIOS[state.scenario].dkey);
}

/* ---------- 8) HESAPLAMA ---------- */
function calc(){
  const w = state.water / 100;
  const f = state.fert / 100;
  const tAnom = state.temp;

  // Su etkisi: optimal %90-100; aşırı düşük veya aşırı yüksek cezalandırılır
  const waterFactor = 1 - Math.abs(1 - w) * 0.6;
  // Gübre etkisi: optimal %95-105; aşırı cezalandırılır
  const fertFactor = 1 - Math.abs(1 - f) * 0.5;
  // Sıcaklık etkisi: her +1°C verimden ~%4 azaltır, soğuk da azaltır
  const tempFactor = 1 - Math.abs(tAnom) * 0.04;
  // Senaryo çarpanı
  const scMul = state.scenario === 'drought' ? 0.88
              : state.scenario === 'health'  ? 0.95
              : 1.02;

  const yieldPct = Math.max(20, Math.round(100 * waterFactor * fertFactor * tempFactor * scMul));
  const waterSave = Math.max(0, Math.round((1 - w) * 100));
  const fertSave  = Math.max(0, Math.round((1 - f) * 100));
  // Kâr: verim artışı - girdi maliyeti
  const inputCost = (state.water + state.fert - 200) * 0.15; // 200 = baz
  const profitChange = Math.round((yieldPct - 100) - inputCost);

  return { yieldPct, waterSave, fertSave, profitChange };
}

function fmtDelta(v){
  if(v === 0) return { txt: '—', cls: 'flat' };
  if(v > 0)  return { txt: '↑ ' + v, cls: 'up' };
  return { txt: '↓ ' + Math.abs(v), cls: 'down' };
}

function updateResult(){
  const r = calc();
  document.getElementById('mYield').textContent = r.yieldPct;
  const dy = r.yieldPct - 100;
  const dyEl = document.getElementById('dYield');
  const dyFmt = fmtDelta(dy);
  dyEl.textContent = dyFmt.txt;
  dyEl.className = 'metric-delta ' + dyFmt.cls;

  document.getElementById('mWater').textContent = r.waterSave;
  const dwFmt = fmtDelta(r.waterSave);
  const dwEl = document.getElementById('dWater');
  dwEl.textContent = dwFmt.txt;
  dwEl.className = 'metric-delta ' + dwFmt.cls;

  document.getElementById('mFert').textContent = r.fertSave;
  const dfFmt = fmtDelta(r.fertSave);
  const dfEl = document.getElementById('dFert');
  dfEl.textContent = dfFmt.txt;
  dfEl.className = 'metric-delta ' + dfFmt.cls;

  document.getElementById('mProfit').textContent = r.profitChange;
  const dpFmt = fmtDelta(r.profitChange);
  const dpEl = document.getElementById('dProfit');
  dpEl.textContent = dpFmt.txt;
  dpEl.className = 'metric-delta ' + dpFmt.cls;

  updateAR(r);
}

/* ---------- 9) AR GÖRSEL ---------- */
function updateAR(r){
  const chip1 = document.getElementById('arChip1');
  const chip2 = document.getElementById('arChip2');
  const ndvi = Math.max(0.15, Math.min(0.95, (r.yieldPct / 100) * 0.8));
  const moisture = Math.max(15, Math.min(75, Math.round(state.water * 0.5 - state.temp * 3)));
  chip1.textContent = 'NDVI ' + ndvi.toFixed(2);
  chip2.textContent = (state.lang === 'tr' ? 'Toprak Nemi %' : 'Soil Moisture %') + moisture;

  const field = document.getElementById('plantField');
  field.innerHTML = '';
  // Bitki sayısı: verime göre 3-7 arası
  const count = Math.round(3 + (r.yieldPct / 100) * 4);
  const colors = r.yieldPct >= 95 ? ['🌾','🌿','🌱']
               : r.yieldPct >= 75 ? ['🌾','🌿','🥀']
               : ['🥀','🥀','🌱'];
  for(let i = 0; i < count; i++){
    const p = document.createElement('span');
    p.className = 'ar-plant';
    p.textContent = colors[i % colors.length];
    p.style.left = (8 + (i * (100 / (count + 1)))) + '%';
    p.style.bottom = (14 + Math.random() * 12) + 'px';
    p.style.fontSize = (22 + Math.random() * 10) + 'px';
    p.style.animationDelay = (i * 0.2) + 's';
    field.appendChild(p);
  }
}

/* ---------- 10) SLIDER'LAR ---------- */
function setupSliders(){
  const w = document.getElementById('sliderWater');
  const f = document.getElementById('sliderFert');
  const tEl = document.getElementById('sliderTemp');

  w.value = state.water;
  f.value = state.fert;
  tEl.value = state.temp;

  w.addEventListener('input', () => {
    state.water = +w.value;
    document.getElementById('valWater').textContent = state.water + '%';
    updateResult();
  });
  f.addEventListener('input', () => {
    state.fert = +f.value;
    document.getElementById('valFert').textContent = state.fert + '%';
    updateResult();
  });
  tEl.addEventListener('input', () => {
    state.temp = +tEl.value;
    const sign = state.temp > 0 ? '+' : '';
    document.getElementById('valTemp').textContent = sign + state.temp + '°C';
    updateResult();
  });

  document.getElementById('valWater').textContent = state.water + '%';
  document.getElementById('valFert').textContent = state.fert + '%';
  document.getElementById('valTemp').textContent = (state.temp > 0 ? '+' : '') + state.temp + '°C';
}

/* ---------- 11) CHATBOT ---------- */
const CHAT_KB = {
  tr: [
    { keys: ['ndvi','yeşillik','sağlık indeksi'], answer: "NDVI (Normalized Difference Vegetation Index), bitkinin yeşilliğini ve sağlığını 0 ile 1 arasında ölçen bir göstergedir. 0.7 üzeri sağlıklı, 0.4 altı stresli demektir. Drone ile çekilen multispektral görüntülerden hesaplanır; tarlanın hangi bölgesinin su veya azot stresi çektiğini gösterir." },
    { keys: ['sula','su ','sulama','ne kadar su'], answer: "Sulama miktarı; toprak nemi, bitki dönemi ve hava sıcaklığına göre değişir. EKİNOVA, toprak nemi %50'nin altına düştüğünde sulama önerir. Kuraklık döneminde %80-90 sulama ile verim kaybını %10-15 arasında tutabilirsiniz." },
    { keys: ['kuraklık','susuz','kurak'], answer: "Kuraklıkta 3 öncelik: 1) Sabah erken veya akşam sulama (buharlaşma azalır), 2) Malçlama ile toprak nemini koruma, 3) Termal kamera ile stresli parselleri erkenden tespit etme. EKİNOVA'nın Kuraklık senaryosunda bu adımların etkisini görebilirsiniz." },
    { keys: ['gübre','azot','besin'], answer: "Gübre miktarı toprak analizine göre ayarlanmalı. Aşırı gübre kârı düşürür ve çevreye zarar verir. EKİNOVA, NDVI haritasına göre tarla içinde değişken oranlı gübreleme önerir — ortalama %15-20 tasarruf sağlar." },
    { keys: ['drone','iha','uav'], answer: "Drone (İHA) tarlanızı multispektral, termal ve RGB kameralarla tarar. Görüntüler buluta yüklenir, fotogrametri ile 3D dijital ikiz oluşturulur. Siz sadece telefonunuzdan sonucu görürsünüz; drone sahibi olmanız gerekmez (DaaS modeli)." },
    { keys: ['dijital ikiz','digital twin'], answer: "Dijital ikiz, tarlanızın 3 boyutlu dijital kopyasıdır. Üzerinde 'sulamazsam ne olur', 'gübreyi artırırsam ne olur' gibi senaryoları tarlaya zarar vermeden deneyebilirsiniz." },
    { keys: ['verim','hasat'], answer: "Verim; su, gübre, sıcaklık ve bitki sağlığına bağlıdır. EKİNOVA simülasyonu bu değişkenleri birleştirerek tahmini verim değişimini gösterir. Kesin sonuç için hasat sonrası ölçüm gerekir." },
    { keys: ['fiyat','maliyet','ücret','abonelik'], answer: "Pilot aşamasında ücretsizdir. Ticari abonelik 24. aydan sonra dekar başına başlar. DaaS modeli sayesinde drone veya özel donanım satın almanız gerekmez." },
    { keys: ['merhaba','selam','hey'], answer: "Merhaba! Size sulama, gübre, NDVI, kuraklık veya drone hakkında yardımcı olabilirim. Ne öğrenmek istersiniz?" }
  ],
  en: [
    { keys: ['ndvi','greenness','health index'], answer: "NDVI (Normalized Difference Vegetation Index) measures plant greenness and health between 0 and 1. Above 0.7 is healthy, below 0.4 is stressed. It is calculated from drone multispectral imagery and shows which part of the field has water or nitrogen stress." },
    { keys: ['irrigat','water','how much water'], answer: "Irrigation depends on soil moisture, growth stage and temperature. EKİNOVA recommends irrigation when soil moisture drops below 50%. In drought periods, irrigating at 80-90% can keep yield loss between 10-15%." },
    { keys: ['drought','dry'], answer: "Three priorities in drought: 1) Irrigate early morning or evening (less evaporation), 2) Mulch to preserve soil moisture, 3) Detect stressed parcels early with thermal camera. You can see the impact in EKİNOVA's Drought scenario." },
    { keys: ['fertiliz','nitrogen','nutrient'], answer: "Fertilizer amount should be adjusted based on soil analysis. Excess fertilizer reduces profit and harms the environment. EKİNOVA recommends variable-rate fertilization based on NDVI map — saving 15-20% on average." },
    { keys: ['drone','uav'], answer: "The drone scans your field with multispectral, thermal and RGB cameras. Images are uploaded to the cloud, and a 3D digital twin is built via photogrammetry. You just see the result on your phone; you don't need to own a drone (DaaS model)." },
    { keys: ['digital twin'], answer: "A digital twin is a 3D digital copy of your field. On it you can test scenarios like 'what if I don't irrigate' or 'what if I add more fertilizer' — without harming the field." },
    { keys: ['yield','harvest'], answer: "Yield depends on water, fertilizer, temperature and plant health. EKİNOVA's simulation combines these variables to show the estimated yield change. Exact result requires post-harvest measurement." },
    { keys: ['price','cost','fee','subscription'], answer: "Free during the pilot phase. Commercial subscription starts per decare after month 24. Thanks to the DaaS model, you don't need to purchase a drone or special hardware." },
    { keys: ['hello','hi','hey'], answer: "Hello! I can help with irrigation, fertilizer, NDVI, drought or drones. What would you like to learn?" }
  ]
};

function findAnswer(msg){
  const m = msg.toLowerCase();
  const kb = CHAT_KB[state.lang];
  let best = null, bestScore = 0;
  for(const item of kb){
    let score = 0;
    for(const k of item.keys){
      if(m.includes(k)) score += k.length;
    }
    if(score > bestScore){ bestScore = score; best = item; }
  }
  return best ? best.answer : t('chat_fallback');
}

function addMsg(text, who){
  state.chat.push({ text, who });
  renderChat();
}

function renderChat(){
  const w = document.getElementById('chatWindow');
  if(!w) return;
  w.innerHTML = '';
  // Karşılama her zaman ilk
  const greet = document.createElement('div');
  greet.className = 'msg bot';
  greet.textContent = t('chat_greet');
  w.appendChild(greet);
  state.chat.forEach(m => {
    const el = document.createElement('div');
    el.className = 'msg ' + m.who;
    el.textContent = m.text;
    w.appendChild(el);
  });
  w.scrollTop = w.scrollHeight;
}

function sendChat(){
  const input = document.getElementById('chatInput');
  const v = input.value.trim();
  if(!v) return;
  addMsg(v, 'user');
  input.value = '';
  setTimeout(() => addMsg(findAnswer(v), 'bot'), 300);
}

function renderQuickReplies(){
  const el = document.getElementById('quickReplies');
  if(!el) return;
  el.innerHTML = '';
  ['q1','q2','q3','q4'].forEach(k => {
    const b = document.createElement('button');
    b.className = 'quick-reply';
    b.textContent = t(k);
    b.addEventListener('click', () => {
      addMsg(t(k), 'user');
      setTimeout(() => addMsg(findAnswer(t(k)), 'bot'), 300);
    });
    el.appendChild(b);
  });
}

/* ---------- 12) ACCORDION ---------- */
function setupAccordion(){
  document.querySelectorAll('.acc-head').forEach(head => {
    head.addEventListener('click', () => {
      const item = head.parentElement;
      item.classList.toggle('open');
    });
  });
}

/* ---------- 13) DİL DEĞİŞTİRME ---------- */
function setupLangSwitch(){
  document.querySelectorAll('#langSwitch button').forEach(b => {
    b.addEventListener('click', () => {
      state.lang = b.dataset.lang;
      localStorage.setItem('ek_lang', state.lang);
      applyLang();
    });
  });
}

/* ---------- 14) UYGULAMA BAŞLATMA ---------- */
function initApp(){
  setupTabs();
  setupSliders();
  setupAccordion();
  setupLangSwitch();
  renderScenarios();
  updateResult();
  renderQuickReplies();
  renderChat();

  const chatSend = document.getElementById('chatSend');
  const chatInput = document.getElementById('chatInput');
  if(chatSend) chatSend.addEventListener('click', sendChat);
  if(chatInput) chatInput.addEventListener('keydown', e => { if(e.key === 'Enter') sendChat(); });
}

/* ---------- 15) BAŞLANGIÇ ---------- */
document.addEventListener('DOMContentLoaded', () => {
  applyLang();
  setupLangSwitch();

  document.getElementById('loginBtn').addEventListener('click', tryLogin);
  document.getElementById('registerBtn').addEventListener('click', tryRegister);
  document.getElementById('logoutBtn').addEventListener('click', logout);
  document.getElementById('passInput').addEventListener('keydown', e => {
    if(e.key === 'Enter') tryLogin();
  });

  // Oturum zaten varsa doğrudan içeri gir
  if(state.user){
    enterApp();
  } else {
    document.getElementById('loginView').classList.remove('hidden');
  }
});
</script>
</body>
</html>
