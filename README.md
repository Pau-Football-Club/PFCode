<!DOCTYPE html>
<html lang="fr"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Pau FC · Codification de match</title>
<meta name="theme-color" content="#0E2440">
<meta name="claude:search" content="Outil de codification de match de football pour le Pau FC : un onglet Code pour coder les actions en direct (possessions, attaques, finitions, coups de pied arrêtés, arbitrage) et un onglet Rapport qui génère automatiquement le rapport de performance comparatif du match. Aux couleurs du club : bleu marine et jaune.">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@600;700;800&family=Source+Sans+3:wght@400;600;700&display=swap">
<style>
:root{--bg:#F3F5F9;--sf:#fff;--tx:#14213D;--mu:#5B6B82;--bd:#D5DDE8;--ac:#0B2A4A;--ac2:#F2C200;--on:#fff;--ok:#2E8B57;--ko:#D64545;--sh:0 1px 2px rgba(11,42,74,.06),0 6px 20px rgba(11,42,74,.08);
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0E1726;--sf:#162236;--tx:#E8EDF5;--mu:#A5B2C6;--bd:#2B3C57;--ac:#F2C200;--on:#0E1726;--ok:#4CAF7D;--ko:#F0746E;--sh:none}}
:root[data-theme="dark"]{--bg:#0E1726;--sf:#162236;--tx:#E8EDF5;--mu:#A5B2C6;--bd:#2B3C57;--ac:#F2C200;--on:#0E1726;--ok:#4CAF7D;--ko:#F0746E;--sh:none}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--tx);font:16px/1.5 "Source Sans 3","Segoe UI",Helvetica,Arial,sans-serif}
h1,h2,h3{font-family:"Barlow Condensed","Arial Narrow",sans-serif;margin:0;line-height:1.1}
header{background:#0B2A4A;color:#fff;padding:22px 14px;position:fixed;inset:0 auto 0 0;width:250px;overflow-y:auto;z-index:20;display:flex;flex-direction:column}
.brand{display:flex;align-items:center;gap:12px;margin-bottom:28px}.brand h1{font-size:27px}.brand p{font-size:12px}.crest{width:58px;height:58px;object-fit:contain}
header h1{font-size:34px;font-weight:800;text-transform:uppercase}
header p{margin:0 0 2px;opacity:.8;font-size:14px}
nav{display:flex;flex-direction:column;gap:6px;width:100%;margin:0}
nav a{color:#fff;text-decoration:none;padding:11px 14px;font:700 19px "Barlow Condensed",sans-serif;border-radius:9px;opacity:.85;white-space:nowrap;display:block}
nav a.on{background:#F2C200;color:#14213D;opacity:1;border-left:4px solid #fff;padding-left:10px}
.hd{width:100%;margin:0}.nav-label{color:#aebed0;font-size:11px;font-weight:700;letter-spacing:1.2px;text-transform:uppercase;margin:22px 10px 7px}.team-picker{width:100%;margin:0 0 8px;padding:10px 12px;border:1px solid #49627c;border-radius:9px;background:#173b5e;color:#fff;font:600 16px "Source Sans 3",sans-serif}.nav-hint{color:#b8c7d8;font-size:12px;margin:12px 10px}
main{max-width:1200px;margin:0 0 0 250px;padding:28px 30px 48px}
h2{font-size:28px;margin:0 0 12px;text-transform:uppercase;font-weight:800}h3{font-size:21px;margin:22px 0 8px}
.sub{display:flex;gap:6px;overflow-x:auto;margin-bottom:18px;padding-bottom:6px}
.sub button{white-space:nowrap}
textarea{width:100%;font:inherit;color:var(--tx);background:var(--bg);border:1px solid var(--bd);border-radius:10px;padding:8px 10px;min-height:68px;margin-top:8px;resize:vertical}
.st button{background:none;border:0;font-size:26px;line-height:1;color:var(--bd);cursor:pointer;padding:2px}
.st button.on{color:var(--ac2)}
.mg{display:grid;grid-template-columns:repeat(7,minmax(0,1fr));background:var(--sf);border-radius:14px;box-shadow:var(--sh);overflow:hidden}
.dh{padding:8px 4px;text-align:center;color:var(--mu);font-size:13px;border-bottom:1px solid var(--bd)}
.dc{min-height:92px;padding:4px;border-right:1px solid var(--bd);border-bottom:1px solid var(--bd);min-width:0}
.dc:nth-child(7n){border-right:0}
.dc.out{background:color-mix(in srgb,var(--bd) 30%,transparent)}
.dn{font-size:13px;color:var(--mu);display:inline-block}
.dn.td{background:var(--ac2);color:#14213D;border-radius:999px;padding:0 7px;font-weight:700}
.ev{display:block;margin-top:3px;font-size:12px;line-height:1.3;padding:2px 5px;border-radius:5px;background:var(--ac);color:var(--on);overflow:hidden;text-overflow:ellipsis;white-space:nowrap;text-decoration:none}
.ev.ew{background:var(--ok);color:#fff}.ev.el{background:var(--ko);color:#fff}.ev.en{background:var(--mu);color:var(--bg)}
.cn{display:flex;align-items:center;gap:8px;margin-bottom:10px}.cn h3{margin:0;flex:1;text-transform:capitalize}
@media (max-width:700px){header{position:relative;width:100%;inset:auto;padding:14px}.brand{margin-bottom:14px}.brand .crest{width:44px;height:44px}header h1{font-size:25px}nav{display:grid;grid-template-columns:repeat(2,minmax(0,1fr))}main{margin:0;padding:18px 14px 36px}.nav-label{margin-top:14px}}
@media (max-width:560px){.dc{min-height:70px;padding:2px}.ev{font-size:11px;padding:1px 3px}}
.sub button{border:1px solid var(--bd);background:var(--sf);color:var(--tx);padding:7px 14px;border-radius:999px;font:700 15px "Source Sans 3",sans-serif;cursor:pointer}
.sub button.on{background:var(--ac);color:var(--on);border-color:var(--ac)}
.card{background:var(--sf);border:0;box-shadow:var(--sh);border-radius:14px;padding:14px 16px;margin-bottom:10px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:10px}
.m{display:flex;align-items:center;gap:12px;flex-wrap:wrap}
.m .d{min-width:92px;font-weight:600}.m .t{font:700 20px "Barlow Condensed",sans-serif;background:var(--ac);color:var(--on);border-radius:6px;padding:1px 9px}
.m .o{flex:1;min-width:140px}.mu{color:var(--mu);font-size:14px}
.w{color:var(--ok);font-weight:700}.l{color:var(--ko);font-weight:700}
.tw{overflow-x:auto}
table{border-collapse:collapse;width:100%;min-width:520px}
th,td{padding:7px 8px;border-bottom:1px solid var(--bd);text-align:left;font-size:15px}
th{color:var(--mu);font-weight:600}
td.c,th.c{text-align:center}
tr.me td{background:color-mix(in srgb,var(--ac2) 28%,transparent);font-weight:600}
input,select{font:inherit;color:var(--tx);background:var(--bg);border:1px solid var(--bd);border-radius:6px;padding:6px 8px;min-width:0}
input.n{width:58px;text-align:center}
.add{display:flex;gap:8px;flex-wrap:wrap;align-items:center;margin-top:12px}
button.b{background:var(--ac);color:var(--on);border:0;border-radius:12px;padding:9px 16px;font:700 15px "Source Sans 3",sans-serif;cursor:pointer}
button.x{background:none;border:0;color:var(--mu);cursor:pointer;font-size:18px;padding:2px 8px}
button.pm{width:34px;height:34px;border-radius:50%;border:1px solid var(--bd);background:var(--sf);color:var(--tx);font-size:18px;cursor:pointer}
.empty{color:var(--mu);padding:14px 0}
.big{font:700 40px "Barlow Condensed",sans-serif;line-height:1}
button:focus-visible,a:focus-visible,input:focus-visible,select:focus-visible{outline:3px solid var(--ac2);outline-offset:2px}


/* Aperçu de l'espace joueur : interface de démonstration séparée de l'espace éducateur */
body.player-preview{padding-top:62px}
body.player-preview .app-rail{display:flex}
body.player-preview .topbar{left:64px}
body.player-preview .topbar-controls{display:none!important}
body.player-preview .topbar-title span{display:none}
body.player-preview .player-profile-strip{display:none!important}
.player-topbar-identity{display:none;align-items:center;gap:9px;margin-left:auto;min-width:0;color:var(--tx)}
body.player-preview .player-topbar-identity:not([hidden]){display:flex}
.player-topbar-name{font-weight:800;font-size:14px;line-height:1.05;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;max-width:180px}
.player-topbar-meta{font-size:11px;color:var(--mu);margin-top:3px}
.player-topbar-logout{border:1px solid var(--bd);background:var(--sf);color:var(--tx);border-radius:8px;padding:7px 9px;font:700 12px "Source Sans 3",sans-serif;white-space:nowrap;cursor:pointer}
.player-topbar-identity select{max-width:125px;font-size:12px;padding:5px 6px}
@media(max-width:700px){body.player-preview .topbar{padding:0 12px;gap:8px}.player-topbar-name{font-size:13px;max-width:145px}.player-topbar-meta{font-size:10px}.player-topbar-logout{padding:6px 8px;font-size:11px}.player-topbar-identity{gap:7px}}
body.player-preview main{margin:0 0 0 64px;max-width:none;padding:26px 28px 48px}
body.player-preview .app-rail #nav{margin-top:2px}
body.player-preview .app-rail #teamNav{margin-top:12px;padding-top:12px;border-top:1px solid #35425b}
body.player-preview .app-rail .rail-bottom{display:none}
body.player-preview .player-nav-caption{font-size:9px;color:#91a0b9;letter-spacing:.8px;text-transform:uppercase;margin:8px 0 2px}
body.player-preview .player-nav-link{cursor:pointer}
body.player-preview .topbar-controls>*:not(.acct){display:none!important}body.player-preview #logoutBtn{display:none}
.player-shell{max-width:1080px;margin:0 auto}
.player-hero{display:flex;align-items:center;gap:16px;padding:22px 24px;border-radius:16px;background:linear-gradient(115deg,#102747,#244f78);color:#fff;margin-bottom:16px;box-shadow:var(--sh)}
.player-hero img{width:66px;height:66px;object-fit:contain;background:#fff;border-radius:12px;padding:5px}
.player-hero h1{font:800 30px "Barlow Condensed",sans-serif;margin:0;text-transform:uppercase;letter-spacing:.5px}
.player-hero p{margin:4px 0 0;color:#d7e2f1}
.player-demo-tag{display:inline-block;background:#fff1b8;color:#624c00;border-radius:20px;padding:4px 10px;font-size:11px;font-weight:800;letter-spacing:.4px;margin-bottom:7px}
.player-grid{display:grid;grid-template-columns:minmax(0,1.3fr) minmax(280px,.8fr);gap:14px;align-items:start}
.player-panel{background:var(--sf);border:1px solid var(--bd);border-radius:14px;padding:18px;box-shadow:var(--sh);margin-bottom:14px}
.player-panel h2{font-size:23px;margin:0 0 6px;color:var(--tx)}
.player-panel h3{font-size:18px;margin:14px 0 8px}
.player-muted{color:var(--mu);font-size:13px;margin:0 0 13px}
.player-field{margin:13px 0}
.player-field>label,.player-label{display:block;font-weight:700;font-size:14px;margin-bottom:7px}
.player-options{display:flex;flex-wrap:wrap;gap:7px}
.player-choice{border:1px solid var(--bd);background:var(--bg);color:var(--tx);border-radius:9px;padding:8px 12px;font:600 13px "Source Sans 3",sans-serif;cursor:pointer}
.player-choice.active{background:#102e50;color:#fff;border-color:#102e50;box-shadow:inset 0 0 0 1px #f2c200}
.player-range{width:100%;accent-color:#e0b500}
.player-range-line{display:flex;align-items:center;gap:12px}
.player-range-value{font:800 26px "Barlow Condensed",sans-serif;min-width:28px;text-align:center;color:#0b2a4a}
.player-submit{width:100%;margin-top:8px;min-height:42px}
.player-event{display:flex;gap:12px;align-items:center;padding:11px 0;border-bottom:1px solid var(--bd)}
.player-event:last-child{border-bottom:0}
.player-event-date{min-width:58px;text-align:center;background:#edf2f8;color:#183a5b;border-radius:9px;padding:7px 5px;font-weight:800;font-size:12px}
.player-event-date small{display:block;font-size:10px;font-weight:600}
.player-event-main{flex:1;min-width:0}.player-event-main b{display:block}.player-event-main small{color:var(--mu)}
.player-status{border-radius:9px;background:#eef5ef;color:#24623b;padding:9px 11px;font-size:12px;margin-top:10px}
.player-note{background:#f4f6fa;border-left:3px solid #e0b500;border-radius:7px;padding:10px 12px;color:#42516a;font-size:12px;margin-top:12px}
.player-profile-select{width:100%;max-width:300px;background:#fff;color:#14213d}
.player-bottomline{font-size:12px;color:var(--mu);text-align:center;margin:10px 0 0}
@media(max-width:760px){body.player-preview main{margin:0;padding:16px 12px 30px}.player-grid{grid-template-columns:1fr}.player-hero{padding:17px}.player-hero img{width:52px;height:52px}.player-hero h1{font-size:25px}}
@media(max-width:700px){body.player-preview{padding-top:108px}body.player-preview .topbar{left:0}body.player-preview main{margin:0;padding:16px 12px 30px}}

/* Espace joueur V2 : navigation et tableau de bord alignés sur l'espace éducateur */
body.player-preview .player-shell{max-width:1220px;margin:0 auto}
body.player-preview .player-hero{border-radius:12px;min-height:112px}
body.player-preview .player-profile-strip{display:flex;align-items:center;justify-content:space-between;gap:12px;flex-wrap:wrap}
body.player-preview .player-dash-stats{margin:12px 0 14px;grid-template-columns:repeat(4,minmax(0,1fr))}
body.player-preview .player-home-grid{grid-template-columns:minmax(0,1.35fr) minmax(260px,.75fr)}
body.player-preview .player-section-head{display:flex;align-items:center;justify-content:space-between;gap:10px}
body.player-preview .player-section-head h3{margin-top:0}
body.player-preview .text-action{border:0;background:none;color:#244f9d;font:700 13px "Source Sans 3",sans-serif;cursor:pointer}
body.player-preview .player-calendar-card{padding:16px}
body.player-preview .player-calendar-toolbar{display:flex;align-items:center;justify-content:space-between;margin-bottom:14px}
body.player-preview .player-calendar-toolbar h2{margin:0;text-transform:capitalize;font-size:21px}
body.player-preview .player-calendar-grid{display:grid;grid-template-columns:repeat(7,minmax(0,1fr));gap:5px}
body.player-preview .player-cal-weekday{text-align:center;color:var(--mu);font-size:11px;font-weight:800;padding:7px 2px}
body.player-preview .player-cal-day{min-height:82px;border:1px solid var(--bd);border-radius:8px;padding:5px;min-width:0;background:var(--sf)}
body.player-preview .player-cal-day.muted{background:var(--bg);border-color:transparent}
body.player-preview .player-cal-day.today{border:2px solid #e0b500;background:#fffdf3}
body.player-preview .player-cal-number{display:block;font-weight:800;font-size:12px;margin-bottom:5px}
body.player-preview .player-cal-event{display:block;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;background:#eaf1fa;color:#244f78;border-radius:4px;padding:3px 4px;margin:2px 0;font-size:10px;font-weight:700}
body.player-preview .player-cal-event.match{background:#fff1c2;color:#705500}
body.player-preview .player-cal-day small{font-size:9px;color:var(--mu)}
body.player-preview .player-calendar-legend{display:flex;gap:16px;flex-wrap:wrap;margin-top:12px;font-size:11px;color:var(--mu)}
body.player-preview .player-calendar-legend span{display:flex;align-items:center;gap:6px}
body.player-preview .player-calendar-legend i{width:9px;height:9px;border-radius:3px;background:#9bb8d8}
body.player-preview .player-calendar-legend i.match{background:#e8c85b}
body.player-preview .player-data-kpis{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:10px;margin:12px 0 14px}
body.player-preview .player-data-kpi{background:var(--sf);border:1px solid var(--bd);border-radius:12px;padding:15px;box-shadow:var(--sh)}
body.player-preview .player-data-kpi strong{display:block;font:800 27px/1.1 "Barlow Condensed",sans-serif;color:var(--tx)}
body.player-preview .player-data-kpi span{font-size:11px;color:var(--mu)}
body.player-preview .player-info-card{background:var(--sf);border:1px solid var(--bd);border-radius:12px;padding:16px;margin:10px 0}
body.player-preview .player-info-card h3{margin:0 0 6px}
body.player-preview .player-pill{display:inline-block;border-radius:20px;padding:4px 9px;background:#e8eef6;color:#244f78;font-size:11px;font-weight:800}
body.player-preview .player-pill.confirmed{background:#e2f4e8;color:#17643a}
body.player-preview .player-pill.pending{background:#fff1c2;color:#705500}
@media(max-width:760px){body.player-preview .player-data-kpis{grid-template-columns:repeat(2,minmax(0,1fr))}}
@media(max-width:760px){body.player-preview .player-dash-stats{grid-template-columns:repeat(2,minmax(0,1fr))}body.player-preview .player-home-grid{grid-template-columns:1fr}body.player-preview .player-cal-day{min-height:62px;padding:3px}body.player-preview .player-cal-event{font-size:8px;padding:2px}}


body.player-preview .player-cal-event{border:0;width:100%;text-align:left;cursor:pointer;font:700 10px "Source Sans 3",sans-serif}
body.player-preview .player-cal-event:hover,body.player-preview .player-cal-event.selected{outline:2px solid #d5b500;filter:brightness(.97)}body.player-preview .player-cal-day.has-events{cursor:pointer}body.player-preview .player-cal-day.has-events:hover{outline:2px solid #d5b500;outline-offset:-2px}body.player-preview #playerFeelingForm{scroll-margin-top:82px}
body.player-preview .player-cal-day.has-events{background:#fbfcff;cursor:pointer}body.player-preview .player-cal-day.selected{outline:2px solid #d5b500;background:#fffdf2}
body.player-preview .player-event-button{display:block;width:100%;text-align:left;border:1px solid var(--bd);background:var(--sf);border-radius:10px;padding:7px 10px;margin:7px 0;cursor:pointer;color:var(--tx)}
body.player-preview .player-event-button:hover,body.player-preview .player-event-button.selected{border-color:#d5b500;background:#fffdf2}
body.player-preview .player-event-button .player-event{border:0;margin:0;padding:4px 0}
body.player-preview .player-event-button>span{display:block;text-align:right;font-size:11px;font-weight:800;color:#244f9d}
body.player-preview .player-availability{display:flex;gap:8px;flex-wrap:wrap;margin:12px 0}
body.player-preview .player-availability button{border:1px solid var(--bd);border-radius:8px;background:var(--sf);padding:10px 15px;font-weight:800;cursor:pointer;color:var(--tx)}
body.player-preview .player-availability button.active{background:#e8f3eb;border-color:#2e8b57;color:#17643a}
body.player-preview .player-event-modal{max-width:620px}

/* Interface compacte inspirée des menus latéraux MyCoach */
body{padding-top:62px}
header.app-rail{position:fixed;inset:0 auto 0 0;width:64px;height:100vh;padding:12px 7px;background:#111d38;overflow:visible;align-items:center;z-index:30;border-right:1px solid rgba(255,255,255,.08)}
.rail-logo{width:42px;height:42px;display:grid;place-items:center;margin:0 auto 22px;background:#fff;border-radius:9px;overflow:hidden}
.rail-logo .crest{width:38px;height:38px;object-fit:contain}
.app-rail nav,.app-rail #teamNav{display:flex;flex-direction:column;align-items:center;gap:8px;width:100%;margin:0}
.app-rail nav a,.app-rail #teamNav a{width:46px;height:44px;padding:0;display:flex;align-items:center;justify-content:center;border-radius:8px;color:#dce5f3;opacity:1;font:600 0 "Source Sans 3",sans-serif;position:relative;text-decoration:none}
.app-rail nav a .nav-icon,.app-rail #teamNav a .nav-icon{font-size:19px;line-height:1}
.app-rail nav a.on,.app-rail #teamNav a.on{background:#244f9d;color:white;border:0;padding:0}
.app-rail nav a:hover,.app-rail #teamNav a:hover{background:#263754}
.app-rail a[data-tip]:hover:after{content:attr(data-tip);position:absolute;left:54px;top:50%;transform:translateY(-50%);white-space:nowrap;background:#111d38;color:#fff;padding:7px 10px;border-radius:5px;font:600 13px "Source Sans 3",sans-serif;z-index:60;box-shadow:0 3px 12px #0003}
.app-rail .nav-label,.app-rail .team-picker,.app-rail .nav-hint{display:none}
.app-rail #teamNav{margin-top:12px;padding-top:12px;border-top:1px solid #35425b}
.rail-bottom{margin-top:auto;color:#dce5f3;font-size:20px;padding:12px 0}
.topbar{height:62px;position:fixed;z-index:25;top:0;left:64px;right:0;background:var(--sf);border-bottom:1px solid var(--bd);display:flex;align-items:center;justify-content:space-between;padding:0 24px;box-shadow:0 2px 8px rgba(11,42,74,.05)}
.topbar-title{font:800 17px "Barlow Condensed",sans-serif;color:#14213d;letter-spacing:.5px}.topbar-title strong{color:#0b2a4a}.topbar-title span{color:#718096}
.topbar-controls{display:flex;align-items:center;gap:14px;font-size:12px;color:var(--mu)}
.topbar-controls .team-picker{width:110px;margin:0;padding:6px 9px;background:var(--bg);color:var(--tx);border:1px solid var(--bd);font-size:13px}
.season-tag,.coach-tag{padding:7px 10px;border-left:1px solid var(--bd);font-weight:700;letter-spacing:.3px}
main{margin:0 0 0 64px;padding:28px 30px 48px}
.dash-head{display:flex;align-items:center;justify-content:space-between;margin-bottom:16px}.dash-head h2{font-size:34px;margin:2px 0}.dash-stats{grid-template-columns:repeat(4,minmax(0,1fr));margin-bottom:14px}.dash-stats .card{margin:0}.dash-columns{display:grid;grid-template-columns:minmax(260px,.8fr) minmax(420px,1.4fr);gap:14px}.dash-columns>.card{min-width:0;margin:0}.dash-title{margin:0 0 10px}.dash-calendar .mg{box-shadow:none;border:1px solid var(--bd)}.dash-calendar .dc{min-height:76px}.dash-calendar .add input{flex:1 1 130px}.dash-calendar .add select{flex:0 1 130px}
.cal-event{display:block;width:100%;text-align:left;border:0;border-radius:5px;padding:3px 5px;margin:3px 0;font-size:11px;cursor:pointer;white-space:normal;line-height:1.25}.cal-event.training{background:#e2f4e8;color:#17643a}.cal-event.match{background:#e2edff;color:#174b91}.cal-event.video{background:#eee7ff;color:#59399a}.cal-event.cohesion{background:#fff1d6;color:#81520b}.cal-event.other{background:#edf0f3;color:#4b5563}.cal-event.meeting{background:#fde4ee;color:#9b1c4a}.cal-event.rest{background:#dcf3f6;color:#0e6272}.cal-event{border-left:4px solid #9aa3af}.cal-event.training{border-left-color:#2e9d5b}.cal-event.match{border-left-color:#2a6fdb}.cal-event.video{border-left-color:#7c4dd6}.cal-event.cohesion{border-left-color:#e39a14}.cal-event.meeting{border-left-color:#d6336c}.cal-event.rest{border-left-color:#1499b0}.cal-event.other{border-left-color:#6b7280}div.card.m[role=button]:hover{outline:2px solid #f2c200;outline-offset:-2px}button.ev{border:0;width:100%;text-align:left;cursor:pointer;font-family:inherit}button.ev:hover{filter:brightness(1.1);outline:2px solid #f2c200}.cal-legend{display:flex;flex-wrap:wrap;gap:4px 6px;align-items:center;margin:8px 0}.cal-legend .cal-event{display:inline-block;width:auto;cursor:default;margin:0}.cal-tools{display:flex;gap:8px;align-items:center;flex-wrap:wrap;margin:8px 0}.event-modal-backdrop{position:fixed;inset:0;background:#081426aa;z-index:1000;display:flex;align-items:center;justify-content:center;padding:16px}.event-modal{background:var(--card,#fff);color:var(--tx,#14213d);border-radius:14px;padding:20px;width:min(680px,100%);max-height:92vh;overflow:auto;box-shadow:0 20px 60px #0005}.event-modal h2{margin:0 0 14px}.event-form-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}.event-form-grid label{display:block;font-size:12px;font-weight:700;margin-bottom:4px}.event-form-grid input,.event-form-grid select,.event-form-grid textarea{width:100%;min-width:0}.event-days{display:flex;flex-wrap:wrap;gap:7px;margin:8px 0}.event-days label{display:flex;align-items:center;gap:4px;background:var(--bg);border:1px solid var(--bd);padding:6px 9px;border-radius:8px}.event-modal-actions{display:flex;gap:8px;justify-content:flex-end;flex-wrap:wrap;margin-top:16px}.dc{cursor:pointer}.dc:hover{outline:2px solid #f2c200;outline-offset:-2px}
@media(max-width:600px){.event-form-grid{grid-template-columns:1fr}}
@media(max-width:900px){.dash-stats{grid-template-columns:repeat(2,minmax(0,1fr))}.dash-columns{grid-template-columns:1fr}}
@media(max-width:700px){body{padding-top:108px}header.app-rail{inset:62px 0 auto 0;width:100%;height:46px;padding:3px 8px;flex-direction:row;overflow-x:auto}.rail-logo,.rail-bottom{display:none}.app-rail nav,.app-rail #teamNav{flex-direction:row;width:auto;gap:5px}.app-rail #teamNav{margin:0 0 0 8px;padding:0 0 0 8px;border-top:0;border-left:1px solid #35425b}.app-rail nav a,.app-rail #teamNav a{width:40px;height:38px;flex:0 0 40px}.topbar{left:0;padding:0 12px}.topbar-controls{gap:7px}.season-tag{display:none}.topbar-title{font-size:15px}main{margin:0;padding:18px 14px 36px}}
.add{display:flex;gap:8px;align-items:center;flex-wrap:wrap}.add input,.add select{min-width:170px;max-width:100%}.add input[type=file]{flex:1}.empty{padding:18px;background:var(--sf);border-radius:12px;color:var(--mu)}


/* CODIFIER — grille inspirée de la logique Sportscode */
.cod-head{display:flex;align-items:center;justify-content:space-between;gap:12px;flex-wrap:wrap}.cod-clock{display:flex;align-items:center;gap:8px;flex-wrap:wrap}.cod-clock input{width:88px;font:800 25px 'Barlow Condensed',sans-serif;text-align:center;padding:7px}.cod-period{min-width:145px}.cod-grid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:9px}.cod-construction{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:9px}.cod-btn{min-height:76px;border:0;border-radius:10px;padding:12px 8px;color:#fff;font:800 14px 'Barlow Condensed',sans-serif;letter-spacing:.35px;cursor:pointer;box-shadow:0 2px 5px #14213d18}.cod-btn small{display:block;font:600 11px 'Source Sans 3',sans-serif;opacity:.88;margin-top:4px}.cod-btn:focus-visible{outline:3px solid #f2c200;outline-offset:2px}.cod-blue{background:#2457a6}.cod-green{background:#16764b}.cod-red{background:#bd3434}.cod-orange{background:#b76a16}.cod-purple{background:#6744a5}.cod-teal{background:#147c83}.cod-dark{background:#344256}.cod-gold{background:#987116}.cod-gray{background:#d9dee5;color:#263445}.cod-subgrid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:7px}.cod-subgrid button{border:1px solid var(--bd);background:var(--sf);color:var(--tx);border-radius:8px;padding:9px 7px;font-weight:700;cursor:pointer}.cod-subgrid button.active{background:#0b2a4a;color:#fff}.cod-meta{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:9px}.cod-meta label{display:block;font-size:12px;font-weight:700;color:var(--mu);margin-bottom:4px}.cod-meta select,.cod-meta input{width:100%;min-width:0}.cod-actions{display:flex;gap:7px;flex-wrap:wrap}.cod-event{display:grid;grid-template-columns:72px minmax(0,1fr) auto;gap:9px;align-items:center;padding:9px 0;border-bottom:1px solid var(--bd)}.cod-event time{font-weight:800;font-variant-numeric:tabular-nums;color:var(--mu)}.cod-event strong{display:block}.cod-event small{color:var(--mu)}.cod-stat-grid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:8px}.cod-stat{background:var(--bg);border:1px solid var(--bd);border-radius:9px;padding:10px}.cod-stat b{display:block;font:800 24px 'Barlow Condensed',sans-serif}.cod-hint{font-size:12px;color:var(--mu)}
@media(max-width:850px){.cod-grid,.cod-subgrid{grid-template-columns:repeat(3,minmax(0,1fr))}.cod-construction{grid-template-columns:repeat(3,minmax(0,1fr))}.cod-meta{grid-template-columns:1fr 1fr}.cod-stat-grid{grid-template-columns:1fr 1fr}}
@media(max-width:520px){.cod-grid,.cod-subgrid{grid-template-columns:repeat(2,minmax(0,1fr))}.cod-construction{grid-template-columns:1fr}.cod-meta{grid-template-columns:1fr}.cod-event{grid-template-columns:58px minmax(0,1fr) auto}.cod-btn{min-height:68px}}

/* CHRONOLOGIE horizontale type Sportscode */
 .cod-timeline-wrap{position:relative;overflow:auto;height:clamp(250px,36vh,390px);max-height:390px;min-height:250px;border:1px solid var(--bd);border-radius:9px;background:var(--card);overscroll-behavior:contain;scrollbar-gutter:stable;contain:strict}
.cod-timeline-labels{position:sticky;left:0;top:0;z-index:30;align-self:start;width:var(--labelw);background:var(--card);border-right:2px solid var(--bd);isolation:isolate;box-shadow:3px 0 7px #14213d18}
.cod-timeline-label.head{position:sticky;top:0;z-index:34;background:var(--sf)}
.cod-timeline-ruler{position:sticky;top:0;z-index:32;background:var(--sf)}
.cod-timeline-label{height:24px;padding:0 7px;font-size:10px}
.cod-timeline-lane{height:24px!important}
.cod-timeline-marker{top:3px;height:18px}
.cod-timeline-marker.zoomed{min-height:20px;padding:2px 5px}
@media(max-height:700px){.cod-timeline-wrap{height:32vh;min-height:210px;max-height:310px}}
.cod-timeline{--labelw:190px;display:grid;grid-template-columns:var(--labelw) max-content;width:max-content;min-width:100%;align-items:start}
.cod-timeline-labels{position:sticky;left:0;z-index:30;align-self:start;width:var(--labelw);background:var(--card);border-right:2px solid var(--bd);isolation:isolate;box-shadow:3px 0 7px #14213d18}
.cod-timeline-label{height:30px;display:flex;align-items:center;padding:0 8px;border-bottom:1px solid var(--bd);font-size:11px;font-weight:700;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;box-sizing:border-box}
.cod-timeline-label.head{height:34px;position:sticky;top:0;z-index:32;background:var(--sf);font-size:11px;border-bottom:2px solid var(--bd)}
.cod-timeline-track{position:relative;z-index:1;width:max-content;min-width:0;isolation:isolate}
.cod-timeline-ruler{height:34px;position:sticky;top:0;z-index:25;background:var(--sf);border-bottom:1px solid var(--bd);box-sizing:border-box}
.cod-timeline-ruler span{position:absolute;top:8px;transform:translateX(-50%);font-size:10px;color:var(--mu);border-left:1px solid var(--bd);padding-left:4px;height:26px;white-space:nowrap;font-variant-numeric:tabular-nums;background:var(--sf);line-height:1.2}.cod-timeline-ruler span:first-child{transform:none}.cod-timeline-ruler.fine span{font-size:9px;padding-left:3px}
.cod-timeline-lane{position:relative;overflow:hidden;border-bottom:1px solid var(--bd);background-image:linear-gradient(to right,transparent calc(100% - 1px),var(--bd) calc(100% - 1px));background-size:1.111111% 100%;box-sizing:border-box}
.cod-timeline-lane:nth-child(even){background-color:color-mix(in srgb,var(--bg) 55%,transparent)}
.cod-timeline-marker{position:absolute;top:5px;transform:translateX(-50%);width:12px;height:20px;border:1px solid #fff;border-radius:3px;background:#2457a6;box-shadow:0 1px 3px #0005;cursor:pointer;padding:0;overflow:hidden;z-index:1}.cod-timeline-marker .cod-marker-context{display:none}.cod-timeline-marker.zoomed{width:max-content;max-width:min(230px, calc(100% - 8px));min-width:78px;height:auto;min-height:24px;padding:3px 6px;border-radius:5px;white-space:normal;text-align:left;line-height:1.15;z-index:2}.cod-timeline-marker.edge-start{transform:none}.cod-timeline-marker.edge-end{transform:translateX(-100%)}.cod-timeline-marker.zoomed .cod-marker-context{display:block;color:var(--marker-text,#fff);font:700 10px/1.2 system-ui,sans-serif}.cod-timeline-marker.zoomed .cod-marker-context b{display:block;font-size:10px}.cod-timeline-marker.zoomed .cod-marker-context small{display:block;font-size:9px;font-weight:600;opacity:.95;margin-top:2px}
.cod-timeline-marker:hover{z-index:3;outline:2px solid #f2c200}
.cod-timeline-marker.pau{background:#2457a6}.cod-timeline-marker.opp{background:#bd3434}.cod-timeline-marker.neutral{background:#d9dee5;color:#263445}
.cod-timeline-controls{display:flex;gap:8px;align-items:center;flex-wrap:wrap}
.cod-timeline-controls input{width:140px}.cod-timeline-controls input{width:140px}
@media(max-width:600px){.cod-timeline{--labelw:142px}.cod-timeline-label{font-size:10px;padding:0 5px}}


.cod-timeline-playhead{position:absolute;z-index:6;top:0;bottom:0;width:2px;background:#e11d2e;box-shadow:0 0 0 1px #fff8;pointer-events:none}.cod-timeline-playhead:before{content:'';position:absolute;top:0;left:-5px;width:12px;height:12px;background:#e11d2e;border:2px solid #fff;border-radius:50%;box-shadow:0 1px 4px #0005}.cod-timeline-controls input[type=range]{accent-color:#d62828;cursor:ew-resize}

/* Grille CODIFIER compacte : une seule surface, extensible par catégories */
.cod-board{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:7px}
.cod-board-title{grid-column:1/-1;margin:7px 0 0;padding:5px 8px;border-left:4px solid #bd3434;background:color-mix(in srgb,var(--bg) 78%,transparent);font:800 13px 'Barlow Condensed',sans-serif;letter-spacing:.65px;color:var(--tx)}
.cod-board-title:first-child{margin-top:0}.cod-board-title.cod-title-orange{border-left-color:#e58a22}.cod-board-title.cod-title-green{border-left-color:#198754}.cod-board-title.cod-title-sky{border-left-color:#38a9df}
.cod-board .cod-btn{min-height:42px;padding:8px 6px;border-radius:7px;font-size:13px;line-height:1.1}
.cod-board .cod-btn small{font-size:10px;margin-top:2px}
@media(max-width:850px){.cod-board{grid-template-columns:repeat(3,minmax(0,1fr))}}
@media(max-width:520px){.cod-board{grid-template-columns:repeat(2,minmax(0,1fr))}.cod-board .cod-btn{min-height:42px}}


.match-tabs{display:flex;gap:7px;flex-wrap:wrap;margin:14px 0}.match-tabs button{border:1px solid var(--bd);background:var(--sf);color:var(--tx);border-radius:8px;padding:9px 14px;font-weight:700;cursor:pointer}.match-tabs button.on{background:#0B2A4A;color:#fff;border-color:#0B2A4A}
.data-table{width:100%;border-collapse:collapse;font-size:13px}.data-table th{background:#0B2A4A;color:#fff;text-align:left;padding:9px;white-space:nowrap}.data-table td{padding:8px;border-bottom:1px solid var(--bd);vertical-align:middle}.data-table tbody tr:nth-child(even){background:var(--bg)}.data-table select,.data-table input{max-width:100%;min-width:65px}
.lineup-layout{display:grid;grid-template-columns:minmax(230px,.8fr) minmax(360px,1.4fr);gap:14px;align-items:start}.player-pool{display:flex;flex-direction:column;gap:7px}.player-pool .player-row{display:flex;align-items:center;gap:7px;background:var(--bg);border:1px solid var(--bd);border-radius:8px;padding:7px}.player-row{cursor:grab}.player-row:active{cursor:grabbing}.player-row.called-player{border-color:#f2c200;background:#fff9dc}.player-row label{flex:1;font-weight:600}.player-row small{color:var(--mu)}.pitch-wrap{background:#e8f1e7;border-radius:12px;padding:10px;border:1px solid #b8cdbb}.pitch{position:relative;width:min(100%,520px);margin:0 auto;aspect-ratio:.72;background:repeating-linear-gradient(0deg,#79b681 0%,#79b681 12.5%,#6eaa78 12.5%,#6eaa78 25%);border:2px solid rgba(255,255,255,.9);border-radius:5px;overflow:hidden}.pitch:before{content:'';position:absolute;inset:0;background:linear-gradient(180deg,transparent 49.8%,rgba(255,255,255,.8) 49.8%,rgba(255,255,255,.8) 50.2%,transparent 50.2%);pointer-events:none}.pitch:after{content:'';position:absolute;width:28%;aspect-ratio:1;border:1px solid rgba(255,255,255,.8);border-radius:50%;left:36%;top:calc(50% - 14%);pointer-events:none}.pitch-box{position:absolute;left:24%;top:0;height:13%;width:52%;border:1px solid rgba(255,255,255,.8)}.pitch-box.right{left:24%;right:auto;top:auto;bottom:0}.pitch-slot{position:absolute;transform:translate(-50%,-50%);width:76px;min-height:48px;display:flex;align-items:center;justify-content:center;flex-direction:column;border:1px dashed rgba(255,255,255,.85);border-radius:9px;background:rgba(12,35,28,.25);color:#fff;font-size:11px;text-align:center;padding:3px;cursor:pointer;z-index:2}.pitch-slot.filled{background:#10294d;border:2px solid #f2c200;font-weight:700}.pitch-slot small{font-size:10px;opacity:.9}.pitch-slot.dragover{outline:3px solid #f2c200}.bench-list{display:flex;gap:7px;flex-wrap:wrap;min-height:42px;padding:8px;background:var(--bg);border-radius:8px}.bench-player{background:#fff;color:#14213d;border:1px solid var(--bd);border-radius:20px;padding:5px 10px;font-size:12px;cursor:grab}.bench-player.used{opacity:.45}.lineup-hint{font-size:13px;color:var(--mu);margin:6px 0 12px}.lineup-actions{display:flex;gap:8px;align-items:center;flex-wrap:wrap;margin:10px 0}.lineup-stat{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:8px}.lineup-stat .card{margin:0}
@media(max-width:850px){.lineup-layout{grid-template-columns:1fr}.pitch-slot{width:64px;min-height:43px;font-size:10px}.lineup-stat{grid-template-columns:1fr 1fr}}

.rpe-row{display:grid;grid-template-columns:minmax(110px,190px) 1fr 28px;gap:10px;align-items:center;margin:6px 0;font-size:14px}.rpe-track{background:var(--bd);border-radius:6px;height:20px;overflow:hidden}.rpe-fill{height:100%;border-radius:6px}.rpe-row b{text-align:right}@media(max-width:560px){.rpe-row{grid-template-columns:minmax(90px,120px) 1fr 24px;gap:6px;font-size:13px}}
.rpe-row.s4{grid-template-columns:minmax(110px,190px) 1fr 28px 64px}.rpe-row.load{grid-template-columns:minmax(110px,190px) 1fr 56px 64px}@media(max-width:560px){.rpe-row.s4{grid-template-columns:minmax(90px,120px) 1fr 24px 54px}.rpe-row.load{grid-template-columns:minmax(90px,120px) 1fr 44px 52px}}
.pie-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(290px,1fr));gap:10px}.pie-grid .card{margin-bottom:0}.pie-body{display:flex;align-items:center;gap:16px;flex-wrap:wrap}.pie-body svg{width:130px;height:130px;flex:none}.pie-lg{list-style:none;margin:0;padding:0;flex:1;min-width:130px}.pie-lg li{margin:6px 0}.dot{display:inline-block;width:12px;height:12px;border-radius:3px;margin-right:8px;vertical-align:-1px}
.duo-row{display:grid;grid-template-columns:104px 1fr 78px;gap:10px;align-items:center;margin:8px 0;font-size:14px}.duo-row b{text-align:right}
.rpe-row.w{grid-template-columns:minmax(110px,190px) 1fr 52px}@media(max-width:560px){.rpe-row.w{grid-template-columns:minmax(90px,120px) 1fr 44px}}
.fj-head{display:flex;align-items:center;gap:16px;background:#0B2A4A;color:#fff;border-radius:14px;padding:12px 16px;margin:12px 0}.fj-head img{width:64px;height:64px;object-fit:contain;background:#fff;border-radius:50%}.fj-head h2{margin:0;color:#fff;font-size:30px}.fj-season{color:#F2C200;font:700 20px "Barlow Condensed",sans-serif}
.fj-top{display:grid;grid-template-columns:minmax(0,1.25fr) minmax(0,1fr);gap:10px}.fj-top .card,.fj-mid .card{margin:0}.fj-mid{display:grid;grid-template-columns:230px 1fr;gap:10px}.fj-two{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:10px}.fj-two .card{margin:0}
.fj-id{display:grid;grid-template-columns:170px minmax(0,1fr);gap:20px;align-items:start}.fj-side{order:-1}.fj-car{display:grid;grid-template-columns:150px minmax(0,1fr);gap:10px 12px;align-items:center}.fj-car input,.fj-car select{width:100%;min-height:38px;padding:7px 10px;font-size:15px}.fj-side{display:flex;flex-direction:column;gap:10px}.fj-file{display:block;text-align:center;font:700 13px "Source Sans 3",sans-serif;border:1px dashed var(--bd);border-radius:8px;padding:6px;cursor:pointer;color:var(--mu)}.fj-file input{display:none}.fj-nophoto{aspect-ratio:3/4;display:grid;place-items:center;background:var(--bg);border-radius:10px;color:var(--mu);font-size:13px}.fj-car label{font-weight:700;font-size:13px;text-transform:uppercase}.fj-pitch{width:100%;max-width:110px;display:block;margin:0 auto;background:#eef3ea;border-radius:6px}
.fj-photo img{width:100%;aspect-ratio:3/4;object-fit:cover;object-position:top;border-radius:10px;display:block;margin-bottom:6px}.fj-pres{display:flex;flex-wrap:wrap;gap:4px 10px;justify-content:center;font-size:13px}.fj-left{display:flex;flex-direction:column;gap:10px;min-width:0}.fj-left>.card:last-child{flex:1}.fj-presc{display:flex;align-items:center;justify-content:center;gap:22px;flex-wrap:wrap}.fj-presc svg{width:120px;flex:none}.fj-presc .fj-pres{justify-content:flex-start;max-width:240px}.fj-mid{display:block!important}.fj-two.fj-one{grid-template-columns:1fr!important}.fj-sc-chart{max-width:560px;margin:0 auto}.fj-sctab{width:100%;border-collapse:collapse;table-layout:fixed;min-width:0!important;border:2px solid currentColor}.fj-sctab th,.fj-sctab td{border:1px solid currentColor;text-align:center;padding:6px 4px;font-weight:800;font-size:13px;text-transform:uppercase}.fj-sctab td{font-size:20px}.fj-sctab th.gen,.fj-sctab td.gen{background:rgba(214,69,69,.14)}.fj-sctab input.n{width:100%!important;min-width:0;box-sizing:border-box;text-align:center;font:800 20px "Source Sans 3",sans-serif;border:0;background:transparent;padding:0}.fj-radar{display:flex;align-items:center;gap:6px 18px;flex-wrap:wrap;margin-top:10px!important}.fj-radar h3{flex:0 0 100%}.fj-radar svg{flex:1 1 340px;max-width:480px;width:100%}.fj-radar .rd-side{flex:1 1 200px}.fj-rdl{display:flex;gap:6px 16px;flex-wrap:wrap;font-weight:700;font-size:13px;margin:0 0 8px}.fj-rdl i{display:inline-block;width:12px;height:12px;border-radius:3px;margin-right:6px;vertical-align:-1px}
.fj-ev{display:grid;grid-template-columns:100px 1fr;gap:8px;margin-bottom:6px}.fj-ev>div{padding:8px;border-radius:8px;text-align:center}.fj-ev textarea{margin:0;min-height:62px}
.fj input.n{width:62px}.fj input[type=file]{max-width:100%}
@media(max-width:1100px){.fj-top{grid-template-columns:1fr}}@media(max-width:560px){.fj-id{grid-template-columns:1fr}.fj-side{max-width:200px;margin:0 auto}}@media(max-width:900px){.fj-top,.fj-mid,.fj-two{grid-template-columns:1fr}}
.fj-p2t{display:none}
@media print{@page{size:A4;margin:9mm}
header.app-rail,.topbar,.match-tabs,button,.fj-file,main>.card,main>.empty{display:none!important}
body{padding-top:0!important;background:#fff!important;font-size:11px}main{margin:0!important;padding:0!important;max-width:none!important}
*{-webkit-print-color-adjust:exact;print-color-adjust:exact}
.fj{font-size:11px}.fj h3{font-size:15px;margin:8px 0 4px}.fj .card{box-shadow:none!important;border:1px solid #D5DDE8;padding:8px 10px!important;break-inside:avoid}
.fj-head{padding:8px 12px;margin:0 0 8px}.fj-head img{width:48px;height:48px}.fj-head h2{font-size:24px}
.fj-top{grid-template-columns:1.25fr 1fr!important}.fj-id{grid-template-columns:130px 1fr!important;gap:10px}.fj-car{grid-template-columns:105px 1fr!important;gap:4px 8px}.fj-car input,.fj-car select{min-height:24px!important;padding:2px 6px!important;font-size:11px!important;border:1px solid #cbd5e1}
.fj-mid{grid-template-columns:170px 1fr!important}.fj-two{grid-template-columns:1fr 1fr!important}
.fj input.n{width:40px!important;padding:1px 2px;font-size:10px}.data-table th,.data-table td{padding:4px!important;font-size:10px!important}
.fj svg[viewBox*="144"]{max-width:230px}.fj-ev textarea{min-height:46px!important}.fj-two textarea{min-height:150px!important}
.fj-p2{break-before:page;page-break-before:always}.fj-p2t{display:block;font:800 18px "Barlow Condensed",sans-serif;color:#0B2A4A;border-bottom:2px solid #F2C200;padding-bottom:4px;margin-bottom:6px}
.fj-p2 .fj-two{margin-top:8px}
.fj-gtab{display:none!important}
.fj-sctab th{font-size:9px!important}.fj-sctab td,.fj-sctab input.n{font-size:15px!important}.fj-sctab input.n{width:100%!important;padding:0!important}.fj-sc-chart{max-width:420px}
.fj-radar{margin-top:8px!important}.fj-radar h3{flex:0 0 100%}.fj-radar svg{max-width:330px;flex:0 0 330px}.fj-rdl{font-size:10px}.fj-radar .rd-side p{font-size:9px!important}
.fj-top{grid-template-columns:minmax(0,1.4fr) minmax(0,1fr)!important;align-items:stretch}
.fj-top>*,.fj-left>.card{min-width:0}
.fj-id{grid-template-columns:120px minmax(0,1fr)!important}.fj-car{grid-template-columns:90px minmax(0,1fr)!important}
.fj-presc{flex-wrap:nowrap;gap:12px;justify-content:flex-start}.fj-presc svg{width:80px}.fj-presc h3{margin:0 0 4px!important}
.fj-top>.card svg{max-width:100%!important;height:auto}
.fj .tw{overflow:visible!important}
.fj table,.fj .data-table{min-width:0!important;width:100%!important;table-layout:fixed}
.fj .data-table th,.fj .data-table td{white-space:normal!important;word-break:break-word;padding:3px 2px!important;font-size:8px!important;line-height:1.15;text-align:center}
.fj .data-table tr>th:first-child{width:11%;text-align:left}
.fj .data-table input.n{width:100%!important;min-width:0;box-sizing:border-box;padding:1px!important;font-size:9px!important;text-align:center;-moz-appearance:textfield;appearance:textfield}
.fj .data-table input.n::-webkit-inner-spin-button,.fj .data-table input.n::-webkit-outer-spin-button{-webkit-appearance:none;margin:0}
}
.home{position:relative}.home::before{content:"";position:fixed;inset:0;background:var(--crest) center/min(75vh,600px) no-repeat;opacity:.07;pointer-events:none;z-index:0}.home>*{position:relative;z-index:1}.home .card{background:color-mix(in srgb,var(--sf) 90%,transparent)}
.h-hero{display:flex;align-items:center;gap:16px;background:linear-gradient(120deg,#0B2A4A,#16396a);color:#fff;border-radius:14px;padding:16px 20px}.h-hero img{width:72px;height:72px;object-fit:contain;background:#fff;border-radius:50%;padding:3px}.h-hero h2{color:#fff;font-size:38px;margin:0}.h-date{color:#F2C200;font:700 19px "Barlow Condensed",sans-serif;text-transform:capitalize}
.h-grid{display:grid;grid-template-columns:minmax(0,1.7fr) minmax(0,1fr);gap:12px;margin-top:12px}.h-grid .card{margin:0}.h-col{display:flex;flex-direction:column;gap:12px}
.home .dc{min-height:86px;cursor:pointer}.home .dc:hover{background:color-mix(in srgb,var(--ac2) 12%,transparent)}.hto{outline:2px solid var(--ac2);outline-offset:-2px}.hsel{background:color-mix(in srgb,var(--ac2) 22%,transparent)}
.hc{display:block;width:100%;text-align:left;border:0;border-radius:4px;color:#fff;font:600 11px/1.3 "Source Sans 3",sans-serif;padding:1px 4px;margin-top:2px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;cursor:pointer}.hc.hb{background:#F2C200;color:#14213D}
.hdet{margin-top:12px;padding-top:10px;border-top:1px solid var(--bd)}.hm{padding:6px 0;border-bottom:1px solid var(--bd)}.hm .d{min-width:70px}
@media(max-width:1000px){.h-grid{grid-template-columns:1fr}}@media(max-width:560px){.home .dc{min-height:60px}.hc{font-size:10px}}
.hf5{display:inline-grid;place-items:center;width:30px;height:30px;border-radius:50%;color:#fff;font-weight:700;margin-right:5px}.hf5.fw{background:var(--ok)}.hf5.fl{background:var(--ko)}.hf5.fn{background:var(--mu)}.ent-tabs{display:flex;gap:8px;flex-wrap:wrap;margin:12px 0}.ent-tabs button{border:1px solid var(--bd);background:var(--sf);color:var(--tx);border-radius:999px;padding:8px 22px;font:700 18px "Barlow Condensed",sans-serif;text-transform:uppercase;letter-spacing:.6px;cursor:pointer}.ent-tabs button.on{background:var(--ac);color:var(--on);border-color:var(--ac)}
.ent-nav{display:flex;align-items:center;gap:10px;margin:4px 0 12px}.ent-nav h3{flex:1;margin:0;text-transform:capitalize;font-size:27px;text-align:center}
.ent-sess{padding:0!important;overflow:hidden}.ent-sh{display:flex;align-items:center;gap:14px;flex-wrap:wrap;padding:14px 16px;background:linear-gradient(120deg,#0B2A4A,#16396a);color:#fff}.ent-sh h3{margin:0;color:#fff;font-size:26px}.ent-sh .mu,.ent-sh label{color:#c9d6e8}.ent-time{font:800 28px "Barlow Condensed",sans-serif;background:#F2C200;color:#14213D;border-radius:8px;padding:2px 12px}.ent-sh .b{background:#F2C200;color:#14213D}.ent-sh input.n{background:#fff;color:#14213D}
.ent-kp{display:flex;gap:8px;flex-wrap:wrap;padding:12px 16px 0}.ent-kp span{border-radius:999px;padding:3px 12px;font-weight:700;font-size:14px;background:var(--bg);color:var(--mu)}.ent-kp .present{background:#2E8B5722;color:var(--ok)}.ent-kp .absent{background:#D6454522;color:var(--ko)}.ent-kp .excused{background:#E07B2422;color:#E07B24}.ent-kp .injured{background:#7B4FB822;color:#7B4FB8}
.ent-bar{height:8px;background:var(--bd);margin:10px 16px;border-radius:6px;overflow:hidden}.ent-bar i{display:block;height:100%;background:var(--ok)}
.ent-pls{display:grid;grid-template-columns:repeat(auto-fill,minmax(310px,1fr));gap:8px;padding:6px 16px 12px}.ent-pl{display:flex;align-items:center;gap:8px;background:var(--bg);border-radius:10px;padding:6px 10px}.ent-n{flex:1;font-weight:600;font-size:14px;min-width:0;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.sgs{display:flex;gap:4px}.sg{width:32px;height:32px;border-radius:8px;border:1px solid var(--bd);background:var(--sf);color:var(--mu);font-weight:700;cursor:pointer}.sg.on{color:#fff;border-color:transparent}.sg.on.present{background:var(--ok)}.sg.on.absent{background:var(--ko)}.sg.on.excused{background:#E07B24}.sg.on.injured{background:#7B4FB8}.ent-pl select{width:66px;padding:4px}
.ent-week{display:grid;grid-template-columns:repeat(7,minmax(0,1fr));gap:8px}.ent-day{background:color-mix(in srgb,var(--sf) 90%,transparent);border-radius:12px;box-shadow:var(--sh);padding:8px;min-height:150px}.ent-day.tdy{outline:2px solid var(--ac2)}.ent-dh{display:flex;justify-content:space-between;align-items:baseline;cursor:pointer;font-weight:700;text-transform:capitalize;border-bottom:1px solid var(--bd);padding-bottom:4px}
.ec{display:block;width:100%;text-align:left;border:0;border-radius:8px;color:#fff;font:600 12px/1.3 "Source Sans 3",sans-serif;padding:5px 7px;margin-top:6px;cursor:pointer}.ec small{display:block;font-weight:400;opacity:.9}
.ent-add{margin-top:12px}.ent-add>summary{cursor:pointer;font-size:17px}
@media(max-width:900px){.ent-week{grid-template-columns:1fr}}

/* Bilan présences : tableau de pilotage */
.pres-dashboard{--pres-navy:#102b4b;--pres-gold:#f2c200}.pres-head{display:flex;justify-content:space-between;align-items:end;gap:18px;padding:20px 22px;margin:2px 0 14px;border-radius:16px;background:linear-gradient(115deg,#102b4b,#1b4168);color:#fff}.pres-eyebrow{font-size:10px;font-weight:800;letter-spacing:1.6px;color:#f2c200}.pres-head h2{font-size:30px;margin:4px 0 2px;color:#fff}.pres-head p{margin:0;color:#d4dfec;font-size:13px}.pres-filter{display:flex;flex-direction:column;gap:4px;min-width:190px;font-size:12px;color:#d4dfec;font-weight:700}.pres-filter select{background:#fff;color:#14213d;border:0;border-radius:8px;padding:9px 11px}.pres-kpis{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:10px;margin-bottom:14px}.pres-kpi{display:flex;align-items:center;gap:12px;padding:15px;background:var(--sf);border:1px solid var(--bd);border-radius:13px;box-shadow:var(--sh);min-width:0}.pres-kpi-icon{width:38px;height:38px;display:grid;place-items:center;flex:none;border-radius:11px;background:#f2c20022;color:#9a7600;font-size:19px;font-weight:800}.pres-kpi>div{min-width:0}.pres-kpi strong{display:block;font:800 25px/1.05 "Barlow Condensed",sans-serif;color:var(--tx);white-space:nowrap}.pres-kpi strong small{font:700 12px "Source Sans 3",sans-serif;color:var(--mu)}.pres-kpi small{display:block;color:var(--mu);font-size:11px;margin-top:4px}.pres-panel{background:var(--sf);border:1px solid var(--bd);border-radius:15px;box-shadow:var(--sh);overflow:hidden}.pres-panel-head{display:flex;justify-content:space-between;align-items:center;gap:12px;padding:17px 18px;border-bottom:1px solid var(--bd)}.pres-panel-head h3{margin:0;font-size:22px}.pres-panel-head p{margin:3px 0 0;color:var(--mu);font-size:12px}.pres-search{width:min(260px,100%);padding:9px 11px;border-radius:8px}.pres-table-wrap{overflow:auto}.pres-table{width:100%;min-width:930px;border-collapse:separate;border-spacing:0;font-size:13px}.pres-table th{background:#f0f3f8;color:#52647c;font-size:10px;font-weight:800;letter-spacing:.35px;text-transform:uppercase;padding:12px 10px;white-space:nowrap}.pres-table td{padding:11px 10px;border-bottom:1px solid var(--bd);white-space:nowrap}.pres-table tbody tr:hover{background:#f7f9fc}.pres-table tbody tr:last-child td{border-bottom:0}.pres-table td:first-child{min-width:175px}.pres-tag{display:inline-block;margin-left:6px;padding:2px 6px;border-radius:5px;background:#e8eef6;color:#425875;font-size:10px;font-weight:800}.pres-good{color:#23824e;font-weight:700}.pres-bad{color:#c43d3d;font-weight:700}.pres-rate{display:flex;align-items:center;gap:8px;min-width:105px}.pres-rate strong{width:38px;font-size:12px}.pres-rate>span{height:6px;flex:1;background:#e8edf3;border-radius:99px;overflow:hidden}.pres-rate i{display:block;height:100%;border-radius:99px}.pres-legend{display:flex;align-items:center;gap:13px;flex-wrap:wrap;padding:12px 16px;border-top:1px solid var(--bd);font-size:11px;color:var(--mu)}.pres-legend span:not(.pres-note){display:flex;align-items:center;gap:5px}.pres-legend i{width:8px;height:8px;border-radius:50%;display:inline-block}.pres-note{flex:1 1 100%;font-style:italic}.pres-empty{padding:28px;text-align:center;color:var(--mu)}.pres-empty strong{color:var(--tx)}.pres-empty p{margin:4px 0}.pres-foot{display:flex;gap:8px 18px;flex-wrap:wrap;padding:12px 3px;color:var(--mu);font-size:11px}.pres-foot strong{color:var(--tx)}
@media(max-width:900px){.pres-kpis{grid-template-columns:repeat(2,minmax(0,1fr))}}
@media(max-width:600px){.pres-head{align-items:stretch;flex-direction:column;padding:17px}.pres-filter{min-width:0}.pres-kpis{gap:7px}.pres-kpi{padding:11px;gap:8px}.pres-kpi-icon{width:32px;height:32px}.pres-kpi strong{font-size:22px}.pres-panel-head{align-items:stretch;flex-direction:column}.pres-search{width:100%}}


/* Matchs — même gabarit que les bandeaux Accueil équipe et Entraînement */
.rec-hero{display:flex;align-items:center;gap:16px;margin:0 0 16px;padding:16px 20px;border-radius:14px;border-left:8px solid #E5484D;color:#fff;background:linear-gradient(120deg,#0B2A4A,#16396a);box-shadow:none;min-height:112px}
.rec-hero-title{display:flex;align-items:center;gap:16px;min-width:0;flex:1}.rec-hero-title img{width:72px;height:72px;object-fit:contain;flex:none;background:#fff;border-radius:50%;padding:3px}.rec-hero-title h2{font-size:38px;line-height:1.08;margin:0;color:#fff;font-weight:800;letter-spacing:0}.rec-hero-title p{margin:2px 0 0;color:#F2C200;font:700 19px "Barlow Condensed",sans-serif;text-transform:capitalize}
.rec-kpis{display:flex;align-items:stretch;justify-content:flex-end;flex:1;position:relative;z-index:1;min-width:0}.rec-kpis>div{padding:0 13px;border-left:1px solid rgba(255,255,255,.25);display:flex;flex:1 1 0;flex-direction:column;align-items:center;justify-content:center;min-width:0}.rec-kpis strong{font:800 27px/1.05 "Barlow Condensed",sans-serif;color:#F2C200;white-space:nowrap}.rec-kpis span{font-size:11px;color:#fff;text-align:center;white-space:normal;margin-top:4px}
.rec-preview{border-top:4px solid #F2C200}
.rec-stadium{height:118px;margin:-16px -16px 14px;border-radius:11px 11px 0 0;background-size:cover;background-position:center 58%;position:relative;overflow:hidden}
.rec-stadium:after{content:"";position:absolute;inset:0;background:linear-gradient(90deg,rgba(7,28,49,.78),rgba(7,28,49,.12)),linear-gradient(0deg,rgba(7,28,49,.35),transparent 65%)}
.rec-stadium-label{position:absolute;z-index:1;left:14px;bottom:11px;color:#fff;font:800 17px "Barlow Condensed",sans-serif;letter-spacing:.7px;text-transform:uppercase}
.rec-stadium-label small{display:block;color:#f2c200;font:700 10px "Source Sans 3",sans-serif;letter-spacing:1.2px}
.rec-preview{overflow:hidden}
@media(max-width:600px){.rec-stadium{height:105px;margin:-14px -14px 12px}}
.rec-preview-head{display:flex;justify-content:space-between;align-items:flex-start;gap:10px}.rec-preview-score{font:800 30px/1 "Barlow Condensed",sans-serif;color:var(--tx);white-space:nowrap}.rec-preview-meta{font-size:12px;color:var(--mu);margin-top:4px}.rec-preview-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:8px;margin:13px 0}.rec-preview-stat{background:var(--bg);border-radius:9px;padding:10px}.rec-preview-stat strong{display:block;font:800 22px "Barlow Condensed",sans-serif;color:var(--tx)}.rec-preview-stat span{font-size:11px;color:var(--mu)}.rec-preview-pair{display:flex;justify-content:space-between;gap:10px;padding:8px 0;border-bottom:1px solid var(--bd);font-size:13px}.rec-preview-pair b{white-space:nowrap}.rec-preview-bar{height:9px;border-radius:20px;overflow:hidden;background:#dfe5ec;display:flex;margin:8px 0 4px}.rec-preview-bar i{display:block;background:#F2C200}.rec-row-selected{background:#fff8d8!important;box-shadow:inset 4px 0 #F2C200}

.rec-toolbar{display:flex;justify-content:space-between;align-items:center;gap:14px;margin:0 0 16px;flex-wrap:wrap}.rec-filters{display:flex;gap:7px;flex-wrap:wrap}.rec-filter{border:1px solid var(--bd);background:var(--sf);color:var(--tx);border-radius:24px;padding:9px 16px;font:700 14px "Source Sans 3",sans-serif;cursor:pointer}.rec-filter.on{background:#0b2a4a;color:#fff;border-color:#0b2a4a}.rec-search{display:flex;align-items:center;gap:8px;min-width:min(330px,100%);background:var(--sf);border:1px solid var(--bd);border-radius:11px;padding:0 12px}.rec-search span{font-size:22px;color:var(--mu)}.rec-search input{border:0!important;outline:0;background:transparent!important;box-shadow:none!important;width:100%;padding:11px 0!important}
.med-grid2{display:grid;grid-template-columns:minmax(0,1.3fr) minmax(0,1fr);gap:14px;align-items:start}.med-grid2>.card{margin:0 0 10px}@media(max-width:800px){.med-grid2{grid-template-columns:1fr}}
.med-obj{text-align:center;font-weight:800;color:#8a6a00;margin:0 0 6px;letter-spacing:.2px}.med-flow{display:flex;flex-direction:column;align-items:center;gap:6px}.med-step{background:color-mix(in srgb,var(--ac) 9%,var(--sf));border-radius:10px;padding:9px 16px;font-weight:700;text-align:center;width:min(100%,320px)}.med-step.end{background:var(--ac2);color:#14213D}.med-arrow{color:var(--ac2);font-size:22px;line-height:1;font-weight:900}.med-branches{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;width:100%}.med-branches div{border:2px solid var(--ac2);border-radius:10px;padding:9px 6px;text-align:center;font-weight:700}
.med-contact{background:#0b2a4a;color:#fff}.med-contact h3,.med-contact .med-role{color:#F2C200}.med-role{font-weight:800;text-transform:uppercase;font-size:13px;margin:0 0 4px}.med-contact a{color:#F2C200;font-weight:700}
.med-badge{display:inline-block;border-radius:999px;padding:3px 10px;font-size:12px;font-weight:700}.med-badge.out{background:#fde1df;color:#b52f2a}.med-badge.rep{background:#fff2c2;color:#775900}.med-badge.ok{background:#d9f1e2;color:#16713b}
.med-item{display:grid;grid-template-columns:minmax(0,1fr) auto;gap:10px;align-items:center;padding:12px 0;border-bottom:1px solid var(--bd)}.med-item:last-child{border-bottom:0}.med-meta{display:flex;gap:4px 16px;flex-wrap:wrap;color:var(--mu);font-size:14px;margin-top:4px}.med-actions{display:flex;gap:6px;flex-wrap:wrap;justify-content:flex-end;align-items:center}@media(max-width:700px){.med-item{grid-template-columns:1fr}.med-actions{justify-content:flex-start}}
button.med-btn{border:1px solid var(--bd);background:var(--sf);color:var(--tx);border-radius:10px;padding:6px 11px;font:700 13px "Source Sans 3",sans-serif;cursor:pointer}button.med-btn:hover{border-color:var(--ac)}.med-badge.new{background:#ffe3cc;color:#a14a00}.dash-inj-h{display:flex;justify-content:space-between;align-items:center;gap:8px}.dash-inj-h button{border:0;background:none;color:var(--ac);font-weight:800;cursor:pointer;padding:0}.dash-inj{display:flex;gap:8px;align-items:center;flex-wrap:wrap;padding:7px 0;border-bottom:1px solid var(--bd)}.dash-inj:last-child{border-bottom:0}.dash-inj .mu{font-size:13px}.pmed-chk{display:flex;gap:8px;align-items:center;font-weight:700;margin:0!important;color:var(--tx)!important}.pmed-chk input{width:auto!important}
.med-form{display:grid;grid-template-columns:repeat(auto-fit,minmax(190px,1fr));gap:10px}.med-form label{display:block;font-size:13px;font-weight:700;color:var(--mu);margin-bottom:3px}.med-form input,.med-form select{width:100%}
.rec-view-switch{display:inline-flex;gap:6px;flex-wrap:wrap}.rec-view-btn{border:1px solid var(--bd);background:var(--sf);color:var(--tx);padding:6px 16px;border-radius:999px;font:700 17px "Source Sans 3",sans-serif;cursor:pointer}.rec-view-btn:hover{border-color:var(--ac)}.rec-view-btn.on{background:var(--ac);color:var(--on);border-color:var(--ac)}.rec-class-body{padding:0 18px 18px}.rec-layout{display:grid;grid-template-columns:minmax(0,1.8fr) minmax(260px,.8fr);gap:16px;align-items:start}.rec-table-card{padding:0;overflow:hidden}.rec-section-head{padding:17px 18px 12px;display:flex;align-items:center;justify-content:space-between;gap:12px}.rec-section-head h3,.rec-summary h3,.rec-add-card h3{margin:0;font-size:23px}.rec-section-head p{margin:3px 0 0}.rec-season{background:#fff4bf;color:#735900;border-radius:20px;padding:5px 11px;font-size:12px;font-weight:700;white-space:nowrap}.rec-table{width:100%;border-collapse:collapse;min-width:670px}.rec-table thead{background:#0b2a4a;color:#fff}.rec-table th{padding:12px 10px;font-size:13px;text-align:left;white-space:nowrap}.rec-table td{padding:11px 10px;border-bottom:1px solid var(--bd);font-size:14px}.rec-table tbody tr:hover{background:color-mix(in srgb,var(--ac2) 8%,var(--sf))}.rec-date{font-weight:700;white-space:nowrap}.rec-date small{display:block;color:var(--mu);font-weight:400}.rec-comp{display:inline-block;padding:4px 8px;border-radius:6px;background:#e8eef6;color:#183a5b;font-size:11px;font-weight:700;white-space:nowrap}.rec-comp.cup{background:#fff2c2;color:#775900}.rec-comp.friendly{background:#e5f3eb;color:#27623e}.rec-score{display:inline-block;min-width:62px;text-align:center;border-radius:8px;padding:5px 8px;font-weight:800;font-size:16px}.rec-score.win{background:#d9f1e2;color:#16713b}.rec-score.draw{background:#e7edf4;color:#40536a}.rec-score.loss{background:#fde1df;color:#b52f2a}.rec-score.pending{background:#f0f2f5;color:#68778a}.rec-result{display:inline-flex;align-items:center;justify-content:center;width:25px;height:25px;border-radius:50%;font-weight:800;font-size:12px}.rec-result.win{background:#168a49;color:white}.rec-result.draw{background:#7c8b9b;color:white}.rec-result.loss{background:#d64545;color:white}.rec-result.pending{background:#e7edf4;color:#68778a}.rec-open{border:0;background:none;color:#0b2a4a;font-weight:700;cursor:pointer;white-space:nowrap}.rec-foot{margin:0;padding:12px 17px;color:var(--mu);font-size:12px;border-top:1px solid var(--bd)}.rec-side{display:grid;gap:14px}.rec-summary h3{margin-bottom:13px}.rec-goal-line{display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid var(--bd);font-size:14px}.rec-goal-line b{font-size:17px}.rec-winbar{height:10px;border-radius:8px;background:#d64545;display:flex;overflow:hidden;margin:17px 0 8px}.rec-winbar span{background:#168a49}.rec-winbar i{background:#8795a5}.rec-legend{display:flex;flex-wrap:wrap;gap:9px;font-size:11px;color:var(--mu)}.rec-add-card>.card{box-shadow:none;border:0;padding:0;margin:0}.rec-add-card .add{display:flex;flex-direction:column;align-items:stretch}.rec-add-card .add>*{width:100%;max-width:none}.rec-add-card .player-pool{max-height:180px;overflow:auto}
@media(max-width:1100px){.rec-layout{grid-template-columns:1fr}.rec-side{grid-template-columns:1fr 1fr}.rec-hero{flex-wrap:wrap}.rec-hero-title{flex:1 1 100%}.rec-kpis{flex:1 1 100%;justify-content:space-around;border-top:1px solid rgba(255,255,255,.2);padding-top:10px}.rec-kpis>div:first-child{border-left:0}}
@media(max-width:600px){.rec-hero{padding:16px;border-left-width:8px;gap:14px;min-height:0}.rec-hero-title{gap:13px;min-width:0}.rec-hero-title img{width:72px;height:72px}.rec-hero-title h2{font-size:27px}.rec-hero-title p{font-size:17px}.rec-kpis{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:0 8px;padding-top:10px}.rec-kpis>div{padding:8px 4px;border-left:0;border-top:1px solid rgba(255,255,255,.18)}.rec-kpis strong{font-size:23px}.rec-kpis span{font-size:10px}.rec-toolbar{align-items:stretch}.rec-filters{overflow-x:auto;flex-wrap:nowrap}.rec-filter{white-space:nowrap}.rec-search{min-width:100%}.rec-side{grid-template-columns:1fr}}


/* V3-19 : accessibilité, messages intégrés, sauvegarde */
.topbar-title span{color:#5B6B82}
.st button.on{color:#9A7400}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]) .st button.on{color:var(--ac2)}}
:root[data-theme="dark"] .st button.on{color:var(--ac2)}
[role=button][onclick]{cursor:pointer}[role=button]:focus-visible{outline:3px solid var(--ac2);outline-offset:2px}
.app-rail nav a,.app-rail #teamNav a{flex-direction:column;width:100%;height:50px;gap:2px}
.nav-lbl{font:600 11px/1.1 "Source Sans 3",sans-serif;display:block;color:inherit}
@media(max-width:700px){.app-rail nav a,.app-rail #teamNav a{width:auto;min-width:58px;height:40px;padding:0 4px}}
.topbar-controls{gap:10px}.bk-btn{font:700 13px "Source Sans 3",sans-serif;padding:6px 10px;border-radius:8px;border:1px solid var(--bd);background:var(--sf);color:var(--tx);cursor:pointer}
.bk-info{font-size:12px;color:var(--mu)}.bk-info.late{color:#B3261E;font-weight:700}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]) .bk-info.late{color:var(--ko)}}
:root[data-theme="dark"] .bk-info.late{color:var(--ko)}
@media(max-width:700px){.season-tag,.coach-tag,.topbar-title span,.topbar-controls label{display:none}.topbar{padding:0 10px}.topbar-controls{gap:6px}.topbar-controls .team-picker{width:82px}.bk-btn{font-size:12px;padding:6px 8px}.bk-info{max-width:74px;font-size:11px;line-height:1.15}.bk-info:not(.late){display:none}}
#toasts{position:fixed;left:50%;bottom:calc(18px + env(safe-area-inset-bottom,0px));transform:translateX(-50%);z-index:290;display:flex;flex-direction:column;gap:8px;width:min(520px,calc(100vw - 24px))}
.toast{display:flex;gap:10px;align-items:flex-start;background:var(--tx);color:var(--bg);border-left:5px solid #F2C200;border-radius:10px;padding:11px 14px;font-size:14px;box-shadow:0 6px 20px rgba(0,0,0,.25)}
.toast.err{border-left-color:#E5484D}.toast.ok{border-left-color:#2E8B57}.toast button{margin-left:auto;background:none;border:0;color:inherit;font-size:18px;cursor:pointer;line-height:1}
.cfm{position:fixed;left:50%;bottom:calc(18px + env(safe-area-inset-bottom,0px));transform:translateX(-50%);z-index:300;width:min(560px,calc(100vw - 24px));background:var(--sf);color:var(--tx);border:1px solid #D64545;border-radius:12px;padding:14px 16px;box-shadow:0 10px 30px rgba(0,0,0,.3)}
.cfm p{margin:0 0 10px}.cfm div{display:flex;gap:8px;justify-content:flex-end;flex-wrap:wrap}
.cfm button{font:700 14px "Source Sans 3",sans-serif;padding:8px 14px;border-radius:8px;border:1px solid var(--bd);background:var(--sf);color:var(--tx);cursor:pointer}
.cfm button.y{background:#B3261E;border-color:#B3261E;color:#fff}

#gate{position:fixed;inset:0;z-index:200;background:var(--bg);display:grid;place-items:center;padding:16px}
#gate .box{background:var(--sf);border-radius:14px;box-shadow:var(--sh);padding:24px;width:min(380px,100%)}
#gate .gate-logo{width:84px;height:84px;margin:0 auto 14px;display:grid;place-items:center;background:#fff;border-radius:16px;overflow:hidden}#gate .gate-logo img{width:76px;height:76px;object-fit:contain}
#gate h2{font-size:30px;margin:0 0 4px;text-align:center}#gate .box>p:first-of-type{text-align:center}#gate p{margin:0 0 14px;color:var(--mu);font-size:14px}
#gate label{display:block;font-weight:600;font-size:14px;margin:10px 0 4px}#gate input{width:100%;min-height:42px}
#gate .go{width:100%;margin-top:16px;min-height:44px}#gate .er{color:#B3261E;font-size:14px;margin:10px 0 0;min-height:20px}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]) #gate .er{color:var(--ko)}}
:root[data-theme="dark"] #gate .er{color:var(--ko)}

/* Gestion des comptes joueurs Supabase */
.player-account-panel{margin-top:16px}.player-account-panel .account-status{font-size:12px;color:var(--mu)}.player-account-panel .account-actions{display:flex;gap:6px;flex-wrap:wrap}.player-account-panel .account-actions button{font-size:12px;padding:6px 9px}.player-account-panel .account-state{font-weight:700;font-size:12px}.player-account-panel .account-state.ok{color:#23834b}.player-account-panel .account-state.off{color:#b7791f}
.rec-search-row{display:flex;gap:10px;align-items:stretch;width:100%}.rec-search-row .rec-search{flex:1;min-width:0}.rec-add-btn{white-space:nowrap;border-radius:11px}

/* Menu compte (remplace le bouton Aperçu) */
.acct{position:relative}.acct-pop{position:absolute;right:0;top:calc(100% + 8px);min-width:210px;background:var(--sf);color:var(--tx);border:1px solid var(--bd);border-radius:10px;box-shadow:0 10px 28px #0005;padding:6px;display:flex;flex-direction:column;gap:4px;z-index:70}.acct-pop[hidden]{display:none}.acct-pop button{width:100%;text-align:left;padding:11px 12px;border:0;border-radius:7px;background:transparent;color:inherit;font:700 14px "Source Sans 3",sans-serif;cursor:pointer}.acct-pop button:hover,.acct-pop button:focus-visible{background:var(--bg)}.topbar:has(.acct-pop:not([hidden])){z-index:40}
/* Mobile / tactile : plus d'infobulle (elle restait collée après un appui et masquait les onglets) */
@media(max-width:700px),(hover:none){.app-rail a[data-tip]:hover:after,.app-rail a[data-tip]:focus:after,.app-rail a[data-tip]:active:after{display:none!important;content:none!important}.app-rail nav a:not(.on):hover,.app-rail #teamNav a:not(.on):hover{background:transparent}}

/* Navigation mobile joueur : barre fixe en bas, accessible au pouce */
@media(max-width:700px){
  body.player-preview{
    padding-top:62px;
    padding-bottom:calc(76px + env(safe-area-inset-bottom,0px));
  }
  body.player-preview header.app-rail{
    position:fixed;
    inset:auto 0 0 0;
    width:100%;
    height:calc(68px + env(safe-area-inset-bottom,0px));
    min-height:68px;
    padding:7px 8px calc(7px + env(safe-area-inset-bottom,0px));
    flex-direction:row;
    align-items:center;
    justify-content:flex-start;
    gap:8px;
    overflow-x:auto;
    overflow-y:hidden;
    -webkit-overflow-scrolling:touch;
    overscroll-behavior-x:contain;
    background:#111d38;
    border-right:0;
    border-top:1px solid rgba(255,255,255,.12);
    box-shadow:0 -5px 18px rgba(8,20,38,.14);
    z-index:100;
  }
  body.player-preview .app-rail .rail-logo,
  body.player-preview .app-rail .rail-bottom{display:none!important}
  body.player-preview .app-rail nav,
  body.player-preview .app-rail #teamNav{
    display:flex;
    flex:0 0 auto;
    flex-direction:row;
    align-items:center;
    justify-content:flex-start;
    width:max-content;
    gap:6px;
    margin:0!important;
    padding:0!important;
    border:0!important;
  }
  body.player-preview .app-rail #teamNav{
    margin-left:4px!important;
    padding-left:8px!important;
    border-left:1px solid #35425b!important;
  }
  body.player-preview .app-rail nav a,
  body.player-preview .app-rail #teamNav a{
    flex:0 0 48px;
    width:48px;
    height:48px;
    min-width:48px;
    border-radius:11px;
    touch-action:manipulation;
  }
  body.player-preview .app-rail nav a .nav-icon,
  body.player-preview .app-rail #teamNav a .nav-icon{font-size:21px}
  body.player-preview .topbar{left:0;right:0;top:0}
  body.player-preview main{
    margin:0;
    padding:16px 12px calc(104px + env(safe-area-inset-bottom,0px));
  }
}


body.player-preview .player-med-switch{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin:0 0 14px}
body.player-preview .player-med-switch button{min-height:48px;border:1px solid var(--bd);border-radius:11px;background:var(--sf);color:var(--tx);font:800 15px "Source Sans 3",sans-serif;cursor:pointer;padding:10px}
body.player-preview .player-med-switch button.active{background:#244f9d;color:#fff;border-color:#244f9d}
@media(max-width:700px){body.player-preview .player-med-switch button{min-height:52px;font-size:14px}}


/* V18 : navigation éducateur fixe en bas sur mobile */
@media (max-width:700px){
  body:not(.player-preview){padding-top:62px;padding-bottom:calc(82px + env(safe-area-inset-bottom,0px))}
  body:not(.player-preview) header.app-rail{
    position:fixed;inset:auto 0 0 0;width:100%;height:calc(68px + env(safe-area-inset-bottom,0px));
    box-sizing:border-box;padding:6px 8px calc(6px + env(safe-area-inset-bottom,0px));
    display:flex;flex-direction:row;align-items:center;gap:8px;overflow-x:auto;overflow-y:hidden;
    background:#111d38;z-index:40;border-top:1px solid rgba(255,255,255,.12);border-right:0;
    -webkit-overflow-scrolling:touch;scrollbar-width:none
  }
  body:not(.player-preview) header.app-rail::-webkit-scrollbar{display:none}
  body:not(.player-preview) .app-rail .rail-logo,
  body:not(.player-preview) .app-rail .rail-bottom{display:none!important}
  body:not(.player-preview) .app-rail nav,
  body:not(.player-preview) .app-rail #teamNav{
    display:flex;flex:0 0 auto;flex-direction:row;align-items:center;gap:4px;width:max-content;margin:0;padding:0;border:0
  }
  body:not(.player-preview) .app-rail #teamNav{padding-left:8px;border-left:1px solid #35425b}
  body:not(.player-preview) .app-rail nav a,
  body:not(.player-preview) .app-rail #teamNav a{
    display:flex;flex:0 0 62px;flex-direction:column;align-items:center;justify-content:center;gap:3px;
    width:62px;min-width:62px;height:54px;padding:4px 2px;border-radius:9px;white-space:nowrap
  }
  body:not(.player-preview) .app-rail nav a .nav-icon,
  body:not(.player-preview) .app-rail #teamNav a .nav-icon{font-size:19px;line-height:1}
  body:not(.player-preview) .app-rail nav a .nav-lbl,
  body:not(.player-preview) .app-rail #teamNav a .nav-lbl{display:block;font-size:10px;line-height:1.1;text-align:center}
  body:not(.player-preview) .app-rail a[data-tip]:hover:after{display:none!important;content:none!important}
  body:not(.player-preview) main{margin:0;padding:18px 14px calc(28px + env(safe-area-inset-bottom,0px))}
}

.cod-row-select{width:100%;border:0;background:transparent;color:inherit;text-align:left;font:inherit;cursor:pointer}
.cod-row-select:hover{background:color-mix(in srgb,var(--ac) 10%,var(--card))}
.cod-timeline-marker.sorter-selected{outline:3px solid #f2b705;outline-offset:2px;z-index:8;filter:brightness(1.12)}
.cod-sorter-backdrop{position:fixed;inset:0;z-index:10000;background:rgba(7,18,38,.68);display:flex;align-items:center;justify-content:center;padding:clamp(10px,3vw,28px);box-sizing:border-box;overflow:auto}
.cod-sorter{border:2px solid var(--ac);width:min(1120px,100%);max-height:min(88vh,900px);overflow:auto;box-shadow:0 24px 80px rgba(0,0,0,.35);background:var(--card,var(--sf));padding:clamp(14px,2vw,24px);box-sizing:border-box}
.cod-sorter-backdrop .cod-sorter-row:last-of-type{margin-bottom:4px}
.cod-sorter-backdrop .cod-sorter-fields label{min-width:0}
.cod-sorter-backdrop .cod-sorter-fields input:focus,.cod-sorter-backdrop .cod-sorter-fields select:focus{outline:2px solid var(--ac);outline-offset:1px}
body.cod-sorter-open{overflow:hidden}
.cod-sorter-row{display:flex;align-items:flex-start;gap:10px;padding:12px 0;border-bottom:1px solid var(--bd)}
.cod-sorter-color{width:9px;min-width:9px;align-self:stretch;border-radius:5px}
.cod-sorter-fields{display:grid;grid-template-columns:repeat(4,minmax(120px,1fr));gap:9px;flex:1}
.cod-sorter-fields label{display:flex;flex-direction:column;gap:4px;font-size:11px;font-weight:700;color:var(--mu)}
.cod-sorter-fields input,.cod-sorter-fields select{width:100%;min-width:0;box-sizing:border-box;padding:8px;border:1px solid var(--bd);border-radius:7px;background:var(--sf);color:var(--tx);font:inherit;font-size:12px}
.cod-sorter-fields .wide{grid-column:span 2}
@media(max-width:760px){.cod-sorter-fields{grid-template-columns:repeat(2,minmax(0,1fr))}.cod-sorter-fields .wide{grid-column:span 2}}

.cod-modebar{border:1px solid var(--bd)}
.cod-modebar .b.primary{background:var(--ac);color:#fff}
.cod-mode-edit .cod-board{opacity:.42;filter:grayscale(.25);pointer-events:none}
.cod-mode-edit .cod-timeline-marker{cursor:pointer}
.cod-mode-edit .cod-timeline-marker.sorter-selected{outline:3px solid #f2b705;outline-offset:2px}
.cod-timeline-label:not(.has-events){color:transparent;cursor:default}
.cod-timeline-label.has-events{color:var(--tx);font-weight:800}
.cod-workspace .cod-timeline-label{user-select:none}
</style>
<style id="pau-performance-report-style">
.perf-report{background:#f4f6fa;color:#14233b;border:1px solid #dce3ed;border-radius:16px;padding:18px;margin-top:12px}.perf-title{display:flex;justify-content:space-between;align-items:center;gap:16px;border-bottom:2px solid #142b4b;padding-bottom:14px}.perf-title h2{margin:5px 0;font-size:26px}.perf-title h2 small{font-size:15px;color:#7a8798}.perf-title p{margin:4px 0;color:#64748b}.perf-score{background:#142b4b;color:#fff;border-radius:12px;padding:10px 18px;text-align:center;min-width:105px}.perf-score small{display:block;color:#f4cf42}.perf-score strong{font-size:25px}.perf-legend{display:flex;align-items:center;gap:7px;font-size:12px;margin:12px 0;color:#334155}.perf-legend span{width:9px;height:9px;border-radius:50%;background:#e8bd27}.perf-legend span:nth-of-type(2){background:#526b8b}.perf-legend em{margin-left:auto;color:#64748b;font-style:normal}.perf-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px}.perf-section{background:#fff;border:1px solid #dfe5ed;border-radius:12px;padding:12px;min-width:0}.perf-section header{display:flex;align-items:center;gap:9px;border-bottom:1px solid #e8edf3;padding-bottom:8px;margin-bottom:8px}.perf-section header>span{display:grid;place-items:center;background:#142b4b;color:#f4cf42;border-radius:7px;width:25px;height:25px;font-weight:800}.perf-section h3{margin:0;font-size:15px;color:#142b4b}.perf-metric{display:flex;justify-content:space-between;align-items:center;gap:10px;border-bottom:1px solid #edf1f5;padding:7px 0;font-size:12px}.perf-pair{display:flex;gap:14px;text-align:center}.perf-pair>div{min-width:32px}.perf-pair b{display:block;font-size:17px;color:#142b4b}.perf-pair span{display:block;font-size:9px;color:#64748b;max-width:70px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}.perf-row{display:grid;grid-template-columns:minmax(0,1fr) 38px 38px;align-items:center;gap:8px;padding:6px 0;border-bottom:1px solid #edf1f5;font-size:11px}.perf-row b{text-align:center;font-size:14px}.perf-three{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}.perf-three>div{background:#f5f7fa;border-radius:8px;padding:8px}.perf-three small{display:block;font-size:11px;color:#64748b;margin-bottom:5px}.perf-zone{display:flex;align-items:center;justify-content:space-between;padding:6px;border-bottom:1px solid #edf1f5;font-size:12px}.perf-empty{background:#fff8df;border:1px solid #f1d77d;border-radius:8px;padding:10px;font-size:13px}.perf-foot{font-size:11px;color:#64748b;margin:12px 0 0}.perf-actions{display:flex;justify-content:flex-end;margin-top:12px}@media(max-width:760px){.perf-grid{grid-template-columns:1fr}.perf-title{align-items:flex-start}.perf-title h2{font-size:20px}.perf-legend{flex-wrap:wrap}.perf-legend em{width:100%;margin-left:0}}
@page{size:A4 landscape;margin:10mm}@media print{body *{visibility:hidden!important}.perf-report,.perf-report *{visibility:visible!important}.perf-report{position:absolute;left:0;top:0;width:100%;border:0;background:#fff;padding:0}.perf-actions{display:none!important}.perf-grid{grid-template-columns:repeat(2,minmax(0,1fr))}}
</style>

<style id="cx-style">
.cx-bar{display:flex;flex-wrap:wrap;gap:12px;align-items:flex-end;margin-bottom:12px}.cx-bar label,.cx-grid label{display:flex;flex-direction:column;gap:4px;font:600 12px "Source Sans 3",sans-serif;color:#51607a}.cx-bar select,.cx-grid input,.cx-grid select{font:600 15px "Source Sans 3",sans-serif;padding:9px 10px;border:1px solid #cfd8e6;border-radius:8px;background:#fff;color:#0B2A4A;min-height:40px}.cx-bar .grow,.cx-grid .grow{flex:1 1 260px}.cx-bar .grow select{width:100%}.cx-grid{display:flex;flex-wrap:wrap;gap:12px;margin-bottom:12px}.cx-new{border-left:5px solid #F2C200}
.perf-section header{position:static!important;inset:auto!important;width:auto!important;height:auto!important;overflow:visible!important;background:transparent!important;color:inherit!important;padding:0 0 8px!important;flex-direction:row!important;z-index:auto!important}
@media(max-width:700px){
 body:not(.player-preview){padding-top:62px!important;padding-bottom:0!important}
 body:not(.player-preview) header.app-rail{position:fixed!important;inset:0 auto 0 0!important;width:56px!important;height:100%!important;padding:8px 4px!important;flex-direction:column!important;align-items:center!important;justify-content:flex-start!important;overflow-y:auto!important;overflow-x:hidden!important;border-right:1px solid rgba(255,255,255,.08)!important;border-top:0!important}
 body:not(.player-preview) .app-rail .rail-logo{display:flex!important;margin-bottom:8px}
 body:not(.player-preview) .app-rail .rail-logo img{width:42px!important;height:42px!important}
 body:not(.player-preview) .app-rail .rail-bottom{display:none!important}
 body:not(.player-preview) .app-rail #nav{display:none!important}
 body:not(.player-preview) .app-rail #teamNav{display:flex!important;flex-direction:column!important;width:100%!important;gap:6px!important;margin:8px 0 0!important;padding:10px 0 0!important;border:0!important;border-top:1px solid #35425b!important}
 body:not(.player-preview) .app-rail #teamNav a{flex:0 0 auto!important;width:100%!important;min-width:0!important;height:50px!important;flex-direction:column!important}
 body:not(.player-preview) main{margin:0 0 0 56px!important;padding:12px 10px 28px!important;max-width:none!important}
 body:not(.player-preview) .topbar{left:56px!important;padding:0 8px!important}
 .topbar-title span,.topbar-controls .season-tag{display:none}
 .topbar-controls{gap:5px!important;min-width:0;overflow-x:auto}
 .topbar-controls .bk-btn{padding:6px 7px;font-size:12px;white-space:nowrap}
 .topbar-controls .bk-info{max-width:62px}
 .cod-duo{gap:8px!important}
 .cod-duo .cod-board{grid-template-columns:1fr!important}
 .cod-duo .cod-btn{min-height:38px!important;font-size:12px!important;padding:6px 4px!important}
}

.top-modes{display:flex;gap:6px;align-items:center}
.top-modes .bk-btn{display:inline-flex;align-items:center;gap:6px;white-space:nowrap}
.top-modes .bk-btn.on{background:#244f9d;color:#fff;border-color:#244f9d}
.top-modes .bk-btn:disabled{opacity:.5;cursor:default}
.top-modes .cnt{background:#F2C200;color:#0B2A4A;border-radius:10px;padding:0 6px;font-size:11px;line-height:16px}
.cx-hint{margin:6px 0 0;font-size:12px;color:#64748b}
.cod-duo{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:16px;margin-top:10px;align-items:start}
.cod-duo .cod-board{grid-template-columns:repeat(auto-fill,minmax(120px,1fr))}
.cod-col-title{margin:0 0 8px;padding:8px 10px;border-radius:8px;background:#0B2A4A;color:#fff;font:800 16px 'Barlow Condensed',sans-serif;letter-spacing:.6px;text-transform:uppercase;border-left:6px solid #F2C200;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.cod-col-opp .cod-col-title{border-left-color:#7f97b8;background:#33496b}
.cod-timeline-marker.opp{outline:2px solid #7f97b8;outline-offset:1px}
</style>
</head><body>
<header class="app-rail"><div class="rail-logo"><img class="crest" src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAHgAAAB4CAMAAAAOusbgAAABgFBMVEUAAAD9/f0dID4XGjv21BAWGkDqyRMnKDzVuBglJ0U2NDno6Ot0Zy5NRzWWl6bHx8+tliIdIECnp7OIeCqHh5hWV293d4vV1duXhCfGqxw1N1NlWjG5ucNbUjNHSWTd3eKysrxlZnu7oh6ijSVrbIFBPTcdIEAdIEAaGzsaHT0bHj4cID4cID5CQ13ewBYdIEAKDS8bHj66oSEbHT0bIT0dID4+QFp+cC0cHkAbHj4dID4cHz7UuCIcIkEaGkUcID4cIEAcIEAiIkWLjKG3nh8AAFUTIUQmJixeYHbFqyIcHUEWIzmPkJ8cHkCfoK3g3+Q9QWR/gJOgn60AADkAAH8dH0AAPz8IDkEeH0AgIEA4PGCAf5G/wMgAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAADiZ+lUAAAAgHRSTlMA//39//7//v/+/v////////r///7+/v////7///7+///+///+/7XTEixMT87+/5X+bv+WM67+/06tltH/MRJ0TW4O//8DFgn+/ycV/2b//////wQCjgT+qUf///8AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAKmjFMIAABW+SURBVHjatVsHm9NGt15r1Huvlmy57LKwBZaytAQIhEB68rXb/v/vuO+ZkWTJawgkZJ6HxUWed04/Z+bM0dFnjlsP7ty7//DkRGJMon9nJw/v33t8euvo7xxvH9x7ciZJgbI3Akl69vDV7b8J/PufjplEMEzTTKeyryOMa7tytprG+Ofs+NXpt18Y9etXx0GgMEUzq8jXVQwdo8A//vpNXm01Ij04fvH9F4T96pKBvcysCFNf2zWIFMMwiHw7L/C5b5sc++mdL4P63eOHgGWmvVLVle1woGjtE7VE9JUf2Y6paY7tq2pxbYLr0vHLH/4y7L9fHkOwWo1Z1w6fXlflGwPkRvRtrqurCjwPTu5899dwH3BYW1f9WtPAaY7So2H0L+nPBXgdOL6qRyZB3/4LsKf/AuO0SFUjk2juAEBeHtl17WDUtR3lHRPoe7/StOhCzQEtPTz9s7ivTgJQq6q2Zka6QCWWmrAe1g0yIlI755pzA4/ouRmAQ5EGNfvpmz8D+80xNLmmKcxclVU+Z60RErkso0nadlPiJb2hNWhOpPPn1LUp0XIZC46/+nzcx88CZvryWtMIFsRAtzoyCYt5M4xEACde3ABcIe0isgGt5fLKZEFw73M98tOAKbaqOyzisLqtgVQjcT3PJTJZaRFwKIA3s5nVcNfNNLvg0OBTAaKV4PKzHOktsFnz5Yg5OsEWlcZRMwKbeQaTWDqbxdbM4rxmoVgCa9Jz8KNeEbReM1tdmUpw9hk69v1JAMgLB/yiKYja0l0QqDUHpSmA5zPLAF7M5b3gn4HlWFUCzasKWq6vmbrqsM8wrDtwy5Xqa5xc0k8AGSTT8J1BbA0ZK+kvcBZEPf7npLN4NsvoA7IFWrGjrGUbNv3403BvQ5sjOVL4j6+2TMgRvF0EYLhLZNK7hIFsTj0+8ghX8gQLSNjQS1q0Yss5BH3n03AZy+WKremXtoDttKltSMxEnTez0nSz5AI3OjxiQ6fnBM3X7Ws1WMc+BfkOcNdqra0Er7p5JJLqjGuyBwVqZsNImGEJPGLDL0b/A6aYJOlC26or7RNofoxA5KuOpvPlDrBiWqDGDVhKwnTbtk2wmCUH3pB9h719db+AbmLxpglkFvyBhp1KAXC3JuFGwWgWiZ3PSKLkP5iRQafpZcJJhoyttDRavGknPwG7wW9HU1fSHyD/8ExRctUh3J14+2kgSrf3VF5ocKmGobthJdm3RXJYGJPfMBgHDNIxVZ8pJ6cf9xuRXGscV5niDsZChguNCvo4AQ6ULpf+zEr2fiMpNSGbWzVXguMP+7BXAatkWys47t4Ugtcb4ajJNyIVQeKhiTSvTENwodnH7ZB1rYY9B08/YsBbNWKrg7gk2TnCEaMgaK9XXZqnr/yoNtkufBxAJt22ZUeRPhAxTk8UTV8pZL83+MyBSwrA22jVpQM8yxSvi8iRDsIScgVkHyoLv31QzN8+CZS1iqWpcDaHJuGxh1CRTyIbILNiEqV+PAdAnqcchlZoykjRV4jP3x1mdCVDAbE86TCuRnmIHm2loExSd+lhLN00+R+FbSMKhvlhaHKEKmaWbRa8OpCynymamrOCVIEd4BuohbL7DjM2oQiPMzcW/y9CyH6b9wFlHxY/5bPaYLb04Abw00DxdSmCYjn0qLZnxIpTcJKS0Oqdpcvupv1ra5lQVijr1R4yhIHpOB9ZAWb/1z9vuCzFkR1HJWngQd2f0EzeT/ZNpfV2ThrALB29zVJFW1MUnhgEy3WTCTHXJtnUf+9p1sNAAxhYUtAKMcHYoLi/r+CwZpMRx9P3WUsZC9KlEa6DpZDkfGJ2rmrK2TTzfIlFqabdMVqCEq2V0a91EEIJx24s5uEyy5b4M/50WSJhGjs9hWTXMzvSEKCnceqfxzDhHK5SzhUym4Je9MwmhxuxxBoBWKnR+wyjnXyxYbYMabFOsQgYygpkIsok/ZqQDFO6VrWIazQzTQUSrZhjMoELvrMxVzMkVkayaY0g2STG3WY+kTw5SYEMF8dZrZhIY0iz10zP2SQRegiCwQjusgAa1QgpxDOKQBXEq4zYDFT4ZsIqKRJn5M+a+YjdhsM1lLvpAlKybXINWH9H8rN/j1QakbMjGGE7V+2LN7ma6wWZkSpXymheJD7lOaV8HTCynkfnFKF3KyNk6KbiYwrfV23V9+GpEQPktURS3kXm+4FEEuYEa0X9n8ov/CtTiWBTCM32GBdGlFhLngF0wJu7LuL/WBSeQRxDxpgr2hWwbWVLIqyJ5EjXlPtDlXQCG4ZKC58FwZjw/oXCULNIV3DcE3WOkXCA6rAH9oIgQ8bTjp+Zw24xl4YJUEkiczNNshVIGfKsmHS6yyv9gn+scFVExa+uosrkSnnFptbqErUu5y0BYw0xUb3/kA+dgkbVka9GtsMNhLyIrvkrZSiooFpq5RAjRGZjOuRAqEaDJzOTqZcAEvxVe7cRwC2tI57ImMYGpgnV1Bzw8aozD0bCrByo18Mu4aG6gfvEISeGy6TSEFywjcV0ytncgJStR2A2gOesXFBaEs72l1cLwUn5Lkcmg/EDHXw97bwW830Dq6kHZ8VMChLgzYr9LCYiNeo8hVfeTZDVNl5pzCnF3DCj0z5r+IPvfXJGINPcpeZgoGrmhdJFx6eB4LQ+iki8+Aa7HMHosDkPvdhIhaeA6SZJ77maVhg1FpQasbdsShG/ElOIbhRsuHrZxOtjzukTWDpxer2XZ8HL+YrXlQssmWMOt6OZXGXZNElTGuxur/Uh5fQtY484cAb3l+/NCF2F06eE7gcREPMi0MlJ7kV+Xd4mw5zurOE1g9DadN6J3prvYlTJHs3mjP3Y6ZfZa6s05jX02lek27xYUvTIVG88pdSQsDcAhyC7HMUDSD3zhOz70aCm8nZsUXxhn1NaZMfWNW5QTxVTrREIiv3KwZervji7AWzNwtAKw0UYzqwPAM8SR9b3EhmsRY626lZ5Qps7cMdmLu8LhCKo5n4A2HOzZeq5cZaGmTv/AHCI6Oqw/YSThFwpZ98d3YJ70o3ihogRTdaDTKfAluX96HppGMeQdRh71qIHPh8DWwbK+xtClgEGGr86OmXKekXV0v7i1nI9OC0At27ZA7vuAqApHwDPfhdQLnL+FPp/3nuxjSMX00wZbEQlla+Y9PjoDvIN6JZ8MRUH+beB01T28mzD6gwWpALSmxO8627m/W4QL+F2y8UcU43lltxp1z3kALZzQ7eYidX2mQVVgXxOspy5m3npJo7Ddhm2bhxv4mUWLumx88BAHTmwGqbsj7zhoF3chdw/ug+lJlfuK/sizgcRU0GeLhHul1yxNu4mBcluSJS7Md7GnOaFl2U/j4BnZbRvUJRUgb9b+K5j8N2Mbig1nIy92+kYK5eVATRswyUYHS7DJMQSvGGJ3hg4qffpoVQw15AlnBydddYUsd5Fsy6SOJtDwGEYu62buMtl6LrhPAwTvMU4BJxuO+3icuJ/qs6eTo64pybO01caJZl8ZwvC2MaHgLOQ6/IcsHHohuHchYL9r+sdAn6ticjDtC2FKZPnP3Jh6Eixjp4hk9fewIyRUOeqj3cXPlFdqKZ7CNgiXebAset6LgHH6TJbHAIONZHNVzriu68i0ROGjJDMjgLFviD/UQPMLgpN9bdQRW5N4bhM4kFiMVuAQNJkOA7gWgCOW25UO6++K6iWnT3pK1O1C7/mOY0Alo6YYusCmPhbKMVFDuqnwFaDuOvCUsB8D0WL5S0sy5qHHkKvRfuqVji3+v02Vv4yJCtMl6lkQ56r0nGVLYC14hCweY0kmO1RvEhT+MlRiSrWs58V0WfxZpd+AZgoRmlNibWhv1dGwJzVqx2wg7SQSXvAh8fctT7+QMdq5vj62qTUXhmx+owyPaFcEqsrxYkoOSPfNlKugyNmTZp+9IleuZy8ZlqEP72Mr6FcI3MCyVBtkRMqb2Tnt4/OCtfchG38sUdem505ESkKTTwyp4kDGVfycr2ZToPAK+rC0Fqk7bw9p+wymX8EOEV4CqYhoHcgZ8jm4ToPuExbjpoJgfEyjNMNHQckSWxlRmsg2ZxljTWHi6Z1tVkYT5fRVIdc5lq4zMsPBAm42V2QsDCnO8t+s2KG8NCGqNLjxEhLBI22LJN2ky0S8CCbpcnvO79tfSBIbKFxT47uBR8IixDPqODOCBzUlpDqfOG1XuZaGVVqSRkvYytJy3SB5A9uLct2YfHqUFisoFQIi3ckVuQHEwHZfD3VJi7oMobvgGETU2FOiM4ENG/5rjWZ0M6MXU29kQj0aeaLowcgf5r6dGdpuWwnN/2Da3XW2/0Rto5MIO05PB9HxZXChhmH1GftU+qDkg2u66pL9ih2lTFt/3IhT10TUjtOzqLf2KIjr6FospapMPxfhmQv7wrfMk46avpkjz04+m6S3hpl2m3ET5MukVBMq+DlXWmysPTuxAxmP1PtxQ/EoCCu946oud6lt7xm4wl90CVVWcY34qGA9q8Tz/yIpdZiGBaqc2/8fsOaxaSwqIUVw+jg6a2M5u9TridiP4C0i+sBa7PYct+J0xwUAtJOYJlh0JnAeDBp731gjGj2oNO2OHqcn89KN6NEg3SpL2FQtA0ZPWa+61rnFue1Uowy61lGDnyCRNoyfc+P/gbV2ooKBulD7HrMcxnfYNSNlS82cb/mTjMSLoSOdKwmtDivK/k925HseSVLvdEAq5fj9y0797IRwV3Nxvdl5i1xkcrUNW2/sFtis0m7sIfCnI5YkoQf7mjFrmzjQpsq15xNtT5lY/NrMCM3Yla2S4sf4PBisepFjDoV/mTFP1P6nW1hd7Co52PF3gNe7m25TIBd9r6LO9xCUy9m3JhUbV2wbtvnLdvffAkelcLsfDkPslEAHhi/zCwB/Ivn7TiwW9fCsOWegyJlpuPdvN8Q6Da67it45wylOWtQcLv8eTgaZ8dsr+m3VsIE5s6Bw7TbxcYXzc63J2a3l8Pa/2u6bJ1vN9U1bTd9O2yw5WKDTSwxm83n4jQPUey5tssyvAy1wxIpfQzVskjGXuh5qGXo0x8tb8T198Ih8ZPOWBz8UXGsB76/22D7+hn0etttKZK9I5v9efaIr9OHAHZijn/0QhfrSlBEcGCEyzjBB+4SNfpIwGu+008TGBuLtsa6ShF1U60Ew1nfC/gQn2+i8haDWUsnxCnrgtR6hzzfIJX2aMNp0ymX1ZBGhUtruRlUPKTt8S0n2CDbnnOHJPaNI3iPp+Nt44pMmVsUMdBAVp4KgW91MG1XKHswDS9bpvNeq8PUW2SzbJktd7i2rNZCah5l4ykBc4JzUq3xeRtMud83xuPvUHB2nRZYqEMnbx0y6ghUTFTCxJ1WZygjQnyEetXqt+ivu9QRzLNmWVJy3y8IvkYOcDzqcjulbhM63bvgm3HtwvKa/pCSrG/d1SVZ3GIJ4e8zCyRzYCoTafsFVbLV6VW0O8Jh4gQlYWKnKZdunIY8IZKZ3gVHZpQkm6SzZkeXr7Qm4xXFEivo1EjImFQunFmbJV9a1ohjmN3WZLKc85DDj2MiOv95Oz3vQuJpEjccpfNedLrCrVlSIOfnTuDy1Av4XTo37/dEqFTkX+B55/neNo5gHD/+sbmE95pCnpBiUyomzID3VrghFX+ETBl/rjV7OXS5lxrNGylS5WLL+m3YYQuV0cw6W+ua8uTbA0d8lSmO+EQTRHoXPrDrX6Kujue2NE3f40lxBY7WIDfvFt5wBrNHbDjJdRw4s5tHyP+C++L61TG7JWs+J18iHMEWa35fab+62Xg7c/DN7q9G/R786nbFEYSptkXK0vSMhgrBaV3ePMal8/K1sur9l5FljwwXShp03WLUOiQ/j0yjee1NqkTLe90Ypv2cN1/1R2xGTFV1OqPuCXGMCzHAZL4/2PJSC2avOHJDKSQsMF0kgmhFI2j1yt4aRrNJX8NFu6/TtjGA6ouer16w1DMRgw2zkM7VIWDw0aGD658OndU/DZRcNWu1O6pnpUtNYwyuuPPyTJHqNTUFPKdezK2JsXWqyH8uizbBHvY85Jt8Md+YkPj5Imk0GH38j4NdIM8UqSj4Y/xssOtzoC0XrxlOKbVq3XdmDt2R1ITKhoPMeNZFhR+5TSjU/rJWfGg0+0AL38sABdya+dO2CEbF0ixhg2Uw3oC74q2oxcqPqq3GRo+ns/kjg+9pSQHrmiJWSgSd/XDXzQuyKbtrBOnTkQTpRAmeN+VQiFCRrYjmW9F/Mm7asBaAfRSXotGA4xZahRw2uP/hnpvLAKG/6lpfOrvIZu84zxEQzycQB3tO4Hg8RhV7yoYmEGp8iT7acjM0+xTycAbcZLxVimpwZDudad3suBheBd4sjDPRySbam3TTUVEtnX20XfGbZ6TaDkfOu2St70QM4SI9Lrs+bvVi70xdvKFokrVcLbmi6uaWmpvYgz9o6Dph8GCigW2l9Rur3BNl1lwAbzyX+yOjFM1OpeeNmMCMpBGfU6CCfB3gfkLz3INAUahlz+etc4M+uXSMuvBK0UYmevRc7g/5ByW7EY8YdY5g8TUM5Q8b2IQHoyZFGwbAW1k6pqaZtUzmVNpgDa3F+z/DPoS4s2Rf0bpmwZw23D8NFzSfoFaHydf0y8HrG+8ozaJ4A3/k8ZrT7YFbOlBO4h3ZiClXvMmR91kqwSe2hJ5SI6pamCYJWs3NLj4hJSHZzaHeFvG2J5RMiHeoDq2RvPsGiza1FYrwIPjkpvq3sCqzwG84uy5srd/JoDMWKzaakLoC4dLcTRqnjDozM7cte4/O25EgJuZc6NQC++Azmn4vA0XKUVKaftd9OwiQH7QkGdVgv4n2InxFXq0P3DyGUWRGmrXWPu43DntP6uqulIr3G+tRHwWEygakZWVTPirLstdjIlbpes91Gykifq1Il597X+Q29bHn8huTXet9e/zOKzN2w2lSuz2PmtwYYMO+yf5UC/8PYDd1ceWa1nXQ6+vKFO3zN5vqFGbWop1cvgBsRE0YYPPbP9W8/xhEs0qHXkNu4s6Ausp5FKSefd68zyOVtq26FkKeh9A9AyhkcPL46E8O6FjA+C2JrcTb4/nNAVUv/Pzarvmw7cgvhjsbeu5IZq5eUAsdu/wr10MePKTAD3oLEOJExYFbIbvbIbljaNVKpQ50RXry1dFfGw+OGTI3Z00XYUzDrPKrm3dSwIO8MoHqq6rvUG52/PKL3P2hq1V8Vj2vTSSVDl0HeVNgrOiSiGNqgVmDHVzzlUA5/kL3f45OX5zRFSut5teLVuK6j0abapq4DMSvI+U1aV3w7PKroy83bt1+yrGZ5tjrgrfd8qtW4kVBF1XolpcUHD/+4hfM3t65fyLxC1d0PulAn2lUDj+r5BfbTi7vfP33XGv7+vTl5TE/yZnepWOB9Ozyp7/5Jt8/bn1/58X9J2cnIn09OXv49N7tr259Nuj/A5EO0VhfJWNJAAAAAElFTkSuQmCC" alt="Pau FC"></div><nav id="nav"></nav><div id="teamNav"></div><div class="rail-bottom"><span title="Paramètres">⚙</span></div></header>
<div class="topbar"><div class="topbar-title"><strong>PAU FC</strong><span> · CODIFICATION</span></div><div id="playerTopbarIdentity" class="player-topbar-identity" hidden></div><div class="topbar-controls"><div id="topModes" class="top-modes"></div><span id="bkInfo" class="bk-info"></span><button class="bk-btn" onclick="exportBackup()">Exporter</button><button class="bk-btn" onclick="document.getElementById('bkFile').click()">Importer</button><input id="bkFile" type="file" accept="application/json,.json" hidden onchange="importBackup(this.files[0]);this.value=''"><span class="season-tag">2026 / 2027</span></div></div></div>
<main id="app"></main>
<script>
const TEAMS=["U14","U15","U16","U17","U18"],SUBS=[["dashboard","Accueil équipe"],["ent","Entrainement"],["stat","Statistiques"],["suivi","Suivi Joueurs"],["eff","Effectif"],["rec","Matchs"],["med","Médical"]];
const POS=["Gardien","Défenseur","Milieu","Attaquant"],PHASES=["Organisation offensive","Organisation défensive","Transition offensive","Transition défensive","Coups de pied arrêtés"];
let S={},sub="dashboard",keep=0,openedMatch=null,matchTab="composition",previewMatch=null;
let playerPreview=false,playerPreviewName="",playerPreviewTab='home',playerMedicalView='rpe',playerCalendarDate=new Date(),playerPreviewSelectedEvent='',playerCalendarSelectedDay='',playerPreviewState={fatigue:"3 · Modérée",mood:"Bien",sleep:"Bien",pain:"Aucune",painArea:"",rpe:"5",comment:""};
const STADIUM_IMAGE='';
function toast(msg,kind='warn',ms=6000){let c=document.getElementById('toasts');if(!c){c=document.createElement('div');c.id='toasts';c.setAttribute('role','status');c.setAttribute('aria-live','polite');document.body.appendChild(c)}
 const d=document.createElement('div');d.className='toast '+kind;d.innerHTML='<span></span><button aria-label="Fermer">×</button>';d.firstChild.textContent=msg;d.querySelector('button').onclick=()=>d.remove();c.appendChild(d);if(ms)setTimeout(()=>d.remove(),ms)}
function askConfirm(msg,yes='Supprimer',no='Annuler'){return new Promise(res=>{const d=document.createElement('div');d.className='cfm';d.setAttribute('role','alertdialog');d.setAttribute('aria-modal','true');
 d.innerHTML='<p></p><div><button class="n"></button><button class="y"></button></div>';d.querySelector('p').textContent=msg;const n=d.querySelector('.n'),y=d.querySelector('.y');n.textContent=no;y.textContent=yes;
 const end=v=>{document.removeEventListener('keydown',k,true);d.remove();res(v)};const k=e=>{if(e.key==='Escape'){e.stopPropagation();end(null)}};
 n.onclick=()=>end(false);y.onclick=()=>end(true);document.addEventListener('keydown',k,true);document.body.appendChild(d);n.focus()})}

const CLOUD={url:'',key:''}; /* à renseigner : Project URL et clé "anon" de Supabase (voir le guide) */
const cOn=()=>!!(CLOUD.url&&CLOUD.key),ALL_TEAMS=[...TEAMS];
let sb=null,cUser=null,cVer={},cLast={},cTimer=null,cAllowed=[],cIsAdmin=false;
function closeAcct(){const p=document.getElementById("acctPop"),b=document.getElementById("acctBtn");if(p)p.hidden=true;if(b)b.setAttribute("aria-expanded","false")}
function toggleAcct(e){if(e)e.stopPropagation();const p=document.getElementById("acctPop"),b=document.getElementById("acctBtn");if(!p)return;p.hidden=!p.hidden;b.setAttribute("aria-expanded",String(!p.hidden))}
document.addEventListener("click",e=>{if(!e.target.closest||!e.target.closest("#acctMenu"))closeAcct()});
document.addEventListener("keydown",e=>{if(e.key==="Escape")closeAcct()});
function cStatus(s){const el=document.getElementById('bkInfo');if(!el)return;el.textContent=s==='ok'?'Synchronisé':'Non synchronisé';el.className='bk-info'+(s==='ok'?'':' late')}
function cloudQueue(){if(!cUser||PLAYER_DATA)return;clearTimeout(cTimer);cTimer=setTimeout(cloudPush,800)}
async function cloudPush(){cTimer=null;for(const t of cAllowed){const j=JSON.stringify(S[t]);if(j===cLast[t])continue;
 try{if(cVer[t]==null){const{error}=await sb.from('team_data').insert({team:t,data:S[t],version:1,updated_by:cUser.id});if(error)throw error;cVer[t]=1}
 else{const{data,error}=await sb.from('team_data').update({data:S[t],version:cVer[t]+1,updated_by:cUser.id}).eq('team',t).eq('version',cVer[t]).select('version');if(error)throw error;
  if(!data.length){cStatus('err');toast(t+' a été modifié ailleurs. Rechargez la page pour récupérer la dernière version.','err',0);continue}cVer[t]=data[0].version}
 cLast[t]=j;cStatus('ok')}catch(e){cStatus('err');toast('Synchronisation impossible pour '+t+'. Vos modifications restent à l’écran, elles seront renvoyées à la prochaine modification.','err',0)}}}
async function cloudEmail(id){id=id.trim();if(id.includes('@'))return id;const{data,error}=await sb.rpc('email_for_username',{u:id});if(error)throw error;return data||null}
function cloudGate(msg){let o=document.getElementById('gate');if(!o){o=document.createElement('div');o.id='gate';
 const lg=document.querySelector('.crest');o.innerHTML='<form class="box">'+(lg&&lg.src?'<div class="gate-logo"><img alt="Logo Pau FC" src="'+lg.src+'"></div>':'')+'<h2>PAU FC · PERFORMANCE</h2><p>Connexion coach</p><label for="gm">Identifiant ou adresse e-mail</label><input id="gm" type="text" autocomplete="username" autocapitalize="none" autocorrect="off" spellcheck="false" required><label for="gp">Mot de passe</label><input id="gp" type="password" autocomplete="current-password" required><p class="er" role="alert"></p><button class="b go" type="submit">Se connecter</button><button type="button" id="gf" class="bk-btn" style="margin-top:10px;width:100%">Mot de passe oublié ?</button></form>';
 o.querySelector('form').onsubmit=async e=>{e.preventDefault();const er=o.querySelector('.er');er.textContent='';if(!sb){er.textContent='Service indisponible, réessayez dans un instant.';return}
  let em;try{em=await cloudEmail(o.querySelector('#gm').value)}catch(x){console.error(x);er.textContent='Connexion par identifiant impossible : '+x.message;return}
  if(!em){er.textContent='Identifiant ou mot de passe incorrect.';return}
  const{data,error}=await sb.auth.signInWithPassword({email:em,password:o.querySelector('#gp').value});
  if(error){console.error('Connexion',error);er.textContent=/invalid login/i.test(error.message)?'Adresse e-mail ou mot de passe incorrect.':/not confirmed/i.test(error.message)?'Adresse e-mail non confirmée : cliquez sur le lien reçu par e-mail.':'Connexion impossible : '+error.message;return}cUser=data.user;o.querySelector('#gp').value='';await cloudLoad()};
 o.querySelector('#gf').onclick=async()=>{const er=o.querySelector('.er'),m=o.querySelector('#gm').value.trim();if(!m){er.textContent='Saisissez d’abord votre identifiant ou votre adresse e-mail.';return}if(!sb){er.textContent='Service indisponible, réessayez dans un instant.';return}
  let em2;try{em2=await cloudEmail(m)}catch(x){er.textContent='Envoi impossible : '+x.message;return}
  if(!em2){er.textContent='Si ce compte existe, un e-mail de réinitialisation vient d’être envoyé.';return}
  const{error}=await sb.auth.resetPasswordForEmail(em2,{redirectTo:location.href.split('#')[0].split('?')[0]});er.textContent=error?'Envoi impossible : '+error.message:'Si ce compte existe, un e-mail de réinitialisation vient d’être envoyé.'};document.body.appendChild(o)}
 o.style.display='grid';if(msg)o.querySelector('.er').textContent=msg}
async function cloudLoad(){try{const pd=await sb.rpc('player_dashboard');if(!pd.error&&pd.data){await playerStart(pd.data);return}if(pd.error)console.warn('player_dashboard',pd.error)}catch(e){console.warn('player_dashboard',e)}
 const[a,b,c]=await Promise.all([sb.from('team_data').select('team,data,version'),sb.from('coach_teams').select('team'),sb.from('profiles').select('role,full_name').eq('id',cUser.id).maybeSingle()]);
 if(a.error||b.error||c.error){const ce=a.error||b.error||c.error;console.error('Chargement',ce);cloudGate('Chargement impossible : '+ce.message);return}
 cAllowed=(c.data&&c.data.role==='admin')?[...ALL_TEAMS]:b.data.map(r=>r.team).filter(t=>ALL_TEAMS.includes(t));
 TEAMS.splice(0,TEAMS.length,...ALL_TEAMS.filter(t=>cAllowed.includes(t)));
 cIsAdmin=!!(c.data&&c.data.role==='admin');
 {const hideSel=!cIsAdmin&&TEAMS.length<=1,pk0=document.getElementById('teamPicker'),lb0=document.querySelector('label[for=teamPicker]'),pv0=document.getElementById('playerPreviewBtn');if(pk0)pk0.style.display=hideSel?'none':'';if(lb0)lb0.style.display=hideSel?'none':'';if(pv0)pv0.style.display=cIsAdmin?'':'none';const am=document.getElementById('acctMenu'),ls=document.getElementById('logoutSolo');if(am)am.style.display=cIsAdmin?'':'none';if(ls)ls.style.display=cIsAdmin?'none':''}
 const pk=document.getElementById('teamPicker');if(pk)pk.innerHTML=(cIsAdmin?'<option value="">Accueil</option>':'')+TEAMS.map(t=>'<option>'+t+'</option>').join('');
 const rows={};a.data.forEach(r=>rows[r.team]=r);
 for(const t of ALL_TEAMS){const r=rows[t];
  if(r&&cAllowed.includes(t)){S[t]=Object.assign(blank(),r.data);cVer[t]=r.version;cLast[t]=JSON.stringify(S[t])}
  else if(cAllowed.includes(t)){const loc=S[t]&&(S[t].players.length||S[t].matches.length||S[t].events.length);
   if(loc&&await askConfirm('Importer les données enregistrées sur cet appareil pour '+t+' vers votre compte en ligne ?','Importer','Ignorer')){cLast[t]=''}else{S[t]=blank();cLast[t]=JSON.stringify(S[t])}}
  else S[t]=blank()}
 const tag=document.querySelector('.coach-tag');if(tag){const pn=((c.data&&c.data.full_name)||'').trim().split(/\s+/).filter(Boolean),fn=pn.length>1?pn.slice(1).join(' '):(pn[0]||'');tag.textContent=(fn||cUser.email.split('@')[0])+' ';const x=document.createElement('button');x.className='bk-btn';x.textContent='Déconnexion';x.onclick=()=>sb.auth.signOut();tag.append(x)}
 document.getElementById('gate').style.display='none';cStatus('ok');render();
 if(!TEAMS.length)toast('Aucune équipe ne vous est attribuée. Contactez l’administrateur du club.','err',0);cloudQueue()}
let PLAYER_DATA=null,PLAYER_RESP={};
function playerTeam(){return (PLAYER_DATA&&PLAYER_DATA.player&&PLAYER_DATA.player.team)||'U18'}
async function playerStart(d){
 if(d.player&&d.player.must_change_password){cloudNewPwd();return}
 PLAYER_DATA=d;cAllowed=[];const t=d.player.team,nm=d.player.name;
 PLAYER_RESP={};(d.responses||[]).forEach(r=>{const id=nm+'_'+r.key;PLAYER_RESP[id]=PLAYER_RESP[id]||{};PLAYER_RESP[id][r.kind]=r.payload});
 const att=(d.attendance||[]).map(a=>({date:a.date,title:a.title,start:a.start,category:a.category,status:{[nm]:a.status||''}}));
 const ms=(d.matches||[]).map(m=>({...m,bilan:{players:{[nm]:{minutes:m.minutes||0}}}}));
 S[t]=Object.assign(blank(),{players:[{name:nm,ageGroup:t,mj:d.player.mj}],events:d.events||[],matches:ms,attendanceSessions:att});
 playerPreview=true;playerPreviewName=nm;playerPreviewTab='home';
 const gt=document.getElementById('gate');if(gt)gt.style.display='none';
 const pb=document.getElementById('playerPreviewBtn');if(pb)pb.style.display='none';const am1=document.getElementById('acctMenu');if(am1)am1.style.display='none';
 document.body.classList.add('player-preview');render()}
async function playerSaveReal(key,kind,payload){
 const stamp=kind==='availability'?'updatedAt':'submittedAt',full={...payload,[stamp]:new Date().toISOString()};
 const{error}=await sb.rpc('player_save_response',{p_key:key,p_kind:kind,p_payload:full});
 if(error){console.error('player_save_response',error);toast('Enregistrement impossible : '+error.message,'err',8000);return false}
 const id=playerPreviewName+'_'+key;PLAYER_RESP[id]=PLAYER_RESP[id]||{};PLAYER_RESP[id][kind]=full;return true}
function playerProfileStrip(){return ''}
function cloudNewPwd(){cloudGate('');const o=document.getElementById('gate');
 o.innerHTML='<form class="box"><h2>NOUVEAU MOT DE PASSE</h2><p>Choisissez votre nouveau mot de passe (8 caractères minimum).</p><label for="np">Nouveau mot de passe</label><input id="np" type="password" autocomplete="new-password" minlength="8" required><p class="er" role="alert"></p><button class="b go" type="submit">Enregistrer</button></form>';o.style.display='grid';
 o.querySelector('form').onsubmit=async e=>{e.preventDefault();const er=o.querySelector('.er');er.textContent='';
  const{error}=await sb.auth.updateUser({password:o.querySelector('#np').value});if(error){er.textContent='Échec : '+error.message;return}
  try{await sb.rpc('player_password_changed')}catch(e){}
  history.replaceState(null,'',location.pathname+location.search);location.reload()}}
function cloudInit(){if(!cOn())return;const hp=new URLSearchParams(location.hash.slice(1)),rec=hp.get('type')==='recovery',hErr=hp.get('error_code');cloudGate('');const s=document.createElement('script');s.src='https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2.45.4/dist/umd/supabase.min.js';
 s.onload=async()=>{sb=supabase.createClient(CLOUD.url,CLOUD.key,{auth:{persistSession:true,autoRefreshToken:true}});
  sb.auth.onAuthStateChange(ev=>{if(ev==='SIGNED_OUT'){cUser=null;location.reload()}if(ev==='PASSWORD_RECOVERY')cloudNewPwd()});
  const{data}=await sb.auth.getSession();
  if(hErr){history.replaceState(null,'',location.pathname+location.search);cloudGate('Ce lien a expiré ou a déjà été utilisé. Cliquez sur « Mot de passe oublié ? » pour en recevoir un nouveau.');return}
  if(rec){if(data.session)cloudNewPwd();else cloudGate('Lien de réinitialisation invalide. Demandez-en un nouveau.');return}
  if(data.session){cUser=data.session.user;await cloudLoad()}};
 s.onerror=()=>cloudGate('Connexion au service impossible. Vérifiez votre réseau.');document.head.appendChild(s)}
let saveFail=false;
const save=()=>{if(cOn())return cloudQueue();try{localStorage.setItem("pau_codif_v1",JSON.stringify(S));saveFail=false}catch(e){if(!saveFail)toast('Enregistrement impossible : le stockage du navigateur est plein ou bloqué. Exportez une sauvegarde maintenant.','err',0);saveFail=true}};
const BK='eqj_lastbackup';
function bkInfo(){const el=document.getElementById('bkInfo');if(!el||cOn())return;let t=null;try{t=localStorage.getItem(BK)}catch(e){}
 if(!t){el.textContent='Jamais sauvegardé';el.className='bk-info late';return}const j=Math.floor((Date.now()-new Date(t))/864e5);
 el.textContent='Sauvegarde : '+(j<1?'aujourd’hui':'il y a '+j+' j');el.className='bk-info'+(j>14?' late':'')}
const b64=b=>new Promise((r,j)=>{const f=new FileReader();f.onload=()=>r(f.result);f.onerror=j;f.readAsDataURL(b)});
async function exportBackup(){try{const pdfs={};try{const db=await idbOpen();const st=db.transaction('pdfs').objectStore('pdfs');
 const keys=await new Promise((r,j)=>{const q=st.getAllKeys();q.onsuccess=()=>r(q.result);q.onerror=()=>j(q.error)});
 for(const k of keys){const b=await new Promise((r,j)=>{const q=db.transaction('pdfs').objectStore('pdfs').get(k);q.onsuccess=()=>r(q.result);q.onerror=()=>j(q.error)});if(b)pdfs[k]=await b64(b)}}catch(e){}
 const data=JSON.stringify({app:'PauFC',version:1,date:new Date().toISOString(),data:S,pdfs});
 const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([data],{type:'application/json'}));a.download='pau-fc-sauvegarde-'+new Date().toISOString().slice(0,10)+'.json';document.body.appendChild(a);a.click();a.remove();setTimeout(()=>URL.revokeObjectURL(a.href),4000);
 try{localStorage.setItem(BK,new Date().toISOString())}catch(e){}bkInfo();toast('Sauvegarde téléchargée ('+Object.keys(pdfs).length+' PDF inclus). Conservez-la hors de cet appareil.','ok')}catch(e){toast('La sauvegarde a échoué.','err')}}
async function importBackup(f){if(!f)return;try{const o=JSON.parse(await f.text());if(o.app!=='PauFC'||!o.data||typeof o.data!=='object')throw 0;
 if(!await askConfirm('Remplacer toutes les données actuelles par cette sauvegarde ?','Remplacer'))return;
 S=o.data;TEAMS.forEach(t=>{S[t]=Object.assign(blank(),S[t]||{})});save();
 try{const db=await idbOpen();for(const [k,v] of Object.entries(o.pdfs||{})){const b=await (await fetch(v)).blob();await new Promise((r,j)=>{const tx=db.transaction('pdfs','readwrite');tx.objectStore('pdfs').put(b,k);tx.oncomplete=r;tx.onerror=()=>j(tx.error)})}}catch(e){toast('Données restaurées, mais certains PDF n’ont pas pu l’être.','err')}
 render();toast('Sauvegarde restaurée.','ok')}catch(e){toast('Ce fichier n’est pas une sauvegarde Pau FC valide.','err')}}
function a11y(){document.querySelectorAll('#app [onclick]').forEach(el=>{if(/^(BUTTON|A|INPUT|SELECT|TEXTAREA|SUMMARY|LABEL)$/.test(el.tagName)||el.hasAttribute('tabindex'))return;el.setAttribute('role','button');el.tabIndex=0})}
document.addEventListener('keydown',e=>{const t=e.target;if((e.key==='Enter'||e.key===' ')&&t.matches&&t.matches('[role=button][onclick]')&&!/^(BUTTON|A)$/.test(t.tagName)){e.preventDefault();t.click()}});
document.addEventListener('keydown',e=>{if(openedMatch===null||matchTab!=='codifier'||playerPreview)return;const team=route(),m=S[team]?.matches?.[openedMatch];if(!m)return;const C=codState(m),tag=(e.target&&e.target.tagName||'').toLowerCase();if((C.mode||'code')==='edition'&&(e.key==='Backspace'||e.key==='Delete')&&!['input','textarea','select'].includes(tag)&&!e.target?.isContentEditable){e.preventDefault();if((C.sorterSelection||[]).length)codDeleteSelected(team,openedMatch);return;}if((C.mode||'code')==='code')codHotkey(e,team,openedMatch)});
new MutationObserver(()=>requestAnimationFrame(a11y)).observe(document.getElementById('app'),{childList:true,subtree:true});bkInfo();cloudInit();
const blank=()=>({players:[],matches:[],table:[],injuries:[],codes:[],attendanceSessions:[],events:[]});
try{S=JSON.parse(localStorage.getItem("pau_codif_v1")||"{}")}catch(e){S={}}
TEAMS.forEach(t=>{S[t]=Object.assign(blank(),S[t]||{})});
if(!Array.isArray(S.U18.attendanceSessions))S.U18.attendanceSessions=[];save();

const FFU='https://epreuves.fff.fr';
const SEED={
 U14:{fff:FFU+'/competition/engagement/454841-challenge-na-u14/phase/1/18',m:[['2026-12-05','12:00','ST MEDARD EN JALLES',0,2,5,'Challenge NA U14 · J3','/competition/match/79792748-f-c-de-st-medard-en-jalles-pau-f-c']]},
 U15:{fff:FFU+'/competition/engagement/450870-u15-regional-1/phase/1/2',m:[['2026-12-05','13:00','CHAMBERY RC',1,3,1,'U15 Régional 1 · J10','/competition/match/56241121-pau-f-c-r-c-chambery'],['2026-12-06','10:00','ST LAURENT BILLERE A',0,14,0,'U15 Niveau 2 (Pau FC 2) · J9','/competition/match/79103447-a-st-laurent-billere-pau-f-c']]},
 U16:{fff:FFU+'/competition/engagement/450868-u16-regional-1/phase/1/2',m:[['2026-12-05','13:00','BASSIN ARCACHON FC',1,5,1,'U16 Régional 1 · J10','/competition/match/56219213-pau-f-c-f-c-bassin-d-arcachon'],['2026-12-12','10:30','SCS FC',1,4,1,'Challenge NA U16 · 1/16es de finale','/competition/match/82025626-pau-f-c-seignosse-capbreton-soustons-f-c']]},
 U18:{fff:FFU+'/competition/engagement/450644-u18-regional-1/phase/1/2',m:[['2026-12-05','15:30','MERIGNACAIS SA 21',1,2,1,'U18 Régional 1 · J9','/competition/match/56211547-pau-f-c-sp-a-merignacais']]}
};
TEAMS.forEach(t=>{const z=SEED[t];if(z&&!S[t].seeded){z.m.forEach(r=>S[t].matches.push({date:r[0],time:r[1],opp:r[2],home:!!r[3],sf:r[4],sa:r[5],comp:r[6],url:FFU+r[7]}));if(!S[t].fff)S[t].fff=z.fff;S[t].seeded=1;save()}});
 // Classement U16 Régional 1 poule B (source FFF, après la J10 du 05/12/2026) : [club, G, N, P, BP, BC, Pau FC]
 const U16_TABLE=[['PAU FC',8,2,0,37,7,1],['GIRONDINS BORDEAUX 21',8,2,0,29,9],['VILLENAVE JEUNESSE',6,3,1,19,10],['CENON US',6,2,2,22,11],['BORDEAUX COQS ROUGES',5,1,4,25,24],['BAYONNE AVIRON',4,0,6,25,28],['LIBOURNE FOOT 2024',3,1,6,11,25],['BASSIN ARCACHON FC',3,1,5,15,18],['STADE BORDELAIS',3,1,6,14,24],['SCS FC',3,1,6,20,26],['JEUNES DE LANGON',2,2,5,9,19],['STADE MONTOIS',0,0,10,5,30]];
 if(S.U16.tableFFF!=='2026-12-17'){S.U16.table=U16_TABLE.map((r,i)=>({club:r[0],me:!!r[6],g:r[1],n:r[2],p:r[3],bp:r[4],bc:r[5],pos:i+1}));S.U16.tableFFF='2026-12-17';save()}
// Matchs U18 Régional 1 (poule B) + Coupe Gambardella : [date, heure, adversaire, domicile(1/0), buts Pau, buts adverse, compétition]
const U18_MATCHES=[
['2026-09-05','','BAYONNE CROISES',1,8,1,'U18 Régional 1 · J1'],
['2026-09-12','','CAUDERAN AGJA',0,5,1,'U18 Régional 1 · J2'],
['2026-09-26','','FCE MERIGNAC ARLAC',1,3,2,'U18 Régional 1 · J3'],
['2026-10-03','','MARSAN US',0,12,0,'Coupe Gambardella Crédit Agricole'],
['2026-10-10','','STADE BORDELAIS',0,5,0,'U18 Régional 1 · J4'],
['2026-10-17','','BAYONNE AVIRON',1,0,3,'Coupe Gambardella Crédit Agricole'],
['2026-11-07','15:00','MAULEONAIS SA',1,10,0,'U18 Régional 1 · J5'],
['2026-11-14','','BAYONNE AVIRON',0,3,2,'U18 Régional 1 · J6'],
['2026-11-21','','LEOGNAN USC',1,4,0,'U18 Régional 1 · J7'],
['2026-11-28','','MARMANDE 47 FC',0,3,0,'U18 Régional 1 · J8 (forfait adverse)'],
['2027-01-09','15:00','VILLENAVE JEUNESSE 21',1,'','','U18 Régional 1 · J10'],
['2027-01-16','15:00','AMBARESIENNE ES',0,'','','U18 Régional 1 · J11'],
['2027-01-23','15:00','CAUDERAN AGJA',1,'','','U18 Régional 1 · J12'],
['2027-01-30','15:00','FCE MERIGNAC ARLAC',0,'','','U18 Régional 1 · J13'],
['2027-02-06','15:00','STADE BORDELAIS',1,'','','U18 Régional 1 · J14'],
['2027-03-06','15:30','MAULEONAIS SA',0,'','','U18 Régional 1 · J15'],
['2027-03-13','15:00','BAYONNE AVIRON',1,'','','U18 Régional 1 · J16'],
['2027-03-20','15:00','LEOGNAN USC',0,'','','U18 Régional 1 · J17'],
['2027-04-03','',  'MARMANDE 47 FC',1,3,0,'U18 Régional 1 · J18 (forfait adverse)'],
['2027-05-01','15:00','VILLENAVE JEUNESSE 21',0,'','','U18 Régional 1 · J19'],
['2027-05-08','15:00','MERIGNACAIS SA 21',0,'','','U18 Régional 1 · J20'],
['2027-05-22','15:00','AMBARESIENNE ES',1,'','','U18 Régional 1 · J21'],
['2027-05-29','15:00','BAYONNE CROISES',0,'','','U18 Régional 1 · J22']
];
// Matchs U16 Régional 1 (poule B) 2026-2027 : [date, heure, adversaire, domicile(1/0), buts Pau, buts adverse, compétition]
// À compléter avec le calendrier FFF complet (J1 à J22) : seuls les matchs vérifiés sont ajoutés ici.
const U16_MATCHES=[
['2026-10-03','','BAYONNE AVIRON',1,4,1,'U16 Régional 1 · Poule B · J5','B',5],
['2026-11-07','13:00','JEUNES DE LANGON',1,6,0,'U16 Régional 1 · Poule B · J7','B',7]
];
if(!S.U16.seed2){U16_MATCHES.forEach(r=>{if(S.U16.matches.some(m=>m.date===r[0]&&m.opp===r[2]))return;S.U16.matches.push({date:r[0],time:r[1],opp:r[2],home:!!r[3],sf:r[4],sa:r[5],comp:r[6],championship:'U16 Régional 1',poule:r[7],journee:r[8],url:''})});S.U16.seed2=1;save()}
if(!S.U18.seed2){U18_MATCHES.forEach(r=>{if(S.U18.matches.some(m=>m.date===r[0]))return;S.U18.matches.push({date:r[0],time:r[1],opp:r[2],home:!!r[3],sf:r[4],sa:r[5],comp:r[6],championship:'U16 Régional 1',poule:r[7],journee:r[8],url:''})});S.U18.seed2=1;save()}
TEAMS.forEach(t=>{if(S[t].sessEvMig)return;S[t].events=S[t].events||[];(S[t].attendanceSessions||[]).forEach(x=>{if(x.ek)return;const sid='series_mig_'+x.id;S[t].events.push({id:'evt_mig_'+x.id,seriesId:sid,title:'Séance '+(x.category||t),date:x.date,type:'training',place:'',start:'',end:'',rpe:null,notes:'',repeat:'none',repeatMode:'none',weekdays:[],weeks:4,until:'',convoked:[],session:true,category:x.category||t,occurrence:0});x.ek=sid+'|'+x.date});S[t].sessEvMig=1;syncTrainingSessions(t);save()});
const E=s=>String(s==null?"":s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
const today=new Date().toISOString().slice(0,10);
const fd=d=>d?new Date(d+"T12:00").toLocaleDateString("fr-FR",{weekday:"short",day:"numeric",month:"short"}):"";
const played=m=>m.sf!==""&&m.sf!=null&&m.sa!==""&&m.sa!=null;
const $=id=>document.getElementById(id).value;

/* ===== Site Codification : deux onglets, Code et Rapport ===== */
let view='code',curTeam='U18',curMatch=null,showNew=false;
const hasCode=m=>!!(m&&m.codifier&&m.codifier.events&&m.codifier.events.length);
function uiSave(){try{const m=(S[curTeam].matches||[])[curMatch];localStorage.setItem('pau_codif_ui',JSON.stringify({view,curTeam,key:m?m.date+'|'+m.opp:''}))}catch(e){}}
function uiLoad(){try{const z=JSON.parse(localStorage.getItem('pau_codif_ui')||'{}');if(z.view==='code'||z.view==='rapport')view=z.view;if(TEAMS.includes(z.curTeam))curTeam=z.curTeam;if(z.key){const k=S[curTeam].matches.findIndex(m=>m.date+'|'+m.opp===z.key);if(k>=0)curMatch=k}}catch(e){}}
function defaultMatch(t){const ms=S[t].matches;if(!ms.length)return null;
 let best=-1;ms.forEach((m,i)=>{if(hasCode(m)&&(best<0||m.date>=ms[best].date))best=i});if(best>=0)return best;
 const today=new Date().toISOString().slice(0,10),pairs=ms.map((m,i)=>[m,i]),up=pairs.filter(([m])=>m.date>=today).sort((x,y)=>x[0].date.localeCompare(y[0].date));
 if(up.length)return up[0][1];return pairs.sort((x,y)=>y[0].date.localeCompare(x[0].date))[0][1]}
function route(){return curTeam}
function chooseTeam(v){if(!TEAMS.includes(v))return;curTeam=v;curMatch=defaultMatch(v);showNew=false;uiSave();render()}
function chooseMatch(v){curMatch=v===''?null:+v;uiSave();render()}
function codTrieur(t,i){const C=codState(S[t].matches[i]);if((C.mode||'code')==='edition'&&(C.sorterSelection||[]).length)codSorterQueue(t,i);else codSorterToggle(t,i)}
function setView(v){view=v;uiSave();render();window.scrollTo(0,0)}
function toggleNew(){showNew=!showNew;render()}
function createMatch(){const opp=$('nmOpp').trim();if(!opp){toast('Indique le nom de l’adversaire.');return}
 const t=curTeam;S[t].matches.push({date:$('nmDate')||new Date().toISOString().slice(0,10),time:$('nmTime'),opp:opp.toUpperCase(),home:$('nmHome')==='1',sf:'',sa:'',comp:$('nmComp').trim(),url:'',manual:true,lineup:newLineup([])});
 curMatch=S[t].matches.length-1;showNew=false;save();uiSave();render();toast('Match créé. Tu peux commencer à coder.','ok')}
function render(){
 document.body.classList.remove('player-preview');
 const t=curTeam,ms=S[t].matches;
 if(curMatch==null||!ms[curMatch])curMatch=defaultMatch(t);
 openedMatch=curMatch;matchTab=view==='code'?'codifier':'statistiques';
 document.getElementById('nav').innerHTML='';
 const item=(k,l,ico)=>`<a href="#${k}" data-tip="${l}" aria-label="${l}" ${view===k?'aria-current="page"':''} class="${view===k?'on':''}" onclick="setView('${k}');return false"><span class="nav-icon" aria-hidden="true">${ico}</span><span class="nav-lbl">${l}</span></a>`;
 document.getElementById('teamNav').innerHTML=item('code','Code','▶')+item('rapport','Rapport','▤');
 const tm=document.getElementById('topModes');
 if(tm){if(view==='code'&&curMatch!=null&&ms[curMatch]){const C=codState(ms[curMatch]),mode=C.mode||'code',sel=(C.sorterSelection||[]).length;
  tm.innerHTML=`<button class="bk-btn ${mode==='code'?'on':''}" title="Mode CODE : le chronomètre tourne et chaque action est enregistrée" onclick="codSetMode('${t}',${curMatch},'code')">▶ CODE</button><button class="bk-btn ${mode==='edition'?'on':''}" title="Mode ÉDITION : chronomètre en pause, pour corriger les séquences" onclick="codSetMode('${t}',${curMatch},'edition')">✎ ÉDITION</button><button class="bk-btn" title="Trieur : ouvrir le tri des actions (en mode ÉDITION, y envoyer les marqueurs sélectionnés)" aria-label="Trieur" onclick="codTrieur('${t}',${curMatch})"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true"><path d="M3 6h18M3 12h18M3 18h18" opacity=".35"/><circle cx="7" cy="6" r="2.2" fill="currentColor" stroke="none"/><rect x="11" y="9.8" width="8" height="4.4" rx="1.6" fill="currentColor" stroke="none"/><circle cx="15" cy="18" r="2.2" fill="currentColor" stroke="none"/></svg><span>Trieur</span>${sel?`<b class="cnt">${sel}</b>`:''}</button>`}else tm.innerHTML=''}
 const order=ms.map((m,i)=>[m,i]).sort((a,b)=>(a[0].date||'').localeCompare(b[0].date||''));
 const opts=order.map(([m,i])=>`<option value="${i}" ${i===curMatch?'selected':''}>${fd(m.date)}${m.time?' '+E(m.time):''} · ${E(m.opp)}${hasCode(m)?' ●':''}</option>`).join('');
 const bar=`<div class="card cx-bar"><label>Équipe<select id="teamPicker" onchange="chooseTeam(this.value)">${TEAMS.map(x=>`<option ${x===t?'selected':''}>${x}</option>`).join('')}</select></label><label class="grow">Match<select id="matchPicker" onchange="chooseMatch(this.value)">${opts||'<option value="">Aucun match</option>'}</select></label><button class="b" onclick="toggleNew()">${showNew?'Annuler':'+ Nouveau match'}</button></div>`;
 const form=showNew?`<div class="card cx-new"><h3 style="margin-top:0">Nouveau match · ${E(t)}</h3><div class="cx-grid"><label>Adversaire<input id="nmOpp" placeholder="Ex. BAYONNE CROISES"></label><label>Date<input id="nmDate" type="date" value="${new Date().toISOString().slice(0,10)}"></label><label>Heure<input id="nmTime" type="time"></label><label>Lieu<select id="nmHome"><option value="1">Domicile</option><option value="0">Extérieur</option></select></label><label class="grow">Compétition<input id="nmComp" placeholder="Ex. U18 Régional 1 · J12"></label></div><button class="b" onclick="createMatch()">Créer le match</button></div>`:'';
 let body;
 if(curMatch==null){body='<div class="card"><p class="empty">Aucun match pour cette équipe. Clique sur « + Nouveau match » pour commencer.</p></div>'}
 else{const m=ms[curMatch];
  const head=view==='code'?`<div class="card"><div class="cod-head"><div><p class="mu" style="margin:0">${E(m.comp||'Match')}</p><h2 style="margin:4px 0">${E(t)} · ${E(m.opp)}</h2><div class="mu">${fd(m.date)}${m.time?' · '+E(m.time):''} · ${m.home?'Domicile':'Extérieur'}</div><p class="cx-hint">${(codState(m).mode||'code')==='code'?'Mode CODE : le chronomètre tourne, les actions ne sont pas modifiables depuis la frise.':'Mode ÉDITION : chronomètre en pause. Sélectionne des marqueurs, supprime-les avec Retour arrière ou envoie-les au Trieur.'}</p></div><div class="add" style="margin:0"><span class="mu">Score</span><input class="n" type="number" min="0" aria-label="Buts ${E(t)}" value="${m.sf}" onchange="setS('${t}',${curMatch},'sf',this.value)"> - <input class="n" type="number" min="0" aria-label="Buts adverses" value="${m.sa}" onchange="setS('${t}',${curMatch},'sa',this.value)"></div></div></div>`:'';
  body=head+(view==='code'?matchCodifier(t,m,curMatch):matchPerformanceReport(t,m,curMatch))}
 document.getElementById('app').innerHTML=bar+form+body;
}
uiLoad();
function togglePlayerPreview(){
 playerPreview=!playerPreview;
 if(playerPreview){const roster=S.U18?.players||[];playerPreviewName=roster[0]?.name||'Joueur U18';}
 document.body.classList.toggle('player-preview',playerPreview);
 const b=document.getElementById('playerPreviewBtn');if(b)b.textContent=playerPreview?'Retour espace éducateur':'Aperçu espace joueur';
 render();
}
function playerPreviewSet(k,v){playerPreviewState[k]=v;}
function playerPreviewChoice(k,v){playerPreviewSet(k,v);renderPlayerPreview();}
function playerDemoData(){if(PLAYER_DATA)return PLAYER_RESP;try{return JSON.parse(localStorage.getItem('pau_fc_player_preview_demo')||'{}')}catch(e){return {}}}
function playerEventKey(e){return e.id||('match_'+(e.date||'')+'_'+(e.opp||e.title||'').replace(/[^a-z0-9]/gi,'_'))}
function playerEventByKey(key){return playerPreviewEvents().find(e=>playerEventKey(e)===key)}
function playerPreviewEvents(){const ev=(S[playerTeam()]?.events||[]).filter(e=>e.date).map(e=>({...e,kind:e.type==='training'?'Entraînement':e.type==='match'?'Match':e.type||'Événement',title:e.title||e.name||'Séance',time:e.start||e.time||''}));const ms=(S[playerTeam()]?.matches||[]).filter(m=>m.date).map(m=>({...m,id:m.id||('match_'+m.date+'_'+(m.opp||'')),kind:'Match',title:(m.home?'Pau FC – ':'Déplacement à ')+m.opp,time:m.time||'',place:m.home?'Nouste Camp':'Extérieur',opp:m.opp,notes:m.notes||m.instructions||''}));return [...ev,...ms].sort((a,b)=>(a.date+(a.time||'')).localeCompare(b.date+(b.time||'')))}
function playerSelectEvent(key){playerMedicalView='rpe';playerPreviewSelectedEvent=key;const e=playerEventByKey(key);const data=playerDemoData(),id=playerPreviewName+'_'+key,old=data[id]||{};playerPreviewState={fatigue:'3 · Modérée',mood:'Bien',sleep:'Bien',pain:'Aucune',painArea:'',rpe:'5',comment:'',...(old.before||{}),...(old.after||{})};renderPlayerPreview();setTimeout(()=>document.getElementById('playerFeelingForm')?.scrollIntoView({behavior:'smooth',block:'start'}),60)}
function playerSaveAvailability(key,status){if(PLAYER_DATA){playerSaveReal(key,'availability',{status}).then(ok=>{if(ok){toast('Ta réponse a été enregistrée.','ok');closePlayerEventDetail();renderPlayerPreview()}});return}
 const data=playerDemoData(),id=playerPreviewName+'_'+key;data[id]=data[id]||{};data[id].availability={status,updatedAt:new Date().toISOString()};try{localStorage.setItem('pau_fc_player_preview_demo',JSON.stringify(data));toast('Ta réponse a été enregistrée dans cet aperçu.','ok')}catch(e){toast('Enregistrement local indisponible.','err')}closePlayerEventDetail();renderPlayerPreview()}
function openPlayerEventDetail(key){const e=playerEventByKey(key);if(!e)return;const data=playerDemoData(),saved=data[playerPreviewName+'_'+key]||{},status=saved.availability?.status;const overlay=document.createElement('div');overlay.className='event-modal-backdrop';overlay.id='playerEventDetail';overlay.innerHTML=`<div class="event-modal player-event-modal" role="dialog" aria-modal="true"><h2>${E(e.title||e.kind)}</h2><p class="player-muted">${E(e.kind||'Événement')} · ${new Date(e.date+'T12:00:00').toLocaleDateString('fr-FR',{weekday:'long',day:'numeric',month:'long',year:'numeric'})}</p><div class="player-info-card"><b>Informations pratiques</b><p>${e.time?'Horaire : '+E(e.time)+(e.end?' – '+E(e.end):'')+'<br>':''}${e.place?'Lieu : '+E(e.place):'Lieu à confirmer'}${e.opp?'<br>Adversaire : '+E(e.opp):''}${e.comp?'<br>Compétition : '+E(e.comp):''}</p>${e.notes?`<p><b>Consignes / informations du staff</b><br>${E(e.notes)}</p>`:''}${e.rpe!==undefined&&e.rpe!==null?`<p>RPE cible : ${E(e.rpe)}/10</p>`:''}</div><h3>Ma disponibilité</h3><p class="player-muted">Indique au staff si tu prévois d'être présent. En cas d'évolution, tu pourras modifier ta réponse.</p><div class="player-availability"><button class="${status==='present'?'active':''}" onclick="playerSaveAvailability('${E(key)}','present')">Présent</button><button class="${status==='absent'?'active':''}" onclick="playerSaveAvailability('${E(key)}','absent')">Absent</button><button class="${status==='injured'?'active':''}" onclick="playerSaveAvailability('${E(key)}','injured')">Blessé</button></div><p class="player-muted">${status?'Réponse actuelle : '+(status==='present'?'Présent':status==='absent'?'Absent':'Blessé'):'Aucune réponse enregistrée'}</p><div class="event-modal-actions"><button class="b secondary" onclick="closePlayerEventDetail()">Fermer</button><button class="b" onclick="playerPreviewNavigate('medical');playerSelectEvent('${E(key)}');closePlayerEventDetail()">Renseigner mon ressenti</button></div></div>`;document.body.appendChild(overlay);overlay.addEventListener('click',ev=>{if(ev.target===overlay)closePlayerEventDetail()})}
function closePlayerEventDetail(){document.getElementById('playerEventDetail')?.remove()}
function playerPreviewSubmit(kind){
 if(PLAYER_DATA){const k=playerPreviewSelectedEvent||('day_'+new Date().toISOString().slice(0,10));playerSaveReal(k,kind,{...playerPreviewState}).then(ok=>{if(ok){toast(kind==='before'?'Ton état avant l’activité a été enregistré.':'Ton RPE après l’activité a été enregistré.','ok');renderPlayerPreview()}});return}
 const all=playerDemoData(),key=playerPreviewSelectedEvent||('day_'+new Date().toISOString().slice(0,10)),id=playerPreviewName+'_'+key;all[id]=all[id]||{};all[id][kind]={...playerPreviewState,submittedAt:new Date().toISOString()};
 try{localStorage.setItem('pau_fc_player_preview_demo',JSON.stringify(all));toast(kind==='before'?'Ton état avant l’activité a été enregistré.':'Ton RPE après l’activité a été enregistré.','ok')}catch(e){toast('Enregistrement local indisponible dans cet aperçu.','err')}
 renderPlayerPreview();
}
function playerPreviewNavigate(tab){if(tab==='feelings'){playerMedicalView='rpe';tab='medical'}if(tab==='medical'&&!playerMedicalView)playerMedicalView='rpe';playerPreviewTab=tab;renderPlayerPreview()}
function playerMedicalNavigate(view){playerMedicalView=view;renderPlayerPreview()}
/* ===== MÉDICAL : suivi staff + déclaration joueur ===== */
var MEDREP={},MEDLOAD={};const PMED_KIND='medical';
function medEnsure(t){if(!sb||!cUser||PLAYER_DATA)return;if(MEDLOAD[t]===undefined)medLoad(t)}
async function medLoad(t){MEDLOAD[t]='loading';
 try{const{data,error}=await sb.rpc('team_injuries',{p_team:t});if(error)throw error;
  MEDREP[t]=data||[];MEDLOAD[t]='ok';if(MEDREP[t].some(r=>medSess(t,r.name,true)))save()}
 catch(e){console.warn('medLoad',e);MEDLOAD[t]='err'}
 if(sub==='med'||sub==='dashboard')render()}
function medSess(t,name,on){let ch=0;(S[t].attendanceSessions||[]).forEach(x=>{if((x.date||'')<today)return;x.status=x.status||{};x.auto=x.auto||{};
 if(on&&!x.status[name]){x.status[name]='injured';x.auto[name]=1;ch++}else if(!on&&x.auto[name]){delete x.status[name];delete x.auto[name];ch++}});return ch}
function medPending(t){const d=(S[t].medDone||{});return (MEDREP[t]||[]).filter(r=>!d[r.id])}
function medAdopt(t,id){const r=(MEDREP[t]||[]).find(x=>x.id===id);if(!r)return;const p=r.p;sb&&sb.rpc('coach_set_injury_stage',{p_id:id,p_stage:'out'}).then(()=>{MEDLOAD[t]=undefined});medSess(t,r.name,true);
 S[t].injuries.push({dbId:id,name:r.name,zone:p.zone||'',start:p.since||today,ret:'',orient:p.doctor?'medecin':p.kine?'kine':'repos',note:((p.comment||'')+' (déclaré par le joueur, douleur '+(p.pain||'?')+'/10)').trim(),stage:'out',end:''});
 S[t].medDone=S[t].medDone||{};S[t].medDone[id]=1;save();render()}
function medDismiss(t,id){const r=(MEDREP[t]||[]).find(x=>x.id===id);if(r)medSess(t,r.name,false);sb&&sb.rpc('coach_set_injury_stage',{p_id:id,p_stage:'dismissed'}).then(()=>{MEDLOAD[t]=undefined;render()});S[t].medDone=S[t].medDone||{};S[t].medDone[id]=1;save();render()}
function medReports(t){medEnsure(t);const L=medPending(t),st=MEDLOAD[t];
 const body=L.length?L.map(r=>{const p=r.p,c=[p.kine?'Kiné du club':'',p.doctor?'Médecin du club':'',p.other?'Autre professionnel':''].filter(Boolean);
  return `<div class="med-item"><div><b>${E(r.name)}</b> <span class="med-badge new">À traiter</span> <span class="mu">· ${E(p.zone||'')}</span><div class="med-meta"><span>${E(p.type||'Gêne')} · douleur <b>${E(p.pain||'?')}/10</b></span><span>Depuis le ${E(fd(p.since))}</span>${p.when?`<span>${E(p.when)}</span>`:''}<span>Consulté : ${c.length?E(c.join(', ')):'personne pour l’instant'}</span></div>${p.comment?`<div class="mu" style="margin-top:4px">${E(p.comment)}</div>`:''}</div><div class="med-actions"><button class="med-btn" onclick="medAdopt('${t}','${E(r.id)}')">Créer la blessure</button><button class="med-btn" onclick="medDismiss('${t}','${E(r.id)}')">Ignorer</button></div></div>`}).join('')
  :`<p class="empty" style="padding:6px 0">${st==='err'?'Lecture des déclarations joueurs indisponible pour le moment.':st==='loading'?'Chargement…':'Aucune déclaration en attente.'}</p>`;
 return `<div class="card"><div class="dash-inj-h"><h3 style="margin:0">Déclarations des joueurs${L.length?` <span class="med-badge new">${L.length}</span>`:''}</h3><button onclick="MEDLOAD['${t}']=undefined;render()">Actualiser</button></div>${body}</div>`}
function injCard(t){medEnsure(t);
 const dd=(a,b)=>Math.round((new Date(b+'T12:00')-new Date(a+'T12:00'))/864e5),all=S[t].injuries||[];
 const I=all.map((x,i)=>({...x,i})).sort((a,b)=>(b.start||'').localeCompare(a.start||'')).slice(0,5),n=all.filter(x=>x.stage!=='done').length,pend=medPending(t).length;
 const row=x=>{const b=x.stage==='reprise'?'<span class="med-badge rep">Reprise adaptée</span>':x.stage==='done'?'<span class="med-badge ok">Guéri</span>':'<span class="med-badge out">Indisponible</span>';
  const left=x.ret?dd(today,x.ret):null,info=x.stage==='done'?'Retour le '+fd(x.end):(left===null?'Retour non estimé':left<0?'Retour dépassé de '+(-left)+' j':'Retour dans '+left+' j');
  return `<div class="dash-inj"><b>${E(x.name)}</b>${b}<span class="mu">${E(x.zone||'')}${x.zone?' · ':''}depuis le ${E(fd(x.start))} · ${E(info)}</span></div>`};
 return `<div class="card"><div class="dash-inj-h"><h3 style="margin:0">🩹 Derniers blessés${n?` <span class="mu">· ${n} en cours</span>`:''}</h3><button onclick="sub='med';render()">Médical →</button></div>${pend?`<p style="margin:8px 0 0"><span class="med-badge new">${pend} déclaration${pend>1?'s':''} joueur à traiter</span></p>`:''}${I.length?I.map(row).join(''):'<p class="empty" style="padding:6px 0">Aucun blessé pour le moment.</p>'}</div>`}

var PMEDC=[],PMEDS=0;
function playerMedLoad(){PMEDS=1;sb.rpc('player_my_injuries').then(({data,error})=>{if(error)console.warn('player_my_injuries',error);PMEDC=data||[];renderPlayerPreview()})}
function playerMedList(){if(PLAYER_DATA)return PMEDC.slice();const d=playerDemoData(),pre=playerPreviewName+'_',m=pre+'med_';
 return Object.keys(d).filter(k=>k.startsWith(m)&&d[k][PMED_KIND]).map(k=>({key:k.slice(pre.length),...d[k][PMED_KIND]})).sort((a,b)=>(b.since||'').localeCompare(a.since||'')||(b.submittedAt||'').localeCompare(a.submittedAt||''))}
function playerMedSave(key,p,msg){
 if(PLAYER_DATA){const c=key.startsWith('med_')?sb.rpc('player_declare_injury',{p}):sb.rpc('player_update_injury',{p_id:key,p_patch:p});c.then(({error})=>{if(error){toast('Enregistrement impossible : '+error.message,'err',8000);return}toast(msg,'ok');PMEDS=0;renderPlayerPreview()});return}
 const all=playerDemoData(),id=playerPreviewName+'_'+key;all[id]=all[id]||{};all[id][PMED_KIND]={...p,submittedAt:new Date().toISOString()};
 try{localStorage.setItem('pau_fc_player_preview_demo',JSON.stringify(all));toast(msg,'ok')}catch(e){toast('Enregistrement local indisponible dans cet aperçu.','err')}renderPlayerPreview()}
function playerMedSubmit(){const g=id=>document.getElementById(id),zone=g('pmZone').value.trim();
 if(!zone){toast('Indique la zone concernée.','warn');return}
 playerMedSave('med_'+Date.now(),{status:'declared',type:g('pmType').value,zone,pain:g('pmPain').value,since:g('pmSince').value||today,when:g('pmWhen').value,kine:g('pmKine').checked,doctor:g('pmDoc').checked,other:g('pmOther').checked,comment:g('pmNote').value.trim()},'Ta déclaration a été transmise au staff.')}
function playerMedUpdate(key,patch){const cur=playerMedList().find(x=>x.key===key);if(!cur)return;const{key:_k,submittedAt:_s,...p}=cur;playerMedSave(key,{...p,...patch},'Ton suivi médical a été mis à jour.')}
function playerMedHTML(){
 if(PLAYER_DATA&&!PMEDS)playerMedLoad();
 const L=playerMedList(),act=L.filter(x=>x.status!=='resolved'),old=L.filter(x=>x.status==='resolved');
 const fdp=d=>d?new Date(d+'T12:00:00').toLocaleDateString('fr-FR',{day:'numeric',month:'short',year:'numeric'}):'—';
 const cons=x=>[x.kine?'Kiné du club':'',x.doctor?'Médecin du club':'',x.other?'Autre professionnel':''].filter(Boolean);
 const card=x=>`<div class="player-info-card"><div class="player-section-head"><h3>${E(x.zone)}</h3><span class="player-pill pending">${({out:'Prise en charge',reprise:'Reprise adaptée'})[x.stage]||'Transmise au staff'}</span></div><p class="player-muted">${E(x.type)} · douleur ${E(x.pain)}/10 · depuis le ${fdp(x.since)}${x.when?' · '+E(x.when):''}</p><p>${cons(x).length?'Consulté : <b>'+E(cons(x).join(', '))+'</b>':'Pas encore de consultation.'}</p>${x.comment?`<p class="player-muted">${E(x.comment)}</p>`:''}<div class="player-availability">${x.kine?'':`<button onclick="playerMedUpdate('${x.key}',{kine:true})">J’ai vu le kiné</button>`}${x.doctor?'':`<button onclick="playerMedUpdate('${x.key}',{doctor:true})">J’ai vu le médecin</button>`}<button onclick="playerMedUpdate('${x.key}',{status:'resolved',resolvedAt:today})">Je suis rétabli</button></div></div>`;
 const zones=['Cheville','Genou','Cuisse (ischio-jambiers)','Cuisse (quadriceps)','Adducteurs / aine','Mollet / tendon d’Achille','Pied','Hanche','Dos','Épaule','Tête','Autre'];
 const status=act.length?`<div class="player-panel"><h2>Ma situation actuelle</h2>${act.map(card).join('')}</div>`:`<div class="player-panel"><h2>Ma situation actuelle</h2><p class="player-muted">Aucune gêne ou blessure déclarée. Si tu ressens quelque chose, préviens le staff sans attendre : plus on réagit tôt, plus tu reviens vite.</p></div>`;
 const form=`<div class="player-panel"><h2>Je signale une gêne ou une blessure</h2><p class="player-muted">Ces informations sont transmises au staff et au pôle médical du club.</p>
 <div class="med-form"><div><label for="pmType">Type</label><select id="pmType"><option>Gêne</option><option>Douleur</option><option>Blessure</option><option>Choc / contusion</option></select></div>
 <div><label for="pmZone">Zone concernée</label><input id="pmZone" list="pmZones" placeholder="Ex. Cheville droite"><datalist id="pmZones">${zones.map(z=>`<option value="${E(z)}">`).join('')}</datalist></div>
 <div><label for="pmPain">Intensité de la douleur</label><select id="pmPain">${[1,2,3,4,5,6,7,8,9,10].map(n=>`<option ${n===3?'selected':''} value="${n}">${n}/10${n===1?' · très légère':n===10?' · insupportable':''}</option>`).join('')}</select></div>
 <div><label for="pmSince">Depuis quand ?</label><input id="pmSince" type="date" value="${today}" max="${today}"></div>
 <div><label for="pmWhen">Où est-ce arrivé ?</label><select id="pmWhen"><option>À l’entraînement</option><option>En match</option><option>En dehors du club</option><option>Je ne sais pas</option></select></div>
 <div style="grid-column:1/-1"><label>J’ai déjà consulté</label><div style="display:flex;gap:6px 18px;flex-wrap:wrap"><label class="pmed-chk"><input type="checkbox" id="pmKine"> Le kiné du club</label><label class="pmed-chk"><input type="checkbox" id="pmDoc"> Le médecin du club</label><label class="pmed-chk"><input type="checkbox" id="pmOther"> Un autre professionnel de santé</label></div></div>
 <div style="grid-column:1/-1"><label for="pmNote">Précisions (optionnel)</label><input id="pmNote" placeholder="Ex. gêne à l’échauffement, douleur en courant vite…"></div></div>
 <div class="add"><button class="b" onclick="playerMedSubmit()">Prévenir le staff</button></div></div>`;
 const proto=`<div class="player-panel"><h2>Le protocole du club</h2><p class="player-muted"><b>Objectif : un temps de pratique maximum pour chaque joueur.</b> La transparence est la clé : une gêne signalée tôt se soigne plus vite.</p><div class="med-flow"><div class="med-step">Gêne – douleurs</div><div class="med-arrow">↓</div><div class="med-step">Je préviens le staff</div><div class="med-arrow">↓</div><div class="med-step">Selon gravité</div><div class="med-branches"><div>Repos</div><div>Kiné club</div><div>Médecin club</div></div><div class="med-arrow">↓</div><div class="med-step end">Protocole de reprise adapté</div></div></div>
 <div class="player-panel med-contact"><h2 style="color:#F2C200;margin-top:0">Contacts</h2><p class="med-role">Kinésithérapeute</p><b>Florian PANNETIER</b><br>8 rue Marx Dormoy – 64000 Pau<br><a href="tel:+33689579541">06 89 57 95 41</a><p class="med-role" style="margin-top:16px">Médecin du sport</p><b>Clément MARION</b><br>20 boulevard Tourasse – 64000 Pau<br><a href="tel:+33559583094">05 59 58 30 94</a></div>`;
 const hist=old.length?`<div class="player-panel"><h2>Mon historique</h2>${old.map(x=>`<div class="player-event"><div class="player-event-date">${fdp(x.since)}</div><div class="player-event-main"><b>${E(x.zone)}</b><small>${E(x.type)} · rétabli${x.resolvedAt?' le '+fdp(x.resolvedAt):''}${cons(x).length?' · vu : '+E(cons(x).join(', ')):''}</small></div></div>`).join('')}</div>`:'';
 return status+form+proto+hist}

function playerPreviewCalendarMove(delta){playerCalendarDate=new Date(playerCalendarDate.getFullYear(),playerCalendarDate.getMonth()+delta,1);playerCalendarSelectedDay='';renderPlayerPreview()}
function playerPreviewSelectDay(date){playerCalendarSelectedDay=date;renderPlayerPreview()}
function renderPlayerPreview(){
 document.body.classList.add('player-preview');
 const b=document.getElementById('playerPreviewBtn');if(b)b.textContent='Retour espace éducateur';
 const nav=(id,label,ico,tab,short)=>`<a href="#joueur-${tab}" data-tip="${label}" aria-label="${label}" ${playerPreviewTab===tab?'aria-current="page"':''} class="player-nav-link ${playerPreviewTab===tab?'on':''}" onclick="playerPreviewNavigate('${tab}');return false"><span class="nav-icon" aria-hidden="true">${ico}</span><span class="nav-lbl">${short||label}</span></a>`;
 document.getElementById('nav').innerHTML=nav('home','Accueil','⌂','home','Accueil');
 document.getElementById('teamNav').innerHTML=nav('training','Entraînement','▦','training','Entraîn.')+nav('matches','Match','▣','matches','Match')+nav('medical','Médical','✚','medical','Médical')+nav('tracking','Mon suivi','◎','tracking','Suivi')+nav('profile','Mon profil','♙','profile','Profil');
 const roster=S[playerTeam()]?.players||[],names=roster.map(p=>p.name);if(!playerPreviewName&&names.length)playerPreviewName=names[0];
 const player=roster.find(p=>p.name===playerPreviewName)||{name:playerPreviewName||'Joueur U18',ageGroup:'U18'};
 const identity=document.getElementById('playerTopbarIdentity');
 if(identity){identity.hidden=false;identity.innerHTML=`<div style="min-width:0"><div class="player-topbar-name">${E(player.name)}</div><div class="player-topbar-meta">${E(player.ageGroup||player.team||'U18')} · Saison 2026/2027</div></div>${PLAYER_DATA?'<button type="button" class="player-topbar-logout" onclick="sb.auth.signOut()">Déconnexion</button>':`<select aria-label="Joueur de démonstration" onchange="playerPreviewName=this.value;renderPlayerPreview()">${names.map(n=>`<option value="${E(n)}" ${n===playerPreviewName?'selected':''}>${E(n)}</option>`).join('')}</select>`}`;}
 const todayStr=new Date().toISOString().slice(0,10),src=document.querySelector('.crest')?.src||'';
 const rawEvents=playerPreviewEvents();
 const upcoming=rawEvents.filter(e=>e.date>=todayStr),next=upcoming[0];
 const playerSessions=(S[playerTeam()]?.attendanceSessions||[]).filter(x=>!Array.isArray(x.convoked)||!x.convoked.length||x.convoked.includes(playerPreviewName));
 const attendanceRows=playerSessions.map(x=>({session:x,status:x.status?.[playerPreviewName]||''}));
 const attended=attendanceRows.filter(x=>x.status==='present').length,missed=attendanceRows.filter(x=>x.status==='absent').length,attendanceTotal=attended+missed;
 const attendanceRate=attendanceTotal?Math.round(attended/attendanceTotal*100):null;
 const playerRecord=(S[playerTeam()]?.players||[]).find(p=>p.name===playerPreviewName)||{};
 const minutesAppearances=(S[playerTeam()]?.matches||[]).filter(m=>+(m.bilan?.players?.[playerPreviewName]?.minutes||0)>0).length;
 const matchesPlayed=playerRecord.mj!==undefined&&playerRecord.mj!==null&&playerRecord.mj!==''&&Number.isFinite(+playerRecord.mj)?+playerRecord.mj:minutesAppearances;
 const matchCallup=m=>{const lists=[m.convoked,m.convocations,m.selectedPlayers,m.lineup?.convoked,m.bilan?.convoked];for(const a of lists)if(Array.isArray(a))return a.some(v=>(typeof v==='string'?v:(v.name||v.player||''))===playerPreviewName);return null};
 const playerTrainingEvents=(S[playerTeam()]?.events||[]).filter(e=>e.type==='training'&&(!Array.isArray(e.convoked)||!e.convoked.length||e.convoked.includes(playerPreviewName))).map(e=>({...e,kind:'Entraînement',title:e.title||'Séance'}));
 const playerMatchEvents=(S[playerTeam()]?.matches||[]).map(m=>({...m,kind:'Match',title:(m.home?'Pau FC – ':'Déplacement à ')+m.opp,callup:matchCallup(m)}));
 const fmtDate=d=>d?new Date(d+'T12:00:00').toLocaleDateString('fr-FR',{weekday:'short',day:'numeric',month:'short'}):'—';
 const eventCard=e=>`<div class="player-event"><div class="player-event-date">${fmtDate(e.date)}</div><div class="player-event-main"><b>${E(e.title||e.kind||'Activité')}</b><small>${E(e.kind||'Événement')}${e.time?' · '+E(e.time):''}${e.place?' · '+E(e.place):''}</small></div></div>`;
 const choice=(k,vals)=>`<div class="player-options">${vals.map(v=>`<button type="button" class="player-choice ${playerPreviewState[k]===v?'active':''}" onclick="playerPreviewChoice('${k}','${v.replace(/'/g,"\\'")}")">${v}</button>`).join('')}</div>`;
 const hero=(title,sub)=>`<div class="player-hero"><img src="${src}" alt="Pau FC"><div>${PLAYER_DATA?'':'<span class="player-demo-tag">MODE APERÇU · DONNÉES DE DÉMONSTRATION</span>'}<h1>${title}</h1><p>${sub}</p></div></div>`;
 const profile='';
 let content='';
 if(playerPreviewTab==='home'){
  const trainings=upcoming.filter(e=>e.kind==='Entraînement'),matches=upcoming.filter(e=>e.kind==='Match');
  const cy=playerCalendarDate.getFullYear(),cm=playerCalendarDate.getMonth(),co=(new Date(cy,cm,1).getDay()+6)%7,cd=new Date(cy,cm+1,0).getDate(),cc=Math.ceil((co+cd)/7)*7;
  let homeGrid=['Lun.','Mar.','Mer.','Jeu.','Ven.','Sam.','Dim.'].map(x=>`<div class="player-cal-weekday">${x}</div>`).join('');
  for(let i=0;i<cc;i++){const day=i-co+1;if(day<1||day>cd){homeGrid+='<div class="player-cal-day muted"></div>';continue}const date=`${cy}-${String(cm+1).padStart(2,'0')}-${String(day).padStart(2,'0')}`,items=rawEvents.filter(e=>e.date===date);homeGrid+=`<div class="player-cal-day ${date===todayStr?'today':''} ${items.length?'has-events':''} ${date===playerCalendarSelectedDay?'selected':''}" onclick="playerPreviewSelectDay('${date}')"><span class="player-cal-number">${day}</span>${items.slice(0,2).map(e=>`<button type="button" class="player-cal-event ${e.kind==='Match'?'match':''}" title="${E(e.title)}" onclick="event.stopPropagation();openPlayerEventDetail('${E(playerEventKey(e))}')">${E(e.kind==='Entraînement'?'Séance':e.kind)}</button>`).join('')}${items.length>2?`<small>+${items.length-2}</small>`:''}</div>`}
  const homeMonthEvents=rawEvents.filter(e=>e.date.slice(0,7)===`${cy}-${String(cm+1).padStart(2,'0')}`);
  content=hero('Tableau de bord','Grandir individuellement. Progresser collectivement.')+profile+`<div class="grid dash-stats player-dash-stats"><div class="card"><div class="big">${upcoming.length}</div><div class="mu">Rendez-vous à venir</div></div><div class="card"><div class="big">${trainings.length}</div><div class="mu">Prochaines séances</div></div><div class="card"><div class="big">${matches.length}</div><div class="mu">Prochains matchs</div></div><div class="card"><div class="big" style="font-size:25px">${next?fmtDate(next.date):'—'}</div><div class="mu">Prochaine activité</div></div></div><div class="h-grid player-home-grid"><div class="card"><div class="player-section-head"><h3>Mon prochain rendez-vous</h3></div>${next?eventCard(next):'<p class="empty">Aucun rendez-vous à venir n’est publié pour le moment.</p>'}<h3 style="margin-top:20px">Les prochaines échéances</h3>${upcoming.slice(0,4).map(eventCard).join('')||'<p class="empty">Les prochaines séances et rencontres apparaîtront ici.</p>'}</div><div class="h-col"><div class="card"><h3 style="margin-top:0">Mon état du jour</h3><p class="player-muted">Prends quelques instants pour faire le point sur tes sensations avant l’activité.</p><button class="b player-submit" onclick="playerPreviewNavigate('medical')">Renseigner mon état du jour</button></div><div class="card"><h3 style="margin-top:0">L’esprit collectif</h3><p class="player-muted">Chaque joueur contribue à la progression du groupe. Ton ressenti nous aide à mieux t’accompagner.</p><div class="player-note">Grandir individuellement. Progresser collectivement.</div></div></div></div><div class="player-panel"><div class="player-section-head"><h2>Mon calendrier</h2><div style="display:flex;gap:6px;align-items:center"><button class="pm" onclick="playerPreviewCalendarMove(-1)">‹</button><b style="text-transform:capitalize">${new Date(cy,cm,1).toLocaleDateString('fr-FR',{month:'long',year:'numeric'})}</b><button class="pm" onclick="playerPreviewCalendarMove(1)">›</button></div></div><div class="player-calendar-grid">${homeGrid}</div><div class="player-calendar-legend"><span><i></i> Entraînement / événement</span><span><i class="match"></i> Match</span></div>${playerCalendarSelectedDay?`<h3 style="margin-top:16px">${fmtDate(playerCalendarSelectedDay)}</h3>${rawEvents.filter(e=>e.date===playerCalendarSelectedDay).map(e=>`<button type="button" class="player-event-button" onclick="openPlayerEventDetail('${E(playerEventKey(e))}')">${eventCard(e)}<span>Consulter les informations →</span></button>`).join('')||'<p class="empty">Aucun événement ce jour-là.</p>'}`:''}<h3 style="margin-top:16px">Les rendez-vous du mois</h3>${homeMonthEvents.map(e=>`<button type="button" class="player-event-button" onclick="openPlayerEventDetail('${E(playerEventKey(e))}')">${eventCard(e)}<span>Consulter les informations →</span></button>`).join('')||'<p class="empty">Aucun événement publié pour ce mois.</p>'}</div>`;
 }else if(playerPreviewTab==='calendar'){
  const y=playerCalendarDate.getFullYear(),m=playerCalendarDate.getMonth(),off=(new Date(y,m,1).getDay()+6)%7,days=new Date(y,m+1,0).getDate(),cells=Math.ceil((off+days)/7)*7;
  let grid=['Lun.','Mar.','Mer.','Jeu.','Ven.','Sam.','Dim.'].map(x=>`<div class="player-cal-weekday">${x}</div>`).join('');
  for(let i=0;i<cells;i++){const day=i-off+1;if(day<1||day>days){grid+='<div class="player-cal-day muted"></div>';continue}const date=`${y}-${String(m+1).padStart(2,'0')}-${String(day).padStart(2,'0')}`,items=rawEvents.filter(e=>e.date===date);grid+=`<div class="player-cal-day ${date===todayStr?'today':''} ${items.length?'has-events':''} ${date===playerCalendarSelectedDay?'selected':''}" onclick="playerPreviewSelectDay('${date}')"><span class="player-cal-number">${day}</span>${items.slice(0,2).map(e=>`<button type="button" class="player-cal-event ${e.kind==='Match'?'match':''}" title="${E(e.title)}" onclick="openPlayerEventDetail('${E(playerEventKey(e))}')">${E(e.kind==='Entraînement'?'Séance':e.kind)}</button>`).join('')}${items.length>2?`<small>+${items.length-2}</small>`:''}</div>`}
  const monthEvents=rawEvents.filter(e=>e.date.slice(0,7)===`${y}-${String(m+1).padStart(2,'0')}`);
  content=hero('Calendrier','Les rendez-vous et temps forts de ton équipe.')+profile+`<div class="card player-calendar-card"><div class="player-calendar-toolbar"><button class="pm" onclick="playerPreviewCalendarMove(-1)">‹</button><h2>${new Date(y,m,1).toLocaleDateString('fr-FR',{month:'long',year:'numeric'})}</h2><button class="pm" onclick="playerPreviewCalendarMove(1)">›</button></div><div class="player-calendar-grid">${grid}</div><div class="player-calendar-legend"><span><i></i> Entraînement / événement</span><span><i class="match"></i> Match</span></div></div>${playerCalendarSelectedDay?`<div class="player-panel"><h2>${fmtDate(playerCalendarSelectedDay)}</h2>${rawEvents.filter(e=>e.date===playerCalendarSelectedDay).map(e=>`<button type="button" class="player-event-button" onclick="openPlayerEventDetail('${E(playerEventKey(e))}')">${eventCard(e)}<span>Consulter les informations →</span></button>`).join('')||'<p class="empty">Aucun événement ce jour-là.</p>'}</div>`:''}<div class="card" style="margin-top:14px"><h3 style="margin-top:0">Les rendez-vous du mois</h3>${monthEvents.length?monthEvents.map(e=>`<button type="button" class="player-event-button" onclick="openPlayerEventDetail('${E(playerEventKey(e))}')">${eventCard(e)}<span>Consulter les informations →</span></button>`).join(''):'<p class="empty">Aucun événement publié pour ce mois.</p>'}</div>`;
 }else if(playerPreviewTab==='training'){
  const sessions=playerTrainingEvents.filter(e=>e.date).sort((a,b)=>(a.date+(a.start||'')).localeCompare(b.date+(b.start||'')));
  content=hero('Entraînement','Consulte le programme des séances et les informations communiquées par ton staff.')+profile+`<div class="player-data-kpis"><div class="player-data-kpi"><strong>${sessions.filter(e=>e.date>=todayStr).length}</strong><span>Prochaines séances</span></div><div class="player-data-kpi"><strong>${attendanceRate===null?'—':attendanceRate+'%'}</strong><span>Assiduité enregistrée</span></div><div class="player-data-kpi"><strong>${attended}</strong><span>Séances auxquelles tu as participé</span></div></div><div class="player-panel"><h2>Mes prochaines séances</h2><p class="player-muted">Les séances publiées pour ton équipe apparaissent ici. Les convocations individuelles sont affichées lorsqu'elles sont renseignées par le staff.</p>${sessions.filter(e=>e.date>=todayStr).length?sessions.filter(e=>e.date>=todayStr).map(e=>{const k=playerEventKey(e),r=playerDemoData()[playerPreviewName+'_'+k]?.availability?.status;return `<div class="player-info-card"><div class="player-section-head"><h3>${E(e.title)}</h3><span class="player-pill">${fmtDate(e.date)}</span></div><div class="player-muted">${e.start?E(e.start):'Horaire à confirmer'}${e.end?' – '+E(e.end):''}${e.place?' · '+E(e.place):''}</div>${e.notes?`<p>${E(e.notes)}</p>`:''}<div class="player-section-head"><span class="player-pill ${r?'confirmed':'pending'}">${r==='present'?'Réponse : présent':r==='absent'?'Réponse : absent':r==='injured'?'Réponse : blessé':'Réponse attendue'}</span><button class="b" onclick="openPlayerEventDetail('${E(k)}')">Consulter / répondre</button></div></div>`}).join(''):'<p class="empty">Aucune séance à venir publiée.</p>'}</div><div class="player-panel"><h2>Historique des séances</h2>${attendanceRows.length?attendanceRows.slice().reverse().slice(0,12).map(x=>`<div class="player-event"><div class="player-event-date">${fmtDate(x.session.date)}</div><div class="player-event-main"><b>${E(x.session.title||('Séance '+(x.session.category||'U18')))}</b><small>${x.session.start?E(x.session.start)+' · ':''}${x.status==='present'?'Présent':x.status==='absent'?'Absent':x.status==='excused'?'Excusé':x.status==='injured'?'Blessé':'Présence non renseignée'}</small></div></div>`).join(''):`<p class="empty">Les présences apparaîtront ici lorsqu'elles seront renseignées par le staff.</p>`}</div>`;
 }else if(playerPreviewTab==='matches'){
  const games=playerMatchEvents.filter(e=>e.date).sort((a,b)=>(a.date+(a.time||'')).localeCompare(b.date+(b.time||'')));
  content=hero('Match','Retrouve les informations des rencontres et consulte tes convocations.')+profile+`<div class="player-data-kpis"><div class="player-data-kpi"><strong>${games.filter(e=>e.date>=todayStr).length}</strong><span>Prochains matchs</span></div><div class="player-data-kpi"><strong>${matchesPlayed||'—'}</strong><span>Matchs joués cette saison</span></div><div class="player-data-kpi"><strong>${games.filter(e=>e.callup===true&&e.date>=todayStr).length}</strong><span>Convocations publiées</span></div></div><div class="player-panel"><h2>Mes prochaines convocations</h2><p class="player-muted">La convocation apparaît lorsqu'elle a été enregistrée par le staff. Une information non renseignée ne signifie pas que tu n'es pas convoqué.</p>${games.filter(e=>e.date>=todayStr).length?games.filter(e=>e.date>=todayStr).map(e=>`<div class="player-info-card"><div class="player-section-head"><h3>${E(e.title)}</h3><span class="player-pill">${fmtDate(e.date)}</span></div><div class="player-muted">${e.time?E(e.time)+' · ':''}${e.home?'Domicile':'Extérieur'}${e.comp?' · '+E(e.comp):''}</div><span class="player-pill ${e.callup===true?'confirmed':e.callup===false?'pending':''}">${e.callup===true?'Convoqué':e.callup===false?'Non convoqué':'Convocation à consulter auprès du staff'}</span></div>`).join(''):'<p class="empty">Aucun match à venir publié.</p>'}</div><div class="player-panel"><h2>Rencontres passées</h2>${games.filter(e=>e.date<todayStr).reverse().slice(0,10).map(e=>`<div class="player-event"><div class="player-event-date">${fmtDate(e.date)}</div><div class="player-event-main"><b>${E(e.title)}</b><small>${e.sf!==undefined&&e.sa!==undefined?`Score : ${E(e.sf)} – ${E(e.sa)}`:'Rencontre passée'}${e.callup===true?' · Convoqué':''}</small></div></div>`).join('')||'<p class="empty">Aucun match passé renseigné.</p>'}</div>`;
 }else if(playerPreviewTab==='medical'&&playerMedicalView==='rpe'){
  const monthKey=`${playerCalendarDate.getFullYear()}-${String(playerCalendarDate.getMonth()+1).padStart(2,'0')}`,feelingEvents=rawEvents.filter(e=>e.date&&e.date.slice(0,7)===monthKey),selected=playerEventByKey(playerPreviewSelectedEvent),saved=selected?playerDemoData()[playerPreviewName+'_'+playerPreviewSelectedEvent]||{}:{};
  const y=playerCalendarDate.getFullYear(),m=playerCalendarDate.getMonth(),off=(new Date(y,m,1).getDay()+6)%7,days=new Date(y,m+1,0).getDate(),cells=Math.ceil((off+days)/7)*7;let fgrid=['Lun.','Mar.','Mer.','Jeu.','Ven.','Sam.','Dim.'].map(x=>`<div class="player-cal-weekday">${x}</div>`).join('');
  for(let i=0;i<cells;i++){const d=i-off+1;if(d<1||d>days){fgrid+='<div class="player-cal-day muted"></div>';continue}const date=`${y}-${String(m+1).padStart(2,'0')}-${String(d).padStart(2,'0')}`,items=rawEvents.filter(e=>e.date===date);fgrid+=`<div class="player-cal-day ${date===todayStr?'today':''} ${items.length?'has-events':''} ${items.some(e=>playerEventKey(e)===playerPreviewSelectedEvent)?'selected':''}" ${items.length?`role="button" tabindex="0" aria-label="Événements du ${d}" onclick="playerSelectEvent('${E(playerEventKey(items[0]))}')" onkeydown="if(event.key==='Enter'||event.key===' '){event.preventDefault();playerSelectEvent('${E(playerEventKey(items[0]))}')}"`:''}><span class="player-cal-number">${d}</span>${items.map(e=>`<button type="button" class="player-cal-event ${e.kind==='Match'?'match':''} ${playerPreviewSelectedEvent===playerEventKey(e)?'selected':''}" title="Ouvrir le questionnaire : ${E(e.title||e.kind)}" onclick="event.stopPropagation();playerSelectEvent('${E(playerEventKey(e))}')">${E(e.kind==='Entraînement'?'Séance':e.kind)}</button>`).join('')}</div>`}
  const eventPicker=feelingEvents.map(e=>`<button type="button" class="player-event-button ${playerPreviewSelectedEvent===playerEventKey(e)?'selected':''}" onclick="playerSelectEvent('${E(playerEventKey(e))}')">${eventCard(e)}<span>${playerPreviewSelectedEvent===playerEventKey(e)?'Événement sélectionné':'Choisir cet événement →'}</span></button>`).join('');
  content=hero('Mon ressenti','Sélectionne un entraînement ou un match pour renseigner ton état avant et ton ressenti après.')+profile+`<div class="card player-calendar-card"><div class="player-calendar-toolbar"><button class="pm" onclick="playerPreviewCalendarMove(-1)">‹</button><h2>${new Date(y,m,1).toLocaleDateString('fr-FR',{month:'long',year:'numeric'})}</h2><button class="pm" onclick="playerPreviewCalendarMove(1)">›</button></div><div class="player-calendar-grid">${fgrid}</div><div class="player-calendar-legend"><span><i></i> Entraînement / événement</span><span><i class="match"></i> Match</span></div></div><div class="player-panel"><h2>Les événements du mois</h2><p class="player-muted">Clique sur un événement dans le calendrier ou sélectionne-le dans la liste pour ouvrir son questionnaire.</p>${eventPicker||'<p class="empty">Aucun événement ce mois-ci. Consulte un autre mois avec les flèches.</p>'}</div>${selected?`<div class="player-panel" id="playerFeelingForm"><div class="player-section-head"><div><h2>${E(selected.title||selected.kind)}</h2><p class="player-muted">${fmtDate(selected.date)} · ${E(selected.kind)}</p></div><span class="player-pill confirmed">Événement sélectionné</span></div><div class="player-grid"><div><section class="player-panel"><h3>Avant l'activité</h3><p class="player-muted">Comment te sens-tu avant cet événement ?</p><div class="player-field"><label>Fatigue</label>${choice('fatigue',['1 · Très faible','2 · Faible','3 · Modérée','4 · Élevée','5 · Très élevée'])}</div><div class="player-field"><label>Humeur</label>${choice('mood',['Très bien','Bien','Moyen','Pas bien'])}</div><div class="player-field"><label>Sommeil</label>${choice('sleep',['Très bien','Bien','Moyen','Mal'])}</div><div class="player-field"><label>Douleurs musculaires</label>${choice('pain',['Aucune','Légères','Modérées','Importantes'])}</div>${playerPreviewState.pain!=='Aucune'?`<div class="player-field"><label>Où ressens-tu une gêne ?</label><input style="width:100%" value="${E(playerPreviewState.painArea)}" placeholder="Ex. : mollets, quadriceps…" oninput="playerPreviewSet('painArea',this.value)"></div>`:''}<button class="b player-submit" onclick="playerPreviewSubmit('before')">Enregistrer mon état avant</button><p class="player-muted">${saved.before?'État avant renseigné le '+new Date(saved.before.submittedAt).toLocaleString('fr-FR'):'Aucune réponse avant cet événement.'}</p></section></div><div><section class="player-panel"><h3>Après l'activité</h3><p class="player-muted">Renseigne ton effort ressenti après la séance ou le match.</p><div class="player-field"><label for="playerRpe">RPE · difficulté ressentie</label><div class="player-range-line"><input id="playerRpe" class="player-range" type="range" min="0" max="10" step="1" value="${E(playerPreviewState.rpe)}" oninput="playerPreviewSet('rpe',this.value);document.getElementById('playerRpeValue').textContent=this.value"><span id="playerRpeValue" class="player-range-value">${E(playerPreviewState.rpe)}</span><span class="player-muted">/10</span></div><div class="player-muted" style="display:flex;justify-content:space-between;margin-top:3px"><span>Très facile</span><span>Très difficile</span></div></div><div class="player-field"><label for="playerComment">Commentaire facultatif</label><textarea id="playerComment" rows="2" placeholder="Comment as-tu vécu cet événement ?" oninput="playerPreviewSet('comment',this.value)">${E(playerPreviewState.comment)}</textarea></div><button class="b player-submit" onclick="playerPreviewSubmit('after')">Enregistrer mon RPE</button><p class="player-muted">${saved.after?'RPE renseigné le '+new Date(saved.after.submittedAt).toLocaleString('fr-FR'):'Aucun RPE renseigné pour le moment.'}</p></section></div></div></div>`:`<div class="player-panel"><p class="empty">Sélectionne un événement pour afficher le questionnaire associé.</p></div>`}`;
 }else if(playerPreviewTab==='medical'&&playerMedicalView==='injury'){
  content=hero('Blessure','Un doute, une gêne, une douleur ? Préviens le staff le plus tôt possible.')+profile+playerMedHTML();
 }else if(playerPreviewTab==='tracking'){
  let history=playerDemoData();const mine=Object.entries(history).filter(([k])=>k.startsWith(playerPreviewName+'_')).sort((a,b)=>b[0].localeCompare(a[0]));
  content=hero('Mon suivi','Un espace personnel pour prendre du recul sur tes sensations, ton assiduité et ta participation aux matchs.')+profile+`<div class="player-data-kpis"><div class="player-data-kpi"><strong>${attendanceRate===null?'—':attendanceRate+'%'}</strong><span>Assiduité aux séances</span></div><div class="player-data-kpi"><strong>${attended}</strong><span>Séances effectuées</span></div><div class="player-data-kpi"><strong>${matchesPlayed||'—'}</strong><span>Matchs joués</span></div></div><div class="player-panel"><h2>Mon assiduité</h2><p class="player-muted">Présences et absences enregistrées par le staff. Les séances excusées, blessées ou sans statut ne sont pas incluses dans le calcul.</p><div class="player-section-head"><b>${attendanceRate===null?'Pas encore de données':attendanceRate+'% d’assiduité'}</b><span>${attended} présent${attended>1?'s':''} · ${missed} absent${missed>1?'s':''}</span></div>${attendanceRate!==null?`<div style="height:9px;background:#e8edf3;border-radius:20px;overflow:hidden;margin-top:9px"><div style="height:100%;width:${attendanceRate}%;background:#2e8b57;border-radius:20px"></div></div>`:''}</div><div class="card"><h3 style="margin-top:0">Mon historique de ressentis</h3>${mine.length?mine.map(([k,v])=>{const ek=k.slice((playerPreviewName+'_').length),ev=playerEventByKey(ek);return `<div class="player-event"><div class="player-event-date">${ev?fmtDate(ev.date):ek.replace('day_','')}</div><div class="player-event-main"><b>${E(ev?.title||'Ressenti personnel')}</b><small>${v.before?`Avant : fatigue ${E(v.before.fatigue)} · humeur ${E(v.before.mood)} · sommeil ${E(v.before.sleep)} · douleurs ${E(v.before.pain)}`:''}${v.after?` · Après : RPE ${E(v.after.rpe)}/10`:''}</small></div></div>`}).join(''):'<p class="empty">Ton historique apparaîtra ici après tes premières réponses.</p>'}</div><div class="player-note">Ce suivi sert à observer ton propre ressenti dans le temps. Il ne s'agit pas de te comparer aux autres joueurs.</div>`;
 }else{
  content=hero('Mon profil','Tes informations au sein du groupe.')+profile+`<div class="card"><h3 style="margin-top:0">Mon espace personnel</h3><div class="player-event"><div class="player-event-main"><b>${E(player.name)}</b><small>${E(player.ageGroup||'U18')} · Pau FC · Saison 2026/2027</small></div></div>${PLAYER_DATA?`<p class="player-muted" style="margin-top:12px">Identifiant : <b>${E(PLAYER_DATA.player.username||'')}</b></p><button class="b" onclick="cloudNewPwd()">Changer mon mot de passe</button>`:'<p class="player-muted" style="margin-top:12px">Les informations détaillées et les paramètres de compte seront disponibles lorsque les accès joueurs seront connectés.</p>'}</div>`;
 }
 if(playerPreviewTab==='medical'){const switcher=`<div class="player-med-switch" role="tablist" aria-label="Rubriques médicales"><button type="button" role="tab" aria-selected="${playerMedicalView==='rpe'}" class="${playerMedicalView==='rpe'?'active':''}" onclick="playerMedicalNavigate('rpe')">◉ RPE · Mon ressenti</button><button type="button" role="tab" aria-selected="${playerMedicalView==='injury'}" class="${playerMedicalView==='injury'?'active':''}" onclick="playerMedicalNavigate('injury')">✚ Blessure</button></div>`;content=switcher+content;}
 document.getElementById('app').innerHTML=`<div class="player-shell">${content}${PLAYER_DATA?'':'<p class="player-bottomline">Aperçu visuel uniquement : les réponses de démonstration restent enregistrées localement sur cet appareil et ne sont pas envoyées à Supabase.</p>'}</div>`;
}
function matchRow(t,m,i,edit){const p=played(m);
 const res=p?(()=>{const a=+m.sf,b=+m.sa;return `<span class="${a>b?"w":a<b?"l":"mu"}">${a>b?"V":a<b?"D":"N"} ${m.sf}-${m.sa}</span>`})():"";
 const ix=S[t].matches.indexOf(m);return `<div class="card m"${ix>=0?` role="button" tabindex="0" title="Ouvrir la fiche du match" style="cursor:pointer" onclick="openMatchFromCal('${t}',${ix})" onkeydown="if(event.key==='Enter')openMatchFromCal('${t}',${ix})"`:''}><span class="d">${fd(m.date)}</span>${m.time?`<span class="t">${E(m.time)}</span>`:""}<span class="o"><b>${E(t)}</b> ${m.home?"reçoit":"se déplace à"} <b>${E(m.opp)}</b>${lk(m)}${m.comp?`<div class="mu">${E(m.comp)}</div>`:""}</span>${res}${edit?`<a href="#${t.toLowerCase()}" class="mu" onclick="event.stopPropagation();sub='dashboard';keep=1">Ouvrir l’équipe</a>`:""}</div>`}
let hy=new Date().getFullYear(),hm=new Date().getMonth(),hf='all',hday='';
const TCOL={U14:'#2E8B57',U15:'#244f9d',U16:'#7B4FB8',U17:'#E07B24',U18:'#D64545'};
function hSet(k,v){if(k==='f')hf=v;else hday=hday===v?'':v;render()}
function hMv(d){hm+=d;if(hm<0){hm=11;hy--}if(hm>11){hm=0;hy++}hday='';render()}
function hGo(t,i){if(i>=0)openMatchFromCal(t,i);else{sub='dashboard';location.hash='#'+t.toLowerCase()}}
function bdays(){const o=[];TEAMS.forEach(t=>S[t].players.forEach(p=>{const f=p.fiche||{},d=f.dob;if(!/^\d{4}-\d{2}-\d{2}$/.test(d||''))return;const nm=p.name.split(' '),pr=f.prenom??(nm.length>1?nm[nm.length-1]:''),no=f.nom??(nm.length>1?nm.slice(0,-1).join(' '):p.name);o.push({t,name:(pr+' '+no).trim(),m:+d.slice(5,7)-1,d:+d.slice(8),y:+d.slice(0,4)})}));return o}
function hEvents(ds){const out=[];TEAMS.filter(t=>hf==='all'||hf===t).forEach(t=>{S[t].matches.forEach((m,i)=>{if(m.date===ds)out.push({t,i,time:m.time||'',tx:(m.home?'vs ':'@ ')+m.opp+(played(m)?` ${m.sf}-${m.sa}`:'')})});(S[t].events||[]).forEach(e=>{if(e.date===ds)out.push({t,i:-1,time:e.start||'',tx:e.title})})});return out.sort((a,b)=>a.time.localeCompare(b.time))}
function hCal(){const p=x=>String(x).padStart(2,'0'),off=(new Date(hy,hm,1).getDay()+6)%7,n=new Date(hy,hm+1,0).getDate(),cells=Math.ceil((off+n)/7)*7,B=bdays().filter(b=>hf==='all'||b.t===hf);
 let g=['lun.','mar.','mer.','jeu.','ven.','sam.','dim.'].map(d=>`<div class="dh">${d}</div>`).join('');
 const chip=e=>`<button type="button" class="hc" style="background:${TCOL[e.t]}" title="${E(e.t+' '+e.time+' '+e.tx)}" onclick="event.stopPropagation();hGo('${e.t}',${e.i})">${e.t} ${E(e.time)} ${E(e.tx)}</button>`;
 for(let k=0;k<cells;k++){const dn=k-off+1;if(dn<1||dn>n){g+=`<div class="dc out"></div>`;continue}
  const ds=`${hy}-${p(hm+1)}-${p(dn)}`,ev=hEvents(ds),bd=B.filter(b=>b.m===hm&&b.d===dn);
  g+=`<div class="dc${ds===today?' hto':''}${ds===hday?' hsel':''}" onclick="hSet('d','${ds}')"><span class="dn ${ds===today?'td':''}">${dn}</span>${bd.map(b=>`<span class="hc hb" title="Anniversaire de ${E(b.name)}">🎂 ${E(b.name)}</span>`).join('')}${ev.slice(0,2).map(chip).join('')}${ev.length>2?`<span class="mu" style="font-size:11px">+${ev.length-2} autres</span>`:''}</div>`}
 let det='';if(hday){const ev=hEvents(hday),bd=B.filter(b=>b.m===+hday.slice(5,7)-1&&b.d===+hday.slice(8));det=`<div class="hdet"><h3 style="margin:0 0 6px;text-transform:capitalize">${fd(hday)}</h3>${bd.map(b=>`<div class="m"><span class="d">🎂</span><span class="o">Anniversaire de <b>${E(b.name)}</b> (${E(b.t)}) · ${+hday.slice(0,4)-b.y} ans</span></div>`).join('')}${ev.map(e=>`<div class="m" style="cursor:pointer" onclick="hGo('${e.t}',${e.i})"><span class="d"><b style="color:${TCOL[e.t]}">${e.t}</b></span><span class="o">${E(e.time)} ${E(e.tx)}</span></div>`).join('')}${!ev.length&&!bd.length?'<p class="empty" style="padding:6px 0">Rien de prévu ce jour-là.</p>':''}</div>`}
 return `<div class="cn"><button class="pm" onclick="hMv(-1)" aria-label="Mois précédent">‹</button><h3 style="margin:0;flex:1;text-align:center;text-transform:capitalize">${MOIS[hm]} ${hy}</h3><button class="pm" onclick="hMv(1)" aria-label="Mois suivant">›</button></div><div class="sub">${['all',...TEAMS].map(t=>`<button class="${hf===t?'on':''}" onclick="hSet('f','${t}')">${t==='all'?'Toutes':`<span style="color:${TCOL[t]}">●</span> ${t}`}</button>`).join('')}</div><div class="mg">${g}</div>${det}`}
function home(){
 const src=document.querySelector('.crest')?.src||'';document.documentElement.style.setProperty('--crest','url("'+src+'")');
 const all=[];TEAMS.forEach(t=>S[t].matches.forEach(m=>all.push({t,m})));
 const up=all.filter(x=>!played(x.m)&&x.m.date>=today).sort((a,b)=>(a.m.date+a.m.time).localeCompare(b.m.date+b.m.time));
 const last=all.filter(x=>played(x.m)).sort((a,b)=>b.m.date.localeCompare(a.m.date)).slice(0,3);
 const T=TEAMS.reduce((o,t)=>{const s=summary(t);['j','v','n','d','bp','bc'].forEach(k=>o[k]=(o[k]||0)+s[k]);o.p=(o.p||0)+S[t].players.length;return o},{});
 const nowD=new Date(today+'T12:00'),bd=bdays().map(b=>{let d=new Date(nowD.getFullYear(),b.m,b.d,12);if(d<nowD)d=new Date(nowD.getFullYear()+1,b.m,b.d,12);return {...b,age:d.getFullYear()-b.y,left:Math.round((d-nowD)/864e5)}}).filter(b=>b.left<=30).sort((a,b)=>a.left-b.left);
 const nx=up[0];
 return `<div class="home"><div class="h-hero"><img src="${src}" alt=""><div><h2>Tableau de bord</h2><div class="h-date">${new Date().toLocaleDateString('fr-FR',{weekday:'long',day:'numeric',month:'long',year:'numeric'})} · Saison 2026/2027</div></div></div>
<div class="grid dash-stats" style="margin-top:12px"><div class="card"><div class="big">${T.p}</div><div class="mu">Joueurs suivis</div></div><div class="card"><div class="big">${T.j}</div><div class="mu">Matchs joués · <span class="w">${T.v}V</span> ${T.n}N <span class="l">${T.d}D</span></div></div><div class="card"><div class="big">${T.bp}<span class="mu" style="font-size:20px"> - ${T.bc}</span></div><div class="mu">Buts marqués - encaissés</div></div><div class="card"><div class="big" style="font-size:28px">${nx?fd(nx.m.date):'—'}</div><div class="mu">${nx?E(nx.t)+' · '+E(nx.m.opp):'Aucun match à venir'}</div></div></div>
<div class="h-grid"><div class="card"><h3 style="margin-top:0">Calendrier du club</h3>${hCal()}</div>
<div class="h-col"><div class="card"><h3 style="margin-top:0">🎂 Anniversaires</h3>${bd.length?bd.slice(0,8).map(b=>`<div class="m" style="margin:4px 0;${b.left===0?'background:#F2C20033;border-radius:8px;padding:4px 6px':''}"><b>${E(b.name)}</b><span class="mu">${E(b.t)} · ${b.age} ans</span><span style="margin-left:auto;font-weight:700">${b.left===0?'Aujourd’hui !':b.left===1?'Demain':'Dans '+b.left+' j'}</span></div>`).join(''):`<p class="empty" style="padding:4px 0">Aucun anniversaire dans les 30 prochains jours. Renseigne la date de naissance dans la fiche de chaque joueur (Suivi Joueurs) pour les voir ici.</p>`}</div>
<div class="card"><h3 style="margin-top:0">Prochains matchs</h3>${up.length?up.slice(0,4).map(x=>matchRow(x.t,x.m,0,true).replace('class="card m"','class="m hm"')).join(''):`<p class="empty" style="padding:4px 0">Aucun match à venir.</p>`}</div></div></div>
<h3>Derniers résultats</h3>${last.length?last.map(x=>matchRow(x.t,x.m,0,false)).join(''):`<p class="empty">Les résultats apparaîtront ici dès que tu saisis un score.</p>`}
<h3>Les équipes</h3><div class="grid">${TEAMS.map(t=>{const s=summary(t);return `<a class="card" href="#${t.toLowerCase()}" style="text-decoration:none;color:inherit;border-top:4px solid ${TCOL[t]}"><h2>${t}</h2><div class="mu">${S[t].players.length} joueurs</div><div class="mu">${s.j} matchs, ${s.v}V ${s.n}N ${s.d}D</div></a>`}).join('')}</div></div>`}
function summary(t){let j=0,v=0,n=0,d=0,bp=0,bc=0;S[t].matches.filter(played).forEach(m=>{const a=+m.sf,b=+m.sa;j++;bp+=a;bc+=b;a>b?v++:a<b?d++:n++});return{j,v,n,d,bp,bc}}
function team(t){
 if(!SUBS.some(([k])=>k===sub))sub="dashboard";
 if(sub==="dashboard")return teamDashboard(t);
 const body=({ent:attendance,eff,stat,cod,cla,suivi,rec,med}[sub])(t);
 if(sub==="ent"||sub==="med"||sub==="rec")return body;
 const src=document.querySelector('.crest')?.src||'';document.documentElement.style.setProperty('--crest','url("'+src+'")');
 const lbl=SUBS.find(([k])=>k===sub)?.[1]||"",subt={stat:'Performances collectives et individuelles',suivi:'Suivi individuel des joueurs',eff:'Joueurs et staff'}[sub]||'Espace équipe';
 return `<div class="home"><div class="h-hero" style="border-left:8px solid ${TCOL[t]}"><img src="${src}" alt=""><div><h2>${t} · ${lbl}</h2><div class="h-date">${subt} · Saison 2026/2027</div></div></div><div style="margin-top:12px">${body}</div></div>`;
}
function teamDashboard(t){
 const src=document.querySelector('.crest')?.src||'';document.documentElement.style.setProperty('--crest','url("'+src+'")');
 const s=summary(t),M=S[t].matches,key=m=>m.date+(m.time||''),up=M.filter(m=>!played(m)&&m.date>=today).sort((a,b)=>key(a).localeCompare(key(b))).slice(0,3),pl=M.filter(played).sort((a,b)=>b.date.localeCompare(a.date)),last=pl.slice(0,3);
 const row=m=>matchRow(t,m,0,false).replace('class="card m"','class="m hm"');
 const top=k=>{const o={};M.forEach(m=>(m.goals||[]).forEach(g=>{if(g.side==='for'&&g[k])o[g[k]]=(o[g[k]]||0)+1}));const a=Object.entries(o).sort((x,y)=>y[1]-x[1]).slice(0,3);return a.length?a.map(([n,c])=>`<div class="m" style="margin:3px 0"><b>${E(n)}</b><span style="margin-left:auto;font-weight:700">${c}</span></div>`).join(''):'<p class="empty" style="padding:2px 0">Pas encore de données.</p>'};
 const nowD=new Date(today+'T12:00'),bd=bdays().filter(b=>b.t===t).map(b=>{let d=new Date(nowD.getFullYear(),b.m,b.d,12);if(d<nowD)d=new Date(nowD.getFullYear()+1,b.m,b.d,12);return {...b,age:d.getFullYear()-b.y,left:Math.round((d-nowD)/864e5)}}).filter(b=>b.left<=30).sort((a,b)=>a.left-b.left);
 const ses=(S[t].events||[]).filter(e=>e.type==='training'&&e.date>=today).sort((a,b)=>(a.date+(a.start||'')).localeCompare(b.date+(b.start||''))).slice(0,3);
 const form=pl.slice(0,5).map(m=>{const a=+m.sf,b=+m.sa;return `<span class="hf5 ${a>b?'fw':a<b?'fl':'fn'}">${a>b?'V':a<b?'D':'N'}</span>`}).join('');
 return `<div class="home"><div class="h-hero" style="border-left:8px solid ${TCOL[t]}"><img src="${src}" alt=""><div><h2>${t} · Tableau de bord</h2><div class="h-date">Espace équipe · Saison 2026/2027</div></div></div>
<div class="grid dash-stats" style="margin-top:12px"><div class="card"><div class="big">${S[t].players.length}</div><div class="mu">Joueurs dans l’effectif</div></div><div class="card"><div class="big">${s.j}</div><div class="mu">Matchs joués · <span class="w">${s.v}V</span> ${s.n}N <span class="l">${s.d}D</span></div></div><div class="card"><div class="big">${s.bp}<span class="mu" style="font-size:20px"> - ${s.bc}</span></div><div class="mu">Buts marqués - encaissés</div></div><div class="card"><div style="min-height:40px">${form||'<span class="mu">—</span>'}</div><div class="mu">Forme (5 derniers matchs)</div></div></div>
<div class="h-grid"><div class="card dash-calendar"><h3 style="margin-top:0">Calendrier de l’équipe</h3>${monthView(t)}</div>
<div class="h-col"><div class="card"><h3 style="margin-top:0">Prochains matchs</h3>${up.length?up.map(row).join(''):'<p class="empty" style="padding:4px 0">Aucun prochain match renseigné.</p>'}</div>
<div class="card"><h3 style="margin-top:0">Prochaines séances</h3>${ses.length?ses.map(e=>`<div class="m" style="margin:4px 0"><span class="d">${fd(e.date)}</span><b>${E(e.title)}</b><span class="mu" style="margin-left:auto">${E(e.start||'')}</span></div>`).join(''):'<p class="empty" style="padding:4px 0">Aucune séance à venir.</p>'}</div>
${injCard(t)}<div class="card"><h3 style="margin-top:0">🎂 Anniversaires</h3>${bd.length?bd.slice(0,5).map(b=>`<div class="m" style="margin:4px 0;${b.left===0?'background:#F2C20033;border-radius:8px;padding:4px 6px':''}"><b>${E(b.name)}</b><span class="mu">${b.age} ans</span><span style="margin-left:auto;font-weight:700">${b.left===0?'Aujourd’hui !':b.left===1?'Demain':'Dans '+b.left+' j'}</span></div>`).join(''):'<p class="empty" style="padding:4px 0">Aucun anniversaire dans les 30 jours.</p>'}</div></div></div>
<div class="h-grid" style="grid-template-columns:repeat(auto-fit,minmax(260px,1fr))"><div class="card"><h3 style="margin-top:0">Derniers résultats</h3>${last.length?last.map(row).join(''):'<p class="empty" style="padding:4px 0">Aucun résultat enregistré.</p>'}</div><div class="card"><h3 style="margin-top:0">Meilleurs buteurs</h3>${top('scorer')}</div><div class="card"><h3 style="margin-top:0">Meilleurs passeurs</h3>${top('assist')}</div></div></div>`;
}
const CATS=t=>t==='U18'?['U18','U17']:[t];
const pCat=(p,t)=>p.ageGroup||t;
const sessPlayers=(x,t)=>S[t].players.filter(p=>x.category===t||pCat(p,t)===x.category);
let presPeriod='season',presSearch='';
function attendancePres(t){
 const all=S[t].attendanceSessions||[],players=S[t].players||[];
 const cutoff=presPeriod==='4w'?addDays(ymd(new Date()),-27):presPeriod==='8w'?addDays(ymd(new Date()),-55):'';
 const sessions=all.filter(x=>!cutoff||x.date>=cutoff).sort((a,b)=>a.date.localeCompare(b.date));
 const eligible=(p)=>sessions.filter(x=>x.category===t||pCat(p,t)===x.category);
 const rowsAll=players.map(p=>{
  const ss=eligible(p),c={present:0,absent:0,excused:0,injured:0,pending:0},loads=[],rpes=[];let loadCount=0;
  ss.forEach(x=>{const v=x.status?.[p.name];if(c[v]!==undefined)c[v]++;else c.pending++;const r=x.rpe?.[p.name];if(r!==undefined&&r!==null&&r!==''){rpes.push(+r);if(+x.dur>0){loads.push(loadOf(x,p.name));loadCount++}}});
  const denominator=c.present+c.absent,rate=denominator?Math.round(c.present/denominator*100):null;
  const load=loads.reduce((a,b)=>a+b,0),avgRpe=rpes.length?rpes.reduce((a,b)=>a+b,0)/rpes.length:null;
  return {p,ss,c,denominator,rate,load,avgRpe,rpeCount:rpes.length,loads,loadCount};
 });
 const rows=rowsAll.filter(r=>!presSearch||r.p.name.toLowerCase().includes(presSearch.toLowerCase()));
 const totalSessions=sessions.length,allStatuses=rowsAll.reduce((n,r)=>n+r.denominator,0),allPresent=rowsAll.reduce((n,r)=>n+r.c.present,0),overall=allStatuses?Math.round(allPresent/allStatuses*100):null;
 const totalLoad=rowsAll.reduce((n,r)=>n+r.load,0);
 const totalRpe=rowsAll.reduce((n,r)=>n+r.rpeCount,0),avgRpe=rowsAll.reduce((n,r)=>n+(r.avgRpe===null?0:r.avgRpe*r.rpeCount),0);
 const rateColor=v=>v===null?'#9AA6B5':v>=85?'#2E8B57':v>=70?'#D49A16':'#D64545';
 const pct=r=>r.rate===null?'—':r.rate+'%';
 const fmt=n=>Math.round(n).toLocaleString('fr-FR');
 const periodLabel=presPeriod==='4w'?'4 dernières semaines':presPeriod==='8w'?'8 dernières semaines':'Depuis le début de saison';
 const table=rows.length?`<div class="tw pres-table-wrap"><table class="pres-table"><thead><tr><th>Joueur</th><th class="c">Séances suivies</th><th class="c">Présent</th><th class="c">Absent</th><th class="c">Excusé</th><th class="c">Blessé</th><th>Assiduité</th><th class="c">RPE moy.</th><th class="c">Charge totale</th><th class="c">Charge moy.</th></tr></thead><tbody>${rows.map(r=>`<tr><td><strong>${E(r.p.name)}</strong>${pCat(r.p,t)!==t?`<small class="pres-tag">${E(pCat(r.p,t))}</small>`:''}</td><td class="c">${r.ss.length-r.c.pending}/${r.ss.length}</td><td class="c pres-good">${r.c.present}</td><td class="c pres-bad">${r.c.absent}</td><td class="c">${r.c.excused}</td><td class="c">${r.c.injured}</td><td><div class="pres-rate"><strong>${pct(r)}</strong><span><i style="width:${r.rate===null?0:r.rate}%;background:${rateColor(r.rate)}"></i></span></div></td><td class="c">${r.avgRpe===null?'—':r.avgRpe.toFixed(1)+'/10'}</td><td class="c"><strong>${r.load?fmt(r.load)+' UA':'—'}</strong></td><td class="c">${r.loadCount?fmt(r.load/r.loadCount)+' UA':'—'}</td></tr>`).join('')}</tbody></table></div>`:`<div class="pres-empty"><strong>${players.length?'Aucun joueur ne correspond à la recherche.':'Aucun joueur dans cet effectif.'}</strong><p>${players.length?'Modifie le nom recherché pour afficher les résultats.':'Ajoute les joueurs dans l’onglet Effectif pour commencer le suivi.'}</p></div>`;
 return `<section class="pres-dashboard">
 <div class="pres-head"><div><div class="pres-eyebrow">PILOTAGE DE L’EFFECTIF</div><h2>Bilan des présences</h2><p>Assiduité et charge de travail individualisées · ${E(periodLabel)}</p></div><div class="pres-filter"><label for="presPeriod">Période</label><select id="presPeriod" onchange="presPeriod=this.value;render()"><option value="season" ${presPeriod==='season'?'selected':''}>Toute la saison</option><option value="8w" ${presPeriod==='8w'?'selected':''}>8 dernières semaines</option><option value="4w" ${presPeriod==='4w'?'selected':''}>4 dernières semaines</option></select></div></div>
 <div class="pres-kpis"><div class="pres-kpi"><span class="pres-kpi-icon">◷</span><div><strong>${totalSessions}</strong><small>Séances enregistrées</small></div></div><div class="pres-kpi"><span class="pres-kpi-icon">%</span><div><strong>${overall===null?'—':overall+'%'}</strong><small>Assiduité collective</small></div></div><div class="pres-kpi"><span class="pres-kpi-icon">↗</span><div><strong>${fmt(totalLoad)} <small>UA</small></strong><small>Charge cumulée de l’effectif</small></div></div><div class="pres-kpi"><span class="pres-kpi-icon">R</span><div><strong>${totalRpe? (avgRpe/totalRpe).toFixed(1)+'/10':'—'}</strong><small>RPE moyenne renseignée</small></div></div></div>
 <div class="pres-panel"><div class="pres-panel-head"><div><h3>Suivi individuel</h3><p>Une ligne par joueur · charge = RPE × durée de séance</p></div><input class="pres-search" type="search" placeholder="Rechercher un joueur…" value="${E(presSearch)}" onchange="presSearch=this.value;render()"></div>
 ${table}<div class="pres-legend"><span><i style="background:#2E8B57"></i> Présence</span><span><i style="background:#D64545"></i> Absence</span><span><i style="background:#D49A16"></i> Assiduité intermédiaire</span><span class="pres-note">Excusés et blessés exclus du calcul d’assiduité. Les statuts non renseignés ne sont pas comptabilisés.</span></div></div>
 <div class="pres-foot"><strong>Lecture des indicateurs</strong><span>Assiduité = présents ÷ (présents + absents).</span><span>Charge individuelle = somme des RPE × durée, en unités arbitraires (UA).</span><span>Charge moyenne = charge cumulée ÷ nombre de séances avec une RPE et une durée exploitables.</span></div>
 </section>`;
}
function attAdd(t,cats,d){return `<div class="card"><h3>Ajouter une séance</h3><div class="add"><input id="attDate" type="date" value="${d||ymd(new Date())}" aria-label="Date de la séance">${cats.length>1?`<select id="attCat" aria-label="Catégorie">${cats.map(c=>`<option value="${c}">Séance ${c}</option>`).join('')}</select>`:`<input id="attCat" type="hidden" value="${t}">`}<input id="attTitle" placeholder="Intitulé (facultatif)" aria-label="Intitulé"><input id="attStart" type="time" aria-label="Heure de début"><input id="attEnd" type="time" aria-label="Heure de fin"><input id="attPlace" placeholder="Lieu" aria-label="Lieu"><button class="b" onclick="addAttendance('${t}')">Créer la séance</button></div>${convocBox(t,'as',[],true)}<p class="mu">La séance est ajoutée au calendrier de l’équipe.</p></div>`}
function attPlayerSel(t,x,p){return `<label style="min-width:220px;flex:1">${E(p.name)}${pCat(p,t)!==t?` (${E(pCat(p,t))})`:''}<select data-n="${E(p.name)}" onchange="setAttendance('${t}','${x.id}',this.dataset.n,this.value)"><option value="" ${!x.status?.[p.name]?'selected':''}>À renseigner</option>${[['present','Présent'],['absent','Absent'],['excused','Excusé'],['injured','Blessé']].map(([k,l])=>`<option value="${k}" ${x.status?.[p.name]===k?'selected':''}>${l}</option>`).join('')}</select></label>`}
function attHistory(t,sessions){
 return `<h3>Historique des séances</h3>`+(sessions.length?sessions.slice().reverse().map(x=>{
  const all=sessPlayers(x,t),conv=Array.isArray(x.convoked)&&x.convoked.length?x.convoked:null,
   inC=conv?all.filter(p=>conv.includes(p.name)):all,out=conv?all.filter(p=>!conv.includes(p.name)):[],
   evt=x.ek?(S[t].events||[]).find(e=>(e.seriesId||e.id)+'|'+e.date===x.ek):null,
   info=[x.title,(x.start?x.start+(x.end?'–'+x.end:''):''),x.place].filter(Boolean).map(E).join(' · ');
  return `<div class="card"><div class="m"><b>${fd(x.date)}</b><span class="o">Séance ${x.category}${info?` · ${info}`:''}${conv?`<div class="mu">${inC.length} joueur${inC.length>1?'s':''} convoqué${inC.length>1?'s':''}</div>`:''}</span>${evt?`<button class="b secondary" onclick="editTeamEvent('${t}','${evt.id}')">Modifier la séance</button>`:''}<button class="x" aria-label="Supprimer la séance" onclick="deleteAttendance('${t}','${x.id}')">×</button></div><div class="add">${inC.map(p=>attPlayerSel(t,x,p)).join('')}</div>${out.length?`<details style="margin-top:10px"><summary class="mu" style="cursor:pointer">Non convoqués (${out.length})</summary><div class="add">${out.map(p=>attPlayerSel(t,x,p)).join('')}</div></details>`:''}</div>`}).join(''):`<p class="empty">Aucune séance enregistrée.</p>`);
}
function convocBox(t,pfx,sel,collapsed){
 const P=S[t].players||[],set=new Set(sel||[]);
 if(!P.length)return `<p class="mu">Ajoute d’abord les joueurs dans l’onglet Effectif pour pouvoir les convoquer.</p>`;
 const inner=`<div class="add" style="margin-top:6px"><button type="button" class="b secondary" onclick="convocAll('${pfx}',true)">Tout sélectionner</button><button type="button" class="b secondary" onclick="convocAll('${pfx}',false)">Tout désélectionner</button></div><div class="event-days">${P.map(p=>`<label><input type="checkbox" name="${pfx}Conv" value="${E(p.name)}" ${set.has(p.name)?'checked':''} onchange="updateConvocCount('${pfx}')">${E(p.name)}${pCat(p,t)!==t?` (${E(pCat(p,t))})`:''}</label>`).join('')}</div>`;
 return collapsed?`<details style="margin-top:10px"><summary style="cursor:pointer"><b>Convocation des joueurs</b> <span id="${pfx}ConvCount" class="mu"></span></summary>${inner}</details>`:`<div style="margin-top:14px"><div class="m"><b>Convocation des joueurs</b><span id="${pfx}ConvCount" class="mu"></span></div>${inner}</div>`}
function readConvoc(pfx){return [...document.querySelectorAll(`input[name="${pfx}Conv"]:checked`)].map(x=>x.value)}
function newLineup(names){return names.length?{formation:'4-3-3',called:[...names],starters:{},bench:[]}:undefined}
function convocHtml(t,old){return convocBox(t,'ev',old?.convoked,false)+`<p class="mu">Pour un entraînement, la séance et les joueurs convoqués sont créés ou mis à jour dans l’onglet Entraînement. Pour une série répétée, la convocation s’applique à toutes les dates.</p>`}
function convocAll(pfx,on){document.querySelectorAll(`input[name="${pfx}Conv"]`).forEach(x=>x.checked=on);updateConvocCount(pfx)}
function updateConvocCount(pfx){const el=document.getElementById(pfx+'ConvCount');if(!el)return;const n=document.querySelectorAll(`input[name="${pfx}Conv"]:checked`).length,tot=document.querySelectorAll(`input[name="${pfx}Conv"]`).length;el.textContent=n+' / '+tot+' convoqué'+(n>1?'s':'')}
function syncTrainingSessions(t){
 S[t].attendanceSessions=S[t].attendanceSessions||[];
 const keys=new Set();
 (S[t].events||[]).filter(e=>e.type==='training'&&(e.session||(e.convoked||[]).length)).forEach(e=>{
  const k=(e.seriesId||e.id)+'|'+e.date;keys.add(k);
  let x=S[t].attendanceSessions.find(a=>a.ek===k);
  if(!x){x={id:'att-'+Date.now()+'-'+Math.random().toString(36).slice(2,6),date:e.date,category:e.category||t,status:{},ek:k};S[t].attendanceSessions.push(x)}
  x.date=e.date;x.title=e.title;x.start=e.start||'';x.end=e.end||'';x.place=e.place||'';x.category=e.category||x.category||t;x.convoked=[...(e.convoked||[])]});
 S[t].attendanceSessions=S[t].attendanceSessions.filter(a=>{
  if(!a.ek||keys.has(a.ek))return true;
  if(Object.keys(a.status||{}).length||Object.keys(a.rpe||{}).length||a.dur){delete a.ek;delete a.convoked;return true}
  return false});
 S[t].attendanceSessions.sort((a,b)=>a.date.localeCompare(b.date))}
function addAttendance(t){const date=$("attDate"),category=$("attCat");if(!date)return;entDate=date;
 S[t].events=S[t].events||[];
 S[t].events.push({id:'evt_'+Date.now()+'_0_'+Math.random().toString(36).slice(2,6),seriesId:'series_'+Date.now(),title:$("attTitle").trim()||('Séance '+category),date,type:'training',place:$("attPlace").trim(),start:$("attStart"),end:$("attEnd"),rpe:null,notes:'',repeat:'none',repeatMode:'none',weekdays:[],weeks:4,until:'',convoked:readConvoc('as'),session:true,category,occurrence:0});
 syncTrainingSessions(t);save();render()}
function setAttendance(t,id,name,status){const x=S[t].attendanceSessions.find(x=>x.id===id);if(x){x.status=x.status||{};if(status)x.status[name]=status;else delete x.status[name];save();render()}}
async function deleteAttendance(t,id){const x=S[t].attendanceSessions.find(a=>a.id===id);if(!x)return;
 if(x.ek&&!await askConfirm('Cette séance est liée à un événement du calendrier : il sera supprimé aussi.'))return;
 if(x.ek)S[t].events=(S[t].events||[]).filter(e=>(e.seriesId||e.id)+'|'+e.date!==x.ek);
 S[t].attendanceSessions=S[t].attendanceSessions.filter(a=>a.id!==id);save();render()}
let entView='day',rpeWeek='';
const ymd=d=>d.getFullYear()+'-'+String(d.getMonth()+1).padStart(2,'0')+'-'+String(d.getDate()).padStart(2,'0');
const addDays=(s,n)=>{const d=new Date(s+'T12:00');d.setDate(d.getDate()+n);return ymd(d)};
const monOf=s=>addDays(s,-((new Date(s+'T12:00').getDay()+6)%7));
const fdm=s=>s.slice(8)+'/'+s.slice(5,7);
let entDate=ymd(new Date());
const ENT_TABS=[['day','Jour'],['week','Semaine'],['month','Mois'],['rpe','Charge RPE'],['pres','Bilan présences']],SG=[['present','Présent'],['absent','Absent'],['excused','Excusé'],['injured','Blessé']];
function entGo(ds,v){entDate=ds;if(v)entView=v;render()}
function entNav(d){if(entView==='month'){const x=new Date(entDate+'T12:00');x.setDate(1);x.setMonth(x.getMonth()+d);entDate=ymd(x)}else entDate=addDays(entDate,entView==='week'?7*d:d);render()}
function entToday(){entDate=ymd(new Date());render()}
const keepY=f=>{const y=window.scrollY;f();render();window.scrollTo(0,y)};
function setAtt(t,id,name,v){const x=S[t].attendanceSessions.find(a=>a.id===id);if(!x)return;x.status=x.status||{};if(x.status[name]===v)delete x.status[name];else x.status[name]=v;save();keepY(()=>{})}
function allPresent(t,id){const x=S[t].attendanceSessions.find(a=>a.id===id);if(!x)return;x.status=x.status||{};entPlayers(t,x).forEach(p=>{if(!x.status[p.name])x.status[p.name]='present'});save();keepY(()=>{})}
const entPlayers=(t,x)=>{const all=sessPlayers(x,t),c=Array.isArray(x.convoked)&&x.convoked.length?x.convoked:null;return c?all.filter(p=>c.includes(p.name)):all};
const sessStats=(t,x)=>{const pl=entPlayers(t,x),c={present:0,absent:0,excused:0,injured:0};pl.forEach(p=>{const v=x.status?.[p.name];if(c[v]!==undefined)c[v]++});c.n=pl.length;c.done=c.present+c.absent+c.excused+c.injured;return c};
const sessTitle=x=>x.title||('Séance '+x.category);
const presPct=(t,list)=>{let p=0,d=0;list.forEach(x=>{const s=sessStats(t,x);p+=s.present;d+=s.done});return d?Math.round(p/d*100)+' %':'—'};
function dayItems(t,ds){const o=[],ss=(S[t].attendanceSessions||[]).filter(x=>x.date===ds);ss.forEach(x=>o.push({k:'sess',time:x.start||'',title:sessTitle(x),x}));const keys=new Set(ss.map(x=>x.ek).filter(Boolean));(S[t].events||[]).filter(e=>e.date===ds&&!keys.has((e.seriesId||e.id)+'|'+e.date)).forEach(e=>o.push({k:'ev',time:e.start||'',title:e.title,e}));S[t].matches.forEach((m,i)=>{if(m.date===ds)o.push({k:'match',time:m.time||'',title:(m.home?'vs ':'@ ')+m.opp,m,i})});return o.sort((a,b)=>a.time.localeCompare(b.time))}
const ENC={sess:'#2E8B57',ev:'#8A97AB',match:'#244f9d'};
function entNavBar(label){return `<div class="ent-nav"><button class="pm" aria-label="Précédent" onclick="entNav(-1)">‹</button><h3>${label}</h3><button class="pm" aria-label="Suivant" onclick="entNav(1)">›</button><button class="b" onclick="entToday()">Aujourd’hui</button></div>`}
function entAddBox(t,ds){return `<details class="card ent-add"><summary><b>＋ Nouvelle séance</b></summary>${attAdd(t,CATS(t),ds)}</details>`}
function entSessCard(t,x){
 const st=sessStats(t,x),pl=entPlayers(t,x),R=x.rpe||{},pct=st.n?Math.round(st.present/st.n*100):0,col=v=>v<=3?'#2E8B57':v<=5?'#C9A400':v<=7?'#E07B24':'#D64545';
 const info=[x.start?x.start+(x.end?'–'+x.end:''):'',x.place].filter(Boolean).map(E).join(' · '),evt=x.ek?(S[t].events||[]).find(e=>(e.seriesId||e.id)+'|'+e.date===x.ek):null;
 return `<div class="card ent-sess"><div class="ent-sh">${x.start?`<span class="ent-time">${E(x.start)}</span>`:''}<div style="flex:1;min-width:180px"><h3>${E(sessTitle(x))}</h3><div class="mu">Séance ${E(x.category)}${info?' · '+info:''}</div></div><label class="mu">Durée <input class="n" type="number" min="0" max="300" placeholder="min" value="${x.dur||''}" onchange="setDur('${t}','${x.id}',this.value)"> min</label><button class="b" onclick="allPresent('${t}','${x.id}')">Tout le monde présent</button>${evt?`<button class="b" onclick="editTeamEvent('${t}','${evt.id}')">Modifier</button>`:''}<button class="x" style="color:#fff" aria-label="Supprimer la séance" onclick="deleteAttendance('${t}','${x.id}')">×</button></div>
<div class="ent-kp"><span class="present">${st.present}/${st.n} présents</span><span class="absent">${st.absent} absents</span><span class="excused">${st.excused} excusés</span><span class="injured">${st.injured} blessés</span><span>${st.n-st.done} à renseigner</span></div><div class="ent-bar"><i style="width:${pct}%"></i></div>
<div class="ent-pls">${pl.map(p=>{const v=x.status?.[p.name],ok=!['absent','excused','injured'].includes(v);return `<div class="ent-pl"><span class="ent-n">${E(p.name)}</span><span class="sgs">${SG.map(([k,l])=>`<button type="button" class="sg ${v===k?'on '+k:''}" title="${l}" aria-label="${l}" data-n="${E(p.name)}" onclick="setAtt('${t}','${x.id}',this.dataset.n,'${k}')">${l[0]}</button>`).join('')}</span>${ok?`<select title="RPE (effort ressenti, 1 à 10)" data-n="${E(p.name)}" onchange="setRpe('${t}','${x.id}',this.dataset.n,this.value)" ${R[p.name]?`style="background:${col(R[p.name])};color:#fff"`:''}><option value="">RPE</option>${[1,2,3,4,5,6,7,8,9,10].map(n=>`<option value="${n}" ${R[p.name]===n?'selected':''}>${n}</option>`).join('')}</select>`:''}</div>`}).join('')}</div><p class="mu" style="margin:0;padding:0 16px 12px;font-size:13px">P = présent · A = absent · E = excusé · B = blessé. Re-cliquer sur un statut l’annule.</p></div>`}
function entDay(t){const its=dayItems(t,entDate),ss=its.filter(i=>i.k==='sess'),oth=its.filter(i=>i.k!=='sess');
 return entNavBar(new Date(entDate+'T12:00').toLocaleDateString('fr-FR',{weekday:'long',day:'numeric',month:'long',year:'numeric'}))+(ss.length?ss.map(i=>entSessCard(t,i.x)).join(''):`<div class="card empty">Aucune séance ce jour-là. Crée-en une ci-dessous.</div>`)+(oth.length?`<div class="card"><h3 style="margin-top:0">Autres événements du jour</h3>${oth.map(i=>`<div class="m" style="margin:4px 0"><span class="d">${E(i.time||'—')}</span><span class="o"><b>${E(i.title)}</b>${i.k==='match'?' · match':''}</span>${i.k==='match'?`<button class="b" onclick="openMatchFromCal('${t}',${i.i})">Ouvrir le match</button>`:i.e?`<button class="b" onclick="editTeamEvent('${t}','${i.e.id}')">Modifier</button>`:''}</div>`).join('')}</div>`:'')+entAddBox(t,entDate)}
function entChip(t,ds,i){const c=ENC[i.k],s=i.k==='sess'?sessStats(t,i.x):null;return `<button type="button" class="ec" style="background:${c}" onclick="entGo('${ds}','day')">${E(i.time)} ${E(i.title)}${s?`<small>${s.present}/${s.n} présents</small>`:''}</button>`}
function entKpis(t,list,extra){return `<div class="grid dash-stats" style="margin-bottom:12px"><div class="card"><div class="big">${list.length}</div><div class="mu">Séances</div></div><div class="card"><div class="big">${presPct(t,list)}</div><div class="mu">Présence moyenne</div></div>${extra}</div>`}
function entWeek(t){const mon=monOf(entDate),days=[...Array(7)].map((_,i)=>addDays(mon,i)),A=(S[t].attendanceSessions||[]).filter(x=>x.date>=mon&&x.date<=days[6]),L=Object.values(weekLoads(t,mon)),mt=days.reduce((n,d)=>n+S[t].matches.filter(m=>m.date===d).length,0);
 return entNavBar(`Semaine du ${fdm(mon)} au ${fdm(days[6])}`)+entKpis(t,A,`<div class="card"><div class="big">${L.length?Math.round(L.reduce((a,b)=>a+b,0)/L.length):'—'}</div><div class="mu">Charge moyenne (UA / joueur)</div></div><div class="card"><div class="big">${mt}</div><div class="mu">Match${mt>1?'s':''} cette semaine</div></div>`)+`<div class="ent-week">${days.map(ds=>{const it=dayItems(t,ds);return `<div class="ent-day${ds===today?' tdy':''}"><div class="ent-dh" onclick="entGo('${ds}','day')"><span>${new Date(ds+'T12:00').toLocaleDateString('fr-FR',{weekday:'short'})}</span><span class="mu">${fdm(ds)}</span></div>${it.length?it.map(i=>entChip(t,ds,i)).join(''):'<div class="mu" style="margin-top:8px;font-size:13px">Repos</div>'}</div>`}).join('')}</div>`+entAddBox(t,entDate)}
function entMonth(t){const d0=new Date(entDate+'T12:00'),y=d0.getFullYear(),mo=d0.getMonth(),p=x=>String(x).padStart(2,'0'),off=(new Date(y,mo,1).getDay()+6)%7,n=new Date(y,mo+1,0).getDate(),cells=Math.ceil((off+n)/7)*7,pre=`${y}-${p(mo+1)}`,A=(S[t].attendanceSessions||[]).filter(x=>x.date.startsWith(pre)),days=new Set(A.map(x=>x.date)).size,mt=S[t].matches.filter(m=>m.date.startsWith(pre)).length;
 let g=['lun.','mar.','mer.','jeu.','ven.','sam.','dim.'].map(d=>`<div class="dh">${d}</div>`).join('');
 for(let k=0;k<cells;k++){const dn=k-off+1;if(dn<1||dn>n){g+='<div class="dc out"></div>';continue}const ds=`${pre}-${p(dn)}`,it=dayItems(t,ds);g+=`<div class="dc${ds===today?' hto':''}" onclick="entGo('${ds}','day')"><span class="dn ${ds===today?'td':''}">${dn}</span>${it.slice(0,3).map(i=>`<span class="hc" style="background:${ENC[i.k]}">${E(i.time)} ${E(i.title)}</span>`).join('')}${it.length>3?`<span class="mu" style="font-size:11px">+${it.length-3}</span>`:''}</div>`}
 return entNavBar(`${MOIS[mo]} ${y}`)+entKpis(t,A,`<div class="card"><div class="big">${days}</div><div class="mu">Jours d’entraînement</div></div><div class="card"><div class="big">${mt}</div><div class="mu">Match${mt>1?'s':''} dans le mois</div></div>`)+`<div class="card"><div class="mg">${g}</div><p class="mu" style="margin:8px 0 0;font-size:13px"><span style="color:${ENC.sess}">●</span> Séance · <span style="color:${ENC.match}">●</span> Match · <span style="color:${ENC.ev}">●</span> Autre événement. Cliquer sur un jour ouvre sa séance.</p></div>`+entAddBox(t,entDate)}
function attendance(t){
 const src=document.querySelector('.crest')?.src||'';document.documentElement.style.setProperty('--crest','url("'+src+'")');
 if(!ENT_TABS.some(([k])=>k===entView))entView='day';
 const body=entView==='day'?entDay(t):entView==='week'?entWeek(t):entView==='month'?entMonth(t):entView==='rpe'?rpeWeekView(t):attendancePres(t);
 return `<div class="home"><div class="h-hero" style="border-left:8px solid ${TCOL[t]}"><img src="${src}" alt=""><div><h2>${t} · Entraînement</h2><div class="h-date">Séances, présences et charge</div></div></div><div class="ent-tabs">${ENT_TABS.map(([k,l])=>`<button class="${entView===k?'on':''}" onclick="entSetView('${k}')">${l}</button>`).join('')}</div>${body}</div>`}
function entSetView(v){entView=v;render()}
function rpeNav(d){rpeWeek=addDays(rpeWeek||monOf(ymd(new Date())),7*d);render()}
function rpeNow(){rpeWeek=monOf(ymd(new Date()));render()}
function setRpe(t,id,name,v){const x=S[t].attendanceSessions.find(x=>x.id===id);if(!x)return;x.rpe=x.rpe||{};if(v)x.rpe[name]=+v;else delete x.rpe[name];save();const y=window.scrollY;render();window.scrollTo(0,y)}
function setDur(t,id,v){const x=S[t].attendanceSessions.find(x=>x.id===id);if(!x)return;v=Math.max(0,Math.min(300,Math.round(+v||0)));if(v)x.dur=v;else delete x.dur;save();const y=window.scrollY;render();window.scrollTo(0,y)}
const loadOf=(x,n)=>x.dur&&x.rpe&&x.rpe[n]?x.rpe[n]*x.dur:0;
function weekLoads(t,mon){const sun=addDays(mon,6),o={};(S[t].attendanceSessions||[]).filter(x=>x.date>=mon&&x.date<=sun).forEach(x=>S[t].players.forEach(p=>{const l=loadOf(x,p.name);if(l)o[p.name]=(o[p.name]||0)+l}));return o}
function rpeWeekView(t){
 const mon=rpeWeek||(rpeWeek=monOf(ymd(new Date()))),sun=addDays(mon,6);
 const col=v=>v<=3?'#2E8B57':v<=5?'#C9A400':v<=7?'#E07B24':'#D64545';
 const head=`<div class="cn"><h3>Semaine du ${fdm(mon)} au ${fdm(sun)}</h3><button class="pm" aria-label="Semaine précédente" onclick="rpeNav(-1)">‹</button><button class="b" onclick="rpeNow()">Cette semaine</button><button class="pm" aria-label="Semaine suivante" onclick="rpeNav(1)">›</button></div><p class="mu">RPE = effort ressenti par le joueur, de 1 (très facile) à 10 (maximal), demandé après la séance. Charge = RPE × durée en minutes, en unités arbitraires (UA).</p>`;
 const ss=(S[t].attendanceSessions||[]).filter(x=>x.date>=mon&&x.date<=sun).sort((a,b)=>a.date.localeCompare(b.date));
 if(!ss.length)return head+`<p class="empty">Aucune séance cette semaine. Crée-la dans l’onglet Présences.</p>`;
 const cur=weekLoads(t,mon),prev=weekLoads(t,addDays(mon,-7)),names=Object.keys(cur).sort((a,b)=>cur[b]-cur[a]),mx=Math.max(1,...names.map(n=>cur[n]));
 const tot=names.reduce((n,k)=>n+cur[k],0);
 const summary=`<div class="card"><h3 style="margin-top:0">Charge de la semaine</h3>`+(names.length?`<p class="mu">Moyenne de l’effectif : ${Math.round(tot/names.length)} UA par joueur. La variation compare à la semaine précédente ; elle passe en orange à partir de +30 %.</p><div class="rpe-row load"><span class="mu">Joueur</span><span></span><span class="mu">UA</span><span class="mu">vs S-1</span></div>`+names.map(n=>{const pv=prev[n],d=pv?Math.round((cur[n]-pv)/pv*100):null;return `<div class="rpe-row load"><span>${E(n)}</span><div class="rpe-track"><div class="rpe-fill" style="width:${cur[n]/mx*100}%;background:var(--ac)"></div></div><b>${cur[n]}</b><span style="font-weight:700;color:${d!==null&&d>=30?'#E07B24':'var(--mu)'}">${d===null?'—':(d>0?'+':'')+d+' %'}</span></div>`}).join(''):`<p class="empty">Renseigne la durée et les RPE d’au moins une séance pour voir la charge.</p>`)+`</div>`;
 return head+summary+ss.map(x=>{
  const pl=sessPlayers(x,t);
  const R=x.rpe||{},rated=pl.filter(p=>R[p.name]).sort((a,b)=>R[b.name]-R[a.name]);
  const eligible=pl.filter(p=>!['absent','excused','injured'].includes(x.status?.[p.name]));
  const avg=rated.length?(rated.reduce((n,p)=>n+R[p.name],0)/rated.length):0;
  const chart=rated.length?rated.map(p=>`<div class="rpe-row s4"><span>${E(p.name)}</span><div class="rpe-track"><div class="rpe-fill" style="width:${R[p.name]*10}%;background:${col(R[p.name])}"></div></div><b>${R[p.name]}</b><span class="mu">${x.dur?loadOf(x,p.name)+' UA':''}</span></div>`).join(''):`<p class="empty">Aucun RPE saisi pour cette séance.</p>`;
  const inputs=eligible.map(p=>`<label style="min-width:200px;flex:1">${E(p.name)}<select data-n="${E(p.name)}" onchange="setRpe('${t}','${x.id}',this.dataset.n,this.value)"><option value="">—</option>${[1,2,3,4,5,6,7,8,9,10].map(n=>`<option value="${n}" ${R[p.name]===n?'selected':''}>${n}</option>`).join('')}</select></label>`).join('');
  const lo=rated.map(p=>loadOf(x,p.name)).filter(Boolean),lavg=lo.length?Math.round(lo.reduce((a,b)=>a+b,0)/lo.length):0;
  return `<div class="card"><div class="m"><b>${fd(x.date)}</b><span class="o">Séance ${x.category}</span><label class="mu">Durée <input class="n" type="number" min="0" max="300" inputmode="numeric" placeholder="min" value="${x.dur||''}" onchange="setDur('${t}','${x.id}',this.value)"> min</label><span class="mu">${rated.length}/${eligible.length} RPE saisis</span>${rated.length?`<span class="t" style="background:${col(avg)};color:#fff">RPE moy. ${avg.toFixed(1).replace('.',',')}</span>`:''}${lavg?`<span class="t">${lavg} UA moy.</span>`:''}</div>${x.dur?'':`<p class="mu" style="margin:6px 0 0">Indique la durée de la séance pour calculer la charge.</p>`}${chart}<details style="margin-top:10px"><summary><b>Saisir les RPE</b></summary><div class="add">${inputs||'<span class="mu">Tous les joueurs sont absents, excusés ou blessés.</span>'}</div></details></div>`}).join('');
}
function eff(t){const P=S[t].players;setTimeout(()=>loadPlayerAccounts(t),0);
 return `<div class="tw"><table><tr><th class="c">N°</th><th>Nom</th><th>Poste</th><th></th></tr>`+P.map((p,i)=>`<tr><td class="c">${E(p.n)}</td><td>${E(p.name)}</td><td>${E(p.pos)}</td><td><button class="x" aria-label="Supprimer" onclick="del('${t}','players',${i})">×</button></td></tr>`).join("")+`</table></div>`+(P.length?"":`<p class="empty">Aucun joueur pour l’instant.</p>`)
 +`<div class="add"><input id="pn" class="n" placeholder="N°"><input id="pm" placeholder="Nom du joueur"><select id="pp">${POS.map(x=>`<option>${x}</option>`).join("")}</select><button class="b" onclick="addP('${t}')">Ajouter le joueur</button></div>`
 +`<section class="card player-account-panel"><h3 style="margin-top:0">Comptes joueurs</h3><p class="mu">Crée et gère les accès personnels des joueurs de ${E(t)}. Le mot de passe provisoire ne sera affiché qu’au moment de sa création ou de sa réinitialisation.</p><div id="playerAccounts_${t}" class="account-status">Chargement des comptes…</div></section>`}
let playerAccountRows={};
async function loadPlayerAccounts(t){const box=document.getElementById('playerAccounts_'+t);if(!box)return;if(!sb||!cUser){box.textContent='Connecte-toi à ton espace éducateur pour gérer les comptes.';return}
 box.textContent='Chargement des comptes…';const {data,error}=await sb.from('players').select('id,team,name,username,auth_user_id,active,must_change_password').eq('team',t).order('name');
 if(error){console.error('Comptes joueurs',error);box.textContent='Lecture des comptes impossible : '+error.message;return}
 playerAccountRows[t]=data||[];const byName=new Map((data||[]).map(x=>[String(x.name||'').trim().toLocaleLowerCase('fr'),x]));
 const rows=(S[t].players||[]).map(p=>{const r=byName.get(String(p.name||'').trim().toLocaleLowerCase('fr'));if(!r)return `<tr><td>${E(p.name)}</td><td colspan="3" class="account-state off">Fiche absente de la base</td></tr>`;
 const has=!!r.auth_user_id,active=r.active!==false;const state=!has?'Aucun compte':active?'Actif':'Désactivé';const actions=!has?`<button class="b" onclick="managePlayerAccount('${t}','${r.id}','create')">Créer le compte</button>`:active?`<button class="bk-btn" onclick="managePlayerAccount('${t}','${r.id}','reset_password')">Réinitialiser le mot de passe</button><button class="bk-btn" onclick="managePlayerAccount('${t}','${r.id}','disable')">Désactiver</button>`:`<button class="bk-btn" onclick="managePlayerAccount('${t}','${r.id}','enable')">Réactiver</button><button class="bk-btn" onclick="managePlayerAccount('${t}','${r.id}','reset_password')">Réinitialiser le mot de passe</button>`;
 return `<tr><td><b>${E(p.name)}</b><div class="mu">${E(r.username||'Identifiant à générer')}</div></td><td><span class="account-state ${has&&active?'ok':'off'}">${state}</span></td><td>${r.must_change_password?'Mot de passe provisoire à changer':has?'Mot de passe personnel':'—'}</td><td><div class="account-actions">${actions}</div></td></tr>`}).join('');
 box.innerHTML=`<div class="tw"><table style="min-width:650px"><thead><tr><th>Joueur / identifiant</th><th>État</th><th>Mot de passe</th><th>Actions</th></tr></thead><tbody>${rows||'<tr><td colspan="4">Aucun joueur dans cette équipe.</td></tr>'}</tbody></table></div><p class="mu" style="margin-top:8px">${data.length} fiche(s) joueur(s) trouvée(s) dans Supabase.</p>`;
}
async function managePlayerAccount(team,playerId,action){
 if(!sb||!cUser){toast('Connexion éducateur requise.','err');return}
 const labels={create:'Créer le compte',reset_password:'Réinitialiser le mot de passe',disable:'Désactiver le compte',enable:'Réactiver le compte'};
 if(!confirm(labels[action]+' pour ce joueur ?'))return;

 const btns=[...document.querySelectorAll('#playerAccounts_'+team+' button')];
 btns.forEach(b=>b.disabled=true);

 try{
  const {data,error}=await sb.functions.invoke('player-account',{body:{action,player_id:playerId}});
  if(error){
   console.error('player-account — erreur complète :',error);
   let detail=error.message||'Erreur inconnue';
   // Le corps JSON renvoyé par l'Edge Function est souvent dans error.context.
   if(error.context && typeof error.context.clone==='function'){
    try{
     const payload=await error.context.clone().json();
     detail=payload.error||payload.message||payload.msg||detail;
    }catch(parseError){
     console.warn('Impossible de lire le détail de la réponse Edge Function :',parseError);
    }
   }
   toast('Échec '+labels[action].toLowerCase()+' : '+detail,'err',12000);
   return;
  }
  if(data?.error){
   console.error('player-account — erreur serveur :',data.error);
   toast('Échec '+labels[action].toLowerCase()+' : '+data.error,'err',12000);
   return;
  }
  if(action==='create'||action==='reset_password'){
   const username=data.username||'—',password=data.temporary_password||'—';
   alert('Identifiant joueur : '+username+'\nMot de passe provisoire : '+password+'\n\nCommunique ces identifiants au joueur de manière privée. Le mot de passe ne sera plus affiché ensuite.');
  }
  toast(action==='create'?'Compte joueur créé.':action==='reset_password'?'Mot de passe réinitialisé.':action==='disable'?'Compte désactivé.':'Compte réactivé.','ok');
  await loadPlayerAccounts(team);
 }catch(err){
  console.error('player-account — exception inattendue :',err);
  toast('Erreur lors de l’appel à player-account : '+(err?.message||String(err)),'err',12000);
 }finally{
  btns.forEach(b=>b.disabled=false);
 }
}
function addP(t){if(!$("pm").trim())return;S[t].players.push({n:$("pn"),name:$("pm").trim(),pos:$("pp"),mj:0,b:0,pd:0,ja:0,ro:0});save();render()}
function del(t,k,i){S[t][k].splice(i,1);save();render()}
function set(t,k,i,f,v,num){S[t][k][i][f]=num?Math.max(0,+v||0):v;save();render()}
function statJoueurs(t){const s=summary(t),P=S[t].players;
 return `<div class="grid"><div class="card"><div class="big">${s.j}</div><div class="mu">matchs joués</div></div><div class="card"><div class="big">${s.v}V ${s.n}N ${s.d}D</div><div class="mu">bilan</div></div><div class="card"><div class="big">${s.bp}-${s.bc}</div><div class="mu">buts pour et contre</div></div></div>`
 +`<h3>Joueurs</h3>`+(P.length?`<div class="tw"><table><tr><th>Joueur</th><th class="c">Matchs</th><th class="c">Buts</th><th class="c">Passes déc.</th><th class="c">Jaunes</th><th class="c">Rouges</th><th class="c" title="Calculé à partir de l’onglet Buts des fiches match">Buts (fiches)</th><th class="c" title="Calculé à partir de l’onglet Buts des fiches match">Passes D. (fiches)</th><th class="c" title="Calculé à partir du bilan des fiches match">Minutes (fiches)</th></tr>`+P.map((p,i)=>`<tr><td>${E(p.n?p.n+" ":"")}${E(p.name)}</td>`+[["mj"],["b"],["pd"],["ja"],["ro"]].map(([f])=>`<td class="c"><input class="n" type="number" min="0" value="${p[f]}" onchange="set('${t}','players',${i},'${f}',this.value,1)"></td>`).join("")+`<td class="c">${S[t].matches.filter(played).reduce((n,m)=>n+(m.goals||[]).filter(g=>g.side==='for'&&g.scorer===p.name).length,0)}</td><td class="c">${S[t].matches.filter(played).reduce((n,m)=>n+(m.goals||[]).filter(g=>g.side==='for'&&g.assist===p.name).length,0)}</td><td class="c">${S[t].matches.filter(played).reduce((n,m)=>n+(+(m.bilan?.players?.[p.name]?.minutes)||0),0)}</td></tr>`).join("")+`</table></div>`:`<p class="empty">Ajoute d’abord les joueurs dans l’onglet Effectif.</p>`)}
let statView='team';
const C_DOM='#F2C200',C_EXT='#244f9d';
function statSetView(v){statView=v;render()}
function stat(t){
 const tabs=[['team','Équipe'],['players','Joueurs']];
 const nav=`<div class="match-tabs">${tabs.map(([k,l])=>`<button class="${statView===k?'on':''}" onclick="statSetView('${k}')">${l}</button>`).join('')}</div>`;
 return nav+(statView==='players'?statJoueurs(t):statEquipe(t));
}
function pie(title,parts){
 const tot=parts.reduce((n,p)=>n+p[1],0),R=45,C=2*Math.PI*R;let off=0;
 const segs=tot?parts.filter(p=>p[1]>0).map(p=>{const len=p[1]/tot*C,s=`<circle cx="60" cy="60" r="${R}" fill="none" stroke="${p[2]}" stroke-width="22" stroke-dasharray="${len} ${C-len}" stroke-dashoffset="${-off}" transform="rotate(-90 60 60)"/>`;off+=len;return s}).join(''):`<circle cx="60" cy="60" r="${R}" fill="none" stroke="var(--bd)" stroke-width="22"/>`;
 const lg=parts.map(p=>`<li><span class="dot" style="background:${p[2]}"></span>${E(p[0])} <b>${p[1]}</b> <span class="mu">(${tot?Math.round(p[1]/tot*100):0} %)</span></li>`).join('');
 return `<div class="card"><h3 style="margin-top:0">${E(title)}</h3><div class="pie-body"><svg viewBox="0 0 120 120" role="img" aria-label="${E(title)} : ${parts.map(p=>p[0]+' '+p[1]).join(', ')}">${segs}<text x="60" y="68" text-anchor="middle" style="font:700 26px 'Barlow Condensed',sans-serif;fill:var(--tx)">${tot}</text></svg><ul class="pie-lg">${lg}</ul></div></div>`;
}
function statEquipe(t){
 const M=S[t].matches.filter(played);
 if(!M.length)return `<p class="empty">Aucun match joué pour le moment. Saisis les scores des rencontres pour voir les statistiques de l’équipe.</p>`;
 const H=M.filter(m=>m.home),A=M.filter(m=>!m.home);
 const sm=(L,k)=>L.reduce((n,m)=>n+(+m[k]),0),nb=(L,f)=>L.filter(f).length;
 const win=m=>+m.sf>+m.sa,nul=m=>+m.sf===+m.sa,los=m=>+m.sf<+m.sa,cs=m=>+m.sa===0;
 const dx=f=>[['Domicile',f(H),C_DOM],['Extérieur',f(A),C_EXT]];
 const avg=(n,d)=>(d?n/d:0).toFixed(2).replace('.',',');
 const bp=sm(M,'sf'),bc=sm(M,'sa'),df=bp-bc;
 const kpi=(v,l)=>`<div class="card"><div class="big">${v}</div><div class="mu">${l}</div></div>`;
 const PIES=[
  ['Buts encaissés',dx(L=>sm(L,'sa'))],
  ['Buts marqués',dx(L=>sm(L,'sf'))],
  ['Matchs sans encaisser de but',dx(L=>nb(L,cs))],
  ['Victoires',dx(L=>nb(L,win))],
  ['Matchs nuls',dx(L=>nb(L,nul))],
  ['Défaites',dx(L=>nb(L,los))],
  ['Matchs joués',dx(L=>L.length)],
  ['Résultats',[['Victoires',nb(M,win),'#2E8B57'],['Nuls',nb(M,nul),'#8A97AB'],['Défaites',nb(M,los),'#D64545']]]
 ];
 const row=(l,L)=>`<tr><td>${l}</td><td class="c">${L.length}</td><td class="c">${nb(L,win)}</td><td class="c">${nb(L,nul)}</td><td class="c">${nb(L,los)}</td><td class="c">${sm(L,'sf')}</td><td class="c">${sm(L,'sa')}</td><td class="c">${avg(sm(L,'sf'),L.length)}</td><td class="c">${avg(sm(L,'sa'),L.length)}</td></tr>`;
 return `<div class="grid">${kpi(M.length,'matchs joués')}${kpi(avg(bp,M.length),'buts marqués par match')}${kpi(avg(bc,M.length),'buts encaissés par match')}${kpi((df>0?'+':'')+df,'différence de buts')}</div>`
 +`<p class="mu" style="margin:14px 0 4px"><span class="dot" style="background:${C_DOM}"></span>Domicile <span class="dot" style="background:${C_EXT};margin-left:12px"></span>Extérieur</p><div class="pie-grid">${PIES.map(([ti,pa])=>pie(ti,pa)).join('')}</div>`
 +playersSection(M)+goalsSection(M)+matchStatsSection(M)+`<h3>Domicile et extérieur</h3><div class="tw"><table><tr><th></th><th class="c">J</th><th class="c">V</th><th class="c">N</th><th class="c">D</th><th class="c">BP</th><th class="c">BC</th><th class="c">BP/m</th><th class="c">BC/m</th></tr>${row('Domicile',H)}${row('Extérieur',A)}${row('Total',M)}</table></div>`;
}
const GTYPES=['Jeu combiné','Contre-attaque','Coup de pied arrêté','Penalty','Centre','Erreur adverse','Autre'],GCOL=['#244f9d','#F2C200','#2E8B57','#D64545','#8A97AB','#7B4FB8','#E07B24'],GSLOTS=['0-15','16-30','31-45','46-60','61-75','76-90+'];
const gslot=m=>m<=15?0:m<=30?1:m<=45?2:m<=60?3:m<=75?4:5;
function goalsSection(M){
 const G=M.flatMap(m=>m.goals||[]),sc=G.filter(g=>g.side==='for'),co=G.filter(g=>g.side==='against');
 const tot=M.reduce((n,m)=>n+(+m.sf)+(+m.sa),0),head=`<h3>Buts : quand et comment</h3>`;
 if(!G.length)return head+`<p class="empty">Renseigne les buts (minute et type) dans l’onglet « Buts » d’une fiche match, depuis Matchs enregistrés.</p>`;
 const sl=L=>GSLOTS.map((_,k)=>L.filter(g=>gslot(g.min)===k).length),a=sl(sc),b=sl(co),mx=Math.max(1,...a,...b);
 const bars=`<div class="card"><h3 style="margin-top:0">Buts par tranche de temps</h3><p class="mu"><span class="dot" style="background:#2E8B57"></span>Marqués <span class="dot" style="background:#D64545;margin-left:12px"></span>Encaissés</p>`+GSLOTS.map((l,k)=>`<div class="duo-row"><span>${l} min</span><div><div class="rpe-track"><div class="rpe-fill" style="width:${a[k]/mx*100}%;background:#2E8B57"></div></div><div class="rpe-track" style="margin-top:3px"><div class="rpe-fill" style="width:${b[k]/mx*100}%;background:#D64545"></div></div></div><b>${a[k]} / ${b[k]}</b></div>`).join('')+`</div>`;
 const ty=L=>GTYPES.map((n,k)=>[n,L.filter(g=>g.type===n).length,GCOL[k]]);
 return head+`<p class="mu">${G.length} buts renseignés sur ${tot} buts marqués ou encaissés lors des matchs joués.</p><div class="pie-grid">${bars}${pie('Buts marqués par type',ty(sc))}${pie('Buts encaissés par type',ty(co))}</div>`;
}
function matchGoals(t,m,i){
 const G=(m.goals=m.goals||[]),P=S[t].players;
 const nf=G.filter(g=>g.side==='for').length,na=G.filter(g=>g.side==='against').length,ok=(n,s)=>n===+s?'#2E8B57':'#E07B24';
 const list=G.slice().sort((a,b)=>a.min-b.min).map(g=>`<div class="m" style="padding:6px 0;border-bottom:1px solid var(--bd)"><span class="t" style="background:${g.side==='for'?'#2E8B57':'#D64545'};color:#fff">${g.min}'</span><span class="o"><b>${g.side==='for'?'But marqué':'But encaissé'}</b> · ${E(g.type)}${g.scorer?' · '+E(g.scorer):''}${g.assist?' · passe de '+E(g.assist):''}</span><button class="x" aria-label="Supprimer ce but" onclick="deleteGoal('${t}',${i},'${g.id}')">×</button></div>`).join('');
 return `<div class="card"><h3 style="margin-top:0">Buts du match</h3><p class="mu">Score : ${m.sf}-${m.sa}. <b style="color:${ok(nf,m.sf)}">${nf}/${m.sf} buts marqués renseignés</b>, <b style="color:${ok(na,m.sa)}">${na}/${m.sa} buts encaissés renseignés</b>.</p>${list||`<p class="empty">Aucun but renseigné.</p>`}<div class="add"><select id="gSide" aria-label="Type de but"><option value="for">But marqué</option><option value="against">But encaissé</option></select><input id="gMin" class="n" type="number" min="0" max="130" inputmode="numeric" placeholder="Min" aria-label="Minute"><select id="gType" aria-label="Origine du but">${GTYPES.map(x=>`<option>${x}</option>`).join('')}</select><select id="gScorer" aria-label="Buteur"><option value="">Buteur (facultatif)</option>${P.map(p=>`<option value="${E(p.name)}">${E(p.name)}</option>`).join('')}</select><select id="gAssist" aria-label="Passeur"><option value="">Passeur (facultatif)</option>${P.map(p=>`<option value="${E(p.name)}">${E(p.name)}</option>`).join('')}</select><button class="b" onclick="addGoal('${t}',${i})">Ajouter le but</button></div></div>`+matchStatsCard(t,m,i);
}
function addGoal(t,i){const m=S[t].matches[i];if(!m||$('gMin')==='')return;const side=$('gSide');m.goals=m.goals||[];m.goals.push({id:'g'+Date.now(),side,min:Math.max(0,Math.min(130,Math.round(+$('gMin')||0))),type:$('gType'),scorer:side==='for'?$('gScorer'):'',assist:side==='for'&&$('gAssist')!==$('gScorer')?$('gAssist'):''});save();render()}
function deleteGoal(t,i,id){const m=S[t].matches[i];if(!m)return;m.goals=(m.goals||[]).filter(g=>g.id!==id);save();render()}
const MSK=[['shots','Tirs'],['sot','Tirs cadrés'],['corners','Corners'],['fouls','Fautes']];
const msv=(m,k,s)=>{const v=m.ms&&m.ms[k]&&m.ms[k][s];return v===undefined||v===''||v===null?null:+v};
function setMS(t,i,k,s,v){const m=S[t].matches[i];if(!m)return;m.ms=m.ms||{};m.ms[k]=m.ms[k]||{};if(v==='')delete m.ms[k][s];else m.ms[k][s]=Math.max(0,Math.min(k==='poss'?100:99,Math.round(+v||0)));save();const y=window.scrollY;render();window.scrollTo(0,y)}
function matchStatsCard(t,m,i){
 const inp=(k,s)=>`<input class="n" type="number" min="0" max="${k==='poss'?100:99}" inputmode="numeric" value="${msv(m,k,s)??''}" aria-label="${k} ${s==='f'?'Pau FC':'adversaire'}" onchange="setMS('${t}',${i},'${k}','${s}',this.value)">`;
 const pf=msv(m,'poss','f');
 return `<div class="card"><h3 style="margin-top:0">Statistiques du match</h3><p class="mu">Saisie facultative : laisse vide ce qui n’est pas connu.</p><div class="tw"><table><tr><th></th><th class="c">${E(t)}</th><th class="c">${E(m.opp)}</th></tr>${MSK.map(([k,l])=>`<tr><td>${l}</td><td class="c">${inp(k,'f')}</td><td class="c">${inp(k,'a')}</td></tr>`).join('')}<tr><td>Possession (%)</td><td class="c">${inp('poss','f')}</td><td class="c">${pf===null?'—':100-pf}</td></tr></table></div></div>`;
}
function matchStatsSection(M){
 const head=`<h3>Statistiques de match</h3>`,H=M.filter(m=>m.home),A=M.filter(m=>!m.home);
 const has=k=>M.filter(m=>msv(m,k,'f')!==null&&msv(m,k,'a')!==null),sum=(L,k,s)=>L.reduce((n,m)=>n+msv(m,k,s),0);
 const fmt=x=>x.toFixed(1).replace('.',',');
 const rows=MSK.map(([k,l])=>{const L=has(k);return L.length?[l,sum(L,k,'f')/L.length,sum(L,k,'a')/L.length,Math.max(sum(L,k,'f'),sum(L,k,'a'))/L.length,L.length]:null}).filter(Boolean);
 const PL=M.filter(m=>msv(m,'poss','f')!==null);
 if(PL.length){const a=PL.reduce((n,m)=>n+msv(m,'poss','f'),0)/PL.length;rows.push(['Possession (%)',a,100-a,100,PL.length])}
 if(!rows.length)return head+`<p class="empty">Renseigne tirs, corners, fautes ou possession dans l’onglet « Buts et stats » d’une fiche match pour voir les moyennes ici.</p>`;
 const bars=`<div class="card"><h3 style="margin-top:0">Moyennes par match</h3><p class="mu"><span class="dot" style="background:var(--ac)"></span>Pau FC <span class="dot" style="background:#8A97AB;margin-left:12px"></span>Adversaires</p>`+rows.map(([l,f,a,mx,n])=>`<div class="duo-row"><span>${l}</span><div><div class="rpe-track"><div class="rpe-fill" style="width:${f/Math.max(mx,.1)*100}%;background:var(--ac)"></div></div><div class="rpe-track" style="margin-top:3px"><div class="rpe-fill" style="width:${a/Math.max(mx,.1)*100}%;background:#8A97AB"></div></div></div><b>${fmt(f)} / ${fmt(a)}</b></div>`).join('')+`<p class="mu" style="margin:8px 0 0">Calculé sur les matchs où la donnée est renseignée.</p></div>`;
 const pies=[],SH=has('shots'),SO=M.filter(m=>msv(m,'shots','f')!==null&&msv(m,'sot','f')!==null);
 if(SH.length)pies.push(pie('Tirs de Pau FC',[['Domicile',sum(SH.filter(m=>m.home),'shots','f'),C_DOM],['Extérieur',sum(SH.filter(m=>!m.home),'shots','f'),C_EXT]]));
 const CO=M.filter(m=>msv(m,'corners','f')!==null);
 if(CO.length)pies.push(pie('Corners obtenus',[['Domicile',sum(CO.filter(m=>m.home),'corners','f'),C_DOM],['Extérieur',sum(CO.filter(m=>!m.home),'corners','f'),C_EXT]]));
 if(SO.length){const s=sum(SO,'shots','f'),c=sum(SO,'sot','f');pies.push(pie('Tirs de Pau FC : cadrés ou non',[['Cadrés',c,'#2E8B57'],['Non cadrés',Math.max(0,s-c),'#8A97AB']]))}
 const SG=M.filter(m=>msv(m,'shots','f')!==null),sh=sum(SG,'shots','f'),gl=SG.reduce((n,m)=>n+(+m.sf),0);
 const kp=SG.length&&sh?`<div class="grid" style="margin-bottom:10px"><div class="card"><div class="big">${Math.round(gl/sh*100)} %</div><div class="mu">des tirs finissent en but (${gl} buts, ${sh} tirs)</div></div>${SO.length&&sum(SO,'shots','f')?`<div class="card"><div class="big">${Math.round(sum(SO,'sot','f')/sum(SO,'shots','f')*100)} %</div><div class="mu">des tirs sont cadrés</div></div>`:''}</div>`:'';
 return head+kp+`<div class="pie-grid">${bars}${pies.join('')}</div>`;
}
function playersSection(M){
 const mins={},mj={},gl={},as={},head=`<h3>Joueurs : temps de jeu, buts et passes</h3>`;
 M.forEach(m=>{Object.entries((m.bilan&&m.bilan.players)||{}).forEach(([n,v])=>{const x=+v.minutes;if(x>0){mins[n]=(mins[n]||0)+x;mj[n]=(mj[n]||0)+1}});(m.goals||[]).forEach(g=>{if(g.side!=='for')return;if(g.scorer)gl[g.scorer]=(gl[g.scorer]||0)+1;if(g.assist)as[g.assist]=(as[g.assist]||0)+1})});
 const top=(o,n)=>Object.entries(o).sort((a,b)=>b[1]-a[1]||a[0].localeCompare(b[0])).slice(0,n);
 const bars=(L,col)=>{const mx=Math.max(1,...L.map(x=>x[1]));return L.map(([n,v])=>`<div class="rpe-row w"><span>${E(n)}</span><div class="rpe-track"><div class="rpe-fill" style="width:${v/mx*100}%;background:${col}"></div></div><b>${v}</b></div>`).join('')};
 const none=txt=>`<p class="empty">${txt}</p>`;
 const tm=top(mins,5);
 const timeTable=`<div class="card"><h3 style="margin-top:0">Top 5 du temps de jeu</h3>`+(tm.length?`<div class="tw"><table style="min-width:0"><tr><th class="c">#</th><th>Joueur</th><th class="c">Minutes</th><th class="c">Matchs</th><th class="c">Moy.</th></tr>${tm.map(([n,v],k)=>`<tr><td class="c">${k+1}</td><td>${E(n)}</td><td class="c"><b>${v}</b></td><td class="c">${mj[n]}</td><td class="c">${Math.round(v/mj[n])}</td></tr>`).join('')}</table></div>`:none('Renseigne le temps de jeu dans l’onglet « Bilan » d’une fiche match.'))+`</div>`;
 const timeChart=`<div class="card"><h3 style="margin-top:0">Temps de jeu (minutes)</h3>`+(tm.length?bars(tm,'var(--ac)'):none('Pas encore de données.'))+`</div>`;
 const all=[...new Set([...Object.keys(gl),...Object.keys(as)])].map(n=>[n,gl[n]||0,as[n]||0]).sort((a,b)=>(b[1]+b[2])-(a[1]+a[2])||b[1]-a[1]||a[0].localeCompare(b[0])).slice(0,10);
 const gaTable=`<div class="card"><h3 style="margin-top:0">Buteurs et passeurs décisifs</h3>`+(all.length?`<div class="tw"><table style="min-width:0"><tr><th class="c">#</th><th>Joueur</th><th class="c">Buts</th><th class="c">Passes D.</th><th class="c">Total</th></tr>${all.map(([n,g,a],k)=>`<tr><td class="c">${k+1}</td><td>${E(n)}</td><td class="c">${g}</td><td class="c">${a}</td><td class="c"><b>${g+a}</b></td></tr>`).join('')}</table></div>`:none('Choisis le buteur et le passeur dans l’onglet « Buts et stats » d’une fiche match.'))+`</div>`;
 const tg=top(gl,5),ta=top(as,5);
 const gChart=`<div class="card"><h3 style="margin-top:0">Top 5 des buteurs</h3>`+(tg.length?bars(tg,'#2E8B57'):none('Pas encore de buteur renseigné.'))+`</div>`;
 const aChart=`<div class="card"><h3 style="margin-top:0">Top 5 des passeurs décisifs</h3>`+(ta.length?bars(ta,'#244f9d'):none('Pas encore de passeur renseigné.'))+`</div>`;
 return head+`<div class="pie-grid">${timeTable}${timeChart}</div><div class="pie-grid" style="margin-top:10px">${gaTable}${gChart}${aChart}</div>`;
}
function cod(t){const C=S[t].codes;
 return `<p class="mu">Compte les situations observées en match ou en vidéo : un code par comportement du modèle de jeu.</p>`
 +PHASES.map(ph=>{const L=C.map((c,i)=>[c,i]).filter(([c])=>c.phase==ph);return `<h3>${ph}</h3>`+(L.length?L.map(([c,i])=>`<div class="card m"><span class="o">${E(c.name)}</span><button class="pm" aria-label="Moins" onclick="cnt('${t}',${i},-1)">−</button><b style="min-width:28px;text-align:center">${c.c}</b><button class="pm" aria-label="Plus" onclick="cnt('${t}',${i},1)">+</button><button class="x" aria-label="Supprimer" onclick="del('${t}','codes',${i})">×</button></div>`).join(""):`<div class="mu">Aucun code.</div>`)}).join("")
 +`<div class="add"><select id="cph">${PHASES.map(x=>`<option>${x}</option>`).join("")}</select><input id="cn" placeholder="Ex. Sortie de balle courte"><button class="b" onclick="addC('${t}')">Ajouter le code</button></div>`}
function addC(t){if(!$("cn").trim())return;S[t].codes.push({phase:$("cph"),name:$("cn").trim(),c:0});save();render()}
function cnt(t,i,d){const c=S[t].codes[i];c.c=Math.max(0,c.c+d);save();render()}
function cla(t){
 const R=S[t].table.map((r,i)=>{const j=r.g+r.n+r.p;return{...r,i,j,pts:3*r.g+r.n,df:r.bp-r.bc}}).sort((a,b)=>b.pts-a.pts||(a.pos&&b.pos?a.pos-b.pos:0)||b.df-a.df||b.bp-a.bp);
 const f=(i,k,v)=>`<td class="c"><input class="n" type="number" min="0" value="${v}" onchange="set('${t}','table',${i},'${k}',this.value,1)"></td>`;
 return `<p class="mu">Recopie le classement de la poule depuis le site de la FFF. Les points et la différence se calculent seuls.</p>`+(R.length?`<div class="tw"><table><tr><th class="c">Pl.</th><th>Club</th><th class="c">Pts</th><th class="c">J</th><th class="c">G</th><th class="c">N</th><th class="c">P</th><th class="c">BP</th><th class="c">BC</th><th class="c">Diff</th><th></th></tr>`
 +R.map((r,k)=>`<tr class="${r.me?"me":""}"><td class="c">${k+1}</td><td>${E(r.club)}</td><td class="c"><b>${r.pts}</b></td><td class="c">${r.j}</td>${f(r.i,"g",r.g)}${f(r.i,"n",r.n)}${f(r.i,"p",r.p)}${f(r.i,"bp",r.bp)}${f(r.i,"bc",r.bc)}<td class="c">${r.df>0?"+":""}${r.df}</td><td><button class="x" aria-label="Supprimer" onclick="del('${t}','table',${r.i})">×</button></td></tr>`).join("")+`</table></div>`:`<p class="empty">Le classement est vide.</p>`)
 +`<div class="add"><input id="kc" placeholder="Nom du club"><label class="mu"><input type="checkbox" id="km"> Mon équipe</label><button class="b" onclick="addK('${t}')">Ajouter le club</button></div>`}
function addInj(t){
 const name=$('mp').trim();if(!name){$('mp');document.getElementById('mp').focus();return}
 const inj={name,zone:$('mz').trim(),start:$('md')||today,ret:$('mr'),orient:$('mo'),note:$('mn').trim(),stage:'out',end:''};S[t].injuries.push(inj);medSess(t,name,true);
 if(sb&&cUser)sb.rpc('coach_declare_injury',{p_team:t,p:inj}).then(r=>{if(r.error)console.warn('coach_declare_injury',r.error);else{inj.dbId=r.data;save()}});
 save();render()}
function injStage(t,i,st){const x=S[t].injuries[i];x.stage=st;medSess(t,x.name,st==='out');if(x.dbId&&sb)sb.rpc('coach_set_injury_stage',{p_id:x.dbId,p_stage:st}).then(r=>{if(r.error)console.warn(r.error)});x.end=st==='done'?today:'';save();render()}
function med(t){
 const dd=(a,b)=>Math.round((new Date(b+'T12:00')-new Date(a+'T12:00'))/864e5);
 const I=S[t].injuries.map((x,i)=>({...x,i}));
 const act=I.filter(x=>x.stage!=='done').sort((a,b)=>(a.ret||'9999').localeCompare(b.ret||'9999'));
 const hist=I.filter(x=>x.stage==='done').sort((a,b)=>b.end.localeCompare(a.end));
 const out=act.filter(x=>x.stage==='out').length,rep=act.filter(x=>x.stage==='reprise').length;
 const soon=act.filter(x=>x.ret&&dd(today,x.ret)>=0&&dd(today,x.ret)<=7).length;
 const avg=hist.length?Math.round(hist.reduce((n,x)=>n+Math.max(1,dd(x.start,x.end)+1),0)/hist.length):null;
 const ORI={repos:'Repos',kine:'Kiné club',medecin:'Médecin club'};
 const row=x=>{
  const since=Math.max(0,dd(x.start,today))+1,left=x.ret?dd(today,x.ret):null;
  const late=left!==null&&left<0&&x.stage==='out';
  const badge=x.stage==='reprise'?'<span class="med-badge rep">Reprise adaptée</span>':'<span class="med-badge out">Indisponible</span>';
  const eta=x.ret?(late?`<b style="color:var(--ko)">retour prévu dépassé de ${-left} j</b>`:left===0?'<b>retour prévu aujourd’hui</b>':`retour prévu le ${E(fd(x.ret))} (dans ${left} j)`):'retour non estimé';
  return `<div class="med-item"><div><b>${E(x.name)}</b> ${badge}${x.zone?` <span class="mu">· ${E(x.zone)}</span>`:''}
   <div class="med-meta"><span>Depuis le ${E(fd(x.start))} · <b>J+${since}</b></span><span>${eta}</span><span>Orientation : ${E(ORI[x.orient]||'—')}</span></div>${x.note?`<div class="mu" style="margin-top:4px">${E(x.note)}</div>`:''}</div>
   <div class="med-actions">${x.stage==='out'?`<button class="med-btn" onclick="injStage('${t}',${x.i},'reprise')">Passer en reprise adaptée</button>`:''}<button class="med-btn" onclick="injStage('${t}',${x.i},'done')">Retour complet</button><button class="x" aria-label="Supprimer" onclick="if(confirm('Supprimer cette blessure ?'))del('${t}','injuries',${x.i})">×</button></div></div>`};
 const hrow=x=>{const n=Math.max(1,dd(x.start,x.end)+1);return `<div class="med-item"><div><b>${E(x.name)}</b>${x.zone?` <span class="mu">· ${E(x.zone)}</span>`:''}<div class="med-meta"><span>Du ${E(fd(x.start))} au ${E(fd(x.end))}</span><span><b>${n} jour${n>1?'s':''}</b> d’indisponibilité</span></div></div><div class="med-actions"><span class="med-badge ok">Guéri</span><button class="med-btn" onclick="injStage('${t}',${x.i},'out')">Rouvrir</button><button class="x" aria-label="Supprimer" onclick="if(confirm('Supprimer cette blessure ?'))del('${t}','injuries',${x.i})">×</button></div></div>`};
 const names=[...S[t].players].map(p=>p.name).filter(Boolean).sort((a,b)=>a.localeCompare(b,'fr'));
 return `<div class="home"><div class="h-hero" style="border-left:8px solid ${TCOL[t]}"><img src="${document.querySelector('.crest')?.src||''}" alt=""><div><h2>${t} · Médical</h2><div class="h-date">Blessures, protocole et reprise · Saison 2026/2027</div></div></div>
<div class="grid dash-stats" style="margin-top:12px"><div class="card"><div class="big">${out}</div><div class="mu">Joueurs indisponibles</div></div><div class="card"><div class="big">${rep}</div><div class="mu">En reprise adaptée</div></div><div class="card"><div class="big">${soon}</div><div class="mu">Retours prévus sous 7 jours</div></div><div class="card"><div class="big">${avg===null?'—':avg+' j'}</div><div class="mu">Durée moyenne d’indisponibilité</div></div></div>
 ${medReports(t)}
 <div class="card"><h3 style="margin-top:0">Déclarer une blessure</h3>
  <div class="med-form"><div><label for="mp">Joueur</label><input id="mp" list="mpl" placeholder="Nom du joueur"><datalist id="mpl">${names.map(n=>`<option value="${E(n)}">`).join('')}</datalist></div>
  <div><label for="mz">Zone / type de blessure</label><input id="mz" placeholder="Ex. Cheville droite, entorse"></div>
  <div><label for="md">Date de blessure</label><input id="md" type="date" value="${today}"></div>
  <div><label for="mr">Retour estimé</label><input id="mr" type="date"></div>
  <div><label for="mo">Orientation (selon gravité)</label><select id="mo"><option value="repos">Repos</option><option value="kine">Kiné club</option><option value="medecin">Médecin club</option></select></div>
  <div style="grid-column:1/-1"><label for="mn">Remarque (optionnel)</label><input id="mn" placeholder="Ex. gêne ressentie à l’échauffement, à revoir lundi"></div></div>
  <div class="add"><button class="b" onclick="addInj('${t}')">Ajouter la blessure</button></div></div>
 <div class="card"><h3 style="margin-top:0">Joueurs blessés en cours</h3>${act.length?act.map(row).join(''):'<p class="empty" style="padding:6px 0">Aucun joueur blessé pour le moment.</p>'}</div>
 <div class="med-grid2"><div class="card"><h3 style="margin-top:0">Protocole médical</h3><p class="med-obj">Objectif : temps de pratique maximum de nos joueurs</p><p class="mu" style="text-align:center;margin:0 0 12px"><b>Familiariser nos joueurs à la transparence</b></p>
  <div class="med-flow"><div class="med-step">Gêne – douleurs</div><div class="med-arrow">↓</div><div class="med-step">Communication au staff</div><div class="med-arrow">↓</div><div class="med-step">Selon gravité</div>
  <div class="med-branches"><div>Repos</div><div>Kiné club</div><div>Médecin club</div></div><div class="med-arrow">↓</div><div class="med-step end">Protocole reprise adapté</div></div></div>
 <div class="card med-contact"><h3 style="margin-top:0">Contacts</h3><p class="med-role">Kinésithérapeute</p><b>Florian PANNETIER</b><br>8 rue Marx Dormoy – 64000 Pau<br><a href="tel:+33689579541">06 89 57 95 41</a>
  <p class="med-role" style="margin-top:16px">Médecin du sport</p><b>Clément MARION</b><br>20 boulevard Tourasse – 64000 Pau<br><a href="tel:+33559583094">05 59 58 30 94</a></div></div>
 ${hist.length?`<div class="card"><h3 style="margin-top:0">Historique des blessures</h3>${hist.map(hrow).join('')}</div>`:''}</div>`}

function addK(t){if(!$("kc").trim())return;S[t].table.push({club:$("kc").trim(),me:document.getElementById("km").checked,g:0,n:0,p:0,bp:0,bc:0});save();render()}
let cy=new Date().getFullYear(),cmo=new Date().getMonth();
const MOIS=['janvier','février','mars','avril','mai','juin','juillet','août','septembre','octobre','novembre','décembre'],http=u=>/^https?:\/\//.test(u||''),lk=m=>'';
function mv(d){cmo+=d;if(cmo<0){cmo=11;cy--}if(cmo>11){cmo=0;cy++}render()}
function mtoday(){const n=new Date();cy=n.getFullYear();cmo=n.getMonth();render()}
function setF(t){S[t].fff=$('ff').trim();save();render()}
function monthView(t){const off=(new Date(cy,cmo,1).getDay()+6)%7,n=new Date(cy,cmo+1,0).getDate(),cells=Math.ceil((off+n)/7)*7,p=x=>String(x).padStart(2,'0');
 let g=['lun.','mar.','mer.','jeu.','ven.','sam.','dim.'].map(d=>`<div class='dh'>${d}</div>`).join('');
 for(let k=0;k<cells;k++){const dn=k-off+1;if(dn<1||dn>n){g+=`<div class='dc out'></div>`;continue}
  const ds=`${cy}-${p(cmo+1)}-${p(dn)}`;
  const ev=S[t].matches.map((m,mi)=>[m,mi]).filter(([m])=>m.date==ds).map(([m,mi])=>{const c=played(m)?(+m.sf>+m.sa?'ew':+m.sf<+m.sa?'el':'en'):'',tx=`${E(m.time||'')} ${m.home?'vs':'@'} ${E(m.opp)}${played(m)?` ${m.sf}-${m.sa}`:''}${m.lineup&&m.lineup.called&&m.lineup.called.length?` · ${m.lineup.called.length} conv.`:''}`;return `<button type='button' class='ev ${c}' title='Ouvrir la fiche du match' onclick="event.stopPropagation();openMatchFromCal('${t}',${mi})">${tx}</button>`}).join('');
  const custom=(S[t].events||[]).filter(e=>e.date===ds).map(e=>`<button type='button' class='cal-event ${E(e.type||'other')}' onclick="event.stopPropagation();editTeamEvent('${t}','${e.id}')" title='${E(e.title)} · ${E(e.start||'')}'>${E(e.start||'')} ${E(e.title)}${(e.convoked||[]).length?` · ${e.convoked.length} conv.`:''}</button>`).join('');
  g+=`<div class='dc' data-date='${ds}' ondblclick="openTeamEvent('${t}','${ds}')" oncontextmenu="event.preventDefault();openTeamEvent('${t}','${ds}')" onpointerdown="startCalendarPress(event,'${t}','${ds}')" onpointerup='cancelCalendarPress()' onpointerleave='cancelCalendarPress()'><span class='dn ${ds==today?'td':''}'>${dn}</span>${ev}${custom}</div>`}
 return `<div class='cn'><h3>${MOIS[cmo]} ${cy}</h3><button class='pm' aria-label='Mois précédent' onclick='mv(-1)'>‹</button><button class='b' onclick='mtoday()'>Aujourd’hui</button><button class='pm' aria-label='Mois suivant' onclick='mv(1)'>›</button></div><div class='mg'>${g}</div>${calLegend()}<p class='mu'>Double-clique, fais un clic droit ou maintiens le pavé tactile sur une date pour ajouter un événement. Clique sur un événement coloré pour le modifier.</p><div class='add'><input id='ff' style='flex:1;min-width:220px' placeholder='Lien FFF de l’équipe (calendrier de la compétition)' value='${E(S[t].fff||'')}'><button class='b' onclick="setF('${t}')">Enregistrer le lien</button>${http(S[t].fff)?`<a class='b' style='text-decoration:none' href='${E(S[t].fff)}' target='_blank' rel='noopener'>Ouvrir la FFF</a>`:''}</div>`}
const EVT_TYPES=[['training','Entraînement'],['match','Match'],['video','Vidéo'],['cohesion','Cohésion'],['meeting','Réunion'],['rest','Repos'],['other','Autre']];
function calLegend(){return `<div class='cal-legend' aria-label='Légende des couleurs'>`+EVT_TYPES.map(([k,l])=>`<span class='cal-event ${k}'>${l}</span>`).join('')+`<span class='ev' style='display:inline-block;margin:0'>Match FFF</span><span class='ev ew' style='display:inline-block;margin:0'>Victoire</span><span class='ev en' style='display:inline-block;margin:0'>Nul</span><span class='ev el' style='display:inline-block;margin:0'>Défaite</span></div>`}
let pendingOpen=null;
function openMatchFromCal(t,i){sub='rec';matchTab='composition';if(route()!==t){pendingOpen=i;location.hash='#'+t.toLowerCase();return}openedMatch=i;render();window.scrollTo(0,0)}
let calendarPressTimer=null;
function startCalendarPress(ev,t,ds){if(ev.button!==0)return;cancelCalendarPress();calendarPressTimer=setTimeout(()=>{calendarPressTimer=null;openTeamEvent(t,ds)},650)}
function cancelCalendarPress(){if(calendarPressTimer){clearTimeout(calendarPressTimer);calendarPressTimer=null}}
function openTeamEvent(t,ds,id){cancelCalendarPress();const old=id?(S[t].events||[]).find(x=>x.id===id):null;const date=old?.date||ds||today;const days=['Lun','Mar','Mer','Jeu','Ven','Sam','Dim'];const checked=old?.weekdays||[];const modal=document.createElement('div');modal.className='event-modal-backdrop';modal.id='teamEventModal';modal.innerHTML=`<div class="event-modal" role="dialog" aria-modal="true"><h2>${old?'Modifier l’événement':'Ajouter un événement'}</h2><div class="event-form-grid"><div><label>Intitulé</label><input id="evTitle" placeholder="Ex. : Séance de conservation" value="${E(old?.title||'')}"></div><div><label>Type d’événement</label><select id="evType" onchange="onEventType('${t}','${old?.id||''}')"><option value="training">Entraînement</option><option value="match">Match</option><option value="video">Vidéo</option><option value="cohesion">Cohésion</option><option value="meeting">Réunion</option><option value="rest">Repos</option><option value="other">Autre</option></select></div><div><label>Date</label><input id="evDate" type="date" value="${date}"></div><div><label>Lieu</label><input id="evPlace" placeholder="Terrain, salle…" value="${E(old?.place||'')}"></div><div><label>Heure de début</label><input id="evStart" type="time" value="${E(old?.start||'18:00')}"></div><div><label>Heure de fin</label><input id="evEnd" type="time" value="${E(old?.end||'19:30')}"></div><div id="evRpeWrap"><label>RPE cible (CR10)</label><input id="evRpe" type="number" min="0" max="10" step="1" value="${old?.rpe??5}"></div><div><label>Répétition</label><select id="evRepeat" onchange="toggleEventRepeat()"><option value="none">Une seule fois</option><option value="daily">Tous les jours</option><option value="weekly">Chaque semaine</option><option value="custom">Jours personnalisés</option></select></div></div><div id="evRepeatOptions" style="display:none;margin-top:12px"><b>Jours concernés</b><div class="event-days">${days.map((d,i)=>`<label><input type="checkbox" name="evDay" value="${i}" ${checked.includes(i)?'checked':''}>${d}</label>`).join('')}</div><div class="event-form-grid"><div><label>Nombre de semaines</label><input id="evWeeks" type="number" min="1" max="52" value="${old?.weeks||4}"></div><div><label>Répéter jusqu’au (facultatif)</label><input id="evUntil" type="date" value="${old?.until||''}"></div></div><p class="mu">Si une date de fin est renseignée, elle est prioritaire. Sinon, le nombre de semaines est utilisé.</p></div><div style="margin-top:12px"><label for="evNotes">Objectif / description / consignes</label><textarea id="evNotes" rows="3" style="width:100%" placeholder="Détails de l’événement…">${E(old?.notes||'')}</textarea></div>${convocHtml(t,old)}<div class="event-modal-actions">${old?`<button class="b danger" onclick="deleteTeamEvent('${t}','${old.id}')">Supprimer</button>`:''}<button class="b secondary" onclick="closeTeamEvent()">Annuler</button><button class="b" onclick="saveTeamEvent('${t}','${old?.id||''}')">${old?'Enregistrer':'Créer l’événement'}</button></div></div>`;document.body.appendChild(modal);if(old){document.getElementById('evType').value=old.type||'other';document.getElementById('evRepeat').value=old.repeatMode||old.repeat||'none';toggleEventRepeat()};modal.addEventListener('click',e=>{if(e.target===modal)closeTeamEvent()});document.getElementById('evTitle').focus();updateConvocCount('ev')}
function toggleEventRepeat(){const mode=document.getElementById('evRepeat')?.value;const box=document.getElementById('evRepeatOptions');if(box)box.style.display=['weekly','custom','daily'].includes(mode)?'block':'none';const type=document.getElementById('evType')?.value;const r=document.getElementById('evRpeWrap');if(r)r.style.display=type==='training'?'block':'none';}
function closeTeamEvent(){document.getElementById('teamEventModal')?.remove()}
function saveTeamEvent(t,id){const title=document.getElementById('evTitle').value.trim(),date=document.getElementById('evDate').value,type=document.getElementById('evType').value;if(!title||!date){toast('Renseigne au minimum le titre et la date.');return}const repeat=document.getElementById('evRepeat').value,weekdays=[...document.querySelectorAll('input[name="evDay"]:checked')].map(x=>+x.value);if(['weekly','custom'].includes(repeat)&&!weekdays.length){toast('Sélectionne au moins un jour de répétition.');return}const base={...((()=>{const o=id?(S[t].events||[]).find(x=>x.id===id):null;return o?{session:!!o.session,category:o.category}:{}})()),title,date,type,place:document.getElementById('evPlace').value.trim(),start:document.getElementById('evStart').value,end:document.getElementById('evEnd').value,rpe:type==='training'?Math.max(0,Math.min(10,+document.getElementById('evRpe').value||0)):null,notes:document.getElementById('evNotes').value.trim(),convoked:[...document.querySelectorAll('input[name="evConv"]:checked')].map(x=>x.value),repeat,repeatMode:repeat,weekdays,weeks:Math.max(1,Math.min(52,+document.getElementById('evWeeks')?.value||4)),until:document.getElementById('evUntil')?.value||'',seriesId:id?((S[t].events||[]).find(x=>x.id===id)?.seriesId||id):'series_'+Date.now()};S[t].events=S[t].events||[];if(id){const old=S[t].events.find(x=>x.id===id);if(old){const series=old.seriesId||old.id;S[t].events=S[t].events.filter(x=>x.seriesId!==series&&x.id!==id);base.seriesId=series;}}const start=new Date(date+'T12:00:00'),end=base.until?new Date(base.until+'T12:00:00'):new Date(start.getTime()+base.weeks*7*86400000);if(end<start){toast('La date de fin doit être postérieure à la date de départ.');return}let dates=[];if(repeat==='none')dates=[date];else if(repeat==='daily'||repeat==='weekly'||repeat==='custom'){const chosen=repeat==='daily'?[0,1,2,3,4,5,6]:(repeat==='weekly'?[start.getDay()===0?6:start.getDay()-1]:weekdays);for(let d=new Date(start);d<=end;d.setDate(d.getDate()+1)){const wd=(d.getDay()+6)%7;if(repeat==='daily'||chosen.includes(wd))dates.push(d.getFullYear()+'-'+String(d.getMonth()+1).padStart(2,'0')+'-'+String(d.getDate()).padStart(2,'0'));}}dates.forEach((d,n)=>S[t].events.push({...base,id:'evt_'+Date.now()+'_'+n+'_'+Math.random().toString(36).slice(2,6),date:d,repeat:'none',occurrence:n}));syncTrainingSessions(t);save();closeTeamEvent();render()}
function editTeamEvent(t,id){openTeamEvent(t,(S[t].events||[]).find(x=>x.id===id)?.date,id)}
async function deleteTeamEvent(t,id){const e=(S[t].events||[]).find(x=>x.id===id);if(!e)return;const ans=e.seriesId?await askConfirm('Ce rendez-vous fait partie d’une série. Que supprimer ?','Toute la série','Cette date seulement'):false;if(ans===null)return;const whole=ans;S[t].events=S[t].events.filter(x=>whole?(x.seriesId!==e.seriesId&&x.id!==id):x.id!==id);syncTrainingSessions(t);save();closeTeamEvent();render()}
function cal(t){const M=S[t].matches.map((m,i)=>[m,i]).sort((a,b)=>a[0].date.localeCompare(b[0].date));
 return monthView(t)+`<h3>Liste des matchs</h3>`+(M.length?M.map(([m,i])=>`<div class="card m"><span class="d">${fd(m.date)}</span>${m.time?`<span class="t">${E(m.time)}</span>`:""}<span class="o">${m.home?"Domicile":"Extérieur"} contre <b>${E(m.opp)}</b>${lk(m)}${m.comp?`<div class="mu">${E(m.comp)}</div>`:""}</span><span><input class="n" type="number" min="0" aria-label="Buts ${t}" value="${m.sf}" onchange="setS('${t}',${i},'sf',this.value)"> - <input class="n" type="number" min="0" aria-label="Buts adverses" value="${m.sa}" onchange="setS('${t}',${i},'sa',this.value)"></span><button class="x" aria-label="Supprimer" onclick="del('${t}','matches',${i})">×</button></div>`).join(""):`<p class="empty">Aucun match. Utilise « Ajouter un match » dans l’onglet Matchs.</p>`)}
function setS(t,i,f,v){S[t].matches[i][f]=v===""?"":Math.max(0,+v||0);save();render()}
const CRIT=[["tech","Technique"],["tact","Tactique"],["phy","Physique"],["men","Mental"]];
let suiviView="overview",suiviPlayer="";
function suivi(t){
 const P=S[t].players||[],M=(S[t].matches||[]).filter(played),A=S[t].attendanceSessions||[];
 const tabs=[["overview","Vue d’ensemble"],["players","Joueurs"],["attendance","Présences"],["matches","Matchs"],["evaluations","Évaluations"]];
 const nav=`<div class="match-tabs">${tabs.map(([k,l])=>`<button class="${suiviView===k?'on':''}" onclick="suiviSetView('${k}')">${l}</button>`).join('')}</div>`;
 if(!P.length)return nav+`<p class="empty">Ajoute d’abord les joueurs dans l’onglet Effectif.</p>`;
 const totalStatuses=A.reduce((n,x)=>n+Object.keys(x.status||{}).length,0),present=A.reduce((n,x)=>n+Object.values(x.status||{}).filter(v=>v==='present').length,0),ratePresence=totalStatuses?Math.round(present/totalStatuses*100):0;
 const rated=P.flatMap(p=>CRIT.map(([k])=>+(p.suivi||{})[k]||0).filter(v=>v>0));
 let body='';
 if(suiviView==='overview'){
  body=`<div class="grid dash-stats"><div class="card"><div class="big">${P.length}</div><div class="mu">Joueurs suivis</div></div><div class="card"><div class="big">${A.length}</div><div class="mu">Séances enregistrées</div></div><div class="card"><div class="big">${M.length}</div><div class="mu">Matchs joués</div></div><div class="card"><div class="big">${totalStatuses?ratePresence+'%':'—'}</div><div class="mu">Présence renseignée</div></div></div><div class="card"><h3>Accès rapide aux joueurs</h3><div class="add">${P.map(p=>`<button class="b secondary" onclick="suiviOpenPlayer('${E(p.name)}')">${E(p.name)}</button>`).join('')}</div></div><p class="mu">Les indicateurs sont calculés à partir des présences et des matchs déjà saisis dans les autres onglets. Aucune donnée n’est dupliquée.</p>`;
 }else if(suiviView==='players'){
  if(suiviPlayer){const p=P.find(x=>x.name===suiviPlayer);if(!p)suiviPlayer='';else{
   const ss=p.suivi||{},pa=A.filter(x=>Object.prototype.hasOwnProperty.call(x.status||{},p.name)),pr=pa.filter(x=>x.status[p.name]==='present').length,apps=M.filter(m=>{const L=lineupData(m);return L.called.includes(p.name)||Object.values(L.starters).includes(p.name)}),starts=apps.filter(m=>Object.values(lineupData(m).starters).includes(p.name)).length;
   body=ficheJoueur(t,p,P.indexOf(p),A,M)+`<div class="card"><h3>Historique des matchs</h3>${apps.length?apps.slice().sort((a,b)=>b.date.localeCompare(a.date)).map(m=>{const L=lineupData(m),v=(m.bilan||{}).players?.[p.name]||{};return `<div class="m"><span class="d">${fd(m.date)}</span><span class="o">${E(m.opp)}</span><b>${Object.values(L.starters).includes(p.name)?'Titulaire':'Convoqué'}</b><span>${v.minutes!==undefined?E(v.minutes)+' min':'Temps non renseigné'}</span></div>`}).join(''):'<p class="empty">Aucune convocation enregistrée.</p>'}</div>`;
  }}
  if(!body)body=`<div class="card"><h3>Effectif ${t}</h3>${P.map(p=>`<button class="m b secondary" style="width:100%;justify-content:flex-start;margin:4px 0" onclick="suiviOpenPlayer('${E(p.name)}')">${E(p.n?p.n+' ':'')}${E(p.name)} <span class="mu">${E(p.pos||p.ageGroup||'')}</span> <span style="margin-left:auto">Consulter →</span></button>`).join('')}</div>`;
 }else if(suiviView==='attendance'){
  body=`<p class="mu">Synthèse issue de l’onglet Entraînement. Les séances sans statut renseigné ne sont pas comptées comme présence ou absence.</p><div class="tw"><table><tr><th>Joueur</th><th class="c">Séances renseignées</th><th class="c">Présent</th><th class="c">Absent</th><th class="c">Excusé</th><th class="c">Blessé</th><th class="c">Présence</th></tr>${P.map(p=>{const a=A.filter(x=>x.status&&x.status[p.name]),c={present:0,absent:0,excused:0,injured:0};a.forEach(x=>{if(c[x.status[p.name]]!==undefined)c[x.status[p.name]]++});return `<tr><td>${E(p.name)}</td><td class="c">${a.length}</td><td class="c">${c.present}</td><td class="c">${c.absent}</td><td class="c">${c.excused}</td><td class="c">${c.injured}</td><td class="c">${a.length?Math.round(c.present/a.length*100)+'%':'—'}</td></tr>`}).join('')}</table></div>`;
 }else if(suiviView==='matches'){
  body=`<p class="mu">Les données sont récupérées depuis les convocations et les bilans des fiches match.</p><div class="tw"><table><tr><th>Joueur</th><th class="c">Matchs convoqués</th><th class="c">Titularisations</th><th class="c">Entrées / banc</th><th class="c">Minutes saisies</th></tr>${P.map(p=>{const a=M.filter(m=>{const L=lineupData(m);return L.called.includes(p.name)||Object.values(L.starters).includes(p.name)}),st=a.filter(m=>Object.values(lineupData(m).starters).includes(p.name)).length,min=a.reduce((n,m)=>n+(+((m.bilan||{}).players?.[p.name]||{}).minutes||0),0);return `<tr><td>${E(p.name)}</td><td class="c">${a.length}</td><td class="c">${st}</td><td class="c">${a.length-st}</td><td class="c">${min||'—'}</td></tr>`}).join('')}</table></div>`;
 }else{
  body=`<p class="mu">Évaluation de 1 à 4 étoiles. Les évaluations et observations sont enregistrées sur la fiche du joueur.</p>`+P.map((p,i)=>{const ss=p.suivi||{};return `<div class="card"><h3 style="margin-top:0">${E(p.n?p.n+' ':'')}${E(p.name)} <span class="mu">${E(p.pos||'')}</span></h3>`+CRIT.map(([k,l])=>`<div class="m" style="margin:2px 0"><span class="o">${l}</span><span class="st">`+[1,2,3,4].map(n=>`<button class="${(ss[k]||0)>=n?'on':''}" aria-label="${l} : ${n} sur 4" onclick="rate('${t}',${i},'${k}',${n})">★</button>`).join('')+`</span></div>`).join('')+`<textarea placeholder="Observation de l’éducateur" onchange="note('${t}','players',${i},this.value)">${E(ss.note||'')}</textarea></div>`}).join('');
 }
 return nav+body;
}
function suiviSetView(v){suiviView=v;suiviPlayer='';render()}
function suiviOpenPlayer(n){suiviPlayer=n;suiviView='players';render()}
function rate(t,i,k,n){const p=S[t].players[i];p.suivi=p.suivi||{};p.suivi[k]=p.suivi[k]===n?0:n;save();render()}
function note(t,k,i,v){const o=S[t][k][i];if(k=="players"){o.suivi=o.suivi||{};o.suivi.note=v}else o.note=v;save()}
function onEventType(t,id){const v=document.getElementById('evType')?.value;if(v==='match'&&!id){const d=document.getElementById('evDate')?.value;closeTeamEvent();openRecAdd(t,d);return}toggleEventRepeat()}
function openRecAdd(t,date){
  closeRecAdd();
  const names=[t+' Régional 1',t+' Régional 2',t+' Régional 3',t+' District 1',t+' District 2',t+' Élite'];
  const modal=document.createElement('div');modal.className='event-modal-backdrop';modal.id='recAddModal';
  modal.innerHTML=`<div class="event-modal" role="dialog" aria-modal="true" aria-label="Ajouter un match"><h2>Ajouter un match · ${E(t)}</h2>
  <div class="event-form-grid"><div><label for="rmType">Type de match</label><select id="rmType" onchange="toggleRecType()"><option value="champ">Championnat</option><option value="cup">Coupe</option><option value="friendly">Match amical</option><option value="tournoi">Tournoi</option><option value="other">Autre</option></select></div></div>
  <div id="rmChamp" class="event-form-grid" style="margin-top:10px"><div><label for="rmName">Championnat</label><input id="rmName" list="rmNames" value="${E(t)} Régional 1" placeholder="Ex. ${E(t)} Régional 1"><datalist id="rmNames">${names.map(n=>`<option value="${E(n)}">`).join('')}</datalist></div><div><label for="rmPoule">Poule</label><select id="rmPoule"><option value="">Sans poule</option><option value="A">Poule A</option><option value="B">Poule B</option><option value="C">Poule C</option><option value="D">Poule D</option></select></div><div><label for="rmJ">Numéro de la journée</label><input id="rmJ" type="number" min="1" max="30" inputmode="numeric" placeholder="Ex. 7"></div></div>
  <div id="rmOther" class="event-form-grid" style="margin-top:10px;display:none"><div><label for="rmComp">Précision (facultatif)</label><input id="rmComp" placeholder="Ex. Gambardella, 1/16e de finale"></div></div>
  <div class="event-form-grid" style="margin-top:10px"><div><label for="rmDate">Date</label><input id="rmDate" type="date"></div><div><label for="rmTime">Heure</label><input id="rmTime" type="time"></div><div><label for="rmOpp">Adversaire</label><input id="rmOpp" placeholder="Ex. JEUNES DE LANGON"></div><div><label for="rmHome">Lieu</label><select id="rmHome"><option value="1">Domicile</option><option value="0">Extérieur</option></select></div><div><label for="rmSf">Buts ${E(t)}</label><input id="rmSf" type="number" min="0" inputmode="numeric" placeholder="Score Pau FC"></div><div><label for="rmSa">Buts adverses</label><input id="rmSa" type="number" min="0" inputmode="numeric" placeholder="Score adversaire"></div><div><label for="rmUrl">Lien FFF du match (facultatif)</label><input id="rmUrl" placeholder="https://epreuves.fff.fr/…"></div></div>
  <p class="mu" style="margin:10px 0 0">Laisse le score vide si le match n’est pas encore joué : il apparaîtra dans le calendrier et sera comptabilisé dès que tu saisis le score.</p>
  ${convocBox(t,'rm',[],true)}
  <div class="event-modal-actions"><button class="b secondary" onclick="closeRecAdd()">Annuler</button><button class="b" onclick="saveRecAdd('${t}')">Ajouter le match</button></div></div>`;
  document.body.appendChild(modal);
  modal.addEventListener('click',e=>{if(e.target===modal)closeRecAdd()});
  if(date)document.getElementById('rmDate').value=date;document.getElementById('rmJ').focus();updateConvocCount('rm')}
function closeRecAdd(){document.getElementById('recAddModal')?.remove()}
function toggleRecType(){const c=$('rmType')==='champ';document.getElementById('rmChamp').style.display=c?'grid':'none';document.getElementById('rmOther').style.display=c?'none':'grid'}
function saveRecAdd(t){
  const date=$('rmDate'),opp=$('rmOpp').trim();
  if(!date||!opp){toast('Renseigne au moins la date et l’adversaire.');return}
  let sf=$('rmSf'),sa=$('rmSa');
  if(sf===''||sa===''){sf='';sa=''}else{sf=Math.max(0,+sf||0);sa=Math.max(0,+sa||0)}
  const type=$('rmType');let comp='',extra={};
  if(type==='champ'){
    const name=$('rmName').trim()||(t+' Régional 1'),poule=$('rmPoule'),j=Math.max(0,parseInt($('rmJ'),10)||0);
    comp=[name,poule?'Poule '+poule:'',j?'J'+j:''].filter(Boolean).join(' · ');
    extra={championship:name,poule,journee:j||''};
    if(j&&S[t].matches.some(m=>m.championship===name&&(m.poule||'')===poule&&+m.journee===j)){toast('La journée '+j+' existe déjà pour '+name+(poule?' (poule '+poule+')':'')+'. Modifie son score dans le calendrier ou supprime-la avant de la recréer.');return}
  }else{
    const label={cup:'Coupe',friendly:'Match amical',tournoi:'Tournoi',other:'Autre'}[type],d=$('rmComp').trim();
    comp=d?label+' · '+d:label;
  }
  S[t].matches.push({date,time:$('rmTime'),opp:opp.toUpperCase(),home:$('rmHome')==='1',sf,sa,comp,...extra,url:$('rmUrl').trim(),manual:true,lineup:newLineup(readConvoc('rm'))});
  save();closeRecAdd();render()}
let recFilter='all',recSearch='',recView='list';
function recSetView(v){recView=v;render()}
function recSetFilter(v){recFilter=v;render()}
function recSearchInput(v){recSearch=v;const el=document.getElementById('recRows');if(el){const q=v.trim().toLocaleLowerCase('fr');el.querySelectorAll('[data-match-search]').forEach(row=>row.style.display=row.dataset.matchSearch.includes(q)?'':'none')}}
function recType(m){const c=(m.comp||'').toLowerCase();if(/coupe|gambardella/.test(c))return 'cup';if(/amical|tournoi/.test(c))return 'friendly';return 'champ'}
function previewRecMatch(i){previewMatch=i;render()}
function recPreviewCard(t,m,i){
 const result=!played(m)?'À jouer':+m.sf>+m.sa?'Victoire':+m.sf===+m.sa?'Match nul':'Défaite';
 const cls=!played(m)?'pending':+m.sf>+m.sa?'win':+m.sf===+m.sa?'draw':'loss';
 const poss=msv(m,'poss','f');
 const stat=(k,label)=>{const a=msv(m,k,'f'),b=msv(m,k,'a');return `<div class="rec-preview-stat"><strong>${a===null?'—':a} <small style="font:600 11px 'Source Sans 3',sans-serif;color:var(--mu)">/</small> ${b===null?'—':b}</strong><span>${label} · Pau FC / adversaire</span></div>`};
 return `<div class="card rec-summary rec-preview"><div class="rec-stadium" style="background-image:url('${STADIUM_IMAGE}')"><div class="rec-stadium-label"><small>STADE DU PAU FC</small>Nouste Camp</div></div><div class="rec-preview-head"><div><div class="rec-season">${E(m.comp||'Championnat')}</div><h3 style="margin:9px 0 2px">${E(t)} ${m.home?'· Domicile':'· Extérieur'}</h3><div class="rec-preview-meta">${fd(m.date)}${m.time?' · '+E(m.time):''} · ${E(m.opp||'Adversaire')}</div></div><div style="text-align:right"><div class="rec-preview-score">${played(m)?`${E(m.sf)} – ${E(m.sa)}`:'—'}</div><span class="rec-result ${cls}">${result==='Victoire'?'V':result==='Match nul'?'N':result==='Défaite'?'D':'·'}</span></div></div>
 ${poss!==null?`<div style="margin-top:15px"><div class="rec-preview-pair"><span>Possession Pau FC</span><b>${poss}%</b></div><div class="rec-preview-bar"><i style="width:${poss}%"></i></div><div class="rec-preview-pair"><span>Possession adversaire</span><b>${100-poss}%</b></div></div>`:''}
 <div class="rec-preview-grid">${stat('shots','Tirs')}${stat('sot','Tirs cadrés')}${stat('corners','Corners')}${stat('fouls','Fautes')}</div>
 <div class="rec-preview-pair"><span>Lieu</span><b>${m.home?'Nouste Camp / domicile':'Extérieur'}</b></div>
 <p class="mu" style="font-size:11px;margin:10px 0 0">Les statistiques non renseignées restent affichées « — ». Complète-les dans « Buts et stats » de la fiche du match.</p>
 <button class="b" style="width:100%;margin-top:12px" onclick="openMatch(${i})">Ouvrir la fiche complète →</button></div>`;
}
function rec(t){
 if(openedMatch!==null){const m=S[t].matches[openedMatch];if(!m){openedMatch=null;return rec(t)}return matchDetail(t,m,openedMatch)}
 const all=S[t].matches.map((m,i)=>[m,i]).sort((a,b)=>b[0].date.localeCompare(a[0].date));
 const done=all.filter(([m])=>played(m)),wins=done.filter(([m])=>+m.sf>+m.sa).length,draws=done.filter(([m])=>+m.sf===+m.sa).length,losses=done.length-wins-draws;
 const gf=done.reduce((n,[m])=>n+(+m.sf||0),0),ga=done.reduce((n,[m])=>n+(+m.sa||0),0),upcoming=all.filter(([m])=>!played(m)).length;
 const crest=document.querySelector('.crest')?.src||'';
 const visible=all.filter(([m])=>recFilter==='all'||(recFilter==='champ'&&recType(m)==='champ')||(recFilter==='cup'&&recType(m)==='cup')||(recFilter==='friendly'&&recType(m)==='friendly'));
 const rows=visible.map(([m,i])=>{const result=!played(m)?'À jouer':+m.sf>+m.sa?'V':+m.sf===+m.sa?'N':'D',cls=result==='V'?'win':result==='N'?'draw':result==='D'?'loss':'pending',q=[m.date,m.opp,m.comp,m.home?'domicile':'extérieur'].join(' ').toLocaleLowerCase('fr');return `<tr data-match-search="${E(q)}" class="${previewMatch===i?'rec-row-selected':''}" onclick="previewRecMatch(${i})" style="cursor:pointer" title="Afficher le résumé du match"><td class="rec-date">${fd(m.date)}${m.time?`<small>${E(m.time)}</small>`:''}</td><td><span class="rec-comp ${recType(m)}">${E(m.comp||'Championnat')}</span></td><td><b>${E(m.opp||'Adversaire à définir')}</b></td><td>${m.home?'Domicile':'Extérieur'}</td><td><span class="rec-score ${cls}">${played(m)?`${E(m.sf)} – ${E(m.sa)}`:'—'}</span></td><td><span class="rec-result ${cls}">${result}</span></td><td><button class="rec-open" onclick="event.stopPropagation();openMatch(${i})" aria-label="Ouvrir le match contre ${E(m.opp)}">Voir la fiche →</button></td></tr>`}).join('');
 const filter=[['all','Tous'],['champ','Championnat'],['cup','Coupe'],['friendly','Amicaux']].map(([k,l])=>`<button class="rec-filter ${recFilter===k?'on':''}" onclick="recSetFilter('${k}')">${l}</button>`).join('');
 const hero=`<section class="rec-hero" style="border-left-color:${TCOL[t]}"><div class="rec-hero-title"><img src="${crest}" alt="Logo Pau FC"><div><h2>${t} · Matchs</h2><p>Espace équipe · Saison 2026/2027</p></div></div><div class="rec-kpis"><div><strong>${done.length}</strong><span>Matchs joués</span></div><div><strong>${wins}</strong><span>Victoires</span></div><div><strong>${draws}</strong><span>Matchs nuls</span></div><div><strong>${losses}</strong><span>Défaites</span></div><div><strong>${gf} – ${ga}</strong><span>Buts marqués / encaissés</span></div></div></section>`;
 const viewSwitch=`<div class="rec-view-switch"><button class="rec-view-btn ${recView==='list'?'on':''}" onclick="recSetView('list')">Rencontres</button><button class="rec-view-btn ${recView==='table'?'on':''}" onclick="recSetView('table')">Classement</button></div>`;
 if(recView==='table')return hero+`<section class="card rec-table-card"><div class="rec-section-head"><div>${viewSwitch}<p class="mu">Classement de la poule</p></div><span class="rec-season">${t} · 2026/2027</span></div><div class="rec-class-body">${cla(t)}</div></section>`;
 return `<section class="rec-hero" style="border-left-color:${TCOL[t]}"><div class="rec-hero-title"><img src="${crest}" alt="Logo Pau FC"><div><h2>${t} · Matchs</h2><p>Espace équipe · Saison 2026/2027</p></div></div><div class="rec-kpis"><div><strong>${done.length}</strong><span>Matchs joués</span></div><div><strong>${wins}</strong><span>Victoires</span></div><div><strong>${draws}</strong><span>Matchs nuls</span></div><div><strong>${losses}</strong><span>Défaites</span></div><div><strong>${gf} – ${ga}</strong><span>Buts marqués / encaissés</span></div></div></section>
 <div class="rec-toolbar"><div class="rec-filters">${filter}</div><div class="rec-search-row"><label class="rec-search"><span>⌕</span><input id="recSearch" placeholder="Rechercher un adversaire ou une compétition…" value="${E(recSearch)}" oninput="recSearchInput(this.value)"></label><button class="b rec-add-btn" onclick="openRecAdd('${t}')">+ Ajouter un match</button></div></div>
 <div class="rec-layout"><section class="card rec-table-card"><div class="rec-section-head"><div>${viewSwitch}<p class="mu">${all.length} rencontre(s) au calendrier · ${upcoming} à venir</p></div><span class="rec-season">${t} · 2026/2027</span></div><div class="tw"><table class="rec-table"><thead><tr><th>Date</th><th>Compétition</th><th>Adversaire</th><th>Lieu</th><th>Score</th><th>Résultat</th><th></th></tr></thead><tbody id="recRows">${rows||'<tr><td colspan="7" class="empty">Aucune rencontre dans cette catégorie.</td></tr>'}</tbody></table></div><p class="rec-foot">Sélectionne une rencontre pour accéder à sa composition, ses statistiques, sa vidéo et son bilan.</p></section>
 <aside class="rec-side">${previewMatch!==null&&S[t].matches[previewMatch]?recPreviewCard(t,S[t].matches[previewMatch],previewMatch):`<div class="card rec-summary rec-preview"><div class="rec-stadium" style="background-image:url('${STADIUM_IMAGE}')"><div class="rec-stadium-label"><small>STADE DU PAU FC</small>Nouste Camp</div></div><h3>Résumé du match</h3><p class="mu">Clique sur une rencontre dans le tableau pour afficher ici son score, sa possession, ses tirs et ses autres indicateurs.</p><div class="rec-preview-grid"><div class="rec-preview-stat"><strong>—</strong><span>Possession</span></div><div class="rec-preview-stat"><strong>—</strong><span>Tirs</span></div></div></div>`}<div class="card rec-summary"><h3>Repères de saison</h3><div class="rec-goal-line"><span>Buts marqués</span><b>${gf}</b></div><div class="rec-goal-line"><span>Buts encaissés</span><b>${ga}</b></div><div class="rec-goal-line"><span>Différence</span><b>${gf-ga>0?'+':''}${gf-ga}</b></div><div class="rec-winbar"><span style="width:${done.length?wins/done.length*100:0}%"></span><i style="width:${done.length?draws/done.length*100:0}%"></i></div><div class="rec-legend"><span>● Victoires ${wins}</span><span>● Nuls ${draws}</span><span>● Défaites ${losses}</span></div></div></aside></div>`
}
function openMatch(i){openedMatch=i;matchTab="composition";render()}
function closeMatch(){openedMatch=null;render()}
function matchPerformanceReport(t,m,i){
 const C=m.codifier||{},ev=Array.isArray(C.events)?C.events:[],pau=ev.filter(e=>(e.side||'pau')==='pau'),opp=ev.filter(e=>e.side==='opp'),teamName=t||'Pau FC',oppName=m.opp||'Adversaire';
 const count=(arr,fn)=>arr.filter(fn).length;
 const is=(arr,kind)=>count(arr,e=>e.kind===kind);
 const possessions=side=>ev.filter(e=>e.kind==='possession_start'&&e.side===side&&e.closed);
 const duration=arr=>arr.reduce((n,e)=>n+(Number(e.duration)||0),0);
 const pDur=duration(possessions('pau')),oDur=duration(possessions('opp')),totalDur=pDur+oDur;
 const pPoss=possessions('pau').length,oPoss=possessions('opp').length;
 const pct=(n,d)=>d?Math.round(n/d*100):null;
 const val=n=>n===null||n===undefined?'—':String(n);
 const shown=(arr,n)=>arr.length?n:'—';
 const pair=(a,b)=>`<div class="perf-pair"><div><b>${val(a)}</b><span>${E(teamName)}</span></div><div><b>${val(b)}</b><span>${E(oppName)}</span></div></div>`;
 const metric=(label,a,b)=>`<div class="perf-metric"><span>${label}</span>${pair(a,b)}</div>`;
 const eventText=(e)=>String(e.detail||e.label||'').toLocaleLowerCase('fr');
 const group=(arr,terms)=>count(arr,e=>!['possession_start','possession_end','action_outcome','shot_result'].includes(e.kind)&&terms.some(x=>eventText(e).includes(x)));
 const shots=arr=>count(arr,e=>e.kind==='shot'||e.kind==='goal');
 const onTarget=arr=>count(arr,e=>e.kind==='shot'&&(['cadre','but'].includes(eventText(e))||['arret','but','but_penalty'].includes(e.outcome))||e.kind==='goal');
 const goals=arr=>count(arr,e=>e.kind!=='shot_result'&&(e.kind==='goal'||e.kind==='cpa_goal'||['but','but_penalty'].includes(e.outcome)));
 const rows=[
  ['Attaques placées',shown(pau,group(pau,['att placé','attaque placée'])),shown(opp,group(opp,['att placé','attaque placée']))],
  ['Attaques rapides',shown(pau,group(pau,['att rapide','attaque rapide'])),shown(opp,group(opp,['att rapide','attaque rapide']))],
  ['Remises touche',shown(pau,group(pau,['remise touche'])),shown(opp,group(opp,['remise touche']))],
  ['Construction haute',shown(pau,group(pau,['construction haute'])),shown(opp,group(opp,['construction haute']))],
  ['Sorties basses',shown(pau,group(pau,['sortie basse','sortie de balle basse'])),shown(opp,group(opp,['sortie basse','sortie de balle basse']))],
  ['Sorties 6 mètres',shown(pau,group(pau,['6 mètres','6m','6 m'])),shown(opp,group(opp,['6 mètres','6m','6 m']))],
  ['Jeu court',group(pau,['jeu court']),group(opp,['jeu court'])],
  ['Jeu long',group(pau,['jeu long']),group(opp,['jeu long'])],
  ['Conduite de balle',group(pau,['conduite de balle']),group(opp,['conduite de balle'])],
  ['Bloc haut',group(pau,['bloc haut']),group(opp,['bloc haut'])],
  ['Bloc médian',group(pau,['bloc médian']),group(opp,['bloc médian'])],
  ['Bloc bas',group(pau,['bloc bas']),group(opp,['bloc bas'])]
 ];
 const section=(num,title,body)=>`<section class="perf-section"><header><span>${num}</span><h3>${title}</h3></header>${body}</section>`;
 const statTable=rows.map(r=>`<div class="perf-row"><span>${r[0]}</span><b>${r[1]||'—'}</b><b>${r[2]||'—'}</b></div>`).join('');
 const shotsBlock=`<div class="perf-three">${[['Tirs',shots(pau),shots(opp)],['Tirs cadrés',shown(pau,onTarget(pau)),shown(opp,onTarget(opp))],['Buts',shown(pau,goals(pau)),shown(opp,goals(opp))],['Corners',shown(pau,is(pau,'corner')),shown(opp,is(opp,'corner'))],['CPA',shown(pau,is(pau,'cpa')+is(pau,'cpa_goal')),shown(opp,is(opp,'cpa')+is(opp,'cpa_goal'))],['Buts sur CPA',shown(pau,is(pau,'cpa_goal')),shown(opp,is(opp,'cpa_goal'))]].map(x=>`<div><small>${x[0]}</small>${pair(x[1]||'—',x[2]||'—')}</div>`).join('')}</div>`;
 const zoneBlock=['Gauche','Axe','Droite'].map(z=>{const key=z.toLowerCase();const a=count(pau,e=>e.kind==='attack_zone'&&String(e.zone||e.detail).toLowerCase().includes(key)),b=count(opp,e=>e.kind==='attack_zone'&&String(e.zone||e.detail).toLowerCase().includes(key));return `<div class="perf-zone"><span>${z}</span>${pair(a||'—',b||'—')}</div>`}).join('');
 const possPct=pDur+oDur?`${pct(pDur,totalDur)} %`:'—',oppPct=pDur+oDur?`${pct(oDur,totalDur)} %`:'—';
 const missing=ev.length===0?'<p class="perf-empty">Aucune action codifiée pour ce match. Le rapport se remplira automatiquement au fur et à mesure de la codification.</p>':'';
 return `<div class="perf-report"><div class="perf-title"><div><span class="mu">RAPPORT AUTOMATIQUE · ANALYSE COMPARATIVE</span><h2>${E(teamName)} <small>vs</small> ${E(oppName)}</h2><p>${E(m.comp||'Compétition')} · ${fd(m.date)} · ${m.home?'Domicile':'Extérieur'}</p></div><div class="perf-score"><small>SCORE</small><strong>${val(m.sf)} – ${val(m.sa)}</strong></div></div>${missing}
 <div class="perf-legend"><span></span>${E(teamName)} <span></span>${E(oppName)} <em>Les tirets indiquent une donnée non codifiée.</em></div>
 <div class="perf-grid">${section('1','Possession',metric('Possessions',pPoss||'—',oPoss||'—')+metric('Part de possession',possPct,oppPct)+metric('Temps de possession',pDur?Math.round(pDur/60)+' min':'—',oDur?Math.round(oDur/60)+' min':'—'))}
 ${section('2','Sortie de balle',statTable)}
 ${section('3','Type de sortie de balle',metric('Jeu court',shown(pau,group(pau,['jeu court'])),shown(opp,group(opp,['jeu court'])))+metric('Jeu long',shown(pau,group(pau,['jeu long'])),shown(opp,group(opp,['jeu long'])))+metric('Conduite de balle',shown(pau,group(pau,['conduite de balle'])),shown(opp,group(opp,['conduite de balle']))))}
 ${section('4','Zones de progression et d’attaque',zoneBlock)}
 ${section('5','Récupérations',metric('Récupérations',shown(pau,is(pau,'block_recovery')),shown(opp,is(opp,'block_recovery')))+metric('Pertes de balle',shown(pau,is(pau,'loss')),shown(opp,is(opp,'loss'))))}
 ${section('6','Finition',shotsBlock)}
 ${section('7','Discipline et événements',metric('Cartons jaunes',shown(pau,is(pau,'ref_yellow')),shown(opp,is(opp,'ref_yellow')))+metric('Cartons rouges',shown(pau,is(pau,'ref_red')),shown(opp,is(opp,'ref_red')))+metric('Hors-jeu',shown(pau,is(pau,'ref_offside')),shown(opp,is(opp,'ref_offside'))))}</div>
 <p class="perf-foot">Rapport calculé à partir des événements enregistrés dans CODIFIER. La comparaison adversaire dépend des actions effectivement codifiées pour l’adversaire ; aucune valeur n’est estimée.</p>
 <div class="perf-actions"><button class="b" onclick="window.print()">Imprimer / Enregistrer en PDF</button></div></div>`;
}
function matchDetail(t,m,i){
 const reports=m.reports||[];
 const tabs=[['composition','Composition'],['buts','Buts et stats'],['statistiques','Statistiques'],['veo','VEO'],['codifier','CODIFIER'],['bilan','Bilan']];
 const tabNav=`<div class="match-tabs" role="tablist" aria-label="Rubriques de la fiche match">${tabs.map(([k,l])=>`<button type="button" role="tab" data-match-tab="${k}" aria-selected="${matchTab===k?'true':'false'}" class="${matchTab===k?'on':''}" onclick="setMatchTab('${k}');return false">${l}</button>`).join('')}</div>`;
 let content='';
 if(matchTab==='composition') content=matchComposition(t,m,i);
 else if(matchTab==='statistiques'){
  const cards=reports.length?reports.map((r,j)=>`<div class="card"><div class="m"><div class="o"><b>${E(r.name||'Rapport PDF')}</b><div class="mu">${r.type==='comparatif'?'Rapport comparatif':r.type==='analyse'?'Rapport d’analyse':'Autre format'} · ${E(r.pages||'')} page(s)</div></div><button class="b" onclick="showReport('${t}',${i},${j})">Consulter le PDF</button><button class="x" onclick="deleteReport('${t}',${i},${j})" aria-label="Supprimer le rapport">×</button></div><h3>Texte extrait</h3><p class="mu">Vérifie les informations avec le PDF original. Les graphiques et zones tactiques sont conservés dans le document PDF.</p><textarea style="min-height:150px" onchange="updateReportText('${t}',${i},${j},this.value)">${E(r.text||'Aucun texte détecté. Consulte le PDF original.')}</textarea></div>`).join(''):'';
  content=matchPerformanceReport(t,m,i)+`<div class="card" style="margin-top:16px"><h3 style="margin-top:0">Importer un rapport externe (facultatif)</h3><p class="mu">Tu peux toujours importer un rapport PDF provenant d’un autre logiciel. Le rapport automatique Pau FC reste affiché au-dessus.</p><div class="add"><select id="reportType"><option value="comparatif">Rapport comparatif</option><option value="analyse">Rapport d’analyse</option><option value="autre">Autre format</option></select><input id="reportPdf" type="file" accept="application/pdf,.pdf"><button class="b" onclick="importMatchPdf('${t}',${i})">Importer le PDF</button></div><p id="pdfStatus" class="mu" aria-live="polite"></p></div>${cards}`;
 } else if(matchTab==='buts'){content=matchGoals(t,m,i);
  } else if(matchTab==='veo'){
  content=`<div class="card"><h3 style="margin-top:0">Vidéo du match</h3><p class="mu">Ajoute le lien VEO de cette rencontre. La vidéo s’ouvre dans un nouvel onglet : VEO peut refuser l’affichage intégré dans Pau FC Performance.</p><div class="add"><input id="veoUrl" style="flex:1" placeholder="https://app.veo.co/..." value="${E(m.veoUrl||'')}"><button class="b" onclick="saveVeo('${t}',${i})">Enregistrer le lien</button>${http(m.veoUrl)?`<a class="b" href="${E(m.veoUrl)}" target="_blank" rel="noopener noreferrer">Ouvrir la vidéo ↗</a>`:''}</div><p class="cod-hint">La fenêtre CODIFIER reste dans Pau FC Performance. Le temps vidéo doit être reporté manuellement ou saisi au clavier ; l’application ne lit pas automatiquement la position de lecture VEO.</p></div>`;
 } else if(matchTab==='codifier'){content=matchCodifier(t,m,i);
 } else content=matchBilan(t,m,i);
 return `<button class="b" onclick="closeMatch()">← Retour aux matchs</button><div class="card" style="margin-top:12px"><p class="mu">${E(m.comp||'Match')}</p><h2 style="margin:4px 0">${E(t)} · ${E(m.opp)}</h2><div class="mu">${fd(m.date)}${m.time?' · '+E(m.time):''} · ${m.home?'Domicile':'Extérieur'}${lk(m)}</div><h2 style="font-size:36px;margin-top:8px">${played(m)?E(m.sf)+' – '+E(m.sa):'À jouer'}</h2><div class="add"><span class="mu">Score</span><input class="n" type="number" min="0" aria-label="Buts ${E(t)}" value="${m.sf}" onchange="setS('${t}',${i},'sf',this.value)"> - <input class="n" type="number" min="0" aria-label="Buts adverses" value="${m.sa}" onchange="setS('${t}',${i},'sa',this.value)"></div></div>${tabNav}${content}`
}
const COD_ACTIONS=[
 {id:'pos_pau',label:'POSSESSION PAU',sub:'Début de séquence',kind:'possession_start',side:'pau',color:'cod-blue',key:'1'},
 {id:'pos_opp',label:'POSSESSION ADV.',sub:'Début de séquence',kind:'possession_start',side:'opp',color:'cod-blue',key:'2'},
 {id:'pos_end',label:'FIN POSSESSION',sub:'Clôture la séquence',kind:'possession_end',color:'cod-dark',key:'3'},
 {id:'entry',label:'ENTRÉE 30 M',sub:'Zone de progression',kind:'entry',color:'cod-green',key:'4'},
 {id:'shot',label:'TIR',sub:'Résultat du tir',kind:'shot',color:'cod-red',key:'5'},
 {id:'cross',label:'CENTRE',sub:'Action de centre',kind:'cross',color:'cod-orange',key:'6'},
 {id:'corner',label:'CORNER',sub:'Côté du corner',kind:'corner',color:'cod-purple',key:'7'},
 {id:'recover',label:'RÉCUPÉRATION',sub:'Changement de possession',kind:'recovery',color:'cod-teal',key:'8'},
 {id:'loss',label:'PERTE DE BALLE',sub:'Changement de possession',kind:'loss',color:'cod-red',key:'9'},
 {id:'freekick',label:'COUP FRANC',sub:'Phase arrêtée',kind:'freekick',color:'cod-gold',key:'0'},
 {id:'goal',label:'BUT',sub:'Événement but',kind:'goal',color:'cod-red',key:'b'}
];
function codTimeSec(m){const c=(m.codifier&&m.codifier.clock)||{};if(c.cursorActive&&Number.isFinite(+c.cursorSec))return Math.max(0,+c.cursorSec);if(c.running){const base=Number(c.elapsedSec)||0;return Math.floor(base+(Date.now()-(Number(c.startedAt)||Date.now()))/1000)}const raw=String(c.value||'00:00');const z=raw.match(/^(\d{1,3}):(\d{2})$/);return z?Math.max(0,+z[1]*60+Math.min(59,+z[2])):0}
function codAbsSec(period,sec){return (period===2?2700:0)+Math.max(0,Number(sec)||0)}
function codClockValue(m){const C=codState(m),sec=codTimeSec(m);C.clock.value=codFmt(sec);return C.clock.value}
function codKickoff(t,i){const m=S[t].matches[i],C=codState(m),c=C.clock;c.cursorActive=false;delete c.cursorSec;if(c.running){toast('Le chronomètre est déjà en marche.');return}c.elapsedSec=codTimeSec(m);c.startedAt=Date.now();c.running=true;C.events.push({id:'cod_'+Date.now()+'_ko',sec:c.elapsedSec,period:c.period||1,minute:Math.floor(c.elapsedSec/60)+((c.period||1)===2?45:0),kind:'kickoff',side:'pau',detail:'Chronomètre démarré',createdAt:new Date().toISOString()});save();render()}
function codPause(t,i){const m=S[t].matches[i],C=codState(m),c=C.clock;if(!c.running)return;c.elapsedSec=codTimeSec(m);c.value=codFmt(c.elapsedSec);c.running=false;delete c.startedAt;if(C.activePossession){const active=C.events.find(x=>x.id===C.activePossession);if(active){active.duration=Math.max(0,codAbsSec(c.period||1,c.elapsedSec)-codAbsSec(active.period,active.sec));active.endSec=c.elapsedSec;active.closed=true}C.events.push({id:'cod_'+Date.now()+'_end',sec:c.elapsedSec,period:c.period||1,minute:Math.floor(c.elapsedSec/60)+((c.period||1)===2?45:0),kind:'possession_end',side:'pau',detail:'Clôture automatique à la pause',createdAt:new Date().toISOString()});C.activePossession=null}codSyncStats(t,m);save();render()}
setInterval(()=>{try{if(openedMatch===null)return;const t=route(),m=S[t]?.matches?.[openedMatch];if(!m)return;const C=codState(m),c=C.clock;if(!c.running)return;const sec=codTimeSec(m),v=codFmt(sec);const input=document.querySelector('[data-cod-clock]');if(input)input.value=v;const display=document.querySelector('[data-cod-clock-display]');if(display)display.textContent=v;if(sec%5===0){c.value=v;c.elapsedSec=sec;c.startedAt=Date.now();save()}}catch(e){}},1000)
function codFmt(sec){sec=Math.max(0,Math.floor(+sec||0));return Math.floor(sec/60)+':'+String(sec%60).padStart(2,'0')}
function codState(m){m.codifier=m.codifier||{clock:{value:'00:00',period:1},events:[],activePossession:null,mode:'code'};m.codifier.mode=m.codifier.mode||'code';m.codifier.clock=m.codifier.clock||{value:'00:00',period:1};m.codifier.events=m.codifier.events||[];return m.codifier}
function codSetClock(t,i,field,value){const m=S[t].matches[i],c=codState(m).clock;if(c.running){toast('Mets le chronomètre en pause avant de modifier le temps ou la période.');render();return}if(field==='value'){c.elapsedSec=0;const z=String(value||'').trim();if(!/^\d{1,3}:\d{2}$/.test(z)||+z.split(':')[1]>59){toast('Temps attendu au format mm:ss.');render();return}c.value=z}else{c.period=+value===2?2:1;c.value='00:00';c.elapsedSec=0}save();render()}
const codNm=(m,sd)=>sd==='opp'?(m.opp||'Adversaire'):'Pau FC';
function codEv(sec,period,o){return Object.assign({sec,period,minute:Math.floor(sec/60)+(period===2?45:0),createdAt:new Date().toISOString()},o)}
function codCloseActive(C,sec,period,pred){const a=C.activePossession&&C.events.find(x=>x.id===C.activePossession);if(a&&pred(a)){a.duration=Math.max(0,codAbsSec(period,sec)-codAbsSec(a.period,a.sec));a.endSec=sec;a.closed=true;C.activePossession=null}return a}
function codOpenPoss(m,C,sec,period,sd,detail,id){const s=codEv(sec,period,{id,kind:'possession_start',type:'start',side:sd,detail:'Début possession '+codNm(m,sd)+' · '+detail});C.events.push(s);C.activePossession=s.id}
function codScore(m,sd,delta){const f=sd==='opp'?'sa':'sf';m[f]=Math.max(0,(+m[f]||0)+delta)}
function codConstruction(t,i,kind,label,category='construction',sd='pau'){const m=S[t].matches[i],C=codState(m),sec=codTimeSec(m),period=C.clock.period||1,id='cod_'+Date.now()+'_build';const event=codEv(sec,period,{id,kind:category,side:sd,detail:label});codCloseActive(C,sec,period,a=>a.side!==sd);if(!C.activePossession)codOpenPoss(m,C,sec,period,sd,label,id+'_pos');C.events.push(event);codSyncStats(t,m);save();render()}
function codSdbZone(t,i,zone,label,sd='pau'){const m=S[t].matches[i],C=codState(m),sec=codTimeSec(m),period=C.clock.period||1,stamp='cod_'+Date.now()+'_sdb';codCloseActive(C,sec,period,a=>a.side!==sd);if(!C.activePossession)codOpenPoss(m,C,sec,period,sd,'SDB '+label,stamp+'_pos');C.events.push(codEv(sec,period,{id:stamp,kind:'sdb_zone',side:sd,zone,detail:'Début SDB · '+label}));codSyncStats(t,m);save();render()}
function codAttackZone(t,i,zone,label,sd='pau'){const m=S[t].matches[i],C=codState(m),sec=codTimeSec(m),period=C.clock.period||1;const active=C.activePossession&&C.events.find(x=>x.id===C.activePossession);if(!active||active.side!==sd){toast('Enregistre d’abord la construction et la sortie de balle pour ouvrir une possession de '+codNm(m,sd)+'.');return}C.events.push(codEv(sec,period,{id:'cod_'+Date.now()+'_attackzone',kind:'attack_zone',side:sd,zone,phase:'attaque',detail:'Zone d’attaque · '+label}));codSyncStats(t,m);save();render()}
function codBlockRecovery(t,i,zone,label,sd='pau'){const m=S[t].matches[i],C=codState(m),sec=codTimeSec(m),period=C.clock.period||1,stamp='cod_'+Date.now()+'_block';codCloseActive(C,sec,period,a=>a.side!==sd);const event=codEv(sec,period,{id:stamp,kind:'block_recovery',side:sd,zone,detail:'Récupération · '+label});C.events.push(event);if(!C.activePossession)codOpenPoss(m,C,sec,period,sd,label,stamp+'_pos');codSyncStats(t,m);save();render()}
function codFinish(t,i,result,label,sd='pau'){const m=S[t].matches[i],C=codState(m),sec=codTimeSec(m),period=C.clock.period||1,stamp='cod_'+Date.now()+'_finish';codCloseActive(C,sec,period,a=>a.side!==sd);if(!C.activePossession)codOpenPoss(m,C,sec,period,sd,'attaque / finition',stamp+'_pos');C.events.push(codEv(sec,period,{id:stamp,kind:'shot',side:sd,detail:result,phase:'finition',attack:true,successfulExit:true,label}));codSyncStats(t,m);save();render()}
function codSetPiece(t,i,type,label,sd='pau'){const m=S[t].matches[i],C=codState(m),sec=codTimeSec(m),period=C.clock.period||1,stamp='cod_'+Date.now()+'_setpiece';codCloseActive(C,sec,period,a=>a.side===sd);C.activePossession=null;const event=codEv(sec,period,{id:stamp,kind:type==='corner'?'corner':type==='but_cpa'?'cpa_goal':'cpa',side:sd,detail:label,attackSuccess:true});if(type==='but_cpa'){codScore(m,sd,1);event.scoreApplied=true}C.events.push(event);codSyncStats(t,m);save();render();if(type==='but_cpa')toast('BUT CPA : score de '+codNm(m,sd)+' actualisé.');else toast(label+' enregistré : attaque réussie.')}
function codOutcome(t,i,success,sd='pau'){const m=S[t].matches[i],C=codState(m),ev=C.events,activeIndex=ev.findIndex(e=>e.id===C.activePossession),act=activeIndex>=0?ev[activeIndex]:null,start=act&&act.side===sd?activeIndex:-1;const eligible=e=>['sdb_zone','attack_zone','cpa','corner','cpa_goal','construction','sortie_balle','type_sdb'].includes(e.kind)&&(e.side||'pau')===sd;let target=null;for(let n=ev.length-1;n>start;n--){if(eligible(ev[n])&&!ev[n].outcome){target=ev[n];break}}if(!target){toast('Aucune SDB, attaque ou CPA en cours à qualifier pour '+codNm(m,sd)+'.');return}const sec=codTimeSec(m),period=C.clock.period||1,label=success?'RÉUSSI':'ÉCHEC';target.outcome=success?'success':'failure';target.outcomeLabel=label;target.actionEnded=true;ev.push(codEv(sec,period,{id:'cod_'+Date.now()+'_outcome',kind:'action_outcome',side:sd,detail:label+' · '+target.detail,success,relatedId:target.id,actionEnds:true}));codSyncStats(t,m);save();render();toast(label+' : action terminée.')}
function codEndPossession(t,i,sd='pau'){const m=S[t].matches[i],C=codState(m),sec=codTimeSec(m),period=C.clock.period||1;const active=C.activePossession&&C.events.find(x=>x.id===C.activePossession);if(!active){toast('Aucune possession en cours à clôturer.');return}if(active.side!==sd){toast('La possession en cours est celle de '+codNm(m,active.side)+'.');return}active.duration=Math.max(0,codAbsSec(period,sec)-codAbsSec(active.period,active.sec));active.endSec=sec;active.closed=true;C.events.push(codEv(sec,period,{id:'cod_'+Date.now()+'_pos_end',kind:'possession_end',side:sd,detail:'FIN DE POSSESSION · '+(sd==='opp'?(m.opp||'Adversaire'):t),type:'end',relatedId:active.id}));C.activePossession=null;codSyncStats(t,m);save();render();toast('Possession terminée.')}
function codArbitrage(t,i,type,label,sd='pau'){const m=S[t].matches[i],C=codState(m),sec=codTimeSec(m),period=C.clock.period||1,stamp='cod_'+Date.now()+'_ref_'+type;const a=codCloseActive(C,sec,period,()=>true);if(a)a.endedBy=type;C.activePossession=null;C.events.push(codEv(sec,period,{id:stamp,kind:'ref_'+type,side:sd,detail:label,actionEnds:true,attackSuccess:type==='offside'?false:null}));codSyncStats(t,m);save();render();toast(type==='offside'?'Hors-jeu '+codNm(m,sd)+' : action terminée, attaque échouée.':label+' '+(sd==='opp'?'adversaire':'Pau FC')+' : action terminée.')}
function codShotOutcome(t,i,outcome,label,sd='pau'){const m=S[t].matches[i],C=codState(m),events=C.events;const shot=[...events].reverse().find(e=>e.kind==='shot'&&(e.side||'pau')===sd&&!e.outcome);if(!shot){toast('Enregistre d’abord une tentative dans FINITION (CADRÉ, NON CADRÉ ou CONTRÉ) pour '+codNm(m,sd)+'.');return}const stamp='cod_'+Date.now()+'_shotresult';shot.outcome=outcome;shot.outcomeLabel=label;shot.outcomeAt=stamp;if(['but','but_penalty'].includes(outcome)){codScore(m,sd,1);shot.scoreApplied=true}events.push(codEv(codTimeSec(m),C.clock.period||1,{id:stamp,kind:'shot_result',side:sd,detail:label,outcome,shotId:shot.id,scoreApplied:!!shot.scoreApplied}));codSyncStats(t,m);save();render();if(['but','but_penalty'].includes(outcome))toast('But '+codNm(m,sd)+' : score actualisé.')}

function codAdd(t,i,kind,side,detail){const m=S[t].matches[i],C=codState(m),a=COD_ACTIONS.find(x=>x.kind===kind);if(!a)return;const sec=codTimeSec(m),period=C.clock.period||1;let event={id:'cod_'+Date.now()+'_'+Math.random().toString(36).slice(2,7),sec,period,minute:Math.floor(sec/60)+(period===2?45:0),kind,side:side||'pau',detail:detail||'',createdAt:new Date().toISOString()};
 if(kind==='kickoff'){toast('Utilise le bouton COUP D’ENVOI du chronomètre pour lancer le temps de jeu.');return}
 if(kind==='possession_start'){if(C.activePossession){toast('Une possession est déjà ouverte. Termine-la avant d’en commencer une autre.');return}C.activePossession=event.id;event.type='start'}
 if(kind==='recovery'||kind==='loss'){if(C.activePossession){const active=C.events.find(x=>x.id===C.activePossession);if(active){active.duration=Math.max(0,codAbsSec(period,sec)-codAbsSec(active.period,active.sec));active.endSec=sec;active.closed=true}}C.activePossession=null;const nextSide=kind==='loss'?(side==='opp'?'pau':'opp'):(side||'pau');const next={...event,id:event.id+'_pos',kind:'possession_start',side:nextSide,type:'start',detail:(kind==='recovery'?'Récupération · ':'Perte · ')+(detail||'')};C.events.push(event);C.events.push(next);C.activePossession=next.id;codSyncStats(t,m);save();render();return}
 if(kind==='possession_end'){if(!C.activePossession){toast('Aucune possession en cours à clôturer.');return}const active=C.events.find(x=>x.id===C.activePossession);if(active){active.duration=Math.max(0,codAbsSec(period,sec)-codAbsSec(active.period,active.sec));active.endSec=sec;active.closed=true}event.type='end';C.activePossession=null}
 C.events.push(event);codSyncStats(t,m);save();render();}
function codSyncStats(t,m){const C=codState(m),ev=C.events;m.ms=m.ms||{};const keys=['shots','sot','corners','poss'];if(!C.previousMs&&ev.length)C.previousMs=Object.fromEntries(keys.map(k=>[k,m.ms[k]?JSON.parse(JSON.stringify(m.ms[k])):null]));if(!ev.length){if(C.previousMs){keys.forEach(k=>{if(C.previousMs[k])m.ms[k]=C.previousMs[k];else delete m.ms[k]});delete C.previousMs}return}const count=(kind,side)=>ev.filter(e=>e.kind===kind&&(e.side||'pau')===side).length;m.ms.shots={...(m.ms.shots||{}),f:count('shot','pau')+count('goal','pau'),a:count('shot','opp')+count('goal','opp')};m.ms.sot={...(m.ms.sot||{}),f:ev.filter(e=>e.kind==='shot'&&e.side==='pau'&&(['cadre','but'].includes(e.detail)||['arret','but','but_penalty'].includes(e.outcome))).length+ev.filter(e=>e.kind==='goal'&&e.side==='pau').length,a:ev.filter(e=>(e.kind==='shot'||e.kind==='goal')&&e.side==='opp'&&(['cadre','but'].includes(e.detail)||['arret','but','but_penalty'].includes(e.outcome))).length};m.ms.corners={...(m.ms.corners||{}),f:count('corner','pau'),a:count('corner','opp')};const poss=side=>ev.filter(e=>e.kind==='possession_start'&&e.side===side&&e.closed).reduce((n,e)=>n+(e.duration||0),0);const p=poss('pau'),o=poss('opp');if(p+o>0)m.ms.poss={...(m.ms.poss||{}),f:Math.round(p/(p+o)*100),a:Math.round(o/(p+o)*100)}}
function codUndoShotGoal(m,shot){if(shot&&shot.scoreApplied){codScore(m,shot.side,-1);delete shot.scoreApplied;}}
function codDelete(t,i,id){const m=S[t].matches[i],C=codState(m);const e=C.events.find(x=>x.id===id);if(!e)return;if(e.scoreApplied&&e.kind==='cpa_goal'){codScore(m,e.side,-1);}
if(e.kind==='shot_result'&&e.shotId){const shot=C.events.find(x=>x.id===e.shotId);if(shot){codUndoShotGoal(m,shot);delete shot.outcome;delete shot.outcomeLabel;delete shot.outcomeAt;}}if(e.kind==='shot'){const result=C.events.find(x=>x.kind==='shot_result'&&x.shotId===id);if(result){codUndoShotGoal(m,e);C.events=C.events.filter(x=>x.id!==result.id);}}if(e.kind==='possession_start'&&C.activePossession===id)C.activePossession=null;if(e.kind==='possession_end'){const prev=[...C.events].reverse().find(x=>x.kind==='possession_start'&&x.closed);if(prev){prev.closed=false;delete prev.duration;delete prev.endSec;C.activePossession=prev.id}}C.events=C.events.filter(x=>x.id!==id);codSyncStats(t,m);save();render()}
function codEditTime(t,i,id,value){const m=S[t].matches[i],e=codState(m).events.find(x=>x.id===id);if(!e)return;const z=String(value||'').match(/^(\d{1,3}):(\d{2})$/);if(!z||+z[2]>59){toast('Temps attendu au format mm:ss.');render();return}e.sec=+z[1]*60+ +z[2];e.minute=Math.floor(e.sec/60)+(e.period===2?45:0);save();render()}
function codSetHotkey(t,i,id,value){
 const m=S[t].matches[i],C=codState(m),key=String(value||'').trim().toLowerCase();
 if(!key){toast('Choisis une touche pour cette action.');render();return}
 if(key.length!==1||[' ','backspace','delete','enter','tab','escape'].includes(key)){toast('Utilise une seule touche (lettre, chiffre ou symbole).');render();return}
 const duplicate=COD_ACTIONS.find(a=>a.id!==id&&(C.hotkeys?.[a.id]||a.key).toLowerCase()===key);
 if(duplicate){toast('Cette touche est déjà attribuée à « '+duplicate.label+' ».');render();return}
 C.hotkeys=C.hotkeys||{};C.hotkeys[id]=key;save();render();toast('Raccourci enregistré : '+key.toUpperCase());
}
function codResetHotkeys(t,i){const C=codState(S[t].matches[i]);delete C.hotkeys;save();render();toast('Raccourcis par défaut restaurés.')}
function codHotkeyPanel(t,m,i){
 const C=codState(m),bindings=C.hotkeys||{};
 return `<div class="card"><div class="cod-head"><div><h3 style="margin:0">Raccourcis clavier personnalisables</h3><p class="cod-hint">Clique dans une case, appuie sur la touche souhaitée, puis valide. Chaque touche ne peut être attribuée qu’à une seule action.</p></div><button class="b" onclick="codResetHotkeys('${t}',${i})">Réinitialiser</button></div><div class="tw"><table class="data-table"><thead><tr><th>Action</th><th>Touche actuelle</th><th>Nouvelle touche</th></tr></thead><tbody>${COD_ACTIONS.map(a=>{const key=bindings[a.id]||a.key;return `<tr><td><b>${E(a.label)}</b></td><td><kbd>${E(key.toUpperCase())}</kbd></td><td><input aria-label="Nouvelle touche pour ${E(a.label)}" maxlength="1" value="${E(key)}" style="width:64px;text-align:center;text-transform:uppercase" onkeydown="if(event.key==='Enter'){event.preventDefault();codSetHotkey('${t}',${i},'${a.id}',this.value)}" onchange="codSetHotkey('${t}',${i},'${a.id}',this.value)"></td></tr>`}).join('')}</tbody></table></div><p class="mu">Les raccourcis sont enregistrés pour cette fiche de match. Ils sont actifs en mode CODE uniquement.</p></div>`;
}
function codHotkey(e,t,i){if((codState(S[t].matches[i]).mode||'code')!=='code')return;if(e.ctrlKey||e.metaKey||e.altKey)return;const tag=(e.target&&e.target.tagName||'').toLowerCase();if(['input','textarea','select'].includes(tag)||e.target?.isContentEditable)return;const m=S[t].matches[i],C=codState(m),bindings=C.hotkeys||{};const key=e.key.toLowerCase(),a=COD_ACTIONS.find(x=>(bindings[x.id]||x.key).toLowerCase()===key);if(!a)return;e.preventDefault();let detail='';if(a.kind==='shot'){detail=prompt('Résultat du tir : cadre, hors cadre, contré ou but','cadre');if(!detail)return;detail=detail.toLowerCase()}else if(a.kind==='entry'){detail=prompt('Zone : gauche, axe ou droite','axe');if(!detail)return;detail=detail.toLowerCase()}else if(a.kind==='corner'){detail=prompt('Côté : gauche ou droite','gauche');if(!detail)return;detail=detail.toLowerCase()}codAdd(t,i,a.kind,a.side,detail)}

const COD_TIMELINE_ROWS=['POSSESSION PAU','POSSESSION ADV.','CONSTRUCTION','ATT PLACÉ','ATT RAPIDE','REMISE TOUCHE','CONSTRUCTION HAUTE','SORTIE BASSE','SORTIE 6 MÈTRES','CONDUITE DE BALLE','JEU COURT','JEU LONG','ZONE DÉPART SDB · GAUCHE','ZONE DÉPART SDB · AXE','ZONE DÉPART SDB · DROITE','BLOC BAS','BLOC MÉDIAN','BLOC HAUT','ZONE ATTAQUE · GAUCHE','ZONE ATTAQUE · AXE','ZONE ATTAQUE · DROITE','CADRÉ','NON CADRÉ','CONTRÉ','ARRÊT','BUT','BUT PENALTY','BALLON SURFACE','CPA','CORNER','BUT CPA','RÉUSSI','ÉCHEC','FIN DE POSSESSION','CARTON JAUNE','CARTON ROUGE','HORS-JEU','FAUTE','COUP D’ENVOI','ENTRÉE 30 M','TIR','CENTRE','RÉCUPÉRATION','PERTE DE BALLE','COUP FRANC'];
function codTimelineSeek(t,i,absolute){const m=S[t].matches[i],C=codState(m),c=C.clock;if(c.running){c.elapsedSec=codTimeSec(m);c.value=codFmt(c.elapsedSec);c.running=false;delete c.startedAt;}const abs=Math.max(0,Math.min(5400,Math.round((+absolute||0)*100)/100));c.period=abs>=2700?2:1;c.cursorSec=abs-(c.period===2?2700:0);c.cursorActive=true;c.value=codFmt(c.cursorSec);const pct=abs/5400*100;const line=document.querySelector('[data-cod-playhead]');if(line)line.style.left=pct+'%';const value=document.querySelector('[data-cod-seek-value]');if(value)value.textContent=(c.period===2?'2e':'1re')+' · '+codFmtCentisec(c.cursorSec);const clock=document.querySelector('[data-cod-clock-display]');if(clock)clock.textContent=codFmt(c.cursorSec);const input=document.querySelector('[data-cod-clock]');if(input)input.value=codFmt(c.cursorSec);const period=document.querySelector('.cod-period');if(period)period.value=String(c.period);const range=document.querySelector('[data-cod-timeline-seek]');if(range&&range.value!==String(abs))range.value=String(abs);save();}
function codTimelineResume(t,i){const m=S[t].matches[i],c=codState(m).clock;c.cursorActive=false;delete c.cursorSec;save();render();}
function codTimelinePointerDown(e,t,i){if(e.target&&e.target.closest&&e.target.closest('.cod-timeline-marker'))return;const track=e.currentTarget;if(!track)return;e.preventDefault();const update=ev=>{const r=track.getBoundingClientRect(),x=Math.max(0,Math.min(r.width,ev.clientX-r.left));codTimelineSeek(t,i,Math.round(x/r.width*5400));};update(e);const move=ev=>update(ev);const end=()=>{document.removeEventListener('pointermove',move);document.removeEventListener('pointerup',end);};document.addEventListener('pointermove',move);document.addEventListener('pointerup',end,{once:true});}
function codTimelineName(e){const d=String(e.detail||'');if(e.kind==='possession_start')return e.side==='opp'?'POSSESSION ADV.':'POSSESSION PAU';if(e.kind==='possession_end')return 'FIN DE POSSESSION';if(e.kind==='construction'||e.kind==='sortie_balle'||e.kind==='type_sdb')return d.toUpperCase();if(e.kind==='sdb_zone')return 'ZONE DÉPART SDB · '+String(e.zone||'').toUpperCase();if(e.kind==='attack_zone')return 'ZONE ATTAQUE · '+String(e.zone||'').toUpperCase();if(e.kind==='block_recovery')return d.toUpperCase().replace('RÉCUPÉRATION · ','');if(e.kind==='shot')return d.toUpperCase();if(e.kind==='shot_result')return d.toUpperCase();if(e.kind==='goal')return 'BUT';if(e.kind==='cpa')return 'CPA';if(e.kind==='corner')return 'CORNER';if(e.kind==='cpa_goal')return 'BUT CPA';if(e.kind==='action_outcome')return e.success?'RÉUSSI':'ÉCHEC';if(e.kind==='kickoff')return 'COUP D’ENVOI';if(e.kind==='entry')return 'ENTRÉE 30 M';if(e.kind==='cross')return 'CENTRE';if(e.kind==='recovery')return 'RÉCUPÉRATION';if(e.kind==='loss')return 'PERTE DE BALLE';if(e.kind==='freekick')return 'COUP FRANC';if(e.kind==='ref_yellow')return 'CARTON JAUNE';if(e.kind==='ref_red')return 'CARTON ROUGE';if(e.kind==='ref_offside')return 'HORS-JEU';if(e.kind==='ref_foul')return 'FAUTE';return d.toUpperCase()||e.kind.toUpperCase()}
function codTimelineSelect(t,i,id){const e=codState(S[t].matches[i]).events.find(x=>x.id===id);if(e)toast(`${e.period===2?'2e':'1re'} mi-temps · ${codFmt(e.sec)} · ${codTimelineName(e)} · ${e.detail||''}`)}
function codTimelineSetZoom(t,i,next,anchorX){const m=S[t].matches[i],C=codState(m),wrap=document.querySelector('.cod-timeline-wrap');let anchorRatio=0;if(wrap){const rect=wrap.getBoundingClientRect(),x=anchorX==null?rect.width/2:Math.max(0,Math.min(rect.width,anchorX-rect.left));anchorRatio=(wrap.scrollLeft+x)/Math.max(1,wrap.scrollWidth)}C.timelineZoom=Math.max(.5,Math.min(120,+next.toFixed(3)));save();render();requestAnimationFrame(()=>{const nw=document.querySelector('.cod-timeline-wrap');if(nw){const rect=nw.getBoundingClientRect(),x=anchorX==null?rect.width/2:Math.max(0,Math.min(rect.width,anchorX-rect.left));nw.scrollLeft=Math.max(0,anchorRatio*nw.scrollWidth-x)}})}
function codTimelineZoom(t,i,direction){const z=codState(S[t].matches[i]).timelineZoom||1;codTimelineSetZoom(t,i,direction===0?1:z*(direction>0?1.25:1/1.25))}
function codTimelineWheel(e,t,i){if(!(e.ctrlKey||e.metaKey))return;e.preventDefault();const z=codState(S[t].matches[i]).timelineZoom||1;codTimelineSetZoom(t,i,z*Math.exp(-e.deltaY*.0025),e.clientX)}
function codTimelineGestureStart(e,t,i){const C=codState(S[t].matches[i]);C._gestureZoomStart=C.timelineZoom||1;C._gestureAnchorX=e.clientX||null}
function codTimelineGestureChange(e,t,i){const C=codState(S[t].matches[i]);if(!C._gestureZoomStart)return;e.preventDefault();codTimelineSetZoom(t,i,C._gestureZoomStart*(Number(e.scale)||1),C._gestureAnchorX)}
function codTimelineGestureEnd(e,t,i){const C=codState(S[t].matches[i]);delete C._gestureZoomStart;delete C._gestureAnchorX}
function codFmtCentisec(sec){const n=Math.max(0,Math.round((+sec||0)*100)),whole=Math.floor(n/100),cs=n%100,h=Math.floor(whole/3600),m=Math.floor(whole%3600/60),r=whole%60;return [h,m,r].map(v=>String(v).padStart(2,'0')).join(':')+','+String(cs).padStart(2,'0')}
function codTimelineRulerTime(sec){const s=Math.max(0,Math.floor(sec)),h=Math.floor(s/3600),m=Math.floor(s%3600/60),r=s%60;return [h,m,r].map(v=>String(v).padStart(2,'0')).join(':')+',00'}
function codTimelineColor(e){const k=e.kind||'',d=String(e.detail||'').toUpperCase();if(['ref_yellow','ref_red','ref_offside','ref_foul','action_outcome','possession_end'].includes(k))return 'c-ref';if(k==='possession_start')return 'c-possession';if(k==='construction'||k==='sortie_balle'||k==='type_sdb')return 'c-construction';if(k==='sdb_zone')return 'c-zone';if(k==='block_recovery')return 'c-block';if(['attack_zone','shot','shot_result','goal','cpa','corner','cpa_goal'].includes(k))return 'c-attack';if(k==='kickoff')return 'c-possession';if(e.side==='opp')return 'opp';return 'pau'}
function codTimelineColor(e){if(e.kind==='possession_start')return e.side==='opp'?'#073b8c':'#2457a6';if(['construction','sortie_balle','type_sdb'].includes(e.kind))return '#bd3434';if(e.kind==='sdb_zone')return '#b76a16';if(e.kind==='block_recovery')return '#16764b';if(['attack_zone','shot','shot_result','goal','cpa','corner','cpa_goal','entry','cross','recovery','loss','freekick'].includes(e.kind))return '#38a9df';if(['ref_yellow','ref_red','ref_offside','ref_foul','action_outcome','possession_end'].includes(e.kind))return '#d9dee5';return '#2457a6'}
function codTimelineTextColor(e){return ['ref_yellow','ref_red','ref_offside','ref_foul','action_outcome','possession_end'].includes(e.kind)?'#263445':'#ffffff'}

function codSetMode(t,i,mode){
 const m=S[t].matches[i],C=codState(m),c=C.clock;
 if(mode==='edition'){
   if(c.running){c.elapsedSec=codTimeSec(m);c.value=codFmt(c.elapsedSec);c.running=false;delete c.startedAt;}
   c.cursorActive=false;delete c.cursorSec;
   C.mode='edition';C.sorterSelection=C.sorterSelection||[];
   save();render();return;
 }
 C.mode='code';C.sorterSelection=[];
 c.cursorActive=false;delete c.cursorSec;
 if(!c.running){c.elapsedSec=codTimeSec(m);c.startedAt=Date.now();c.running=true;}
 save();render();
}
function codTimelineMarkerClick(t,i,id){
 const C=codState(S[t].matches[i]);
 if((C.mode||'code')!=='edition')return;
 codSorterToggleEvent(t,i,id);
}
function codDeleteSelected(t,i){
 const C=codState(S[t].matches[i]),ids=[...(C.sorterSelection||[])];
 if(!ids.length)return;
 if(!confirm(`Supprimer ${ids.length} action(s) sélectionnée(s) ?`))return;
 ids.forEach(id=>codDelete(t,i,id));
 C.sorterSelection=[];save();render();
}
function codSorterToggleEvent(t,i,id){const C=codState(S[t].matches[i]);C.sorterSelection=C.sorterSelection||[];C.sorterSelection=C.sorterSelection.includes(id)?C.sorterSelection.filter(x=>x!==id):[...C.sorterSelection,id];render()}
function codSorterSelectRow(t,i,label){const C=codState(S[t].matches[i]);if((C.mode||'code')!=='edition')return;const ids=C.events.filter(e=>codTimelineName(e)===label).map(e=>e.id);C.sorterSelection=C.sorterSelection||[];const all=ids.length&&ids.every(id=>C.sorterSelection.includes(id));C.sorterSelection=all?C.sorterSelection.filter(id=>!ids.includes(id)):[...new Set([...C.sorterSelection,...ids])];render()}
function codSorterQueue(t,i){const C=codState(S[t].matches[i]);if((C.mode||'code')!=='edition'){toast('Passe en mode ÉDITION pour envoyer des actions au Trieur.');return}C.sorterItems=C.sorterItems||[];C.sorterSelection=C.sorterSelection||[];C.sorterItems=[...new Set([...C.sorterItems,...C.sorterSelection])];C.sorterSelection=[];C.sorterOpen=true;document.body.classList.add('cod-sorter-open');save();render()}
function codSorterToggle(t,i){const C=codState(S[t].matches[i]);C.sorterOpen=!C.sorterOpen;document.body.classList.toggle('cod-sorter-open',C.sorterOpen);render();if(C.sorterOpen)requestAnimationFrame(()=>document.querySelector('.cod-sorter-backdrop')?.focus())}
function codSorterDraft(t,i,id,field,value){const C=codState(S[t].matches[i]);C.sorterDrafts=C.sorterDrafts||{};C.sorterDrafts[id]=C.sorterDrafts[id]||{};C.sorterDrafts[id][field]=value}
function codSorterApplyLabel(e,label){
 const map={'POSSESSION PAU':['possession_start',''],'POSSESSION ADV.':['possession_start',''],'CONSTRUCTION':['construction','CONSTRUCTION'],'ATT PLACÉ':['construction','ATT PLACÉ'],'ATT RAPIDE':['construction','ATT RAPIDE'],'REMISE TOUCHE':['construction','REMISE TOUCHE'],'CONSTRUCTION HAUTE':['sortie_balle','CONSTRUCTION HAUTE'],'SORTIE BASSE':['sortie_balle','SORTIE BASSE'],'SORTIE 6 MÈTRES':['sortie_balle','SORTIE 6 MÈTRES'],'CONDUITE DE BALLE':['type_sdb','CONDUITE DE BALLE'],'JEU COURT':['type_sdb','JEU COURT'],'JEU LONG':['type_sdb','JEU LONG'],'BLOC BAS':['block_recovery','BLOC BAS'],'BLOC MÉDIAN':['block_recovery','BLOC MÉDIAN'],'BLOC HAUT':['block_recovery','BLOC HAUT'],'CADRÉ':['shot','cadre'],'NON CADRÉ':['shot','non_cadre'],'CONTRÉ':['shot','contre'],'ARRÊT':['shot_result','arret'],'BUT':['shot_result','but'],'BUT PENALTY':['shot_result','but_penalty'],'BALLON SURFACE':['shot_result','ballon_surface'],'CPA':['cpa',''],'CORNER':['corner',''],'BUT CPA':['cpa_goal',''],'RÉUSSI':['action_outcome','success'],'ÉCHEC':['action_outcome','failure'],'FIN DE POSSESSION':['possession_end',''],'CARTON JAUNE':['ref_yellow',''],'CARTON ROUGE':['ref_red',''],'HORS-JEU':['ref_offside',''],'FAUTE':['ref_foul',''],'COUP D’ENVOI':['kickoff',''],'ENTRÉE 30 M':['entry',''],'TIR':['shot','cadre'],'CENTRE':['cross',''],'RÉCUPÉRATION':['recovery',''],'PERTE DE BALLE':['loss',''],'COUP FRANC':['freekick','']};
 if(label.startsWith('ZONE DÉPART SDB · ')){e.kind='sdb_zone';e.zone=label.split('·').pop().trim().toLowerCase();e.detail=e.zone;return}
 if(label.startsWith('ZONE ATTAQUE · ')){e.kind='attack_zone';e.zone=label.split('·').pop().trim().toLowerCase();e.detail=e.zone;return}
 if(map[label]){e.kind=map[label][0];e.detail=map[label][1];if(label==='POSSESSION PAU')e.side='pau';if(label==='POSSESSION ADV.')e.side='opp';if(label==='RÉUSSI')e.success=true;if(label==='ÉCHEC')e.success=false}
}
function codSorterSave(t,i){const m=S[t].matches[i],C=codState(m),ids=C.sorterItems||[],drafts=C.sorterDrafts||{};ids.forEach(id=>{const e=C.events.find(x=>x.id===id),d=drafts[id];if(!e||!d)return;if(d.label)codSorterApplyLabel(e,d.label);if(d.side)e.side=d.side;if(d.period)e.period=+d.period===2?2:1;if(d.time){const z=String(d.time).match(/^(\d{1,3}):(\d{2})(?:\.(\d{1,2}))?$/);if(z&&+z[2]<60)e.sec=+z[1]*60+ +z[2]+(z[3]?Number('0.'+z[3]):0)}if(d.detail!==undefined)e.detail=d.detail;e.minute=Math.floor(e.sec/60)+(e.period===2?45:0)});C.sorterDrafts={};C.sorterItems=[];C.sorterOpen=false;document.body.classList.remove('cod-sorter-open');codSyncStats(t,m);save();toast('Modifications du Trieur enregistrées.');render()}
function codSorterRemove(t,i,id){const C=codState(S[t].matches[i]);C.sorterItems=(C.sorterItems||[]).filter(x=>x!==id);render()}
function codSorterMarkup(t,m,i){const C=codState(m),ids=C.sorterItems||[],events=ids.map(id=>C.events.find(e=>e.id===id)).filter(Boolean);if(!C.sorterOpen)return '';const opts=COD_TIMELINE_ROWS.map(x=>`<option value="${E(x)}">${E(x)}</option>`).join('');return `<div class="cod-sorter-backdrop" role="dialog" aria-modal="true" aria-label="Trieur des actions" tabindex="-1" onclick="if(event.target===this)codSorterToggle('${t}',${i})"><div class="card cod-sorter"><div class="cod-head"><div><h3 style="margin:0">Trieur · ${events.length} séquence(s)</h3><p class="mu" style="margin:3px 0">Corrige les actions sélectionnées puis enregistre les modifications.</p></div><button class="b" onclick="codSorterToggle('${t}',${i})">Fermer</button></div>${events.length?events.map(e=>{const d=C.sorterDrafts?.[e.id]||{},name=codTimelineName(e),team=e.side||'pau',time=codFmtCentisec(e.sec);return `<div class="cod-sorter-row"><div class="cod-sorter-color" style="background:${codTimelineColor(e)}"></div><div class="cod-sorter-fields"><label>Action<select onchange="codSorterDraft('${t}',${i},'${e.id}','label',this.value)"><option value="${E(name)}" selected>${E(name)}</option>${opts}</select></label><label>Équipe<select onchange="codSorterDraft('${t}',${i},'${e.id}','side',this.value)"><option value="pau" ${team==='pau'?'selected':''}>Pau FC</option><option value="opp" ${team==='opp'?'selected':''}>Adversaire</option></select></label><label>Mi-temps<select onchange="codSorterDraft('${t}',${i},'${e.id}','period',this.value)"><option value="1" ${e.period===1?'selected':''}>MT1</option><option value="2" ${e.period===2?'selected':''}>MT2</option></select></label><label>Temps (mm:ss.cc)<input value="${time}" onchange="codSorterDraft('${t}',${i},'${e.id}','time',this.value)"></label><label class="wide">Détail<input value="${E(e.detail||'')}" onchange="codSorterDraft('${t}',${i},'${e.id}','detail',this.value)"></label></div><button class="x" onclick="codSorterRemove('${t}',${i},'${e.id}')">×</button></div>`}).join(''):`<p class="empty">Aucune séquence dans le Trieur. Sélectionne des actions dans la frise puis clique sur « Envoyer au Trieur ».</p>`}<div class="cod-actions" style="justify-content:flex-end;margin-top:12px"><button class="b primary" ${events.length?'':'disabled'} onclick="codSorterSave('${t}',${i})">Enregistrer les modifications</button></div></div></div>`}
function codTimelineMarkup(t,m,i,ev){const C=codState(m),zoom=C.timelineZoom||1,width=Math.round(90*18*zoom),labels=COD_TIMELINE_ROWS,rowH=zoom>=2.5?28:24,showContext=zoom>=1.25,pxPerSec=width/5400,nice=[300,120,60,30,15,10,5,2,1,.5,.2,.1],step=nice.find(v=>pxPerSec*v>=118)||300,ticks=[];for(let sec=0;sec<=5400;sec+=step){const left=sec/5400*100;let label=step<1?codFmtCentisec(sec).replace(/^00:/,''):step<=5?codFmtCentisec(sec):step<=30?`${Math.floor(sec/60)}:${String(sec%60).padStart(2,'0')}`:`${Math.floor(sec/60)}'`;ticks.push(`<span style="left:${left}%;${sec===0?'transform:none':''}">${label}</span>`)}const ruler=ticks.join('');const rows=labels.map(label=>{const markers=ev.filter(e=>codTimelineName(e)===label).map(e=>{const abs=(e.period===2?2700:0)+Math.max(0,+e.sec||0),left=Math.max(0,Math.min(100,abs/5400*100)),period=e.period===2?'MT2':'MT1',time=codFmtCentisec(e.sec),name=codTimelineName(e),team=e.side==='opp'?(m.opp||'Adversaire'):t,tip=`${period} · ${time} · ${name} · ${team}`,markerX=abs/5400*width,edge=markerX<(showContext?120:8)?' edge-start':width-markerX<(showContext?120:8)?' edge-end':'',context=showContext?`<span class="cod-marker-context"><b>${E(name)}</b><small>${period} · ${time} · ${E(team)}</small></span>`:'',bg=codTimelineColor(e),fg=codTimelineTextColor(e);const selected=(C.sorterSelection||[]).includes(e.id);return `<button class="cod-timeline-marker${e.side==='opp'?' opp':''}${showContext?' zoomed':''}${edge}${selected?' sorter-selected':''}" style="left:${left}%;background:${bg};color:${fg};--marker-text:${fg}" title="${E(tip)}" aria-label="${E(tip)}" onclick="codTimelineMarkerClick('${t}',${i},'${e.id}')">${context}</button>`}).join('');return `<div class="cod-timeline-lane" style="width:${width}px;height:${rowH}px">${markers}</div>`}).join('');return `<div class="card"><div class="cod-head"><div><h3 style="margin:0">Chronologie du match</h3><p class="mu" style="margin:3px 0 0">Les actions conservent les couleurs de leurs boutons : rouge construction · orange départ SDB · vert récupération · bleu clair attaque / finition · gris arbitrage et validation.</p></div><div class="cod-timeline-controls"><button class="b" onclick="codTimelineZoom('${t}',${i},-1)" aria-label="Dézoomer">−</button><strong>×${zoom.toFixed(zoom<10?2:0)}</strong><button class="b" onclick="codTimelineZoom('${t}',${i},1)" aria-label="Zoomer">+</button><button class="b" onclick="codTimelineZoom('${t}',${i},0)">Réinitialiser</button><button class="b" onclick="codSorterQueue('${t}',${i})" ${(C.sorterSelection||[]).length?'':'disabled'}>Envoyer au Trieur (${(C.sorterSelection||[]).length})</button><button class="b" onclick="codSorterToggle('${t}',${i})">Trieur (${(C.sorterItems||[]).length})</button><button class="b" onclick="codExport('${t}',${i})">Exporter CSV</button></div></div><div class="cod-timeline-controls" style="margin-top:12px;padding:8px 10px;background:var(--bg);border-radius:8px"><strong style="white-space:nowrap">CURSEUR TEMPS</strong><input data-cod-timeline-seek type="range" min="0" max="5400" step="0.01" value="${C.clock.cursorActive?((C.clock.period===2?2700:0)+(Number(C.clock.cursorSec)||0)):((C.clock.period===2?2700:0)+codTimeSec(m))}" oninput="codTimelineSeek('${t}',${i},this.value)" style="flex:1;min-width:160px;width:100%;accent-color:#d62828"><strong data-cod-seek-value style="min-width:90px;text-align:right;font-variant-numeric:tabular-nums">${C.clock.period===2?'2e':'1re'} · ${codFmtCentisec(C.clock.cursorActive?C.clock.cursorSec:codTimeSec(m))}</strong><button class="b" onclick="codTimelineResume('${t}',${i})">Reprendre temps réel</button></div><div class="cod-timeline-wrap" style="margin-top:8px" onwheel="codTimelineWheel(event,'${t}',${i})" ongesturestart="codTimelineGestureStart(event,'${t}',${i})" ongesturechange="codTimelineGestureChange(event,'${t}',${i})" ongestureend="codTimelineGestureEnd(event,'${t}',${i})"><div class="cod-timeline"><div class="cod-timeline-labels"><div class="cod-timeline-label head">ACTIONS</div>${labels.map(x=>{const present=ev.some(e=>codTimelineName(e)===x);return `<button class="cod-timeline-label cod-row-select${present?' has-events':''}" style="height:${rowH}px" onclick="codSorterSelectRow('${t}',${i},'${E(x).replace(/'/g,"\\'")}')" title="${present?'Sélectionner toutes les séquences : '+E(x):'Aucune action enregistrée'}">${present?E(x):''}</button>`}).join('')}</div><div class="cod-timeline-track" onpointerdown="codTimelinePointerDown(event,'${t}',${i})" style="touch-action:pan-y;cursor:crosshair"><div class="cod-timeline-playhead" data-cod-playhead style="left:${((C.clock.period===2?2700:0)+(C.clock.cursorActive?Number(C.clock.cursorSec)||0:codTimeSec(m)))/5400*100}%"></div><div class="cod-timeline-ruler${step<=2?' fine':''}" style="width:${width}px">${ruler}</div>${rows}</div></div></div><p class="cod-hint">Clique sur un marqueur pour le sélectionner individuellement, ou sur le nom d’une ligne pour sélectionner toutes ses séquences. Envoie ensuite la sélection au Trieur.</p></div>`+codSorterMarkup(t,m,i)}

function matchCodifier(t,m,i){const C=codState(m),ev=[...C.events].sort((a,b)=>a.period-b.period||a.sec-b.sec);const total=ev.length,shots=ev.filter(e=>e.kind==='shot'||e.kind==='goal').length,corners=ev.filter(e=>e.kind==='corner').length,entries=ev.filter(e=>e.kind==='entry').length;const teams=[['pau',E(t)],['opp',E(m.opp||'Adversaire')]];const clock=`<div class="card"><div class="cod-head"><div><h3 style="margin:0">Chronomètre du match</h3><p class="mu" style="margin:3px 0 0">Le coup d’envoi lance le temps de jeu réel.</p><strong data-cod-clock-display style="font-size:30px;font-variant-numeric:tabular-nums">${codFmt(codTimeSec(m))}</strong></div><div class="cod-clock"><input data-cod-clock aria-label="Temps mm:ss" value="${E(C.clock.value||'00:00')}" placeholder="mm:ss" onchange="codSetClock('${t}',${i},'value',this.value)"><select class="cod-period" aria-label="Période" onchange="codSetClock('${t}',${i},'period',this.value)"><option value="1" ${C.clock.period===1?'selected':''}>1re mi-temps</option><option value="2" ${C.clock.period===2?'selected':''}>2e mi-temps</option></select></div></div><div class="cod-actions" style="margin-top:12px"><button class="b" ${C.clock.running?'disabled':''} onclick="codKickoff('${t}',${i})">COUP D’ENVOI ▶</button><button class="b" ${C.clock.running?'':'disabled'} onclick="codPause('${t}',${i})">PAUSE / FIN DE PÉRIODE</button><button class="b" onclick="codSetClock('${t}',${i},'value','00:00')">Remise à zéro du temps</button><button class="b" onclick="codSetClock('${t}',${i},'period',${C.clock.period===1?2:1})">Passer en ${C.clock.period===1?'2e':'1re'} mi-temps</button></div><p class="cod-hint">Le temps n’est pas synchronisé automatiquement avec VEO. Les raccourcis personnalisés enregistrent l’action au temps affiché. Tu peux attribuer tes propres touches dans le panneau « Raccourcis clavier » ci-dessous.</p></div>`;
 const boardInner=(sd)=>`
 <div class="cod-board-title" style="border-left-color:#cbd2dc">VALIDATION / FIN D’ACTION</div>
 <button class="cod-btn cod-gray" onclick="codOutcome('${t}',${i},true,'${sd}')">RÉUSSI</button>
 <button class="cod-btn cod-gray" onclick="codOutcome('${t}',${i},false,'${sd}')">ÉCHEC</button>
 <button class="cod-btn cod-gray" onclick="codEndPossession('${t}',${i})">FIN DE POSSESSION</button>
 <div class="cod-board-title">CONSTRUCTION</div>
 <button class="cod-btn cod-red" onclick="codConstruction('${t}',${i},'att_place','ATT PLACÉ','construction','${sd}')">ATT PLACÉ</button>
 <button class="cod-btn cod-red" onclick="codConstruction('${t}',${i},'att_rapide','ATT RAPIDE','construction','${sd}')">ATT RAPIDE</button>
 <button class="cod-btn cod-red" onclick="codConstruction('${t}',${i},'remise_touche','REMISE TOUCHE','construction','${sd}')">REMISE TOUCHE</button>
 <div class="cod-board-title">SORTIE DE BALLE</div>
 <button class="cod-btn cod-red" onclick="codConstruction('${t}',${i},'construction_haute','CONSTRUCTION HAUTE','sortie_balle','${sd}')">CONSTRUCTION HAUTE</button>
 <button class="cod-btn cod-red" onclick="codConstruction('${t}',${i},'sortie_basse','SORTIE BASSE','sortie_balle','${sd}')">SORTIE BASSE</button>
 <button class="cod-btn cod-red" onclick="codConstruction('${t}',${i},'sortie_6m','SORTIE 6 MÈTRES','sortie_balle','${sd}')">SORTIE 6 MÈTRES</button>
 <div class="cod-board-title">TYPE DE SDB</div>
 <button class="cod-btn cod-red" onclick="codConstruction('${t}',${i},'conduite_balle','CONDUITE DE BALLE','type_sdb','${sd}')">CONDUITE DE BALLE</button>
 <button class="cod-btn cod-red" onclick="codConstruction('${t}',${i},'jeu_court','JEU COURT','type_sdb','${sd}')">JEU COURT</button>
 <button class="cod-btn cod-red" onclick="codConstruction('${t}',${i},'jeu_long','JEU LONG','type_sdb','${sd}')">JEU LONG</button>
 <div class="cod-board-title cod-title-orange">ZONE DE DÉPART DE LA SDB</div>
 <button class="cod-btn cod-orange" onclick="codSdbZone('${t}',${i},'gauche','GAUCHE','${sd}')">GAUCHE</button>
 <button class="cod-btn cod-orange" onclick="codSdbZone('${t}',${i},'axe','AXE','${sd}')">AXE</button>
 <button class="cod-btn cod-orange" onclick="codSdbZone('${t}',${i},'droite','DROITE','${sd}')">DROITE</button>
 <div class="cod-board-title cod-title-green">RÉCUPÉRATION · HAUTEUR DU BLOC</div>
 <button class="cod-btn cod-green" onclick="codBlockRecovery('${t}',${i},'bas','BLOC BAS','${sd}')">BLOC BAS</button>
 <button class="cod-btn cod-green" onclick="codBlockRecovery('${t}',${i},'median','BLOC MÉDIAN','${sd}')">BLOC MÉDIAN</button>
 <button class="cod-btn cod-green" onclick="codBlockRecovery('${t}',${i},'haut','BLOC HAUT','${sd}')">BLOC HAUT</button>
 <div class="cod-board-title cod-title-sky">ZONE DE L’ATTAQUE · APRÈS SDB RÉUSSIE</div>
 <button class="cod-btn cod-sky" style="background:#38a9df;color:#092b43" onclick="codAttackZone('${t}',${i},'gauche','GAUCHE','${sd}')">GAUCHE</button>
 <button class="cod-btn cod-sky" style="background:#38a9df;color:#092b43" onclick="codAttackZone('${t}',${i},'axe','AXE','${sd}')">AXE</button>
 <button class="cod-btn cod-sky" style="background:#38a9df;color:#092b43" onclick="codAttackZone('${t}',${i},'droite','DROITE','${sd}')">DROITE</button>
 <div class="cod-board-title cod-title-sky">FINITION · TIR</div>
 <button class="cod-btn cod-sky" style="background:#38a9df;color:#092b43" onclick="codFinish('${t}',${i},'cadre','CADRÉ','${sd}')">CADRÉ</button>
 <button class="cod-btn cod-sky" style="background:#38a9df;color:#092b43" onclick="codFinish('${t}',${i},'non_cadre','NON CADRÉ','${sd}')">NON CADRÉ</button>
 <button class="cod-btn cod-sky" style="background:#38a9df;color:#092b43" onclick="codFinish('${t}',${i},'contre','CONTRÉ','${sd}')">CONTRÉ</button>
 <div class="cod-board-title cod-title-sky">RÉSULTAT DU TIR</div>
 <button class="cod-btn cod-sky" style="background:#38a9df;color:#092b43" onclick="codShotOutcome('${t}',${i},'arret','ARRÊT','${sd}')">ARRÊT</button>
 <button class="cod-btn cod-sky" style="background:#38a9df;color:#092b43" onclick="codShotOutcome('${t}',${i},'but','BUT','${sd}')">BUT</button>
 <button class="cod-btn cod-sky" style="background:#38a9df;color:#092b43" onclick="codShotOutcome('${t}',${i},'but_penalty','BUT PENALTY','${sd}')">BUT PENALTY</button>
 <button class="cod-btn cod-sky" style="background:#38a9df;color:#092b43" onclick="codShotOutcome('${t}',${i},'ballon_surface','BALLON SURFACE','${sd}')">BALLON SURFACE</button>
 <div class="cod-board-title cod-title-sky">COUPS DE PIED ARRÊTÉS · ATTAQUE RÉUSSIE</div>
 <button class="cod-btn cod-sky" style="background:#38a9df;color:#092b43" onclick="codSetPiece('${t}',${i},'cpa','CPA','${sd}')">CPA</button>
 <button class="cod-btn cod-sky" style="background:#38a9df;color:#092b43" onclick="codSetPiece('${t}',${i},'corner','CORNER','${sd}')">CORNER</button>
 <button class="cod-btn cod-sky" style="background:#38a9df;color:#092b43" onclick="codSetPiece('${t}',${i},'but_cpa','BUT CPA','${sd}')">BUT CPA</button>
 <div class="cod-board-title" style="border-left-color:#cbd2dc">ARBITRAGE · CARTONS ET FAUTES</div>
 <button class="cod-btn cod-gray" onclick="codArbitrage('${t}',${i},'yellow','CARTON JAUNE','${sd}')">CARTON JAUNE</button>
 <button class="cod-btn cod-gray" onclick="codArbitrage('${t}',${i},'red','CARTON ROUGE','${sd}')">CARTON ROUGE</button>
 <button class="cod-btn cod-gray" onclick="codArbitrage('${t}',${i},'offside','HORS-JEU','${sd}')">HORS-JEU</button>
 <button class="cod-btn cod-gray" onclick="codArbitrage('${t}',${i},'foul','FAUTE','${sd}')">FAUTE</button>
 `;
  const board=`<div class="card"><div class="cod-head"><div><h3 style="margin:0">Grille de codification</h3><p class="mu" style="margin:3px 0 0">Même grille pour chaque équipe : ${E(t)} à gauche, ${E(m.opp||'Adversaire')} à droite. Après une SDB réussie, indique le couloir de l’attaque (GAUCHE, AXE ou DROITE), puis poursuis la codification. Chaque sélection est enregistrée au temps affiché.</p></div></div><div class="cod-duo"><section class="cod-col cod-col-pau"><h4 class="cod-col-title">Pau FC · ${E(t)}</h4><div class="cod-board">${boardInner('pau')}</div></section><section class="cod-col cod-col-opp"><h4 class="cod-col-title">${E(m.opp||'Adversaire')}</h4><div class="cod-board">${boardInner('opp')}</div></section></div></div>`;
 const stats=`<div class="card"><h3 style="margin-top:0">Indicateurs codifiés</h3><div class="cod-stat-grid"><div class="cod-stat"><b>${total}</b><span class="mu">Actions</span></div><div class="cod-stat"><b>${shots}</b><span class="mu">Tirs / buts</span></div><div class="cod-stat"><b>${corners}</b><span class="mu">Corners</span></div><div class="cod-stat"><b>${entries}</b><span class="mu">Entrées 30 m</span></div></div><p class="cod-hint">Les tirs, tirs cadrés, corners et possession clôturée sont répercutés dans les statistiques de la fiche match. Les autres indicateurs restent disponibles dans cette chronologie.</p></div>`;
 const journal=`<div class="card"><div class="cod-head"><h3 style="margin:0">Journal des actions · ${ev.length} action(s)</h3><button class="b" onclick="codExport('${t}',${i})">Exporter CSV</button></div>${ev.length?ev.slice().reverse().map(e=>{const action=COD_ACTIONS.find(a=>a.kind===e.kind),label=action?.label||((['construction','sortie_balle','type_sdb'].includes(e.kind))?e.detail:(e.kind==='shot_result'?'RÉSULTAT DU TIR':e.kind==='cpa_goal'?'BUT CPA':e.kind==='cpa'?'CPA':e.kind==='action_outcome'?'VALIDATION · '+(e.success?'RÉUSSI':'ÉCHEC'):e.kind==='possession_end'?'FIN DE POSSESSION':e.kind==='ref_yellow'?'CARTON JAUNE':e.kind==='ref_red'?'CARTON ROUGE':e.kind==='ref_offside'?'HORS-JEU':e.kind==='ref_foul'?'FAUTE':e.kind)),side=e.side==='opp'?(m.opp||'Adversaire'):t,tm=codFmt(e.sec);return `<div class="cod-event"><time>${e.period===2?'2e':'1re'} · ${tm}</time><div><strong>${E(label)} · ${E(side)}</strong><small>${E(e.detail|| (e.duration!=null?'Durée : '+codFmt(e.duration):''))}${e.closed&&e.kind==='possession_start'?' · terminée':''}</small></div><div class="cod-actions"><button class="b" onclick="codEditTime('${t}',${i},'${e.id}',prompt('Corriger le temps (mm:ss)','${tm}')||'${tm}')">Temps</button><button class="x" aria-label="Supprimer" onclick="codDelete('${t}',${i},'${e.id}')">×</button></div></div>`}).join(''):`<p class="empty">Aucune action codifiée. Commence par le coup d’envoi puis utilise les boutons de codification.</p>`}</div>`;
 const timeline=codTimelineMarkup(t,m,i,ev);
 const mode=C.mode||'code';
 const modebar=`<div class="card cod-modebar"><div class="cod-head"><div><h3 style="margin:0">Mode de travail</h3><p class="mu" style="margin:3px 0 0">CODE pour enregistrer le match · ÉDITION pour corriger les séquences.</p></div><div class="cod-actions"><button class="b ${mode==='code'?'primary':''}" onclick="codSetMode('${t}',${i},'code')">▶ CODE</button><button class="b ${mode==='edition'?'primary':''}" onclick="codSetMode('${t}',${i},'edition')">✎ ÉDITION</button><button class="b" onclick="codSorterQueue('${t}',${i})" ${(mode==='edition'&&(C.sorterSelection||[]).length)?'':'disabled'}>Envoyer au Trieur (${(C.sorterSelection||[]).length})</button></div></div><p class="cod-hint">${mode==='code'?'Le chronomètre reprend à la dernière position. Les actions ne sont pas modifiables depuis la frise.':'Chronomètre en pause. Sélectionne les marqueurs à corriger, appuie sur Retour arrière pour les supprimer ou envoie-les au Trieur.'}</p></div>`;
 return `<div class="cod-workspace ${mode==='edition'?'cod-mode-edit':''}">`+clock+board+stats+timeline+`</div>`+codHotkeyPanel(t,m,i)+`<div class="card"><button class="b" onclick="codClear('${t}',${i})">Effacer toute la codification</button></div>`}
function codPrompt(t,i,kind,side){let detail='';if(kind==='shot'||kind==='goal'){detail=prompt('Résultat : cadre, hors cadre, contré ou but',kind==='goal'?'but':'cadre');if(!detail)return;detail=detail.toLowerCase();}else if(kind==='entry'){detail=prompt('Zone d’entrée : gauche, axe ou droite','axe');if(!detail)return;detail=detail.toLowerCase()}else if(kind==='corner'){detail=prompt('Côté du corner : gauche ou droite','gauche');if(!detail)return;detail=detail.toLowerCase()}else if(kind==='cross'){detail=prompt('Précision (ex. premier poteau, deuxième poteau, retrait)','')||''}else if(kind==='freekick'){detail=prompt('Précision (direct, indirect, zone...)','')||''}else if(kind==='recovery'||kind==='loss'){side=prompt('Équipe : Pau FC ou adversaire','Pau FC')?.toLowerCase().startsWith('a')?'opp':'pau'}codAdd(t,i,kind,side||'pau',detail)}
function codClear(t,i){if(!confirm('Effacer toutes les actions codifiées de ce match ?'))return;const m=S[t].matches[i],C=codState(m),previousMs=C.previousMs;C.events.filter(e=>e.kind==='shot'&&e.scoreApplied).forEach(shot=>codUndoShotGoal(m,shot));C.events.filter(e=>e.kind==='cpa_goal'&&e.scoreApplied).forEach(x=>{codScore(m,x.side,-1)});m.codifier={clock:{value:'00:00',period:1,elapsedSec:0,running:false},events:[],activePossession:null,previousMs};codSyncStats(t,m);save();render()}
function codExport(t,i){const m=S[t].matches[i],ev=codState(m).events,rows=[['Periode','Temps','Minute match','Type','Equipe','Detail'],...ev.map(e=>[e.period,codFmt(e.sec),e.minute,e.kind,e.side==='opp'?(m.opp||'Adversaire'):t,e.detail||''])];const csv=rows.map(r=>r.map(v=>'"'+String(v??'').replace(/"/g,'""')+'"').join(';')).join('\r\n');const blob=new Blob(['\ufeff'+csv],{type:'text/csv;charset=utf-8'}),url=URL.createObjectURL(blob),a=document.createElement('a');a.href=url;a.download='codification-'+(m.date||'match')+'-'+t+'.csv';a.click();URL.revokeObjectURL(url)}

function matchBilan(t,m,i){
 const B=m.bilan||(m.bilan={players:{},principles:{},before:{},summary:{}});B.players=B.players||{};B.principles=B.principles||{};B.before=B.before||{};B.summary=B.summary||{};
 const L=lineupData(m),P=S[t].players,called=P.filter(p=>L.called.includes(p.name));
 const playerRows=called.map((p,idx)=>{const v=B.players[p.name]||{},slot=Object.entries(L.starters).find(([k,n])=>n===p.name),role=slot?(FORMATIONS[L.formation]||[])[+slot[0]]?.[0]||'Titulaire':L.bench.includes(p.name)?'Remplaçant':'Convoqué';return `<tr><td>${E(role)}</td><td><b>${E(p.n?'#'+p.n+' ':'')}${E(p.name)}</b></td><td><input type="number" min="0" max="150" step="1" class="n" style="width:76px" value="${E(v.minutes??'')}" placeholder="min" aria-label="Temps de jeu ${E(p.name)}" onchange="updateBilanPlayer('${t}',${i},${P.indexOf(p)},'minutes',this.value)"></td><td><select onchange="updateBilanPlayer('${t}',${i},${P.indexOf(p)},'rating',this.value)"><option value="">—</option>${[1,1.5,2,2.5,3,3.5,4,4.5,5].map(n=>`<option value="${n}" ${String(v.rating)===String(n)?'selected':''}>${n}/5</option>`).join('')}</select></td><td><input style="min-width:140px;width:100%" value="${E(v.observation||'')}" placeholder="Observation" onchange="updateBilanPlayer('${t}',${i},${P.indexOf(p)},'observation',this.value)"></td></tr>`}).join('');
 const principles=[['off_conserver','OFFENSIF','Conserver le ballon / faire circuler le jeu'],['off_progresser','OFFENSIF','Progresser vers le but adverse'],['off_finir','OFFENSIF','Finir l’action / prendre des risques devant le but'],['def_opposer','DÉFENSIF','S’opposer au porteur / récupérer'],['def_replacer','DÉFENSIF','Se replacer / protéger son but'],['trans_perte','TRANSITION','Réagir après une perte de balle'],['trans_recup','TRANSITION','Réagir après une récupération']];
 const principleRows=principles.map(([k,phase,label])=>{const v=B.principles[k]||{};return `<tr><td><b>${phase}</b></td><td>${label}</td><td><select aria-label="Évaluation ${label}" onchange="updateBilanPrinciple('${t}',${i},'${k}','status',this.value)"><option value="">—</option><option value="maitrise" ${v.status==='maitrise'?'selected':''}>Maîtrisé</option><option value="cours" ${v.status==='cours'?'selected':''}>En cours</option><option value="difficulte" ${v.status==='difficulte'?'selected':''}>En difficulté</option></select></td><td><input style="min-width:120px;width:100%" value="${E(v.note||'')}" placeholder="Précisions" onchange="updateBilanPrinciple('${t}',${i},'${k}','note',this.value)"></td></tr>`}).join('');
 const area=(key,label,placeholder)=>`<label style="display:block;font-weight:700;margin:12px 0 4px">${label}</label><textarea placeholder="${placeholder}" onchange="updateBilanText('${t}',${i},'summary','${key}',this.value)">${E(B.summary[key]||'')}</textarea>`;
 return `<div class="card"><h3 style="margin-top:0">1. Causerie d’avant-match</h3><label>Objectif du match</label><textarea placeholder="Quel était l’objectif principal ?" onchange="updateBilanText('${t}',${i},'before','objective',this.value)">${E(B.before.objective||'')}</textarea><label>Consignes clés</label><textarea placeholder="2 à 3 consignes simples" onchange="updateBilanText('${t}',${i},'before','instructions',this.value)">${E(B.before.instructions||'')}</textarea><label>Ce qu’on voulait voir chez les joueurs</label><textarea placeholder="Comportements attendus…" onchange="updateBilanText('${t}',${i},'before','expectations',this.value)">${E(B.before.expectations||'')}</textarea></div>
 <div class="card"><h3 style="margin-top:0">2. Composition et temps de jeu</h3><p class="mu">Les joueurs convoqués dans l’onglet Composition apparaissent automatiquement. Renseigne leur temps de jeu, leur note sur 5 et tes observations.</p>${called.length?`<div style="overflow-x:auto"><table class="data-table"><thead><tr><th>Poste / rôle</th><th>Joueur</th><th>Temps (min)</th><th>Note /5</th><th>Observations</th></tr></thead><tbody>${playerRows}</tbody></table></div>`:`<p class="empty">Aucun joueur convoqué. Commence par établir la convocation dans l’onglet Composition.</p>`}<p class="mu">Échelle : 1 difficile · 2 moyen · 3 correct · 4 bon · 5 très bon. Les demi-points sont possibles.</p></div>
 <div class="card"><h3 style="margin-top:0">3. Évaluation collective des principes de jeu</h3><div style="overflow-x:auto"><table class="data-table"><thead><tr><th>Phase</th><th>Principe évalué</th><th>Évaluation</th><th>Notes</th></tr></thead><tbody>${principleRows}</tbody></table></div></div>
 <div class="card"><h3 style="margin-top:0">4. Bilan synthétique de l’éducateur</h3>${area('strengths','Points forts collectifs','Ce qui a bien fonctionné…')}${area('progress','Axes de progression prioritaires','Les priorités de travail…')}${area('mental','Comportement & mental','Attitude, engagement, concentration, réaction à l’adversité…')}${area('general','Observations complémentaires','Autres éléments à conserver…')}</div><p class="lineup-hint">Les informations du bilan sont enregistrées automatiquement dans la fiche de ce match.</p>`;
}
function updateBilanPlayer(t,i,pIndex,field,value){const m=S[t].matches[i],p=S[t].players[pIndex];if(!m||!p)return;m.bilan=m.bilan||{players:{},principles:{},before:{},summary:{}};m.bilan.players=m.bilan.players||{};m.bilan.players[p.name]=m.bilan.players[p.name]||{};m.bilan.players[p.name][field]=field==='minutes'?(value===''?'':Math.max(0,Math.min(150,+value||0))):field==='rating'?(value===''?'':+value):value;save()}
function updateBilanPrinciple(t,i,key,field,value){const m=S[t].matches[i];m.bilan=m.bilan||{players:{},principles:{},before:{},summary:{}};m.bilan.principles=m.bilan.principles||{};m.bilan.principles[key]=m.bilan.principles[key]||{};m.bilan.principles[key][field]=value;save()}
function updateBilanText(t,i,section,key,value){const m=S[t].matches[i];m.bilan=m.bilan||{players:{},principles:{},before:{},summary:{}};m.bilan[section]=m.bilan[section]||{};m.bilan[section][key]=value;save()}
function setMatchTab(tab){const allowed=['composition','buts','statistiques','veo','codifier','bilan'];if(!allowed.includes(tab)||openedMatch===null)return false;matchTab=tab;render();return false}
const FORMATIONS={"4-3-3":[['GB',50,91],['DG',13,72],['DC',38,75],['DC',62,75],['DD',87,72],['MC',50,55],['MC',30,43],['MC',70,43],['AG',16,20],['BU',50,13],['AD',84,20]],"4-2-3-1":[['GB',50,91],['DG',13,72],['DC',38,75],['DC',62,75],['DD',87,72],['MDC',35,57],['MDC',65,57],['AG',16,34],['MOC',50,30],['AD',84,34],['BU',50,12]],"3-5-2":[['GB',50,91],['DC',25,75],['DC',50,78],['DC',75,75],[' piston',10,48],['MC',35,52],['MC',50,42],['MC',65,52],[' piston',90,48],['BU',38,15],['BU',62,15]]};
function lineupData(m){m.lineup=m.lineup||{formation:'4-3-3',called:[],starters:{},bench:[]};m.lineup.called=m.lineup.called||[];m.lineup.starters=m.lineup.starters||{};m.lineup.bench=m.lineup.bench||[];return m.lineup}
function matchComposition(t,m,i){
 const L=lineupData(m),P=S[t].players,slots=FORMATIONS[L.formation]||FORMATIONS['4-3-3'];
 const called=P.filter(p=>L.called.includes(p.name));
 const assigned=Object.values(L.starters);
 const starters=Object.entries(L.starters);
 const unplaced=called.filter(p=>!assigned.includes(p.name)&&!L.bench.includes(p.name));
 const playerName=n=>{const p=P.find(x=>x.name===n);return p?`${p.n?('#'+p.n+' '):''}${p.name}`:n};
 const pool=P.map(p=>{const yes=L.called.includes(p.name);return `<div class="player-row ${yes?'called-player':''}" draggable="true" title="Faire glisser vers le terrain ou le banc" ondragstart="dragPlayer(event,'${E(p.name)}')"><label>${E(p.n?('#'+p.n+' '):'')}${E(p.name)} <small>${E(p.pos||p.ageGroup||'')}</small></label><span class="mu">${yes?'Convoqué':'Glisser pour convoquer'}</span>${yes?`<button class="x" title="Retirer de la convocation" onclick="event.stopPropagation();toggleCalled('${t}',${i},'${E(p.name)}',false)">×</button>`:''}</div>`}).join('');
 const pitch=slots.map((sl,k)=>{const [pos,x,y]=sl,name=L.starters[k]||'',isOver='';return `<div class="pitch-slot ${name?'filled':''}" style="left:${x}%;top:${y}%" data-slot="${k}" onclick="placeSelected('${t}',${i},${k})" ondragover="event.preventDefault();this.classList.add('dragover')" ondragleave="this.classList.remove('dragover')" ondrop="dropPlayer(event,'${t}',${i},${k})"><small>${pos.trim()}</small>${name?`<span>${E(playerName(name))}</span>`:'<span>+ Placer</span>'}</div>`}).join('');
 const bench=L.bench.filter(n=>L.called.includes(n)&&!assigned.includes(n));
 return `<div class="lineup-stat"><div class="card"><div class="big">${L.called.length}</div><div class="mu">Joueurs convoqués</div></div><div class="card"><div class="big">${assigned.length}</div><div class="mu">Titulaires placés</div></div><div class="card"><div class="big">${bench.length}</div><div class="mu">Remplaçants</div></div></div><div class="lineup-actions"><label><b>Formation</b></label><select id="formationSelect" onchange="setFormation('${t}',${i},this.value)">${Object.keys(FORMATIONS).map(f=>`<option ${L.formation===f?'selected':''}>${f}</option>`).join('')}</select><button class="b" onclick="clearLineup('${t}',${i})">Réinitialiser le placement</button></div><div class="lineup-layout"><div class="card"><h3 style="margin-top:0">Convocation</h3><p class="lineup-hint">Fais directement glisser un joueur vers le terrain pour le convoquer et le placer, ou vers le banc pour le convoquer comme remplaçant.</p><div class="player-pool">${pool||'<p class="empty">Aucun joueur dans l’effectif. Ajoute-les dans Effectif.</p>'}</div></div><div><div class="card"><h3 style="margin-top:0">Composition sur le terrain</h3><p class="lineup-hint">Glisse directement un joueur de l’effectif sur un poste : il sera automatiquement convoqué et placé. Tu peux ensuite déplacer les joueurs entre les postes.</p><div class="pitch-wrap"><div class="pitch" id="matchPitch"><div class="pitch-box"></div><div class="pitch-box right"></div>${pitch}</div></div><div class="lineup-actions"><label><b>Joueur sélectionné</b></label><select id="selectedPlayer"><option value="">Choisir un joueur convoqué</option>${called.map(p=>`<option value="${E(p.name)}">${E(playerName(p.name))}</option>`).join('')}</select><button class="b" onclick="moveSelectedToBench('${t}',${i})">Mettre sur le banc</button></div></div><div class="card"><h3 style="margin-top:0">Remplaçants convoqués</h3><div class="bench-list" ondragover="event.preventDefault()" ondrop="dropToBench(event,'${t}',${i})">${bench.length?bench.map(n=>`<span class="bench-player" draggable="true" ondragstart="dragPlayer(event,'${E(n)}')" onclick="selectForPlacement('${E(n)}')">${E(playerName(n))}</span>`).join(''):'<span class="mu">Aucun remplaçant placé. Glisse ici un joueur de l’effectif pour le convoquer comme remplaçant.</span>'}</div><div class="lineup-actions"><select id="benchSelect"><option value="">Ajouter un remplaçant</option>${called.filter(p=>!assigned.includes(p.name)&&!bench.includes(p.name)).map(p=>`<option value="${E(p.name)}">${E(playerName(p.name))}</option>`).join('')}</select><button class="b" onclick="addBench('${t}',${i})">Ajouter au banc</button></div></div></div></div><p class="lineup-hint">Les changements sont enregistrés automatiquement dans la fiche de ce match.</p>`
}
function toggleCalled(t,i,name,on){const L=lineupData(S[t].matches[i]);if(on){if(!L.called.includes(name))L.called.push(name)}else{L.called=L.called.filter(n=>n!==name);L.bench=L.bench.filter(n=>n!==name);Object.keys(L.starters).forEach(k=>{if(L.starters[k]===name)delete L.starters[k]})}save();render()}
function setFormation(t,i,f){const L=lineupData(S[t].matches[i]);L.formation=f;L.starters={};save();render()}
function clearLineup(t,i){const L=lineupData(S[t].matches[i]);L.starters={};L.bench=[];save();render()}
function dragPlayer(e,name){e.dataTransfer.setData('text/plain',name)}
function dropPlayer(e,t,i,k){e.preventDefault();e.currentTarget.classList.remove('dragover');const name=e.dataTransfer.getData('text/plain');assignPlayer(t,i,k,name)}
function selectForPlacement(name){const el=document.getElementById('selectedPlayer');if(el){el.value=name;el.focus()}}
function placeSelected(t,i,k){const name=document.getElementById('selectedPlayer')?.value;if(!name){toast('Sélectionne d’abord un joueur convoqué.');return}assignPlayer(t,i,k,name)}
function assignPlayer(t,i,k,name){const L=lineupData(S[t].matches[i]);if(!name)return;if(!L.called.includes(name))L.called.push(name);Object.keys(L.starters).forEach(key=>{if(L.starters[key]===name)delete L.starters[key]});L.bench=L.bench.filter(n=>n!==name);L.starters[k]=name;save();render()}
function dropToBench(e,t,i){e.preventDefault();const name=e.dataTransfer.getData('text/plain');if(!name)return;const L=lineupData(S[t].matches[i]);if(!L.called.includes(name))L.called.push(name);Object.keys(L.starters).forEach(k=>{if(L.starters[k]===name)delete L.starters[k]});if(!L.bench.includes(name))L.bench.push(name);save();render()}
function addBench(t,i){const name=document.getElementById('benchSelect')?.value;if(!name)return;const L=lineupData(S[t].matches[i]);if(!L.called.includes(name))return;Object.keys(L.starters).forEach(k=>{if(L.starters[k]===name)delete L.starters[k]});if(!L.bench.includes(name))L.bench.push(name);save();render()}
function moveSelectedToBench(t,i){const name=document.getElementById('selectedPlayer')?.value;if(!name)return;const L=lineupData(S[t].matches[i]);Object.keys(L.starters).forEach(k=>{if(L.starters[k]===name)delete L.starters[k]});if(!L.bench.includes(name))L.bench.push(name);save();render()}
function veoEmbed(u){
 try{const x=new URL(u),h=x.hostname.replace(/^www\./,'');
  if(h==='youtu.be')return 'https://www.youtube.com/embed/'+x.pathname.slice(1);
  if(h.endsWith('youtube.com')&&x.pathname==='/watch'&&x.searchParams.get('v'))return 'https://www.youtube.com/embed/'+x.searchParams.get('v');
  if(h==='vimeo.com'&&/^\/\d+/.test(x.pathname))return 'https://player.vimeo.com/video/'+x.pathname.split('/')[1];
 }catch(e){}
 return u}
function saveVeo(t,i){let v=document.getElementById('veoUrl').value.trim();const f=v.match(/<iframe[^>]*\ssrc=["']([^"']+)["']/i);if(f)v=f[1];S[t].matches[i].veoUrl=v;save();render()}

function updateReportText(t,i,j,v){S[t].matches[i].reports[j].text=v;save()}
async function deleteReport(t,i,j){if(!await askConfirm('Supprimer ce rapport PDF ? Cette action est définitive.'))return;const r=S[t].matches[i].reports.splice(j,1)[0];deletePdfBlob(r.id);save();render()}
function idbOpen(){return new Promise((resolve,reject)=>{const q=indexedDB.open('PauFCReports',1);q.onupgradeneeded=()=>q.result.createObjectStore('pdfs');q.onsuccess=()=>resolve(q.result);q.onerror=()=>reject(q.error)})}
async function savePdfBlob(id,blob){const db=await idbOpen();return new Promise((resolve,reject)=>{const tx=db.transaction('pdfs','readwrite');tx.objectStore('pdfs').put(blob,id);tx.oncomplete=()=>resolve();tx.onerror=()=>reject(tx.error)})}
async function getPdfBlob(id){const db=await idbOpen();return new Promise((resolve,reject)=>{const q=db.transaction('pdfs').objectStore('pdfs').get(id);q.onsuccess=()=>resolve(q.result);q.onerror=()=>reject(q.error)})}
async function deletePdfBlob(id){if(!id)return;try{const db=await idbOpen();db.transaction('pdfs','readwrite').objectStore('pdfs').delete(id)}catch(e){}}
async function pdfText(file,status){const pdfjs=await import('https://cdnjs.cloudflare.com/ajax/libs/pdf.js/4.10.38/pdf.min.mjs');pdfjs.GlobalWorkerOptions.workerSrc='https://cdnjs.cloudflare.com/ajax/libs/pdf.js/4.10.38/pdf.worker.min.mjs';const data=await file.arrayBuffer(),pdf=await pdfjs.getDocument({data}).promise;let text='';for(let n=1;n<=pdf.numPages;n++){status.textContent=`Lecture du PDF : page ${n}/${pdf.numPages}…`;const page=await pdf.getPage(n),content=await page.getTextContent();text+=content.items.map(x=>x.str).join(' ')+'\n';}if(text.replace(/\s/g,'').length<80){status.textContent='PDF image détecté : reconnaissance des caractères en cours…';if(!window.Tesseract){await new Promise((resolve,reject)=>{const sc=document.createElement('script');sc.src='https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js';sc.onload=resolve;sc.onerror=reject;document.head.appendChild(sc)})}const worker=await Tesseract.createWorker('fra');for(let n=1;n<=pdf.numPages;n++){const page=await pdf.getPage(n),viewport=page.getViewport({scale:2}),canvas=document.createElement('canvas');canvas.width=viewport.width;canvas.height=viewport.height;await page.render({canvas,viewport}).promise;const out=await worker.recognize(canvas);text+=out.data.text+'\n';status.textContent=`Reconnaissance OCR : page ${n}/${pdf.numPages}…`}await worker.terminate()}return {text,pages:pdf.numPages}}
async function importMatchPdf(t,i){const input=document.getElementById('reportPdf'),status=document.getElementById('pdfStatus'),file=input?.files?.[0];if(!file){status.textContent='Choisis un fichier PDF avant de lancer l’importation.';return}if(file.type!=='application/pdf'&&!file.name.toLowerCase().endsWith('.pdf')){status.textContent='Le fichier doit être au format PDF.';return}if(file.size>35*1024*1024){status.textContent='Le PDF dépasse 35 Mo. Essaie de réduire sa taille.';return}try{status.textContent='Préparation du rapport…';const result=await pdfText(file,status),id='pdf_'+Date.now()+'_'+Math.random().toString(36).slice(2,8);await savePdfBlob(id,file);const m=S[t].matches[i];m.reports=m.reports||[];m.reports.push({id,name:file.name,type:document.getElementById('reportType').value,text:result.text,pages:result.pages,created:new Date().toISOString()});save();status.textContent='Importation terminée. Vérifie le texte extrait avec le PDF original.';render()}catch(e){console.error(e);status.textContent='Lecture impossible. Vérifie le PDF et ta connexion internet, puis réessaie.'}}
async function showReport(t,i,j){try{const r=S[t].matches[i].reports[j],blob=await getPdfBlob(r.id);if(!blob){toast('Le fichier PDF original est introuvable dans ce navigateur.');return}const url=URL.createObjectURL(blob),w=window.open(url,'_blank');if(!w)toast('Autorise les fenêtres contextuelles pour consulter le PDF.')}catch(e){toast('Impossible d’ouvrir ce PDF dans le navigateur.')}}
/* ===== Fiche individuelle joueur ===== */
const FJ_MOIS=['Sept','Oct','Nov','Déc','Janv','Févr','Mars','Avr','Mai'];
const FJ_TESTS=[['pal','Paliers'],['tps','Temps'],['m10','10 m'],['m20','20 m'],['m30','30 m'],['gs','Grand slalom'],['s8','Slalom en 8'],['pg','Jonglerie G'],['pd','Jonglerie D'],['ja','Jonglerie alternée'],['jt','Jonglerie tête'],['prg','Précision G'],['prd','Précision D'],['dog','Dosage G'],['dod','Dosage D']];
const FJ_LOWER=['tps','m10','m20','m30','gs','s8'],FJ_SHORT={pal:'Paliers',tps:'Temps',m10:'10 m',m20:'20 m',m30:'30 m',gs:'Gd slalom',s8:'Slalom 8',pg:'Jongl. G',pd:'Jongl. D',ja:'Jongl. alt.',jt:'Jongl. tête',prg:'Préc. G',prd:'Préc. D',dog:'Dos. G',dod:'Dos. D'};
const fVal=(f,k)=>{const v=(f['t2'+k]!==''&&f['t2'+k]!=null)?f['t2'+k]:f['t1'+k];return v===''||v==null||isNaN(+v)?null:+v};
function fScol(N,vals,sco){
 const W=480,top=26,base=140,cw=W/4,xs=[0,1,2,3].map(i=>cw*i+cw/2),pts=[...vals,sco],y=v=>base-Math.max(0,Math.min(20,v))/20*(base-top);
 const have=pts.map((v,i)=>v==null?null:[xs[i],y(v),v]).filter(Boolean),f=n=>n.toFixed(1);
 const area=have.length>1?`<polygon points="${f(have[0][0])},${base} ${have.map(p=>f(p[0])+','+f(p[1])).join(' ')} ${f(have[have.length-1][0])},${base}" fill="#9cc8ea" fill-opacity=".55"/>`:'';
 const line=have.length>1?`<polyline points="${have.map(p=>f(p[0])+','+f(p[1])).join(' ')}" fill="none" stroke="#9aa0a6" stroke-width="4" stroke-linejoin="round" stroke-linecap="round"/>`:'';
 const dots=have.map(p=>`<circle cx="${f(p[0])}" cy="${f(p[1])}" r="5.5" fill="#9aa0a6"/><text x="${f(p[0])}" y="${f(p[1]-10)}" font-size="15" font-weight="700" text-anchor="middle" fill="currentColor">${E(String(p[2]).replace('.',','))}</text>`).join('');
 const sv=`<svg viewBox="0 0 ${W} 150" style="width:100%;display:block"><rect x="${cw*3}" y="4" width="${cw}" height="${base-4}" fill="#D64545" fill-opacity=".22"/>${area}${line}<line x1="0" y1="${base}" x2="${W}" y2="${base}" stroke="currentColor" stroke-width="1.2"/>${dots}</svg>`;
 const cell=(k,l)=>`<th>${l}</th>`;
 return `<div class="fj-sc"><div class="fj-sc-chart">${sv}<table class="fj-sctab"><tr><th>Trimestre 1</th><th>Trimestre 2</th><th>Trimestre 3</th><th class="gen">Générale</th></tr><tr><td>${N('sc1',20)}</td><td>${N('sc2',20)}</td><td>${N('sc3',20)}</td><td class="gen"><b>${sco==null?'—':String(sco).replace('.',',')}</b></td></tr></table></div><p class="mu" style="margin:6px 0 0;font-size:12px"><i style="display:inline-block;width:11px;height:11px;background:#D64545;opacity:.4;border-radius:2px;vertical-align:-1px"></i> Moyenne générale · en surveillance (moyenne des trimestres renseignés, sur 20).</p></div>`}
function fRadar(t,p){
 const P=S[t].players||[],ax=FJ_TESTS.map(([k,l])=>{const v=P.map(q=>fVal(q.fiche||{},k)).filter(x=>x!=null);return v.length?{k,l:FJ_SHORT[k]||l,lo:Math.min(...v),hi:Math.max(...v),avg:v.reduce((a,b)=>a+b,0)/v.length,pv:fVal(p.fiche||{},k)}:null}).filter(Boolean);
 const head='<h3 style="margin:0">Profil des tests · comparé à la moyenne du groupe</h3>';
 if(ax.length<3)return `<div class="card fj-radar">${head}<p class="mu" style="margin:0">Renseigne les résultats d’au moins 3 tests (pour le groupe) pour afficher le graphique.</p></div>`;
 const n=ax.length,cx=240,cy=170,R=108,sc=(a,v)=>{if(v==null)return 0;const r=a.hi===a.lo?.5:(v-a.lo)/(a.hi-a.lo);return 10+(FJ_LOWER.includes(a.k)?1-r:r)*90};
 const pt=(i,s)=>{const a=-Math.PI/2+i*2*Math.PI/n,r=R*s/100;return [cx+r*Math.cos(a),cy+r*Math.sin(a)]},pts=f=>ax.map((a,i)=>pt(i,f(a)).map(x=>x.toFixed(1)).join(',')).join(' ');
 const rings=[25,50,75,100].map(s=>`<polygon points="${pts(()=>s)}" fill="none" stroke="#9aa8bb" stroke-width=".6" opacity=".75"/>`).join('');
 const spokes=ax.map((_,i)=>{const [x,y]=pt(i,100);return `<line x1="${cx}" y1="${cy}" x2="${x.toFixed(1)}" y2="${y.toFixed(1)}" stroke="#9aa8bb" stroke-width=".5" opacity=".6"/>`}).join('');
 const labels=ax.map((a,i)=>{const [x,y]=pt(i,114),c=Math.cos(-Math.PI/2+i*2*Math.PI/n),s=Math.sin(-Math.PI/2+i*2*Math.PI/n);return `<text x="${x.toFixed(1)}" y="${(y+(s>.9?9:s<-.9?-1:4)).toFixed(1)}" font-size="10.5" text-anchor="${c>.25?'start':c<-.25?'end':'middle'}" fill="currentColor">${E(a.l)}</text>`}).join('');
 const dots=ax.map((a,i)=>{if(a.pv==null)return '';const [x,y]=pt(i,sc(a,a.pv));return `<circle cx="${x.toFixed(1)}" cy="${y.toFixed(1)}" r="3" fill="#E0A800"/>`}).join('');
 const g=P.filter(q=>FJ_TESTS.some(([k])=>fVal(q.fiche||{},k)!=null)).length;
 return `<div class="card fj-radar">${head}<svg viewBox="0 0 480 340">${rings}${spokes}<polygon points="${pts(a=>sc(a,a.avg))}" fill="#0B2A4A" fill-opacity=".12" stroke="#0B2A4A" stroke-width="2" stroke-dasharray="5 3"/><polygon points="${pts(a=>sc(a,a.pv))}" fill="#F2C200" fill-opacity=".38" stroke="#E0A800" stroke-width="2"/>${dots}${labels}</svg><div class="rd-side"><div class="fj-rdl"><span><i style="background:#F2C200"></i>${E(p.name)}</span><span><i style="background:#0B2A4A"></i>Moyenne du groupe (${g} joueur${g>1?'s':''})</span></div><p class="mu" style="margin:0;font-size:12px">Dernier résultat renseigné (2ème semestre, sinon 1er). Chaque axe va du moins bon (centre) au meilleur (bord) résultat du groupe ; pour les tests de temps et de slalom, l’échelle est inversée. Un test non renseigné pour le joueur est placé au centre.</p></div></div>`}
const FJ_POS={'Gardien':[50,90],'Latéral droit':[88,68],'Défenseur central':[50,70],'Latéral gauche':[12,68],'Milieu défensif':[50,55],'Milieu relayeur':[30,42],'Milieu offensif':[50,32],'Ailier droit':[85,22],'Ailier gauche':[15,22],'Attaquant':[50,14]};
const FJ_DEF={'Gardien':'Gardien','Défenseur':'Défenseur central','Milieu':'Milieu relayeur','Attaquant':'Attaquant'};
function fSet(t,i,k,v){const p=S[t].players[i];p.fiche=p.fiche||{};p.fiche[k]=v;save()}
function fSetR(t,i,k,v){fSet(t,i,k,v);render()}
function fPhoto(t,i,el){const f=el.files[0];if(!f)return;const r=new FileReader();r.onload=e=>{const im=new Image();im.onload=()=>{const s=Math.min(1,360/Math.max(im.width,im.height)),c=document.createElement('canvas');c.width=im.width*s;c.height=im.height*s;c.getContext('2d').drawImage(im,0,0,c.width,c.height);fSetR(t,i,'photo',c.toDataURL('image/jpeg',.82))};im.src=e.target.result};r.readAsDataURL(f)}
function fBars(vals,color,unit){const mx=Math.max(1,...vals.map(v=>+v||0)),w=300,h=110;return `<svg viewBox="0 0 ${w} ${h+34}" style="width:100%;max-width:340px">${vals.map((v,k)=>{v=+v||0;const bh=v?Math.max(4,v/mx*h):0,x=k*33+4;return `<rect x="${x}" y="${h-bh+14}" width="26" height="${bh}" rx="3" fill="${color}"/><text x="${x+13}" y="${h-bh+10}" font-size="10" text-anchor="middle" fill="currentColor">${v||''}</text><text x="${x+13}" y="${h+28}" font-size="9" text-anchor="middle" fill="currentColor" opacity=".7">${FJ_MOIS[k]}</text>`}).join('')}</svg>`}
function ficheJoueur(t,p,i,A,M){
 const f=p.fiche||{},nm=p.name.split(' '),pr=nm.length>1?nm[nm.length-1]:'',nom=nm.length>1?nm.slice(0,-1).join(' '):p.name;
 const I=(k,ph,ty,r)=>`<input type="${ty||'text'}" value="${E(f[k]||'')}" placeholder="${ph||''}" onchange="${r?'fSetR':'fSet'}('${t}',${i},'${k}',this.value)">`;
 const N=(k,mx)=>`<input class="n" type="number" step="any" ${mx?'max="'+mx+'"':''} value="${E(f[k]??'')}" onchange="fSetR('${t}',${i},'${k}',this.value)">`;
 const num=k=>f[k]===''||f[k]==null?null:+f[k];
 const avg=a=>{a=a.filter(v=>v!=null&&!isNaN(v));return a.length?Math.round(a.reduce((s,v)=>s+v,0)/a.length*10)/10:null};
 const pa=A.filter(x=>x.status&&Object.prototype.hasOwnProperty.call(x.status,p.name)),c={present:0,absent:0,excused:0,injured:0};pa.forEach(x=>{if(c[x.status[p.name]]!==undefined)c[x.status[p.name]]++});
 const pct=pa.length?Math.round(c.present/pa.length*100):0,ang=pct/100*360,rad=a=>(a-90)*Math.PI/180,ex=50+45*Math.cos(rad(ang)),ey=50+45*Math.sin(rad(ang));
 const donut=pa.length?(pct>=100?`<circle cx="50" cy="50" r="45" fill="#F2C200"/>`:`<circle cx="50" cy="50" r="45" fill="#D5DDE8"/><path d="M50 50L50 5A45 45 0 ${ang>180?1:0} 1 ${ex} ${ey}Z" fill="#F2C200"/>`)+`<circle cx="50" cy="50" r="26" fill="var(--sf)"/><text x="50" y="55" text-anchor="middle" font-size="16" font-weight="700" fill="currentColor">${pct}%</text>`:`<circle cx="50" cy="50" r="45" fill="#D5DDE8"/><text x="50" y="54" text-anchor="middle" font-size="11" fill="#5B6B82">—</text>`;
 const posName=f.fpos||FJ_DEF[p.pos]||'',pt=FJ_POS[posName];
 const pitch=`<svg viewBox="0 0 100 100" class="fj-pitch"><rect x="2" y="2" width="96" height="96" fill="none" stroke="#9aa8bb"/><line x1="2" y1="50" x2="98" y2="50" stroke="#9aa8bb"/><circle cx="50" cy="50" r="10" fill="none" stroke="#9aa8bb"/><rect x="25" y="2" width="50" height="16" fill="none" stroke="#9aa8bb"/><rect x="25" y="82" width="50" height="16" fill="none" stroke="#9aa8bb"/>${pt?`<circle cx="${pt[0]}" cy="${pt[1]}" r="5" fill="#D64545"/>`:''}</svg>`;
 const isCup=m=>/coupe|gambardella/i.test(m.comp||'');
 const mine=m=>{const L=lineupData(m),st=Object.values(L.starters).includes(p.name),ca=L.called.includes(p.name)||(L.bench||[]).includes(p.name);return {st,ca:st||ca,min:+((m.bilan||{}).players?.[p.name]||{}).minutes||0}};
 const row=(lbl,list)=>{const r=list.map(mine),T=r.filter(x=>x.st).length,R=r.filter(x=>x.ca&&!x.st).length,J=T+R,mn=r.reduce((s,x)=>s+x.min,0),g=list.reduce((s,m)=>s+(m.goals||[]).filter(x=>x.side==='for'&&x.scorer===p.name).length,0),d=list.reduce((s,m)=>s+(m.goals||[]).filter(x=>x.side==='for'&&x.assist===p.name).length,0);const dur=+S[t].matchDur||90,inv=list.filter((m,k)=>r[k].ca),tg=inv.reduce((s,m)=>s+(+m.sf||0),0),f1=(x,n)=>x.toFixed(n).replace('.',',');return `<tr><th>${lbl}</th><td class="c">${T}</td><td class="c">${R}</td><td class="c">${list.length-J}</td><td class="c">${g}</td><td class="c">${d}</td><td class="c">${J}</td><td class="c">${mn||'—'}</td><td class="c">${J&&mn?Math.round(mn/J):'—'}</td><td class="c">${list.length}</td><td class="c">${list.length&&mn?f1(mn/(list.length*dur)*100,0)+' %':'—'}</td><td class="c">${mn?f1(g/mn,3):'—'}</td><td class="c">${mn?f1(d/mn,3):'—'}</td><td class="c">${tg?f1((g+d)/tg*100,0)+' %':'—'}</td></tr>`};
 const champ=M.filter(m=>!isCup(m)),cup=M.filter(isCup),sc=['tech','tact','phy','men'].map(k=>num('ev_'+k)),mean=avg(sc);
 const sco=avg([num('sc1'),num('sc2'),num('sc3')]);
 const evl=[['tech','Technique','#dbe7f7'],['tact','Tactique','#dcefe1'],['phy','Physique','#f7f2c9'],['men','Mental','#f6d4d4']];
 const tst=(s)=>FJ_TESTS.map(([k])=>`<td class="c"><input class="n" type="number" step="any" value="${E(f['t'+s+k]??'')}" onchange="fSetR('${t}',${i},'t${s}${k}',this.value)"></td>`).join('');
 const evo=FJ_TESTS.map(([k])=>{const a=num('t1'+k),b=num('t2'+k);return `<td class="c"><b>${a!=null&&b!=null?(b-a>0?'+':'')+Math.round((b-a)*100)/100:'—'}</b></td>`}).join('');
 const gh=FJ_MOIS.map((_,k)=>f['gh'+k]),gw=FJ_MOIS.map((_,k)=>f['gw'+k]),last=a=>{const v=a.map(x=>+x||0).filter(Boolean);return v.length>1?Math.round((v[v.length-1]-v[0])*10)/10:'—'};
 return `<button class="b" onclick="suiviOpenPlayer('')">← Retour à la liste</button> <button class="b" onclick="window.print()">🖨 Imprimer la fiche</button>
<div class="fj">
<div class="fj-head"><img src="${document.querySelector('.crest')?.src||''}" alt=""><div><h2>Fiche individuelle Pau FC ${E(p.ageGroup||t)}</h2><div class="fj-season">Saison 2026/2027</div></div></div>
<div class="fj-top">
 <div class="fj-left"><div class="card"><h3>Caractéristiques du joueur</h3><div class="fj-id"><div class="fj-car">
  <label>Nom</label><input value="${E(f.nom??nom)}" onchange="fSet('${t}',${i},'nom',this.value)"><label>Prénom</label><input value="${E(f.prenom??pr)}" onchange="fSet('${t}',${i},'prenom',this.value)">
  <label>Date de naissance</label>${I('dob','','date')}<label>Nationalité</label>${I('nat')}
  <label>Œil moteur</label><select onchange="fSet('${t}',${i},'oeil',this.value)">${['','Droit','Gauche'].map(o=>`<option ${f.oeil===o?'selected':''}>${o}</option>`).join('')}</select>
  <label>Pied fort</label><select onchange="fSet('${t}',${i},'pied',this.value)">${['','Droit','Gauche','Les deux'].map(o=>`<option ${f.pied===o?'selected':''}>${o}</option>`).join('')}</select>
  <label>Au club depuis</label>${I('depuis','ex. 2019')}<label>Dernier club</label>${I('dernier')}
  <label>Poste</label><select onchange="fSetR('${t}',${i},'fpos',this.value)"><option value="">—</option>${Object.keys(FJ_POS).map(o=>`<option ${posName===o?'selected':''}>${o}</option>`).join('')}</select></div><div class="fj-side"><div class="fj-photo">${f.photo?`<img src="${f.photo}" alt="Photo de ${E(p.name)}">`:'<div class="fj-nophoto">Pas de photo</div>'}<label class="fj-file">${f.photo?'Changer la photo':'Ajouter une photo'}<input type="file" accept="image/*" onchange="fPhoto('${t}',${i},this)"></label></div>${pitch}</div></div></div><div class="card fj-presc"><svg viewBox="0 0 100 100">${donut}</svg><div><h3 style="margin:0 0 6px">Présence aux séances</h3><div class="fj-pres"><span>Présent <b>${c.present}</b></span><span>Absent <b>${c.absent}</b></span><span>Excusé <b>${c.excused}</b></span><span>Blessé <b>${c.injured}</b></span><span>Total <b>${pa.length}</b></span></div></div></div></div>
 <div class="card"><h3>Croissance</h3><div class="mu">Taille (cm)</div>${fBars(gh,'#e8646b')}<div class="mu">Poids (kg)</div>${fBars(gw,'#F2B21B')}
  <div class="tw fj-gtab"><table style="min-width:0"><tr><th></th>${FJ_MOIS.map(m=>`<th class="c">${m}</th>`).join('')}</tr><tr><th>cm</th>${FJ_MOIS.map((_,k)=>`<td><input class="n" type="number" value="${E(f['gh'+k]??'')}" onchange="fSetR('${t}',${i},'gh${k}',this.value)"></td>`).join('')}</tr><tr><th>kg</th>${FJ_MOIS.map((_,k)=>`<td><input class="n" type="number" step="any" value="${E(f['gw'+k]??'')}" onchange="fSetR('${t}',${i},'gw${k}',this.value)"></td>`).join('')}</tr></table></div>
  <p class="mu">Évolution · taille : <b>${last(gh)}</b> cm · poids : <b>${last(gw)}</b> kg</p></div>
</div>
<h3>Statistiques entraînements et résultats tests</h3>
<div class="fj-mid">
<div class="card tw"><table class="data-table"><tr><th>Tests ${E(t)} 26/27</th>${FJ_TESTS.map(([,l])=>`<th class="c">${l}</th>`).join('')}</tr><tr><th>1er semestre</th>${tst(1)}</tr><tr><th>2ème semestre</th>${tst(2)}</tr><tr><th>Évolution</th>${evo}</tr></table></div>${fRadar(t,p)}</div>
<div class="fj-p2"><div class="fj-p2t">${E(f.nom??nom)} ${E(f.prenom??pr)} · ${E(p.ageGroup||t)} · Saison 2026/2027</div><h3>Statistiques compétition</h3>
<div class="card tw"><p class="mu" style="margin:0 0 8px">Durée d’un match ${E(t)} : <input class="n" type="number" min="1" value="${+S[t].matchDur||90}" onchange="S['${t}'].matchDur=+this.value||90;save();render()"> min · % temps de jeu = minutes jouées ÷ (matchs de l’équipe × durée) · % implication = (buts + passes décisives) ÷ buts de l’équipe dans les matchs où le joueur était convoqué.</p><table class="data-table"><tr><th></th><th class="c">Titulaire</th><th class="c">Remplaçant</th><th class="c">Repos / abs.</th><th class="c">Buts</th><th class="c">Passes déc.</th><th class="c">Matchs joués</th><th class="c">Temps de jeu</th><th class="c">Moy. / match</th><th class="c">Matchs équipe</th><th class="c">% temps de jeu</th><th class="c">Buts / min</th><th class="c">Passes déc. / min</th><th class="c">% implication buts</th></tr>${row('Championnat',champ)}${row('Coupe',cup)}${row('Total',M)}</table></div>
<div class="fj-two fj-one"><div class="card"><h3 style="margin-top:0">Scolarité (moyenne /20)</h3>${fScol(N,[num('sc1'),num('sc2'),num('sc3')],sco)}</div>
</div>
<div class="fj-two"><div class="card"><h3 style="margin-top:0">Évaluation sportive</h3>${evl.map(([k,l,bg])=>`<div class="fj-ev"><div style="background:${bg};color:#14213D"><b>${l}</b><br>${N('ev_'+k,20)}</div><textarea placeholder="Bilan ${l.toLowerCase()}" onchange="fSet('${t}',${i},'bi_${k}',this.value)">${E(f['bi_'+k]||'')}</textarea></div>`).join('')}</div>
<div class="card"><h3 style="margin-top:0">Objectifs N+1</h3><textarea style="min-height:230px" onchange="fSet('${t}',${i},'obj',this.value)">${E(f.obj||'')}</textarea></div></div></div>
</div>`}

window.addEventListener("hashchange",()=>{keep=0;openedMatch=pendingOpen;pendingOpen=null;render()});
render();
</script></body></html>
