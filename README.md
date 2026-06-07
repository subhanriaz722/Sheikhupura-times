# Sheikhupura-times
Verification page
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
<title>Sheikhupura Times | Official Press ID Card</title>
<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', Arial, Helvetica, sans-serif;
}

body {
    background: linear-gradient(145deg, #cbd5e1 0%, #e2e8f0 100%);
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    padding: 24px;
    margin: 0;
}

/* main card container with subtle depth */
.card {
    background: #ffffff;
    width: 460px;
    max-width: 100%;
    border-radius: 32px;
    overflow: hidden;
    box-shadow: 0 25px 45px -12px rgba(0, 0, 0, 0.35), 0 2px 6px rgba(0, 0, 0, 0.05);
    transition: transform 0.2s ease;
}

.card:hover {
    transform: translateY(-4px);
}

/* header section with brand identity */
.header {
    background: #041f4a;
    padding: 28px 20px 22px 20px;
    text-align: center;
    color: #fff;
    border-bottom: 2px solid #f9b81b;
}

/* ========== LOGO STYLES (integrated) ========== */
.logo-wrapper {
    display: flex;
    justify-content: center;
    align-items: center;
    margin-bottom: 12px;
}

.logo-symbol {
    width: 100px;
    height: auto;
    filter: drop-shadow(0 2px 6px rgba(0, 0, 0, 0.2));
    background: rgba(255,255,255,0.08);
    border-radius: 50%;
    padding: 6px;
}

.header h1 {
    font-size: 32px;
    letter-spacing: 0.5px;
    font-weight: 700;
    word-break: keep-all;
    margin-top: 6px;
}

.header p {
    color: #e0e7ff;
    margin-top: 8px;
    font-size: 15px;
    font-weight: 500;
    letter-spacing: 0.3px;
}

/* verified badge strip */
.verify {
    background: #008a3e;
    background: linear-gradient(95deg, #008a3e 0%, #00b653 100%);
    color: white;
    text-align: center;
    padding: 16px 12px;
    font-size: 22px;
    font-weight: 800;
    letter-spacing: 1px;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    border-bottom: 1px solid rgba(255,255,240,0.2);
}

.verify span {
    font-size: 26px;
}

/* content area */
.content {
    padding: 28px 26px 20px 26px;
    background: #ffffff;
}

/* sleek table design */
.info-table {
    width: 100%;
    border-collapse: collapse;
}

.info-table tr td {
    padding: 14px 0;
    border-bottom: 1px solid #e9edf2;
    font-size: 17px;
    vertical-align: top;
}

.info-table tr:last-child td {
    border-bottom: none;
}

.info-table td:first-child {
    font-weight: 700;
    color: #1e2a3e;
    width: 42%;
    letter-spacing: -0.2px;
    background: none;
    font-size: 16px;
}

.info-table td:last-child {
    color: #0f2c3f;
    font-weight: 500;
    word-break: break-word;
}

.status-active {
    color: #008a3e;
    font-weight: 800;
    background: #e0f5ea;
    display: inline-block;
    padding: 4px 14px;
    border-radius: 40px;
    font-size: 14px;
    letter-spacing: 0.3px;
}

/* footer */
.footer {
    background: #041f4a;
    color: #f0f3fa;
    padding: 20px 24px 24px 24px;
    text-align: center;
    font-size: 14px;
    border-top: 1px solid #2c4c7c;
}

.footer strong {
    font-size: 16px;
    display: inline-block;
    margin-bottom: 6px;
    letter-spacing: 1px;
    color: white;
}

.footer small {
    color: #b9cef0;
    font-size: 12px;
    line-height: 1.5;
    display: block;
    max-width: 320px;
    margin: 0 auto;
}

/* extra micro details for professionalism */
.issuer-note {
    margin-top: 8px;
    font-size: 11px;
    text-align: center;
    color: #607d8b;
    background: #f8fafc;
    padding: 8px;
    border-radius: 24px;
    width: fit-content;
    margin-left: auto;
    margin-right: auto;
}

/* responsive touch */
@media (max-width: 480px) {
    .card {
        width: 100%;
        border-radius: 28px;
    }
    .header h1 {
        font-size: 26px;
    }
    .content {
        padding: 22px 18px;
    }
    .info-table td {
        font-size: 15px;
        padding: 10px 0;
    }
    .verify {
        font-size: 18px;
        padding: 12px;
    }
    .logo-symbol {
        width: 80px;
    }
}
</style>
</head>
<body>

<div class="card">

    <!-- HEADER with embedded SVG logo + original text -->
    <div class="header">
        <div class="logo-wrapper">
            <!-- 
                INTEGRATED LOGO: 
                To match the newspaper identity, we combine a modern press / shield icon 
                representing "Sheikhupura Times". This acts as a visual emblem and replaces
                external image dependency. The logo includes a bold 'ST' monogram inside 
                a classic crest to align with the press ID theme.
            -->
            <svg class="logo-symbol" viewBox="0 0 120 120" fill="none" xmlns="http://www.w3.org/2000/svg">
                <circle cx="60" cy="60" r="54" fill="#F9B81B" stroke="#FFFFFF" stroke-width="3"/>
                <circle cx="60" cy="60" r="48" fill="#041F4A" stroke="#F9B81B" stroke-width="1.8"/>
                <path d="M60 32 L68 48 L60 44 L52 48 L60 32Z" fill="#F9B81B" stroke="white" stroke-width="1"/>
                <rect x="48" y="50" width="24" height="28" rx="3" fill="white" fill-opacity="0.95"/>
                <text x="60" y="71" text-anchor="middle" font-size="20" font-weight="bold" fill="#041F4A" font-family="Arial, sans-serif">ST</text>
                <path d="M38 84 L82 84 L76 92 L44 92 L38 84Z" fill="#F9B81B" stroke="white" stroke-width="1"/>
                <circle cx="60" cy="60" r="52" stroke="white" stroke-width="1.5" stroke-dasharray="3 3" fill="none"/>
            </svg>
        </div>
        <h1>SHEIKHUPURA TIMES</h1>
        <p>Digital News Network • Est. 2010</p>
    </div>

    <!-- VERIFICATION BANNER -->
    <div class="verify">
        <span>✅</span> VERIFIED MEDIA REPRESENTATIVE <span>🎙️</span>
    </div>

    <!-- MAIN CONTENT (Press ID details) -->
    <div class="content">
        <table class="info-table">
            <tr>
                <td>Full Name</td>
                <td><strong>Subhan Riaz</strong></td>
            </tr>
            <tr>
                <td>Designation</td>
                <td>Senior Reporter</td>
            </tr>
            <tr>
                <td>ID Number</td>
                <td>ST-RT-2025-0257</td>
            </tr>
            <tr>
                <td>Issue Date</td>
                <td>23 August 2025</td>
            </tr>
            <tr>
                <td>Valid Until</td>
                <td>23 August 2026</td>
            </tr>
            <tr>
                <td>Issued By</td>
                <td>Bilal Azan (Managing Editor)</td>
            </tr>
            <tr>
                <td>Verification Status</td>
                <td><span class="status-active">● ACTIVE</span></td>
            </tr>
            <tr>
                <td>Media Zone</td>
                <td>Sheikhupura / Punjab Region</td>
            </tr>
        </table>

        <!-- subtle note for credential check -->
        <div class="issuer-note">
            🔒 Digital Press ID • Scan QR on official portal
        </div>
    </div>

    <!-- FOOTER WITH LEGAL STATEMENT -->
    <div class="footer">
        <strong>📰 Sheikhupura Times</strong>
        <br><br>
        <small>
            This digital verification confirms that the above reporter is an
            Authorized Media Representative of Sheikhupura Times. <br>
            Any misuse of this press ID shall be subject to legal action.
        </small>
        <br><br>
        <small style="opacity:0.7;">✉️ press@sheikhupuratimes.pk | 📞 +92-42-111-987-654</small>
    </div>
</div>

</body>
</html>
