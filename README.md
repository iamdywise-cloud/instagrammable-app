# instagrammable-app
U
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>InstaGrammable1Bot</title>
  <script src="https://telegram.org/js/telegram-web-app.js"></script>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #0f172a;
      color: #f8fafc;
      margin: 0;
      padding: 24px;
    }
    .card {
      max-width: 440px;
      margin: 0 auto;
      background: #1e293b;
      border-radius: 14px;
      padding: 20px;
    }
    h1 {
      font-size: 20px;
      margin-top: 0;
    }
    p {
      color: #cbd5e1;
      font-size: 14px;
      line-height: 1.5;
    }
    input {
      width: 100%;
      box-sizing: border-box;
      padding: 12px;
      margin: 12px 0;
      border-radius: 8px;
      border: 1px solid #334155;
      background: #0f172a;
      color: #fff;
      font-size: 14px;
    }
    button {
      width: 100%;
      padding: 12px;
      border: none;
      border-radius: 8px;
      background: #2563eb;
      color: #fff;
      font-size: 15px;
      font-weight: bold;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <div class="card">
    <h1>InstaGrammable1Bot</h1>
    <p>Paste a public Instagram Reel, photo post, or carousel URL below to send it to the bot.</p>
    <input id="igUrl" type="url" placeholder="https://www.instagram.com/reel/..." />
    <button onclick="sendToBot()">Send Link to Bot</button>
  </div>

  <script>
    const tg = window.Telegram && window.Telegram.WebApp;
    if (tg) {
      tg.ready();
      tg.expand();
    }

    function sendToBot() {
      const url = document.getElementById("igUrl").value.trim();
      if (!url) {
        alert("Please enter an Instagram URL.");
        return;
      }
      if (tg && tg.sendData) {
        tg.sendData(url);
      } else {
        alert("Open this page inside Telegram to send directly to the bot.");
      }
    }
  </script>
</body>
</html>
