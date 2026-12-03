<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Privacy Policy — Earn Money</title>
  <style>
    :root {
      --bg: #0f172a;
      --card: #1e293b;
      --card-border: #334155;
      --text: #f1f5f9;
      --muted: #94a3b8;
      --accent: #10b981;
      --accent-soft: rgba(16, 185, 129, 0.14);
      --danger: #ef4444;
      --danger-soft: rgba(239, 68, 68, 0.14);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, sans-serif;
      background: radial-gradient(circle at top, #1e293b 0%, var(--bg) 60%);
      color: var(--text);
      line-height: 1.65;
      padding: 32px 16px 64px;
      min-height: 100vh;
    }

    .container {
      max-width: 780px;
      margin: 0 auto;
    }

    header {
      background: var(--card);
      border: 1px solid var(--card-border);
      border-radius: 20px;
      padding: 28px;
      margin-bottom: 20px;
      box-shadow: 0 20px 40px rgba(0, 0, 0, 0.35);
    }

    .top-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      flex-wrap: wrap;
      margin-bottom: 18px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .logo {
      width: 44px;
      height: 44px;
      border-radius: 12px;
      background: linear-gradient(135deg, #10b981, #059669);
      display: grid;
      place-items: center;
      font-weight: 800;
      font-size: 20px;
      color: #fff;
      box-shadow: 0 6px 16px rgba(16, 185, 129, 0.35);
    }

    .brand-name {
      font-size: 18px;
      font-weight: 700;
    }

    .brand-sub {
      font-size: 13px;
      color: var(--muted);
    }

    .lang-switch {
      display: inline-flex;
      background: #0f172a;
      padding: 4px;
      border-radius: 12px;
      border: 1px solid var(--card-border);
    }

    .lang-btn {
      border: none;
      background: transparent;
      color: var(--muted);
      padding: 7px 14px;
      border-radius: 9px;
      font-weight: 600;
      font-size: 13px;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .lang-btn.active {
      background: var(--accent);
      color: #052e16;
    }

    h1 {
      font-size: 28px;
      font-weight: 800;
      letter-spacing: -0.02em;
      margin-bottom: 6px;
    }

    .updated {
      font-size: 13px;
      color: var(--muted);
      margin-bottom: 18px;
    }

    .badges {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
    }

    .badge {
      font-size: 12.5px;
      font-weight: 600;
      padding: 6px 12px;
      border-radius: 999px;
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .badge-18 {
      background: var(--danger-soft);
      color: #fca5a5;
      border: 1px solid rgba(239, 68, 68, 0.35);
    }

    .badge-safe {
      background: var(--accent-soft);
      color: #6ee7b7;
      border: 1px solid rgba(16, 185, 129, 0.35);
    }

    section {
      background: var(--card);
      border: 1px solid var(--card-border);
      border-radius: 16px;
      padding: 22px 26px;
      margin-bottom: 14px;
    }

    h2 {
      font-size: 17px;
      font-weight: 700;
      color: #fff;
      margin-bottom: 10px;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    p {
      color: #cbd5e1;
      font-size: 15px;
    }

    ul {
      padding-left: 20px;
      color: #cbd5e1;
      font-size: 15px;
    }

    li {
      margin-bottom: 8px;
    }

    li:last-child {
      margin-bottom: 0;
    }

    strong {
      color: #fff;
    }

    .contact-box {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 12px;
      background: #0f172a;
      border: 1px solid var(--card-border);
      padding: 14px 18px;
      border-radius: 12px;
      margin-top: 12px;
    }

    .mail-link {
      color: var(--accent);
      text-decoration: none;
      font-weight: 600;
    }

    .mail-link:hover {
      text-decoration: underline;
    }

    footer {
      text-align: center;
      color: var(--muted);
      font-size: 13px;
      margin-top: 24px;
    }

    [data-lang] { display: none; }
    [data-lang].visible { display: block; }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="top-bar">
        <div class="brand">
          <div class="logo">$</div>
          <div>
            <div class="brand-name">Earn Money</div>
            <div class="brand-sub">Official App Policy</div>
          </div>
        </div>
        <div class="lang-switch">
          <button class="lang-btn active" id="btn-en" onclick="setLang('en')">English</button>
          <button class="lang-btn" id="btn-tr" onclick="setLang('tr')">Türkçe</button>
        </div>
      </div>

      <!-- ENGLISH HEADER -->
      <div data-lang="en" class="visible">
        <h1>Privacy Policy</h1>
        <div class="updated">Last Updated: December 3, 2026</div>
        <div class="badges">
          <span class="badge badge-18">🔞 +18 Adults Only</span>
          <span class="badge badge-safe">🔒 Data Protection</span>
        </div>
      </div>

      <!-- TURKISH HEADER -->
      <div data-lang="tr">
        <h1>Gizlilik Politikası</h1>
        <div class="updated">Son Güncelleme: 3 Aralık 2026</div>
        <div class="badges">
          <span class="badge badge-18">🔞 Yalnızca +18</span>
          <span class="badge badge-safe">🔒 Veri Koruması</span>
        </div>
      </div>
    </header>

    <!-- ENGLISH CONTENT -->
    <main data-lang="en" class="visible">
      <section>
        <h2>1. Age Restriction (+18) & App Scope</h2>
        <p><strong>Earn Money</strong> is strictly for users aged <strong>18 and older (+18)</strong>; individuals under 18 may not use the app or submit personal data. Note that the app operates as an entertainment simulation and does not provide money withdrawals.</p>
      </section>

      <section>
        <h2>2. Information We Collect</h2>
        <ul>
          <li><strong>Account & Activity Data:</strong> Information related to your account usage, completed tasks, and reward/balance records within the Application.</li>
          <li><strong>Device & Technical Data:</strong> Device model, operating system version, app version, crash reports, and performance diagnostics used to keep the service reliable.</li>
          <li><strong>Support Communications:</strong> When you contact us via email, we process your email address and inquiry details to assist you.</li>
        </ul>
      </section>

      <section>
        <h2>3. Financial & Payout Details</h2>
        <p>Where payout or reward redemption features are referenced, necessary account verification and payment destination details may be processed in accordance with applicable rules and verification checks.</p>
      </section>

      <section>
        <h2>4. Data Sharing & Security</h2>
        <ul>
          <li>We do not sell personal data to third parties.</li>
          <li>Data may be shared with service providers supporting app operations, when required by law, or to prevent fraud and abuse.</li>
          <li>Technical and organizational safeguards are applied to protect user information against unauthorized access or loss.</li>
        </ul>
      </section>

      <section>
        <h2>5. Data Retention & Your Rights</h2>
        <p>We retain personal information only as long as necessary for service delivery, account management, or legal compliance. You may contact us to request access to, correction of, or deletion of your information.</p>
      </section>

      <section>
        <h2>6. Policy Updates</h2>
        <p>This Privacy Policy may be updated periodically. Changes take effect upon publication on this page.</p>
      </section>

      <section>
        <h2>7. Contact Us</h2>
        <p>If you have questions or requests regarding this Privacy Policy, please contact:</p>
        <div class="contact-box">
          <span><strong>Application:</strong> Earn Money</span>
          <a class="mail-link" href="mailto:melihkaplanboun@gmail.com">melihkaplanboun@gmail.com</a>
        </div>
      </section>
    </main>

    <!-- TURKISH CONTENT -->
    <main data-lang="tr">
      <section>
        <h2>1. Yaş Sınırı (+18) ve Uygulama Kapsamı</h2>
        <p><strong>Earn Money</strong> yalnızca <strong>18
