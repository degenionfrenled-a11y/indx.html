# indx.html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nuñez Family Savings Vault</title>
<link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@700;900&family=Lato:wght@300;400;700&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css"/>
<style>
  :root {
    --gold: #C9A84C; --gold2: #E8CC80; --gold3: #8B6914;
    --dark: #0A0705; --dark2: rgba(10,7,5,0.90); --dark3: rgba(20,14,8,0.97);
    --cream: #F5EDD8; --cream2: rgba(245,237,216,0.6);
    --red: #C0392B; --green: #1E8449; --green2: #27AE60;
  }
  * { margin:0; padding:0; box-sizing:border-box; }
  html, body { min-height:100vh; font-family:'Lato',sans-serif; color:var(--cream); overflow-x:hidden; }

  #bg {
    position:fixed; inset:0; z-index:0;
    background: url('YOUR_FAMILY_PHOTO_URL_HERE') center/cover no-repeat;
    background-color:#1a1006;
  }
  #bg::after { content:''; position:absolute; inset:0; background:linear-gradient(160deg,rgba(5,3,1,0.83) 0%,rgba(10,7,5,0.80) 50%,rgba(15,10,3,0.86) 100%); }

  #frame { position:fixed; inset:12px; z-index:1; pointer-events:none; border:1px solid rgba(201,168,76,0.25); border-radius:4px; }
  #frame::before,#frame::after { content:''; position:absolute; border:1px solid rgba(201,168,76,0.12); border-radius:2px; }
  #frame::before { inset:6px; } #frame::after { inset:12px; }

  .corner { position:fixed; z-index:2; width:40px; height:40px; pointer-events:none; }
  .corner svg { width:100%; height:100%; }
  .c-tl{top:8px;left:8px} .c-tr{top:8px;right:8px;transform:scaleX(-1)}
  .c-bl{bottom:8px;left:8px;transform:scaleY(-1)} .c-br{bottom:8px;right:8px;transform:scale(-1)}

  #app { position:relative; z-index:10; min-height:100vh; display:flex; flex-direction:column; }

  /* HEADER */
  header { text-align:center; padding:3rem 1rem 1.8rem; }
  .family-crest { display:flex; align-items:center; justify-content:center; margin-bottom:0.7rem; }
  .family-crest i { font-size:2.8rem; color:var(--gold); filter:drop-shadow(0 0 14px rgba(201,168,76,0.7)); animation:float 4s ease-in-out infinite; }
  @keyframes float { 0%,100%{transform:translateY(0)} 50%{transform:translateY(-7px)} }
  h1 { font-family:'Cinzel',serif; font-size:clamp(1.5rem,5vw,3rem); font-weight:900; letter-spacing:0.06em; line-height:1.1; background:linear-gradient(180deg,var(--gold2) 0%,var(--gold) 50%,var(--gold3) 100%); -webkit-background-clip:text; -webkit-text-fill-color:transparent; background-clip:text; }
  .tagline { font-size:0.72rem; letter-spacing:0.35em; text-transform:uppercase; color:var(--cream2); margin-top:0.4rem; }
  .gold-rule { display:flex; align-items:center; gap:1rem; margin:0.8rem auto 0; max-width:320px; }
  .gold-rule span { flex:1; height:1px; background:linear-gradient(90deg,transparent,var(--gold),transparent); }
  .gold-rule i { font-size:0.65rem; color:var(--gold); }
  .year-pill { display:inline-flex; align-items:center; gap:0.4rem; margin-top:0.7rem; padding:0.25rem 1.1rem; border:1px solid rgba(201,168,76,0.4); border-radius:99px; font-family:'Cinzel',serif; font-size:0.78rem; color:var(--gold2); letter-spacing:0.12em; background:rgba(201,168,76,0.08); }

  main { flex:1; max-width:960px; width:100%; margin:0 auto; padding:0 1rem 4rem; }

  /* GLASS */
  .glass { background:var(--dark2); border:1px solid rgba(201,168,76,0.18); border-radius:16px; backdrop-filter:blur(18px); -webkit-backdrop-filter:blur(18px); box-shadow:0 8px 40px rgba(0,0,0,0.5),inset 0 1px 0 rgba(201,168,76,0.15); }
  .glass-top { position:relative; overflow:hidden; }
  .glass-top::before { content:''; position:absolute; top:0; left:0; right:0; height:1px; background:linear-gradient(90deg,transparent,var(--gold2),transparent); opacity:0.6; }

  /* STATS */
  .summary-grid { display:grid; grid-template-columns:repeat(2,1fr); gap:0.8rem; margin-bottom:1rem; }
  @media(min-width:600px){ .summary-grid { grid-template-columns:repeat(4,1fr); } }
  .stat-card { padding:1.1rem 0.8rem; text-align:center; border-radius:14px; transition:transform 0.2s; animation:fadeUp 0.5s ease both; }
  .stat-card:nth-child(1){animation-delay:0.1s} .stat-card:nth-child(2){animation-delay:0.2s} .stat-card:nth-child(3){animation-delay:0.3s} .stat-card:nth-child(4){animation-delay:0.4s}
  .stat-card:hover { transform:translateY(-3px); }
  @keyframes fadeUp { from{opacity:0;transform:translateY(16px)} to{opacity:1;transform:translateY(0)} }
  .stat-icon { font-size:1.2rem; margin-bottom:0.4rem; }
  .stat-label { font-size:0.62rem; text-transform:uppercase; letter-spacing:0.14em; color:var(--cream2); margin-bottom:0.3rem; }
  .stat-value { font-family:'Cinzel',serif; font-size:1.3rem; font-weight:700; color:var(--gold2); }
  .stat-value.green{color:#52d68a} .stat-value.red{color:#ff7b6b}

  /* BACKUP STATUS BAR */
  .backup-bar {
    display:flex; align-items:center; justify-content:space-between;
    padding:0.45rem 1rem; margin-bottom:1rem;
    background:rgba(39,174,96,0.07); border:1px solid rgba(39,174,96,0.2);
    border-radius:10px; font-size:0.72rem; gap:0.5rem; flex-wrap:wrap;
  }
  .backup-left { display:flex; align-items:center; gap:0.5rem; color:var(--cream2); }
  .backup-left i { color:var(--green2); font-size:0.68rem; }
  .backup-left strong { color:#52d68a; }
  .backup-right { display:flex; gap:0.5rem; }
  .btn-backup-action { padding:0.25rem 0.7rem; border-radius:6px; font-size:0.68rem; font-weight:700; cursor:pointer; border:none; font-family:'Lato',sans-serif; letter-spacing:0.04em; text-transform:uppercase; display:inline-flex; align-items:center; gap:0.3rem; transition:all 0.2s; }
  .btn-backup-action i { font-size:0.62rem; }
  .btn-export { background:rgba(201,168,76,0.15); color:var(--gold2); border:1px solid rgba(201,168,76,0.3); }
  .btn-export:hover { background:rgba(201,168,76,0.3); }
  .btn-import { background:rgba(39,174,96,0.15); color:#52d68a; border:1px solid rgba(39,174,96,0.3); }
  .btn-import:hover { background:rgba(39,174,96,0.3); }
  .btn-recover { background:rgba(192,57,43,0.15); color:#ff7b6b; border:1px solid rgba(192,57,43,0.3); }
  .btn-recover:hover { background:rgba(192,57,43,0.3); }
  #importFileInput { display:none; }

  /* PROGRESS */
  .progress-wrap { padding:1.3rem 1.4rem; margin-bottom:1rem; }
  .progress-header { display:flex; justify-content:space-between; align-items:center; margin-bottom:0.8rem; }
  .progress-title { font-family:'Cinzel',serif; font-size:0.92rem; color:var(--gold2); letter-spacing:0.05em; display:flex; align-items:center; gap:0.5rem; }
  .progress-title i { color:var(--gold); font-size:0.82rem; }
  .progress-pct { font-size:0.85rem; color:var(--gold); font-weight:700; }
  .bar-track { height:12px; background:rgba(255,255,255,0.07); border-radius:99px; overflow:hidden; border:1px solid rgba(201,168,76,0.15); }
  .bar-fill { height:100%; background:linear-gradient(90deg,var(--gold3),var(--gold),var(--gold2)); border-radius:99px; transition:width 1s cubic-bezier(0.4,0,0.2,1); position:relative; min-width:2px; }
  .bar-fill::after { content:''; position:absolute; inset:0; background:repeating-linear-gradient(90deg,transparent 0px,transparent 12px,rgba(255,255,255,0.08) 12px,rgba(255,255,255,0.08) 14px); animation:barMove 2s linear infinite; }
  @keyframes barMove { from{background-position:0 0} to{background-position:28px 0} }
  .bar-sub { font-size:0.72rem; color:var(--cream2); margin-top:0.5rem; text-align:right; }

  /* TABS */
  .tabs { display:flex; background:rgba(10,7,5,0.7); border:1px solid rgba(201,168,76,0.15); border-radius:12px; padding:4px; margin-bottom:1rem; gap:4px; backdrop-filter:blur(10px); }
  .tab-btn { flex:1; padding:0.55rem 0.2rem; text-align:center; border-radius:9px; cursor:pointer; font-size:0.72rem; font-weight:700; color:var(--cream2); border:none; background:none; letter-spacing:0.03em; transition:all 0.22s; font-family:'Lato',sans-serif; display:flex; align-items:center; justify-content:center; gap:0.3rem; }
  .tab-btn i { font-size:0.76rem; }
  .tab-btn.active { background:linear-gradient(135deg,var(--gold3),var(--gold)); color:var(--dark); box-shadow:0 2px 12px rgba(201,168,76,0.3); }
  .tab-pane { display:none; }
  .tab-pane.active { display:block; animation:fadeUp 0.3s ease; }

  /* SECTION TITLE */
  .sec-title { font-family:'Cinzel',serif; font-size:1rem; color:var(--gold2); letter-spacing:0.08em; margin-bottom:1rem; display:flex; align-items:center; gap:0.6rem; }
  .sec-title i { color:var(--gold); font-size:0.88rem; }
  .sec-title::after { content:''; flex:1; height:1px; background:rgba(201,168,76,0.2); }

  /* FORM */
  .form-card { padding:1.4rem; margin-bottom:1rem; }
  .form-row { display:grid; grid-template-columns:1fr 1fr; gap:1rem; margin-bottom:1rem; }
  @media(max-width:480px){ .form-row { grid-template-columns:1fr; } }
  .field label { display:flex; align-items:center; gap:0.4rem; font-size:0.68rem; text-transform:uppercase; letter-spacing:0.12em; color:var(--cream2); margin-bottom:0.4rem; }
  .field label i { font-size:0.62rem; color:var(--gold); }
  input,select,textarea { width:100%; background:rgba(255,255,255,0.05); border:1px solid rgba(201,168,76,0.2); border-radius:10px; color:var(--cream); padding:0.7rem 1rem; font-family:'Lato',sans-serif; font-size:0.9rem; outline:none; transition:border-color 0.2s,box-shadow 0.2s; }
  input:focus,select:focus { border-color:var(--gold); box-shadow:0 0 0 3px rgba(201,168,76,0.12); }
  select option { background:#1a1006; color:var(--cream); }

  /* BUTTONS */
  .btn { padding:0.75rem 1.4rem; border-radius:10px; border:none; font-family:'Lato',sans-serif; font-weight:700; font-size:0.86rem; cursor:pointer; transition:all 0.22s; letter-spacing:0.06em; text-transform:uppercase; display:inline-flex; align-items:center; justify-content:center; gap:0.45rem; }
  .btn i { font-size:0.8rem; }
  .btn-gold { width:100%; background:linear-gradient(135deg,var(--gold3) 0%,var(--gold) 50%,var(--gold2) 100%); color:var(--dark); box-shadow:0 4px 16px rgba(201,168,76,0.2); }
  .btn-gold:hover { transform:translateY(-2px); box-shadow:0 6px 24px rgba(201,168,76,0.4); }
  .btn-sm { padding:0.32rem 0.7rem; font-size:0.7rem; border-radius:7px; }
  .btn-danger { background:rgba(192,57,43,0.18); color:#ff7b6b; border:1px solid rgba(192,57,43,0.3); }
  .btn-danger:hover { background:rgba(192,57,43,0.35); }
  .btn-outline-gold { background:transparent; border:1px solid rgba(201,168,76,0.4); color:var(--gold2); }
  .btn-outline-gold:hover { background:rgba(201,168,76,0.1); }

  /* MEMBERS */
  .members-grid { display:grid; grid-template-columns:repeat(auto-fill,minmax(185px,1fr)); gap:0.8rem; margin-bottom:1rem; }
  .member-card { padding:1rem; border-radius:13px; display:flex; align-items:center; gap:0.8rem; animation:fadeUp 0.3s ease; transition:transform 0.2s,border-color 0.2s; }
  .member-card:hover { transform:translateY(-2px); border-color:rgba(201,168,76,0.4); }
  .member-avatar { width:42px; height:42px; border-radius:50%; background:linear-gradient(135deg,var(--gold3),var(--gold)); display:flex; align-items:center; justify-content:center; font-family:'Cinzel',serif; font-size:0.95rem; font-weight:700; color:var(--dark); flex-shrink:0; }
  .member-info { flex:1; min-width:0; }
  .member-name { font-weight:700; font-size:0.88rem; white-space:nowrap; overflow:hidden; text-overflow:ellipsis; }
  .member-bal { font-size:0.72rem; color:var(--gold); font-weight:700; margin-top:2px; display:flex; align-items:center; gap:0.3rem; }

  /* TRANSACTIONS */
  .tx-list { display:flex; flex-direction:column; gap:0.5rem; }
  .tx-item { padding:0.85rem 1rem; border-radius:12px; display:flex; align-items:center; gap:0.85rem; animation:fadeUp 0.3s ease; transition:border-color 0.2s; }
  .tx-item:hover { border-color:rgba(201,168,76,0.3); }
  .tx-icon { width:34px; height:34px; border-radius:50%; display:flex; align-items:center; justify-content:center; flex-shrink:0; font-size:0.78rem; }
  .tx-icon.deposit { background:rgba(39,174,96,0.18); color:#52d68a; border:1px solid rgba(39,174,96,0.3); }
  .tx-icon.expense { background:rgba(192,57,43,0.18); color:#ff7b6b; border:1px solid rgba(192,57,43,0.3); }
  .tx-body { flex:1; min-width:0; }
  .tx-who { font-weight:700; font-size:0.86rem; white-space:nowrap; overflow:hidden; text-overflow:ellipsis; display:flex; align-items:center; gap:0.35rem; }
  .tx-who i { font-size:0.7rem; color:var(--cream2); flex-shrink:0; }
  .tx-note { font-size:0.7rem; color:var(--cream2); margin-top:1px; }
  .tx-date { font-size:0.68rem; color:rgba(245,237,216,0.35); display:flex; align-items:center; gap:0.3rem; margin-top:2px; }
  .tx-right { display:flex; align-items:center; gap:0.5rem; flex-shrink:0; }
  .tx-amt { font-family:'Cinzel',serif; font-size:0.92rem; font-weight:700; }
  .tx-amt.deposit{color:#52d68a} .tx-amt.expense{color:#ff7b6b}

  /* YEAR-END */
  .vault-hero { text-align:center; padding:1.8rem 1.4rem 1.4rem; margin-bottom:1rem; position:relative; overflow:hidden; }
  .vault-hero::before { content:''; position:absolute; inset:0; background:radial-gradient(ellipse at 50% 0%,rgba(201,168,76,0.12) 0%,transparent 70%); }
  .vault-big-label { font-size:0.7rem; letter-spacing:0.25em; text-transform:uppercase; color:var(--cream2); margin-bottom:0.5rem; display:flex; align-items:center; justify-content:center; gap:0.4rem; }
  .vault-big-label i { color:var(--gold); }
  .vault-big-amount { font-family:'Cinzel',serif; font-size:clamp(2.3rem,8vw,4.2rem); font-weight:900; background:linear-gradient(180deg,var(--gold2),var(--gold)); -webkit-background-clip:text; -webkit-text-fill-color:transparent; background-clip:text; line-height:1; }
  .vault-sub { font-size:0.8rem; color:var(--cream2); margin-top:0.6rem; margin-bottom:1.4rem; }
  .vault-sub strong { color:var(--gold); }
  .btn-break { background:linear-gradient(135deg,#8B1A1A,#C0392B,#E74C3C); color:white; padding:0.9rem 2.2rem; font-size:0.95rem; border-radius:12px; box-shadow:0 4px 24px rgba(192,57,43,0.3); width:100%; max-width:300px; }
  .btn-break:hover { transform:translateY(-2px); box-shadow:0 8px 32px rgba(192,57,43,0.5); }

  /* ADMIN BAR */
  .admin-bar { display:flex; align-items:center; justify-content:space-between; padding:0.5rem 1rem; background:rgba(201,168,76,0.08); border:1px solid rgba(201,168,76,0.2); border-radius:10px; margin-bottom:1rem; animation:fadeUp 0.3s ease; }
  .admin-badge { display:flex; align-items:center; gap:0.5rem; color:var(--gold2); font-weight:700; letter-spacing:0.05em; text-transform:uppercase; font-size:0.72rem; }
  .admin-badge i { color:var(--green2); font-size:0.5rem; animation:blink 2s infinite; }
  @keyframes blink { 0%,100%{opacity:1} 50%{opacity:0.2} }
  .btn-logout { background:rgba(255,255,255,0.06); border:1px solid rgba(255,255,255,0.12); color:var(--cream2); padding:0.3rem 0.8rem; border-radius:7px; font-size:0.7rem; font-weight:700; cursor:pointer; transition:all 0.2s; font-family:'Lato',sans-serif; letter-spacing:0.04em; text-transform:uppercase; display:inline-flex; align-items:center; gap:0.4rem; }
  .btn-logout:hover { background:rgba(255,255,255,0.12); color:var(--cream); }

  /* VIEW NOTICE */
  .view-notice { font-size:0.7rem; color:rgba(245,237,216,0.3); letter-spacing:0.08em; text-transform:uppercase; text-align:center; margin-bottom:0.8rem; display:flex; align-items:center; justify-content:center; gap:0.4rem; }
  .view-notice span { color:var(--gold); cursor:pointer; text-decoration:underline dotted; }
  .view-notice span:hover { color:var(--gold2); }

  /* LOGIN */
  #loginOverlay { display:none; position:fixed; inset:0; z-index:200; background:rgba(5,3,1,0.92); align-items:center; justify-content:center; backdrop-filter:blur(8px); }
  #loginOverlay.open { display:flex; }
  .login-box { width:90%; max-width:360px; padding:2.4rem; border-radius:20px; text-align:center; animation:fadeUp 0.4s ease; }
  .login-icon { font-size:2.4rem; color:var(--gold); display:block; margin-bottom:0.7rem; }
  .login-title { font-family:'Cinzel',serif; font-size:1.25rem; color:var(--gold2); margin-bottom:0.3rem; }
  .login-sub { font-size:0.78rem; color:var(--cream2); margin-bottom:1.4rem; letter-spacing:0.08em; }
  #loginError { font-size:0.76rem; color:#ff7b6b; margin-top:0.7rem; display:none; align-items:center; justify-content:center; gap:0.4rem; }

  /* MODALS */
  .modal-overlay { display:none; position:fixed; inset:0; z-index:300; background:rgba(0,0,0,0.78); align-items:center; justify-content:center; backdrop-filter:blur(6px); }
  .modal-overlay.open { display:flex; }
  .modal-box { width:90%; max-width:460px; padding:2rem; border-radius:20px; animation:fadeUp 0.3s ease; text-align:center; max-height:90vh; overflow-y:auto; }
  .modal-icon { font-size:2.2rem; color:var(--gold); margin-bottom:0.7rem; display:block; }
  .modal-title { font-family:'Cinzel',serif; font-size:1.35rem; color:var(--gold2); margin-bottom:0.7rem; }
  .modal-body { color:var(--cream2); font-size:0.86rem; line-height:1.7; margin-bottom:1rem; }
  .share-table { width:100%; border-collapse:collapse; margin:0.8rem 0; text-align:left; }
  .share-table td { padding:0.5rem; font-size:0.85rem; border-bottom:1px solid rgba(201,168,76,0.1); }
  .share-table .td-name { display:flex; align-items:center; gap:0.4rem; }
  .share-table .td-name i { color:var(--cream2); font-size:0.7rem; }
  .share-table td:last-child { text-align:right; color:var(--gold); font-weight:700; font-family:'Cinzel',serif; }
  .modal-btns { display:flex; gap:0.8rem; margin-top:1rem; }
  .modal-btns .btn { flex:1; }

  /* BACKUP LOG */
  .backup-log-list { display:flex; flex-direction:column; gap:0.5rem; max-height:340px; overflow-y:auto; }
  .backup-entry { padding:0.8rem 1rem; border-radius:10px; display:flex; align-items:center; justify-content:space-between; gap:0.8rem; }
  .backup-entry-left { display:flex; align-items:center; gap:0.7rem; min-width:0; }
  .backup-entry-icon { width:32px; height:32px; border-radius:50%; background:rgba(39,174,96,0.18); border:1px solid rgba(39,174,96,0.3); color:#52d68a; display:flex; align-items:center; justify-content:center; font-size:0.78rem; flex-shrink:0; }
  .backup-entry-info { min-width:0; }
  .backup-entry-time { font-size:0.78rem; font-weight:700; color:var(--cream); }
  .backup-entry-count { font-size:0.7rem; color:var(--cream2); margin-top:1px; }
  .btn-restore { padding:0.3rem 0.7rem; border-radius:7px; font-size:0.68rem; font-weight:700; cursor:pointer; border:none; font-family:'Lato',sans-serif; text-transform:uppercase; letter-spacing:0.04em; background:rgba(201,168,76,0.18); color:var(--gold2); border:1px solid rgba(201,168,76,0.3); transition:all 0.2s; display:inline-flex; align-items:center; gap:0.3rem; }
  .btn-restore:hover { background:rgba(201,168,76,0.35); }

  /* TOAST */
  #toast { position:fixed; bottom:2rem; left:50%; transform:translateX(-50%) translateY(80px); background:var(--dark3); border:1px solid rgba(201,168,76,0.3); color:var(--cream); padding:0.7rem 1.4rem; border-radius:99px; font-size:0.82rem; box-shadow:0 8px 32px rgba(0,0,0,0.5); transition:transform 0.35s cubic-bezier(0.4,0,0.2,1); z-index:999; white-space:nowrap; font-weight:700; letter-spacing:0.04em; backdrop-filter:blur(10px); display:flex; align-items:center; gap:0.5rem; }
  #toast.show { transform:translateX(-50%) translateY(0); }

  /* EMPTY */
  .empty { text-align:center; padding:2.2rem 1rem; color:rgba(245,237,216,0.25); font-size:0.83rem; letter-spacing:0.06em; }
  .empty i { display:block; font-size:1.6rem; margin-bottom:0.5rem; opacity:0.3; }

  /* LOADING */
  #loadingScreen { position:fixed; inset:0; z-index:500; background:var(--dark); display:flex; flex-direction:column; align-items:center; justify-content:center; gap:1rem; transition:opacity 0.5s; }
  #loadingScreen.hidden { opacity:0; pointer-events:none; }
  .loader-icon { font-size:3.8rem; color:var(--gold); filter:drop-shadow(0 0 16px rgba(201,168,76,0.6)); animation:float 2s ease-in-out infinite; }
  .loader-title { font-family:'Cinzel',serif; font-size:1.4rem; background:linear-gradient(180deg,var(--gold2),var(--gold)); -webkit-background-clip:text; -webkit-text-fill-color:transparent; background-clip:text; }
  .loader-bar { width:200px; height:3px; background:rgba(201,168,76,0.1); border-radius:99px; overflow:hidden; }
  .loader-fill { height:100%; background:linear-gradient(90deg,var(--gold3),var(--gold2)); border-radius:99px; width:0%; animation:loadProgress 1.5s ease forwards; }
  @keyframes loadProgress { to{width:100%} }
  .loader-sub { font-size:0.72rem; color:var(--cream2); letter-spacing:0.1em; display:flex; align-items:center; gap:0.4rem; }
  .loader-sub i { color:var(--gold); animation:spin 1.5s linear infinite; }
  @keyframes spin { to{transform:rotate(360deg)} }

  /* SCROLLBAR */
  ::-webkit-scrollbar { width:5px; }
  ::-webkit-scrollbar-track { background:rgba(255,255,255,0.04); border-radius:99px; }
  ::-webkit-scrollbar-thumb { background:rgba(201,168,76,0.3); border-radius:99px; }
</style>
</head>
<body>

<div id="bg"></div>
<div id="frame"></div>
<div class="corner c-tl"><svg viewBox="0 0 40 40" fill="none"><path d="M2 38 L2 2 L38 2" stroke="#C9A84C" stroke-width="1.5" opacity="0.6"/><path d="M2 20 L8 14 M2 14 L14 2" stroke="#C9A84C" stroke-width="0.8" opacity="0.3"/><circle cx="2" cy="2" r="2" fill="#C9A84C" opacity="0.6"/></svg></div>
<div class="corner c-tr"><svg viewBox="0 0 40 40" fill="none"><path d="M2 38 L2 2 L38 2" stroke="#C9A84C" stroke-width="1.5" opacity="0.6"/><circle cx="2" cy="2" r="2" fill="#C9A84C" opacity="0.6"/></svg></div>
<div class="corner c-bl"><svg viewBox="0 0 40 40" fill="none"><path d="M2 38 L2 2 L38 2" stroke="#C9A84C" stroke-width="1.5" opacity="0.6"/><circle cx="2" cy="2" r="2" fill="#C9A84C" opacity="0.6"/></svg></div>
<div class="corner c-br"><svg viewBox="0 0 40 40" fill="none"><path d="M2 38 L2 2 L38 2" stroke="#C9A84C" stroke-width="1.5" opacity="0.6"/><circle cx="2" cy="2" r="2" fill="#C9A84C" opacity="0.6"/></svg></div>

<!-- LOADING -->
<div id="loadingScreen">
  <i class="fas fa-landmark loader-icon"></i>
  <div class="loader-title">Nuñez Family Vault</div>
  <div class="loader-bar"><div class="loader-fill"></div></div>
  <p class="loader-sub"><i class="fas fa-circle-notch"></i> Loading saved data...</p>
</div>

<!-- ADMIN LOGIN -->
<div id="loginOverlay">
  <div class="login-box glass glass-top">
    <i class="fas fa-shield-halved login-icon"></i>
    <div class="login-title">Admin Access</div>
    <div class="login-sub">Enter password to manage the vault</div>
    <div class="field">
      <label><i class="fas fa-key"></i> Password</label>
      <input type="password" id="pwInput" placeholder="••••••••••••" onkeydown="if(event.key==='Enter')doLogin()" />
    </div>
    <div id="loginError"><i class="fas fa-circle-exclamation"></i> Incorrect password. Try again.</div>
    <br>
    <button class="btn btn-gold" onclick="doLogin()" style="margin-top:0.8rem;"><i class="fas fa-unlock"></i> Unlock Vault</button>
    <br>
    <button class="btn btn-sm btn-outline-gold" onclick="closeLogin()" style="margin-top:0.8rem;width:100%;"><i class="fas fa-eye"></i> Cancel — View Only</button>
  </div>
</div>

<!-- BREAK VAULT MODAL -->
<div class="modal-overlay" id="breakModal">
  <div class="modal-box glass glass-top">
    <i class="fas fa-champagne-glasses modal-icon"></i>
    <div class="modal-title">Break the Vault!</div>
    <div class="modal-body">Savings will be equally distributed. A full backup will be saved automatically before resetting.</div>
    <table class="share-table" id="modalTable"></table>
    <div class="modal-btns">
      <button class="btn btn-outline-gold" onclick="closeBreakModal()"><i class="fas fa-xmark"></i> Cancel</button>
      <button class="btn btn-gold" onclick="confirmBreak()"><i class="fas fa-check"></i> Confirm & Reset</button>
    </div>
  </div>
</div>

<!-- BACKUP HISTORY MODAL -->
<div class="modal-overlay" id="backupModal">
  <div class="modal-box glass glass-top">
    <i class="fas fa-clock-rotate-left modal-icon"></i>
    <div class="modal-title">Backup History</div>
    <div class="modal-body">Your last <strong style="color:var(--gold)">10 automatic backups</strong> are listed below. Click Restore to recover any version.</div>
    <div class="backup-log-list" id="backupLogList"></div>
    <div class="modal-btns" style="margin-top:1.2rem;">
      <button class="btn btn-outline-gold" onclick="closeBackupModal()"><i class="fas fa-xmark"></i> Close</button>
    </div>
  </div>
</div>

<!-- TOAST -->
<div id="toast"><i class="fas fa-check-circle" id="toastIcon"></i><span id="toastMsg"></span></div>

<!-- HIDDEN FILE INPUT -->
<input type="file" id="importFileInput" accept=".json" onchange="importBackup(event)"/>

<div id="app">
  <header>
    <div class="family-crest"><i class="fas fa-landmark"></i></div>
    <h1>Nuñez Family</h1>
    <h1>Savings Vault</h1>
    <div class="gold-rule"><span></span><i class="fas fa-star"></i><span></span></div>
    <p class="tagline">Collective Family Fund &middot; Year-End Break</p>
    <div class="year-pill" id="yearPill"><i class="fas fa-calendar-days"></i> Year 2025</div>
  </header>

  <main>
    <!-- Admin bar -->
    <div id="adminBar" class="admin-bar" style="display:none;">
      <div class="admin-badge"><i class="fas fa-circle"></i> Admin Mode Active</div>
      <button class="btn-logout" onclick="logout()"><i class="fas fa-right-from-bracket"></i> Logout</button>
    </div>

    <!-- View notice -->
    <div id="viewNotice" class="view-notice">
      <i class="fas fa-eye"></i> View-only mode —
      <span onclick="openLogin()">Admin Login</span> to add entries
    </div>

    <!-- AUTO-SAVE STATUS BAR (always visible) -->
    <div class="backup-bar glass-top glass">
      <div class="backup-left">
        <i class="fas fa-hard-drive"></i>
        <span>Auto-save: <strong id="lastSaveTime">Loading...</strong></span>
        <span style="color:rgba(245,237,216,0.2)">·</span>
        <span id="txCountBadge" style="color:var(--cream2);">0 transactions</span>
      </div>
      <div class="backup-right">
        <button class="btn-backup-action btn-recover" onclick="openBackupModal()"><i class="fas fa-clock-rotate-left"></i> Recover</button>
        <button class="btn-backup-action btn-export" onclick="exportBackup()"><i class="fas fa-file-arrow-down"></i> Export</button>
        <button class="btn-backup-action btn-import" onclick="document.getElementById('importFileInput').click()"><i class="fas fa-file-arrow-up"></i> Import</button>
      </div>
    </div>

    <!-- Stats -->
    <div class="summary-grid">
      <div class="stat-card glass glass-top">
        <div class="stat-icon" style="color:#52d68a;"><i class="fas fa-piggy-bank"></i></div>
        <div class="stat-label">Total Saved</div>
        <div class="stat-value" id="statSaved">₱0</div>
      </div>
      <div class="stat-card glass glass-top">
        <div class="stat-icon" style="color:#ff7b6b;"><i class="fas fa-money-bill-wave"></i></div>
        <div class="stat-label">Total Spent</div>
        <div class="stat-value red" id="statSpent">₱0</div>
      </div>
      <div class="stat-card glass glass-top">
        <div class="stat-icon" style="color:var(--gold2);"><i class="fas fa-scale-balanced"></i></div>
        <div class="stat-label">Balance</div>
        <div class="stat-value green" id="statBalance">₱0</div>
      </div>
      <div class="stat-card glass glass-top">
        <div class="stat-icon" style="color:var(--gold2);"><i class="fas fa-users"></i></div>
        <div class="stat-label">Members</div>
        <div class="stat-value" id="statMembers">0</div>
      </div>
    </div>

    <!-- Progress -->
    <div class="progress-wrap glass glass-top">
      <div class="progress-header">
        <span class="progress-title"><i class="fas fa-bullseye"></i> Year-End Goal</span>
        <span class="progress-pct" id="progressPct">—</span>
      </div>
      <div class="bar-track"><div class="bar-fill" id="barFill" style="width:0%"></div></div>
      <div class="bar-sub" id="barSub">Set a savings goal to track progress</div>
    </div>

    <!-- Tabs -->
    <div class="tabs">
      <button class="tab-btn active" onclick="showTab('overview',this)"><i class="fas fa-chart-pie"></i> Overview</button>
      <button class="tab-btn" onclick="showTab('history',this)"><i class="fas fa-clock-rotate-left"></i> History</button>
      <button class="tab-btn" onclick="showTab('yearend',this)"><i class="fas fa-trophy"></i> Year-End</button>
      <button class="tab-btn" id="adminTabBtn" onclick="showTab('admin',this)" style="display:none;"><i class="fas fa-gear"></i> Admin</button>
    </div>

    <!-- OVERVIEW -->
    <div id="pane-overview" class="tab-pane active">
      <div class="sec-title"><i class="fas fa-users"></i> Member Balances</div>
      <div class="members-grid" id="membersGrid">
        <div class="empty"><i class="fas fa-user-plus"></i>No members yet.</div>
      </div>
    </div>

    <!-- HISTORY -->
    <div id="pane-history" class="tab-pane">
      <div class="sec-title"><i class="fas fa-receipt"></i> All Transactions</div>
      <div class="tx-list" id="txList">
        <div class="empty"><i class="fas fa-file-invoice"></i>No transactions recorded yet</div>
      </div>
    </div>

    <!-- YEAR-END -->
    <div id="pane-yearend" class="tab-pane">
      <div class="vault-hero glass glass-top">
        <div class="vault-big-label"><i class="fas fa-vault"></i> Total Vault Balance</div>
        <div class="vault-big-amount" id="vaultBig">₱0.00</div>
        <div class="vault-sub" id="vaultSub">Add members to see per-person share</div>
        <button class="btn btn-break" id="btnBreak" onclick="openBreakModal()" style="display:none;"><i class="fas fa-champagne-glasses"></i> Break the Vault!</button>
        <div id="noBreakMsg" style="font-size:0.78rem;color:var(--cream2);margin-top:0.8rem;display:none;align-items:center;justify-content:center;gap:0.4rem;"><i class="fas fa-lock" style="font-size:0.7rem;color:var(--gold);"></i> Only admin can break the vault</div>
      </div>
      <div class="sec-title"><i class="fas fa-hand-holding-dollar"></i> Per Member Share</div>
      <div class="tx-list" id="shareList">
        <div class="empty"><i class="fas fa-users"></i>No members yet</div>
      </div>
    </div>

    <!-- ADMIN -->
    <div id="pane-admin" class="tab-pane">
      <div class="sec-title"><i class="fas fa-plus-circle"></i> Record Transaction</div>
      <div class="form-card glass glass-top">
        <div class="form-row">
          <div class="field">
            <label><i class="fas fa-user"></i> Member Name</label>
            <input type="text" id="fName" placeholder="e.g. Maria" />
          </div>
          <div class="field">
            <label><i class="fas fa-peso-sign"></i> Amount (₱)</label>
            <input type="number" id="fAmount" placeholder="0.00" min="0.01" step="0.01"/>
          </div>
          <div class="field">
            <label><i class="fas fa-arrows-up-down"></i> Type</label>
            <select id="fType">
              <option value="deposit">Deposit — Adding Money</option>
              <option value="expense">Expense — Using Money</option>
            </select>
          </div>
          <div class="field">
            <label><i class="fas fa-pen-to-square"></i> Note (optional)</label>
            <input type="text" id="fNote" placeholder="e.g. Monthly contribution" />
          </div>
        </div>
        <button class="btn btn-gold" onclick="addEntry()"><i class="fas fa-floppy-disk"></i> Record Transaction</button>
      </div>

      <div class="sec-title" style="margin-top:1.4rem;"><i class="fas fa-bullseye"></i> Year-End Goal</div>
      <div class="form-card glass glass-top">
        <div class="form-row">
          <div class="field">
            <label><i class="fas fa-peso-sign"></i> Target Savings Goal (₱)</label>
            <input type="number" id="fGoal" placeholder="e.g. 50000" min="1"/>
          </div>
          <div class="field" style="display:flex;align-items:flex-end;">
            <button class="btn btn-gold" onclick="setGoal()" style="margin-bottom:0;"><i class="fas fa-flag-checkered"></i> Set Goal</button>
          </div>
        </div>
      </div>
    </div>
  </main>
</div>

<script>
// ================================================================
// KEYS
// ================================================================
const ADMIN_PASSWORD = 'FrenledDegenion';
const KEY_VAULT      = 'nunez_vault_main';
const KEY_BACKUPS    = 'nunez_vault_backups';
const MAX_BACKUPS    = 10;

// ================================================================
// STATE
// ================================================================
let isAdmin = false;
let vault = {
  transactions: [],
  goal: 0,
  year: new Date().getFullYear(),
  lastUpdated: null
};

// ================================================================
// LOCAL STORAGE — SAVE / LOAD
// ================================================================
function saveVault() {
  vault.lastUpdated = new Date().toISOString();
  try {
    localStorage.setItem(KEY_VAULT, JSON.stringify(vault));
    pushBackup();
    updateSaveStatus();
  } catch(e) {
    showToast('exclamation-triangle','Storage full! Please export a backup.');
  }
}

function loadVault() {
  try {
    const raw = localStorage.getItem(KEY_VAULT);
    if (raw) vault = JSON.parse(raw);
  } catch(e) {
    console.warn('Could not load vault:', e);
  }
}

// ================================================================
// AUTO-BACKUP SYSTEM (up to 10 rolling snapshots)
// ================================================================
function pushBackup() {
  // Only save a backup if there are actual transactions
  if (vault.transactions.length === 0) return;
  try {
    let backups = getBackups();
    const snapshot = {
      timestamp: new Date().toISOString(),
      data: JSON.parse(JSON.stringify(vault))
    };
    // Avoid duplicate consecutive backups with same tx count
    if (backups.length > 0) {
      const last = backups[backups.length - 1];
      if (last.data.transactions.length === vault.transactions.length &&
          last.data.goal === vault.goal) return;
    }
    backups.push(snapshot);
    if (backups.length > MAX_BACKUPS) backups = backups.slice(-MAX_BACKUPS);
    localStorage.setItem(KEY_BACKUPS, JSON.stringify(backups));
  } catch(e) { /* storage might be full */ }
}

function getBackups() {
  try {
    const raw = localStorage.getItem(KEY_BACKUPS);
    return raw ? JSON.parse(raw) : [];
  } catch(e) { return []; }
}

function restoreBackup(idx) {
  const backups = getBackups();
  if (!backups[idx]) return;
  vault = JSON.parse(JSON.stringify(backups[idx].data));
  saveVault();
  render();
  closeBackupModal();
  showToast('rotate-left','Backup restored successfully!');
}

function updateSaveStatus() {
  const el = document.getElementById('lastSaveTime');
  if (!vault.lastUpdated) { el.textContent = 'Never'; return; }
  const d = new Date(vault.lastUpdated);
  el.textContent = d.toLocaleString('en-PH',{month:'short',day:'numeric',hour:'2-digit',minute:'2-digit'});
  document.getElementById('txCountBadge').textContent = vault.transactions.length + ' transaction' + (vault.transactions.length !== 1 ? 's' : '');
}

// ================================================================
// EXPORT BACKUP AS JSON FILE
// ================================================================
function exportBackup() {
  const payload = {
    exportedAt: new Date().toISOString(),
    vault: vault,
    backups: getBackups()
  };
  const blob = new Blob([JSON.stringify(payload, null, 2)], {type:'application/json'});
  const url  = URL.createObjectURL(blob);
  const a    = document.createElement('a');
  a.href     = url;
  a.download = `nunez-vault-backup-${new Date().toISOString().slice(0,10)}.json`;
  a.click();
  URL.revokeObjectURL(url);
  showToast('file-arrow-down','Backup exported! Save that file safely.');
}

// ================================================================
// IMPORT BACKUP FROM JSON FILE
// ================================================================
function importBackup(event) {
  const file = event.target.files[0];
  if (!file) return;
  const reader = new FileReader();
  reader.onload = function(e) {
    try {
      const payload = JSON.parse(e.target.result);
      if (payload.vault && payload.vault.transactions) {
        vault = payload.vault;
        if (payload.backups) localStorage.setItem(KEY_BACKUPS, JSON.stringify(payload.backups));
        saveVault();
        render();
        showToast('file-arrow-up','Backup imported successfully!');
      } else {
        showToast('exclamation-circle','Invalid backup file!');
      }
    } catch(err) {
      showToast('exclamation-circle','Could not read file. Make sure it is a valid backup.');
    }
  };
  reader.readAsText(file);
  event.target.value = '';
}

// ================================================================
// HELPERS
// ================================================================
function fmt(n) {
  return '₱' + Number(n||0).toLocaleString('en-PH',{minimumFractionDigits:2,maximumFractionDigits:2});
}
function initials(name) { return name.trim().split(/\s+/).map(w=>w[0]).join('').toUpperCase().slice(0,2); }
function fmtDate(iso)   { return new Date(iso).toLocaleDateString('en-PH',{year:'numeric',month:'short',day:'numeric',hour:'2-digit',minute:'2-digit'}); }
function fmtShort(iso)  { return new Date(iso).toLocaleString('en-PH',{month:'short',day:'numeric',year:'numeric',hour:'2-digit',minute:'2-digit'}); }

function getMemberBalances() {
  const m={};
  vault.transactions.forEach(tx=>{ if(!m[tx.name])m[tx.name]=0; m[tx.name]+=tx.type==='deposit'?tx.amount:-tx.amount; });
  return m;
}
function getTotals() {
  let s=0,e=0;
  vault.transactions.forEach(tx=>{ if(tx.type==='deposit')s+=tx.amount; else e+=tx.amount; });
  return {saved:s,spent:e,balance:s-e};
}

// ================================================================
// RENDER
// ================================================================
function render() {
  document.getElementById('yearPill').innerHTML = `<i class="fas fa-calendar-days"></i> Year ${vault.year}`;
  const {saved,spent,balance} = getTotals();
  const members = getMemberBalances();
  const names = Object.keys(members);

  document.getElementById('statSaved').textContent   = fmt(saved);
  document.getElementById('statSpent').textContent   = fmt(spent);
  document.getElementById('statBalance').textContent = fmt(balance);
  document.getElementById('statMembers').textContent = names.length;
  updateSaveStatus();

  // Progress
  if (vault.goal > 0) {
    const pct = Math.min(100,Math.round((balance/vault.goal)*100));
    document.getElementById('barFill').style.width = pct+'%';
    document.getElementById('progressPct').textContent = pct+'%';
    document.getElementById('barSub').textContent = `${fmt(balance)} of ${fmt(vault.goal)} · ${fmt(Math.max(0,vault.goal-balance))} to go`;
  } else {
    document.getElementById('barFill').style.width='2px';
    document.getElementById('progressPct').textContent='—';
    document.getElementById('barSub').textContent='Admin can set a savings goal';
  }

  // Members grid
  const mg = document.getElementById('membersGrid');
  mg.innerHTML = names.length === 0
    ? '<div class="empty"><i class="fas fa-user-plus"></i>No members yet. Admin can add entries.</div>'
    : names.map(n=>`
      <div class="member-card glass glass-top">
        <div class="member-avatar">${initials(n)}</div>
        <div class="member-info">
          <div class="member-name">${n}</div>
          <div class="member-bal"><i class="fas fa-peso-sign"></i>${fmt(members[n]).replace('₱','')}</div>
        </div>
      </div>`).join('');

  // Transaction list
  const tl = document.getElementById('txList');
  tl.innerHTML = vault.transactions.length === 0
    ? '<div class="empty"><i class="fas fa-file-invoice"></i>No transactions recorded yet</div>'
    : [...vault.transactions].reverse().map((tx,ri)=>{
        const idx = vault.transactions.length-1-ri;
        const del = isAdmin
          ? `<button class="btn btn-sm btn-danger" onclick="deleteEntry(${idx})"><i class="fas fa-trash-can"></i></button>`
          : '';
        return `<div class="tx-item glass glass-top">
          <div class="tx-icon ${tx.type}"><i class="fas ${tx.type==='deposit'?'fa-arrow-down':'fa-arrow-up'}"></i></div>
          <div class="tx-body">
            <div class="tx-who"><i class="fas fa-user"></i>${tx.name}${tx.note?' · '+tx.note:''}</div>
            <div class="tx-date"><i class="fas fa-clock"></i>${fmtDate(tx.date)}</div>
          </div>
          <div class="tx-right">
            <div class="tx-amt ${tx.type}">${tx.type==='deposit'?'+':'-'}${fmt(tx.amount)}</div>
            ${del}
          </div>
        </div>`;
      }).join('');

  // Year-end
  document.getElementById('vaultBig').textContent = fmt(balance);
  if (names.length > 0) {
    const pp = balance/names.length;
    document.getElementById('vaultSub').innerHTML = `Each of <strong>${names.length}</strong> members receives <strong>${fmt(pp)}</strong>`;
    document.getElementById('shareList').innerHTML = names.map(n=>`
      <div class="tx-item glass glass-top">
        <div class="tx-icon deposit"><i class="fas fa-hand-holding-dollar"></i></div>
        <div class="tx-body">
          <div class="tx-who"><i class="fas fa-user"></i>${n}</div>
          <div class="tx-note">Equal share</div>
        </div>
        <div class="tx-amt deposit">${fmt(pp)}</div>
      </div>`).join('');
  } else {
    document.getElementById('vaultSub').textContent = 'Add members to see per-person share';
    document.getElementById('shareList').innerHTML = '<div class="empty"><i class="fas fa-users"></i>No members yet</div>';
  }

  // Visibility
  document.getElementById('btnBreak').style.display    = isAdmin&&names.length>0&&balance>0?'inline-flex':'none';
  document.getElementById('noBreakMsg').style.display  = !isAdmin&&names.length>0?'flex':'none';
  document.getElementById('adminBar').style.display    = isAdmin?'flex':'none';
  document.getElementById('viewNotice').style.display  = isAdmin?'none':'flex';
  document.getElementById('adminTabBtn').style.display = isAdmin?'flex':'none';
}

// ================================================================
// ACTIONS
// ================================================================
function addEntry() {
  const name   = document.getElementById('fName').value.trim();
  const amount = parseFloat(document.getElementById('fAmount').value);
  const type   = document.getElementById('fType').value;
  const note   = document.getElementById('fNote').value.trim();
  if (!name)            { showToast('exclamation-circle','Enter a member name'); return; }
  if (!amount||amount<=0){ showToast('exclamation-circle','Enter a valid amount'); return; }
  vault.transactions.push({name,amount,type,note,date:new Date().toISOString()});
  saveVault(); render();
  document.getElementById('fName').value='';
  document.getElementById('fAmount').value='';
  document.getElementById('fNote').value='';
  showToast(type==='deposit'?'piggy-bank':'money-bill-wave',
    type==='deposit'?`Deposit of ${fmt(amount)} recorded for ${name}!`:`Expense of ${fmt(amount)} recorded!`);
}

function deleteEntry(idx) {
  // Save a backup before deleting
  pushBackup();
  vault.transactions.splice(idx,1);
  saveVault(); render();
  showToast('trash-can','Entry deleted. Use Recover button to undo if needed.');
}

function setGoal() {
  const g = parseFloat(document.getElementById('fGoal').value);
  if (!g||g<=0){ showToast('exclamation-circle','Enter a valid goal amount'); return; }
  vault.goal=g; document.getElementById('fGoal').value='';
  saveVault(); render();
  showToast('bullseye','Goal set to '+fmt(g));
}

// ================================================================
// BREAK VAULT
// ================================================================
function openBreakModal() {
  const members=getMemberBalances(); const names=Object.keys(members); const {balance}=getTotals();
  if(names.length===0||balance<=0){ showToast('exclamation-circle','Nothing to distribute!'); return; }
  const pp=balance/names.length;
  document.getElementById('modalTable').innerHTML=
    `<tr><td colspan="2" style="color:var(--cream2);font-size:0.72rem;padding-bottom:0.5rem;letter-spacing:0.1em;text-transform:uppercase;"><i class="fas fa-list" style="margin-right:0.4rem;"></i>Distribution</td></tr>`+
    names.map(n=>`<tr><td><div class="td-name"><i class="fas fa-user"></i>${n}</div></td><td>${fmt(pp)}</td></tr>`).join('')+
    `<tr><td style="color:var(--gold2);font-weight:700;padding-top:0.5rem;"><i class="fas fa-calculator" style="margin-right:0.4rem;color:var(--gold);"></i>Total</td><td style="color:var(--gold2);padding-top:0.5rem;">${fmt(balance)}</td></tr>`;
  document.getElementById('breakModal').classList.add('open');
}
function closeBreakModal(){ document.getElementById('breakModal').classList.remove('open'); }

function confirmBreak() {
  // Save a full backup before reset
  pushBackup();
  vault.transactions=[]; vault.goal=0; vault.year=new Date().getFullYear();
  closeBreakModal(); saveVault(); render();
  showToast('champagne-glasses','Vault broken! Happy New Year, Nuñez Family!');
}

// ================================================================
// BACKUP MODAL
// ================================================================
function openBackupModal() {
  const backups = getBackups().reverse(); // newest first
  const list = document.getElementById('backupLogList');
  if (backups.length === 0) {
    list.innerHTML = '<div class="empty"><i class="fas fa-box-open"></i>No backups yet. They appear automatically after adding transactions.</div>';
  } else {
    list.innerHTML = backups.map((b,i)=>{
      const realIdx = backups.length - 1 - i;
      const txCount = b.data.transactions.length;
      const bal = b.data.transactions.reduce((acc,tx)=>acc+(tx.type==='deposit'?tx.amount:-tx.amount),0);
      return `<div class="backup-entry glass glass-top">
        <div class="backup-entry-left">
          <div class="backup-entry-icon"><i class="fas fa-database"></i></div>
          <div class="backup-entry-info">
            <div class="backup-entry-time"><i class="fas fa-clock" style="font-size:0.65rem;color:var(--gold);margin-right:0.3rem;"></i>${fmtShort(b.timestamp)}</div>
            <div class="backup-entry-count">${txCount} transaction${txCount!==1?'s':''} · Balance: ${fmt(bal)}</div>
          </div>
        </div>
        <button class="btn-restore" onclick="restoreBackup(${realIdx})"><i class="fas fa-rotate-left"></i> Restore</button>
      </div>`;
    }).join('');
  }
  document.getElementById('backupModal').classList.add('open');
}
function closeBackupModal(){ document.getElementById('backupModal').classList.remove('open'); }

// ================================================================
// TABS
// ================================================================
function showTab(id,btn){
  document.querySelectorAll('.tab-pane').forEach(p=>p.classList.remove('active'));
  document.querySelectorAll('.tab-btn').forEach(b=>b.classList.remove('active'));
  document.getElementById('pane-'+id).classList.add('active');
  btn.classList.add('active');
}

// ================================================================
// AUTH
// ================================================================
function openLogin(){ document.getElementById('loginOverlay').classList.add('open'); setTimeout(()=>document.getElementById('pwInput').focus(),200); }
function closeLogin(){ document.getElementById('loginOverlay').classList.remove('open'); document.getElementById('pwInput').value=''; document.getElementById('loginError').style.display='none'; }

function doLogin(){
  const pw=document.getElementById('pwInput').value;
  if(pw===ADMIN_PASSWORD){ isAdmin=true; closeLogin(); render(); showToast('unlock','Welcome, Admin!'); }
  else{ document.getElementById('loginError').style.display='flex'; document.getElementById('pwInput').value=''; document.getElementById('pwInput').focus(); }
}

function logout(){
  isAdmin=false;
  document.querySelectorAll('.tab-pane').forEach(p=>p.classList.remove('active'));
  document.querySelectorAll('.tab-btn').forEach(b=>b.classList.remove('active'));
  document.getElementById('pane-overview').classList.add('active');
  document.querySelector('.tab-btn').classList.add('active');
  render(); showToast('lock','Logged out successfully');
}

// ================================================================
// TOAST
// ================================================================
function showToast(icon,msg){
  document.getElementById('toastIcon').className=`fas fa-${icon}`;
  document.getElementById('toastMsg').textContent=' '+msg;
  const el=document.getElementById('toast');
  el.classList.add('show');
  clearTimeout(window._tt);
  window._tt=setTimeout(()=>el.classList.remove('show'),3500);
}

// ================================================================
// INIT
// ================================================================
function init(){
  loadVault();
  render();
  setTimeout(()=>{
    document.getElementById('loadingScreen').classList.add('hidden');
    setTimeout(()=>document.getElementById('loadingScreen').style.display='none',500);
  },1600);
}

init();
</script>
</body>
</html>
