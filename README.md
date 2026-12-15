# Farmer-Mitra-<!DOCTYPE html>
<html lang="mr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Farmer-Mitra | शेतकरी मित्र</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: "Segoe UI", Arial, sans-serif;
    }
    body {
      background-color: #f4f8f4;
      color: #1f2933;
      line-height: 1.6;
    }
    header {
      background: linear-gradient(135deg, #1b5e20, #2e7d32);
      color: #ffffff;
      padding: 28px 20px;
      text-align: center;
    }
    header h1 {
      font-size: 2rem;
      margin-bottom: 6px;
    }
    nav {
      background-color: #144317;
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 10px;
      padding: 10px;
      position: sticky;
      top: 0;
      z-index: 100;
    }
    nav a {
      color: #ffffff;
      text-decoration: none;
      padding: 8px 14px;
      border-radius: 6px;
      font-size: 0.95rem;
      background-color: rgba(255, 255, 255, 0.1);
    }
    nav a:hover {
      background-color: #43a047;
    }
    .container {
      max-width: 960px;
      margin: 24px auto;
      padding: 0 16px;
    }
    .card {
      background: #ffffff;
      border-radius: 10px;
      padding: 20px;
      margin-bottom: 20px;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
      border-left: 5px solid #2e7d32;
    }
    .card h2 {
      color: #1b5e20;
      margin-bottom: 12px;
      font-size: 1.35rem;
    }
    ul {
      padding-left: 20px;
    }
    li {
      margin-bottom: 8px;
    }
    .btn {
      display: inline-block;
      margin-top: 10px;
      padding: 10px 18px;
      background-color: #2e7d32;
      color: #fff;
      text-decoration: none;
      border-radius: 6px;
      font-weight: bold;
    }
    .btn:hover {
      background-color: #1b5e20;
    }
    footer {
      background-color: #1b5e20;
      color: #ffffff;
      text-align: center;
      padding: 16px;
      margin-top: 30px;
      font-size: 0.9rem;
    }
  </style>
</head>
<body>

  <header>
    <h1>🌾 Farmer-Mitra (शेतकरी मित्र)</h1>
    <p>शेतकऱ्यांसाठी उपयुक्त माहिती, योजना आणि मार्गदर्शन एकाच ठिकाणी</p>
  </header>

  <nav>
    <a href="#crops">पिकांची माहिती</a>
    <a href="#schemes">सरकारी योजना</a>
    <a href="#market">बाजार व हवामान</a>
    <a href="#contact">संपर्क</a>
  </nav>

  <div class="container">

    <section id="crops" class="card">
      <h2>🌱 पिकांची माहिती</h2>
      <ul>
        <li><strong>हंगामी पिके:</strong> खरीप, रब्बी आणि उन्हाळी हंगामातील पिकांची लागवड व मशागत.</li>
        <li><strong>खते व पाणी व्यवस्थापन:</strong> माती परीक्षणानुसार संतुलित खत वापर आणि ठिबक सिंचन.</li>
        <li><strong>कीड व रोग नियंत्रण:</strong> एकात्मिक कीड व्यवस्थापन आणि सुरक्षित फवारणी मार्गदर्शक.</li>
      </ul>
    </section>

    <section id="schemes" class="card">
      <h2>🏛️ सरकारी योजना</h2>
      <ul>
        <li><strong>पीएम किसान सन्मान निधी:</strong> पात्र शेतकऱ्यांना आर्थिक सहाय्य योजना.</li>
        <li><strong>पीक विमा योजना:</strong> नैसर्गिक आपत्तीमुळे होणाऱ्या नुकसानीपासून संरक्षण.</li>
        <li><strong>कृषी यांत्रिकीकरण व ठिबक अनुदान:</strong> अवजारे व सिंचन संच खरेदीसाठी अनुदान.</li>
      </ul>
    </section>

    <section id="market" class="card">
      <h2>📈 बाजारभाव व हवामान अंदाज</h2>
      <p>येथे तुम्ही स्थानिक बाजार समितीचे दर आणि हवामानाचा अंदाज अपडेट करू शकता.</p>
      <ul>
        <li><strong>आजचा बाजारभाव:</strong> [येथे पिकाचे नाव आणि दर लिहा]</li>
        <li><strong>हवामान अंदाज:</strong> [येथे तुमच्या भागातील हवामानाची माहिती लिहा]</li>
      </ul>
    </section>

    <section id="contact" class="card">
      <h2>📞 संपर्क</h2>
      <p>तुमच्या सूचना किंवा प्रश्नांसाठी खालील संपर्क तपशील वापरा:</p>
      <ul>
        <li><strong>नाव:</strong> [तुमचे नाव]</li>
        <li><strong>ईमेल:</strong> [तुमचा ईमेल पत्ता]</li>
        <li><strong>मोबाईल:</strong> [तुमचा नंबर]</li>
      </ul>
      <a class="btn" href="mailto:example@email.com">संपर्क साधा</a>
    </section>

  </div>

  <footer>
    <p>© 2026 Farmer-Mitra | सर्व हक्क राखीव</p>
  </footer>

</body>
</html>
