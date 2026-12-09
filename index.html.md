<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />  
  <title>RîDE</title>  
  <script src="https://js.paystack.co/v1/inline.js"></script>  
  <style>  
    :root {  
      --bg: #000000;  
      --surface: #111b21;  
      --surface-2: #1f2c34;  
      --border: #222e35;  
      --text: #e9edef;  
      --muted: #8696a0;  
      --green: #00a884;  
      --green-bright: #25d366;  
      --green-dark: #005c4b;  
      --white-btn: #f0f2f5;  
      --thread-bg: #0b141a;  
      --in-bubble: #1f2c34;  
      --out-bubble: #005c4b;  
      --gold: #f59e0b;  
    }  
  
    body.light-mode {  
      --bg: #f6f8f7;  
      --surface: #ffffff;  
      --surface-2: #eef2f0;  
      --border: #dce3df;  
      --text: #111b21;  
      --muted: #54656f;  
      --green: #008069;  
      --green-bright: #00a884;  
      --green-dark: #d9fdd3;  
      --white-btn: #111b21;  
      --thread-bg: #efeae2;  
      --in-bubble: #ffffff;  
      --out-bubble: #d9fdd3;  
      --gold: #d97706;  
    }  
  
    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }  
    html, body {  
      margin: 0; padding: 0; width: 100%; height: 100%;  
      background: var(--bg); color: var(--text);  
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;  
      overflow: hidden;  
    }  
    .app-shell { position: relative; width: 100%; height: 100dvh; max-width: 480px; margin: 0 auto; background: var(--bg); overflow: hidden; }  
    .screen { position: absolute; inset: 0; display: none; flex-direction: column; background: var(--bg); overflow-y: auto; }  
    .screen.active { display: flex; }  
  
    .ri-emblem {  
      width: 84px; height: 84px; border-radius: 24px;  
      background: radial-gradient(circle at 30% 25%, #25d366 0%, #00a884 58%, #046c56 100%);  
      display: flex; align-items: center; justify-content: center;  
      box-shadow: 0 12px 32px rgba(0, 168, 132, 0.35);  
      border: 1.5px solid rgba(255, 255, 255, 0.22); position: relative;  
    }  
    .ri-mark-text { font-size: 40px; font-weight: 900; letter-spacing: -1.5px; color: #ffffff; line-height: 1; user-select: none; }  
    .ri-mark-small { width: 42px; height: 42px; border-radius: 13px; font-size: 20px; }  
  
    #splash-screen { justify-content: space-between; align-items: center; padding: 64px 24px 36px; background: #000000; color: #ffffff; cursor: pointer; }  
    .splash-center { flex: 1; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 14px; }  
    .splash-name { font-size: 28px; font-weight: 800; letter-spacing: 0.6px; }  
    .splash-footer { text-align: center; color: #8696a0; font-size: 13px; line-height: 1.4; }  
    .splash-footer strong { display: block; color: #d1d7db; font-size: 15px; margin-top: 2px; }  
  
    #welcome-screen { justify-content: space-between; padding: 44px 24px 32px; text-align: center; }  
    .welcome-hero { flex: 1; display: flex; flex-direction: column; align-items: center; justify-content: center; }  
    .welcome-graphic { display: flex; align-items: center; justify-content: center; gap: 12px; margin-bottom: 28px; }  
    .badge-bubble { width: 46px; height: 46px; border-radius: 14px; background: var(--surface-2); border: 1px solid var(--border); color: var(--green-bright); display: flex; align-items: center; justify-content: center; font-size: 20px; font-weight: 800; }  
    .welcome-title { font-size: 26px; font-weight: 700; line-height: 1.25; margin: 0 0 14px; }  
    .welcome-desc { font-size: 15px; line-height: 1.48; color: var(--muted); margin: 0 0 18px; max-width: 340px; }  
    .welcome-note, .welcome-policy { font-size: 13px; line-height: 1.45; color: var(--muted); max-width: 340px; margin: 0; }  
    .welcome-note a, .welcome-policy a { color: #53bdeb; text-decoration: none; }  
    .welcome-bottom { display: flex; flex-direction: column; gap: 18px; align-items: center; }  
    .primary-pill-btn { width: 100%; padding: 14px 20px; border-radius: 999px; border: none; background: var(--white-btn); color: var(--bg); font-size: 15px; font-weight: 700; cursor: pointer; }  
    .primary-pill-btn.muted-btn { background: var(--surface-2); color: var(--muted); }  
    .primary-pill-btn.ready-btn { background: var(--green); color: #ffffff; }  
  
    #username-screen { padding: 16px 20px 28px; justify-content: space-between; }  
    .top-icon-bar { display: flex; justify-content: space-between; align-items: center; margin-bottom: 18px; }  
    .circle-btn { width: 40px; height: 40px; border-radius: 50%; border: 1px solid var(--border); background: var(--surface-2); color: var(--text); font-size: 18px; display: flex; align-items: center; justify-content: center; cursor: pointer; flex-shrink: 0; }  
    .phone-heading { text-align: center; font-size: 22px; font-weight: 700; margin: 0 0 10px; }  
    .phone-sub { text-align: center; font-size: 14px; line-height: 1.45; color: var(--muted); margin: 0 0 24px; }  
    .username-field-wrap { border-bottom: 1.5px solid var(--green); padding: 10px 6px; display: flex; align-items: center; gap: 8px; margin-bottom: 12px; }  
    .at-prefix { font-size: 20px; font-weight: 800; color: var(--green-bright); }  
    .username-field-wrap input { flex: 1; background: transparent; border: none; color: var(--text); font-size: 18px; font-weight: 600; outline: none; }  
    .username-hint { font-size: 12px; color: var(--muted); text-align: center; line-height: 1.45; margin-bottom: 12px; }  
    .username-status { font-size: 13px; text-align: center; min-height: 18px; font-weight: 600; }  
    .username-status.err { color: #f87171; }  
    .username-status.ok { color: var(--green-bright); }  
  
    #chats-screen, .tab-screen { padding-bottom: 84px; }  
    .chats-header { padding: 14px 16px 8px; display: flex; justify-content: space-between; align-items: center; }  
    .header-actions { display: flex; align-items: center; gap: 10px; }  
    .green-plus-btn { width: 38px; height: 38px; border-radius: 50%; border: none; background: var(--green-bright); color: #000000; font-size: 24px; font-weight: 700; line-height: 1; display: flex; align-items: center; justify-content: center; cursor: pointer; }  
    .chats-big-title { font-size: 32px; font-weight: 800; padding: 2px 16px 6px; margin: 0; letter-spacing: -0.4px; }  
    .me-handle-bar { padding: 0 16px 10px; font-size: 13px; color: var(--muted); display: flex; align-items: center; justify-content: space-between; }  
    .me-handle-pill { color: var(--green-bright); font-weight: 700; display: inline-flex; align-items: center; gap: 4px; }  
    .verified-badge { display: inline-flex; align-items: center; justify-content: center; width: 16px; height: 16px; border-radius: 50%; background: var(--green-bright); color: #000000; font-size: 10px; font-weight: 900; flex-shrink: 0; }  
    .pro-pill { font-size: 10px; font-weight: 800; padding: 2px 6px; border-radius: 999px; background: rgba(245, 158, 11, 0.18); color: var(--gold); border: 1px solid rgba(245, 158, 11, 0.4); }  
  
    .promo-banner { margin: 0 16px 10px; padding: 10px 12px; border-radius: 14px; background: linear-gradient(135deg, rgba(0, 168, 132, 0.16), rgba(31, 44, 52, 0.92)); border: 1px solid rgba(0, 168, 132, 0.35); display: flex; align-items: center; justify-content: space-between; gap: 10px; cursor: pointer; }  
    .promo-tag { font-size: 10px; font-weight: 800; text-transform: uppercase; letter-spacing: 0.5px; color: var(--green-bright); display: block; margin-bottom: 2px; }  
    .promo-text { font-size: 12px; color: var(--text); line-height: 1.35; }  
    .promo-cta { font-size: 11px; font-weight: 700; padding: 6px 10px; border-radius: 999px; background: var(--green-bright); color: #000000; white-space: nowrap; flex-shrink: 0; }  
  
    .search-wrap { padding: 0 16px 12px; }  
    .search-box { width: 100%; background: var(--surface-2); border: 1px solid var(--border); border-radius: 999px; padding: 11px 16px; color: var(--text); font-size: 15px; outline: none; }  
    .filter-pills { display: flex; gap: 8px; padding: 0 16px 10px; overflow-x: auto; scrollbar-width: none; }  
    .filter-pills::-webkit-scrollbar { display: none; }  
    .pill-btn { flex: 0 0 auto; background: var(--surface-2); color: var(--muted); border: 1px solid var(--border); border-radius: 999px; padding: 7px 14px; font-size: 13px; font-weight: 600; cursor: pointer; }  
    .pill-btn.active { background: rgba(0, 168, 132, 0.18); color: var(--green-bright); border-color: rgba(0, 168, 132, 0.4); }  
    .archived-row { display: flex; align-items: center; justify-content: space-between; padding: 12px 20px; color: var(--muted); font-size: 15px; font-weight: 600; cursor: pointer; }  
    .archived-left { display: flex; align-items: center; gap: 20px; }  
    .chat-list { display: flex; flex-direction: column; }  
    .chat-item { display: flex; align-items: center; gap: 13px; padding: 11px 16px; cursor: pointer; }  
    .chat-item:active { background: var(--surface); }  
  
    .avatar { width: 52px; height: 52px; border-radius: 50%; background: var(--surface-2); border: 1px solid var(--border); display: flex; align-items: center; justify-content: center; font-size: 20px; font-weight: 700; color: var(--text); flex-shrink: 0; overflow: hidden; }  
    .avatar img { width: 100%; height: 100%; object-fit: cover; display: block; }  
    .avatar.ring { box-shadow: 0 0 0 2.5px var(--green-bright); }  
    .avatar.group-av { border-radius: 16px; }  
  
    .chat-body { flex: 1; min-width: 0; }  
    .chat-top { display: flex; justify-content: space-between; align-items: baseline; gap: 8px; margin-bottom: 3px; }  
    .chat-name { font-size: 16px; font-weight: 600; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; display: inline-flex; align-items: center; gap: 5px; }  
    .chat-time { font-size: 12px; color: var(--muted); flex-shrink: 0; }  
    .chat-time.unread { color: var(--green-bright); font-weight: 700; }  
    .chat-bottom { display: flex; justify-content: space-between; align-items: center; gap: 8px; }  
    .chat-preview { font-size: 14px; color: var(--muted); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }  
    .unread-badge { background: var(--green-bright); color: #000000; font-size: 11px; font-weight: 800; min-width: 20px; height: 20px; border-radius: 999px; display: inline-flex; align-items: center; justify-content: center; padding: 0 6px; flex-shrink: 0; }  
  
    .ai-fab { position: fixed; right: 18px; bottom: 84px; background: var(--surface-2); border: 1px solid var(--border); color: var(--text); border-radius: 16px; padding: 11px 16px; font-size: 14px; font-weight: 700; box-shadow: 0 8px 20px rgba(0, 0, 0, 0.35); cursor: pointer; z-index: 20; }  
  
    .bottom-nav { position: fixed; bottom: 0; left: 50%; transform: translateX(-50%); width: 100%; max-width: 480px; height: 68px; background: var(--surface); border-top: 1px solid var(--border); display: grid; grid-template-columns: repeat(5, 1fr); z-index: 25; }  
    .nav-item { background: transparent; border: none; color: var(--muted); display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 3px; font-size: 11px; font-weight: 600; cursor: pointer; position: relative; }  
    .nav-item.active { color: var(--text); }  
    .nav-icon-wrap { position: relative; font-size: 18px; line-height: 1; }  
    .nav-pill-badge { position: absolute; top: -5px; right: -11px; background: var(--surface-2); color: var(--text); border: 1px solid var(--border); font-size: 10px; font-weight: 700; padding: 1px 5px; border-radius: 999px; }  
    .nav-pill-badge.green { background: var(--green-bright); color: #000000; border: none; }  
  
    /* Thread Screen */  
    #thread-screen { background: var(--thread-bg); }  
    .thread-header { background: var(--surface); padding: 10px 12px; display: flex; align-items: center; gap: 10px; border-bottom: 1px solid var(--border); }  
    .back-link-btn { background: transparent; border: none; color: var(--text); font-size: 20px; padding: 4px 6px; cursor: pointer; }  
    .thread-meta { flex: 1; min-width: 0; }  
    .thread-title { font-size: 16px; font-weight: 700; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; display: flex; align-items: center; gap: 5px; }  
    .thread-sub { font-size: 12px; color: var(--muted); }  
    .call-action-btn { width: 36px; height: 36px; border-radius: 50%; border: 1px solid var(--border); background: var(--surface-2); color: var(--text); font-size: 15px; display: flex; align-items: center; justify-content: center; cursor: pointer; flex-shrink: 0; }  
  
    .messages-box { flex: 1; overflow-y: auto; padding: 14px 12px; display: flex; flex-direction: column; gap: 8px; }  
    .bubble { max-width: 80%; padding: 8px 11px; border-radius: 10px; font-size: 14px; line-height: 1.35; word-break: break-word; }  
    .bubble.in { align-self: flex-start; background: var(--in-bubble); border-top-left-radius: 2px; }  
    .bubble.out { align-self: flex-end; background: var(--out-bubble); border-top-right-radius: 2px; }  
    .bubble img.chat-img { display: block; max-width: 100%; max-height: 240px; border-radius: 8px; margin-bottom: 6px; cursor: pointer; object-fit: cover; }  
    .bubble-time { font-size: 10px; color: var(--muted); text-align: right; margin-top: 3px; display: flex; align-items: center; justify-content: flex-end; gap: 4px; }  
    .tick-seen { color: #38bdf8; font-weight: 700; }  
    .tick-online { color: var(--green-bright); font-weight: 700; }  
    .tick-offline { color: var(--muted); font-weight: 700; }  
  
    .thread-composer { background: var(--surface); padding: 8px 10px; display: flex; gap: 8px; align-items: center; border-top: 1px solid var(--border); }  
    .thread-composer input[type="text"] { flex: 1; background: var(--surface-2); border: none; border-radius: 22px; padding: 11px 14px; color: var(--text); font-size: 14px; outline: none; }  
    .send-circle { width: 42px; height: 42px; border-radius: 50%; border: none; background: var(--green); color: #ffffff; font-size: 16px; font-weight: 800; cursor: pointer; flex-shrink: 0; }  
  
    /* Secondary Tabs & Cards */  
    .tab-section { padding: 12px 16px; display: flex; flex-direction: column; gap: 12px; }  
    .card { background: var(--surface); border: 1px solid var(--border); border-radius: 16px; padding: 14px; }  
    .card.sponsored-card { border-color: rgba(0, 168, 132, 0.45); background: linear-gradient(180deg, rgba(0, 168, 132, 0.08), var(--surface)); }  
    .card-title { margin: 0 0 6px; font-size: 16px; font-weight: 700; display: flex; align-items: center; justify-content: space-between; gap: 8px; }  
    .card-desc { margin: 0; font-size: 13px; color: var(--muted); line-height: 1.45; }  
    .price-tag { font-size: 12px; font-weight: 800; color: var(--green-bright); background: rgba(0, 168, 132, 0.14); padding: 3px 9px; border-radius: 999px; }  
    .btn-sm-green { margin-top: 10px; padding: 10px 14px; border-radius: 12px; border: none; background: var(--green-bright); color: #000000; font-weight: 700; font-size: 13px; cursor: pointer; width: 100%; }  
    .btn-sm-sec { margin-top: 8px; padding: 10px 14px; border-radius: 12px; border: 1px solid var(--border); background: var(--surface-2); color: var(--text); font-weight: 600; font-size: 13px; cursor: pointer; width: 100%; }  
    .status-strip { display: flex; gap: 14px; overflow-x: auto; padding: 4px 2px 8px; }  
    .status-chip-item { display: flex; flex-direction: column; align-items: center; gap: 6px; width: 66px; flex-shrink: 0; cursor: pointer; }  
    .status-chip-item span { font-size: 11px; color: var(--muted); max-width: 66px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }  
    .profile-row { display: flex; align-items: center; gap: 14px; }  
  
    /* Call Overlay */  
    #call-overlay { position: fixed; inset: 0; background: #07100d; color: #ffffff; z-index: 75; display: none; flex-direction: column; justify-content: space-between; padding: 36px 24px 42px; }  
    #call-overlay.open { display: flex; }  
    .call-top-info { text-align: center; margin-top: 24px; }  
    .call-peer-name { font-size: 26px; font-weight: 800; margin: 14px 0 6px; }  
    .call-status-text { font-size: 14px; color: #9ab3a8; }  
    .call-videos { display: grid; grid-template-columns: 1fr; gap: 12px; max-width: 420px; width: 100%; margin: 16px auto; }  
    .call-videos video { width: 100%; max-height: 220px; border-radius: 14px; background: #111b21; object-fit: cover; }  
    .call-controls { display: flex; justify-content: center; gap: 20px; }  
    .call-ctrl-btn { width: 56px; height: 56px; border-radius: 50%; border: none; font-size: 20px; cursor: pointer; color: #ffffff; background: #1e2d28; }  
    .call-ctrl-btn.end { background: #ef4444; }  
  
    /* Modal & Lightbox */  
    .modal-backdrop { position: fixed; inset: 0; background: rgba(0, 0, 0, 0.72); display: none; align-items: center; justify-content: center; padding: 20px; z-index: 60; }  
    .modal-backdrop.open { display: flex; }  
    .modal-card { width: 100%; max-width: 380px; background: var(--surface); border: 1px solid var(--border); border-radius: 18px; padding: 20px; display: flex; flex-direction: column; gap: 14px; }  
    .modal-title { font-size: 18px; font-weight: 700; margin: 0; }  
    .modal-desc { font-size: 13px; color: var(--muted); margin: 0; line-height: 1.4; }  
    .modal-input-wrap { display: flex; align-items: center; gap: 8px; background: var(--surface-2); border: 1px solid var(--border); border-radius: 12px; padding: 10px 12px; }  
    .modal-input-wrap input, .modal-input-wrap textarea { flex: 1; background: transparent; border: none; color: var(--text); font-size: 15px; outline: none; font-family: inherit; }  
    .modal-actions { display: flex; gap: 10px; justify-content: flex-end; }  
    .btn-ghost { background: var(--surface-2); color: var(--text); border: 1px solid var(--border); border-radius: 999px; padding: 10px 16px; font-size: 14px; font-weight: 600; cursor: pointer; }  
    .btn-green { background: var(--green-bright); color: #000000; border: none; border-radius: 999px; padding: 10px 18px; font-size: 14px; font-weight: 700; cursor: pointer; }  
  
    .sync-dot { position: fixed; top: 8px; left: 50%; transform: translateX(-50%); font-size: 11px; padding: 3px 10px; border-radius: 999px; background: var(--surface-2); border: 1px solid var(--border); color: var(--muted); z-index: 50; display: none; }  
    .sync-dot.on { display: block; color: var(--green-bright); }  
    .sync-dot.off { display: block; color: #f59e0b; }  
  </style>  
</head>  
<body>  
  <div id="sync-dot" class="sync-dot"></div>  
  <div class="app-shell">  
  
    <!-- Splash -->  
    <section id="splash-screen" class="screen active" title="Tap to continue">  
      <div class="splash-center">  
        <div class="ri-emblem"><span class="ri-mark-text">Rî</span></div>  
        <div class="splash-name">RîDE</div>  
      </div>  
      <div class="splash-footer"><span>from</span><strong>RîDE</strong></div>  
    </section>  
  
    <!-- Welcome -->  
    <section id="welcome-screen" class="screen">  
      <div class="welcome-hero">  
        <div class="welcome-graphic">  
          <div class="badge-bubble">💬</div>  
          <div class="ri-emblem ri-mark-small"><span class="ri-mark-text">Rî</span></div>  
          <div class="badge-bubble">⚡</div>  
        </div>  
        <h1 class="welcome-title">Welcome to RîDE</h1>  
        <p class="welcome-desc">Pick your @username, send photos, make calls, and read saved messages even when data is off.</p>  
        <p class="welcome-note">Your profile, chats, and messages are cached locally and synced when online. <a href="#learn-more" id="learn-more-link">Learn more</a></p>  
      </div>  
      <div class="welcome-bottom">  
        <p class="welcome-policy">Read our <a href="#privacy" id="privacy-link">Privacy Policy</a> and <a href="#terms" id="terms-link">Terms of Service</a>.</p>  
        <button type="button" id="agree-btn" class="primary-pill-btn">Agree and continue</button>  
      </div>  
    </section>  
  
    <!-- Username Setup -->  
    <section id="username-screen" class="screen">  
      <div>  
        <div class="top-icon-bar">  
          <button type="button" id="back-to-welcome" class="circle-btn" aria-label="Back">‹</button>  
          <div style="width:40px;"></div>  
        </div>  
        <h2 class="phone-heading">Choose your username</h2>  
        <p class="phone-sub">RîDE uses @username only — no phone number needed.</p>  
        <div class="username-field-wrap">  
          <span class="at-prefix">@</span>  
          <input type="text" id="username-input" placeholder="your_username" maxlength="24" autocapitalize="none" autocorrect="off" spellcheck="false" />  
        </div>  
        <p class="username-hint">3–24 characters using letters, numbers, or underscores (e.g., <strong>lamba</strong>).</p>  
        <div id="username-status" class="username-status"></div>  
      </div>  
      <button type="button" id="save-username-btn" class="primary-pill-btn muted-btn">Continue to RîDE</button>  
    </section>  
  
    <!-- Chats Screen -->  
    <section id="chats-screen" class="screen">  
      <div class="chats-header">  
        <button type="button" id="chats-more-btn" class="circle-btn" aria-label="Theme">🌓</button>  
        <div class="header-actions">  
          <button type="button" id="chats-profile-btn" class="circle-btn" aria-label="Profile">👤</button>  
          <button type="button" id="new-chat-btn" class="green-plus-btn" aria-label="Add by Username">+</button>  
        </div>  
      </div>  
      <h1 class="chats-big-title">Chats</h1>  
      <div class="me-handle-bar">  
        <span>Signed in as <strong id="my-username-display" class="me-handle-pill">@user</strong></span>  
        <span id="my-online-label">Online</span>  
      </div>  
  
      <!-- Sponsored Banner Slot -->  
      <div id="chats-promo-banner" class="promo-banner" role="button" tabindex="0">  
        <div>  
          <span class="promo-tag">Sponsored Spotlight</span>  
          <div id="chats-promo-text" class="promo-text">Host paid VIP communities or upgrade to RîDE Pro.</div>  
        </div>  
        <span id="chats-promo-cta" class="promo-cta">Explore</span>  
      </div>  
  
      <div class="search-wrap">  
        <input type="search" id="chat-search" class="search-box" placeholder="Search name or @username..." />  
      </div>  
      <div class="filter-pills" id="filter-pills">  
        <button type="button" class="pill-btn active" data-filter="all">All</button>  
        <button type="button" class="pill-btn" data-filter="unread">Unread</button>  
        <button type="button" class="pill-btn" data-filter="favorites">Favorites</button>  
        <button type="button" class="pill-btn" data-filter="groups">Groups</button>  
      </div>  
      <div class="archived-row" id="archived-toggle">  
        <div class="archived-left"><span>📥</span><span>Archived</span></div>  
        <span id="archived-count">0</span>  
      </div>  
      <div id="chat-list" class="chat-list"></div>  
      <button type="button" id="ai-assistant-btn" class="ai-fab">✦ Add @Username</button>  
    </section>  
  
    <!-- Updates Screen -->  
    <section id="updates-screen" class="screen tab-screen">  
      <h1 class="chats-big-title" style="padding-top:16px;">Updates</h1>  
      <div class="tab-section">  
        <div class="status-strip" id="status-strip"></div>  
        <div id="updates-promo-card" class="card sponsored-card"></div>  
        <div class="card">  
          <p class="card-title">Post a Status Update</p>  
          <p class="card-desc">Share a quick note with people on RîDE.</p>  
          <button type="button" id="post-status-btn" class="btn-sm-green">+ New Status</button>  
        </div>  
        <div id="status-feed"></div>  
      </div>  
    </section>  
  
    <!-- Calls Screen -->  
    <section id="calls-screen" class="screen tab-screen">  
      <h1 class="chats-big-title" style="padding-top:16px;">Calls</h1>  
      <div class="tab-section">  
        <div class="card">  
          <p class="card-title">Start a @username Call</p>  
          <p class="card-desc">Call someone in your chats by voice or video.</p>  
          <button type="button" id="quick-voice-call-btn" class="btn-sm-green">📞 Voice Call</button>  
          <button type="button" id="quick-video-call-btn" class="btn-sm-sec">🎥 Video Call</button>  
        </div>  
        <div id="call-logs-list"></div>  
      </div>  
    </section>  
  
    <!-- Communities Screen -->  
    <section id="communities-screen" class="screen tab-screen">  
      <h1 class="chats-big-title" style="padding-top:16px;">Communities</h1>  
      <div class="tab-section">  
        <div id="vip-communities-list"></div>  
        <div class="card">  
          <p class="card-title">Create a Group</p>  
          <p class="card-desc">Add a free group chat to your Chats list.</p>  
          <button type="button" id="create-group-btn" class="btn-sm-green">+ New Group</button>  
        </div>  
        <div id="groups-list"></div>  
      </div>  
    </section>  
  
    <!-- You / Settings Screen -->  
    <section id="you-screen" class="screen tab-screen">  
      <h1 class="chats-big-title" style="padding-top:16px;">You</h1>  
      <div class="tab-section">  
        <div class="card">  
          <div class="profile-row">  
            <div class="avatar" id="you-avatar">R</div>  
            <div>  
              <p class="card-title" id="you-username-title">@user</p>  
              <p class="card-desc" id="you-membership-label">RîDE Standard Account</p>  
            </div>  
          </div>  
          <input type="file" id="profile-photo-input" accept="image/*" style="display:none;" />  
          <button type="button" id="change-photo-btn" class="btn-sm-green">Add / Change Picture</button>  
          <button type="button" id="change-username-btn" class="btn-sm-sec">Change @Username</button>  
        </div>  
  
        <!-- Verified Badge & Pro Perks Card -->  
        <div class="card sponsored-card">  
          <p class="card-title">  
            <span>RîDE Pro & Verified ✓</span>  
            <span class="price-tag" id="pro-price-label">₦1,500 / mo</span>  
          </p>  
          <p class="card-desc" id="pro-status-desc">Get a green ✓ badge next to your @username, priority community access, and custom profile perks.</p>  
          <button type="button" id="upgrade-pro-btn" class="btn-sm-green">Upgrade to RîDE Pro</button>  
        </div>  
  
        <div class="card">  
          <p class="card-title">Appearance & Storage</p>  
          <p class="card-desc" id="theme-status-desc">Current theme: Dark Mode</p>  
          <button type="button" id="toggle-theme-btn" class="btn-sm-sec">Switch to Light Mode</button>  
          <button type="button" id="flush-queue-btn" class="btn-sm-sec">Sync Pending Offline Messages</button>  
        </div>  
  
        <!-- Creator / Admin Monetization Controls -->  
        <div class="card">  
          <p class="card-title">Creator & Sponsor Controls</p>  
          <p class="card-desc">Update the live sponsored banner in Firebase or manually unlock VIP/Verified for a user.</p>  
          <button type="button" id="edit-sponsor-btn" class="btn-sm-sec">Set Sponsored Update</button>  
          <button type="button" id="grant-vip-btn" class="btn-sm-sec">Grant VIP / Verified (@username)</button>  
        </div>  
      </div>  
    </section>  
  
    <!-- Shared Bottom Navigation -->  
    <nav id="main-bottom-nav" class="bottom-nav" aria-label="Primary Navigation" style="display:none;">  
      <button type="button" class="nav-item" data-tab="updates"><div class="nav-icon-wrap">**◎**</div><span>Updates</span></button>  
      <button type="button" class="nav-item" data-tab="calls"><div class="nav-icon-wrap">📞<span class="nav-pill-badge" id="nav-calls-badge">0</span></div><span>Calls</span></button>  
      <button type="button" class="nav-item" data-tab="communities"><div class="nav-icon-wrap">👥</div><span>Communities</span></button>  
      <button type="button" class="nav-item active" data-tab="chats"><div class="nav-icon-wrap">💬<span class="nav-pill-badge green" id="nav-unread-badge">0</span></div><span>Chats</span></button>  
      <button type="button" class="nav-item" data-tab="you"><div class="nav-icon-wrap">👤</div><span>You</span></button>  
    </nav>  
  
    <!-- Chat Thread Screen -->  
    <section id="thread-screen" class="screen">  
      <div class="thread-header">  
        <button type="button" id="back-to-chats" class="back-link-btn" aria-label="Back to chats">←</button>  
        <div id="thread-avatar" class="avatar" style="width:38px;height:38px;font-size:16px;">R</div>  
        <div class="thread-meta">  
          <div id="thread-name" class="thread-title">Chat</div>  
          <div id="thread-sub" class="thread-sub">@username</div>  
        </div>  
        <button type="button" id="thread-video-btn" class="call-action-btn" aria-label="Video Call">🎥</button>  
        <button type="button" id="thread-voice-btn" class="call-action-btn" aria-label="Voice Call">📞</button>  
      </div>  
      <div id="messages-box" class="messages-box"></div>  
      <form id="thread-form" class="thread-composer">  
        <input type="file" id="chat-photo-input" accept="image/*" style="display:none;" />  
        <button type="button" id="attach-photo-btn" class="circle-btn" style="width:36px;height:36px;font-size:16px;" aria-label="Send Picture">📷</button>  
        <input type="text" id="thread-input" placeholder="Message" autocomplete="off" />  
        <button type="submit" class="send-circle" aria-label="Send">➤</button>  
      </form>  
    </section>  
  
  </div>  
  
  <!-- Call Screen Overlay -->  
  <div id="call-overlay">  
    <div class="call-top-info">  
      <div class="avatar" id="call-avatar" style="width:76px;height:76px;margin:0 auto;font-size:28px;">U</div>  
      <div class="call-peer-name" id="call-peer-title">@user</div>  
      <div class="call-status-text" id="call-status-label">Calling...</div>  
      <div class="call-videos">  
        <video id="remote-video" autoplay playsinline></video>  
        <video id="local-video" autoplay playsinline muted></video>  
      </div>  
    </div>  
    <div class="call-controls">  
      <button type="button" id="mute-call-btn" class="call-ctrl-btn" aria-label="Mute">🎙️</button>  
      <button type="button" id="hangup-call-btn" class="call-ctrl-btn end" aria-label="End Call">✕</button>  
    </div>  
  </div>  
  
  <!-- Generic Modal -->  
  <div id="add-user-modal" class="modal-backdrop" role="dialog" aria-modal="true">  
    <div class="modal-card">  
      <h3 id="modal-title" class="modal-title">Add by @username</h3>  
      <p id="modal-desc" class="modal-desc">Enter the person's RîDE username to start chatting.</p>  
      <div class="modal-input-wrap" id="modal-input-box">  
        <span class="at-prefix" id="modal-prefix" style="font-size:16px;">@</span>  
        <input type="text" id="target-username-input" placeholder="enter_username" autocapitalize="none" autocorrect="off" spellcheck="false" />  
      </div>  
      <div id="add-user-feedback" class="username-status"></div>  
      <div class="modal-actions">  
        <button type="button" id="cancel-add-user" class="btn-ghost">Cancel</button>  
        <button type="button" id="confirm-add-user" class="btn-green">Continue</button>  
      </div>  
    </div>  
  </div>  
  
  <script>  
    const firebaseConfig = {  
      apiKey: "AIzaSyDLd12CHVCaoOWb3EdRT1bJotXb6Y7-37Q",  
      authDomain: "efootball-world-cup.firebaseapp.com",  
      databaseURL: "https://efootball-world-cup-default-rtdb.firebaseio.com",  
      projectId: "efootball-world-cup",  
      storageBucket: "efootball-world-cup.firebasestorage.app",  
      messagingSenderId: "860479811036",  
      appId: "1:860479811036:web:a9b9d4ae9a0720bc63f319",  
      measurementId: "G-PMGKCLW2CY"  
    };  
  
    // Replace paystackPublicKey with your real Paystack live key (pk_live_...) when ready to charge real users.  
    const MONETIZATION_CONFIG = {  
      paystackPublicKey: "pk_test_replace_with_your_paystack_key",  
      adminPin: "2026",  
      proPriceNgn: 1500,  
      vipCommunities: [  
        {  
          id: "vip_efootball_league",  
          name: "RîDE eFootball Champions VIP",  
          priceNgn: 1000,  
          description: "Fixtures, matchday rooms, and tournament bracket chat.",  
          paymentLink: "" // Optional fallback Paystack payment page URL  
        },  
        {  
          id: "vip_creators_hub",  
          name: "Creators & Builders Inner Circle",  
          priceNgn: 2500,  
          description: "Weekly growth notes, clip critiques, and collabs.",  
          paymentLink: ""  
        }  
      ]  
    };  
  
    let db = null, ref = null, set = null, get = null, update = null, push = null, onValue = null, onDisconnect = null;  
  
    const SESSION_KEY = "ride_session_v3";  
    const CACHE_KEY = "ride_chats_cache_v3";  
    const MSGS_CACHE_KEY = "ride_msgs_cache_v3";  
    const PENDING_QUEUE_KEY = "ride_pending_queue_v3";  
    const EXTRA_KEY = "ride_extra_v3";  
  
    let session = JSON.parse(localStorage.getItem(SESSION_KEY) || "null") || {  
      userId: null,  
      username: null,  
      photoData: null,  
      theme: "dark",  
      isPro: false,  
      verified: false,  
      unlockedVips: []  
    };  
    session.unlockedVips = Array.isArray(session.unlockedVips) ? session.unlockedVips : [];  
  
    let chats = JSON.parse(localStorage.getItem(CACHE_KEY) || "[]");  
    let msgsCache = JSON.parse(localStorage.getItem(MSGS_CACHE_KEY) || "{}");  
    let pendingQueue = JSON.parse(localStorage.getItem(PENDING_QUEUE_KEY) || "[]");  
    let extraState = JSON.parse(localStorage.getItem(EXTRA_KEY) || "null") || {  
      statuses: [{ id: "st_1", author: "@rîde", text: "Welcome to RîDE ✨", time: "Now" }],  
      calls: [],  
      promo: {  
        title: "Sponsored Spotlight",  
        text: "Host paid VIP communities or upgrade to RîDE Pro.",  
        cta: "Explore",  
        targetTab: "communities",  
        url: ""  
      },  
      verifiedHandles: {}  
    };  
    extraState.verifiedHandles = extraState.verifiedHandles || {};  
    extraState.promo = extraState.promo || {  
      title: "Sponsored Spotlight",  
      text: "Host paid VIP communities or upgrade to RîDE Pro.",  
      cta: "Explore",  
      targetTab: "communities",  
      url: ""  
    };  
  
    let activeFilter = "all";  
    let activeTab = "chats";  
    let activeChatId = null;  
    let unsubUserChats = null;  
    let unsubActiveMessages = null;  
    let unsubPeerPresence = null;  
    let unsubCallSignal = null;  
    let unsubPromo = null;  
    let unsubEntitlements = null;  
    let peerOnline = false;  
    let modalMode = "add_user";  
    let pendingVipItem = null;  
    let pc = null;  
    let localStream = null;  
    let isMuted = false;  
  
    function persistAll() {  
      localStorage.setItem(SESSION_KEY, JSON.stringify(session));  
      localStorage.setItem(CACHE_KEY, JSON.stringify(chats));  
      localStorage.setItem(MSGS_CACHE_KEY, JSON.stringify(msgsCache));  
      localStorage.setItem(PENDING_QUEUE_KEY, JSON.stringify(pendingQueue));  
      localStorage.setItem(EXTRA_KEY, JSON.stringify(extraState));  
    }  
  
    function applyTheme() {  
      const isLight = session.theme === "light";  
      document.body.classList.toggle("light-mode", isLight);  
      const desc = document.getElementById("theme-status-desc");  
      const btn = document.getElementById("toggle-theme-btn");  
      if (desc) desc.textContent = "Current theme: " + (isLight ? "Light Mode" : "Dark Mode");  
      if (btn) btn.textContent = isLight ? "Switch to Dark Mode" : "Switch to Light Mode";  
    }  
  
    function cleanUsername(raw) {  
      return String(raw || "").trim().toLowerCase().replace(/^@+/, "").replace(/[^a-z0-9_]/g, "");  
    }  
  
    function isValidUsername(u) {  
      return /^[a-z0-9_]{3,24}$/.test(u);  
    }  
  
    function usernameToId(u) {  
      return "u_handle_" + cleanUsername(u);  
    }  
  
    function buildThreadId(idA, idB) {  
      return [idA, idB].sort().join("__");  
    }  
  
    function isUserVerified(handle) {  
      const clean = cleanUsername(handle);  
      if (!clean) return false;  
      if (clean === session.username && (session.verified || session.isPro)) return true;  
      return Boolean(extraState.verifiedHandles[clean]);  
    }  
  
    function badgeHtml(handle) {  
      return isUserVerified(handle)  
        ? `<span class="verified-badge" title="Verified">✓</span>`  
        : "";  
    }  
  
    function setSyncStatus(state) {  
      const dot = document.getElementById("sync-dot");  
      dot.className = "sync-dot " + state;  
      dot.textContent = state === "on" ? "● live sync" : "● offline (cached messages ready)";  
      const lbl = document.getElementById("my-online-label");  
      if (lbl) lbl.textContent = state === "on" ? "Online" : "Offline";  
    }  
  
    function compressImageFile(file, maxSize = 640, quality = 0.72) {  
      return new Promise((resolve, reject) => {  
        const reader = new FileReader();  
        reader.onload = () => {  
          const img = new Image();  
          img.onload = () => {  
            const canvas = document.createElement("canvas");  
            let w = img.width, h = img.height;  
            if (w > h && w > maxSize) {  
              h = Math.round((h * maxSize) / w);  
              w = maxSize;  
            } else if (h >= w && h > maxSize) {  
              w = Math.round((w * maxSize) / h);  
              h = maxSize;  
            }  
            canvas.width = w;  
            canvas.height = h;  
            const ctx = canvas.getContext("2d");  
            ctx.drawImage(img, 0, 0, w, h);  
            resolve(canvas.toDataURL("image/jpeg", quality));  
          };  
          img.onerror = reject;  
          img.src = reader.result;  
        };  
        reader.onerror = reject;  
        reader.readAsDataURL(file);  
      });  
    }  
  
    async function initFirebase() {  
      try {  
        const base = "https://www.gstatic.com/firebasejs/10.14.1/";  
        const appMod = await import(base + "firebase-app.js");  
        const dbMod = await import(base + "firebase-database.js");  
        const app = appMod.initializeApp(firebaseConfig);  
        db = dbMod.getDatabase(app);  
        ref = dbMod.ref;  
        set = dbMod.set;  
        get = dbMod.get;  
        update = dbMod.update;  
        push = dbMod.push;  
        onValue = dbMod.onValue;  
        onDisconnect = dbMod.onDisconnect;  
  
        setSyncStatus("on");  
        startMonetizationListeners();  
        if (session.userId && session.username) {  
          await registerPresenceAndProfile();  
          await flushPendingQueue();  
          startUserChatsListener();  
        }  
      } catch (err) {  
        setSyncStatus("off");  
      }  
    }  
  
    function startMonetizationListeners() {  
      if (!db) return;  
      if (unsubPromo) unsubPromo();  
      unsubPromo = onValue(ref(db, "promotions/active"), (snap) => {  
        if (snap.exists() && snap.val()) {  
          extraState.promo = { ...extraState.promo, ...snap.val() };  
          persistAll();  
          renderPromoUI();  
        }  
      });  
  
      if (session.userId) {  
        if (unsubEntitlements) unsubEntitlements();  
        unsubEntitlements = onValue(ref(db, `entitlements/${session.userId}`), (snap) => {  
          if (!snap.exists()) return;  
          const val = snap.val() || {};  
          if (val.isPro) session.isPro = true;  
          if (val.verified) session.verified = true;  
          if (val.vips && typeof val.vips === "object") {  
            const unlockedIds = Object.keys(val.vips).filter((k) => Boolean(val.vips[k]));  
            session.unlockedVips = Array.from(new Set([...session.unlockedVips, ...unlockedIds]));  
          }  
          persistAll();  
          updateProfileUI();  
          renderVipCommunities();  
          renderChats();  
        });  
      }  
    }  
  
    window.addEventListener("online", async () => {  
      if (db) {  
        setSyncStatus("on");  
        await registerPresenceAndProfile();  
        await flushPendingQueue();  
      }  
    });  
  
    window.addEventListener("offline", () => {  
      setSyncStatus("off");  
    });  
  
    async function registerPresenceAndProfile() {  
      if (!db || !session.userId || !session.username) return;  
      const presRef = ref(db, `presence/${session.userId}`);  
      await set(presRef, { online: true, lastSeen: Date.now() });  
      if (onDisconnect) {  
        onDisconnect(presRef).set({ online: false, lastSeen: Date.now() }).catch(() => {});  
      }  
      await set(ref(db, `users/${session.userId}/profile`), {  
        userId: session.userId,  
        username: session.username,  
        photoData: session.photoData || null,  
        isPro: Boolean(session.isPro),  
        verified: Boolean(session.verified || session.isPro),  
        updatedAt: Date.now()  
      });  
      await set(ref(db, `usernames/${session.username}`), {  
        userId: session.userId,  
        username: session.username,  
        photoData: session.photoData || null,  
        isPro: Boolean(session.isPro),  
        verified: Boolean(session.verified || session.isPro)  
      });  
    }  
  
    // ---------- Screens & Navigation ----------  
    const screens = {  
      splash: document.getElementById("splash-screen"),  
      welcome: document.getElementById("welcome-screen"),  
      username: document.getElementById("username-screen"),  
      chats: document.getElementById("chats-screen"),  
      updates: document.getElementById("updates-screen"),  
      calls: document.getElementById("calls-screen"),  
      communities: document.getElementById("communities-screen"),  
      you: document.getElementById("you-screen"),  
      thread: document.getElementById("thread-screen")  
    };  
  
    const tabScreens = ["chats", "updates", "calls", "communities", "you"];  
  
    function showScreen(name) {  
      Object.values(screens).forEach((el) => el.classList.remove("active"));  
      if (screens[name]) screens[name].classList.add("active");  
      const nav = document.getElementById("main-bottom-nav");  
      nav.style.display = tabScreens.includes(name) ? "grid" : "none";  
      if (tabScreens.includes(name)) {  
        activeTab = name;  
        document.querySelectorAll(".nav-item").forEach((n) => n.classList.toggle("active", n.dataset.tab === name));  
      }  
    }  
  
    function finishSplash() {  
      if (session.userId && session.username) {  
        updateProfileUI();  
        renderChats();  
        renderPromoUI();  
        showScreen("chats");  
        if (db) {  
          registerPresenceAndProfile();  
          startUserChatsListener();  
          startMonetizationListeners();  
        }  
      } else {  
        showScreen("welcome");  
      }  
    }  
  
    setTimeout(() => {  
      if (screens.splash.classList.contains("active")) finishSplash();  
    }, 1200);  
  
    screens.splash.addEventListener("click", finishSplash);  
    document.getElementById("agree-btn").addEventListener("click", () => {  
      document.getElementById("username-input").value = session.username || "";  
      validateUsernameInput();  
      showScreen("username");  
    });  
    document.getElementById("back-to-welcome").addEventListener("click", () => showScreen("welcome"));  
  
    document.getElementById("learn-more-link").addEventListener("click", (e) => {  
      e.preventDefault();  
      alert("RîDE saves chats and messages locally on your device so you can read them even when mobile data is off.");  
    });  
    document.getElementById("privacy-link").addEventListener("click", (e) => {  
      e.preventDefault();  
      alert("RîDE uses your @username so friends can find and message you.");  
    });  
    document.getElementById("terms-link").addEventListener("click", (e) => {  
      e.preventDefault();  
      alert("Use RîDE respectfully.");  
    });  
  
    // ---------- Username Setup ----------  
    const usernameInput = document.getElementById("username-input");  
    const usernameStatus = document.getElementById("username-status");  
    const saveUsernameBtn = document.getElementById("save-username-btn");  
  
    function validateUsernameInput() {  
      const u = cleanUsername(usernameInput.value);  
      if (usernameInput.value !== u) usernameInput.value = u;  
      const valid = isValidUsername(u);  
      saveUsernameBtn.classList.toggle("muted-btn", !valid);  
      saveUsernameBtn.classList.toggle("ready-btn", valid);  
      if (!u) {  
        usernameStatus.textContent = "";  
        usernameStatus.className = "username-status";  
      } else if (!valid) {  
        usernameStatus.textContent = "Use 3–24 letters, numbers, or underscores.";  
        usernameStatus.className = "username-status err";  
      } else {  
        usernameStatus.textContent = `@${u} is available`;  
        usernameStatus.className = "username-status ok";  
      }  
      return u;  
    }  
  
    usernameInput.addEventListener("input", validateUsernameInput);  
  
    saveUsernameBtn.addEventListener("click", async () => {  
      const u = validateUsernameInput();  
      if (!isValidUsername(u)) return;  
      const uid = usernameToId(u);  
  
      if (db) {  
        try {  
          const snap = await get(ref(db, `usernames/${u}`));  
          if (snap.exists() && snap.val().userId && snap.val().userId !== uid) {  
            usernameStatus.textContent = `@${u} is already taken.`;  
            usernameStatus.className = "username-status err";  
            return;  
          }  
        } catch (e) {}  
      }  
  
      session.userId = uid;  
      session.username = u;  
      persistAll();  
      updateProfileUI();  
      renderChats();  
      showScreen("chats");  
  
      if (db) {  
        await registerPresenceAndProfile();  
        await flushPendingQueue();  
        startUserChatsListener();  
        startMonetizationListeners();  
      }  
    });  
  
    function renderAvatarContent(el, label, photoData) {  
      if (photoData) {  
        el.innerHTML = `<img src="${photoData}" alt="${escapeHtml(label)}" />`;  
      } else {  
        const ch = (String(label || "R").replace(/^@/, "")[0] || "R").toUpperCase();  
        el.textContent = ch;  
      }  
    }  
  
    function updateProfileUI() {  
      const handle = session.username ? `@${session.username}` : "@user";  
      const isVer = Boolean(session.verified || session.isPro);  
      const pill = document.getElementById("my-username-display");  
      if (pill) {  
        pill.innerHTML = `${escapeHtml(handle)}${isVer ? `<span class="verified-badge" title="Verified">✓</span>` : ""}`;  
      }  
      const titleEl = document.getElementById("you-username-title");  
      if (titleEl) {  
        titleEl.innerHTML = `<span>${escapeHtml(handle)}${isVer ? `<span class="verified-badge" title="Verified">✓</span>` : ""}</span>${session.isPro ? `<span class="pro-pill">PRO</span>` : ""}`;  
      }  
      const memLabel = document.getElementById("you-membership-label");  
      if (memLabel) {  
        memLabel.textContent = session.isPro  
          ? "RîDE Pro · Verified ✓ Active"  
          : isVer  
            ? "RîDE Verified ✓ Account"  
            : "RîDE Username Account";  
      }  
      const proPrice = document.getElementById("pro-price-label");  
      if (proPrice) proPrice.textContent = `₦${MONETIZATION_CONFIG.proPriceNgn.toLocaleString()} / mo`;  
  
      const proDesc = document.getElementById("pro-status-desc");  
      const proBtn = document.getElementById("upgrade-pro-btn");  
      if (proDesc && proBtn) {  
        if (session.isPro) {  
          proDesc.textContent = "You have RîDE Pro active with your green ✓ verified badge.";  
          proBtn.textContent = "RîDE Pro Active ✓";  
        } else {  
          proDesc.textContent = "Get a green ✓ badge next to your @username, priority community access, and custom profile perks.";  
          proBtn.textContent = `Upgrade to RîDE Pro (₦${MONETIZATION_CONFIG.proPriceNgn.toLocaleString()})`;  
        }  
      }  
      renderAvatarContent(document.getElementById("you-avatar"), handle, session.photoData);  
    }  
  
    // ---------- Paystack Checkout & Monetization ----------  
    function triggerPaystackPayment({ amountNgn, metadata, fallbackUrl, onSuccess }) {  
      const email = `${session.username || "user"}@ride.app`;  
      const hasRealKey =  
        typeof window.PaystackPop !== "undefined" &&  
        MONETIZATION_CONFIG.paystackPublicKey &&  
        !MONETIZATION_CONFIG.paystackPublicKey.startsWith("pk_test_replace");  
  
      if (!hasRealKey) {  
        if (fallbackUrl) {  
          window.open(fallbackUrl, "_blank", "noopener");  
          return;  
        }  
        // Sandbox/demo unlock so you can test the full flow before adding your live Paystack key  
        const demoRef = "RIDE_TEST_" + Date.now();  
        alert(`Paystack key not yet configured. Unlocking in test mode (Ref: ${demoRef}). Set MONETIZATION_CONFIG.paystackPublicKey to your live pk_live_ key to charge real money.`);  
        onSuccess(demoRef);  
        return;  
      }  
  
      const handler = window.PaystackPop.setup({  
        key: MONETIZATION_CONFIG.paystackPublicKey,  
        email,  
        amount: Math.round(amountNgn * 100),  
        currency: "NGN",  
        ref: "RIDE_" + Date.now() + "_" + Math.floor(Math.random() * 10000),  
        metadata,  
        callback: (response) => {  
          onSuccess(response.reference);  
        },  
        onClose: () => {  
          alert("Payment window closed.");  
        }  
      });  
      handler.openIframe();  
    }  
  
    async function recordPaymentAndUnlock({ kind, itemId, amountNgn, reference }) {  
      const now = Date.now();  
      const payRecord = {  
        userId: session.userId || "guest",  
        username: session.username || "user",  
        kind,  
        itemId,  
        amountNgn,  
        reference,  
        createdAt: now  
      };  
  
      if (kind === "pro") {  
        session.isPro = true;  
        session.verified = true;  
        if (session.username) extraState.verifiedHandles[session.username] = true;  
      } else if (kind === "vip" && itemId) {  
        if (!session.unlockedVips.includes(itemId)) session.unlockedVips.push(itemId);  
        const vip = MONETIZATION_CONFIG.vipCommunities.find((v) => v.id === itemId);  
        if (vip && !chats.some((c) => c.id === vip.id)) {  
          chats.unshift({  
            id: vip.id,  
            threadId: vip.id,  
            peerUserId: "",  
            peerUsername: "",  
            name: `👑 ${vip.name}`,  
            emoji: "👑",  
            isGroup: true,  
            favorite: true,  
            unread: 0,  
            lastMessage: "VIP unlocked! Tap to chat.",  
            lastSenderId: "",  
            time: new Date(now).toLocaleTimeString([], { hour: "2-digit", minute: "2-digit" }),  
            updatedAt: now  
          });  
        }  
      }  
  
      persistAll();  
      updateProfileUI();  
      renderVipCommunities();  
      renderChats();  
  
      if (db && session.userId) {  
        try {  
          await push(ref(db, "payments"), payRecord);  
          if (kind === "pro") {  
            await update(ref(db, `entitlements/${session.userId}`), { isPro: true, verified: true, updatedAt: now });  
            await registerPresenceAndProfile();  
          } else if (kind === "vip" && itemId) {  
            await update(ref(db, `entitlements/${session.userId}/vips`), { [itemId]: true });  
          }  
        } catch (e) {}  
      }  
    }  
  
    document.getElementById("upgrade-pro-btn").addEventListener("click", () => {  
      if (!session.userId) {  
        alert("Please set your @username first.");  
        return;  
      }  
      if (session.isPro) {  
        alert("Your RîDE Pro & Verified ✓ badge is already active.");  
        return;  
      }  
      triggerPaystackPayment({  
        amountNgn: MONETIZATION_CONFIG.proPriceNgn,  
        metadata: { custom_fields: [{ display_name: "Plan", variable_name: "plan", value: "ride_pro_verified" }] },  
        onSuccess: (reference) => {  
          recordPaymentAndUnlock({  
            kind: "pro",  
            itemId: "ride_pro",  
            amountNgn: MONETIZATION_CONFIG.proPriceNgn,  
            reference  
          });  
        }  
      });  
    });  
  
    function renderVipCommunities() {  
      const container = document.getElementById("vip-communities-list");  
      if (!container) return;  
      container.innerHTML = MONETIZATION_CONFIG.vipCommunities.map((vip) => {  
        const unlocked = session.unlockedVips.includes(vip.id);  
        return `  
          <div class="card sponsored-card">  
            <p class="card-title">  
              <span>👑 ${escapeHtml(vip.name)}</span>  
              <span class="price-tag">${unlocked ? "UNLOCKED" : "₦" + vip.priceNgn.toLocaleString()}</span>  
            </p>  
            <p class="card-desc">${escapeHtml(vip.description)}</p>  
            <button type="button" class="btn-sm-green vip-action-btn" data-vip-id="${escapeHtml(vip.id)}">  
              ${unlocked ? "Open VIP Group" : `Join VIP · ₦${vip.priceNgn.toLocaleString()}`}  
            </button>  
          </div>`;  
      }).join("");  
  
      container.querySelectorAll(".vip-action-btn").forEach((btn) => {  
        btn.addEventListener("click", () => {  
          const vip = MONETIZATION_CONFIG.vipCommunities.find((v) => v.id === btn.dataset.vipId);  
          if (!vip) return;  
          if (!session.userId) {  
            alert("Please choose your @username first.");  
            return;  
          }  
          if (session.unlockedVips.includes(vip.id)) {  
            openThread(vip.id);  
            return;  
          }  
          triggerPaystackPayment({  
            amountNgn: vip.priceNgn,  
            metadata: { custom_fields: [{ display_name: "VIP Group", variable_name: "vip_id", value: vip.id }] },  
            fallbackUrl: vip.paymentLink,  
            onSuccess: (reference) => {  
              recordPaymentAndUnlock({  
                kind: "vip",  
                itemId: vip.id,  
                amountNgn: vip.priceNgn,  
                reference  
              }).then(() => openThread(vip.id));  
            }  
          });  
        });  
      });  
    }  
  
    function renderPromoUI() {  
      const promo = extraState.promo || {};  
      const bannerText = document.getElementById("chats-promo-text");  
      const bannerCta = document.getElementById("chats-promo-cta");  
      if (bannerText) bannerText.textContent = promo.text || "Host paid VIP communities or upgrade to RîDE Pro.";  
      if (bannerCta) bannerCta.textContent = promo.cta || "Explore";  
  
      const updatesCard = document.getElementById("updates-promo-card");  
      if (updatesCard) {  
        updatesCard.innerHTML = `  
          <p class="card-title"><span>📢 ${escapeHtml(promo.title || "Sponsored Spotlight")}</span><span class="price-tag">SPONSORED</span></p>  
          <p class="card-desc">${escapeHtml(promo.text || "Promote your brand, tournament, or channel on RîDE.")}</p>  
          <button type="button" class="btn-sm-green" id="updates-promo-btn">${escapeHtml(promo.cta || "Learn More")}</button>  
        `;  
        const btn = document.getElementById("updates-promo-btn");  
        if (btn) btn.addEventListener("click", handlePromoClick);  
      }  
    }  
  
    function handlePromoClick() {  
      const promo = extraState.promo || {};  
      if (promo.url) {  
        window.open(promo.url, "_blank", "noopener");  
        return;  
      }  
      const targetTab = promo.targetTab && tabScreens.includes(promo.targetTab) ? promo.targetTab : "communities";  
      showScreen(targetTab);  
      if (targetTab === "communities") renderVipCommunities();  
    }  
  
    document.getElementById("chats-promo-banner").addEventListener("click", handlePromoClick);  
  
    // ---------- Chats & Real-Time Sync ----------  
    function startUserChatsListener() {  
      if (!db || !session.userId) return;  
      if (unsubUserChats) unsubUserChats();  
  
      unsubUserChats = onValue(ref(db, `users/${session.userId}/chats`), (snap) => {  
        setSyncStatus("on");  
        if (!snap.exists()) {  
          renderChats();  
          return;  
        }  
        const rawObj = snap.val() || {};  
        chats = Object.entries(rawObj).map(([threadId, item]) => ({  
          id: threadId,  
          threadId,  
          peerUserId: item.peerUserId || "",  
          peerUsername: cleanUsername(item.peerUsername || ""),  
          peerPhoto: item.peerPhoto || null,  
          name: item.peerName || (item.peerUsername ? `@${cleanUsername(item.peerUsername)}` : "Chat"),  
          emoji: (cleanUsername(item.peerUsername || item.peerName || "R")[0] || "R").toUpperCase(),  
          isGroup: Boolean(item.isGroup),  
          favorite: Boolean(item.favorite),  
          unread: Number(item.unread || 0),  
          lastMessage: item.lastMessage || "",  
          lastSenderId: item.lastSenderId || "",  
          time: item.time || "",  
          updatedAt: Number(item.updatedAt || 0)  
        }));  
        persistAll();  
        renderChats();  
      }, () => setSyncStatus("off"));  
    }  
  
    function renderChats() {  
      const q = document.getElementById("chat-search").value.trim().toLowerCase();  
      const chatListEl = document.getElementById("chat-list");  
  
      const filtered = chats  
        .filter((c) => {  
          const matchesQuery =  
            !q ||  
            (c.name || "").toLowerCase().includes(q) ||  
            (c.peerUsername || "").toLowerCase().includes(q) ||  
            (c.lastMessage || "").toLowerCase().includes(q);  
          if (!matchesQuery) return false;  
          if (activeFilter === "unread") return c.unread > 0;  
          if (activeFilter === "favorites") return Boolean(c.favorite);  
          if (activeFilter === "groups") return Boolean(c.isGroup);  
          return true;  
        })  
        .sort((a, b) => (b.updatedAt || 0) - (a.updatedAt || 0));  
  
      const totalUnread = chats.reduce((sum, c) => sum + (Number(c.unread) || 0), 0);  
      const badge = document.getElementById("nav-unread-badge");  
      badge.textContent = totalUnread;  
      badge.style.display = totalUnread > 0 ? "inline-flex" : "none";  
  
      if (filtered.length === 0) {  
        chatListEl.innerHTML = `<div style="padding:36px 20px;text-align:center;color:var(--muted);font-size:14px;line-height:1.5;">No chats yet.<br/>Tap <strong>+</strong> to add someone by <strong>@username</strong>.</div>`;  
        return;  
      }  
  
      chatListEl.innerHTML = filtered.map((c) => {  
        const avHtml = c.peerPhoto  
          ? `<img src="${c.peerPhoto}" alt="${escapeHtml(c.name)}" />`  
          : escapeHtml(c.emoji);  
        const vBadge = badgeHtml(c.peerUsername || c.name);  
        return `  
          <div class="chat-item" data-id="${escapeHtml(c.id)}">  
            <div class="avatar ${c.isGroup ? "group-av" : ""}">${avHtml}</div>  
            <div class="chat-body">  
              <div class="chat-top">  
                <span class="chat-name">${escapeHtml(c.name)}${vBadge}</span>  
                <span class="chat-time ${c.unread > 0 ? "unread" : ""}">${escapeHtml(c.time)}</span>  
              </div>  
              <div class="chat-bottom">  
                <span class="chat-preview">${escapeHtml(c.lastMessage || "Tap to chat")}</span>  
                ${c.unread > 0 ? `<span class="unread-badge">${c.unread}</span>` : ""}  
              </div>  
            </div>  
          </div>`;  
      }).join("");  
  
      chatListEl.querySelectorAll(".chat-item").forEach((item) => {  
        item.addEventListener("click", () => openThread(item.dataset.id));  
      });  
    }  
  
    // ---------- Modal (Add @Username, Status, Group, Sponsor, Grant VIP) ----------  
    const modalBackdrop = document.getElementById("add-user-modal");  
    const targetInput = document.getElementById("target-username-input");  
    const modalFeedback = document.getElementById("add-user-feedback");  
  
    function openAppModal(mode, payload = null) {  
      modalMode = mode;  
      pendingVipItem = payload;  
      modalFeedback.textContent = "";  
      modalFeedback.className = "username-status";  
      targetInput.value = "";  
  
      if (mode === "add_user") {  
        document.getElementById("modal-title").textContent = "Add by @username";  
        document.getElementById("modal-desc").textContent = "Enter the person's @username to start a chat.";  
        document.getElementById("modal-prefix").textContent = "@";  
        targetInput.placeholder = "enter_username";  
      } else if (mode === "status") {  
        document.getElementById("modal-title").textContent = "New Status Update";  
        document.getElementById("modal-desc").textContent = "Type a short status update.";  
        document.getElementById("modal-prefix").textContent = "✨";  
        targetInput.placeholder = "What's on your mind?";  
      } else if (mode === "group") {  
        document.getElementById("modal-title").textContent = "New Group";  
        document.getElementById("modal-desc").textContent = "Give your group a name.";  
        document.getElementById("modal-prefix").textContent = "👥";  
        targetInput.placeholder = "Group name";  
      } else if (mode === "edit_sponsor") {  
        document.getElementById("modal-title").textContent = "Set Sponsored Update";  
        document.getElementById("modal-desc").textContent = "Enter sponsor text (or PIN:your_text to publish to Firebase).";  
        document.getElementById("modal-prefix").textContent = "📢";  
        targetInput.placeholder = "e.g. 2026:eFootball Season 2 — Join VIP!";  
      } else if (mode === "grant_vip") {  
        document.getElementById("modal-title").textContent = "Grant Verified ✓";  
        document.getElementById("modal-desc").textContent = "Enter @username to grant a verified ✓ badge.";  
        document.getElementById("modal-prefix").textContent = "✓";  
        targetInput.placeholder = "username";  
      }  
  
      modalBackdrop.classList.add("open");  
      setTimeout(() => targetInput.focus(), 50);  
    }  
  
    function closeAppModal() {  
      modalBackdrop.classList.remove("open");  
      pendingVipItem = null;  
    }  
  
    document.getElementById("new-chat-btn").addEventListener("click", () => openAppModal("add_user"));  
    document.getElementById("ai-assistant-btn").addEventListener("click", () => openAppModal("add_user"));  
    document.getElementById("cancel-add-user").addEventListener("click", closeAppModal);  
    modalBackdrop.addEventListener("click", (e) => {  
      if (e.target === modalBackdrop) closeAppModal();  
    });  
  
    document.getElementById("confirm-add-user").addEventListener("click", async () => {  
      if (modalMode === "edit_sponsor") {  
        const raw = targetInput.value.trim();  
        if (!raw) return;  
        let textToSave = raw;  
        if (raw.includes(":")) {  
          const [pinPart, ...rest] = raw.split(":");  
          if (pinPart.trim() === MONETIZATION_CONFIG.adminPin) {  
            textToSave = rest.join(":").trim() || raw;  
          }  
        }  
        extraState.promo = {  
          title: "Sponsored Spotlight",  
          text: textToSave,  
          cta: "Explore",  
          targetTab: "communities",  
          url: ""  
        };  
        persistAll();  
        renderPromoUI();  
        if (db) {  
          set(ref(db, "promotions/active"), extraState.promo).catch(() => {});  
        }  
        closeAppModal();  
        return;  
      }  
  
      if (modalMode === "grant_vip") {  
        const u = cleanUsername(targetInput.value);  
        if (!isValidUsername(u)) {  
          modalFeedback.textContent = "Enter a valid @username.";  
          modalFeedback.className = "username-status err";  
          return;  
        }  
        extraState.verifiedHandles[u] = true;  
        if (u === session.username) session.verified = true;  
        persistAll();  
        updateProfileUI();  
        renderChats();  
        if (db) {  
          set(ref(db, `verifiedUsers/${u}`), true).catch(() => {});  
        }  
        closeAppModal();  
        return;  
      }  
  
      if (modalMode === "status") {  
        const text = targetInput.value.trim();  
        if (!text) return;  
        extraState.statuses.unshift({  
          id: "st_" + Date.now(),  
          author: session.username ? `@${session.username}` : "@user",  
          text,  
          time: new Date().toLocaleTimeString([], { hour: "2-digit", minute: "2-digit" })  
        });  
        persistAll();  
        renderUpdates();  
        closeAppModal();  
        return;  
      }  
  
      if (modalMode === "group") {  
        const name = targetInput.value.trim();  
        if (!name) return;  
        const gid = "grp_" + Date.now();  
        chats.unshift({  
          id: gid,  
          threadId: gid,  
          peerUserId: "",  
          peerUsername: "",  
          name,  
          emoji: (name[0] || "G").toUpperCase(),  
          isGroup: true,  
          favorite: false,  
          unread: 0,  
          lastMessage: "Group created",  
          lastSenderId: session.userId || "",  
          time: new Date().toLocaleTimeString([], { hour: "2-digit", minute: "2-digit" }),  
          updatedAt: Date.now()  
        });  
        persistAll();  
        renderChats();  
        renderCommunities();  
        closeAppModal();  
        return;  
      }  
  
      const targetU = cleanUsername(targetInput.value);  
      if (!isValidUsername(targetU)) {  
        modalFeedback.textContent = "Enter a valid @username (3–24 chars).";  
        modalFeedback.className = "username-status err";  
        return;  
      }  
      if (targetU === session.username) {  
        modalFeedback.textContent = "You cannot add your own @username.";  
        modalFeedback.className = "username-status err";  
        return;  
      }  
  
      const peerUserId = usernameToId(targetU);  
      const threadId = buildThreadId(session.userId, peerUserId);  
      const now = Date.now();  
      const timeStr = new Date(now).toLocaleTimeString([], { hour: "2-digit", minute: "2-digit" });  
  
      let peerPhoto = null;  
      if (db) {  
        try {  
          const snap = await get(ref(db, `usernames/${targetU}`));  
          if (snap.exists()) {  
            if (snap.val().photoData) peerPhoto = snap.val().photoData;  
            if (snap.val().verified || snap.val().isPro) extraState.verifiedHandles[targetU] = true;  
          }  
          await set(ref(db, `users/${session.userId}/chats/${threadId}`), {  
            threadId, peerUserId, peerUsername: targetU, peerPhoto, peerName: `@${targetU}`,  
            unread: 0, lastMessage: "", lastSenderId: "", time: timeStr, updatedAt: now  
          });  
          await set(ref(db, `users/${peerUserId}/chats/${threadId}`), {  
            threadId, peerUserId: session.userId, peerUsername: session.username, peerPhoto: session.photoData || null,  
            peerName: `@${session.username}`, unread: 0, lastMessage: "", lastSenderId: "", time: timeStr, updatedAt: now  
          });  
        } catch (e) {}  
      }  
  
      if (!chats.some((c) => c.id === threadId)) {  
        chats.unshift({  
          id: threadId, threadId, peerUserId, peerUsername: targetU, peerPhoto,  
          name: `@${targetU}`, emoji: targetU[0].toUpperCase(), isGroup: false,  
          favorite: false, unread: 0, lastMessage: "", lastSenderId: "", time: timeStr, updatedAt: now  
        });  
        persistAll();  
      }  
  
      closeAppModal();  
      openThread(threadId);  
    });  
  
    // ---------- Thread, Offline Cache, Ticks & Seen ----------  
    function renderMessageBubbles(threadId, list) {  
      const box = document.getElementById("messages-box");  
      if (!list || list.length === 0) {  
        box.innerHTML = `<div style="text-align:center;color:var(--muted);font-size:13px;margin-top:24px;">No messages yet. Send a message or picture!</div>`;  
        return;  
      }  
  
      box.innerHTML = list.map((m) => {  
        const fromMe = m.senderId === session.userId;  
        let tickHtml = "";  
        if (fromMe) {  
          if (m.seen) {  
            tickHtml = `<span class="tick-seen">✓✓ Seen</span>`;  
          } else if (m.delivered || peerOnline) {  
            tickHtml = `<span class="tick-online">✓✓</span>`;  
          } else {  
            tickHtml = `<span class="tick-offline">✓</span>`;  
          }  
        }  
        const imgTag = m.imageData ? `<img src="${m.imageData}" class="chat-img" alt="Photo" onclick="window.open(this.src, '_blank')" />` : "";  
        const textTag = m.text ? `<div>${escapeHtml(m.text)}</div>` : "";  
        return `  
          <div class="bubble ${fromMe ? "out" : "in"}">  
            ${imgTag}  
            ${textTag}  
            <div class="bubble-time">${escapeHtml(m.time || "")} ${tickHtml}</div>  
          </div>`;  
      }).join("");  
      box.scrollTop = box.scrollHeight;  
    }  
  
    function openThread(threadId) {  
      const chat = chats.find((c) => c.id === threadId || c.threadId === threadId);  
      activeChatId = threadId;  
      peerOnline = false;  
  
      if (chat && chat.unread > 0) {  
        chat.unread = 0;  
        persistAll();  
        renderChats();  
      }  
  
      const displayTitle = chat ? chat.name : "Chat";  
      const handleText = chat && chat.peerUsername ? `@${chat.peerUsername}` : "";  
      renderAvatarContent(document.getElementById("thread-avatar"), displayTitle, chat && chat.peerPhoto);  
      document.getElementById("thread-name").innerHTML = `${escapeHtml(displayTitle)}${badgeHtml(chat && chat.peerUsername)}`;  
      document.getElementById("thread-sub").textContent = handleText || "Chat";  
  
      if (unsubActiveMessages) unsubActiveMessages();  
      if (unsubPeerPresence) unsubPeerPresence();  
  
      const cachedList = msgsCache[threadId] || [];  
      renderMessageBubbles(threadId, cachedList);  
      showScreen("thread");  
  
      if (!db) return;  
  
      if (session.userId) {  
        update(ref(db, `users/${session.userId}/chats/${threadId}`), { unread: 0 }).catch(() => {});  
      }  
  
      if (chat && chat.peerUserId) {  
        unsubPeerPresence = onValue(ref(db, `presence/${chat.peerUserId}`), (snap) => {  
          peerOnline = Boolean(snap.exists() && snap.val().online);  
          document.getElementById("thread-sub").textContent = `${handleText} · ${peerOnline ? "Online" : "Offline"}`;  
          renderMessageBubbles(threadId, msgsCache[threadId] || []);  
        });  
      }  
  
      unsubActiveMessages = onValue(ref(db, `threads/${threadId}/messages`), (snap) => {  
        if (activeChatId !== threadId) return;  
        const list = snap.exists()  
          ? Object.entries(snap.val() || {}).map(([key, val]) => ({ id: key, ...val })).sort((a, b) => (a.createdAt || 0) - (b.createdAt || 0))  
          : [];  
        msgsCache[threadId] = list;  
        persistAll();  
        renderMessageBubbles(threadId, list);  
  
        list.forEach((m) => {  
          if (m.senderId && m.senderId !== session.userId) {  
            const updates = {};  
            if (!m.delivered) updates[`threads/${threadId}/messages/${m.id}/delivered`] = true;  
            if (!m.seen) updates[`threads/${threadId}/messages/${m.id}/seen`] = true;  
            if (Object.keys(updates).length) update(ref(db), updates).catch(() => {});  
          }  
        });  
      });  
    }  
  
    document.getElementById("back-to-chats").addEventListener("click", () => {  
      activeChatId = null;  
      if (unsubActiveMessages) unsubActiveMessages();  
      if (unsubPeerPresence) unsubPeerPresence();  
      renderChats();  
      showScreen("chats");  
    });  
  
    async function sendChatPayload({ text = "", imageData = null }) {  
      if (!activeChatId || !session.userId) return;  
      const trimmed = (text || "").trim();  
      if (!trimmed && !imageData) return;  
  
      const now = Date.now();  
      const timeStr = new Date(now).toLocaleTimeString([], { hour: "2-digit", minute: "2-digit" });  
      const msgId = "msg_" + now + "_" + Math.random().toString(36).slice(2, 6);  
      const chat = chats.find((c) => c.id === activeChatId || c.threadId === activeChatId);  
      const peerUserId = chat ? chat.peerUserId : "";  
  
      const msgPayload = {  
        id: msgId,  
        senderId: session.userId,  
        senderUsername: session.username,  
        text: trimmed,  
        imageData: imageData || null,  
        time: timeStr,  
        createdAt: now,  
        delivered: Boolean(peerOnline),  
        seen: false  
      };  
  
      msgsCache[activeChatId] = [...(msgsCache[activeChatId] || []), msgPayload];  
      if (chat) {  
        chat.lastMessage = imageData ? (trimmed ? `📷 ${trimmed}` : "📷 Photo") : trimmed;  
        chat.lastSenderId = session.userId;  
        chat.time = timeStr;  
        chat.updatedAt = now;  
      }  
      persistAll();  
      renderMessageBubbles(activeChatId, msgsCache[activeChatId]);  
      renderChats();  
  
      const queueItem = { threadId: activeChatId, msgId, msgPayload, peerUserId, chat };  
  
      if (!db || !navigator.onLine) {  
        pendingQueue.push(queueItem);  
        persistAll();  
        return;  
      }  
  
      try {  
        await set(ref(db, `threads/${activeChatId}/messages/${msgId}`), msgPayload);  
        await update(ref(db, `users/${session.userId}/chats/${activeChatId}`), {  
          lastMessage: msgPayload.text || "📷 Photo",  
          lastSenderId: session.userId,  
          time: timeStr,  
          updatedAt: now,  
          unread: 0  
        });  
        if (peerUserId) {  
          const peerSnap = await get(ref(db, `users/${peerUserId}/chats/${activeChatId}`));  
          const prevUnread = peerSnap.exists() ? Number(peerSnap.val().unread || 0) : 0;  
          await set(ref(db, `users/${peerUserId}/chats/${activeChatId}`), {  
            threadId: activeChatId,  
            peerUserId: session.userId,  
            peerUsername: session.username,  
            peerPhoto: session.photoData || null,  
            peerName: `@${session.username}`,  
            lastMessage: msgPayload.text || "📷 Photo",  
            lastSenderId: session.userId,  
            time: timeStr,  
            updatedAt: now,  
            unread: prevUnread + 1  
          });  
        }  
      } catch (err) {  
        pendingQueue.push(queueItem);  
        persistAll();  
      }  
    }  
  
    async function flushPendingQueue() {  
      if (!db || !pendingQueue.length) return;  
      const remaining = [];  
      for (const item of pendingQueue) {  
        try {  
          await set(ref(db, `threads/${item.threadId}/messages/${item.msgId}`), item.msgPayload);  
          await update(ref(db, `users/${session.userId}/chats/${item.threadId}`), {  
            lastMessage: item.msgPayload.text || "📷 Photo",  
            lastSenderId: session.userId,  
            time: item.msgPayload.time,  
            updatedAt: item.msgPayload.createdAt  
          });  
        } catch (e) {  
          remaining.push(item);  
        }  
      }  
      pendingQueue = remaining;  
      persistAll();  
    }  
  
    document.getElementById("thread-form").addEventListener("submit", async (e) => {  
      e.preventDefault();  
      const input = document.getElementById("thread-input");  
      const text = input.value;  
      input.value = "";  
      await sendChatPayload({ text });  
    });  
  
    const chatPhotoInput = document.getElementById("chat-photo-input");  
    document.getElementById("attach-photo-btn").addEventListener("click", () => chatPhotoInput.click());  
    chatPhotoInput.addEventListener("change", async (e) => {  
      const file = e.target.files && e.target.files[0];  
      if (!file) return;  
      const dataUrl = await compressImageFile(file);  
      const caption = document.getElementById("thread-input").value;  
      document.getElementById("thread-input").value = "";  
      await sendChatPayload({ text: caption, imageData: dataUrl });  
      chatPhotoInput.value = "";  
    });  
  
    // ---------- Voice & Video Call (WebRTC + Firebase Signaling) ----------  
    async function startCall(callType) {  
      const chat = chats.find((c) => c.id === activeChatId || c.threadId === activeChatId) || chats[0];  
      const peerLabel = chat ? chat.name : "@user";  
      const peerUserId = chat ? chat.peerUserId : "";  
      const callRoomId = activeChatId || buildThreadId(session.userId, peerUserId || "peer");  
  
      document.getElementById("call-peer-title").textContent = peerLabel;  
      document.getElementById("call-status-label").textContent = `${callType} call connecting...`;  
      renderAvatarContent(document.getElementById("call-avatar"), peerLabel, chat && chat.peerPhoto);  
      document.getElementById("call-overlay").classList.add("open");  
  
      extraState.calls.unshift({  
        id: "c_" + Date.now(),  
        target: peerLabel,  
        type: callType,  
        time: new Date().toLocaleTimeString([], { hour: "2-digit", minute: "2-digit" })  
      });  
      persistAll();  
      renderCalls();  
  
      try {  
        localStream = await navigator.mediaDevices.getUserMedia({  
          audio: true,  
          video: callType === "Video"  
        });  
        const localVid = document.getElementById("local-video");  
        localVid.style.display = callType === "Video" ? "block" : "none";  
        localVid.srcObject = localStream;  
  
        pc = new RTCPeerConnection({ iceServers: [{ urls: "stun:stun.l.google.com:19302" }] });  
        localStream.getTracks().forEach((track) => pc.addTrack(track, localStream));  
  
        pc.ontrack = (ev) => {  
          const remoteVid = document.getElementById("remote-video");  
          remoteVid.srcObject = ev.streams[0];  
          document.getElementById("call-status-label").textContent = `${callType} connected`;  
        };  
  
        if (db && callRoomId) {  
          const sigRef = ref(db, `calls/${callRoomId}`);  
          pc.onicecandidate = (ev) => {  
            if (ev.candidate) {  
              push(ref(db, `calls/${callRoomId}/candidates/${session.userId}`), ev.candidate.toJSON()).catch(() => {});  
            }  
          };  
  
          const offer = await pc.createOffer();  
          await pc.setLocalDescription(offer);  
          await set(ref(db, `calls/${callRoomId}/offer`), { type: offer.type, sdp: offer.sdp, from: session.userId });  
  
          unsubCallSignal = onValue(sigRef, async (snap) => {  
            if (!snap.exists() || !pc) return;  
            const val = snap.val();  
            if (val.answer && !pc.currentRemoteDescription) {  
              await pc.setRemoteDescription(new RTCSessionDescription(val.answer));  
              document.getElementById("call-status-label").textContent = `${callType} connected`;  
            }  
          });  
        }  
      } catch (err) {  
        document.getElementById("call-status-label").textContent = `${callType} call active (mic/camera unavailable or blocked)`;  
      }  
    }  
  
    function endCall() {  
      if (unsubCallSignal) { unsubCallSignal(); unsubCallSignal = null; }  
      if (pc) { pc.close(); pc = null; }  
      if (localStream) {  
        localStream.getTracks().forEach((t) => t.stop());  
        localStream = null;  
      }  
      isMuted = false;  
      document.getElementById("call-overlay").classList.remove("open");  
    }  
  
    document.getElementById("thread-voice-btn").addEventListener("click", () => startCall("Voice"));  
    document.getElementById("thread-video-btn").addEventListener("click", () => startCall("Video"));  
    document.getElementById("quick-voice-call-btn").addEventListener("click", () => startCall("Voice"));  
    document.getElementById("quick-video-call-btn").addEventListener("click", () => startCall("Video"));  
    document.getElementById("hangup-call-btn").addEventListener("click", endCall);  
    document.getElementById("mute-call-btn").addEventListener("click", () => {  
      if (!localStream) return;  
      isMuted = !isMuted;  
      localStream.getAudioTracks().forEach((t) => { t.enabled = !isMuted; });  
      document.getElementById("mute-call-btn").textContent = isMuted ? "🔇" : "🎙️";  
    });  
  
    // ---------- Secondary Tabs (Updates, Calls, Communities, You) ----------  
    function renderUpdates() {  
      const strip = document.getElementById("status-strip");  
      const feed = document.getElementById("status-feed");  
      renderPromoUI();  
      strip.innerHTML = extraState.statuses.map((s) => `  
        <div class="status-chip-item">  
          <div class="avatar ring" style="width:48px;height:48px;font-size:16px;">${escapeHtml((s.author.replace(/^@/, "")[0] || "R").toUpperCase())}</div>  
          <span>${escapeHtml(s.author)}</span>  
        </div>`).join("");  
      feed.innerHTML = extraState.statuses.map((s) => `  
        <div class="card">  
          <p class="card-title"><span>${escapeHtml(s.author)}${badgeHtml(s.author)} <span style="font-size:12px;color:var(--muted);font-weight:400;">· ${escapeHtml(s.time)}</span></span></p>  
          <p class="card-desc">${escapeHtml(s.text)}</p>  
        </div>`).join("");  
    }  
  
    function renderCalls() {  
      document.getElementById("nav-calls-badge").textContent = String(extraState.calls.length);  
      const list = document.getElementById("call-logs-list");  
      if (!extraState.calls.length) {  
        list.innerHTML = `<div class="card"><p class="card-desc">No call history yet.</p></div>`;  
        return;  
      }  
      list.innerHTML = extraState.calls.map((c) => `  
        <div class="card">  
          <p class="card-title">${escapeHtml(c.target)} (${escapeHtml(c.type)})</p>  
          <p class="card-desc">${escapeHtml(c.time)}</p>  
        </div>`).join("");  
    }  
  
    function renderCommunities() {  
      renderVipCommunities();  
      const groups = chats.filter((c) => c.isGroup);  
      const list = document.getElementById("groups-list");  
      if (!groups.length) {  
        list.innerHTML = `<div class="card"><p class="card-desc">No free groups created yet.</p></div>`;  
        return;  
      }  
      list.innerHTML = groups.map((g) => `  
        <div class="card">  
          <p class="card-title">${escapeHtml(g.name)}</p>  
          <p class="card-desc">${escapeHtml(g.time)}</p>  
        </div>`).join("");  
    }  
  
    document.getElementById("post-status-btn").addEventListener("click", () => openAppModal("status"));  
    document.getElementById("create-group-btn").addEventListener("click", () => openAppModal("group"));  
    document.getElementById("edit-sponsor-btn").addEventListener("click", () => openAppModal("edit_sponsor"));  
    document.getElementById("grant-vip-btn").addEventListener("click", () => openAppModal("grant_vip"));  
  
    const profilePhotoInput = document.getElementById("profile-photo-input");  
    document.getElementById("change-photo-btn").addEventListener("click", () => profilePhotoInput.click());  
    profilePhotoInput.addEventListener("change", async (e) => {  
      const file = e.target.files && e.target.files[0];  
      if (!file) return;  
      session.photoData = await compressImageFile(file, 320, 0.75);  
      persistAll();  
      updateProfileUI();  
      if (db && session.userId && session.username) await registerPresenceAndProfile();  
      profilePhotoInput.value = "";  
    });  
  
    document.getElementById("change-username-btn").addEventListener("click", () => {  
      document.getElementById("username-input").value = session.username || "";  
      validateUsernameInput();  
      showScreen("username");  
    });  
  
    document.getElementById("toggle-theme-btn").addEventListener("click", () => {  
      session.theme = session.theme === "light" ? "dark" : "light";  
      persistAll();  
      applyTheme();  
    });  
  
    document.getElementById("chats-more-btn").addEventListener("click", () => {  
      session.theme = session.theme === "light" ? "dark" : "light";  
      persistAll();  
      applyTheme();  
    });  
  
    document.getElementById("chats-profile-btn").addEventListener("click", () => showScreen("you"));  
    document.getElementById("flush-queue-btn").addEventListener("click", async () => {  
      await flushPendingQueue();  
      alert("Offline queue synced.");  
    });  
  
    document.querySelectorAll(".nav-item").forEach((nav) => {  
      nav.addEventListener("click", () => {  
        const tab = nav.dataset.tab;  
        showScreen(tab);  
        if (tab === "updates") renderUpdates();  
        if (tab === "calls") renderCalls();  
        if (tab === "communities") renderCommunities();  
        if (tab === "you") updateProfileUI();  
      });  
    });  
  
    document.querySelectorAll(".pill-btn").forEach((btn) => {  
      btn.addEventListener("click", () => {  
        activeFilter = btn.dataset.filter;  
        document.querySelectorAll(".pill-btn").forEach((b) => b.classList.remove("active"));  
        btn.classList.add("active");  
        renderChats();  
      });  
    });  
  
    document.getElementById("chat-search").addEventListener("input", renderChats);  
  
    function escapeHtml(str) {  
      return String(str || "")  
        .replace(/&/g, "&amp;")  
        .replace(/</g, "&lt;")  
        .replace(/>/g, "&gt;")  
        .replace(/"/g, "&quot;");  
    }  
  
    // ---------- Boot ----------  
    applyTheme();  
    updateProfileUI();  
    renderPromoUI();  
    renderChats();  
    renderUpdates();  
    renderCalls();  
    renderCommunities();  
    initFirebase();  
  </script>  
</body>  
</html>  
