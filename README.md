# Valentine-proposal
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Will You Be My Valentine?</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            min-height: 100vh;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            display: flex;
            justify-content: center;
            align-items: center;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            overflow: hidden;
        }

        .container {
            text-align: center;
            background: rgba(255, 255, 255, 0.95);
            padding: 60px 40px;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
            max-width: 600px;
            animation: slideIn 0.8s ease-out;
        }

        @keyframes slideIn {
            from {
                opacity: 0;
                transform: translateY(-30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .heart-icon {
            font-size: 60px;
            animation: heartBeat 1.5s infinite;
            margin-bottom: 20px;
            display: block;
        }

        @keyframes heartBeat {
            0%, 100% { transform: scale(1); }
            25% { transform: scale(1.1); }
            50% { transform: scale(1); }
        }

        h1 {
            color: #d32f2f;
            font-size: 2.5em;
            margin: 20px 0;
            line-height: 1.3;
            font-weight: 700;
        }

        .message {
            color: #666;
            font-size: 1.1em;
            margin: 30px 0;
            line-height: 1.6;
        }

        .buttons {
            margin-top: 40px;
            display: flex;
            gap: 20px;
            justify-content: center;
            flex-wrap: wrap;
        }

        button {
            padding: 15px 40px;
            font-size: 1.2em;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.3s ease;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .yes-btn {
            background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            color: white;
            min-width: 150px;
        }

        .yes-btn:hover {
            transform: scale(1.1);
            box-shadow: 0 10px 30px rgba(245, 87, 108, 0.4);
        }

        .no-btn {
            background: #e0e0e0;
            color: #333;
            min-width: 150px;
        }

        .no-btn:hover {
            background: #ccc;
            transform: translateX(10px);
        }

        .celebration {
            display: none;
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            z-index: 1000;
            text-align: center;
        }

        .celebration h2 {
            font-size: 3em;
            color: #f5576c;
            animation: popIn 0.6s ease-out;
            margin-bottom: 20px;
        }

        @keyframes popIn {
            0% {
                opacity: 0;
                transform: scale(0.5);
            }
            100% {
                opacity: 1;
                transform: scale(1);
            }
        }

        .confetti {
            position: fixed;
            width: 10px;
            height: 10px;
            background: #f5576c;
            pointer-events: none;
        }

        /* Floating hearts */
        .floating-heart {
            position: fixed;
            font-size: 2em;
            pointer-events: none;
            animation: float 3s ease-in forwards;
        }

        @keyframes float {
            0% {
                opacity: 1;
                transform: translateY(0) translateX(0) scale(1);
            }
            100% {
                opacity: 0;
                transform: translateY(-100px) translateX(20px) scale(0.5);
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <span class="heart-icon">❤️</span>
        <h1>I didn't give a rose but gave you heart</h1>
        <p class="message">Will you be my Valentine?</p>
        <div class="buttons">
            <button class="yes-btn" onclick="handleYes()">Yes ❤️</button>
            <button class="no-btn" onclick="handleNo()">No</button>
        </div>
    </div>

    <div class="celebration" id="celebration">
        <h2>🎉 YES! 🎉</h2>
        <p style="font-size: 1.5em;">You've made me the happiest person! 💕</p>
    </div>

    <script>
        function createConfetti() {
            for (let i = 0; i < 50; i++) {
                setTimeout(() => {
                    const confetti = document.createElement('div');
                    confetti.className = 'confetti';
                    confetti.style.left = Math.random() * window.innerWidth + 'px';
                    confetti.style.top = '-10px';
                    confetti.style.background = ['#f5576c', '#f093fb', '#feca57', '#48dbfb'][Math.floor(Math.random() * 4)];
                    document.body.appendChild(confetti);
                    
                    confetti.style.animation = `float ${2 + Math.random() * 1}s ease-in forwards`;
                    
                    setTimeout(() => confetti.remove(), 3000);
                }, i * 30);
            }
        }

        function createFloatingHearts() {
            const hearts = ['❤️', '💕', '💖', '💗'];
            for (let i = 0; i < 15; i++) {
                setTimeout(() => {
                    const heart = document.createElement('div');
                    heart.className = 'floating-heart';
                    heart.textContent = hearts[Math.floor(Math.random() * hearts.length)];
                    heart.style.left = Math.random() * window.innerWidth + 'px';
                    heart.style.top = window.innerHeight + 'px';
                    document.body.appendChild(heart);
                    
                    setTimeout(() => heart.remove(), 3000);
                }, i * 100);
            }
        }

        function handleYes() {
            document.querySelector('.container').style.display = 'none';
            document.getElementById('celebration').style.display = 'block';
            createConfetti();
            createFloatingHearts();
        }

        function handleNo() {
            const noBtn = document.querySelector('.no-btn');
            const randomX = (Math.random() - 0.5) * 200;
            const randomY = (Math.random() - 0.5) * 200;
            noBtn.style.transform = `translate(${randomX}px, ${randomY}px)`;
        }
    </script>
</body>
</html>
