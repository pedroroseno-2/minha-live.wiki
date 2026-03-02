<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <style>
        /* RESET TOTAL */
        * { margin: 0; padding: 0; box-sizing: border-box; }

        /* FORÇAR TRANSPARÊNCIA ABSOLUTA */
        html, body {
            width: 1920px;
            height: 1080px;
            background-color: rgba(0, 0, 0, 0) !important; /* Transparência real */
            background: none !important;
            overflow: hidden;
            font-family: 'Segoe UI', Arial, sans-serif;
        }

        .right-panel {
            position: absolute;
            right: 30px;
            top: 50%;
            transform: translateY(-50%);
            display: flex;
            flex-direction: column;
            gap: 15px;
            width: 500px;
        }

        .time-container {
            background: #ff8c00;
            padding: 30px;
            border-radius: 30px 30px 30px 0;
            border: 4px solid white;
            text-align: center;
            box-shadow: 0 10px 20px rgba(0,0,0,0.5);
        }

        .clock { font-size: 80px; font-weight: 800; color: white; line-height: 1; }
        .day { font-size: 30px; font-weight: 700; color: white; text-transform: uppercase; margin: 5px 0; }
        .date { font-size: 25px; color: white; }

        .qrcode-container {
            background: rgba(0, 0, 0, 0.7); 
            padding: 20px;
            border-radius: 30px 30px 0 30px;
            border: 4px solid white;
            text-align: center;
        }

        .qrcode-image {
            width: 100%;
            max-width: 400px;
            background: white;
            padding: 10px;
            border-radius: 20px;
            margin-bottom: 10px;
        }

        .pix-message {
            font-size: 22px;
            font-weight: bold;
            color: white;
            background: #ff8c00;
            padding: 10px;
            border-radius: 50px;
        }
    </style>
</head>
<body>
    <div class="right-panel">
        <div class="time-container">
            <div class="clock" id="live-clock">00:00:00</div>
            <div class="day" id="live-day">---</div>
            <div class="date" id="live-date">---/---/---</div>
        </div>
        <div class="qrcode-container">
            <img src="https://i.postimg.cc/xjs5J2qV/Qrcode-livepix.png" class="qrcode-image">
            <div class="pix-message">Mande seu pix com uma mensagem</div>
        </div>
    </div>

    <script>
        function update() {
            const now = new Date();
            document.getElementById('live-clock').textContent = now.toLocaleTimeString('pt-BR');
            document.getElementById('live-day').textContent = now.toLocaleDateString('pt-BR', {weekday: 'long'}).toUpperCase();
            document.getElementById('live-date').textContent = now.toLocaleDateString('pt-BR');
        }
        setInterval(update, 1000);
        update();
    </script>
</body>
</html>
