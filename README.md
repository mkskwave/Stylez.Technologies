[index.html.html](https://github.com/user-attachments/files/35547479/index.html.html)

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Stylez Technologies 3.0 — Enterprise &amp; Client Portal</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700;800&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#f6f1e6;
  --surface:#ffffff;
  --surface-2:#fbf7ee;
  --text:#171310;
  --text-dim:#5c5346;
  --gold:#a9791a;
  --gold-bright:#c9962f;
  --black:#111008;
  --border:#e5d9bd;
  --danger:#8c2f2f;
  --success:#3f7a4a;
  --shadow: 0 10px 30px rgba(20,16,8,0.12);
  --radius: 14px;
  --font-head:'Playfair Display', Georgia, serif;
  --font-body:'Inter', system-ui, -apple-system, sans-serif;
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){
    --bg:#0b0a07;
    --surface:#161309;
    --surface-2:#1d190f;
    --text:#f3ecd9;
    --text-dim:#c9bd9f;
    --gold:#d4af37;
    --gold-bright:#f0cd5f;
    --black:#000000;
    --border:#332c1a;
    --shadow: 0 10px 30px rgba(0,0,0,0.5);
  }
}
:root[data-theme="dark"]{
  --bg:#0b0a07;
  --surface:#161309;
  --surface-2:#1d190f;
  --text:#f3ecd9;
  --text-dim:#c9bd9f;
  --gold:#d4af37;
  --gold-bright:#f0cd5f;
  --black:#000000;
  --border:#332c1a;
  --shadow: 0 10px 30px rgba(0,0,0,0.5);
}
*{box-sizing:border-box;}
html,body{margin:0;padding:0;}
body{
  background:var(--bg);
  color:var(--text);
  font-family:var(--font-body);
  min-height:100vh;
  transition:background .25s ease,color .25s ease;
}
img{max-width:100%;}
a{color:inherit;}
h1,h2,h3,h4{font-family:var(--font-head); margin:0 0 .4em 0; letter-spacing:.2px;}
p{margin:0 0 .8em 0; color:var(--text-dim); line-height:1.55;}
button, input, select, textarea{font-family:var(--font-body); font-size:14px;}
.wrap{max-width:1180px;margin:0 auto;padding:0 22px;}
::-webkit-scrollbar{width:10px;height:10px;}
::-webkit-scrollbar-thumb{background:var(--border);border-radius:8px;}

/* ---------- NAV ---------- */
.topnav{
  position:sticky; top:0; z-index:50;
  background:linear-gradient(180deg, var(--black), #1c1809);
  border-bottom:1px solid var(--gold);
  color:#f3ecd9;
}
.topnav-inner{max-width:1180px;margin:0 auto;padding:0 22px;display:flex;align-items:center;justify-content:space-between;height:64px;gap:16px;}
.brand{display:flex;align-items:center;gap:10px;font-family:var(--font-head);font-weight:800;font-size:20px;letter-spacing:.5px;color:var(--gold-bright);white-space:nowrap;cursor:pointer;}
.brand .mark{width:34px;height:34px;border-radius:9px;background:linear-gradient(135deg,var(--gold),#7a5a10);display:flex;align-items:center;justify-content:center;color:#100c04;font-weight:800;font-family:var(--font-head);box-shadow:var(--shadow);}
.navlinks{display:flex;gap:4px;flex-wrap:wrap;}
.navlinks a{
  padding:9px 14px;border-radius:999px;font-weight:600;font-size:14px;
  color:#e9ddb9;text-decoration:none;transition:.2s;border:1px solid transparent;
}
.navlinks a:hover{color:var(--gold-bright);}
.navlinks a.active{background:rgba(212,175,55,.12);border-color:var(--gold);color:var(--gold-bright);}
.nav-right{display:flex;align-items:center;gap:10px;}
.icon-btn{
  background:transparent;border:1px solid #3a3116;color:#e9ddb9;border-radius:10px;
  width:38px;height:38px;display:flex;align-items:center;justify-content:center;cursor:pointer;font-size:16px;transition:.2s;
}
.icon-btn:hover{border-color:var(--gold);color:var(--gold-bright);}
.cart-badge{position:relative;}
.cart-count{
  position:absolute;top:-6px;right:-6px;background:var(--gold);color:#151107;
  font-size:10px;font-weight:800;min-width:17px;height:17px;border-radius:50%;
  display:flex;align-items:center;justify-content:center;padding:0 3px;
}

/* ---------- GENERIC ---------- */
.page{display:none;padding:36px 0 0;}
.page.active{display:block;}
.btn{
  display:inline-flex;align-items:center;justify-content:center;gap:8px;
  padding:11px 20px;border-radius:10px;border:1px solid var(--gold);
  background:linear-gradient(135deg,var(--gold-bright),var(--gold));
  color:#171004;font-weight:700;cursor:pointer;transition:.2s;text-decoration:none;
}
.btn:hover{filter:brightness(1.08);transform:translateY(-1px);}
.btn:active{transform:translateY(0);}
.btn.secondary{background:transparent;color:var(--gold);border:1px solid var(--gold);}
.btn.dark{background:var(--black);color:var(--gold-bright);border:1px solid var(--gold);}
.btn.ghost{background:transparent;border:1px solid var(--border);color:var(--text);}
.btn.small{padding:7px 13px;font-size:13px;border-radius:8px;}
.btn:disabled{opacity:.5;cursor:not-allowed;}
.card{
  background:var(--surface);border:1px solid var(--border);border-radius:var(--radius);
  box-shadow:var(--shadow);padding:22px;
}
.pill{display:inline-block;padding:3px 11px;border-radius:999px;font-size:11px;font-weight:700;letter-spacing:.4px;text-transform:uppercase;background:rgba(212,175,55,.15);color:var(--gold);border:1px solid var(--gold);}
.grid{display:grid;gap:20px;}
.grid-3{grid-template-columns:repeat(3,1fr);}
.grid-2{grid-template-columns:repeat(2,1fr);}
.grid-4{grid-template-columns:repeat(4,1fr);}
@media(max-width:920px){.grid-3,.grid-4{grid-template-columns:repeat(2,1fr);}.grid-2{grid-template-columns:1fr;}}
@media(max-width:620px){.grid-3,.grid-4,.grid-2{grid-template-columns:1fr;}.navlinks{display:none;}}
input[type=text],input[type=email],input[type=password],input[type=number],input[type=tel],textarea,select{
  width:100%;padding:11px 13px;border-radius:9px;border:1px solid var(--border);
  background:var(--surface-2);color:var(--text);outline:none;transition:.15s;
}
input:focus,textarea:focus,select:focus{border-color:var(--gold);box-shadow:0 0 0 3px rgba(212,175,55,.18);}
label{display:block;font-size:12px;font-weight:700;text-transform:uppercase;letter-spacing:.5px;color:var(--text-dim);margin-bottom:5px;}
.field{margin-bottom:14px;}
.hidden{display:none !important;}

/* ---------- FOOTER ---------- */
.site-footer{
  margin-top:60px;padding:36px 0 26px;border-top:1px solid var(--border);
  text-align:center;color:var(--text-dim);
}
.site-footer .brandline{
  font-family:var(--font-head);font-weight:800;font-size:20px;letter-spacing:1px;
  background:linear-gradient(135deg,var(--gold-bright),var(--gold));
  -webkit-background-clip:text;background-clip:text;color:transparent;
}
.site-footer small{display:block;margin-top:6px;font-size:12px;color:var(--text-dim);}

/* ---------- HERO ---------- */
.hero{
  border-radius:20px;overflow:hidden;position:relative;
  background:radial-gradient(circle at 20% 20%, #241d0c, var(--black) 70%);
  color:#f3ecd9;padding:64px 44px;border:1px solid var(--gold);
}
.hero h1{font-size:44px;max-width:680px;color:#fff;}
.hero span{color:var(--gold-bright);}
.hero p{color:#d8cca4;max-width:560px;font-size:16px;}
.hero-actions{display:flex;gap:12px;margin-top:22px;flex-wrap:wrap;}
.stats-strip{display:flex;gap:34px;margin-top:34px;flex-wrap:wrap;}
.stats-strip div b{display:block;font-size:26px;color:var(--gold-bright);font-family:var(--font-head);}
.stats-strip div span{font-size:12px;color:#cabf99;text-transform:uppercase;letter-spacing:.5px;}

/* ---------- PRODUCTS ---------- */
.section-title{display:flex;align-items:baseline;justify-content:space-between;margin:52px 0 20px;flex-wrap:wrap;gap:10px;}
.product-card{display:flex;flex-direction:column;height:100%;}
.product-emoji{font-size:30px;width:56px;height:56px;border-radius:12px;background:var(--surface-2);display:flex;align-items:center;justify-content:center;margin-bottom:14px;border:1px solid var(--border);}
.product-card h3{font-size:18px;}
.product-price{font-family:var(--font-head);font-size:22px;color:var(--gold);font-weight:800;margin:8px 0 10px;}
.product-price small{font-size:12px;color:var(--text-dim);font-family:var(--font-body);font-weight:500;}
.product-foot{margin-top:auto;display:flex;gap:8px;align-items:center;padding-top:12px;}

/* ---------- AUTH ---------- */
.auth-wrap{max-width:440px;margin:20px auto 60px;}
.tab-switch{display:flex;background:var(--surface-2);border:1px solid var(--border);border-radius:11px;padding:4px;margin-bottom:22px;}
.tab-switch button{flex:1;padding:10px;border:none;background:transparent;border-radius:8px;cursor:pointer;font-weight:700;color:var(--text-dim);}
.tab-switch button.active{background:var(--gold);color:#171004;}

/* ---------- PORTAL LAYOUT ---------- */
.portal-shell{display:grid;grid-template-columns:220px 1fr;gap:24px;align-items:start;}
@media(max-width:820px){.portal-shell{grid-template-columns:1fr;}}
.side-menu{display:flex;flex-direction:column;gap:4px;position:sticky;top:80px;}
.side-menu button{
  text-align:left;padding:11px 14px;border-radius:10px;border:1px solid transparent;
  background:transparent;color:var(--text);cursor:pointer;font-weight:600;font-size:14px;
  display:flex;align-items:center;gap:10px;
}
.side-menu button:hover{background:var(--surface-2);}
.side-menu button.active{background:var(--black);color:var(--gold-bright);border-color:var(--gold);}
.welcome-banner{
  background:linear-gradient(120deg, var(--black), #221c0b);
  color:#f3ecd9;border:1px solid var(--gold);border-radius:var(--radius);
  padding:26px 28px;margin-bottom:24px;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:14px;
}
.welcome-banner h2{color:#fff;margin:0;}
.welcome-banner p{color:#cabf99;margin:4px 0 0;}
.tabview{display:none;}
.tabview.active{display:block;}

/* ---------- CART ---------- */
.cart-drawer{
  position:fixed;top:0;right:-420px;width:400px;max-width:92vw;height:100vh;background:var(--surface);
  border-left:1px solid var(--gold);z-index:200;transition:right .3s ease;box-shadow:-10px 0 30px rgba(0,0,0,.25);
  display:flex;flex-direction:column;
}
.cart-drawer.open{right:0;}
.cart-head{padding:18px 20px;border-bottom:1px solid var(--border);display:flex;justify-content:space-between;align-items:center;}
.cart-items{flex:1;overflow-y:auto;padding:14px 20px;}
.cart-item{display:flex;justify-content:space-between;gap:10px;padding:12px 0;border-bottom:1px solid var(--border);}
.cart-item b{font-size:14px;}
.cart-item .qty-ctrl{display:flex;align-items:center;gap:8px;margin-top:6px;}
.cart-item .qty-ctrl button{width:24px;height:24px;border-radius:6px;border:1px solid var(--border);background:var(--surface-2);cursor:pointer;}
.cart-foot{padding:16px 20px;border-top:1px solid var(--border);}
.overlay{position:fixed;inset:0;background:rgba(0,0,0,.45);z-index:190;display:none;}
.overlay.open{display:block;}

/* ---------- MODALS ---------- */
.modal-back{position:fixed;inset:0;background:rgba(10,8,3,.55);z-index:300;display:none;align-items:center;justify-content:center;padding:20px;}
.modal-back.open{display:flex;}
.modal-box{background:var(--surface);border:1px solid var(--gold);border-radius:16px;padding:28px;max-width:440px;width:100%;box-shadow:var(--shadow);}

/* ---------- TABLE ---------- */
table{width:100%;border-collapse:collapse;font-size:14px;}
th,td{text-align:left;padding:10px 12px;border-bottom:1px solid var(--border);}
th{color:var(--text-dim);text-transform:uppercase;font-size:11px;letter-spacing:.4px;}
tr:hover td{background:var(--surface-2);}

/* ---------- CALCULATOR ---------- */
.calc-box{max-width:320px;background:var(--black);border-radius:16px;padding:18px;border:1px solid var(--gold);}
.calc-display{background:#000;color:var(--gold-bright);font-family:var(--font-head);font-size:30px;text-align:right;padding:16px 14px;border-radius:10px;margin-bottom:12px;min-height:36px;overflow-x:auto;letter-spacing:1px;}
.calc-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;}
.calc-grid button{
  padding:16px 0;border-radius:10px;border:1px solid #3a3116;background:#1d190f;color:#f3ecd9;
  font-size:17px;font-weight:700;cursor:pointer;transition:.15s;
}
.calc-grid button:hover{background:#2a230f;}
.calc-grid button.op{background:var(--gold);color:#171004;}
.calc-grid button.wide{grid-column:span 2;}
.calc-grid button.eq{background:linear-gradient(135deg,var(--gold-bright),var(--gold));color:#171004;}

/* ---------- CHAT / MESSAGES ---------- */
.chat-box{display:flex;flex-direction:column;height:480px;border:1px solid var(--border);border-radius:12px;overflow:hidden;}
.chat-msgs{flex:1;overflow-y:auto;padding:16px;background:var(--surface-2);display:flex;flex-direction:column;gap:10px;}
.msg{max-width:75%;padding:10px 14px;border-radius:12px;font-size:14px;line-height:1.4;}
.msg.me{align-self:flex-end;background:var(--gold);color:#171004;border-bottom-right-radius:3px;}
.msg.them{align-self:flex-start;background:var(--surface);border:1px solid var(--border);border-bottom-left-radius:3px;}
.msg small{display:block;opacity:.65;font-size:10px;margin-top:4px;}
.chat-input{display:flex;gap:8px;padding:12px;border-top:1px solid var(--border);background:var(--surface);}
.chat-input input{flex:1;}
.thread-list{display:flex;flex-direction:column;gap:6px;max-height:480px;overflow-y:auto;}
.thread-item{padding:11px 13px;border-radius:10px;border:1px solid var(--border);cursor:pointer;background:var(--surface-2);}
.thread-item.active{border-color:var(--gold);background:rgba(212,175,55,.12);}
.thread-item b{font-size:13px;}
.thread-item span{display:block;font-size:11px;color:var(--text-dim);}

/* ---------- AI WIDGET ---------- */
.ai-fab{
  position:fixed;bottom:22px;right:22px;z-index:150;width:58px;height:58px;border-radius:50%;
  background:linear-gradient(135deg,var(--gold-bright),var(--gold));border:2px solid var(--black);
  display:flex;align-items:center;justify-content:center;font-size:26px;cursor:pointer;box-shadow:var(--shadow);
}
.ai-panel{
  position:fixed;bottom:92px;right:22px;width:360px;max-width:92vw;height:480px;max-height:70vh;
  background:var(--surface);border:1px solid var(--gold);border-radius:16px;z-index:150;
  display:none;flex-direction:column;overflow:hidden;box-shadow:var(--shadow);
}
.ai-panel.open{display:flex;}
.ai-head{background:var(--black);color:var(--gold-bright);padding:14px 16px;display:flex;justify-content:space-between;align-items:center;}
.ai-head b{font-family:var(--font-head);}
.typing{font-size:12px;color:var(--text-dim);padding:0 16px 6px;}

/* misc */
.muted{color:var(--text-dim);font-size:13px;}
.divider{height:1px;background:var(--border);margin:18px 0;}
.flexrow{display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:8px;}
.tag{font-size:11px;padding:2px 9px;border-radius:999px;background:var(--surface-2);border:1px solid var(--border);color:var(--text-dim);}
.status-live{display:inline-flex;align-items:center;gap:6px;font-size:12px;color:var(--success);font-weight:700;}
.status-live::before{content:"";width:8px;height:8px;border-radius:50%;background:var(--success);box-shadow:0 0 0 3px rgba(63,122,74,.25);animation:pulse 1.6s infinite;}
@keyframes pulse{0%{opacity:1;}50%{opacity:.4;}100%{opacity:1;}}
.toast{position:fixed;top:80px;left:50%;transform:translateX(-50%);background:var(--black);color:var(--gold-bright);padding:12px 20px;border-radius:10px;border:1px solid var(--gold);z-index:400;font-weight:600;box-shadow:var(--shadow);opacity:0;pointer-events:none;transition:.3s;}
.toast.show{opacity:1;top:90px;}
.card{transition:transform .2s,border-color .2s,box-shadow .2s;}
.product-card:hover{transform:translateY(-4px);border-color:var(--gold);}
.hero::before{content:"";position:absolute;inset:-40%;background:radial-gradient(circle at 70% 30%,rgba(212,175,55,.22),transparent 45%);animation:drift 12s ease-in-out infinite alternate;pointer-events:none;}
.hero>*{position:relative;}
@keyframes drift{to{transform:translate(-6%,8%) scale(1.1);}}
.hero h1 span{background:linear-gradient(90deg,#f0cd5f,#fff1b8,#d4af37);background-size:200%;-webkit-background-clip:text;background-clip:text;color:transparent;animation:shine 4s linear infinite;}
@keyframes shine{to{background-position:200% 0;}}
.chips{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:16px;}
.chip{padding:7px 14px;border-radius:999px;border:1px solid var(--border);background:var(--surface);color:var(--text);font-weight:600;font-size:13px;cursor:pointer;}
.chip:hover{border-color:var(--gold);}
.chip.active{background:var(--gold);color:#171004;border-color:var(--gold);}
.bar-chart{display:flex;align-items:flex-end;gap:10px;height:170px;padding-top:10px;}
.bar-col{flex:1;display:flex;flex-direction:column;align-items:center;justify-content:flex-end;height:100%;gap:6px;font-size:11px;color:var(--text-dim);}
.bar{width:100%;border-radius:6px 6px 0 0;background:linear-gradient(180deg,var(--gold-bright),var(--gold));min-height:3px;}
.hbar{margin-bottom:12px;font-size:13px;}
.hbar-track{height:9px;border-radius:6px;background:var(--surface-2);border:1px solid var(--border);overflow:hidden;margin-top:5px;}
.hbar-fill{height:100%;background:linear-gradient(90deg,var(--gold),var(--gold-bright));}
.testi p{font-style:italic;color:var(--text);}
.testi b{color:var(--gold);}
.est-row{display:flex;justify-content:space-between;align-items:center;gap:10px;padding:8px 0;border-bottom:1px solid var(--border);font-size:13px;}
.est-row label{display:flex;gap:8px;align-items:center;margin:0;text-transform:none;letter-spacing:0;font-size:13px;color:var(--text);font-weight:600;cursor:pointer;}
.est-row input{width:auto;}
.product-img{width:100%;border-radius:10px;margin-bottom:12px;border:1px solid var(--border);display:block;}
.off{align-self:flex-start;margin-bottom:8px;}
.promo{display:grid;grid-template-columns:1fr 1.3fr;gap:18px;align-items:center;margin-bottom:20px;}
@media(max-width:700px){.promo{grid-template-columns:1fr;}}
.langs{display:grid;grid-template-columns:repeat(3,1fr);gap:6px;margin-bottom:14px;}
.langs label{display:flex;gap:6px;align-items:center;text-transform:none;letter-spacing:0;font-size:13px;color:var(--text);margin:0;font-weight:600;}
/* ===== ENTERPRISE LAYER ===== */
#adminDash,#staffDash{display:none !important;}
#page-admin>.wrap,#page-staff>.wrap{max-width:none;padding:0;}
#page-admin .auth-wrap,#page-staff .auth-wrap{padding:0 16px;}
#page-admin .site-footer,#page-staff .site-footer{padding-left:22px;padding-right:22px;}
.ai-panel{display:none !important;}
.ent{display:grid;grid-template-columns:250px 1fr;min-height:calc(100vh - 64px);margin-top:-36px;}
.es-side{background:var(--surface);border-right:1px solid var(--border);padding:14px 12px;overflow-y:auto;position:sticky;top:64px;height:calc(100vh - 64px);}
.es-h{font-size:11px;letter-spacing:.8px;color:var(--text-dim);margin:16px 8px 6px;font-weight:700;}
.es-item{display:flex;align-items:center;gap:10px;padding:9px 10px;border-radius:9px;cursor:pointer;font-size:14px;font-weight:600;color:var(--text);border:0;background:transparent;width:100%;text-align:left;}
.es-item:hover{background:var(--surface-2);}
.es-item.on{background:rgba(212,175,55,.16);color:var(--gold);}
.es-sub{margin-left:22px;display:none;border-left:1px dashed var(--border);}
.es-sub.open{display:block;}
.es-sub .es-item{font-size:13px;font-weight:500;padding:6px 10px;}
.sw{margin-left:auto;width:34px;height:18px;border-radius:99px;background:var(--border);position:relative;}
.sw::after{content:"";position:absolute;left:2px;top:2px;width:14px;height:14px;border-radius:50%;background:var(--gold);}
.es-user{display:flex;gap:10px;align-items:center;margin:14px 6px 4px;padding-top:12px;border-top:1px solid var(--border);font-size:13px;}
.es-main{padding:0 24px 24px;background:var(--bg);min-width:0;}
.es-top{display:flex;align-items:center;gap:10px;padding:14px 0;border-bottom:1px solid var(--border);margin-bottom:16px;flex-wrap:wrap;}
.es-top input{max-width:280px;}
.es-sp{flex:1;}
.es-burger{display:none;}
@media(max-width:900px){.ent{grid-template-columns:1fr;}.es-side{position:fixed;left:0;top:64px;z-index:120;width:250px;display:none;}.es-side.open{display:block;}.es-burger{display:inline-flex;}.es-main{padding:0 14px 20px;}}
.av{width:34px;height:34px;border-radius:50%;background:linear-gradient(135deg,var(--gold-bright),#7a5a10);color:#171004;font-weight:800;display:inline-flex;align-items:center;justify-content:center;font-size:13px;flex:none;}
.dash{display:grid;grid-template-columns:2fr 1fr;gap:20px;}
@media(max-width:1000px){.dash{grid-template-columns:1fr;}}
.kpis{display:grid;grid-template-columns:repeat(2,1fr);gap:16px;}
@media(max-width:620px){.kpis{grid-template-columns:1fr;}}
.kpi{border:1px solid var(--border);border-radius:12px;padding:14px;background:var(--surface-2);}
.kh{display:flex;align-items:center;gap:10px;margin-bottom:10px;}
.kic{width:38px;height:38px;border-radius:10px;border:1px solid var(--gold);display:inline-flex;align-items:center;justify-content:center;background:var(--surface);}
.kb{display:grid;grid-template-columns:1fr 1.2fr;gap:10px;align-items:center;border:1px solid var(--border);border-radius:10px;padding:12px;background:var(--surface);}
.kpi-v{font-family:var(--font-head);font-size:28px;font-weight:800;}
.ks{font-size:12px;color:var(--text-dim);}
.up{color:var(--success);}.dn{color:var(--danger);}
.ring{width:42px;height:42px;}
.tipbar{position:relative;}
.tipbar:hover::after{content:attr(data-tip);position:absolute;top:-30px;left:50%;transform:translateX(-50%);background:#111;color:#fff;padding:3px 9px;border-radius:6px;font-size:12px;white-space:nowrap;z-index:5;}
.badge{padding:3px 10px;border-radius:7px;font-size:12px;font-weight:600;border:1px solid;display:inline-block;}
.b-ok{color:var(--success);border-color:var(--success);}
.b-warn{color:#c2602a;border-color:#c2602a;}
.b-off{color:var(--text-dim);border-color:var(--border);}
.rcard{background:linear-gradient(135deg,#f0cd5f,#b8860b);color:#171004;border-radius:14px;padding:20px;}
.rcard .hbar-track{background:rgba(0,0,0,.2);border:0;height:10px;}
.rcard .hbar-fill{background:#171004;}
.pager{display:flex;gap:6px;align-items:center;justify-content:space-between;padding:12px;flex-wrap:wrap;}
.pg{min-width:32px;height:32px;border:1px solid var(--border);border-radius:8px;background:var(--surface);cursor:pointer;color:var(--text);}
.pg.on{background:var(--gold);color:#171004;border-color:var(--gold);}
.kanban{display:grid;grid-template-columns:repeat(4,minmax(210px,1fr));gap:14px;overflow-x:auto;}
.kcol{background:var(--surface-2);border:1px solid var(--border);border-radius:12px;padding:12px;}
.kcard{background:var(--surface);border:1px solid var(--border);border-radius:10px;padding:10px;margin-top:10px;font-size:13px;}
.notif{position:fixed;top:132px;right:20px;width:320px;max-height:60vh;overflow:auto;z-index:350;display:none;}
.notif.open{display:block;}
.notif div{padding:8px 0;border-bottom:1px solid var(--border);font-size:13px;}
/* splash */
#splash{position:fixed;inset:0;background:#0b0a07;z-index:900;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:18px;transition:opacity .5s;}
#splash.gone{opacity:0;pointer-events:none;}
.spin{width:36px;height:36px;border-radius:50%;border:3px solid #3a3116;border-top-color:#d4af37;animation:spn 1s linear infinite;}
@keyframes spn{to{transform:rotate(360deg);}}
/* AI full screen */
.aifull{position:fixed;inset:0;z-index:500;background:radial-gradient(circle at 50% 15%,#0b1d4a,#040814 62%);color:#eaf0ff;display:none;grid-template-columns:250px 1fr 330px;gap:18px;padding:18px;overflow:auto;}
.aifull.open{display:grid;}
@media(max-width:1000px){.aifull.open{grid-template-columns:1fr;}}
.ai-c{background:rgba(255,255,255,.04);border:1px solid rgba(90,130,255,.28);border-radius:20px;padding:18px;}
.ai-nav button{display:flex;gap:12px;align-items:center;width:100%;padding:12px 14px;border-radius:12px;border:0;background:transparent;color:#cfd9ff;font-size:15px;cursor:pointer;text-align:left;}
.ai-nav button.on,.ai-nav button:hover{background:linear-gradient(90deg,#16337a,#102254);color:#fff;}
.ai-hello{font-size:34px;font-weight:700;line-height:1.2;margin:0;}
.ai-hello span{color:#4f8bff;}
.robot{width:230px;animation:flt 4s ease-in-out infinite;}
@keyframes flt{50%{transform:translateY(-8px);}}
.bub{background:rgba(255,255,255,.06);border:1px solid rgba(90,130,255,.25);border-radius:14px;padding:12px 14px;font-size:14px;color:#dbe5ff;cursor:pointer;text-align:left;}
.bub:hover{background:rgba(80,120,255,.2);}
.ai-stage{display:grid;grid-template-columns:1fr auto 1fr;gap:14px;align-items:center;margin:20px 0;}
.aifull.chatting .ai-stage{display:none;}
.ai-log{display:none;flex:1;overflow-y:auto;margin:16px 0;max-height:46vh;}
.aifull.chatting .ai-log{display:block;}
.ab{max-width:80%;padding:10px 14px;border-radius:14px;margin:8px 0;font-size:14px;line-height:1.5;white-space:pre-wrap;}
.ab.me{margin-left:auto;background:#2563eb;color:#fff;}
.ab.ai{background:rgba(255,255,255,.07);border:1px solid rgba(90,130,255,.25);}
.ai-in{display:flex;gap:10px;align-items:center;}
.ai-in input{flex:1;background:#050b1f;border:1px solid #2a4fb8;color:#fff;border-radius:99px;padding:14px 20px;}
.ai-round{width:50px;height:50px;border-radius:50%;border:0;background:#2563eb;color:#fff;font-size:20px;cursor:pointer;flex:none;}
.ai-round.dim{background:#101c3d;}
.ai-pill{padding:11px 18px;border-radius:99px;border:1px solid rgba(90,130,255,.3);background:rgba(255,255,255,.04);color:#dbe5ff;cursor:pointer;}
.ai-int{display:grid;grid-template-columns:repeat(4,1fr);gap:12px;text-align:center;font-size:12px;}
.ai-int a{color:#cfd9ff;text-decoration:none;}
.ai-int i{display:flex;width:54px;height:54px;margin:0 auto 6px;border-radius:14px;align-items:center;justify-content:center;font-style:normal;font-size:24px;font-weight:800;color:#fff;}
.ai-task{display:flex;align-items:center;gap:10px;padding:12px;border-bottom:1px solid rgba(255,255,255,.06);cursor:pointer;}
.ai-task i{width:20px;height:20px;border-radius:50%;border:2px solid #4f6fb8;flex:none;}
.ai-task.done i{background:#2563eb;border-color:#2563eb;}

/* ===== THEMES & BRAND ===== */
:root[data-accent=emerald]{--gold:#1f9d6b;--gold-bright:#34d399;--on:#04180f}
:root[data-accent=blue]{--gold:#2f6fd6;--gold-bright:#5b9bff;--on:#fff}
:root[data-accent=crimson]{--gold:#c0392b;--gold-bright:#ef6a5b;--on:#fff}
:root[data-accent=violet]{--gold:#7c4dcc;--gold-bright:#a98bff;--on:#fff}
[data-accent] .btn:not(.secondary):not(.dark):not(.ghost),[data-accent] .cart-count,[data-accent] .u3m.me,[data-accent] .u3sp.on i{color:var(--on)}
[data-accent] .pill,[data-accent] .navlinks a.active,[data-accent] .u3lead div{background:color-mix(in srgb,var(--gold) 14%,transparent)}
#u3tb{position:fixed;left:16px;bottom:16px;z-index:300;width:46px;height:46px;border-radius:50%;border:2px solid var(--gold);background:var(--black);color:var(--gold-bright);font-size:20px;cursor:pointer;box-shadow:var(--shadow)}
#u3tp{position:fixed;left:16px;bottom:72px;z-index:300;width:250px;display:none}#u3tp.open{display:block}
#u3tp h4{font-size:13px;margin:10px 0 6px}.u3row{display:flex;gap:6px;flex-wrap:wrap}
.u3sw{width:30px;height:30px;border-radius:50%;border:2px solid var(--border);cursor:pointer;padding:0}.u3sw.on{outline:3px solid var(--text);outline-offset:2px}
.u3md{flex:1;padding:7px 4px;border-radius:8px;border:1px solid var(--border);background:var(--surface-2);color:var(--text);cursor:pointer;font-size:12px}.u3md.on{border-color:var(--gold);background:var(--gold);color:var(--on,#171004);font-weight:700}
.u3lg{width:96px;height:96px;border-radius:20px;border:2px solid var(--gold);background:var(--surface-2) center/cover no-repeat;display:flex;align-items:center;justify-content:center;font-weight:800;color:var(--gold)}
/* ===== CLIENT PORTAL 3.0 ===== */
.u3hd{display:flex;align-items:center;justify-content:space-between;gap:14px;flex-wrap:wrap;background:linear-gradient(135deg,#0b0a07,#1c1809);border:1px solid var(--gold);border-radius:16px;padding:14px 18px;margin-bottom:18px;color:#f3ecd9;box-shadow:var(--shadow)}
.u3hd .l{display:flex;align-items:center;gap:12px}.u3hd .t{font-family:var(--font-head);color:var(--gold-bright);font-weight:800;letter-spacing:.6px;font-size:15px}
.u3hd small{display:block;color:#c9bd9f;font-size:12px}.u3hd .w{font-family:var(--font-head);font-size:20px;color:#fff}
.u3tm{font-variant-numeric:tabular-nums;font-size:26px;font-weight:700;color:var(--gold-bright);letter-spacing:2px;text-align:center;line-height:1}
.u3hd .r{display:flex;align-items:center;gap:8px}.u3hd .icon-btn{position:relative;color:#f3ecd9}
.u3av{width:40px;height:40px;border-radius:50%;background:linear-gradient(135deg,var(--gold),#7a5a10);color:#120d03;font-weight:800;display:flex;align-items:center;justify-content:center;overflow:hidden;border:2px solid var(--gold-bright);cursor:pointer}.u3av img{width:100%;height:100%;object-fit:cover}
.u3st{display:flex;align-items:center;gap:0;margin:12px 0 4px;overflow-x:auto}.u3sp{flex:1;min-width:84px;text-align:center;font-size:11px;position:relative;color:var(--text-dim)}
.u3sp i{display:block;width:22px;height:22px;border-radius:50%;margin:0 auto 4px;background:var(--surface-2);border:2px solid var(--border);line-height:18px;font-style:normal;font-size:11px}
.u3sp.on i{background:var(--gold);border-color:var(--gold);color:#171004}.u3sp.on{color:var(--text);font-weight:700}
.u3sp:not(:last-child)::after{content:"";position:absolute;top:10px;left:calc(50% + 14px);width:calc(100% - 28px);height:2px;background:var(--border)}.u3sp.on:not(:last-child)::after{background:var(--gold)}
.u3n{padding:12px 0;border-bottom:1px solid var(--border);display:flex;gap:10px;font-size:14px}.u3n b.nw{color:var(--gold);font-size:11px}
.u3lead{display:flex;gap:14px;flex-wrap:wrap;justify-content:center;margin-top:10px}.u3lead div{border:1px solid var(--gold);border-radius:12px;padding:10px 16px;background:rgba(212,175,55,.08);font-size:13px;text-align:left}.u3lead b{display:block;font-family:var(--font-head);font-size:15px;color:var(--gold)}
.u3mic{background:var(--black);color:var(--gold-bright);border:1px solid var(--gold);border-radius:8px;cursor:pointer;padding:0 10px}.u3mic.on{background:var(--gold);color:#120d03}
/* ===== STYLEZ 3.0 ===== */
.es-side{background:linear-gradient(180deg,#0d0b05,#17130a)!important}
.kpi{transition:.2s}.kpi:hover{transform:translateY(-2px);border-color:var(--gold)}
.card{border-top:2px solid var(--gold)}
.u3clock{font-size:12px;font-weight:600;color:var(--gold);padding:6px 12px;border:1px solid var(--border);border-radius:999px;white-space:nowrap}
.ent.u3c{grid-template-columns:64px 1fr}
.u3c .es-side{padding-left:6px;padding-right:6px;overflow:hidden}.u3c .es-side .es-item,.u3c .brand,.u3c .es-h{font-size:0}
.u3c .es-side .es-item>span,.u3c .brand .mark{font-size:16px}.u3c .es-sub,.u3c .es-user>div{display:none}
.u3k{display:grid;grid-template-columns:repeat(5,minmax(200px,1fr));gap:12px;overflow-x:auto;padding-bottom:8px}
.u3col{background:var(--surface-2);border:1px solid var(--border);border-radius:12px;padding:10px;min-height:160px}
.u3col h4{font-size:13px;margin:0 0 8px;display:flex;justify-content:space-between}
.u3o{background:var(--surface);border:1px solid var(--border);border-left:3px solid var(--gold);border-radius:10px;padding:10px;margin-bottom:8px;font-size:13px}
.u3o select{padding:5px;font-size:12px;margin:6px 0}.u3o .btn{margin:2px 2px 0 0}
.u3chat{max-height:380px;overflow-y:auto;display:flex;flex-direction:column;gap:8px;margin-bottom:12px}
.u3m{padding:10px 14px;border-radius:12px;max-width:85%;font-size:14px;line-height:1.5;white-space:pre-wrap}
.u3m.ai{background:var(--surface-2);border:1px solid var(--border)}.u3m.me{background:var(--gold);color:#171004;align-self:flex-end}
.u3chips{display:flex;gap:6px;flex-wrap:wrap;margin-bottom:10px}
</style>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
</head>
<body>

<nav class="topnav">
  <div class="topnav-inner">
    <div class="brand" data-nav="home"><div class="mark">ST</div> STYLEZ TECHNOLOGIES</div>
    <div class="navlinks">
      <a href="#home" data-nav="home">Home</a>
      <a href="#services" data-nav="home">Services</a>
      <a href="#portal" data-nav="portal">Client Portal</a>
      <a href="#staff" data-nav="staff">Staff Portal</a>
      <a href="#admin" data-nav="admin">Admin Portal</a>
    </div>
    <div class="nav-right">
      <button class="icon-btn" id="themeToggle" title="Toggle theme">🌓</button>
      <button class="icon-btn cart-badge" id="cartBtn" title="Cart"><span>🛒</span><span class="cart-count hidden" id="cartCount">0</span></button>
    </div>
  </div>
</nav>

<!-- ============ HOME PAGE ============ -->
<div class="page active" id="page-home">
  <div class="wrap">
    <section class="hero">
      <span class="pill">New updates live · v3.0 · Estimator, Charts &amp; Filters</span>
      <h1 style="margin-top:14px;">Digital growth, built in <span>gold-standard</span> craftsmanship.</h1>
      <p>Stylez Technologies designs websites, configures software, and runs the marketing engine behind ambitious brands. Sign up as a client, get a live quote, and chat with our AI concierge in seconds.</p>
      <div class="hero-actions">
        <a class="btn" href="#portal" data-nav="portal">Enter Client Portal</a>
        <a class="btn secondary" href="#services">View Services &amp; Pricing</a>
      </div>
      <div class="stats-strip">
        <div><b id="statClients">—</b><span>Registered Clients</span></div>
        <div><b>6</b><span>Core Services</span></div>
        <div><b id="statOrders">—</b><span>Orders Placed</span></div>
        <div><b>24/7</b><span>AI Concierge</span></div>
      </div>
    </section>

    <div class="section-title" id="services">
      <h2>Products &amp; Services</h2>
      <span class="muted">Sign in to the Client Portal to add items to your cart</span>
    </div>
    <div class="chips"></div>
    <div class="grid grid-3" id="homeProductGrid"></div>

    <div class="section-title">
      <h2>Why Stylez Technologies</h2>
    </div>
    <div class="grid grid-4">
      <div class="card"><div class="product-emoji">⚡</div><h3>Fast Delivery</h3><p>Lean process, senior builders, launch-ready timelines.</p></div>
      <div class="card"><div class="product-emoji">🛡️</div><h3>Reliable Support</h3><p>Direct messaging with your dedicated account team.</p></div>
      <div class="card"><div class="product-emoji">📈</div><h3>Marketing-First</h3><p>Every build ships with growth and conversion in mind.</p></div>
      <div class="card"><div class="product-emoji">🤝</div><h3>Transparent Pricing</h3><p>No hidden fees — estimate your project with our calculator.</p></div>
    </div>

    <div class="section-title"><h2>What Clients Say</h2></div>
    <div class="grid grid-3">
      <div class="card testi"><p>“Our new site launched in under two weeks and enquiries doubled.”</p><b>Amina K.</b> <span class="muted">· Retail founder</span></div>
      <div class="card testi"><p>“Stylez connected our CRM and billing tools perfectly. Zero downtime.”</p><b>David M.</b> <span class="muted">· Operations lead</span></div>
      <div class="card testi"><p>“The monthly marketing reports are clear, and the results speak for themselves.”</p><b>Grace N.</b> <span class="muted">· Agency owner</span></div>
    </div>

    <div class="site-footer"><div class="brandline">STYLEZ TECHNOLOGIES</div><small>© <span id="yr1"></span> Stylez Technologies. Gold-standard digital craftsmanship.</small></div>
  </div>
</div>

<!-- ============ CLIENT PORTAL ============ -->
<div class="page" id="page-portal">
  <div class="wrap">

    <!-- AUTH VIEW -->
    <div id="portalAuth" class="auth-wrap">
      <div class="tab-switch">
        <button id="tabLoginBtn" class="active">Log In</button>
        <button id="tabSignupBtn">Sign Up</button>
      </div>
      <div class="card" id="loginCard">
        <h3>Welcome back</h3>
        <p>Log in to view your dashboard, cart and messages.</p>
        <div class="field"><label>Email</label><input type="email" id="loginEmail" placeholder="you@company.com"></div>
        <div class="field"><label>Password</label><input type="password" id="loginPassword" placeholder="••••••••"></div>
        <button class="btn" style="width:100%" id="loginSubmit">Log In</button>
        <p class="muted" id="loginMsg" style="margin-top:10px;"></p>
      </div>
      <div class="card hidden" id="signupCard">
        <h3>Create your account</h3>
        <p>Join Stylez Technologies to request services and track your projects.</p>
        <div class="field"><label>Full Name</label><input type="text" id="suName" placeholder="Jane Doe"></div>
        <div class="field"><label>Email</label><input type="email" id="suEmail" placeholder="you@company.com"></div>
        <div class="field"><label>Company (optional)</label><input type="text" id="suCompany" placeholder="Acme Inc."></div>
        <div class="field"><label>Password</label><input type="password" id="suPassword" placeholder="Create a password"></div>
        <button class="btn" style="width:100%" id="signupSubmit">Create Account</button>
        <p class="muted" id="signupMsg" style="margin-top:10px;"></p>
      </div>
    </div>

    <!-- CLIENT DASHBOARD -->
    <div id="portalDash" class="hidden">
      <div class="welcome-banner">
        <div>
          <h2 id="clientWelcome">Welcome!</h2>
          <p id="clientSub">Here's what's happening with your account today.</p>
        </div>
        <button class="btn dark" id="logoutBtn">Log Out</button>
      </div>

      <div class="portal-shell">
        <div class="side-menu">
          <button data-tab="overview" class="active">🏠 Overview</button>
          <button data-tab="services">🛍️ Services &amp; Cart</button>
          <button data-tab="orders">🧾 My Orders</button>
          <button data-tab="calculator">🧮 Calculator</button>
          <button data-tab="messages">💬 Messages</button>
          <button data-tab="delivery">📍 Delivery Map</button>
          <button data-tab="profile">⚙️ Profile Settings</button>
          <button data-tab="projects">📌 My Projects</button>
          <button data-tab="tickets">🎧 Support</button>
          <button data-tab="appts">📅 Appointments</button>
          <button data-tab="invs">🧾 My Invoices</button>
        </div>

        <div>
          <div class="tabview active" data-tabview="overview">
            <div class="card promo">
              <div><span class="pill">New products</span><h3 style="margin-top:10px;">Watch what's new at Stylez</h3><p>Our latest services in a 12-second preview. Sound on for the full effect.</p><button class="btn small" id="promoBtn">▶ Play with sound</button></div>
              <canvas id="promoCv" width="480" height="270" style="width:100%;border-radius:10px;border:1px solid var(--gold);"></canvas>
            </div>
            <div class="grid grid-3">
              <div class="card"><span class="tag">Account</span><h3 style="margin-top:8px;" id="ovName">—</h3><p id="ovEmail">—</p></div>
              <div class="card"><span class="tag">Cart</span><h3 style="margin-top:8px;" id="ovCartCount">0 items</h3><p>Ready when you are — add services from the catalog.</p></div>
              <div class="card"><span class="tag">Orders</span><h3 style="margin-top:8px;" id="ovOrderCount">0 orders</h3><p>Total spent: <b id="ovSpent">$0</b></p></div>
            </div>
            <div class="divider"></div>
            <div class="card">
              <h3>Quick Actions</h3>
              <div style="display:flex;gap:10px;flex-wrap:wrap;margin-top:10px;">
                <button class="btn small" data-jump="services">Browse Services</button>
                <button class="btn small secondary" data-jump="calculator">Estimate a Project</button>
                <button class="btn small ghost" data-jump="messages">Message Support</button>
              </div>
            </div>
          </div>

          <div class="tabview" data-tabview="services">
            <div class="flexrow"><h3 style="margin:0;">Our Services</h3><span class="muted">Prices in USD</span></div>
            <div style="margin:14px 0;"><input type="text" id="pfSearch" placeholder="🔍 Search services…" style="max-width:280px;"></div>
            <div class="chips"></div>
            <div class="grid grid-3" id="portalProductGrid"></div>
          </div>

          <div class="tabview" data-tabview="orders">
            <h3>Order History</h3>
            <div id="clientOrdersWrap"><p class="muted">No orders yet — items you purchase will appear here.</p></div>
          </div>

          <div class="tabview" data-tabview="calculator">
            <h3>Quick Calculator</h3>
            <p class="muted">Crunch numbers for budgets and estimates.</p>
            <div class="grid grid-2" style="align-items:start;"><div class="calc-box" id="calcClient"></div><div class="card" id="estimator"></div></div>
          </div>

          <div class="tabview" data-tabview="projects"><div id="cl-projects"></div></div>
          <div class="tabview" data-tabview="tickets"><div id="cl-tickets"></div></div>
          <div class="tabview" data-tabview="appts"><div id="cl-appts"></div></div>
          <div class="tabview" data-tabview="invs"><div id="cl-invs"></div></div>
          <div class="tabview" data-tabview="delivery">
            <h3>Delivery &amp; GPS</h3>
            <p class="muted">Choose where we collect from and where we deliver to.</p>
            <div class="grid grid-2">
              <div class="card">
                <div class="field"><label>From</label><select id="dlFrom"></select></div>
                <div class="field"><label>To</label><select id="dlTo"></select></div>
                <div style="display:flex;gap:8px;flex-wrap:wrap;margin-bottom:12px;"><button class="btn small secondary" id="dlGps">📡 Use my GPS</button><button class="btn small secondary" id="dlLive">🎯 Start live tracking</button><button class="btn small secondary" id="dlSim">▶ Simulate trip</button><button class="btn small secondary" id="dlSat">🛰️ Satellite on/off</button></div>
                <div id="dlInfo" class="muted"></div>
                <a class="btn small" id="dlOpen" target="_blank" rel="noopener" href="#" style="margin-top:12px;">Turn-by-turn in Google Maps</a> <a class="btn small secondary" id="dlSatLink" target="_blank" rel="noopener" href="#" style="margin-top:12px;">🛰️ Real satellite imagery</a>
              </div>
              <div class="card"><div id="dlMap"></div></div>
            </div>
          </div>

          <div class="tabview" data-tabview="profile">
            <h3>Profile Settings</h3>
            <div class="card" style="max-width:480px;">
              <div class="field"><label>Full Name</label><input type="text" id="profName"></div>
              <div class="field"><label>Email</label><input type="email" id="profEmail" disabled></div>
              <div class="field"><label>Company</label><input type="text" id="profCompany"></div>
              <div class="field"><label>Phone</label><input type="tel" id="profPhone" placeholder="+256 ..."></div>
              <div class="field"><label>New Password (optional)</label><input type="password" id="profPass" placeholder="Leave blank to keep current"></div>
              <button class="btn" id="profSave" style="width:100%;">Save Changes</button>
              <p class="muted" id="profMsg" style="margin-top:10px;"></p>
            </div>
          </div>

          <div class="tabview" data-tabview="messages">
            <h3>Message Support</h3>
            <p class="muted">Chat directly with the Stylez Technologies team.</p>
            <div class="chat-box">
              <div class="chat-msgs" id="clientChatMsgs"></div>
              <div class="chat-input">
                <input type="text" id="clientChatInput" placeholder="Type a message...">
                <button class="btn small" id="clientChatSend">Send</button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
    <div class="site-footer"><div class="brandline">STYLEZ TECHNOLOGIES</div><small>© <span id="yr2"></span> Stylez Technologies. Gold-standard digital craftsmanship.</small></div>
  </div>
</div>

<!-- ============ ADMIN PORTAL ============ -->
<div class="page" id="page-admin">
  <div class="wrap">

    <div id="adminAuth" class="auth-wrap">
      <div class="card">
        <h3>Admin Sign In</h3>
        <p>Restricted access — Stylez Technologies staff only.</p>
        <div class="field"><label>Username</label><input type="text" id="adminUser" placeholder="admin"></div>
        <div class="field"><label>Password</label><input type="password" id="adminPass" placeholder="••••••••"></div>
        <button class="btn" style="width:100%" id="adminLoginBtn">Enter Dashboard</button>
        <p class="muted" id="adminMsg" style="margin-top:10px;">Authorised administrators only.</p>
      </div>
    </div>

    <div id="entAdmin" class="hidden"></div>
    <div id="adminDash" class="hidden">
      <div class="welcome-banner">
        <div>
          <h2>Marketing &amp; Operations Dashboard</h2>
          <p><span class="status-live">Live</span> &nbsp;·&nbsp; Real-time signups, orders and messages</p>
        </div>
        <button class="btn dark" id="adminLogoutBtn">Log Out</button>
      </div>

      <div class="portal-shell">
        <div class="side-menu">
          <button data-atab="marketing" class="active">📊 Marketing</button>
          <button data-atab="clients">👥 Clients</button>
          <button data-atab="orders">💳 Orders &amp; Payments</button>
          <button data-atab="messages">💬 Messages</button>
          <button data-atab="staff">👷 Staff</button>
          <button data-atab="account">🏦 Company Account</button>
        </div>

        <div>
          <div class="tabview active" data-atabview="marketing">
            <div class="grid grid-4">
              <div class="card"><span class="tag">Total Signups</span><h2 id="mkClients" style="margin-top:8px;">0</h2></div>
              <div class="card"><span class="tag">Total Orders</span><h2 id="mkOrders" style="margin-top:8px;">0</h2></div>
              <div class="card"><span class="tag">Revenue</span><h2 id="mkRevenue" style="margin-top:8px;">$0</h2></div>
              <div class="card"><span class="tag">Messages</span><h2 id="mkMessages" style="margin-top:8px;">0</h2></div>
            </div>
            <div class="grid grid-2" style="margin-top:20px;"><div class="card"><h3>Signups · Last 7 Days</h3><div id="mkChartSignups"></div></div><div class="card"><h3>Revenue by Service</h3><div id="mkChartRevenue"></div></div></div>
            <div class="card" style="margin-top:20px;"><h3>Project Progress</h3><div id="mkProject"></div></div>
            <div class="card" style="margin-top:20px;"><h3>Sales Growth · Last 14 Days</h3><div id="mkChartGrowth"></div></div>
            <div class="section-title"><h3 style="margin:0;">Newest Signups</h3></div>
            <div class="card"><div id="mkSignupList"><p class="muted">Waiting for signups…</p></div></div>
          </div>

          <div class="tabview" data-atabview="clients">
            <h3>All Registered Clients</h3>
            <div class="card">
              <table>
                <thead><tr><th>Name</th><th>Email</th><th>Company</th><th>Joined</th></tr></thead>
                <tbody id="clientsTableBody"><tr><td colspan="4" class="muted">No clients yet.</td></tr></tbody>
              </table>
            </div>
          </div>

          <div class="tabview" data-atabview="orders">
            <h3>Orders &amp; Payments</h3>
            <div class="card">
              <table>
                <thead><tr><th>Client</th><th>Items</th><th>Total</th><th>Assigned to</th><th>Progress</th></tr></thead>
                <tbody id="ordersTableBody"><tr><td colspan="5" class="muted">No orders yet.</td></tr></tbody>
              </table>
            </div>
          </div>

          <div class="tabview" data-atabview="staff">
            <h3>Staff Approvals &amp; Performance</h3>
            <div class="card"><h4>Pending approval</h4><div id="stPending"></div></div>
            <div class="card" style="margin-top:20px;"><h4>Roster, effort &amp; salary</h4><p class="muted">Suggested salary = $200 base + 10% of delivered sales + $2 per code snippet. Effort score = 10 per delivered order + 3 per active order + 2 per snippet.</p>
              <div style="overflow-x:auto"><table><thead><tr><th>Staff</th><th>Languages</th><th>Delivered</th><th>Sales</th><th>Snippets</th><th>Effort</th><th>Salary</th></tr></thead><tbody id="stRoster"></tbody></table></div></div>
          </div>

          <div class="tabview" data-atabview="account">
            <h3>Company Account</h3>
            <div class="grid grid-3">
              <div class="card"><span class="tag">Available Balance</span><h2 id="acBalance" style="margin-top:8px;color:var(--gold);">$0</h2></div>
              <div class="card"><span class="tag">Total Sales</span><h2 id="acSales" style="margin-top:8px;">$0</h2></div>
              <div class="card"><span class="tag">Total Withdrawn</span><h2 id="acWithdrawn" style="margin-top:8px;">$0</h2></div>
            </div>
            <div class="card" style="margin-top:20px;max-width:480px;">
              <h3>Withdraw Funds</h3>
              <div class="field"><label>Amount (USD)</label><input type="number" id="wdAmount" min="1" placeholder="0.00"></div>
              <div class="field"><label>Destination (bank or mobile money)</label><input type="text" id="wdDest" placeholder="e.g. Mobile Money 07xx xxx xxx"></div>
              <button class="btn" id="wdBtn" style="width:100%;">Withdraw</button>
              <p class="muted" id="wdMsg" style="margin-top:10px;">Demo withdrawal — records the transaction; no real money moves.</p>
            </div>
            <div class="card" style="margin-top:20px;"><h3>Withdrawal History</h3>
              <table><thead><tr><th>Date</th><th>Destination</th><th>Amount</th></tr></thead><tbody id="wdBody"><tr><td colspan="3" class="muted">No withdrawals yet.</td></tr></tbody></table>
            </div>
          </div>

          <div class="tabview" data-atabview="messages">
            <h3>Client Conversations</h3>
            <div class="grid grid-2">
              <div class="card"><div class="thread-list" id="adminThreadList"><p class="muted">No conversations yet.</p></div></div>
              <div class="card">
                <div class="chat-box" style="height:420px;">
                  <div class="chat-msgs" id="adminChatMsgs"><p class="muted" style="padding:10px;">Select a conversation.</p></div>
                  <div class="chat-input">
                    <input type="text" id="adminChatInput" placeholder="Reply as Stylez Support..." disabled>
                    <button class="btn small" id="adminChatSend" disabled>Send</button>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
    <div class="site-footer"><div class="brandline">STYLEZ TECHNOLOGIES</div><small>© <span id="yr3"></span> Stylez Technologies. Gold-standard digital craftsmanship.</small></div>
  </div>
</div>

<!-- ============ STAFF PORTAL ============ -->
<div class="page" id="page-staff">
  <div class="wrap">
    <div id="staffAuth" class="auth-wrap">
      <div class="tab-switch"><button id="stTabLogin" class="active">Staff Log In</button><button id="stTabSignup">Staff Sign Up</button></div>
      <div class="card" id="stLoginCard">
        <h3>Staff sign in</h3><p>Approved Stylez Technologies team members only.</p>
        <div class="field"><label>Email</label><input type="email" id="stLoginEmail"></div>
        <div class="field"><label>Password</label><input type="password" id="stLoginPass"></div>
        <button class="btn" style="width:100%" id="stLoginBtn">Log In</button>
        <p class="muted" id="stLoginMsg" style="margin-top:10px;"></p>
      </div>
      <div class="card hidden" id="stSignupCard">
        <h3>Join the team</h3><p>An administrator must approve your application before you can log in.</p>
        <div class="field"><label>Full Name</label><input type="text" id="stName"></div>
        <div class="field"><label>Email</label><input type="email" id="stEmail"></div>
        <div class="field"><label>Password</label><input type="password" id="stPass"></div>
        <div class="grid grid-2"><div class="field"><label>Gender</label><select id="stGender"><option value="">Select…</option><option>Male</option><option>Female</option><option>Other</option><option>Prefer not to say</option></select></div>
        <div class="field"><label>Date of Birth</label><input type="date" id="stDob"></div></div>
        <label>Coding languages you know</label>
        <div class="langs" id="stLangs"></div>
        <button class="btn" style="width:100%" id="stSignupBtn">Submit Application</button>
        <p class="muted" id="stSignupMsg" style="margin-top:10px;"></p>
      </div>
    </div>

    <div id="entStaff" class="hidden"></div>
    <div id="staffDash" class="hidden">
      <div class="welcome-banner"><div><h2 id="stWelcome"></h2><p id="stSub"></p></div><button class="btn dark" id="stLogout">Log Out</button></div>
      <div class="portal-shell">
        <div class="side-menu">
          <button data-stab="orders" class="active">📦 My Orders</button>
          <button data-stab="code">💻 Coding Panel</button>
          <button data-stab="sales">📈 My Sales</button>
          <button data-stab="profile">🪪 My Profile</button>
        </div>
        <div>
          <div class="tabview active" data-stabview="orders">
            <h3>Orders assigned to you</h3>
            <div class="card"><table><thead><tr><th>Order</th><th>Client</th><th>Items</th><th>Value</th><th>Status</th></tr></thead><tbody id="stOrdersBody"></tbody></table></div>
          </div>
          <div class="tabview" data-stabview="code">
            <h3>Coding Panel</h3>
            <div class="card">
              <div class="grid grid-2"><div class="field"><label>Language</label><select id="cdLang"></select></div><div class="field"><label>Order (optional)</label><select id="cdOrder"></select></div></div>
              <textarea id="cdCode" rows="12" spellcheck="false" style="font-family:monospace;" placeholder="// write the code for the requested service"></textarea>
              <div style="display:flex;gap:10px;margin:12px 0;"><button class="btn small" id="cdRun">▶ Run</button><button class="btn small secondary" id="cdSave">Save to order</button></div>
              <pre id="cdOut" style="background:#000;color:var(--gold-bright);padding:12px;border-radius:10px;min-height:60px;white-space:pre-wrap;margin:0;">Output appears here. Run works for JavaScript; other languages can be saved.</pre>
            </div>
          </div>
          <div class="tabview" data-stabview="sales">
            <h3>Sales accomplished</h3>
            <div class="card"><h4>Delivered order value · last 7 days</h4><div id="stChart"></div><p class="muted" id="stTotals"></p></div>
          </div>
          <div class="tabview" data-stabview="profile">
            <h3>Staff Profile</h3>
            <div class="card" style="max-width:520px;" id="stProfile"></div>
          </div>
        </div>
      </div>
    </div>
    <div class="site-footer"><div class="brandline">STYLEZ TECHNOLOGIES</div><small>© Stylez Technologies. Gold-standard digital craftsmanship.</small></div>
  </div>
</div>

<!-- ============ CART DRAWER ============ -->
<div class="overlay" id="overlay"></div>
<div class="cart-drawer" id="cartDrawer">
  <div class="cart-head"><h3 style="margin:0;">Your Cart</h3><button class="icon-btn" id="closeCart">✕</button></div>
  <div class="cart-items" id="cartItemsWrap"><p class="muted">Your cart is empty.</p></div>
  <div class="cart-foot">
    <div class="flexrow"><span class="muted">Subtotal</span><b id="cartSubtotal">$0</b></div>
    <button class="btn" style="width:100%;margin-top:12px;" id="checkoutBtn">Proceed to Payment</button>
  </div>
</div>

<!-- ============ PAYMENT MODAL ============ -->
<div class="modal-back" id="payModal">
  <div class="modal-box">
    <h3>Secure Checkout</h3>
    <p class="muted">Demo payment — no real charge is made.</p>
    <div id="payFormWrap">
      <div class="field"><label>Name on Card</label><input type="text" id="payName" placeholder="Jane Doe"></div>
      <div class="field"><label>Card Number</label><input type="text" id="payCard" placeholder="4242 4242 4242 4242" maxlength="19"></div>
      <div class="grid grid-2">
        <div class="field"><label>Expiry</label><input type="text" id="payExp" placeholder="MM/YY" maxlength="5"></div>
        <div class="field"><label>CVV</label><input type="text" id="payCvv" placeholder="123" maxlength="4"></div>
      </div>
      <div class="flexrow" style="margin:14px 0;"><span class="muted">Total Due</span><b id="payTotal">$0</b></div>
      <p class="muted" id="payMsg"></p>
      <div style="display:flex;gap:10px;">
        <button class="btn secondary" id="payCancel" style="flex:1;">Cancel</button>
        <button class="btn" id="paySubmit" style="flex:1;">Pay Now</button>
      </div>
    </div>
    <div id="paySuccessWrap" class="hidden" style="text-align:center;">
      <div style="font-size:44px;">🎉</div>
      <h3>Payment Successful</h3>
      <p>Your order <b id="successOrderId"></b> has been placed. Our team will reach out shortly.</p>
      <button class="btn" id="payDone" style="width:100%;">Done</button>
    </div>
  </div>
</div>

<!-- ============ AI ASSISTANT ============ -->
<button class="ai-fab" id="aiFab" title="Chat with our AI">🤖</button>
<div class="ai-panel" id="aiPanel">
  <div class="ai-head"><b>Stylez AI Concierge</b><button class="icon-btn" id="aiClose" style="color:#e9ddb9;">✕</button></div>
  <div class="chat-msgs" id="aiMsgs" style="flex:1;"></div>
  <div class="typing hidden" id="aiTyping">Stylez AI is typing…</div>
  <div class="chat-input">
    <input type="text" id="aiInput" placeholder="Ask about pricing, services...">
    <button class="btn small" id="aiSend">Send</button>
  </div>
</div>

<div id="splash"><div class="brand" style="color:#d4af37;font-size:26px;"><div class="mark">ST</div> STYLEZ TECHNOLOGIES</div><div class="spin"></div></div>

<div class="page" id="page-404"><div class="wrap" style="text-align:center;padding:90px 20px;">
  <div style="font-size:90px;font-family:var(--font-head);color:var(--gold);font-weight:800;">404</div>
  <h2>Page not found</h2><p>The page you are looking for doesn't exist or was moved.</p>
  <a class="btn" href="#home" data-nav="home">Back to home</a>
</div></div>

<div class="card notif" id="notif"></div>

<div class="aifull" id="aiFull">
  <div style="display:grid;gap:14px;align-content:start;">
    <div class="ai-c" style="display:flex;align-items:center;gap:10px;font-size:20px;font-weight:700;"><span style="font-size:26px;">🤖</span> AI Assistant <span style="width:10px;height:10px;border-radius:50%;background:#2f7bff;"></span></div>
    <div class="ai-c ai-nav">
      <button data-ainav="chat" class="on">💬 Chat</button>
      <button data-ainav="dash">🗂️ Dashboard</button>
      <button data-ainav="tasks">✅ Tasks</button>
      <button data-ainav="cal">📅 Calendar</button>
      <button data-ainav="notes">📝 Notes</button>
      <button data-ainav="int">🔗 Integrations</button>
      <button data-ainav="set">⚙️ Settings</button>
      <div style="display:flex;justify-content:space-between;align-items:center;padding:14px;margin-top:20px;color:#cfd9ff;">Dark Mode <button class="ai-round" data-ainav="theme" style="width:46px;height:26px;border-radius:99px;font-size:12px;">●</button></div>
      <div style="display:flex;gap:12px;align-items:center;padding:14px;border-top:1px solid rgba(255,255,255,.08);"><span class="av" id="aiAv">ST</span><div><b id="aiUser">Guest</b><br><span style="color:#8fa6e8;font-size:13px;">Premium Plan</span></div></div>
    </div>
  </div>

  <div class="ai-c" style="display:flex;flex-direction:column;min-height:80vh;">
    <div style="display:flex;justify-content:space-between;"><div><p class="ai-hello" id="aiHello"></p><p class="ai-hello">How can I help you today?</p></div><button class="ai-round dim" id="aiXClose" title="Close">✕</button></div>
    <div class="ai-stage">
      <div style="display:grid;gap:18px;">
        <button class="bub" data-ask="What are your website development prices?">What are your website prices?</button>
        <button class="bub" data-ask="Help me choose the right service for my business.">Help me choose a service</button>
      </div>
      <svg viewBox="0 0 220 260" class="robot"><defs><radialGradient id="rg" cx=".5" cy=".4" r=".7"><stop offset="0" stop-color="#fff"/><stop offset="1" stop-color="#8fa6e8"/></radialGradient><radialGradient id="rglow" cx=".5" cy=".5" r=".5"><stop offset="0" stop-color="#2563eb" stop-opacity=".55"/><stop offset="1" stop-color="#2563eb" stop-opacity="0"/></radialGradient></defs><circle cx="110" cy="125" r="108" fill="url(#rglow)"/><circle cx="110" cy="118" r="92" fill="none" stroke="#2f5fe0" stroke-opacity=".6"/><rect x="30" y="95" width="16" height="50" rx="8" fill="#5b7fe0"/><rect x="174" y="95" width="16" height="50" rx="8" fill="#5b7fe0"/><rect x="42" y="40" width="136" height="120" rx="58" fill="url(#rg)"/><rect x="58" y="62" width="104" height="72" rx="34" fill="#07102a"/><circle cx="88" cy="96" r="12" fill="#2f7bff"/><circle cx="132" cy="96" r="12" fill="#2f7bff"/><path d="M98 116 Q110 126 122 116" stroke="#2f7bff" stroke-width="4" fill="none" stroke-linecap="round"/><path d="M60 250 Q60 178 110 170 Q160 178 160 250Z" fill="url(#rg)"/><circle cx="110" cy="208" r="20" fill="#0b1e5b" stroke="#2f7bff" stroke-width="4"/><circle cx="110" cy="208" r="8" fill="#5ea0ff"/></svg>
      <div style="display:grid;gap:18px;">
        <button class="bub" data-ask="Give me an estimate for a website plus SEO and branding.">Estimate my project cost</button>
        <button class="bub" data-ask="What discounts do you currently offer?">What discounts do you offer?</button>
      </div>
    </div>
    <div class="ai-log" id="aiLog"></div>
    <div id="aiNotes" class="hidden" style="margin:16px 0;"><textarea id="aiNoteTx" rows="9" placeholder="Your private notes (saved in this browser)…" style="background:#050b1f;color:#fff;border-color:#2a4fb8;"></textarea></div>
    <div style="margin-top:auto;">
      <div class="ai-in"><button class="ai-round dim" id="aiMic" title="Speak">🎤</button><input type="text" id="aiFullIn" placeholder="Type your message here..."><button class="ai-round" id="aiFullSend">➤</button></div>
      <div style="display:flex;gap:10px;flex-wrap:wrap;justify-content:center;margin-top:16px;">
        <button class="ai-pill" data-pill="search">🔍 Smart Search</button><button class="ai-pill" data-pill="image">🖼️ Generate Image</button><button class="ai-pill" data-pill="brain">💡 Brainstorm</button><button class="ai-pill" data-pill="more">⋯ More</button>
      </div>
    </div>
  </div>

  <div style="display:grid;gap:16px;align-content:start;" id="aiRight">
    <div class="ai-c"><div style="display:flex;justify-content:space-between;margin-bottom:14px;"><b style="font-size:18px;">Integrations</b><a href="#" style="color:#4f8bff;text-decoration:none;" data-ainav="int">View all</a></div>
      <div class="ai-int">
        <a href="https://slack.com" target="_blank" rel="noopener"><i style="background:#1c2a4a;">#</i>Slack</a>
        <a href="https://web.whatsapp.com" target="_blank" rel="noopener"><i style="background:#25d366;">💬</i>WhatsApp</a>
        <a href="https://mail.google.com" target="_blank" rel="noopener"><i style="background:#fff;color:#d93025;">M</i>Gmail</a>
        <a href="https://notion.so" target="_blank" rel="noopener"><i style="background:#fff;color:#111;">N</i>Notion</a>
        <a href="https://twitter.com" target="_blank" rel="noopener"><i style="background:#1d9bf0;">🐦</i>Twitter</a>
        <a href="https://instagram.com" target="_blank" rel="noopener"><i style="background:linear-gradient(135deg,#f9a03f,#d6249f,#515bd4);">📸</i>Instagram</a>
        <a href="https://linkedin.com" target="_blank" rel="noopener"><i style="background:#0a66c2;">in</i>Linkedin</a>
        <a href="#" data-ask="How can I connect my tools to Stylez Technologies?"><i style="background:#101c3d;">+</i>Add New</a>
      </div></div>
    <div class="ai-c"><div style="display:flex;justify-content:space-between;"><b style="font-size:18px;">Today's Tasks</b><a href="#" style="color:#4f8bff;text-decoration:none;" data-ainav="tasks">View all</a></div>
      <div id="aiTasks" style="margin-top:8px;"><div class="ai-task"><i></i><span style="flex:1">Review project estimate</span><span style="color:#8fa6e8">10:00 AM</span></div><div class="ai-task"><i></i><span style="flex:1">Reply to support messages</span><span style="color:#8fa6e8">01:00 PM</span></div><div class="ai-task done"><i></i><span style="flex:1">Approve invoice</span><span style="color:#8fa6e8">03:30 PM</span></div></div></div>
    <div class="ai-c"><b style="font-size:18px;">Productivity</b>
      <div style="display:flex;align-items:center;gap:16px;margin-top:10px;"><svg viewBox="0 0 200 200" style="width:130px;flex:none;"><circle cx="100" cy="100" r="88" fill="none" stroke="#12244f" stroke-width="12"/><circle id="aiRing" cx="100" cy="100" r="88" fill="none" stroke="#5ea0ff" stroke-width="12" stroke-linecap="round" stroke-dasharray="0 553" transform="rotate(-90 100 100)"/><text id="aiPct" x="100" y="112" text-anchor="middle" font-size="40" fill="#fff" font-weight="700">0%</text></svg>
      <div style="font-size:13px;color:#a9b9e8;line-height:1.9;">Orders Delivered<br><b style="color:#fff;font-size:20px;" id="aiS1">0</b><br>Open Projects<br><b style="color:#fff;font-size:20px;" id="aiS2">0</b><br>Support Tickets<br><b style="color:#fff;font-size:20px;" id="aiS3">0</b></div></div></div>
  </div>
</div>

<div class="toast" id="toast"></div>

<script>
/* ============================================================
   STYLEZ TECHNOLOGIES — dashboard app
   ============================================================ */
document.getElementById('yr1').textContent = document.getElementById('yr2').textContent = document.getElementById('yr3').textContent = new Date().getFullYear();

/* ---------- THEME ---------- */
(function(){
  const saved = localStorage.getItem('stylez_theme');
  if(saved) document.documentElement.setAttribute('data-theme', saved);
  document.getElementById('themeToggle').addEventListener('click', ()=>{
    const cur = document.documentElement.getAttribute('data-theme');
    const next = cur === 'dark' ? 'light' : (cur === 'light' ? '' : 'dark');
    if(next){ document.documentElement.setAttribute('data-theme', next); localStorage.setItem('stylez_theme', next); }
    else { document.documentElement.removeAttribute('data-theme'); localStorage.removeItem('stylez_theme'); }
  });
})();

function toast(msg){
  const t = document.getElementById('toast');
  t.textContent = msg; t.classList.add('show');
  clearTimeout(t._h); t._h = setTimeout(()=>t.classList.remove('show'), 2600);
}

/* ---------- PRODUCT CATALOG ---------- */
const PRODUCTS = [
  {id:'web-starter', cat:'Website Development', name:'Starter Website', price:499, unit:'one-time', emoji:'🌐', desc:'Up to 5 pages, mobile-responsive, contact form.'},
  {id:'web-business', cat:'Website Development', name:'Business Website', price:1299, unit:'one-time', emoji:'💼', desc:'Up to 15 pages, CMS, SEO-ready structure.'},
  {id:'web-ecom', cat:'Website Development', name:'E-Commerce Website', price:2499, unit:'one-time', emoji:'🛍️', desc:'Full online store with payments & inventory.'},
  {id:'sw-basic', cat:'Software Configuration', name:'Basic Software Setup', price:199, unit:'one-time', emoji:'⚙️', desc:'Install & configure tools for your team.'},
  {id:'sw-integration', cat:'Software Configuration', name:'System Integration', price:799, unit:'one-time', emoji:'🔗', desc:'Connect your apps, CRMs and data flows.'},
  {id:'sw-custom', cat:'Software Configuration', name:'Custom Configuration', price:1499, unit:'starting at', emoji:'🧩', desc:'Bespoke software setup for complex needs.'},
  {id:'mkt-seo', cat:'Digital Marketing', name:'SEO Starter Package', price:299, unit:'per month', emoji:'📈', desc:'On-page SEO, keyword strategy, reporting.'},
  {id:'mkt-full', cat:'Digital Marketing', name:'Full Digital Marketing', price:699, unit:'per month', emoji:'🚀', desc:'SEO + social + paid ads managed end-to-end.'},
  {id:'app-mobile', cat:'App Development', name:'Mobile App Development', price:3499, unit:'starting at', emoji:'📱', desc:'iOS & Android native or cross-platform apps.'},
  {id:'brand-design', cat:'Branding', name:'Branding & Graphic Design', price:349, unit:'one-time', emoji:'🎨', desc:'Logo, brand kit, and visual identity.'},
  {id:'support-plan', cat:'Support', name:'Maintenance & Support', price:149, unit:'per month', emoji:'🛠️', desc:'Ongoing updates, monitoring & support.'},
  {id:'web-custom', cat:'Website Development', name:'Custom Web App', price:4999, unit:'starting at', emoji:'💻', desc:'Fully custom web application, built to spec.'}
];
PRODUCTS.forEach(p=>{ p.orig = p.price; p.price = Math.max(1, p.price - 10); });
function fmt(n){ return '$' + n.toLocaleString('en-US'); }
const IMG_COL = {'Website Development':['#f0cd5f','#6b4e0a'],'Software Configuration':['#d4af37','#1a1405'],'Digital Marketing':['#e8c04a','#3a2d08'],'App Development':['#c9962f','#0d0a02'],'Branding':['#f0cd5f','#4a3608'],'Support':['#b8860b','#111008']};
function imgFor(p){
  const c = IMG_COL[p.cat] || ['#d4af37','#111'];
  const svg = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 200"><defs><linearGradient id="g" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="${c[1]}"/><stop offset="1" stop-color="#000"/></linearGradient></defs><rect width="400" height="200" fill="url(#g)"/><circle cx="330" cy="40" r="90" fill="${c[0]}" opacity=".18"/><circle cx="60" cy="190" r="70" fill="${c[0]}" opacity=".12"/><text x="200" y="120" font-size="70" text-anchor="middle">${p.emoji}</text><text x="200" y="172" font-size="16" text-anchor="middle" fill="${c[0]}" font-family="Georgia,serif" font-weight="bold">${p.name.replace(/&/g,'&amp;').toUpperCase()}</text></svg>`;
  return 'data:image/svg+xml;utf8,' + encodeURIComponent(svg);
}
function productCardHTML(p, withCart){
  return `<div class="card product-card">
    <img class="product-img" src="${imgFor(p)}" alt="${p.name}"><span class="pill off">$10 off</span>
    <span class="tag">${p.cat}</span>
    <h3>${p.name}</h3>
    <p>${p.desc}</p>
    <div class="product-price">${fmt(p.price)} <s class="muted" style="font-size:14px;">${fmt(p.orig)}</s> <small>${p.unit}</small></div>
    <div class="product-foot">
      ${withCart ? `<button class="btn small" data-add="${p.id}" style="width:100%;">Add to Cart</button>` : `<button class="btn small secondary" data-jump="portal" style="width:100%;">Sign in to order</button>`}
    </div>
  </div>`;
}
let pfCat = 'All', pfQ = '';
const CATS = ['All', ...new Set(PRODUCTS.map(p=>p.cat))];
function renderProducts(){
  const list = PRODUCTS.filter(p=>(pfCat==='All'||p.cat===pfCat) && (!pfQ || (p.name+' '+p.desc+' '+p.cat).toLowerCase().includes(pfQ)));
  const empty = '<p class="muted">No services match your search.</p>';
  document.getElementById('homeProductGrid').innerHTML = list.map(p=>productCardHTML(p,false)).join('') || empty;
  document.getElementById('portalProductGrid').innerHTML = list.map(p=>productCardHTML(p,true)).join('') || empty;
  document.querySelectorAll('.chips').forEach(c=>{ c.innerHTML = CATS.map(x=>`<button class="chip ${x===pfCat?'active':''}" data-cat="${x}">${x}</button>`).join(''); });
  document.querySelectorAll('#homeProductGrid [data-jump="portal"]').forEach(b=>b.addEventListener('click', ()=>navTo('portal')));
}
document.body.addEventListener('click', e=>{ const c = e.target.closest('[data-cat]'); if(c){ pfCat = c.dataset.cat; renderProducts(); } });
document.getElementById('pfSearch').addEventListener('input', e=>{ pfQ = e.target.value.toLowerCase(); renderProducts(); });
renderProducts();

/* ---------- NAV ---------- */
function navTo(id){
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  document.getElementById('page-'+id).classList.add('active');
  document.querySelectorAll('.navlinks a').forEach(a=>a.classList.toggle('active', a.dataset.nav===id));
  window.scrollTo({top:0,behavior:'smooth'});
  location.hash = id === 'home' ? '' : id;
}
document.querySelectorAll('[data-nav]').forEach(el=>{
  el.addEventListener('click', (e)=>{ e.preventDefault(); navTo(el.dataset.nav); });
});
window.addEventListener('hashchange', ()=>{
  const h = location.hash.replace('#','') || 'home';
  if(['home','portal','admin','staff'].includes(h)) navTo(h); else if(h && h!=='services') show404();
});
(function initHash(){ const h = location.hash.replace('#',''); if(['portal','admin','staff'].includes(h)) navTo(h); else if(h && h!=='services') show404(); })();

/* ---------- CAPABILITIES ---------- */
let dbNS = null, sampleNS = null, capReady = (async ()=>{
  try{ dbNS = await claude.use('db'); }catch(e){ dbNS = null; }
  if(!dbNS){ dbNS = makeLocalDb(); }
  try{ sampleNS = await claude.use('sample'); }catch(e){ sampleNS = null; }
})();

/* Local fallback database (browser storage) used when the shared DB is unavailable */
function makeLocalDb(){
  const KEY = 'stylez_localdb';
  const load = ()=>{ try{ return JSON.parse(localStorage.getItem(KEY)||'{}'); }catch(e){ return {}; } };
  const save = d=>{ try{ localStorage.setItem(KEY, JSON.stringify(d)); }catch(e){} };
  const listeners = [];
  const notify = ()=>listeners.slice().forEach(f=>f());
  window.addEventListener('storage', e=>{ if(e.key===KEY) notify(); });
  const mkDoc = (id,data)=>({id, exists:true, data:()=>data});
  function query(name, filters, lim){
    function run(){
      const col = load()[name] || {};
      let docs = Object.keys(col).map(id=>mkDoc(id,col[id])).filter(d=>filters.every(([f,v])=>d.data()[f]===v));
      if(lim) docs = docs.slice(0,lim);
      return {docs, empty: docs.length===0};
    }
    return {
      where(f,op,v){ return query(name, filters.concat([[f,v]]), lim); },
      limit(n){ return query(name, filters, n); },
      orderBy(){ return this; },
      async get(){ return run(); },
      onSnapshot(cb){ const fire = ()=>cb(run()); listeners.push(fire); setTimeout(fire,0); return ()=>{ const i = listeners.indexOf(fire); if(i>-1) listeners.splice(i,1); }; }
    };
  }
  function docRef(n,id){
    return {
      id,
      async get(){ const c = load()[n]||{}; return c[id] ? mkDoc(id,c[id]) : {exists:false, data:()=>null}; },
      async set(data){ const d = load(); d[n] = d[n]||{}; d[n][id] = data; save(d); notify(); }
    };
  }
  return {
    collection(name){
      const q = query(name, [], 0);
      q.add = async (data)=>{ const d = load(); d[name] = d[name]||{}; const id = uid('doc'); d[name][id] = data; save(d); notify(); return {id}; };
      q.doc = (id)=>docRef(name,id);
      return q;
    },
    doc(path){ const [n,id] = path.split('/'); return docRef(n,id); }
  };
}

/* ---------- LOCAL STATE ---------- */
let currentClient = null; // {id,name,email,company}
let cart = [];
const unsubs = [];
function clearSubs(){ unsubs.forEach(u=>{ try{u();}catch(e){} }); unsubs.length = 0; }

function uid(prefix){ return prefix + '_' + Date.now().toString(36) + Math.random().toString(36).slice(2,8); }

function loadCart(){
  if(!currentClient) { cart = []; return; }
  try{ cart = JSON.parse(localStorage.getItem('stylez_cart_'+currentClient.id) || '[]'); }catch(e){ cart = []; }
}
function saveCart(){
  if(!currentClient) return;
  localStorage.setItem('stylez_cart_'+currentClient.id, JSON.stringify(cart));
}

/* ---------- AUTH: SIGNUP / LOGIN (client) ---------- */
document.getElementById('tabLoginBtn').addEventListener('click', ()=>{
  document.getElementById('tabLoginBtn').classList.add('active');
  document.getElementById('tabSignupBtn').classList.remove('active');
  document.getElementById('loginCard').classList.remove('hidden');
  document.getElementById('signupCard').classList.add('hidden');
});
document.getElementById('tabSignupBtn').addEventListener('click', ()=>{
  document.getElementById('tabSignupBtn').classList.add('active');
  document.getElementById('tabLoginBtn').classList.remove('active');
  document.getElementById('signupCard').classList.remove('hidden');
  document.getElementById('loginCard').classList.add('hidden');
});

document.getElementById('signupSubmit').addEventListener('click', async ()=>{
  const name = document.getElementById('suName').value.trim();
  const email = document.getElementById('suEmail').value.trim().toLowerCase();
  const company = document.getElementById('suCompany').value.trim();
  const password = document.getElementById('suPassword').value;
  const msg = document.getElementById('signupMsg');
  if(!name || !email || !password){ msg.textContent = 'Please fill in name, email and password.'; msg.style.color='var(--danger)'; return; }
  msg.textContent = 'Creating your account…'; msg.style.color='';
  await capReady;
  if(!dbNS){ msg.textContent = 'Signup requires this artifact to be opened inside your Claude organization.'; msg.style.color='var(--danger)'; return; }
  try{
    const existing = await dbNS.collection('clients').where('email','==',email).limit(1).get();
    if(!existing.empty){ msg.textContent = 'An account with this email already exists — please log in.'; msg.style.color='var(--danger)'; return; }
    const ref = await dbNS.collection('clients').add({ name, email, company, password, joinedAt: new Date().toISOString() });
    const client = { id: ref.id, name, email, company };
    localStorage.setItem('stylez_uid', client.id);
    localStorage.setItem('stylez_uname', name);
    localStorage.setItem('stylez_uemail', email);
    setClient(client);
    toast('Welcome to Stylez Technologies, '+name.split(' ')[0]+'!');
  }catch(e){
    msg.textContent = 'Something went wrong creating your account. Please try again.'; msg.style.color='var(--danger)';
  }
});

document.getElementById('loginSubmit').addEventListener('click', async ()=>{
  const email = document.getElementById('loginEmail').value.trim().toLowerCase();
  const password = document.getElementById('loginPassword').value;
  const msg = document.getElementById('loginMsg');
  if(!email || !password){ msg.textContent = 'Enter your email and password.'; msg.style.color='var(--danger)'; return; }
  msg.textContent = 'Signing in…'; msg.style.color='';
  await capReady;
  if(!dbNS){ msg.textContent = 'Login requires this artifact to be opened inside your Claude organization.'; msg.style.color='var(--danger)'; return; }
  try{
    const q = await dbNS.collection('clients').where('email','==',email).limit(5).get();
    let found = null;
    q.docs.forEach(d=>{ const data = d.data(); if(data.password === password) found = {id:d.id, ...data}; });
    if(!found){ msg.textContent = 'Incorrect email or password.'; msg.style.color='var(--danger)'; return; }
    localStorage.setItem('stylez_uid', found.id);
    localStorage.setItem('stylez_uname', found.name);
    localStorage.setItem('stylez_uemail', found.email);
    setClient({id:found.id, name:found.name, email:found.email, company:found.company});
    toast('Welcome back, '+found.name.split(' ')[0]+'!');
  }catch(e){
    msg.textContent = 'Something went wrong. Please try again.'; msg.style.color='var(--danger)';
  }
});

document.getElementById('logoutBtn').addEventListener('click', ()=>{
  localStorage.removeItem('stylez_uid'); localStorage.removeItem('stylez_uname'); localStorage.removeItem('stylez_uemail');
  currentClient = null; clearSubs();
  document.getElementById('portalDash').classList.add('hidden');
  document.getElementById('portalAuth').classList.remove('hidden');
  updateCartUI();
  toast('You have been logged out.');
});

function setClient(client){
  currentClient = client;
  document.getElementById('portalAuth').classList.add('hidden');
  document.getElementById('portalDash').classList.remove('hidden');
  document.getElementById('clientWelcome').textContent = greet() + ', ' + client.name.split(' ')[0] + '! 👋';
  document.getElementById('clientSub').textContent = client.company ? client.company+' · '+client.email : client.email;
  document.getElementById('ovName').textContent = client.name;
  document.getElementById('ovEmail').textContent = client.email;
  loadCart();
  updateCartUI();
  subscribeClientOrders();
  subscribeClientMessages();
  aiGreetClient();
}

/* auto-restore session */
(async function restoreSession(){
  await capReady;
  const savedId = localStorage.getItem('stylez_uid');
  if(savedId && dbNS){
    try{
      const snap = await dbNS.doc('clients/'+savedId).get();
      if(snap.exists){ const d = snap.data(); setClient({id:savedId, name:d.name, email:d.email, company:d.company}); }
    }catch(e){}
  }
})();

/* ---------- CART ---------- */
function updateCartUI(){
  const count = cart.reduce((a,c)=>a+c.qty,0);
  const cc = document.getElementById('cartCount');
  if(count>0){ cc.textContent = count; cc.classList.remove('hidden'); } else cc.classList.add('hidden');
  const wrap = document.getElementById('cartItemsWrap');
  if(cart.length===0){ wrap.innerHTML = '<p class="muted">Your cart is empty.</p>'; }
  else{
    wrap.innerHTML = cart.map(ci=>{
      const p = PRODUCTS.find(x=>x.id===ci.id);
      return `<div class="cart-item">
        <div>
          <b>${p.name}</b><br><span class="muted">${fmt(p.price)} ${p.unit}</span>
          <div class="qty-ctrl">
            <button data-dec="${p.id}">−</button><span>${ci.qty}</span><button data-inc="${p.id}">+</button>
            <button data-rm="${p.id}" style="margin-left:8px;color:var(--danger);border-color:var(--danger);">Remove</button>
          </div>
        </div>
        <b>${fmt(p.price*ci.qty)}</b>
      </div>`;
    }).join('');
  }
  const subtotal = cart.reduce((a,c)=>{ const p = PRODUCTS.find(x=>x.id===c.id); return a + p.price*c.qty; },0);
  document.getElementById('cartSubtotal').textContent = fmt(subtotal);
  document.getElementById('checkoutBtn').disabled = cart.length===0;
  if(currentClient){
    document.getElementById('ovCartCount').textContent = count + (count===1?' item':' items');
  }
  saveCart();
}
document.body.addEventListener('click', (e)=>{
  const add = e.target.closest('[data-add]');
  if(add){
    if(!currentClient){ navTo('portal'); toast('Please log in to add items to your cart.'); return; }
    const id = add.dataset.add;
    const existing = cart.find(c=>c.id===id);
    if(existing) existing.qty++; else cart.push({id, qty:1});
    updateCartUI();
    toast('Added to cart!');
    return;
  }
  const inc = e.target.closest('[data-inc]'); if(inc){ cart.find(c=>c.id===inc.dataset.inc).qty++; updateCartUI(); return; }
  const dec = e.target.closest('[data-dec]'); if(dec){ const it = cart.find(c=>c.id===dec.dataset.dec); it.qty = Math.max(1,it.qty-1); updateCartUI(); return; }
  const rm = e.target.closest('[data-rm]'); if(rm){ cart = cart.filter(c=>c.id!==rm.dataset.rm); updateCartUI(); return; }
  const jump = e.target.closest('[data-jump]'); if(jump && jump.dataset.jump !== 'portal'){
    navTo('portal');
    if(currentClient) setTimeout(()=>switchTab(jump.dataset.jump),50);
  }
});

document.getElementById('cartBtn').addEventListener('click', ()=>{ document.getElementById('cartDrawer').classList.add('open'); document.getElementById('overlay').classList.add('open'); });
document.getElementById('closeCart').addEventListener('click', closeCart);
document.getElementById('overlay').addEventListener('click', closeCart);
function closeCart(){ document.getElementById('cartDrawer').classList.remove('open'); document.getElementById('overlay').classList.remove('open'); }

/* ---------- CHECKOUT / PAYMENT (simulated) ---------- */
document.getElementById('checkoutBtn').addEventListener('click', ()=>{
  if(!currentClient){ toast('Please log in first.'); return; }
  const subtotal = cart.reduce((a,c)=>{ const p = PRODUCTS.find(x=>x.id===c.id); return a + p.price*c.qty; },0);
  document.getElementById('payTotal').textContent = fmt(subtotal);
  document.getElementById('payFormWrap').classList.remove('hidden');
  document.getElementById('paySuccessWrap').classList.add('hidden');
  document.getElementById('payMsg').textContent = '';
  document.getElementById('payModal').classList.add('open');
});
document.getElementById('payCancel').addEventListener('click', ()=>document.getElementById('payModal').classList.remove('open'));
document.getElementById('payCard').addEventListener('input', (e)=>{
  e.target.value = e.target.value.replace(/\D/g,'').slice(0,16).replace(/(.{4})/g,'$1 ').trim();
});
document.getElementById('payExp').addEventListener('input', (e)=>{
  let v = e.target.value.replace(/\D/g,'').slice(0,4);
  if(v.length>2) v = v.slice(0,2)+'/'+v.slice(2);
  e.target.value = v;
});
document.getElementById('paySubmit').addEventListener('click', async ()=>{
  const name = document.getElementById('payName').value.trim();
  const card = document.getElementById('payCard').value.replace(/\s/g,'');
  const exp = document.getElementById('payExp').value.trim();
  const cvv = document.getElementById('payCvv').value.trim();
  const msg = document.getElementById('payMsg');
  if(!name || card.length<15 || !/^\d{2}\/\d{2}$/.test(exp) || cvv.length<3){
    msg.textContent = 'Please fill in valid payment details.'; msg.style.color='var(--danger)'; return;
  }
  msg.style.color=''; msg.textContent = 'Processing payment…';
  document.getElementById('paySubmit').disabled = true;
  await new Promise(r=>setTimeout(r,1400));
  const items = cart.map(c=>{ const p = PRODUCTS.find(x=>x.id===c.id); return {id:p.id, name:p.name, price:p.price, qty:c.qty}; });
  const total = items.reduce((a,i)=>a+i.price*i.qty,0);
  const orderId = uid('ORD').toUpperCase();
  await capReady;
  try{
    if(dbNS){
      await dbNS.collection('orders').doc(orderId).set({
        clientId: currentClient.id, clientName: currentClient.name, clientEmail: currentClient.email,
        items, total, status:'Paid', createdAt: new Date().toISOString()
      });
    }
  }catch(e){}
  cart = []; updateCartUI();
  document.getElementById('payFormWrap').classList.add('hidden');
  document.getElementById('paySuccessWrap').classList.remove('hidden');
  document.getElementById('successOrderId').textContent = '#'+orderId;
  document.getElementById('paySubmit').disabled = false;
});
document.getElementById('payDone').addEventListener('click', ()=>{ document.getElementById('payModal').classList.remove('open'); closeCart(); });

/* ---------- CLIENT SIDE TABS ---------- */
document.querySelectorAll('.side-menu button[data-tab]').forEach(btn=>{
  btn.addEventListener('click', ()=>switchTab(btn.dataset.tab));
});
function switchTab(name){
  document.querySelectorAll('.side-menu button[data-tab]').forEach(b=>b.classList.toggle('active', b.dataset.tab===name));
  document.querySelectorAll('#portalDash .tabview').forEach(v=>v.classList.toggle('active', v.dataset.tabview===name));
  if(name==='calculator'){ if(!calcClientBuilt){ buildCalculator('calcClient'); calcClientBuilt = true; } buildEstimator(); }
  if(name==='delivery') buildDelivery();
  if(name==='profile') fillProfile();
}

/* ---------- CLIENT ORDERS ---------- */
function subscribeClientOrders(){
  if(!dbNS || !currentClient) return;
  const un = dbNS.collection('orders').where('clientId','==',currentClient.id).onSnapshot(snap=>{
    const docs = snap.docs.slice().sort((a,b)=> (b.data().createdAt||'').localeCompare(a.data().createdAt||''));
    document.getElementById('ovOrderCount').textContent = docs.length + (docs.length===1?' order':' orders');
    const spent = docs.reduce((a,d)=>a+(d.data().total||0),0);
    document.getElementById('ovSpent').textContent = fmt(spent);
    const wrap = document.getElementById('clientOrdersWrap');
    if(docs.length===0){ wrap.innerHTML = '<p class="muted">No orders yet — items you purchase will appear here.</p>'; return; }
    wrap.innerHTML = `<div class="card"><table><thead><tr><th>Order</th><th>Items</th><th>Total</th><th>Status</th><th>Date</th></tr></thead><tbody>` +
      docs.map(d=>{ const o = d.data(); return `<tr><td>#${d.id}</td><td>${o.items.map(i=>i.name+' ×'+i.qty).join(', ')}</td><td>${fmt(o.total)}</td><td>${o.status}</td><td>${new Date(o.createdAt).toLocaleDateString()}</td></tr>`; }).join('') +
      `</tbody></table></div>`;
  }, ()=>{});
  unsubs.push(un);
}

/* ---------- CLIENT <-> SUPPORT MESSAGES ---------- */
function subscribeClientMessages(){
  if(!dbNS || !currentClient) return;
  const un = dbNS.collection('messages').where('clientId','==',currentClient.id).onSnapshot(snap=>{
    const docs = snap.docs.slice().sort((a,b)=> (a.data().createdAt||'').localeCompare(b.data().createdAt||''));
    const wrap = document.getElementById('clientChatMsgs');
    if(docs.length===0){ wrap.innerHTML = '<p class="muted" style="padding:10px;">Say hello to the Stylez Technologies team!</p>'; return; }
    wrap.innerHTML = docs.map(d=>{ const m = d.data(); const mine = m.sender==='client';
      return `<div class="msg ${mine?'me':'them'}">${escapeHtml(m.text)}<small>${mine?'You':'Stylez Support'} · ${new Date(m.createdAt).toLocaleTimeString([], {hour:'2-digit',minute:'2-digit'})}</small></div>`; }).join('');
    wrap.scrollTop = wrap.scrollHeight;
  }, ()=>{});
  unsubs.push(un);
}
document.getElementById('clientChatSend').addEventListener('click', sendClientMsg);
document.getElementById('clientChatInput').addEventListener('keydown', (e)=>{ if(e.key==='Enter') sendClientMsg(); });
async function sendClientMsg(){
  const input = document.getElementById('clientChatInput');
  const text = input.value.trim();
  if(!text || !currentClient) return;
  input.value = '';
  await capReady;
  if(!dbNS){ toast('Messaging needs to be opened inside your organization.'); return; }
  try{
    await dbNS.collection('messages').add({ clientId: currentClient.id, clientName: currentClient.name, sender:'client', text, createdAt: new Date().toISOString() });
  }catch(e){ toast('Message failed to send.'); }
}

/* ---------- ADMIN ---------- */
document.getElementById('adminLoginBtn').addEventListener('click', async ()=>{
  const u = document.getElementById('adminUser').value.trim();
  const p = document.getElementById('adminPass').value;
  const msg = document.getElementById('adminMsg');
  const pwOk = u==='admin' && await adminPwOk(p);
  if(pwOk && await adminGate()){
    document.getElementById('adminAuth').classList.add('hidden');
    document.getElementById('adminDash').classList.remove('hidden');
    sessionStorage.setItem('stylez_admin','1');
    subscribeAdminData();
    toast('Welcome to the Admin Dashboard.');
  } else { msg.textContent = msg.dataset.lock ? msg.dataset.lock : (pwOk ? 'Verification failed.' : 'Invalid admin credentials.'); msg.style.color='var(--danger)'; }
});
document.getElementById('adminLogoutBtn').addEventListener('click', ()=>{
  sessionStorage.removeItem('stylez_admin');
  document.getElementById('adminDash').classList.add('hidden');
  document.getElementById('adminAuth').classList.remove('hidden');
});
(function restoreAdmin(){ if(sessionStorage.getItem('stylez_admin')==='1'){ document.getElementById('adminAuth').classList.add('hidden'); document.getElementById('adminDash').classList.remove('hidden'); capReady.then(subscribeAdminData); } })();

document.querySelectorAll('.side-menu button[data-atab]').forEach(btn=>{
  btn.addEventListener('click', ()=>{
    document.querySelectorAll('.side-menu button[data-atab]').forEach(b=>b.classList.toggle('active', b===btn));
    document.querySelectorAll('#adminDash .tabview').forEach(v=>v.classList.toggle('active', v.dataset.atabview===btn.dataset.atab));
  });
});

let adminMsgsAll = [];
let activeThreadId = null;
function subscribeAdminData(){
  if(!dbNS) { toast('Live data requires this artifact to be opened inside your organization.'); return; }
  const un1 = dbNS.collection('clients').onSnapshot(snap=>{
    const docs = snap.docs.slice().sort((a,b)=> (b.data().joinedAt||'').localeCompare(a.data().joinedAt||''));
    document.getElementById('statClients').textContent = docs.length;
    document.getElementById('mkClients').textContent = docs.length;
    renderSignupChart(docs);
    const list = document.getElementById('mkSignupList');
    list.innerHTML = docs.length===0 ? '<p class="muted">Waiting for signups…</p>' : docs.slice(0,8).map(d=>{ const c=d.data();
      return `<div class="flexrow" style="padding:9px 0;border-bottom:1px solid var(--border);"><div><b>${escapeHtml(c.name)}</b><br><span class="muted">${escapeHtml(c.email)}</span></div><span class="tag">${new Date(c.joinedAt).toLocaleDateString()}</span></div>`; }).join('');
    const tbody = document.getElementById('clientsTableBody');
    tbody.innerHTML = docs.length===0 ? '<tr><td colspan="4" class="muted">No clients yet.</td></tr>' : docs.map(d=>{ const c=d.data();
      return `<tr><td>${escapeHtml(c.name)}</td><td>${escapeHtml(c.email)}</td><td>${escapeHtml(c.company||'—')}</td><td>${new Date(c.joinedAt).toLocaleDateString()}</td></tr>`; }).join('');
  }, ()=>{});
  unsubs.push(un1);

  const un2 = dbNS.collection('orders').onSnapshot(snap=>{
    const docs = snap.docs.slice().sort((a,b)=> (b.data().createdAt||'').localeCompare(a.data().createdAt||''));
    document.getElementById('statOrders').textContent = docs.length;
    document.getElementById('mkOrders').textContent = docs.length;
    const revenue = docs.reduce((a,d)=>a+(d.data().total||0),0);
    document.getElementById('mkRevenue').textContent = fmt(revenue);
    renderRevenueChart(docs); totalRevenue = revenue; renderSalesGrowth(docs); updateBalance();
    ordersCache = docs; setTimeout(renderAdminOrders, 0); notifyNewOrders(docs);
    const tbody = document.getElementById('ordersTableBody');
    tbody.innerHTML = docs.length===0 ? '<tr><td colspan="5" class="muted">No orders yet.</td></tr>' : docs.map(d=>{ const o=d.data();
      return `<tr><td>${escapeHtml(o.clientName)}</td><td>${o.items.map(i=>i.name+' ×'+i.qty).join(', ')}</td><td>${fmt(o.total)}</td><td>${o.status}</td><td>${new Date(o.createdAt).toLocaleDateString()}</td></tr>`; }).join('');
  }, ()=>{});
  unsubs.push(un2);

  const un3 = dbNS.collection('messages').onSnapshot(snap=>{
    adminMsgsAll = snap.docs.map(d=>({id:d.id, ...d.data()}));
    document.getElementById('mkMessages').textContent = adminMsgsAll.length;
    renderAdminThreads();
  }, ()=>{});
  unsubs.push(un3);

  const un4 = dbNS.collection('withdrawals').onSnapshot(snap=>{
    const docs = snap.docs.slice().sort((a,b)=> (b.data().createdAt||'').localeCompare(a.data().createdAt||''));
    totalWithdrawn = docs.reduce((a,d)=>a+(d.data().amount||0),0);
    updateBalance();
    document.getElementById('wdBody').innerHTML = docs.length===0 ? '<tr><td colspan="3" class="muted">No withdrawals yet.</td></tr>' : docs.map(d=>{ const w = d.data(); return `<tr><td>${new Date(w.createdAt).toLocaleString()}</td><td>${escapeHtml(w.dest||'')}</td><td>${fmt(w.amount)}</td></tr>`; }).join('');
  }, ()=>{});
  unsubs.push(un4);

  unsubs.push(dbNS.collection('staff').onSnapshot(snap=>{ staffList = snap.docs.map(d=>Object.assign({id:d.id}, d.data())); renderStaffAdmin(); renderAdminOrders(); }, ()=>{}));
  unsubs.push(dbNS.collection('snippets').onSnapshot(snap=>{ snipCache = snap.docs.map(d=>d.data()); renderStaffAdmin(); }, ()=>{}));
}

function renderAdminThreads(){
  const byClient = {};
  adminMsgsAll.forEach(m=>{ (byClient[m.clientId] = byClient[m.clientId] || []).push(m); });
  const list = document.getElementById('adminThreadList');
  const ids = Object.keys(byClient);
  if(ids.length===0){ list.innerHTML = '<p class="muted">No conversations yet.</p>'; return; }
  list.innerHTML = ids.map(cid=>{
    const msgs = byClient[cid].slice().sort((a,b)=>a.createdAt.localeCompare(b.createdAt));
    const last = msgs[msgs.length-1];
    return `<div class="thread-item ${cid===activeThreadId?'active':''}" data-thread="${cid}"><b>${escapeHtml(last.clientName)}</b><span>${escapeHtml(last.text.slice(0,40))}</span></div>`;
  }).join('');
  list.querySelectorAll('[data-thread]').forEach(el=>el.addEventListener('click', ()=>openThread(el.dataset.thread)));
  if(activeThreadId) openThread(activeThreadId);
}
function openThread(cid){
  activeThreadId = cid;
  document.querySelectorAll('#adminThreadList .thread-item').forEach(el=>el.classList.toggle('active', el.dataset.thread===cid));
  const msgs = adminMsgsAll.filter(m=>m.clientId===cid).sort((a,b)=>a.createdAt.localeCompare(b.createdAt));
  const wrap = document.getElementById('adminChatMsgs');
  wrap.innerHTML = msgs.map(m=>{ const mine = m.sender==='admin';
    return `<div class="msg ${mine?'me':'them'}">${escapeHtml(m.text)}<small>${mine?'Stylez Support':escapeHtml(m.clientName)} · ${new Date(m.createdAt).toLocaleTimeString([],{hour:'2-digit',minute:'2-digit'})}</small></div>`; }).join('');
  wrap.scrollTop = wrap.scrollHeight;
  document.getElementById('adminChatInput').disabled = false;
  document.getElementById('adminChatSend').disabled = false;
}
document.getElementById('adminChatSend').addEventListener('click', sendAdminMsg);
document.getElementById('adminChatInput').addEventListener('keydown', (e)=>{ if(e.key==='Enter') sendAdminMsg(); });
async function sendAdminMsg(){
  const input = document.getElementById('adminChatInput');
  const text = input.value.trim();
  if(!text || !activeThreadId || !dbNS) return;
  input.value = '';
  const clientName = (adminMsgsAll.find(m=>m.clientId===activeThreadId) || {}).clientName || 'Client';
  try{
    await dbNS.collection('messages').add({ clientId: activeThreadId, clientName, sender:'admin', text, createdAt: new Date().toISOString() });
  }catch(e){ toast('Message failed to send.'); }
}

let totalRevenue = 0, totalWithdrawn = 0;
function updateBalance(){
  const set = (id,v)=>{ const e = document.getElementById(id); if(e) e.textContent = fmt(v); };
  set('acBalance', totalRevenue - totalWithdrawn); set('acSales', totalRevenue); set('acWithdrawn', totalWithdrawn);
}
document.getElementById('wdBtn').addEventListener('click', async ()=>{
  const amt = parseFloat(document.getElementById('wdAmount').value);
  const dest = document.getElementById('wdDest').value.trim();
  const msg = document.getElementById('wdMsg');
  msg.style.color = 'var(--danger)';
  if(!(amt>0)){ msg.textContent = 'Enter a valid amount.'; return; }
  if(!dest){ msg.textContent = 'Enter a destination account.'; return; }
  if(amt > totalRevenue - totalWithdrawn){ msg.textContent = 'Insufficient balance.'; return; }
  try{
    await dbNS.collection('withdrawals').add({ amount: amt, dest, createdAt: new Date().toISOString() });
    document.getElementById('wdAmount').value = ''; document.getElementById('wdDest').value = '';
    msg.style.color = 'var(--success)'; msg.textContent = 'Withdrawal of ' + fmt(amt) + ' recorded.';
  }catch(e){ msg.textContent = 'Withdrawal failed. Try again.'; }
});
function renderSalesGrowth(docs){
  const el = document.getElementById('mkChartGrowth'); if(!el) return;
  const days = []; for(let i=13;i>=0;i--){ const d = new Date(); d.setDate(d.getDate()-i); days.push(d.toISOString().slice(0,10)); }
  const day = d=>(d.data().createdAt||'').slice(0,10);
  let run = docs.filter(d=>day(d)<days[0]).reduce((a,d)=>a+(d.data().total||0),0);
  const pts = days.map(k=>{ run += docs.filter(d=>day(d)===k).reduce((a,d)=>a+(d.data().total||0),0); return run; });
  const max = Math.max(1, ...pts), W = 600, H = 180;
  const xy = pts.map((v,i)=>[20+i*(W-40)/13, H-20-(v/max)*(H-44)]);
  const line = xy.map(p=>p.join(',')).join(' ');
  el.innerHTML = `<svg viewBox="0 0 ${W} ${H}" style="width:100%;height:auto"><polygon points="20,${H-20} ${line} ${W-20},${H-20}" fill="rgba(212,175,55,.18)"/><polyline points="${line}" fill="none" stroke="var(--gold)" stroke-width="3"/>${xy.map(p=>`<circle cx="${p[0]}" cy="${p[1]}" r="3.5" fill="var(--gold-bright)"/>`).join('')}<text x="20" y="14" font-size="12" fill="var(--text-dim)">Cumulative sales: ${fmt(pts[pts.length-1])}</text></svg><div class="flexrow muted"><span>${days[0].slice(5)}</span><span>${days[13].slice(5)}</span></div>`;
}

/* ---------- DELIVERY MAP + GPS ---------- */
const PLACES = [['Kampala CBD',0.3136,32.5811],['Entebbe',0.0512,32.4637],['Jinja',0.4244,33.2041],['Mukono',0.3533,32.7553],['Wakiso',0.4044,32.4594],['Masaka',-0.3136,31.7413],['Mbarara',-0.6072,30.6545],['Gulu',2.7746,32.2990]];
let gpsPos = null;
function buildDelivery(){
  const f = document.getElementById('dlFrom'), t = document.getElementById('dlTo');
  if(!f.options.length){
    const opts = PLACES.map((p,i)=>`<option value="${i}">${p[0]}</option>`).join('') + '<option value="gps">📡 My GPS location</option>';
    f.innerHTML = opts; t.innerHTML = opts; t.value = '1';
    f.onchange = t.onchange = drawRoute;
    document.getElementById('dlGps').onclick = ()=>{
      if(!navigator.geolocation){ toast('GPS is not supported here.'); return; }
      navigator.geolocation.getCurrentPosition(pos=>{ gpsPos = ['My location', pos.coords.latitude, pos.coords.longitude]; f.value = 'gps'; drawRoute(); toast('Location found!'); }, ()=>toast('GPS blocked — allow location access in your browser.'), {enableHighAccuracy:true, timeout:10000});
    };
  }
  drawRoute();
}
function placeCoord(v){ return v==='gps' ? gpsPos : PLACES[+v]; }
function hav(a,b){ const r = x=>x*Math.PI/180; const dLa = r(b[1]-a[1]), dLo = r(b[2]-a[2]); const h = Math.sin(dLa/2)**2 + Math.cos(r(a[1]))*Math.cos(r(b[1]))*Math.sin(dLo/2)**2; return 2*6371*Math.asin(Math.sqrt(h)); }
function drawRoute(){
  const a = placeCoord(document.getElementById('dlFrom').value), b = placeCoord(document.getElementById('dlTo').value);
  const info = document.getElementById('dlInfo'), map = document.getElementById('dlMap'), open = document.getElementById('dlOpen');
  if(!a || !b){ info.textContent = 'Tap "Use my GPS location" first to set your position.'; map.innerHTML = ''; return; }
  const km = hav(a,b)*1.3, mins = Math.round(km/45*60), fee = Math.round(3 + km*0.4);
  info.innerHTML = `<b>${a[0]} → ${b[0]}</b><br>Distance: ~${km.toFixed(1)} km · ETA: ~${mins} min<br>Estimated delivery fee: <b>${fmt(fee)}</b><br><span style="font-size:11px;">Schematic map. Use the button below for live street navigation.</span>`;
  open.href = `https://www.google.com/maps/dir/?api=1&origin=${a[1]},${a[2]}&destination=${b[1]},${b[2]}`;
  document.getElementById('dlSatLink').href = `https://www.google.com/maps/@${b[1]},${b[2]},15z/data=!3m1!1e3`;
  const all = PLACES.concat([a,b]), la = all.map(p=>p[1]), lo = all.map(p=>p[2]);
  const minLa = Math.min(...la), maxLa = Math.max(...la), minLo = Math.min(...lo), maxLo = Math.max(...lo);
  const X = p=>30+(p[2]-minLo)/((maxLo-minLo)||1)*360, Y = p=>310-(p[1]-minLa)/((maxLa-minLa)||1)*280;
  const dots = PLACES.map(p=>`<circle cx="${X(p)}" cy="${Y(p)}" r="4" fill="${satOn?'#f0cd5f':'var(--border)'}"/><text x="${X(p)+7}" y="${Y(p)+4}" font-size="10" fill="${satOn?'#f3ecd9':'var(--text-dim)'}">${p[0]}</text>`).join('');
  const grid = [1,2,3,4,5].map(i=>`<line x1="${i*70}" y1="0" x2="${i*70}" y2="340" stroke="var(--border)" stroke-width=".5"/><line x1="0" y1="${i*56}" x2="420" y2="${i*56}" stroke="var(--border)" stroke-width=".5"/>`).join('');
  map.innerHTML = `<svg viewBox="0 0 420 340" style="width:100%;height:auto;border-radius:10px;border:1px solid var(--border)">${satLayer()}${grid}${dots}<line x1="${X(a)}" y1="${Y(a)}" x2="${X(b)}" y2="${Y(b)}" stroke="var(--gold)" stroke-width="3" stroke-dasharray="8 5"/>${(watchId!==null||simIv)?`<circle cx="${X(a)}" cy="${Y(a)}" r="14" fill="var(--gold)" opacity=".3"><animate attributeName="r" values="9;24;9" dur="1.5s" repeatCount="indefinite"/></circle>`:''}<circle cx="${X(a)}" cy="${Y(a)}" r="9" fill="var(--gold)"/><text x="${X(a)}" y="${Y(a)+4}" font-size="11" text-anchor="middle" font-weight="bold" fill="#171004">A</text><circle cx="${X(b)}" cy="${Y(b)}" r="9" fill="var(--black)" stroke="var(--gold)" stroke-width="2"/><text x="${X(b)}" y="${Y(b)+4}" font-size="11" text-anchor="middle" font-weight="bold" fill="var(--gold-bright)">B</text></svg>`;
}

/* ---------- PROFILE SETTINGS ---------- */
function fillProfile(){
  if(!currentClient) return;
  document.getElementById('profName').value = currentClient.name || '';
  document.getElementById('profEmail').value = currentClient.email || '';
  document.getElementById('profCompany').value = currentClient.company || '';
  document.getElementById('profPhone').value = currentClient.phone || '';
  document.getElementById('profPass').value = '';
}
document.getElementById('profSave').addEventListener('click', async ()=>{
  const name = document.getElementById('profName').value.trim();
  const company = document.getElementById('profCompany').value.trim();
  const phone = document.getElementById('profPhone').value.trim();
  const pass = document.getElementById('profPass').value;
  const msg = document.getElementById('profMsg');
  msg.style.color = 'var(--danger)';
  if(!name){ msg.textContent = 'Name cannot be empty.'; return; }
  try{
    const ref = dbNS.collection('clients').doc(currentClient.id);
    const snap = await ref.get();
    const upd = Object.assign({}, snap.exists ? snap.data() : {}, {name, company, phone});
    if(pass) upd.password = pass;
    await ref.set(upd);
    Object.assign(currentClient, {name, company, phone});
    localStorage.setItem('stylez_uname', name);
    document.getElementById('clientWelcome').textContent = greet() + ', ' + name.split(' ')[0] + '! 👋';
    document.getElementById('ovName').textContent = name;
    document.getElementById('clientSub').textContent = company ? company + ' · ' + currentClient.email : currentClient.email;
    msg.style.color = 'var(--success)'; msg.textContent = 'Profile updated.';
  }catch(e){ msg.textContent = 'Could not save changes. Try again.'; }
});

/* ---------- TIME GREETING ---------- */
function greet(){ const h = new Date().getHours(); return h<12 ? 'Good morning' : h<17 ? 'Good afternoon' : 'Good evening'; }

/* ---------- NEW ORDER BELL ---------- */
let seenOrders = null, ordersCache = [], staffList = [], snipCache = [];
function bell(){
  try{
    const c = new (window.AudioContext||window.webkitAudioContext)();
    [880,1318,1760].forEach((f,i)=>{ const o = c.createOscillator(), g = c.createGain(); o.type='sine'; o.frequency.value=f; o.connect(g); g.connect(c.destination); const t = c.currentTime+i*.22; g.gain.setValueAtTime(.0001,t); g.gain.exponentialRampToValueAtTime(.35,t+.02); g.gain.exponentialRampToValueAtTime(.0001,t+1.3); o.start(t); o.stop(t+1.4); });
  }catch(e){}
}
function notifyNewOrders(docs){
  const ids = new Set(docs.map(d=>d.id));
  if(seenOrders){ docs.filter(d=>!seenOrders.has(d.id)).forEach(d=>{ bell(); toast('🔔 New order: ' + d.data().clientName + ' · ' + fmt(d.data().total)); }); }
  seenOrders = ids;
}

/* ---------- ADMIN: ORDERS, PROJECT BAR, STAFF ---------- */
const STAGES = ['Paid','Assigned','In Progress','Delivered'];
async function patchDoc(col, id, patch, cache){ const d = cache.find(x=>x.id===id); if(!d) return; logA('Updated '+col+' · '+Object.keys(patch).join(', ')); await dbNS.collection(col).doc(id).set(Object.assign({}, d.data ? d.data() : d, patch)); }
function renderAdminOrders(){
  const tb = document.getElementById('ordersTableBody'); if(!tb) return;
  const ok = staffList.filter(s=>s.status==='approved');
  tb.innerHTML = ordersCache.length ? ordersCache.map(d=>{ const o = d.data(), st = o.status||'Paid';
    return `<tr><td>${escapeHtml(o.clientName)}</td><td>${o.items.map(i=>i.name+' ×'+i.qty).join(', ')}</td><td>${fmt(o.total)}</td><td><select data-oassign="${d.id}"><option value="">Unassigned</option>${ok.map(s=>`<option value="${s.id}" ${s.id===o.staffId?'selected':''}>${escapeHtml(s.name)}</option>`).join('')}</select></td><td>${st}<div class="hbar-track"><div class="hbar-fill" style="width:${(STAGES.indexOf(st)+1)*25}%"></div></div></td></tr>`; }).join('') : '<tr><td colspan="5" class="muted">No orders yet.</td></tr>';
  const done = ordersCache.filter(d=>d.data().status==='Delivered').length, n = ordersCache.length;
  const pm = document.getElementById('mkProject');
  if(pm) pm.innerHTML = n ? `<div class="flexrow"><b>${done} of ${n} orders delivered</b><b style="color:var(--gold)">${Math.round(done/n*100)}%</b></div><div class="hbar-track" style="height:14px;margin:8px 0 14px;"><div class="hbar-fill" style="width:${done/n*100}%"></div></div>` + ordersCache.slice(0,6).map(d=>{ const o = d.data(), st = o.status||'Paid'; return `<div class="hbar"><div class="flexrow"><span>${escapeHtml(o.clientName)} · ${escapeHtml(o.items.map(i=>i.name).join(', ').slice(0,40))}</span><span class="tag">${st}</span></div><div class="hbar-track"><div class="hbar-fill" style="width:${(STAGES.indexOf(st)+1)*25}%"></div></div></div>`; }).join('') : '<p class="muted">Projects appear here when orders come in.</p>';
}
function renderStaffAdmin(){
  const pend = document.getElementById('stPending'), ros = document.getElementById('stRoster'); if(!pend) return;
  const pl = staffList.filter(s=>s.status==='pending');
  pend.innerHTML = pl.length ? pl.map(s=>`<div class="flexrow" style="padding:10px 0;border-bottom:1px solid var(--border);"><div><b>${escapeHtml(s.name)}</b> <span class="tag">${escapeHtml(s.gender||'')}</span><br><span class="muted">${escapeHtml(s.email)} · DOB ${escapeHtml(s.dob||'')} · ${escapeHtml((s.langs||[]).join(', '))}</span></div><div style="display:flex;gap:8px;"><button class="btn small" data-approve="${s.id}">Approve</button><button class="btn small ghost" data-reject="${s.id}">Reject</button></div></div>`).join('') : '<p class="muted">No pending applications.</p>';
  const ap = staffList.filter(s=>s.status==='approved');
  ros.innerHTML = ap.length ? ap.map(s=>{
    const mine = ordersCache.filter(d=>d.data().staffId===s.id), del = mine.filter(d=>d.data().status==='Delivered'), act = mine.length-del.length;
    const sales = del.reduce((a,d)=>a+(d.data().total||0),0), sn = snipCache.filter(x=>x.staffId===s.id).length;
    return `<tr><td><b>${escapeHtml(s.name)}</b><br><span class="muted">${escapeHtml(s.staffNo||'')}</span></td><td>${escapeHtml((s.langs||[]).join(', '))}</td><td>${del.length} / ${mine.length}</td><td>${fmt(sales)}</td><td>${sn}</td><td>${del.length*10+act*3+sn*2}</td><td><b style="color:var(--gold)">${fmt(Math.round(200+sales*.1+sn*2))}</b></td></tr>`; }).join('') : '<tr><td colspan="7" class="muted">No approved staff yet.</td></tr>';
}
document.body.addEventListener('change', async e=>{
  const a = e.target.closest('[data-oassign]');
  if(a && dbNS){ const s = staffList.find(x=>x.id===a.value), d = ordersCache.find(x=>x.id===a.dataset.oassign); if(!d) return; const st = d.data().status||'Paid';
    await patchDoc('orders', a.dataset.oassign, {staffId:a.value, staffName: s?s.name:'', status: a.value ? (st==='Paid'?'Assigned':st) : 'Paid'}, ordersCache); toast(s ? 'Assigned to '+s.name : 'Unassigned'); return; }
  const s2 = e.target.closest('[data-sst]');
  if(s2 && dbNS){ await patchDoc('orders', s2.dataset.sst, {status:s2.value, deliveredAt: s2.value==='Delivered' ? new Date().toISOString() : ''}, staffOrders); toast('Order marked ' + s2.value); }
});
document.body.addEventListener('click', async e=>{
  const ap = e.target.closest('[data-approve]');
  if(ap && dbNS){ const no = 'STZ-' + (1001 + staffList.filter(s=>s.staffNo).length); await patchDoc('staff', ap.dataset.approve, {status:'approved', staffNo:no}, staffList); toast('Approved · ID ' + no); }
  const rj = e.target.closest('[data-reject]');
  if(rj && dbNS){ await patchDoc('staff', rj.dataset.reject, {status:'rejected'}, staffList); toast('Application rejected'); }
});

/* ---------- STAFF PORTAL ---------- */
const LANGS = ['JavaScript','Python','PHP','Java','C#','C++','HTML/CSS','SQL','Kotlin','Swift','Go','Ruby'];
let currentStaff = null, staffOrders = [], staffSnips = [], staffSubs = [];
document.getElementById('stLangs').innerHTML = LANGS.map(l=>`<label><input type="checkbox" value="${l}"> ${l}</label>`).join('');
function stSwitch(login){
  document.getElementById('stTabLogin').classList.toggle('active', login); document.getElementById('stTabSignup').classList.toggle('active', !login);
  document.getElementById('stLoginCard').classList.toggle('hidden', !login); document.getElementById('stSignupCard').classList.toggle('hidden', login);
}
document.getElementById('stTabLogin').onclick = ()=>stSwitch(true);
document.getElementById('stTabSignup').onclick = ()=>stSwitch(false);
document.getElementById('stSignupBtn').onclick = async ()=>{
  const v = id=>document.getElementById(id).value.trim(), msg = document.getElementById('stSignupMsg');
  const name = v('stName'), email = v('stEmail').toLowerCase(), password = document.getElementById('stPass').value, gender = v('stGender'), dob = v('stDob');
  const langs = [...document.querySelectorAll('#stLangs input:checked')].map(i=>i.value);
  msg.style.color = 'var(--danger)';
  if(!name || !email || !password || !gender || !dob || !langs.length){ msg.textContent = 'Fill every field and pick at least one coding language.'; return; }
  await capReady;
  try{
    const ex = await dbNS.collection('staff').where('email','==',email).limit(1).get();
    if(!ex.empty){ msg.textContent = 'This email already has an application.'; return; }
    await dbNS.collection('staff').add({name, email, password, gender, dob, langs, status:'pending', staffNo:'', createdAt:new Date().toISOString()});
    msg.style.color = 'var(--success)'; msg.textContent = 'Application sent! An administrator must approve you before you can log in.';
  }catch(e){ msg.textContent = 'Could not submit. Try again.'; }
};
document.getElementById('stLoginBtn').onclick = async ()=>{
  const email = document.getElementById('stLoginEmail').value.trim().toLowerCase(), pass = document.getElementById('stLoginPass').value, msg = document.getElementById('stLoginMsg');
  msg.style.color = 'var(--danger)'; await capReady;
  try{
    const q = await dbNS.collection('staff').where('email','==',email).limit(5).get();
    let f = null; q.docs.forEach(d=>{ if(d.data().password===pass) f = Object.assign({id:d.id}, d.data()); });
    if(!f){ msg.textContent = 'Incorrect email or password.'; return; }
    if(f.status==='pending'){ msg.textContent = 'Your application is still waiting for administrator approval.'; return; }
    if(f.status==='rejected'){ msg.textContent = 'Your application was not approved.'; return; }
    setStaff(f);
  }catch(e){ msg.textContent = 'Something went wrong. Try again.'; }
};
document.getElementById('stLogout').onclick = ()=>{
  localStorage.removeItem('stylez_staff'); staffSubs.forEach(u=>{ try{u();}catch(e){} }); staffSubs = []; currentStaff = null;
  document.getElementById('staffDash').classList.add('hidden'); document.getElementById('staffAuth').classList.remove('hidden');
};
function setStaff(s){
  currentStaff = s; localStorage.setItem('stylez_staff', s.id);
  document.getElementById('staffAuth').classList.add('hidden'); document.getElementById('staffDash').classList.remove('hidden');
  document.getElementById('stWelcome').textContent = greet() + ', ' + s.name.split(' ')[0] + '! 👷';
  document.getElementById('stSub').textContent = s.staffNo + ' · ' + s.email;
  document.getElementById('cdLang').innerHTML = (s.langs||[]).map(l=>`<option>${l}</option>`).join('');
  staffSubs.forEach(u=>{ try{u();}catch(e){} }); staffSubs = [];
  staffSubs.push(dbNS.collection('orders').where('staffId','==',s.id).onSnapshot(snap=>{ staffOrders = snap.docs.slice(); renderStaffOrders(); renderStaffSales(); }, ()=>{}));
  staffSubs.push(dbNS.collection('snippets').where('staffId','==',s.id).onSnapshot(snap=>{ staffSnips = snap.docs.map(d=>d.data()); renderStaffSales(); }, ()=>{}));
  document.getElementById('stProfile').innerHTML = '<table>' + [['Staff ID', s.staffNo],['Name', s.name],['Email', s.email],['Gender', s.gender],['Date of birth', s.dob],['Coding languages', (s.langs||[]).join(', ')],['Status', 'Approved']].map(r=>`<tr><th>${r[0]}</th><td>${escapeHtml(r[1]||'')}</td></tr>`).join('') + '</table>';
}
(async function restoreStaff(){
  await capReady; const id = localStorage.getItem('stylez_staff'); if(!id || !dbNS) return;
  try{ const snap = await dbNS.collection('staff').doc(id).get(); if(snap.exists && snap.data().status==='approved') setStaff(Object.assign({id}, snap.data())); }catch(e){}
})();
document.querySelectorAll('[data-stab]').forEach(b=>b.addEventListener('click', ()=>{
  document.querySelectorAll('[data-stab]').forEach(x=>x.classList.toggle('active', x===b));
  document.querySelectorAll('#staffDash .tabview').forEach(v=>v.classList.toggle('active', v.dataset.stabview===b.dataset.stab));
}));
function renderStaffOrders(){
  const tb = document.getElementById('stOrdersBody'), co = document.getElementById('cdOrder'), cur = co.value;
  const ds = staffOrders.slice().sort((a,b)=>(b.data().createdAt||'').localeCompare(a.data().createdAt||''));
  tb.innerHTML = ds.length ? ds.map(d=>{ const o = d.data(), st = o.status||'Assigned';
    return `<tr><td>#${d.id.slice(-6)}</td><td>${escapeHtml(o.clientName)}</td><td>${o.items.map(i=>i.name+' ×'+i.qty).join(', ')}</td><td>${fmt(o.total)}</td><td><select data-sst="${d.id}">${['Assigned','In Progress','Delivered'].map(x=>`<option ${x===st?'selected':''}>${x}</option>`).join('')}</select></td></tr>`; }).join('') : '<tr><td colspan="5" class="muted">No orders assigned to you yet.</td></tr>';
  co.innerHTML = '<option value="">— none —</option>' + ds.map(d=>`<option value="${d.id}">#${d.id.slice(-6)} · ${escapeHtml(d.data().clientName)}</option>`).join(''); co.value = cur;
}
function renderStaffSales(){
  const el = document.getElementById('stChart'); if(!el) return;
  const days = []; for(let i=6;i>=0;i--){ const d = new Date(); d.setDate(d.getDate()-i); days.push(d.toISOString().slice(0,10)); }
  const del = staffOrders.filter(d=>d.data().status==='Delivered');
  const vals = days.map(k=>del.filter(d=>(d.data().deliveredAt||d.data().createdAt||'').slice(0,10)===k).reduce((a,d)=>a+(d.data().total||0),0));
  const max = Math.max(1, ...vals);
  el.innerHTML = '<div class="bar-chart">' + vals.map((v,i)=>`<div class="bar-col"><b>${v?fmt(v):''}</b><div class="bar" style="height:${v/max*100}%"></div>${days[i].slice(5)}</div>`).join('') + '</div>';
  document.getElementById('stTotals').textContent = `Delivered ${del.length} of ${staffOrders.length} orders · Sales accomplished ${fmt(del.reduce((a,d)=>a+(d.data().total||0),0))} · Code snippets saved ${staffSnips.length}`;
}
document.getElementById('cdRun').onclick = ()=>{
  const out = document.getElementById('cdOut'), lang = document.getElementById('cdLang').value;
  if(lang!=='JavaScript'){ out.textContent = 'Live run is available for JavaScript only. Use "Save to order" to submit ' + lang + ' code.'; return; }
  const lines = [], log = (...a)=>lines.push(a.map(String).join(' '));
  try{ const r = new Function('console', document.getElementById('cdCode').value)({log}); if(r!==undefined) lines.push('→ ' + String(r)); }catch(e){ lines.push('Error: ' + e.message); }
  out.textContent = lines.join('\n') || '(no output)';
};
document.getElementById('cdSave').onclick = async ()=>{
  const code = document.getElementById('cdCode').value.trim(); if(!code){ toast('Write some code first.'); return; }
  try{ await dbNS.collection('snippets').add({staffId:currentStaff.id, staffName:currentStaff.name, orderId:document.getElementById('cdOrder').value, lang:document.getElementById('cdLang').value, code, createdAt:new Date().toISOString()}); toast('Code saved to order'); }catch(e){ toast('Could not save.'); }
};

/* ---------- SATELLITE MAP + LIVE TRACKING ---------- */
let satOn = true, simIv = null, watchId = null;
function satLayer(){
  if(!satOn) return '<rect width="420" height="340" fill="var(--surface-2)"/>';
  return `<defs><radialGradient id="land" cx=".4" cy=".4" r=".9"><stop offset="0" stop-color="#3b4a24"/><stop offset=".5" stop-color="#26331a"/><stop offset="1" stop-color="#101810"/></radialGradient><filter id="tex"><feTurbulence type="fractalNoise" baseFrequency=".035" numOctaves="4" seed="7"/><feColorMatrix values="0 0 0 0 .2  0 0 0 0 .3  0 0 0 0 .15  0 0 0 .55 0"/></filter></defs><rect width="420" height="340" fill="url(#land)"/><rect width="420" height="340" filter="url(#tex)" opacity=".7"/><path d="M0 250 C90 220 150 300 260 270 S400 300 420 280 V340 H0Z" fill="#12354f" opacity=".85"/>`;
}
document.getElementById('dlSat').onclick = ()=>{ satOn = !satOn; drawRoute(); };
document.getElementById('dlLive').onclick = ()=>{
  const b = document.getElementById('dlLive');
  if(watchId!==null){ navigator.geolocation.clearWatch(watchId); watchId = null; b.textContent = '🎯 Start live tracking'; drawRoute(); return; }
  if(!navigator.geolocation){ toast('GPS is not supported here.'); return; }
  watchId = navigator.geolocation.watchPosition(pos=>{ gpsPos = ['My location', pos.coords.latitude, pos.coords.longitude]; document.getElementById('dlFrom').value = 'gps'; drawRoute(); }, ()=>{ toast('GPS blocked — allow location access in your browser.'); watchId = null; b.textContent = '🎯 Start live tracking'; }, {enableHighAccuracy:true, maximumAge:2000});
  b.textContent = '⏹ Stop tracking';
};
document.getElementById('dlSim').onclick = ()=>{
  const b = document.getElementById('dlSim');
  if(simIv){ clearInterval(simIv); simIv = null; b.textContent = '▶ Simulate trip'; drawRoute(); return; }
  const a = PLACES[+document.getElementById('dlFrom').value] || gpsPos, dest = placeCoord(document.getElementById('dlTo').value);
  if(!a || !dest){ toast('Pick a start and destination first.'); return; }
  const from = a.slice(); let i = 0; b.textContent = '⏹ Stop simulation';
  simIv = setInterval(()=>{ i++; const f = Math.min(1, i/60);
    gpsPos = ['Delivery vehicle', from[1]+(dest[1]-from[1])*f, from[2]+(dest[2]-from[2])*f]; document.getElementById('dlFrom').value = 'gps'; drawRoute();
    if(f>=1){ clearInterval(simIv); simIv = null; b.textContent = '▶ Simulate trip'; toast('Delivered! 🎉'); } }, 500);
};

/* ---------- PROMO VIDEO (canvas + synth sound) ---------- */
const PROMO = [['NEW','Custom Web App','Fully custom builds from $4,989','💻'],['NEW','Mobile Apps','iOS & Android from $3,489','📱'],['NEW','Digital Marketing','Growth plans from $289/mo','🚀'],['$10 OFF','Every Service','Limited-time Stylez offer','🏆']];
let promoRaf = null, promoCtx = null;
function drawPromo(t){
  const cv = document.getElementById('promoCv'); if(!cv) return; const x = cv.getContext('2d'), W = 480, H = 270;
  const i = Math.min(3, Math.floor(t/3)), k = (t%3)/3, p = PROMO[i], al = Math.min(1, k*5, (1-k)*5);
  const g = x.createLinearGradient(0,0,W,H); g.addColorStop(0,'#000'); g.addColorStop(1,'#2b2208'); x.fillStyle = g; x.fillRect(0,0,W,H);
  for(let j=0;j<6;j++){ x.beginPath(); x.arc(W*(.15+j*.17)+Math.sin(t*1.3+j)*20, H*.5+Math.cos(t+j*2)*60, 22+j*6, 0, 7); x.fillStyle = 'rgba(212,175,55,'+(.05+j*.015)+')'; x.fill(); }
  x.globalAlpha = al; x.textAlign = 'center'; x.fillStyle = '#fff'; x.font = '70px serif'; x.fillText(p[3], W/2, 105+(1-al)*20);
  x.fillStyle = '#f0cd5f'; x.font = 'bold 13px sans-serif'; x.fillText(p[0], W/2, 135);
  x.fillStyle = '#fff'; x.font = 'bold 30px Georgia,serif'; x.fillText(p[1], W/2, 175);
  x.fillStyle = '#d8cca4'; x.font = '15px sans-serif'; x.fillText(p[2], W/2, 205);
  x.globalAlpha = 1; x.fillStyle = '#d4af37'; x.font = 'bold 12px Georgia,serif'; x.fillText('STYLEZ TECHNOLOGIES', W/2, 250); x.fillRect(0, H-4, W*(t/12), 4);
}
function stopPromo(){ cancelAnimationFrame(promoRaf); promoRaf = null; try{ promoCtx && promoCtx.close(); }catch(e){} document.getElementById('promoBtn').textContent = '▶ Play with sound'; drawPromo(1.5); }
document.getElementById('promoBtn').onclick = ()=>{
  if(promoRaf){ stopPromo(); return; }
  try{ promoCtx = new (window.AudioContext||window.webkitAudioContext)(); const notes = [523,659,784,988,784,659,880,1047];
    for(let n=0;n<30;n++){ const o = promoCtx.createOscillator(), g = promoCtx.createGain(); o.type = n%4===0 ? 'triangle' : 'sine'; o.frequency.value = notes[n%8]*(n>14?1.25:1); o.connect(g); g.connect(promoCtx.destination); const t = promoCtx.currentTime+n*.4; g.gain.setValueAtTime(.0001,t); g.gain.exponentialRampToValueAtTime(.18,t+.03); g.gain.exponentialRampToValueAtTime(.0001,t+.38); o.start(t); o.stop(t+.4); }
  }catch(e){}
  const st = performance.now(); document.getElementById('promoBtn').textContent = '⏹ Stop';
  const loop = now=>{ const t = (now-st)/1000; if(t>=12){ stopPromo(); return; } drawPromo(t); promoRaf = requestAnimationFrame(loop); };
  promoRaf = requestAnimationFrame(loop);
};
drawPromo(1.5);

/* ======================= ENTERPRISE LAYER (v6) ======================= */
const S = {clients:[],orders:[],invoices:[],projects:[],tickets:[],appts:[],leaves:[],attendance:[],acts:[],recs:[],logs:[],staff:[],snips:[]};
const COL = {clients:'clients',orders:'orders',invoices:'invoices',projects:'projects',tickets:'tickets',appts:'appointments',leaves:'leaves',attendance:'attendance',acts:'activities',recs:'records',logs:'logs',staff:'staff',snips:'snippets'};
let entVer = 0, entSubbed = false, entRole = null, entView = 'exec', lastSig = '', rvR = 180, dyY = new Date().getFullYear();
const inv = {tab:'All', q:'', page:1, per:10, add:false};
const nowIso = ()=>new Date().toISOString();
const esc = s=>escapeHtml(String(s==null?'':s));
const ini = n=>esc((n||'?').split(' ').map(w=>w[0]).slice(0,2).join('').toUpperCase());
const sum = a=>a.reduce((x,y)=>x+y,0);
const dt = s=>s ? new Date(s).toLocaleDateString('en-GB') : '—';
const TARGET = ()=>+localStorage.getItem('stylez_target') || 10000;
const _bell = bell; bell = function(){ if(!window.muteBell) _bell(); };

function entSub(){
  if(entSubbed || !dbNS) return; entSubbed = true;
  Object.keys(S).forEach(k=>dbNS.collection(COL[k]).onSnapshot(snap=>{ S[k] = snap.docs.map(d=>Object.assign({id:d.id}, d.data())); entVer++; }, ()=>{}));
}
const add = (k,d)=>dbNS.collection(COL[k]).add(d);
async function upd(k,id,patch){ const o = S[k].find(x=>x.id===id); if(!o) return; const rest = Object.assign({}, o); delete rest.id; await dbNS.collection(COL[k]).doc(id).set(Object.assign(rest, patch)); }
const who = ()=> entRole==='staff' && currentStaff ? currentStaff.name : (entRole==='admin' ? 'Admin' : (currentClient ? currentClient.name : 'Guest'));
const myId = ()=> entRole==='staff' && currentStaff ? currentStaff.id : 'admin';
function logA(a){ if(dbNS) add('logs',{actor:who(), action:a, at:nowIso()}).catch(()=>{}); }

/* ---- scoping (staff only see their own work) ---- */
function D(k){
  const a = S[k]; if(entRole!=='staff') return a;
  const id = currentStaff && currentStaff.id;
  if(k==='orders' || k==='projects') return a.filter(x=>x.staffId===id);
  if(k==='clients'){ const ids = new Set(S.orders.filter(o=>o.staffId===id).map(o=>o.clientId)); return a.filter(c=>ids.has(c.id) || c.assignedTo===id); }
  if(k==='invoices'){ const em = new Set(S.orders.filter(o=>o.staffId===id).map(o=>o.clientEmail)); return a.filter(i=>em.has(i.clientEmail)); }
  if(k==='acts' || k==='recs' || k==='leaves' || k==='attendance') return a.filter(x=>x.staffId===id);
  if(k==='tickets' || k==='appts' || k==='logs') return [];
  return a;
}
function salesOf(s){ return sum(S.orders.filter(o=>o.staffId===s.id && o.status==='Delivered').map(o=>o.total||0)); }
function salaryOf(s){ return Math.round(200 + salesOf(s)*.1 + S.snips.filter(x=>x.staffId===s.id).length*2); }

/* ---- charts ---- */
function series(arr,dfn,vfn,n){ n = n||14; const o = []; for(let i=n-1;i>=0;i--){ const d = new Date(); d.setDate(d.getDate()-i); const k = d.toISOString().slice(0,10); o.push(sum(arr.filter(x=>(dfn(x)||'').slice(0,10)===k).map(vfn))); } return o; }
function dlt(a){ const l = sum(a.slice(-7)), p = sum(a.slice(0,7)); return p ? (l-p)/p*100 : (l?100:0); }
const dtag = (x,t)=>`<span class="${x>=0?'up':'dn'}"><b>${x>=0?'↑':'↓'} ${Math.abs(x).toFixed(1)}%</b></span> ${t||'vs last week'}`;
function spark(v,c){ const W=150,H=52,m=Math.max(1,...v),n=v.length; const p = v.map((y,i)=>[(i*(W/(n-1||1))).toFixed(1),(H-4-(y/m)*(H-12)).toFixed(1)]); const l = p.map(a=>a.join(',')).join(' '); const id = 'g'+Math.random().toString(36).slice(2,7);
  return `<svg viewBox="0 0 ${W} ${H}" style="width:100%;height:56px"><defs><linearGradient id="${id}" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="${c}" stop-opacity=".45"/><stop offset="1" stop-color="${c}" stop-opacity="0"/></linearGradient></defs><polygon points="0,${H} ${l} ${W},${H}" fill="url(#${id})"/><polyline points="${l}" fill="none" stroke="${c}" stroke-width="2"/></svg>`; }
function miniBars(v,c){ const m=Math.max(1,...v); return `<svg viewBox="0 0 120 44" style="width:100%;height:56px">${v.map((y,i)=>`<rect x="${i*12+2}" y="${42-(y/m)*38}" width="7" height="${Math.max(2,(y/m)*38)}" rx="3" fill="${c}"/>`).join('')}</svg>`; }
function metrics(){
  const O = D('orders'), I = D('invoices').filter(i=>i.status==='Completed');
  const items = O.map(o=>({d:o.createdAt,v:o.total||0})).concat(I.map(i=>({d:i.createdAt,v:i.amount||0})));
  const revS = series(items,x=>x.d,x=>x.v), revT = sum(items.map(x=>x.v));
  const cS = series(D('clients'),c=>c.joinedAt,()=>1);
  const sal = entRole==='staff' ? (currentStaff?salaryOf(currentStaff):0) : sum(S.staff.filter(s=>s.status==='approved').map(salaryOf));
  return {revS,revT,cS,sal,profit:revT-sal,pS:revS.map(v=>Math.max(0,v-sal/14))};
}
function kpi(ic,lab,val,sub,s,c){ return `<div class="kpi"><div class="kh"><span class="kic">${ic}</span><b>${lab}</b></div><div class="kb"><div><div class="kpi-v" style="color:${c}">${val}</div><div class="ks">${sub}</div></div>${spark(s,c)}</div></div>`; }
function actRow(lab,ic,key){
  const A = D('acts').filter(a=>a.type===key), n = A.length, p = dlt(series(A,a=>a.at,()=>1)), pct = Math.min(100,n*8);
  return `<div class="flexrow" style="padding:10px 0;border-bottom:1px solid var(--border)"><div style="display:flex;gap:12px;align-items:center"><svg class="ring" viewBox="0 0 36 36"><circle cx="18" cy="18" r="15" fill="none" stroke="var(--border)" stroke-width="3"/><circle cx="18" cy="18" r="15" fill="none" stroke="var(--gold)" stroke-width="3" stroke-dasharray="${pct*.942} 100" transform="rotate(-90 18 18)" stroke-linecap="round"/><text x="18" y="22" text-anchor="middle" font-size="11">${ic}</text></svg><b>${lab}</b></div><div style="text-align:right"><b style="font-size:18px">${n}</b><br><span class="${p>=0?'up':'dn'}" style="font-size:12px">${p>=0?'+':''}${p.toFixed(0)}%</span></div></div>`;
}
function radar(){
  const cats = [...new Set(PRODUCTS.map(p=>p.cat))], O = D('orders');
  const val = done=>cats.map(c=>O.filter(o=>(o.items||[]).some(i=>{ const p = PRODUCTS.find(x=>x.id===i.id); return p && p.cat===c; }) && (o.status==='Delivered')===done).length);
  const a = val(true), b = val(false), mx = Math.max(1,...a,...b), R = 70, cx = 90, cy = 90;
  const pt = (i,r)=>{ const t = -Math.PI/2 + i*Math.PI/3; return (cx+Math.cos(t)*r).toFixed(1)+','+(cy+Math.sin(t)*r).toFixed(1); };
  const poly = (arr,f,s)=>`<polygon points="${arr.map((v,i)=>pt(i,10+v/mx*(R-10))).join(' ')}" fill="${f}" fill-opacity=".6" stroke="${s}" stroke-width="2"/>`;
  const rings = [.33,.66,1].map(k=>`<polygon points="${[0,1,2,3,4,5].map(i=>pt(i,R*k)).join(' ')}" fill="none" stroke="var(--border)"/>`).join('');
  return `<svg viewBox="0 0 180 180" style="width:150px">${rings}${poly(b,'#5b5240','#3d3626')}${poly(a,'#d4af37','#b8860b')}</svg>`;
}
function topRev(){
  const cut = Date.now()-rvR*864e5, by = {};
  D('orders').filter(o=>o.status==='Delivered' && new Date(o.deliveredAt||o.createdAt)>=cut).forEach(o=>{ const k = o.staffName||'Unassigned'; by[k] = (by[k]||0)+(o.total||0); });
  const rows = Object.entries(by).sort((a,b)=>b[1]-a[1]).slice(0,6), mx = Math.max(1,...rows.map(r=>r[1]));
  return rows.length ? `<div class="bar-chart" style="height:220px">${rows.map(r=>`<div class="bar-col"><div style="flex:1;width:100%;background:var(--surface-2);border-radius:8px;display:flex;align-items:flex-end"><div class="bar tipbar" data-tip="${fmt(r[1])}" style="height:${r[1]/mx*100}%"></div></div>${esc(r[0].split(' ')[0])}</div>`).join('')}</div>` : '<p class="muted">No delivered sales in this period yet.</p>';
}
function topDeals(){
  const by = {};
  D('orders').filter(o=>o.status==='Delivered' && new Date(o.deliveredAt||o.createdAt).getFullYear()===dyY).forEach(o=>{ const k = o.staffName||'Unassigned'; by[k] = (by[k]||0)+1; });
  const rows = Object.entries(by).sort((a,b)=>b[1]-a[1]).slice(0,6), mx = Math.max(1,...rows.map(r=>r[1]));
  return rows.length ? rows.map(r=>`<div class="hbar"><div class="flexrow"><span>${esc(r[0])}</span><b>${r[1]}</b></div><div class="hbar-track"><div class="hbar-fill" style="width:${r[1]/mx*100}%"></div></div></div>`).join('') : '<p class="muted">No closed deals this year yet.</p>';
}

/* ---- helpers for generic tables & forms ---- */
const tbl = (h,r)=>`<div class="card" style="overflow-x:auto;padding:0"><table><thead><tr>${h.map(x=>`<th>${x}</th>`).join('')}</tr></thead><tbody>${r.length ? r.map(x=>`<tr>${x.map(c=>`<td>${c}</td>`).join('')}</tr>`).join('') : `<tr><td colspan="${h.length}" class="muted">Nothing here yet.</td></tr>`}</tbody></table></div>`;
const fld = (k,l,t,o)=> t==='select' ? `<div class="field"><label>${l}</label><select data-k="${k}">${o.map(x=>`<option>${esc(x)}</option>`).join('')}</select></div>` : `<div class="field"><label>${l}</label><input type="${t||'text'}" data-k="${k}"></div>`;
const frm = (id,fs,btn)=>`<div class="card" style="margin-bottom:16px" data-form="${id}"><div class="grid grid-3">${fs.map(f=>fld(...f)).join('')}</div><button class="btn small" data-save="${id}">${btn||'Add'}</button></div>`;
const errBox = c=>`<div class="card" style="text-align:center"><h1 style="color:var(--gold)">${c}</h1><p>This page doesn't exist.</p></div>`;

/* ---- invoices ---- */
function invRows(O,I){
  O = O||D('orders'); I = I||D('invoices'); const rows = [];
  O.forEach(o=>rows.push({id:'#'+o.id.slice(-5).toUpperCase(),name:o.clientName,email:o.clientEmail||'',created:o.createdAt,due:new Date(+new Date(o.createdAt)+864e5).toISOString(),qty:sum((o.items||[]).map(i=>i.qty)),amt:o.total||0,status:'Completed',src:'order'}));
  I.forEach(i=>rows.push({id:'#'+i.id.slice(-5).toUpperCase(),name:i.clientName,email:i.clientEmail||'',created:i.createdAt,due:i.dueAt,qty:i.qty,amt:i.amount,status:i.status,src:'inv',rid:i.id}));
  return rows.sort((a,b)=>b.created.localeCompare(a.created));
}
function pgList(c,t){ if(t<=6) return [...Array(t)].map((_,i)=>i+1); const a = [...new Set([1,2,c-1,c,c+1,t-1,t])].filter(x=>x>=1&&x<=t).sort((x,y)=>x-y), o = []; a.forEach((x,i)=>{ if(i && x-a[i-1]>1) o.push('…'); o.push(x); }); return o; }
const badge = s=>`<span class="badge ${s==='Completed'||s==='Approved'||s==='Confirmed'?'b-ok':s==='Pending'?'b-warn':'b-off'}">${s}</span>`;
function csvInv(){ return 'Invoice,Client,Email,Created,Due,Qty,Amount,Status\n' + invRows().map(r=>[r.id,r.name,r.email,dt(r.created),dt(r.due),r.qty,r.amt,r.status].map(x=>'"'+String(x).replace(/"/g,'""')+'"').join(',')).join('\n'); }
function vInv(){
  const R = invRows(), now = Date.now();
  const paid = R.filter(r=>r.status==='Completed'), pend = R.filter(r=>r.status==='Pending'), over = pend.filter(r=>new Date(r.due)<now);
  const P = sum(paid.map(r=>r.amt)), U = sum(pend.map(r=>r.amt)), O = sum(over.map(r=>r.amt)), T = (P+U)||1;
  const ser = rows=>series(rows,r=>r.created,r=>r.amt,10);
  const list = R.filter(r=>(inv.tab==='All' || (inv.tab==='Paid'&&r.status==='Completed') || (inv.tab==='Unpaid'&&r.status==='Pending')) && (!inv.q || (r.name+r.email+r.id).toLowerCase().includes(inv.q.toLowerCase())));
  const pages = Math.max(1,Math.ceil(list.length/inv.per)); inv.page = Math.min(inv.page,pages);
  const view = list.slice((inv.page-1)*inv.per, inv.page*inv.per);
  const admin = entRole==='admin';
  const addForm = admin && inv.add ? frm('inv',[['name','Client name'],['email','Client email','email'],['qty','Quantity','number'],['amount','Amount (USD)','number'],['days','Due in (days)','number']],'Create invoice') : '';
  return `<div class="grid" style="grid-template-columns:1.4fr 1fr 1fr 1fr;margin-bottom:18px">
    <div class="rcard"><b style="font-size:20px;font-family:var(--font-head)">Total Receivables</b><div style="font-size:13px">Current ${fmt(U-O)}</div><div style="margin-top:18px;font-size:20px">Overdue</div><div class="flexrow"><b style="font-size:20px">${fmt(O)}</b><b>${U?Math.round(O/U*100):0}%</b></div><div class="hbar-track"><div class="hbar-fill" style="width:${U?O/U*100:0}%"></div></div></div>
    <div class="card"><div class="kh"><span class="kic">👛</span><div><b>Paid</b><br><span class="up">${(P/T*100).toFixed(1)}%</span></div></div><div class="kpi-v">${fmt(P)}</div>${miniBars(ser(paid),'#d4af37')}</div>
    <div class="card"><div class="kh"><span class="kic">🧾</span><div><b>Unpaid</b><br><span class="up">${(U/T*100).toFixed(1)}%</span></div></div><div class="kpi-v">${fmt(U)}</div>${spark(ser(pend),'#b8860b')}</div>
    <div class="card"><div class="kh"><span class="kic">⏰</span><div><b>Overdue</b><br><span class="dn">${(O/T*100).toFixed(1)}%</span></div></div><div class="kpi-v">${fmt(O)}</div>${miniBars(ser(over),'#c2602a')}</div></div>
  ${addForm}
  <div class="card" style="padding:0"><div class="flexrow" style="padding:12px">
    <div class="tab-switch" style="margin:0">${['All','Paid','Unpaid'].map(t=>`<button class="${inv.tab===t?'active':''}" data-itab="${t}">${t}</button>`).join('')}</div>
    <div style="display:flex;gap:8px;flex-wrap:wrap"><input type="text" data-f="isearch" placeholder="🔍 Search" value="${esc(inv.q)}" style="width:180px">${admin?'<button class="btn small ghost" data-act="invadd">＋ Add Invoice</button>':''}<button class="btn small ghost" data-act="csvinv">⬇ Download</button></div></div>
    <div style="overflow-x:auto"><table><thead><tr><th></th><th>Invoice ID</th><th>User Info</th><th>Create Date</th><th>Due Date</th><th>Quantity</th><th>Amount</th><th>Status</th><th></th></tr></thead><tbody>${view.length ? view.map(r=>`<tr><td><input type="checkbox" style="width:auto"></td><td><b>${r.id}</b></td><td><div style="display:flex;gap:10px;align-items:center"><span class="av">${ini(r.name)}</span><span><b>${esc(r.name)}</b><br><span class="muted">${esc(r.email)}</span></span></div></td><td>${dt(r.created)}</td><td>${dt(r.due)}</td><td>${r.qty}</td><td>${fmt(r.amt)}</td><td>${badge(r.status)}</td><td style="white-space:nowrap"><button class="icon-btn" style="color:var(--text);border-color:var(--border)" data-ivv="${r.id}|${esc(r.name)}|${r.amt}|${r.status}" title="View">👁</button>${admin&&r.src==='inv'&&r.status==='Pending'?` <button class="btn small" data-iv="${r.rid}|Completed">Mark paid</button> <button class="btn small ghost" data-iv="${r.rid}|Canceled">Cancel</button>`:''}</td></tr>`).join('') : '<tr><td colspan="9" class="muted">No invoices match.</td></tr>'}</tbody></table></div>
    <div class="pager"><select data-f="per" style="width:auto">${[5,10,25].map(n=>`<option value="${n}" ${n===inv.per?'selected':''}>${n} showing</option>`).join('')}</select><div style="display:flex;gap:6px">${pgList(inv.page,pages).map(p=>p==='…'?'<span>…</span>':`<button class="pg ${p===inv.page?'on':''}" data-pg="${p}">${p}</button>`).join('')}</div><div style="display:flex;gap:6px"><button class="pg" style="padding:0 12px" data-pg="${Math.max(1,inv.page-1)}">‹ Previous</button><button class="pg" style="padding:0 12px" data-pg="${Math.min(pages,inv.page+1)}">Next ›</button></div></div></div>`;
}

/* ---- dashboard views ---- */
function vExec(){
  const m = metrics(), pct = m.revT/TARGET()*100;
  const demo = entRole==='admin' && !S.orders.length ? `<div class="card" style="margin-bottom:20px;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:10px"><span>No data yet — load sample staff, clients and orders to preview every chart.</span><button class="btn small" data-act="seed">Load demo data</button></div>` : '';
  return demo + `<div class="dash"><div class="card"><div class="kpis">
    ${kpi('📈','Sales Revenue',fmt(m.revT),dtag(dlt(m.revS)),m.revS,'#d4af37')}
    ${kpi('👤','New Customers',D('clients').length,dtag(dlt(m.cS)),m.cS,'#b8860b')}
    ${kpi('🎯','Target Achievement',pct.toFixed(0)+'%',`<span class="${pct>=100?'up':'dn'}"><b>${pct>=100?'Target met 🎉':fmt(Math.max(0,TARGET()-m.revT))+' to go'}</b></span>`,m.revS.map((_,i)=>sum(m.revS.slice(0,i+1))),'#c2602a')}
    ${kpi('💰','Profit',(m.revT?m.profit/m.revT*100:0).toFixed(0)+'%',`<b>${fmt(m.profit)}</b> net`,m.pS,'#8a7a4a')}
  </div></div>
  <div style="display:grid;gap:20px;align-content:start"><div class="card"><h3>Activity Count</h3>${actRow('Calls','📞','call')}${actRow('Emails','✉️','email')}${actRow('Meetings','👥','meeting')}</div>
  <div class="card"><h3>Conversion Split</h3><div style="display:flex;align-items:center;gap:14px;flex-wrap:wrap">${radar()}<div style="display:grid;gap:8px"><span class="chip"><i style="color:#d4af37;font-style:normal">⬢</i> Converted</span><span class="chip"><i style="color:#5b5240;font-style:normal">⬢</i> On Progress</span></div></div></div></div></div>
  <div class="grid grid-2" style="margin-top:20px"><div class="card"><div class="flexrow"><h3>Top Revenue per Salesperson</h3><select data-f="rv" style="width:auto">${[[30,'Last 30 Days'],[90,'Last 3 Months'],[180,'Last 6 Months'],[365,'Last 12 Months']].map(r=>`<option value="${r[0]}" ${r[0]===rvR?'selected':''}>${r[1]}</option>`).join('')}</select></div>${topRev()}</div>
  <div class="card"><div class="flexrow"><h3>Top Deals Closed per User</h3><select data-f="dy" style="width:auto">${[0,1,2].map(i=>new Date().getFullYear()-i).map(y=>`<option ${y===dyY?'selected':''}>${y}</option>`).join('')}</select></div>${topDeals()}</div></div>`;
}
function vContacts(){
  const ap = S.staff.filter(s=>s.status==='approved');
  return tbl(['Contact','Company','Joined','Orders','Satisfaction','Assigned to'], D('clients').map(c=>{
    const n = S.orders.filter(o=>o.clientId===c.id).length, rt = S.tickets.filter(t=>t.clientId===c.id && t.rating).map(t=>t.rating);
    return [`<div style="display:flex;gap:10px;align-items:center"><span class="av">${ini(c.name)}</span><span><b>${esc(c.name)}</b><br><span class="muted">${esc(c.email)}</span></span></div>`, esc(c.company||'—'), dt(c.joinedAt), n, rt.length?'⭐ '+(sum(rt)/rt.length).toFixed(1):'—',
      entRole==='admin' ? `<select data-assign="${c.id}"><option value="">Unassigned</option>${ap.map(s=>`<option value="${s.id}" ${s.id===c.assignedTo?'selected':''}>${esc(s.name)}</option>`).join('')}</select>` : esc(c.assignedName||'—')]; }));
}
function vCompanies(){
  const g = {}; D('clients').forEach(c=>{ const k = c.company||'Individual'; (g[k] = g[k]||[]).push(c); });
  return tbl(['Company','Contacts','Orders','Revenue'], Object.entries(g).map(([k,cs])=>{ const os = S.orders.filter(o=>cs.some(c=>c.id===o.clientId)); return [`<b>${esc(k)}</b>`, cs.map(c=>esc(c.name)).join(', '), os.length, fmt(sum(os.map(o=>o.total||0)))]; }));
}
function vLeads(){
  const L = D('clients').filter(c=>!S.orders.some(o=>o.clientId===c.id));
  return '<p class="muted">Registered contacts who have not ordered yet — follow them up.</p>' + tbl(['Lead','Company','Joined','Action'], L.map(c=>[`<b>${esc(c.name)}</b><br><span class="muted">${esc(c.email)}</span>`, esc(c.company||'—'), dt(c.joinedAt), `<button class="btn small" data-act="followup|${esc(c.name)}">Log follow-up call</button>`]));
}
function vPipe(){
  const st = ['Paid','Assigned','In Progress','Delivered'], O = D('orders');
  return `<div class="kanban">${st.map((s,i)=>{ const L = O.filter(o=>(o.status||'Paid')===s); return `<div class="kcol"><div class="flexrow"><b>${s}</b><span class="tag">${L.length}</span></div>${L.map(o=>`<div class="kcard"><b>${esc(o.clientName)}</b><br><span class="muted">${esc((o.items||[]).map(x=>x.name).join(', '))}</span><div class="flexrow" style="margin-top:6px"><b>${fmt(o.total)}</b>${i<3?`<button class="btn small ghost" data-adv="${o.id}|${st[i+1]}">→ ${st[i+1]}</button>`:'✓'}</div></div>`).join('')}</div>`; }).join('')}</div>`;
}
function vRec(type,label){
  const R = D('recs').filter(r=>r.type===type), nxt = type==='estimate'?'Approved':type==='contract'?'Signed':'Accepted';
  return frm('rec:'+type,[['title',label+' title'],['client','Client'],['amount','Amount (USD)','number']],'Create '+label) + tbl(['Title','Client','Amount','Status','Date',''], R.map(r=>[`<b>${esc(r.title)}</b>`, esc(r.client), fmt(+r.amount||0), badge(r.status==='Draft'?'Canceled':'Completed').replace(/Canceled|Completed/,r.status), dt(r.at), r.status==='Draft'?`<button class="btn small" data-rs="${r.id}|${nxt}">Mark ${nxt.toLowerCase()}</button>`:'']));
}
function vActs(){ return frm('act',[['type','Type','select',['call','email','meeting']],['note','Note']],'Log activity') + tbl(['Type','Note','When'], D('acts').slice().sort((a,b)=>b.at.localeCompare(a.at)).slice(0,30).map(a=>[`<span class="tag">${a.type}</span>`, esc(a.note), new Date(a.at).toLocaleString()])); }
function vProj(){
  const st = S.staff.filter(s=>s.status==='approved');
  const form = entRole==='admin' ? frm('proj',[['name','Project name'],['client','Client','select',S.clients.map(c=>c.name)],['staff','Assign to','select',st.map(s=>s.name)],['deadline','Deadline','date']],'Create project') : '';
  return form + tbl(['Project','Client','Staff','Deadline','Progress'], D('projects').map(p=>[`<b>${esc(p.name)}</b>`, esc(p.clientName), esc(p.staffName), dt(p.deadline), `<div style="min-width:170px"><div class="hbar-track"><div class="hbar-fill" style="width:${p.progress||0}%"></div></div><input type="range" min="0" max="100" step="5" value="${p.progress||0}" data-prog="${p.id}" style="padding:0;margin-top:4px"><span class="muted">${p.progress||0}% · ${p.status||'Active'}</span></div>`]));
}
const tm = s=>s ? new Date(s).toLocaleTimeString([],{hour:'2-digit',minute:'2-digit'}) : '—';
function vHR(){
  const me = entRole==='staff';
  const A = D('attendance').slice().sort((a,b)=>(b.inAt||'').localeCompare(a.inAt||'')).slice(0,15), L = D('leaves').slice().sort((a,b)=>(b.at||'').localeCompare(a.at||''));
  const top = me ? `<div class="card" style="margin-bottom:16px;display:flex;gap:10px;align-items:center;flex-wrap:wrap"><b>Attendance</b><button class="btn small" data-chk="in">Check in</button><button class="btn small secondary" data-chk="out">Check out</button></div>` + frm('leave',[['from','From','date'],['to','To','date'],['reason','Reason']],'Apply for leave') : '';
  const dep = !me ? '<h3 style="margin:18px 0 8px">Departments &amp; performance</h3>' + tbl(['Staff','Department','Delivered','Effort score'], S.staff.filter(s=>s.status==='approved').map(s=>{ const mine = S.orders.filter(o=>o.staffId===s.id), d = mine.filter(o=>o.status==='Delivered').length; return [esc(s.name)+'<br><span class="muted">'+esc(s.staffNo||'')+'</span>', `<select data-dept="${s.id}">${['Engineering','Design','Marketing','Support','Operations'].map(x=>`<option ${x===s.dept?'selected':''}>${x}</option>`).join('')}</select>`, d+' / '+mine.length, d*10+(mine.length-d)*3+S.snips.filter(x=>x.staffId===s.id).length*2]; })) : '';
  return top + '<h3 style="margin:6px 0 8px">Attendance log</h3>' + tbl(['Staff','Date','In','Out'], A.map(a=>[esc(a.staffName), a.date, tm(a.inAt), tm(a.outAt)])) + '<h3 style="margin:18px 0 8px">Leave applications</h3>' + tbl(['Staff','From','To','Reason','Status',''], L.map(l=>[esc(l.staffName), l.from, l.to, esc(l.reason), badge(l.status), (!me && l.status==='Pending') ? `<button class="btn small" data-lv="${l.id}|Approved">Approve</button> <button class="btn small ghost" data-lv="${l.id}|Rejected">Reject</button>` : ''])) + dep;
}
function vTickets(){
  return tbl(['Client','Subject','Message','Status','Reply'], S.tickets.slice().sort((a,b)=>(b.at||'').localeCompare(a.at||'')).map(t=>[esc(t.clientName), `<b>${esc(t.subject)}</b><br><span class="tag">${esc(t.priority||'Normal')}</span>`, esc(t.message), `<span class="badge ${t.status==='Closed'?'b-ok':'b-warn'}">${t.status}</span>`, `<div style="display:flex;gap:6px;flex-wrap:wrap;min-width:230px"><input type="text" id="rp-${t.id}" placeholder="Reply…">${t.reply?'<div class="muted" style="width:100%">Last: '+esc(t.reply)+'</div>':''}<button class="btn small" data-tkr="${t.id}">Reply</button><button class="btn small ghost" data-tk="${t.id}|Closed">Close</button></div>`]));
}
function vAppts(){ return tbl(['Client','Service','Date','Time','Note','Status',''], S.appts.map(a=>[esc(a.clientName), esc(a.service), a.date, a.time, esc(a.note||''), badge(a.status), a.status==='Pending' ? `<button class="btn small" data-ap="${a.id}|Confirmed">Confirm</button> <button class="btn small ghost" data-ap="${a.id}|Canceled">Decline</button>` : ''])); }
function vEmail(){ return '<p class="muted">Automated invoice emails queued by the system. Preview only — sending real email needs a mail service.</p>' + tbl(['To','Subject','Status'], invRows().slice(0,25).map(r=>[esc(r.email||r.name), `Invoice ${r.id} — ${fmt(r.amt)}`, '<span class="badge b-off">Queued (demo)</span>'])); }
function vLogs(){ return tbl(['When','Actor','Action'], S.logs.slice().sort((a,b)=>b.at.localeCompare(a.at)).slice(0,60).map(l=>[new Date(l.at).toLocaleString(), esc(l.actor), esc(l.action)])); }
function vProducts(){ return tbl(['Service','Category','Price','Was','Billing'], PRODUCTS.map(p=>[`<b>${p.emoji} ${p.name}</b>`, p.cat, fmt(p.price), `<s class="muted">${fmt(p.orig)}</s>`, p.unit])); }
function vDisc(){ return tbl(['Offer','Applies to','Status','Orders using it'], [['<b>$10 off every service</b>', 'All '+PRODUCTS.length+' services', '<span class="badge b-ok">Active</span>', D('orders').length]]); }
function vSec(){
  const R = [['Role-based access','Admin, staff and client areas are separate; staff only see their own orders, projects and earnings in the interface.','b-ok','Active (interface level)'],['Automatic session expiry','Admin, staff and clients are signed out after 15 minutes of inactivity.','b-ok','Active'],['Admin activity logs','Approvals, assignments, invoices, tickets and more are recorded.','b-ok','Active'],['Staff approval','New staff cannot log in until an administrator approves them.','b-ok','Active'],['Two-factor authentication','Needs an SMS or email service.','b-off','Needs backend'],['Password reset & email verification','Needs an email service.','b-off','Needs backend'],['Database backups & secure file uploads','Handled by your hosting and database provider.','b-off','Needs backend']];
  return tbl(['Feature','Details','Status'], R.map(r=>[`<b>${r[0]}</b>`, r[1], `<span class="badge ${r[2]}">${r[3]}</span>`]));
}
function vReports(){ return `<div class="grid grid-3"><div class="card"><h3>Business report</h3><p>Revenue, clients, orders and staff summary.</p><button class="btn small" data-act="pdf">Download PDF</button></div><div class="card"><h3>Invoices</h3><p>All invoices as a spreadsheet.</p><button class="btn small" data-act="csvinv">Download CSV</button></div><div class="card"><h3>Clients</h3><p>Contact list with companies.</p><button class="btn small" data-act="csvcl">Download CSV</button></div></div>`; }
function vSettings(){ return `<div class="card" style="max-width:480px"><h3>Preferences</h3><div class="field"><label>Monthly revenue target (USD)</label><input type="number" id="setTarget" value="${TARGET()}"></div><button class="btn small" data-act="target">Save target</button> <button class="btn small ghost" data-act="theme">Toggle dark mode</button></div>`; }
function vHelp(){ return `<div class="card"><h3>Help Center</h3><p>• Use the sidebar to move between CRM, finance, projects and HR.<br>• Orders flow: Paid → Assigned → In Progress → Delivered.<br>• New staff must be approved before they can log in.<br>• Ask the AI assistant (🤖) for prices or help.</p></div>`; }
function vEarn(){ const s = currentStaff||{}, del = D('orders').filter(o=>o.status==='Delivered'); return `<div class="grid grid-3"><div class="card"><span class="tag">Delivered sales</span><h2>${fmt(sum(del.map(o=>o.total||0)))}</h2></div><div class="card"><span class="tag">Suggested salary</span><h2 style="color:var(--gold)">${fmt(salaryOf(s))}</h2></div><div class="card"><span class="tag">Code snippets</span><h2>${S.snips.filter(x=>x.staffId===s.id).length}</h2></div></div><p class="muted" style="margin-top:12px">Salary = $200 base + 10% of delivered sales + $2 per snippet.</p>`; }

const VIEWS = {exec:['Executive Dashboard',vExec],invoices:['Invoices',vInv],contacts:['Contacts',vContacts],companies:['Companies',vCompanies],leads:['Leads Dashboard',vLeads],pipeline:['Pipeline',vPipe],proposal:['Proposals',()=>vRec('proposal','Proposal')],contract:['Contracts',()=>vRec('contract','Contract')],estimate:['Estimations',()=>vRec('estimate','Estimation')],acts:['Activities',vActs],proj:['Project Dashboard',vProj],hr:['HR & Attendance',vHR],tickets:['Support Tickets',vTickets],appts:['Appointments',vAppts],email:['Email',vEmail],logs:['Activity Logs',vLogs],products:['Products',vProducts],discounts:['Discounts',vDisc],sec:['Security',vSec],reports:['Reports',vReports],settings:['Settings',vSettings],help:['Help Center',vHelp],earn:['Payments',vEarn]};
const MOVED = {admin:{mkt:'marketing',analytics:'marketing',orders:'orders',chats:'messages',staff:'staff',payments:'account'}, staff:{orders:'orders',code:'code',sales:'sales',analytics:'sales',profile:'profile'}};
const MOVEDT = {mkt:'Sales Overview',analytics:'Analytics',orders:'Deals / Orders',chats:'Chats',staff:'Staff Approvals',payments:'Payments',code:'Coding Panel',sales:'My Sales',profile:'My Profile'};
const CRM = [['contacts','👤','Contacts'],['companies','🏢','Companies'],['orders','🤝','Deals / Orders'],['leads','🎯','Leads'],['pipeline','🧭','Pipeline'],['proposal','📄','Proposals'],['contract','📑','Contracts'],['estimate','🧮','Estimations'],['invoices','🧾','Invoices']];
const MORE = [['products','🛍️','Products'],['discounts','🏷️','Discounts'],['reports','🗂️','Reports'],['settings','⚙️','Settings'],['help','❓','Help Center']];
const LAYOUTS = {g:'Layouts',ic:'🎛️',sub:[['th:light','Light layout'],['th:dark','Dark layout'],['th:auto','System layout']]};
const MENU_ADMIN = [{t:'MAIN MENU',items:[{g:'Dashboard',ic:'📊',sub:[['exec','Executive Dashboard'],['mkt','Sales Overview'],['leads','Leads Dashboard'],['proj','Project Dashboard'],['mkt','Revenue Summary'],['mkt','Growth Dashboard'],['orders','Deals Dashboard']]},{g:'Application',ic:'🧩',sub:[['chats','Chats'],['appts','Appointments'],['tickets','Support Tickets'],['email','Email']]},{g:'Super Admin',ic:'🛡️',sub:[['staff','Staff Approvals'],['hr','HR & Attendance'],['logs','Activity Logs'],['sec','Security']]},LAYOUTS]},{t:'CRM',items:CRM.concat([['payments','💳','Payments'],['analytics','📈','Analytics'],['acts','⚡','Activities']])},{t:'MORE',items:MORE}];
const MENU_STAFF = [{t:'MAIN MENU',items:[{g:'Dashboard',ic:'📊',sub:[['exec','Executive Dashboard'],['sales','Sales Overview'],['leads','Leads Dashboard'],['proj','Project Dashboard'],['sales','Revenue Summary'],['sales','Growth Dashboard'],['orders','Deals Dashboard']]},{g:'Application',ic:'🧩',sub:[['code','Coding Panel'],['email','Email']]},{g:'HR',ic:'🛡️',sub:[['hr','Attendance & Leave'],['profile','My Profile']]},LAYOUTS]},{t:'CRM',items:CRM.concat([['earn','💳','Payments'],['analytics','📈','Analytics'],['acts','⚡','Activities']])},{t:'MORE',items:MORE}];

/* ---- shell ---- */
function menuHTML(menu){
  return menu.map(sec=>`<div class="es-h">${sec.t}</div>` + sec.items.map(it=>Array.isArray(it)
    ? `<button class="es-item" data-v="${it[0]}"><span>${it[1]}</span>${it[2]}</button>`
    : `<button class="es-item" data-g="${it.g}"><span>${it.ic}</span>${it.g}<span style="margin-left:auto">▾</span></button><div class="es-sub" data-gs="${it.g}">${it.sub.map(s=>`<button class="es-item" data-v="${s[0]}">${s[1]}</button>`).join('')}</div>`).join('')).join('');
}
const RID = ()=>entRole==='admin' ? 'entAdmin' : 'entStaff';
function userBox(){ const n = entRole==='admin' ? 'Admin' : currentStaff.name, e = entRole==='admin' ? 'admin@stylez.tech' : currentStaff.email; return `<span class="av">${ini(n)}</span><div><b>${esc(n)}</b><br><span class="muted">${esc(e)}</span></div>`; }
function buildShell(){
  const rid = RID(), root = document.getElementById(rid); if(root.dataset.built) return; root.dataset.built = 1;
  const menu = entRole==='admin' ? MENU_ADMIN : MENU_STAFF, nm = entRole==='admin' ? 'Admin' : currentStaff.name;
  const ib = 'style="color:var(--text);border-color:var(--border)"';
  root.innerHTML = `<div class="ent"><aside class="es-side" id="${rid}S"><div class="brand" style="color:var(--gold);margin:4px 8px 6px"><div class="mark">ST</div>STYLEZ</div>${menuHTML(menu)}<div class="es-h"></div><div class="es-item" data-act="theme">🌙 Dark Mode <span class="sw"></span></div><div class="es-user" id="${rid}U">${userBox()}</div></aside>
  <section class="es-main"><div class="es-top"><button class="icon-btn es-burger" data-act="burger" ${ib}>☰</button><input type="text" placeholder="Search invoices, clients…" data-f="gsearch"><span class="es-sp"></span><button class="icon-btn" data-act="fs" title="Fullscreen" ${ib}>⛶</button><button class="icon-btn" data-act="theme" title="Theme" ${ib}>🌓</button><span style="position:relative"><button class="icon-btn" data-act="bell" title="Notifications" ${ib}>🔔</button><span class="cart-count hidden" id="${rid}Bd">0</span></span><button class="btn small" data-act="newOrder">+ Create Order</button><span class="av" title="${esc(nm)}">${ini(nm)}</span></div>
  <div class="flexrow" style="margin-bottom:10px"><div><div class="muted" id="${rid}Hi"></div><h2 id="${rid}T" style="margin:2px 0 0"></h2><div class="muted" id="${rid}Bc"></div></div><div style="display:flex;gap:8px"><select data-f="exp" style="width:auto"><option>Export</option><option value="csv">Invoices CSV</option><option value="pdf">PDF report</option></select><button class="icon-btn" data-act="refresh" ${ib}>⟳</button></div></div>
  <div id="${rid}Mv"></div><div id="${rid}Dyn"></div></section></div>`;
  const mv = root.querySelector('#'+rid+'Mv');
  document.querySelectorAll(entRole==='admin' ? '#adminDash [data-atabview]' : '#staffDash [data-stabview]').forEach(n=>mv.appendChild(n));
  root.querySelector('[data-gs]').classList.add('open');
}
function go(v){
  if(v.startsWith('th:')){ const m = v.slice(3); if(m==='auto') document.documentElement.removeAttribute('data-theme'); else document.documentElement.setAttribute('data-theme',m); localStorage.setItem('stylez_theme', m==='auto'?'':m); return; }
  entView = v; const rid = RID(), root = document.getElementById(rid), mvk = (MOVED[entRole]||{})[v];
  const title = mvk ? (MOVEDT[v]||v) : (VIEWS[v] ? VIEWS[v][0] : 'Page not found');
  root.querySelector('#'+rid+'T').textContent = title; root.querySelector('#'+rid+'Bc').textContent = 'Home › ' + title;
  root.querySelector('#'+rid+'Hi').textContent = greet() + ', ' + (entRole==='admin' ? 'Admin' : currentStaff.name.split(' ')[0]) + ' 👋 Welcome back to Stylez Technologies';
  root.querySelectorAll('.es-item[data-v]').forEach(b=>b.classList.toggle('on', b.dataset.v===v));
  const mv = root.querySelector('#'+rid+'Mv'); mv.querySelectorAll('.tabview').forEach(n=>n.classList.remove('active'));
  if(mvk){ const n = mv.querySelector('[data-atabview="'+mvk+'"],[data-stabview="'+mvk+'"]'); if(n) n.classList.add('active'); root.querySelector('#'+rid+'Dyn').innerHTML = ''; }
  else renderDyn();
  root.querySelector('#'+rid+'S').classList.remove('open');
}
function renderDyn(){ if(!entRole || (MOVED[entRole]||{})[entView]) return; const V = VIEWS[entView]; document.querySelector('#'+RID()+'Dyn').innerHTML = V ? V[1]() : errBox(404); }

/* ---- files, reports, demo data ---- */
async function saveFile(name,data){
  try{ const d = await claude.use('downloads'); if(d){ await d.save({filename:name, data}); return; } }catch(e){ if(e && e.code==='declined') return; }
  const a = document.createElement('a'); a.href = URL.createObjectURL(new Blob([data])); a.download = name; a.click();
}
async function pdfReport(){
  if(!window.jspdf){ toast('PDF engine is still loading — try again.'); return; }
  const doc = new window.jspdf.jsPDF(), m = metrics(); let y = 22;
  doc.setFontSize(18); doc.text('Stylez Technologies - Business Report', 14, y); doc.setFontSize(11); y += 10;
  ['Generated: '+new Date().toLocaleString(),'Revenue: $'+m.revT.toLocaleString(),'Clients: '+D('clients').length,'Orders: '+D('orders').length,'Delivered: '+D('orders').filter(o=>o.status==='Delivered').length,'Approved staff: '+S.staff.filter(s=>s.status==='approved').length,'Open support tickets: '+S.tickets.filter(t=>t.status!=='Closed').length,'Projects: '+D('projects').length].forEach(l=>{ doc.text(l,14,y); y += 8; });
  await saveFile('stylez-report.pdf', doc.output('arraybuffer'));
}
async function seedDemo(){
  window.muteBell = true; toast('Loading demo data…');
  const names = ['Arlene Mukasa','Robert Okello','Henry Ssemakula','Fox Nabirye','Devon Kato','Brooklyn Achieng','Kathryn Namatovu','Bessie Wanyama'], langs = ['JavaScript','Python','PHP','Java','SQL'], st = [], cl = [];
  for(let i=0;i<5;i++){ const r = await add('staff',{name:names[i],email:'staff'+(i+1)+'@stylez.demo',password:'demo',gender:i%2?'Female':'Male',dob:'199'+i+'-04-1'+i,langs:[langs[i],langs[(i+2)%5]],status:'approved',staffNo:'STZ-'+(1001+i),dept:['Engineering','Design','Marketing','Support','Engineering'][i],createdAt:nowIso()}); st.push({id:r.id,name:names[i]}); }
  for(let i=0;i<6;i++){ const n = names[(i+3)%8], r = await add('clients',{name:n,email:'client'+i+'@mail.demo',company:['Acme','Nile Tech','Savanna Co','Zuri Ltd','Kijani','Pearl Labs'][i],password:'demo',joinedAt:new Date(Date.now()-i*2*864e5).toISOString()}); cl.push({id:r.id,name:n,email:'client'+i+'@mail.demo'}); }
  for(let i=0;i<14;i++){ const p = PRODUCTS[(i*3)%PRODUCTS.length], c = cl[i%6], s = st[i%5], q = 1+(i%3), done = i%4!==0, created = new Date(Date.now()-i*864e5).toISOString();
    await add('orders',{clientId:c.id,clientName:c.name,clientEmail:c.email,items:[{id:p.id,name:p.name,price:p.price,qty:q}],total:p.price*q,status:done?'Delivered':(i%2?'In Progress':'Assigned'),staffId:s.id,staffName:s.name,createdAt:created,deliveredAt:done?created:''}); }
  for(const t of ['call','call','call','email','email','email','email','meeting','meeting']) await add('acts',{type:t,note:'Demo '+t,at:nowIso(),staffId:'admin'});
  await add('invoices',{clientName:cl[0].name,clientEmail:cl[0].email,qty:2,amount:640,dueAt:new Date(Date.now()-3*864e5).toISOString(),status:'Pending',createdAt:new Date(Date.now()-9*864e5).toISOString()});
  await add('invoices',{clientName:cl[1].name,clientEmail:cl[1].email,qty:1,amount:320,dueAt:new Date(Date.now()+6*864e5).toISOString(),status:'Pending',createdAt:nowIso()});
  setTimeout(()=>{ window.muteBell = false; }, 4000); toast('Demo data loaded ✓'); logA('Loaded demo data');
}

/* ---- notifications ---- */
function notifItems(){
  if(entRole==='admin') return S.logs.slice().sort((a,b)=>b.at.localeCompare(a.at)).slice(0,10).map(l=>[l.at, l.actor+' — '+l.action]);
  return D('orders').slice().sort((a,b)=>b.createdAt.localeCompare(a.createdAt)).slice(0,10).map(o=>[o.createdAt, 'Order from '+o.clientName+' · '+fmt(o.total)+' ('+(o.status||'Assigned')+')']);
}

/* ---- actions (clicks) ---- */
const SAVE = {
  inv:o=>add('invoices',{clientName:o.name,clientEmail:o.email,qty:+o.qty||1,amount:+o.amount||0,dueAt:new Date(Date.now()+(+o.days||14)*864e5).toISOString(),status:'Pending',createdAt:nowIso()}),
  act:o=>add('acts',{type:o.type,note:o.note,at:nowIso(),staffId:myId()}),
  proj:o=>{ const c = S.clients.find(x=>x.name===o.client), s = S.staff.find(x=>x.name===o.staff); return add('projects',{name:o.name,clientId:c?c.id:'',clientName:o.client,staffId:s?s.id:'',staffName:o.staff,deadline:o.deadline,progress:0,status:'Active',createdAt:nowIso()}); },
  leave:o=>add('leaves',{staffId:currentStaff.id,staffName:currentStaff.name,from:o.from,to:o.to,reason:o.reason,status:'Pending',at:nowIso()}),
  ticket:o=>add('tickets',{clientId:currentClient.id,clientName:currentClient.name,subject:o.subject,message:o.message,priority:o.priority,status:'Open',at:nowIso()}),
  appt:o=>add('appts',{clientId:currentClient.id,clientName:currentClient.name,service:o.service,date:o.date,time:o.time,note:o.note,status:'Pending',at:nowIso()})
};
document.body.addEventListener('click', async e=>{
  const q = s=>e.target.closest(s);
  try{
    let t;
    if(t = q('[data-g]')){ const s = t.parentElement.querySelector('[data-gs="'+t.dataset.g+'"]'); if(s) s.classList.toggle('open'); return; }
    if(t = q('.es-item[data-v]')){ go(t.dataset.v); return; }
    if(t = q('[data-itab]')){ inv.tab = t.dataset.itab; inv.page = 1; renderDyn(); return; }
    if(t = q('[data-pg]')){ inv.page = +t.dataset.pg; renderDyn(); return; }
    if(t = q('[data-ivv]')){ const p = t.dataset.ivv.split('|'); toast('Invoice '+p[0]+' · '+p[1]+' · '+fmt(+p[2])+' · '+p[3]); return; }
    if(t = q('[data-iv]')){ const p = t.dataset.iv.split('|'); await upd('invoices',p[0],{status:p[1]}); logA('Invoice marked '+p[1]); toast('Invoice '+p[1].toLowerCase()); return; }
    if(t = q('[data-adv]')){ const p = t.dataset.adv.split('|'); await upd('orders',p[0],{status:p[1],deliveredAt:p[1]==='Delivered'?nowIso():''}); logA('Moved order to '+p[1]); return; }
    if(t = q('[data-rs]')){ const p = t.dataset.rs.split('|'); await upd('recs',p[0],{status:p[1]}); logA('Record '+p[1]); return; }
    if(t = q('[data-tk]')){ const p = t.dataset.tk.split('|'); await upd('tickets',p[0],{status:p[1]}); logA('Ticket '+p[1]); return; }
    if(t = q('[data-tkr]')){ const id = t.dataset.tkr, v = (document.getElementById('rp-'+id)||{}).value; if(!v||!v.trim()){ toast('Type a reply first.'); return; } await upd('tickets',id,{reply:v.trim(),status:'In Progress'}); logA('Replied to ticket'); toast('Reply sent'); return; }
    if(t = q('[data-ap]')){ const p = t.dataset.ap.split('|'); await upd('appts',p[0],{status:p[1]}); logA('Appointment '+p[1]); return; }
    if(t = q('[data-lv]')){ const p = t.dataset.lv.split('|'); await upd('leaves',p[0],{status:p[1]}); logA('Leave '+p[1]); return; }
    if(t = q('[data-chk]')){
      const day = nowIso().slice(0,10), mine = S.attendance.find(a=>a.staffId===currentStaff.id && a.date===day);
      if(t.dataset.chk==='in'){ if(mine){ toast('Already checked in today.'); return; } await add('attendance',{staffId:currentStaff.id,staffName:currentStaff.name,date:day,inAt:nowIso(),outAt:''}); toast('Checked in ✓'); }
      else { if(!mine){ toast('Check in first.'); return; } await upd('attendance',mine.id,{outAt:nowIso()}); toast('Checked out ✓'); }
      return;
    }
    if(t = q('[data-save]')){
      const id = t.dataset.save, box = t.closest('[data-form]'), o = {};
      box.querySelectorAll('[data-k]').forEach(i=>o[i.dataset.k] = i.value.trim());
      const first = box.querySelector('[data-k]'); if(!first || !first.value.trim()){ toast('Please fill in the form.'); return; }
      if(id.startsWith('rec:')) await add('recs',{type:id.slice(4),title:o.title,client:o.client,amount:+o.amount||0,status:'Draft',staffId:myId(),at:nowIso()}); else await SAVE[id](o);
      logA('Created '+id.replace('rec:','')+' — '+(o.name||o.title||o.subject||o.note||o.service||''));
      toast('Saved ✓'); box.querySelectorAll('input[data-k]').forEach(i=>i.value = ''); return;
    }
    if(t = q('[data-act]')){
      const a = t.dataset.act.split('|');
      if(a[0]==='seed') await seedDemo();
      else if(a[0]==='followup'){ await add('acts',{type:'call',note:'Follow-up call: '+a[1],at:nowIso(),staffId:myId()}); toast('Follow-up logged'); }
      else if(a[0]==='pdf') await pdfReport();
      else if(a[0]==='csvinv') await saveFile('stylez-invoices.csv', csvInv());
      else if(a[0]==='csvcl') await saveFile('stylez-clients.csv', 'Name,Email,Company,Joined\n'+D('clients').map(c=>[c.name,c.email,c.company||'',dt(c.joinedAt)].map(x=>'"'+String(x).replace(/"/g,'""')+'"').join(',')).join('\n'));
      else if(a[0]==='target'){ localStorage.setItem('stylez_target', document.getElementById('setTarget').value||'10000'); toast('Target saved'); }
      else if(a[0]==='theme') document.getElementById('themeToggle').click();
      else if(a[0]==='burger') document.getElementById(RID()+'S').classList.toggle('open');
      else if(a[0]==='fs'){ if(document.fullscreenElement) document.exitFullscreen(); else document.documentElement.requestFullscreen().catch(()=>{}); }
      else if(a[0]==='refresh'){ lastSig = ''; renderDyn(); toast('Refreshed'); }
      else if(a[0]==='newOrder'){ if(entRole==='admin') go('orders'); else go('pipeline'); }
      else if(a[0]==='invadd'){ inv.add = !inv.add; renderDyn(); }
      else if(a[0]==='bell'){
        const n = document.getElementById('notif'), it = notifItems(); n.innerHTML = '<b>Notifications</b>' + (it.length ? it.map(x=>`<div>${esc(x[1])}<br><span class="muted">${new Date(x[0]).toLocaleString()}</span></div>`).join('') : '<div class="muted">Nothing new.</div>');
        n.classList.toggle('open'); localStorage.setItem('stylez_seen', nowIso());
      }
    }
  }catch(err){ toast('Action failed — please try again.'); }
});
document.body.addEventListener('change', async e=>{
  const t = e.target, f = t.dataset.f;
  try{
    if(f==='rv'){ rvR = +t.value; renderDyn(); }
    else if(f==='dy'){ dyY = +t.value; renderDyn(); }
    else if(f==='per'){ inv.per = +t.value; inv.page = 1; renderDyn(); }
    else if(f==='isearch'){ inv.q = t.value; inv.page = 1; renderDyn(); }
    else if(f==='gsearch'){ inv.q = t.value; inv.page = 1; if(t.value) go('invoices'); }
    else if(f==='exp'){ const v = t.value; t.value = 'Export'; if(v==='csv') await saveFile('stylez-invoices.csv', csvInv()); if(v==='pdf') await pdfReport(); }
    else if(t.dataset.assign){ const s = S.staff.find(x=>x.id===t.value); await upd('clients',t.dataset.assign,{assignedTo:t.value,assignedName:s?s.name:''}); logA('Assigned client to '+(s?s.name:'nobody')); toast('Client assigned'); }
    else if(t.dataset.dept){ await upd('staff',t.dataset.dept,{dept:t.value}); logA('Changed department to '+t.value); }
    else if(t.dataset.prog){ await upd('projects',t.dataset.prog,{progress:+t.value,status:+t.value>=100?'Done':'Active'}); logA('Project progress '+t.value+'%'); }
    else if(t.dataset.rate && t.value){ await upd('tickets',t.dataset.rate,{rating:+t.value}); toast('Thanks for your rating!'); }
  }catch(err){ toast('Could not save change.'); }
});

/* ---- client portal extra tabs ---- */
const mineInv = ()=>invRows(S.orders.filter(o=>o.clientId===currentClient.id), S.invoices.filter(i=>i.clientEmail===currentClient.email));
const CL = {
  projects:()=>{ const P = S.projects.filter(p=>p.clientId===currentClient.id); return '<h3>My Projects</h3>' + (P.length ? P.map(p=>`<div class="card" style="margin-bottom:12px"><div class="flexrow"><b>${esc(p.name)}</b><span class="tag">${p.status||'Active'}</span></div><p class="muted">Team: ${esc(p.staffName)} · Deadline ${dt(p.deadline)}</p><div class="hbar-track" style="height:12px"><div class="hbar-fill" style="width:${p.progress||0}%"></div></div><b style="color:var(--gold)">${p.progress||0}% complete</b></div>`).join('') : '<p class="muted">Your projects will appear here once our team starts work on your order.</p>'); },
  tickets:()=>'<h3>Support Tickets</h3>' + frm('ticket',[['subject','Subject'],['message','Describe the issue'],['priority','Priority','select',['Normal','High','Low']]],'Submit ticket') + tbl(['Subject','Status','Our reply','Rate'], S.tickets.filter(t=>t.clientId===currentClient.id).map(t=>[`<b>${esc(t.subject)}</b>`, `<span class="badge ${t.status==='Closed'?'b-ok':'b-warn'}">${t.status}</span>`, esc(t.reply||'—'), t.status==='Closed' ? (t.rating ? '⭐ '+t.rating : `<select data-rate="${t.id}"><option value="">Rate…</option>${[5,4,3,2,1].map(n=>`<option>${n}</option>`).join('')}</select>`) : '—'])),
  appts:()=>'<h3>Book an Appointment</h3>' + frm('appt',[['service','Service','select',PRODUCTS.map(p=>p.name)],['date','Date','date'],['time','Time','time'],['note','Note (optional)']],'Book') + tbl(['Service','Date','Time','Status'], S.appts.filter(a=>a.clientId===currentClient.id).map(a=>[esc(a.service), a.date, a.time, badge(a.status)])),
  invs:()=>'<h3>My Invoices</h3>' + tbl(['Invoice','Date','Due','Amount','Status'], mineInv().map(r=>[`<b>${r.id}</b>`, dt(r.created), dt(r.due), fmt(r.amt), badge(r.status)]))
};
function renderClientTab(){
  if(!currentClient) return; const b = document.querySelector('#portalDash .side-menu button.active'), n = b && b.dataset.tab, el = document.getElementById('cl-'+n);
  if(el && CL[n]) el.innerHTML = CL[n]();
}
document.querySelectorAll('#portalDash .side-menu button[data-tab]').forEach(b=>b.addEventListener('click', ()=>{ entSub(); setTimeout(renderClientTab,30); }));

/* ---- live refresh loop & role detection ---- */
setInterval(()=>{
  const aOn = !document.getElementById('adminDash').classList.contains('hidden'), sOn = !document.getElementById('staffDash').classList.contains('hidden');
  document.getElementById('entAdmin').classList.toggle('hidden', !aOn); document.getElementById('entStaff').classList.toggle('hidden', !sOn);
  const onAdmin = document.getElementById('page-admin').classList.contains('active'), onStaff = document.getElementById('page-staff').classList.contains('active');
  const prev = entRole; entRole = (onStaff && sOn && currentStaff) ? 'staff' : ((onAdmin && aOn) ? 'admin' : null);
  if(entRole && dbNS){
    entSub();
    const root = document.getElementById(RID());
    if(!root.dataset.built){ buildShell(); go('exec'); logA(entRole==='admin' ? 'Admin signed in' : 'Staff signed in'); }
    else if(entRole==='staff' && root.dataset.who!==currentStaff.id){ root.dataset.who = currentStaff.id; document.getElementById('entStaffU').innerHTML = userBox(); go('exec'); }
    if(!root.dataset.who && entRole==='staff') root.dataset.who = currentStaff.id;
    const seen = localStorage.getItem('stylez_seen') || '', n = notifItems().filter(x=>x[0]>seen).length, bd = document.getElementById(RID()+'Bd');
    if(bd){ bd.textContent = n; bd.classList.toggle('hidden', !n); }
  }
  if(currentClient) entSub();
  const sig = [entVer, entRole, ordersCache.length, staffOrders.length, staffList.map(x=>x.status+(x.staffNo||'')).join(), currentClient&&currentClient.id].join('|');
  if(sig!==lastSig){
    const ae = document.activeElement;
    if(ae && ae.closest && ae.closest('.es-main input,.es-main select,.es-main textarea,[id^="cl-"] input,[id^="cl-"] select,[id^="cl-"] textarea')) { lastSig = ''; return; }
    lastSig = sig; renderDyn(); renderClientTab();
  }
}, 1200);

/* ---- security: session expiry ---- */
let idleT;
function idleReset(){ clearTimeout(idleT); idleT = setTimeout(()=>{ ['adminLogoutBtn','stLogout','logoutBtn'].forEach(id=>{ const b = document.getElementById(id); if(b && b.offsetParent!==null){ b.click(); toast('Session expired for security. Please log in again.'); } }); }, 15*60*1000); }
['click','keydown','mousemove','touchstart'].forEach(ev=>document.addEventListener(ev, idleReset, {passive:true})); idleReset();
setTimeout(()=>document.getElementById('splash').classList.add('gone'), 900);

/* ---- AI assistant (full-screen, blue) ---- */
const aiF = document.getElementById('aiFull'); let aiHist = [], aiMicOn = false;
function aiName(){ return currentClient ? currentClient.name : (currentStaff ? currentStaff.name : 'Guest'); }
function aiRight(){
  const mine = currentClient ? S.orders.filter(o=>o.clientId===currentClient.id) : [], done = mine.filter(o=>o.status==='Delivered').length, pct = mine.length ? Math.round(done/mine.length*100) : 0;
  document.getElementById('aiRing').setAttribute('stroke-dasharray', (pct/100*553)+' 553'); document.getElementById('aiPct').textContent = pct+'%';
  document.getElementById('aiS1').textContent = done; document.getElementById('aiS2').textContent = currentClient ? S.projects.filter(p=>p.clientId===currentClient.id && p.status!=='Done').length : 0; document.getElementById('aiS3').textContent = currentClient ? S.tickets.filter(t=>t.clientId===currentClient.id).length : 0;
}
function openAI(){
  entSub(); const nm = aiName();
  document.getElementById('aiHello').innerHTML = greet() + ', <span>' + esc(nm.split(' ')[0]) + '!</span> 👋';
  document.getElementById('aiUser').textContent = nm; document.getElementById('aiAv').textContent = nm.split(' ').map(w=>w[0]).slice(0,2).join('').toUpperCase();
  aiF.classList.add('open'); aiRight();
}
function aiBubble(t,c){ const l = document.getElementById('aiLog'), d = document.createElement('div'); d.className = 'ab '+c; d.textContent = t; l.appendChild(d); l.scrollTop = l.scrollHeight; aiF.classList.add('chatting'); document.getElementById('aiNotes').classList.add('hidden'); return d; }
async function aiAsk(text){
  text = (text||'').trim(); if(!text) return; aiBubble(text,'me'); const wait = aiBubble('Typing…','ai'); await capReady; let reply = null;
  if(sampleNS){ try{
    const sys = 'You are the Stylez AI Concierge for Stylez Technologies, a digital agency. Be warm and concise (under 90 words). Every service is $10 off. Use ONLY this price sheet and never invent prices:\n' + priceSheetText() + '\nCustomer: ' + aiName() + '.';
    const turns = aiHist.slice(-6); while(turns.length && turns[0].role!=='user') turns.shift(); turns.push({role:'user', content: sys + '\n\nCustomer message: ' + text});
    const res = await sampleNS(turns, {modelTier:'quick', cache:false}); reply = res && res.text ? res.text.trim() : null;
  }catch(e){ reply = null; } }
  if(!reply) reply = fallbackAiReply(text);
  wait.textContent = reply; aiHist.push({role:'user',content:text},{role:'assistant',content:reply});
}
document.getElementById('aiFab').addEventListener('click', openAI);
document.getElementById('aiXClose').onclick = ()=>aiF.classList.remove('open');
document.getElementById('aiFullSend').onclick = ()=>{ const i = document.getElementById('aiFullIn'); const v = i.value; i.value = ''; aiAsk(v); };
document.getElementById('aiFullIn').addEventListener('keydown', e=>{ if(e.key==='Enter') document.getElementById('aiFullSend').click(); });
document.getElementById('aiNoteTx').value = localStorage.getItem('stylez_notes') || '';
document.getElementById('aiNoteTx').addEventListener('input', e=>localStorage.setItem('stylez_notes', e.target.value));
document.getElementById('aiMic').onclick = async ()=>{
  try{ const d = await claude.use('dictation'); if(!d){ toast('Voice input is not available here.'); return; }
    if(!aiMicOn){ aiMicOn = true; d.onFinal(({text})=>{ const i = document.getElementById('aiFullIn'); i.value += (i.value?' ':'') + text; }); }
    await d.start(); toast('Listening…'); }catch(e){ toast('Voice input is not available here.'); }
};
aiF.addEventListener('click', e=>{
  let t;
  if(t = e.target.closest('[data-ask]')){ e.preventDefault(); aiAsk(t.dataset.ask); return; }
  if(t = e.target.closest('[data-pill]')){ const p = t.dataset.pill, i = document.getElementById('aiFullIn');
    if(p==='search'){ i.value = 'Find me a service for '; i.focus(); }
    else if(p==='image') aiBubble('Image generation isn\'t available yet. I can help with services, pricing, estimates and projects.','ai');
    else if(p==='brain') aiAsk('Brainstorm 5 website and marketing ideas for my business using your services.');
    else aiAsk('What else can you help me with?'); return; }
  if(t = e.target.closest('[data-ainav]')){ e.preventDefault(); const n = t.dataset.ainav;
    aiF.querySelectorAll('.ai-nav button[data-ainav]').forEach(b=>b.classList.toggle('on', b===t));
    const leave = tab=>{ aiF.classList.remove('open'); navTo('portal'); if(tab && currentClient) switchTab(tab); };
    if(n==='chat'){ document.getElementById('aiNotes').classList.add('hidden'); }
    else if(n==='dash') leave(); else if(n==='tasks') leave('projects'); else if(n==='cal') leave('appts'); else if(n==='set') leave('profile');
    else if(n==='notes'){ document.getElementById('aiNotes').classList.remove('hidden'); aiF.classList.remove('chatting'); }
    else if(n==='int') document.getElementById('aiRight').scrollIntoView({behavior:'smooth'});
    else if(n==='theme') document.getElementById('themeToggle').click(); return; }
  if(t = e.target.closest('.ai-task')) t.classList.toggle('done');
});

/* ---- 404 ---- */
function show404(){ document.querySelectorAll('.page').forEach(p=>p.classList.remove('active')); document.getElementById('page-404').classList.add('active'); }

function renderSignupChart(docs){
  const el = document.getElementById('mkChartSignups'); if(!el) return;
  const days = []; for(let i=6;i>=0;i--){ const d = new Date(); d.setDate(d.getDate()-i); days.push(d.toISOString().slice(0,10)); }
  const counts = days.map(k=>docs.filter(d=>(d.data().joinedAt||'').slice(0,10)===k).length);
  const max = Math.max(1, ...counts);
  el.innerHTML = '<div class="bar-chart">' + counts.map((c,i)=>`<div class="bar-col"><b>${c}</b><div class="bar" style="height:${c/max*100}%"></div>${days[i].slice(5)}</div>`).join('') + '</div>';
}
function renderRevenueChart(docs){
  const el = document.getElementById('mkChartRevenue'); if(!el) return;
  const by = {};
  docs.forEach(d=>(d.data().items||[]).forEach(i=>{ const p = PRODUCTS.find(x=>x.id===i.id); const k = p ? p.cat : 'Other'; by[k] = (by[k]||0) + i.price*i.qty; }));
  const rows = Object.entries(by).sort((a,b)=>b[1]-a[1]); const max = Math.max(1, ...rows.map(r=>r[1]));
  el.innerHTML = rows.length ? rows.map(r=>`<div class="hbar"><div class="flexrow"><span>${r[0]}</span><b>${fmt(r[1])}</b></div><div class="hbar-track"><div class="hbar-fill" style="width:${r[1]/max*100}%"></div></div></div>`).join('') : '<p class="muted">Revenue by service appears after the first order.</p>';
}
function escapeHtml(s){ return (s||'').replace(/[&<>"']/g, c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c])); }

/* ---------- CALCULATOR ---------- */
let calcClientBuilt = false;
function buildEstimator(){
  const m = document.getElementById('estimator'); if(!m || m.dataset.built) return; m.dataset.built = 1;
  m.innerHTML = '<h3>Project Estimator</h3><p class="muted">Tick services to see your total.</p>' + PRODUCTS.map(p=>`<div class="est-row"><label><input type="checkbox" data-est="${p.id}"> ${p.name}</label><span>${fmt(p.price)}</span></div>`).join('') + '<div class="flexrow" style="margin-top:14px;"><b>Estimated Total</b><b id="estTotal" style="color:var(--gold);font-size:20px;">$0</b></div><button class="btn" id="estAdd" style="width:100%;margin-top:12px;">Add Selected to Cart</button>';
  const upd = ()=>{ let t = 0; m.querySelectorAll('[data-est]:checked').forEach(c=>t += PRODUCTS.find(p=>p.id===c.dataset.est).price); document.getElementById('estTotal').textContent = fmt(t); };
  m.addEventListener('change', upd);
  document.getElementById('estAdd').addEventListener('click', ()=>{
    const ch = m.querySelectorAll('[data-est]:checked');
    if(!ch.length){ toast('Select at least one service.'); return; }
    ch.forEach(c=>{ const id = c.dataset.est; const ex = cart.find(x=>x.id===id); if(ex) ex.qty++; else cart.push({id, qty:1}); c.checked = false; });
    upd(); updateCartUI(); toast('Added to cart!');
  });
}
function buildCalculator(mountId){
  const mount = document.getElementById(mountId);
  mount.innerHTML = `<div class="calc-display" id="${mountId}_disp">0</div>
  <div class="calc-grid">
    <button data-c="clear">C</button><button data-c="back">⌫</button><button data-c="%">%</button><button class="op" data-c="/">÷</button>
    <button data-c="7">7</button><button data-c="8">8</button><button data-c="9">9</button><button class="op" data-c="*">×</button>
    <button data-c="4">4</button><button data-c="5">5</button><button data-c="6">6</button><button class="op" data-c="-">−</button>
    <button data-c="1">1</button><button data-c="2">2</button><button data-c="3">3</button><button class="op" data-c="+">+</button>
    <button data-c="0" class="wide">0</button><button data-c=".">.</button><button class="eq" data-c="=">=</button>
  </div>`;
  let expr = '';
  const disp = document.getElementById(mountId+'_disp');
  mount.querySelectorAll('[data-c]').forEach(btn=>{
    btn.addEventListener('click', ()=>{
      const c = btn.dataset.c;
      if(c==='clear'){ expr=''; }
      else if(c==='back'){ expr = expr.slice(0,-1); }
      else if(c==='='){
        try{ if(!/^[0-9+\-*/.% ]+$/.test(expr)) throw 0; expr = String(Function('"use strict";return ('+expr.replace(/%/g,'/100')+')')()); }
        catch(e){ expr = 'Error'; }
      } else { expr = expr==='Error' ? c : expr + c; }
      disp.textContent = expr || '0';
    });
  });
}

/* ---------- AI ASSISTANT ---------- */
const aiFab = document.getElementById('aiFab'), aiPanel = document.getElementById('aiPanel');
let aiOpened = false, aiHistory = [], aiGreeted = false;
aiFab.addEventListener('click', ()=>{
  aiPanel.classList.toggle('open');
  if(!aiOpened){ aiOpened = true; if(!aiGreeted) aiGreet(); }
});
document.getElementById('aiClose').addEventListener('click', ()=>aiPanel.classList.remove('open'));

function priceSheetText(){
  return PRODUCTS.map(p=> `${p.name} (${p.cat}): ${fmt(p.price)} ${p.unit}`).join('\n');
}
function addAiMsg(text, who){
  const wrap = document.getElementById('aiMsgs');
  const div = document.createElement('div');
  div.className = 'msg ' + (who==='ai' ? 'them' : 'me');
  div.textContent = text;
  wrap.appendChild(div);
  wrap.scrollTop = wrap.scrollHeight;
  aiHistory.push({role: who==='ai'?'assistant':'user', content:text});
  if(aiHistory.length>12) aiHistory = aiHistory.slice(-12);
}
async function aiGreet(){
  aiGreeted = true;
  const name = currentClient ? currentClient.name.split(' ')[0] : null;
  const greeting = name
    ? `Hi ${name}, welcome to Stylez Technologies! 👋 I'm your AI concierge. Ask me about pricing for websites, software configuration, marketing, apps, branding, or support — I'm happy to help.`
    : `Hi there, welcome to Stylez Technologies! 👋 I'm your AI concierge. Ask me about pricing for websites, software configuration, marketing, apps, branding, or support. Sign up in the Client Portal to place an order.`;
  addAiMsg(greeting, 'ai');
}
function aiGreetClient(){
  if(aiOpened && currentClient){
    addAiMsg(`Great to see you, ${currentClient.name.split(' ')[0]}! Let me know if you'd like a quote or have questions about any service.`, 'ai');
  }
}
document.getElementById('aiSend').addEventListener('click', aiSend);
document.getElementById('aiInput').addEventListener('keydown', (e)=>{ if(e.key==='Enter') aiSend(); });
async function aiSend(){
  const input = document.getElementById('aiInput');
  const text = input.value.trim();
  if(!text) return;
  input.value = '';
  addAiMsg(text, 'user');
  document.getElementById('aiTyping').classList.remove('hidden');
  await capReady;
  let reply = null;
  if(sampleNS){
    try{
      const sys = `You are the Stylez AI Concierge for Stylez Technologies, a digital agency. Be warm, concise (under 90 words), and helpful. Greet by name if given. Use this exact price sheet when discussing prices — never invent prices:\n${priceSheetText()}\nCurrent client: ${currentClient ? currentClient.name+' ('+currentClient.email+')' : 'not logged in / visitor'}.`;
      const turns = [{role:'user', content: sys}].concat(aiHistory.slice(-8));
      const res = await sampleNS(turns, {modelTier:'quick', cache:false});
      reply = res && res.text ? res.text.trim() : null;
    }catch(e){ reply = null; }
  }
  if(!reply){ reply = fallbackAiReply(text); }
  document.getElementById('aiTyping').classList.add('hidden');
  addAiMsg(reply, 'ai');
}
function fallbackAiReply(text){
  const t = text.toLowerCase();
  const hit = PRODUCTS.find(p=> t.includes(p.name.toLowerCase()) || t.includes(p.id.split('-')[0]) || t.includes(p.cat.toLowerCase().split(' ')[0]));
  if(hit) return `${hit.name} is ${fmt(hit.price)} (${hit.unit}). ${hit.desc} Want me to add it to your cart from the Services tab?`;
  if(t.includes('price') || t.includes('cost') || t.includes('how much')){
    return "Every service is $10 off right now! Websites from $489, Software Configuration from $189, Digital Marketing from $289/mo, Mobile Apps from $3,489, Branding from $339, and Support from $139/mo. Ask about a specific service for exact pricing!";
  }
  if(t.includes('hello') || t.includes('hi') || t.includes('hey')) return "Hello! I'm the Stylez AI Concierge — ask me about any of our services or pricing.";
  return "I can help with pricing on Website Development, Software Configuration, Digital Marketing, Mobile Apps, Branding, and Support Plans. Which service interests you?";
}

/* ---------- ESC closes modals ---------- */
document.addEventListener('keydown', (e)=>{
  if(e.key==='Escape'){ document.getElementById('payModal').classList.remove('open'); closeCart(); }
});
/* ===== STYLEZ 3.0 ENTERPRISE MODULES ===== */
const U3 = {ai:[{r:'ai',t:"Hello, I'm STYLEZ AI. I read your live company data. Try: monthly report, pending orders, overdue items, staff performance, marketing strategy, or draft a customer reply."}]};
const u3Months = n=>{ const o=[]; for(let i=n-1;i>=0;i--){ const d=new Date(); d.setDate(1); d.setMonth(d.getMonth()-i); o.push(d.toISOString().slice(0,7)); } return o; };
const u3Stage = o=> o.status==='Delivered'?'Completed' : o.status==='Cancelled'?'Cancelled' : o.status==='Review'?'Under Review' : (o.status==='In Progress'||o.status==='Assigned')?'In Progress' : 'New';
const U3ST = {'New':'Paid','Under Review':'Review','In Progress':'In Progress','Completed':'Delivered','Cancelled':'Cancelled'};
const u3Cat = o=>{ const p = PRODUCTS.find(x=>o.items&&o.items[0]&&x.id===o.items[0].id); return p?p.cat:'Other'; };
const u3Tile = (ic,l,v,s)=>`<div class="kpi"><div class="kh"><span class="kic">${ic}</span><b>${l}</b></div><div class="kpi-v">${v}</div><div class="ks">${s||''}</div></div>`;
function u3Bars(L,SR){ const W=520,H=160,m=Math.max(1,...SR.flatMap(s=>s.v)),g=W/L.length,bw=Math.min(22,(g-8)/SR.length);
  return `<svg viewBox="0 0 ${W} ${H+22}" style="width:100%">${L.map((l,i)=>SR.map((s,j)=>{ const h=s.v[i]/m*H; return `<rect x="${i*g+(g-bw*SR.length)/2+j*bw}" y="${H-h}" width="${bw-2}" height="${Math.max(1,h)}" rx="3" fill="${s.c}"><title>${s.n}: ${fmt(Math.round(s.v[i]))}</title></rect>`; }).join('')+`<text x="${i*g+g/2}" y="${H+15}" font-size="11" text-anchor="middle" fill="currentColor">${l.slice(5)}</text>`).join('')}</svg><div class="muted" style="font-size:12px">${SR.map(s=>`<span style="color:${s.c}">■</span> ${s.n}`).join(' &nbsp; ')}</div>`; }
function u3H(rows){ const m=Math.max(1,...rows.map(r=>r[1])); return rows.length ? rows.map(r=>`<div style="margin:7px 0;font-size:13px"><div class="flexrow"><span>${esc(r[0])}</span><b>${r[2]||r[1]}</b></div><div style="height:7px;border-radius:6px;background:var(--surface-2)"><div style="height:7px;border-radius:6px;width:${r[1]/m*100}%;background:linear-gradient(90deg,var(--gold),var(--gold-bright))"></div></div></div>`).join('') : '<p class="muted">No data yet.</p>'; }
function u3Fin(){ const M=u3Months(6), ap=S.staff.filter(s=>s.status==='approved').length, camp=S.recs.filter(r=>r.type==='campaign');
  const inc=M.map(k=>sum(S.orders.filter(o=>(o.createdAt||'').slice(0,7)===k).map(o=>o.total||0))+sum(S.invoices.filter(i=>i.status==='Completed'&&(i.createdAt||'').slice(0,7)===k).map(i=>i.amount||0)));
  const exp=M.map(k=>ap*200+sum(camp.filter(c=>(c.at||'').slice(0,7)===k).map(c=>+c.amount||0)));
  return {M,inc,exp,rev:sum(inc),ex:sum(exp)}; }
function u3Dormant(){ const cut=new Date(Date.now()-14*864e5).toISOString().slice(0,10); return S.staff.filter(s=>s.status==='approved' && !S.attendance.some(a=>a.staffId===s.id&&a.date>=cut)); }
function vCmd(){ const f=u3Fin(), O=S.orders, cats={}, dm=u3Dormant();
  O.forEach(o=>{ const c=u3Cat(o); cats[c]=(cats[c]||0)+1; });
  const cg=u3Months(6).map(k=>S.clients.filter(c=>(c.joinedAt||'').slice(0,7)===k).length);
  return `<div class="grid grid-4" style="margin-bottom:16px">${u3Tile('💰','Revenue',fmt(f.rev),'last 6 months')}${u3Tile('📉','Expenses',fmt(f.ex),'payroll base + campaigns (est.)')}${u3Tile('🏆','Net profit',fmt(f.rev-f.ex),'')}${u3Tile('👥','Clients',S.clients.length,'')}${u3Tile('📁','Active projects',S.projects.filter(p=>p.status!=='Done').length,'')}${u3Tile('⏳','Pending orders',O.filter(o=>!['Delivered','Cancelled'].includes(o.status)).length,'')}${u3Tile('✅','Completed orders',O.filter(o=>o.status==='Delivered').length,'')}${u3Tile('🎫','Open tickets',S.tickets.filter(t=>t.status!=='Closed').length,'')}</div>
  <div class="grid grid-2"><div class="card"><h3>Revenue vs expenses by month</h3>${u3Bars(f.M,[{n:'Income',c:'#c9962f',v:f.inc},{n:'Expenses',c:'#8c2f2f',v:f.exp}])}</div>
  <div class="card"><h3>Customer acquisition</h3>${u3Bars(f.M,[{n:'New clients',c:'#3f7a4a',v:cg}])}</div>
  <div class="card"><h3>Orders by department</h3>${u3H(Object.entries(cats).map(([k,v])=>[k,v]))}</div>
  <div class="card"><h3>Staff performance</h3>${u3H(S.staff.filter(s=>s.status==='approved').map(s=>[s.name,salesOf(s),fmt(salesOf(s))]).sort((a,b)=>b[1]-a[1]).slice(0,6))}</div></div>
  <div class="card" style="margin-top:16px"><h3>⚠ Dormant staff — admin review</h3><p>No attendance in 14 days. Flagged for review only; no employment action is taken automatically.</p>${dm.length?dm.map(s=>`<span class="tag">${esc(s.name)} · ${esc(s.dept||'—')}</span> `).join(''):'<span class="badge b-ok">All staff active</span>'}</div>`; }
function vFlow(){ const A=S.staff.filter(s=>s.status==='approved'), cols=Object.keys(U3ST);
  return `<p class="muted">Client orders flow left to right. Assigning a worker puts the order in their staff portal and logs a notification.</p><div class="u3k">${cols.map(c=>{ const L=S.orders.filter(o=>u3Stage(o)===c).sort((a,b)=>(b.createdAt||'').localeCompare(a.createdAt||''));
    return `<div class="u3col"><h4>${c}<span class="tag">${L.length}</span></h4>${L.map(o=>`<div class="u3o"><b>${esc(o.clientName)}</b><br>${esc((o.items&&o.items[0]&&o.items[0].name)||'Order')} · ${fmt(o.total||0)}<br><select data-u3as="${o.id}"><option value="">Assign worker…</option>${A.map(s=>`<option value="${s.id}" ${o.staffId===s.id?'selected':''}>${esc(s.name)}</option>`).join('')}</select><br>${cols.filter(x=>x!==c).map(x=>`<button class="btn small ${x==='Cancelled'?'ghost':''}" data-u3mv="${o.id}|${x}">${x==='Completed'?'✓ Complete':'→ '+x}</button>`).join('')}</div>`).join('')||'<p class="muted" style="font-size:12px">Empty</p>'}</div>`; }).join('')}</div>`; }
function vMkc(){ const C=S.recs.filter(r=>r.type==='campaign'), tot=sum(C.map(c=>+c.amount||0)), ch={};
  C.forEach(c=>{ ch[c.client||'Other']=(ch[c.client||'Other']||0)+(+c.amount||0); });
  const m30=S.clients.filter(c=>(c.joinedAt||'')>new Date(Date.now()-30*864e5).toISOString()).length;
  return `<div class="grid grid-4" style="margin-bottom:16px">${u3Tile('📣','Campaigns',C.length,C.filter(c=>c.status==='Active').length+' active')}${u3Tile('💵','Marketing budget',fmt(tot),'')}${u3Tile('🎯','New clients (30d)',m30,'')}${u3Tile('🔁','Order per client',S.clients.length?(S.orders.length/S.clients.length).toFixed(1):'0','conversion')}</div>`
  + frm('rec:campaign',[['title','Campaign name'],['client','Channel (Facebook, WhatsApp, Radio…)'],['amount','Budget (USD)','number']],'Create campaign')
  + tbl(['Campaign','Channel','Budget','Status','Date',''],C.map(r=>[`<b>${esc(r.title)}</b>`,esc(r.client),fmt(+r.amount||0),`<span class="badge ${r.status==='Active'?'b-ok':r.status==='Draft'?'b-off':'b-warn'}">${r.status}</span>`,dt(r.at),r.status==='Draft'?`<button class="btn small" data-rs="${r.id}|Active">Launch</button>`:r.status==='Active'?`<button class="btn small ghost" data-rs="${r.id}|Ended">End</button>`:'']))
  + `<div class="card" style="margin-top:16px"><h3>Budget by channel</h3>${u3H(Object.entries(ch).map(([k,v])=>[k,v,fmt(v)]))}</div>`; }
function u3Answer(q){ q=q.toLowerCase(); const O=S.orders, pend=O.filter(o=>!['Delivered','Cancelled'].includes(o.status)), f=u3Fin(), now=nowIso();
  if(/report|month|activit/.test(q)){ const mk=now.slice(0,7), mo=O.filter(o=>(o.createdAt||'').slice(0,7)===mk); return `Report for ${mk}\n• Orders: ${mo.length} (${fmt(sum(mo.map(o=>o.total||0)))})\n• Delivered all-time: ${O.filter(o=>o.status==='Delivered').length}, pending: ${pend.length}\n• Clients: ${S.clients.length}; open tickets: ${S.tickets.filter(t=>t.status!=='Closed').length}\n• 6-month income ${fmt(f.rev)} vs est. expenses ${fmt(f.ex)} = ${fmt(f.rev-f.ex)}\n• Active staff: ${S.staff.filter(s=>s.status==='approved').length}`; }
  if(/pending|order/.test(q)) return pend.length ? `${pend.length} pending orders worth ${fmt(sum(pend.map(o=>o.total||0)))}:\n`+pend.slice(0,8).map(o=>`• ${o.clientName} — ${(o.items&&o.items[0]&&o.items[0].name)||'Order'} (${u3Stage(o)}${o.staffName?', '+o.staffName:', unassigned'})`).join('\n') : 'No pending orders. 🎉';
  if(/overdue|late|deadline/.test(q)){ const t=now.slice(0,10), oi=S.invoices.filter(i=>i.status==='Pending'&&i.dueAt&&i.dueAt<now), op=S.projects.filter(p=>p.status!=='Done'&&p.deadline&&p.deadline<t); return `Overdue invoices: ${oi.length} (${fmt(sum(oi.map(i=>i.amount||0)))})\n`+oi.slice(0,5).map(i=>`• ${i.clientName} ${fmt(i.amount||0)}`).join('\n')+`\nOverdue projects: ${op.length}\n`+op.slice(0,5).map(p=>`• ${p.name} (due ${p.deadline})`).join('\n'); }
  if(/staff|perform|dormant|employee/.test(q)){ const top=S.staff.filter(s=>s.status==='approved').map(s=>[s.name,salesOf(s)]).sort((a,b)=>b[1]-a[1]).slice(0,3), dm=u3Dormant(); return 'Top performers:\n'+(top.map(t=>`• ${t[0]} — ${fmt(t[1])} delivered`).join('\n')||'• none yet')+`\nDormant (14d no attendance): ${dm.map(s=>s.name).join(', ')||'none'}. Please review before any employment decision.`; }
  if(/market|strateg|campaign|promo/.test(q)){ const c={}; O.forEach(o=>{const k=u3Cat(o); c[k]=(c[k]||0)+1;}); const top=Object.entries(c).sort((a,b)=>b[1]-a[1])[0]; return `Strategy ideas:\n• Double down on ${top?top[0]:'your best-selling service'} — it leads your orders.\n• Run a WhatsApp + Facebook referral campaign for returning clients.\n• Offer bundles: Website + Branding.\n• Follow up every client with an unpaid invoice before pitching new work.\nBudget so far: ${fmt(sum(S.recs.filter(r=>r.type==='campaign').map(r=>+r.amount||0)))}.`; }
  if(/reply|customer|respond|email/.test(q)) return `Draft reply:\n"Hello, thank you for choosing Stylez Technologies. We've received your request and our team is reviewing it now. You can follow progress from your client portal, and we'll update you as soon as a specialist is assigned. Kind regards, Stylez Technologies Support."`;
  return 'I can help with: monthly report, pending orders, overdue items, staff performance, marketing strategy, or a customer reply.'; }
function vAi(){ return `<div class="card"><div class="u3chips">${['Monthly report','Pending orders','Overdue items','Staff performance','Marketing strategy','Draft customer reply'].map(x=>`<button class="btn small secondary" data-u3q="${x}">${x}</button>`).join('')}</div><div class="u3chat" id="u3chat">${U3.ai.map(m=>`<div class="u3m ${m.r}">${esc(m.t)}</div>`).join('')}</div><div style="display:flex;gap:8px"><input type="text" id="u3in" placeholder="Ask STYLEZ AI about your company…" data-f="u3in"><button class="btn" data-u3send="1">Send</button></div></div>`; }
function vCal(){ const t=nowIso().slice(0,10), E=[]; S.appts.forEach(a=>E.push([a.date,'Appointment',esc(a.service+' — '+a.clientName)+' '+(a.time||'')])); S.projects.filter(p=>p.status!=='Done'&&p.deadline).forEach(p=>E.push([p.deadline,'Deadline',esc(p.name)])); S.invoices.filter(i=>i.status==='Pending'&&i.dueAt).forEach(i=>E.push([i.dueAt.slice(0,10),'Invoice due',esc(i.clientName)+' '+fmt(i.amount||0)]));
  return tbl(['Date','Type','Details',''],E.sort((a,b)=>a[0].localeCompare(b[0])).slice(0,40).map(e=>[e[0],`<span class="tag">${e[1]}</span>`,e[2],e[0]<t?'<span class="badge b-off">Overdue</span>':e[0]===t?'<span class="badge b-warn">Today</span>':''])); }
Object.assign(VIEWS,{cmd:['Command Centre',vCmd],flow:['Order Workflow',vFlow],mkc:['Marketing Centre',vMkc],stai:['STYLEZ AI',vAi],cal:['Calendar & Events',vCal]});
MENU_ADMIN.splice(1,0,{t:'ENTERPRISE 3.0',items:[['cmd','🚀','Command Centre'],['flow','🔄','Order Workflow'],['mkc','📣','Marketing Centre'],['stai','✨','STYLEZ AI'],['cal','📅','Calendar & Events']]});
function u3Ask(q){ if(!q.trim()) return; U3.ai.push({r:'me',t:q},{r:'ai',t:u3Answer(q)}); lastSig=''; renderDyn(); const c=document.getElementById('u3chat'); if(c) c.scrollTop=c.scrollHeight; }
document.body.addEventListener('click', async e=>{ const t=e.target.closest('[data-u3mv],[data-u3q],[data-u3send],#u3col'); if(!t||entRole!=='admin') return;
  try{ if(t.dataset.u3mv){ const [id,st]=t.dataset.u3mv.split('|'); await upd('orders',id,{status:U3ST[st],deliveredAt:st==='Completed'?nowIso():''}); logA('Order moved to '+st); toast('Order → '+st); }
  else if(t.dataset.u3q) u3Ask(t.dataset.u3q); else if(t.dataset.u3send){ const i=document.getElementById('u3in'); u3Ask(i.value); } }catch(err){ toast('Action failed.'); } });
document.body.addEventListener('change', async e=>{ const t=e.target; if(!t.dataset.u3as) return; const s=S.staff.find(x=>x.id===t.value); await upd('orders',t.dataset.u3as,{staffId:t.value,staffName:s?s.name:'',status:s?'Assigned':'Paid'}); logA('Assigned order to '+(s?s.name:'nobody')+' — worker notified'); toast(s?'Assigned to '+s.name:'Unassigned'); });
document.body.addEventListener('keydown', e=>{ if(e.key==='Enter'&&e.target.id==='u3in') u3Ask(e.target.value); });
setInterval(()=>{ const top=document.querySelector('#entAdmin .es-top'); if(!top||document.getElementById('u3clock')) return;
  const c=document.createElement('span'); c.id='u3clock'; c.className='u3clock'; top.insertBefore(c,top.querySelector('.es-sp'));
  const b=document.createElement('button'); b.className='icon-btn'; b.textContent='⇔'; b.title='Collapse sidebar'; b.style.cssText='color:var(--text);border-color:var(--border)'; b.onclick=()=>document.querySelector('#entAdmin .ent').classList.toggle('u3c'); top.insertBefore(b,top.firstChild);
  const tick=()=>{ c.textContent=''; }; tick(); setInterval(tick,30000); },1500);
/* ===== CLIENT PORTAL 3.0 ===== */
const LEAD = [['Nkurunziza Hillary','Founder'],['Mugisa Anthony','Marketing Manager']];
const LEADHTML = ()=>`<div class="u3lead">${LEAD.map(l=>`<div><b>${l[0]}</b>${l[1]}, Stylez Technologies</div>`).join('')}</div>`;
const eatParts = ()=>{ const f=(o)=>new Intl.DateTimeFormat('en-GB',Object.assign({timeZone:'Africa/Kampala'},o)).format(new Date()); return {date:f({weekday:'long'})+', '+f({day:'numeric',month:'long',year:'numeric'}), time:f({hour:'2-digit',minute:'2-digit',second:'2-digit',hour12:false})}; };
const meC = ()=> currentClient ? (S.clients.find(c=>c.id===currentClient.id)||currentClient) : {};
const myOrders = ()=> currentClient ? S.orders.filter(o=>o.clientId===currentClient.id) : [];
const myOutstanding = ()=> sum(mineInv().filter(r=>r.status==='Pending').map(r=>r.amt||0));
const TRK = ['Received','Under Review','Assigned','In Progress','Completed'], TIDX = {Paid:0,Review:1,Assigned:2,'In Progress':3,Delivered:4};
function cNotifs(){ const o=[], id=currentClient.id;
  myOrders().forEach(x=>o.push([x.deliveredAt||x.createdAt, x.status==='Delivered'?'✅ Order #'+x.id.slice(-6)+' is completed':x.status==='Cancelled'?'❌ Order #'+x.id.slice(-6)+' was cancelled':'📦 Order #'+x.id.slice(-6)+': '+(TRK[TIDX[x.status]]||x.status)+(x.staffName?' · '+x.staffName:'')]));
  mineInv().forEach(r=>o.push([r.created, r.status==='Completed'?'💳 Payment received for invoice '+r.id:'🧾 Invoice '+r.id+' for '+fmt(r.amt)+' is awaiting payment']));
  S.projects.filter(p=>p.clientId===id).forEach(p=>o.push([p.createdAt, p.status==='Done'?'🎉 Project “'+p.name+'” is completed':'📌 Project “'+p.name+'” is '+(p.progress||0)+'% done']));
  S.tickets.filter(t=>t.clientId===id&&t.reply).forEach(t=>o.push([t.at,'🎧 Support replied: '+t.subject]));
  return o.filter(x=>x[0]).sort((a,b)=>b[0].localeCompare(a[0])).slice(0,30); }
const seenK = ()=>'stylez_cseen_'+currentClient.id; let prevSeen = '';
const unread = ()=>{ const s=localStorage.getItem(seenK())||''; return cNotifs().filter(n=>n[0]>s).length; };
CL.overview = ()=>{ const O=myOrders(), done=O.filter(o=>o.status==='Delivered').length, pend=O.filter(o=>!['Delivered','Cancelled'].includes(o.status)).length;
  return `<div class="grid grid-4" style="margin-bottom:18px">${[['Total Orders',O.length],['Pending Orders',pend],['Completed Orders',done],['Outstanding Balance',fmt(myOutstanding())]].map(x=>`<div class="card"><span class="tag">${x[0]}</span><h2 style="margin:8px 0 0;color:var(--gold)">${x[1]}</h2></div>`).join('')}</div>`; };
CL.track = ()=>{ const O=myOrders().sort((a,b)=>(b.createdAt||'').localeCompare(a.createdAt||'')); return '<h3>Track Orders</h3>'+(O.length?O.map(o=>{ const i=TIDX[o.status]; return `<div class="card" style="margin-bottom:12px"><div class="flexrow"><b>Order #${o.id.slice(-6)} · ${esc(o.items.map(x=>x.name).join(', '))}</b><span class="tag">${fmt(o.total)}</span></div>`+(o.status==='Cancelled'?'<p style="color:var(--danger);margin-top:8px">This order was cancelled. Contact support if this is unexpected.</p>':`<div class="u3st">${TRK.map((s,k)=>`<div class="u3sp ${k<=i?'on':''}"><i>${k<=i?'✓':k+1}</i>${s}</div>`).join('')}</div><p style="margin:6px 0 0;font-size:13px">${o.staffName?'Assigned to <b>'+esc(o.staffName)+'</b>':'Awaiting assignment'} · placed ${dt(o.createdAt)}</p>`)+'</div>'; }).join(''):'<p class="muted">No orders to track yet.</p>'); };
CL.notif = ()=>{ const N=cNotifs(); return '<h3>Notifications</h3><div class="card">'+(N.length?N.map(n=>`<div class="u3n"><div style="flex:1">${esc(n[1])}<br><span class="muted" style="font-size:12px">${new Date(n[0]).toLocaleString('en-GB',{timeZone:'Africa/Kampala'})} EAT</span></div>${n[0]>prevSeen?'<b class="nw">NEW</b>':''}</div>`).join(''):'<p class="muted">You are all caught up.</p>')+'</div>'; };
const _inv = CL.invs; CL.invs = ()=>`<div class="grid grid-3" style="margin-bottom:14px"><div class="card"><span class="tag">Outstanding</span><h2 style="color:var(--gold)">${fmt(myOutstanding())}</h2></div><div class="card"><span class="tag">Paid (receipts)</span><h2>${mineInv().filter(r=>r.status==='Completed').length}</h2></div><div class="card"><span class="tag">Pay with</span><p style="margin:6px 0 0">Card, or contact us for MTN / Airtel Mobile Money.</p></div></div>`+_inv();
/* build UI */
(function(){ const pd=document.getElementById('portalDash'), menu=pd.querySelector('.side-menu'), ord=menu.querySelector('[data-tab="orders"]'), views=pd.querySelector('[data-tabview="overview"]').parentElement;
  pd.querySelector('.welcome-banner').style.display='none';
  pd.insertAdjacentHTML('afterbegin',`<div class="u3hd"><div class="l"><div class="mark brand" style="font-size:0"><span class="mark" style="font-size:15px">ST</span></div><div><div class="t">STYLEZ TECHNOLOGIES • UGANDA</div><small class="u3dt">—</small><small>East Africa Time (EAT)</small></div></div><div><div class="w" id="u3wel">Welcome back</div><div class="u3tm u3tmv">--:--:--</div></div><div class="r"><button class="icon-btn" id="u3bell" title="Notifications">🔔<span class="cart-count hidden" id="u3bd">0</span></button><button class="icon-btn" id="u3th" title="Light / dark">🌓</button><button class="icon-btn" id="u3set" title="Account settings">⚙️</button><div class="u3av" id="u3av" title="My profile"></div><button class="btn small" id="u3out">Log out</button></div></div>`);
  [['track','🛰️ Track Orders'],['notif','🔔 Notifications']].forEach(([k,l])=>{ const b=document.createElement('button'); b.dataset.tab=k; b.textContent=l; ord.after(b); const v=document.createElement('div'); v.className='tabview'; v.dataset.tabview=k; v.innerHTML=`<div id="cl-${k}"></div>`; views.appendChild(v);
    b.addEventListener('click',()=>{ switchTab(k); entSub(); setTimeout(renderClientTab,30); if(k==='notif'){ prevSeen=localStorage.getItem(seenK())||''; setTimeout(()=>{ renderClientTab(); localStorage.setItem(seenK(),nowIso()); },60); } }); });
  menu.querySelector('[data-tab="orders"]').textContent='🧾 My Orders'; menu.querySelector('[data-tab="invs"]').textContent='💳 Payments & Invoices'; menu.querySelector('[data-tab="tickets"]').textContent='🎧 Support Centre'; menu.querySelector('[data-tab="profile"]').textContent='👤 My Profile';
  const ov=pd.querySelector('[data-tabview="overview"]'); ov.insertAdjacentHTML('afterbegin','<div id="cl-overview"></div>'); ov.insertAdjacentHTML('beforeend',`<div class="card" style="margin-top:18px;text-align:center"><h3>Your Stylez leadership</h3>${LEADHTML()}</div>`);
  menu.querySelector('[data-tab="overview"]').addEventListener('click',()=>{ entSub(); setTimeout(renderClientTab,30); });
  const go2=k=>{ const b=menu.querySelector('[data-tab="'+k+'"]'); b&&b.click(); };
  document.getElementById('u3bell').onclick=()=>go2('notif'); document.getElementById('u3set').onclick=document.getElementById('u3av').onclick=()=>go2('profile');
  document.getElementById('u3th').onclick=()=>document.getElementById('themeToggle').click(); document.getElementById('u3out').onclick=()=>document.getElementById('logoutBtn').click();
  /* profile extras */
  pd.querySelector('#profSave').closest('.card').insertAdjacentHTML('afterend',`<div class="card" style="max-width:480px;margin-top:14px"><h3>Address &amp; photo</h3><div class="field"><label>Address</label><input type="text" id="u3adr" placeholder="Plot, street, town"></div><div class="field"><label>Profile picture</label><input type="file" id="u3pic" accept="image/*"></div><button class="btn small" id="u3ps">Save address &amp; photo</button> <span class="muted" id="u3pm"></span></div>`);
  document.getElementById('u3ps').onclick=async()=>{ try{ const patch={address:document.getElementById('u3adr').value.trim()}, f=document.getElementById('u3pic').files[0];
    if(f){ patch.photo=await new Promise((ok,no)=>{ const im=new Image(); im.onload=()=>{ const c=document.createElement('canvas'); c.width=c.height=160; const x=c.getContext('2d'), s=Math.min(im.width,im.height); x.drawImage(im,(im.width-s)/2,(im.height-s)/2,s,s,0,0,160,160); ok(c.toDataURL('image/jpeg',.8)); }; im.onerror=no; im.src=URL.createObjectURL(f); }); }
    await upd('clients',currentClient.id,patch); Object.assign(currentClient,patch); document.getElementById('u3pm').textContent='Saved ✓'; }catch(e){ document.getElementById('u3pm').textContent='Could not save.'; } };
  document.querySelector('[data-tab="profile"]').addEventListener('click',()=>{ const a=document.getElementById('u3adr'); if(a) a.value=meC().address||''; });
  document.querySelectorAll('.site-footer').forEach(f=>f.insertAdjacentHTML('beforeend',LEADHTML()));
})();
setInterval(()=>{ const p=eatParts(); document.querySelectorAll('.u3dt').forEach(e=>e.textContent=p.date); document.querySelectorAll('.u3tmv').forEach(e=>e.textContent=p.time);
  const c=document.getElementById('u3clock'); if(c) c.textContent=p.date.replace(/^(\w{3})\w*/,'$1')+' · '+p.time+' EAT';
  if(currentClient){ const m=meC(); document.getElementById('u3wel').textContent='Welcome back, '+(m.name||''); const av=document.getElementById('u3av'); const k=m.photo||''; if(av.dataset.k!==k+m.name){ av.dataset.k=k+m.name; av.innerHTML=k?`<img src="${k}" alt="">`:ini(m.name); }
    const n=unread(), bd=document.getElementById('u3bd'); bd.textContent=n; bd.classList.toggle('hidden',!n); }
  ['entStaff','entAdmin'].forEach(r=>{ const m=document.querySelector('#'+r+' .es-main'); if(m&&!m.querySelector('.u3lead')) m.insertAdjacentHTML('beforeend',`<div class="card" style="margin-top:18px;text-align:center"><b>Leadership</b>${LEADHTML()}</div>`); }); },1000);
/* voice concierge */
(function(){ let voice=false; const SR=window.SpeechRecognition||window.webkitSpeechRecognition, row=document.getElementById('aiInput').parentElement;
  const mic=document.createElement('button'); mic.className='u3mic'; mic.textContent='🎤'; mic.title='Speak'; const sp=document.createElement('button'); sp.className='u3mic'; sp.textContent='🔇'; sp.title='Read replies aloud'; row.append(mic,sp);
  sp.onclick=()=>{ voice=!voice; sp.textContent=voice?'🔊':'🔇'; sp.classList.toggle('on',voice); if(!voice) speechSynthesis.cancel(); };
  mic.onclick=()=>{ if(!SR){ toast('Voice input is not supported in this browser.'); return; } const r=new SR(); r.lang='en-GB'; mic.classList.add('on'); r.onresult=e=>{ document.getElementById('aiInput').value=e.results[0][0].transcript; voice=true; sp.textContent='🔊'; sp.classList.add('on'); document.getElementById('aiSend').click(); }; r.onend=()=>mic.classList.remove('on'); r.onerror=()=>mic.classList.remove('on'); r.start(); };
  const _a=addAiMsg; addAiMsg=function(t,w){ _a(t,w); if(voice&&w==='ai'&&window.speechSynthesis){ speechSynthesis.cancel(); speechSynthesis.speak(new SpeechSynthesisUtterance(t)); } };
  const LA='Stylez Technologies was founded by Nkurunziza Hillary (Company Founder). Mugisa Anthony is our Marketing Manager.', Q=/founder|owner|\bceo\b|marketing manager|who (runs|started|leads)|leadership/i;
  const hook=e=>{ const i=document.getElementById('aiInput'); if(!Q.test(i.value)) return; e.stopImmediatePropagation(); e.preventDefault(); const v=i.value.trim(); i.value=''; addAiMsg(v,'user'); addAiMsg(LA,'ai'); };
  document.addEventListener('click',e=>{ if(e.target.id==='aiSend') hook(e); },true); document.addEventListener('keydown',e=>{ if(e.target.id==='aiInput'&&e.key==='Enter') hook(e); },true); })();
/* ===== MOBILE MONEY (MTN / AIRTEL) ===== */
const U3P = {open:null};
const fxRate = ()=>{ const r=S.recs.filter(x=>x.type==='fx').sort((a,b)=>(b.at||'').localeCompare(a.at||''))[0]; return r?+r.amount:0; };
const myPays = ()=> currentClient ? S.recs.filter(r=>r.type==='payment'&&r.clientEmail===currentClient.email).sort((a,b)=>(b.at||'').localeCompare(a.at||'')) : [];
function momoPhone(ph){ const m=String(ph).replace(/[\s-]/g,'').replace(/^(\+?256|0)/,''); if(!/^7\d{8}$/.test(m)) return null; const p=m.slice(0,2); return {n:'256'+m, net:/^(76|77|78)$/.test(p)?'MTN':/^(70|74|75)$/.test(p)?'Airtel':'?'}; }
const _inv2 = CL.invs;
CL.invs = ()=>{ const pend=mineInv().filter(r=>r.status==='Pending'&&r.src==='inv'), P=myPays(), fx=fxRate(); let h='';
  if(pend.length){ h+=`<div class="card" style="margin-bottom:14px"><h3>Pay with Mobile Money</h3>`+pend.map(r=>`<div class="flexrow" style="margin:8px 0"><span>${r.id} · <b>${fmt(r.amt)}</b>${fx?' ≈ UGX '+Math.round(r.amt*fx).toLocaleString():''}</span>${P.some(p=>p.invDoc===r.rid&&p.status==='Pending')?'<span class="badge b-warn">Awaiting confirmation</span>':`<button class="btn small" data-u3pay="${r.rid}">Pay</button>`}</div>`).join('');
    const o=pend.find(x=>x.rid===U3P.open);
    if(o) h+=`<div class="divider"></div><div class="grid grid-2"><div class="field"><label>Network</label><select id="u3pn"><option>MTN</option><option>Airtel</option></select></div><div class="field"><label>Mobile money number</label><input type="tel" id="u3pp" placeholder="07XX XXX XXX"></div></div><div class="field"><label>Transaction ID from your confirmation SMS (optional)</label><input type="text" id="u3pt"></div><p class="muted" style="font-size:13px">Pay ${fmt(o.amt)} to Stylez Technologies from the number above. Your payment is marked confirmed once Stylez verifies the money arrived.</p><button class="btn small" data-u3go="${o.rid}">Submit payment</button> <button class="btn small ghost" data-u3x="1">Cancel</button>`;
    h+='</div>'; }
  if(P.length) h+=tbl(['Date','Network','Number','Amount','Status'],P.map(p=>[dt(p.at),p.network,esc(p.phone),fmt(+p.amount||0),`<span class="badge ${p.status==='Confirmed'?'b-ok':p.status==='Pending'?'b-warn':'b-off'}">${p.status}</span>`]));
  return h+_inv2(); };
const _cn = cNotifs;
cNotifs = function(){ const o=_cn(); myPays().forEach(p=>o.push([p.confirmedAt||p.at, p.status==='Confirmed'?'💳 '+p.network+' payment of '+fmt(+p.amount||0)+' confirmed':p.status==='Rejected'?'⚠️ '+p.network+' payment could not be verified. Please contact us.':'⏳ '+p.network+' payment of '+fmt(+p.amount||0)+' awaiting confirmation'])); return o.filter(x=>x[0]).sort((a,b)=>b[0].localeCompare(a[0])).slice(0,30); };
function vMomo(){ const P=S.recs.filter(r=>r.type==='payment').sort((a,b)=>(b.at||'').localeCompare(a.at||'')), fx=fxRate();
  return `<div class="card" style="margin-bottom:16px"><h3>Mobile Money desk</h3><p>Check each request against your MTN / Airtel statement, then confirm. Confirming marks the invoice paid and notifies the client. Automatic verification needs the payment server (stylez-momo-server.js).</p><div style="display:flex;gap:8px;align-items:end;flex-wrap:wrap"><div class="field" style="margin:0"><label>UGX per 1 USD</label><input type="number" id="u3fx" value="${fx||''}" placeholder="set rate"></div><button class="btn small" data-u3fx="1">Save rate</button></div></div>`
  + tbl(['Date','Client','Network','Number','Txn ID','Amount','Status',''],P.map(p=>[dt(p.at),esc(p.client),p.network,esc(p.phone),esc(p.txid||'—')+(p.serverStatus?'<br><span class="badge '+(p.serverStatus==='SUCCESSFUL'?'b-ok':'b-off')+'">Gateway: '+p.serverStatus+'</span>':''),fmt(+p.amount||0)+(fx?'<br><span class="muted">UGX '+Math.round(p.amount*fx).toLocaleString()+'</span>':''),`<span class="badge ${p.status==='Confirmed'?'b-ok':p.status==='Pending'?'b-warn':'b-off'}">${p.status}</span>`,p.status==='Pending'?`<button class="btn small" data-u3pc="${p.id}|Confirmed">Confirm</button> <button class="btn small ghost" data-u3pc="${p.id}|Rejected">Reject</button>`:''])); }
VIEWS.momo = ['Mobile Money',vMomo]; MENU_ADMIN[1].items.push(['momo','📱','Mobile Money']);
document.body.addEventListener('click', async e=>{ const t=e.target.closest('[data-u3pay],[data-u3x],[data-u3go],[data-u3pc],[data-u3fx]'); if(!t) return;
  try{ if(t.dataset.u3pay){ U3P.open=t.dataset.u3pay; renderClientTab(); }
  else if(t.dataset.u3x){ U3P.open=null; renderClientTab(); }
  else if(t.dataset.u3go){ const r=mineInv().find(x=>x.rid===t.dataset.u3go), net=document.getElementById('u3pn').value, ph=momoPhone(document.getElementById('u3pp').value);
    if(!r||r.status!=='Pending') return; if(!ph){ toast('Enter a valid Ugandan number, e.g. 0772 123 456.'); return; }
    if(ph.net!=='?'&&ph.net!==net){ toast('That number looks like an '+ph.net+' number. Pick '+ph.net+' or check the number.'); return; }
    if(myPays().some(p=>p.invDoc===r.rid&&p.status==='Pending')){ toast('A payment for this invoice is already pending.'); return; }
    const pr=await add('recs',{type:'payment',title:r.id,client:currentClient.name,clientEmail:currentClient.email,invDoc:r.rid,amount:r.amt,network:net,phone:'+'+ph.n,txid:document.getElementById('u3pt').value.trim(),status:'Pending',at:nowIso(),staffId:'admin'});
    logA('Mobile Money payment submitted: '+net+' '+fmt(r.amt)); if(PAY_API&&net==='MTN') u3Server(r.rid,ph.n,pr.id); U3P.open=null; toast('Payment submitted. Stylez will confirm it shortly.'); renderClientTab(); }
  else if(entRole==='admin'&&t.dataset.u3pc){ const [id,st]=t.dataset.u3pc.split('|'), p=S.recs.find(x=>x.id===id); if(!p) return;
    await upd('recs',id,{status:st,confirmedAt:nowIso()}); if(st==='Confirmed'&&p.invDoc) await upd('invoices',p.invDoc,{status:'Completed'}); logA('Mobile Money payment '+st+' — '+p.client+' '+fmt(+p.amount||0)); toast('Payment '+st.toLowerCase()); }
  else if(entRole==='admin'&&t.dataset.u3fx){ const v=+document.getElementById('u3fx').value; if(!(v>0)){ toast('Enter a valid rate.'); return; } await add('recs',{type:'fx',title:'UGX rate',amount:v,at:nowIso(),staffId:'admin'}); logA('UGX rate set to '+v); toast('Rate saved'); } }catch(err){ toast('Could not complete that action.'); } });
/* ===== TWO-FACTOR AUTHENTICATION (TOTP) + PAYMENT SERVER LINK ===== */
const PAY_API = ''; // set to your payment server URL (e.g. 'https://pay.example.com') once stylez-momo-server.js is deployed
const B32='ABCDEFGHIJKLMNOPQRSTUVWXYZ234567';
const b32enc=b=>{ let bits='',o=''; b.forEach(x=>bits+=x.toString(2).padStart(8,'0')); for(let i=0;i<bits.length;i+=5) o+=B32[parseInt(bits.slice(i,i+5).padEnd(5,'0'),2)]; return o; };
const b32dec=s=>{ let bits=''; for(const c of s) bits+=B32.indexOf(c).toString(2).padStart(5,'0'); const o=[]; for(let i=0;i+8<=bits.length;i+=8) o.push(parseInt(bits.slice(i,i+8),2)); return new Uint8Array(o); };
async function totp(sec,t){ const k=await crypto.subtle.importKey('raw',b32dec(sec),{name:'HMAC',hash:'SHA-1'},false,['sign']), b=new ArrayBuffer(8); new DataView(b).setUint32(4,Math.floor(t/30000)); const h=new Uint8Array(await crypto.subtle.sign('HMAC',k,b)), o=h[19]&15; return String(((h[o]&127)<<24|h[o+1]<<16|h[o+2]<<8|h[o+3])%1e6).padStart(6,'0'); }
async function totpOk(sec,code){ for(const d of [-1,0,1]) if(await totp(sec,Date.now()+d*30000)===String(code).trim()) return true; return false; }
const newSecret=()=>b32enc(crypto.getRandomValues(new Uint8Array(20)));
const sha=async s=>[...new Uint8Array(await crypto.subtle.digest('SHA-256',new TextEncoder().encode(s)))].map(x=>x.toString(16).padStart(2,'0')).join('');
function ask2fa(secret,rcv,used){ return new Promise(res=>{ const d=document.createElement('div'); d.style.cssText='position:fixed;inset:0;z-index:9999;background:rgba(0,0,0,.78);display:flex;align-items:center;justify-content:center;padding:16px';
  d.innerHTML='<div class="card" style="max-width:360px;width:100%"><h3>Two-factor verification</h3><p>Enter the 6-digit code from your authenticator app, or a recovery code.</p><input type="text" id="u2q" autocomplete="one-time-code" style="margin-bottom:8px"><p id="u2e" style="color:var(--danger);min-height:18px;margin:0 0 8px"></p><button class="btn" id="u2v" style="width:100%">Verify</button><button class="btn ghost small" id="u2n" style="margin-top:8px">Cancel</button></div>';
  document.body.appendChild(d); let tries=0; const q=d.querySelector('#u2q'); q.focus(); const done=v=>{ d.remove(); res(v); };
  const go=async()=>{ const c=q.value.trim().replace(/\s/g,''); if(!c) return; if(await totpOk(secret,c)) return done(true); const h=await sha(c.toUpperCase()); if(rcv.includes(h)){ await used(h); return done(true); } if(++tries>=5) return done(false); d.querySelector('#u2e').textContent='Incorrect code ('+(5-tries)+' tries left).'; q.value=''; };
  d.querySelector('#u2n').onclick=()=>done(false); d.querySelector('#u2v').onclick=go; q.onkeydown=e=>{ if(e.key==='Enter') go(); }; }); }
async function u2gate(coll,id){ await capReady; if(sessionStorage.getItem('u2_'+id)==='1') return true; const ref=dbNS.collection(coll).doc(id), sn=await ref.get(), d=sn.exists?sn.data():{}; if(!d.totp) return true;
  const ok=await ask2fa(d.totp,d.rcv||[],async h=>{ d.rcv=(d.rcv||[]).filter(x=>x!==h); await ref.set(d); toast('Recovery code used. Create new codes soon.'); }); if(ok) sessionStorage.setItem('u2_'+id,'1'); return ok; }
const _scl=setClient; setClient=async function(c){ if(await u2gate('clients',c.id)) return _scl(c); ['stylez_uid','stylez_uname','stylez_uemail'].forEach(k=>localStorage.removeItem(k)); toast('Verification failed. Please log in again.'); };
const _sst=setStaff; setStaff=async function(s){ if(await u2gate('staff',s.id)) return _sst(s); localStorage.removeItem('stylez_staff'); toast('Verification failed. Please log in again.'); };

['logoutBtn','stLogout','adminLogoutBtn'].forEach(id=>{ const b=document.getElementById(id); if(b) b.addEventListener('click',()=>Object.keys(sessionStorage).filter(k=>/^u2_|^stylez_a2$/.test(k)).forEach(k=>sessionStorage.removeItem(k))); });
/* enrolment UI */
const U2={}, U2C={};
const u2cur=k=> k==='admin' ? {totp:localStorage.getItem('stylez_admin_totp')||'',rcv:JSON.parse(localStorage.getItem('stylez_admin_rcv')||'[]')} : (k==='client'?('totp' in currentClient?currentClient:meC()):('totp' in currentStaff?currentStaff:(S.staff.find(x=>x.id===currentStaff.id)||{})));
async function u2patch(k,p){ if(k==='admin'){ p.totp?(localStorage.setItem('stylez_admin_totp',p.totp),localStorage.setItem('stylez_admin_rcv',JSON.stringify(p.rcv))):(localStorage.removeItem('stylez_admin_totp'),localStorage.removeItem('stylez_admin_rcv')); } else if(k==='client'){ await upd('clients',currentClient.id,p); Object.assign(currentClient,p); } else { await upd('staff',currentStaff.id,p); Object.assign(currentStaff,p); } }
function u2html(k){ const on=u2cur(k).totp, st=U2[k], cd=U2C[k];
  return '<h3>Two-factor authentication</h3>'+(cd?`<div class="card" style="background:var(--surface-2)"><b>Save these recovery codes now. They are shown once.</b><p style="font-family:monospace;letter-spacing:1px;margin:8px 0 0">${cd.join('<br>')}</p><button class="btn small ghost" data-u2="ok|${k}" style="margin-top:10px">I saved them</button></div>`
  : on?'<p><span class="badge b-ok">Enabled</span> A code from your authenticator app is required at login.</p><button class="btn small ghost" data-u2="off|'+k+'">Turn off</button>'
  : st?`<p>In Google Authenticator, Microsoft Authenticator or Authy choose “Enter a setup key”, then use:<br><b style="letter-spacing:2px;user-select:all">${st}</b></p><div style="display:flex;gap:8px"><input type="text" id="u2c-${k}" inputmode="numeric" maxlength="6" placeholder="6-digit code" style="max-width:150px"><button class="btn small" data-u2="confirm|${k}">Verify &amp; enable</button></div>`
  : '<p>Add a second login step using an authenticator app.</p><button class="btn small" data-u2="start|'+k+'">Set up 2FA</button>'); }
const u2render=k=>{ const el=document.getElementById('u2-'+k); if(el) el.innerHTML=u2html(k); };
document.body.addEventListener('click', async e=>{ const t=e.target.closest('[data-u2]'); if(!t) return; const [a,k]=t.dataset.u2.split('|');
  try{ if(a==='start') U2[k]=newSecret(); else if(a==='ok') U2C[k]=null;
    else if(a==='confirm'){ const c=(document.getElementById('u2c-'+k)||{}).value||''; if(!await totpOk(U2[k],c)){ toast('That code is not right. Try again.'); return; }
      const codes=Array.from({length:6},()=>crypto.getRandomValues(new Uint32Array(1))[0].toString(36).toUpperCase().padStart(8,'0')), hs=await Promise.all(codes.map(sha));
      await u2patch(k,{totp:U2[k],rcv:hs}); U2[k]=null; U2C[k]=codes; if(k!=='admin') logA('Enabled two-factor authentication'); toast('Two-factor enabled ✓'); }
    else if(a==='off'){ const cu=u2cur(k); if(!await ask2fa(cu.totp,cu.rcv||[],async()=>{})) { toast('Not verified.'); return; } await u2patch(k,{totp:'',rcv:[]}); toast('Two-factor turned off'); }
    u2render(k); }catch(x){ toast('Could not update two-factor settings.'); } });
document.getElementById('u3ps').closest('.card').insertAdjacentHTML('afterend','<div class="card" id="u2-client" style="max-width:480px;margin-top:14px"></div>');
document.getElementById('stProfile').insertAdjacentHTML('afterend','<div class="card" id="u2-staff" style="margin-top:14px"></div>');
VIEWS.sec2=['Admin Two-Factor',()=>'<div class="card" id="u2-admin" style="max-width:520px">'+u2html('admin')+'<p class="muted" style="font-size:12px">Stored on this device only. Keep your recovery codes safe.</p></div>']; MENU_ADMIN[1].items.push(['sec2','🔐','Admin 2FA']);
setInterval(()=>{ if(currentClient){ const e=document.getElementById('u2-client'); if(e&&!e.innerHTML) u2render('client'); } if(currentStaff){ const e=document.getElementById('u2-staff'); if(e&&!e.innerHTML) u2render('staff'); } },1000);
/* payment server link (MTN) */
async function u3Server(rid,phone,recId){ try{ const r=await fetch(PAY_API+'/api/momo/request',{method:'POST',credentials:'include',headers:{'Content-Type':'application/json'},body:JSON.stringify({invoiceId:rid,phone})}); if(r.status!==202) throw 0; const {ref}=await r.json(); await upd('recs',recId,{ref,gateway:'MTN'}); toast('Approve the payment prompt on your phone.');
  for(let i=0;i<24;i++){ await new Promise(x=>setTimeout(x,5000)); const s=await (await fetch(PAY_API+'/api/momo/status/'+ref,{credentials:'include'})).json(); if(s.status==='SUCCESSFUL'){ await upd('recs',recId,{serverStatus:'SUCCESSFUL'}); toast('Payment received. Awaiting Stylez confirmation.'); return; } if(s.status==='FAILED'){ await upd('recs',recId,{serverStatus:'FAILED'}); toast('The payment failed or was declined.'); return; } } }catch(e){ toast('Payment server unavailable. Stylez will confirm manually.'); } }
/* ===== THEME SWITCHER ===== */
(function(){ const R=document.documentElement, AC=[['gold','Gold','#c9962f'],['emerald','Emerald','#1f9d6b'],['blue','Royal blue','#2f6fd6'],['crimson','Crimson','#c0392b'],['violet','Violet','#7c4dcc']];
  const setA=a=>{ a==='gold'?R.removeAttribute('data-accent'):R.setAttribute('data-accent',a); try{ localStorage.setItem('stylez_accent',a); }catch(e){} };
  const setM=m=>{ m==='auto'?R.removeAttribute('data-theme'):R.setAttribute('data-theme',m); try{ localStorage.setItem('stylez_theme',m==='auto'?'':m); }catch(e){} };
  setA(localStorage.getItem('stylez_accent')||'gold');
  const b=document.createElement('button'); b.id='u3tb'; b.title='Change theme'; b.textContent='🎨'; const p=document.createElement('div'); p.id='u3tp'; p.className='card'; document.body.append(b,p);
  const draw=()=>{ const m=R.getAttribute('data-theme')||'auto', a=R.getAttribute('data-accent')||'gold';
    p.innerHTML=`<b>Appearance</b><h4>Mode</h4><div class="u3row">${[['light','☀️ Light'],['dark','🌙 Dark'],['auto','Auto']].map(x=>`<button class="u3md ${m===x[0]?'on':''}" data-m="${x[0]}">${x[1]}</button>`).join('')}</div><h4>Accent colour</h4><div class="u3row">${AC.map(x=>`<button class="u3sw ${a===x[0]?'on':''}" data-a="${x[0]}" title="${x[1]}" style="background:${x[2]}"></button>`).join('')}</div>`; };
  b.onclick=e=>{ e.stopPropagation(); draw(); p.classList.toggle('open'); };
  p.onclick=e=>{ e.stopPropagation(); const t=e.target.closest('[data-m],[data-a]'); if(!t) return; if(t.dataset.m) setM(t.dataset.m); else setA(t.dataset.a); draw(); };
  document.addEventListener('click',()=>p.classList.remove('open')); })();
/* ===== ADMIN PROFILE PICTURE = COMPANY LOGO ===== */
const U3B = {logo: localStorage.getItem('stylez_logo')||''};
capReady.then(()=>{ if(!dbNS) return; try{ dbNS.collection('recs').where('type','==','brand').onSnapshot(sn=>{ const d=sn.docs.map(x=>x.data()).sort((a,b)=>(b.at||'').localeCompare(a.at||''))[0]; U3B.logo=d&&d.photo?d.photo:''; try{ U3B.logo?localStorage.setItem('stylez_logo',U3B.logo):localStorage.removeItem('stylez_logo'); }catch(e){} },()=>{}); }catch(e){} });
function applyBrand(){ const L=U3B.logo; document.querySelectorAll('.brand .mark, #entAdmin .av').forEach(el=>{ if(el.dataset.lg===L) return; el.dataset.lg=L; el.style.background=L?'url('+L+') center/cover no-repeat':''; el.style.color=L?'transparent':''; });
  let ic=document.querySelector('link[rel=icon]'); if(L){ if(!ic){ ic=document.createElement('link'); ic.rel='icon'; document.head.appendChild(ic); } if(ic.href!==L) ic.href=L; } }
setInterval(applyBrand,800); applyBrand();
function vBrand(){ const L=U3B.logo; return `<div class="card" style="max-width:520px"><h3>Profile picture &amp; company logo</h3><p>Your picture becomes the STYLEZ logo on the website, the portals and your admin profile. Everyone sees it.</p><div style="display:flex;gap:16px;align-items:center;flex-wrap:wrap;margin-bottom:12px"><div class="u3lg" style="${L?'background-image:url('+L+');color:transparent':''}">ST</div><div class="field" style="margin:0;flex:1;min-width:200px"><label>Choose image</label><input type="file" id="u3lf" accept="image/*"></div></div><button class="btn small" data-u3lg="save">Save as logo</button> <button class="btn small ghost" data-u3lg="rm">Remove logo</button> <span class="muted" id="u3lm"></span></div>`; }
VIEWS.brand=['Profile & Logo',vBrand]; MENU_ADMIN[1].items.push(['brand','🖼️','Profile & Logo']);
document.body.addEventListener('click', async e=>{ const t=e.target.closest('[data-u3lg]'); if(!t||entRole!=='admin') return; const m=document.getElementById('u3lm');
  try{ const old=S.recs.filter(r=>r.type==='brand').sort((a,b)=>(b.at||'').localeCompare(a.at||''))[0]; let photo='';
    if(t.dataset.u3lg==='save'){ const f=document.getElementById('u3lf').files[0]; if(!f){ m.textContent='Choose an image first.'; return; }
      photo=await new Promise((ok,no)=>{ const im=new Image(); im.onload=()=>{ const c=document.createElement('canvas'); c.width=c.height=192; const x=c.getContext('2d'), s=Math.min(im.width,im.height); x.drawImage(im,(im.width-s)/2,(im.height-s)/2,s,s,0,0,192,192); ok(c.toDataURL('image/png')); }; im.onerror=no; im.src=URL.createObjectURL(f); }); }
    if(old) await upd('recs',old.id,{photo,at:nowIso()}); else if(photo) await add('recs',{type:'brand',title:'logo',photo,at:nowIso(),staffId:'admin'});
    U3B.logo=photo; try{ photo?localStorage.setItem('stylez_logo',photo):localStorage.removeItem('stylez_logo'); }catch(x){} applyBrand(); logA(photo?'Updated company logo':'Removed company logo'); lastSig=''; renderDyn(); toast(photo?'Logo updated ✓':'Logo removed'); }catch(x){ toast('Could not save the logo.'); } });

/* ===== ADMIN PASSWORD CHECK (hash only, no plaintext in this file) ===== */
const ADMIN_SALT='stylez-admin-v1', ADMIN_HASH='0459477681c24eb8a6786fa7024ce320ffc5db62758992f83dc743f5fda258a5';
async function adminPwOk(p){ const msg=document.getElementById('adminMsg'); msg.dataset.lock='';
  const until=+sessionStorage.getItem('stylez_lock')||0; if(Date.now()<until){ msg.dataset.lock='Too many attempts. Try again in '+Math.ceil((until-Date.now())/1000)+'s.'; return false; }
  if(!(window.crypto&&crypto.subtle)){ msg.dataset.lock='A secure (HTTPS) connection is required to sign in.'; return false; }
  const k=await crypto.subtle.importKey('raw',new TextEncoder().encode(p),'PBKDF2',false,['deriveBits']);
  const h=[...new Uint8Array(await crypto.subtle.deriveBits({name:'PBKDF2',hash:'SHA-256',salt:new TextEncoder().encode(ADMIN_SALT),iterations:150000},k,256))].map(x=>x.toString(16).padStart(2,'0')).join('');
  if(h===ADMIN_HASH){ sessionStorage.removeItem('stylez_fail'); return true; }
  const n=(+sessionStorage.getItem('stylez_fail')||0)+1; sessionStorage.setItem('stylez_fail',n); if(n>=5){ sessionStorage.setItem('stylez_lock',Date.now()+30000); sessionStorage.setItem('stylez_fail',0); } return false; }
async function adminGate(){ const sec=localStorage.getItem('stylez_admin_totp'); if(!sec||sessionStorage.getItem('stylez_a2')==='1') return true;
  const ok=await ask2fa(sec,JSON.parse(localStorage.getItem('stylez_admin_rcv')||'[]'),async h=>{ localStorage.setItem('stylez_admin_rcv',JSON.stringify(JSON.parse(localStorage.getItem('stylez_admin_rcv')||'[]').filter(x=>x!==h))); });
  if(ok) sessionStorage.setItem('stylez_a2','1'); return ok; }
</script>
</body>
</html>
