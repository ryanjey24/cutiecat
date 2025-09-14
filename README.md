<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday Joannie! 🐱</title>
    <link href="https://fonts.googleapis.com/css2?family=Indie+Flower&family=Comic+Neue:wght@400;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Comic Neue', cursive;
            background: linear-gradient(to bottom, #ffcce6, #ff99cc);
            color: #663366;
            min-height: 100vh;
            overflow-x: hidden;
            text-align: center;
            padding: 20px;
        }
        
        .container {
            max-width: 1000px;
            margin: 0 auto;
            position: relative;
        }
        
        h1, h2, h3 {
            font-family: 'Indie Flower', cursive;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.2);
        }
        
        header {
            padding: 30px 20px;
            position: relative;
        }
        
        .title {
            font-size: 3.5rem;
            margin-bottom: 10px;
            color: #d64c7f;
            animation: bounce 2s infinite;
        }
        
        .subtitle {
            font-size: 2rem;
            margin-bottom: 30px;
            color: #663366;
        }
        
        .cake-container {
            margin: 30px auto;
            width: 200px;
            height: 200px;
            position: relative;
            cursor: pointer;
        }
        
        .cake {
            width: 100%;
            height: 100%;
            background: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100"><rect x="20" y="50" width="60" height="30" fill="%23f9c7d1" rx="5"/><rect x="25" y="30" width="50" height="20" fill="%23f9c7d1" rx="5"/><path d="M30 30 L70 30 L65 20 L35 20 Z" fill="%23ff85a2"/><circle cx="50" cy="20" r="5" fill="%23ffd700"/><circle cx="35" cy="25" r="2" fill="%23ff4081"/><circle cx="65" cy="25" r="2" fill="%23ff4081"/><circle cx="50" cy="35" r="2" fill="%23ff4081"/></svg>') no-repeat center center;
            background-size: contain;
            transition: transform 0.3s;
        }
        
        .cake:hover {
            transform: scale(1.1);
        }
        
        .message {
            background: rgba(255, 255, 255, 0.8);
            border-radius: 20px;
            padding: 30px;
            margin: 30px 0;
            box-shadow: 0 8px 16px rgba(0, 0, 0, 0.1);
            position: relative;
            overflow: hidden;
        }
        
        .message:before {
            content: '"';
            font-size: 80px;
            position: absolute;
            top: 10px;
            left: 20px;
            color: rgba(255, 153, 204, 0.3);
        }
        
        .message p {
            font-size: 1.5rem;
            line-height: 1.6;
            margin-bottom: 20px;
            text-align: left;
        }
        
        .signature {
            text-align: right;
            font-style: italic;
            font-weight: bold;
            font-size: 1.8rem;
            color: #d64c7f;
        }
        
        .cats {
            display: flex;
            justify-content: space-around;
            flex-wrap: wrap;
            margin: 40px 0;
        }
        
        .cat {
            width: 150px;
            height: 150px;
            margin: 15px;
            background: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100"><circle cx="50" cy="50" r="45" fill="%23ffcc99"/><circle cx="35" cy="40" r="10" fill="%23fff"/><circle cx="65" cy="40" r="10" fill="%23fff"/><circle cx="38" cy="40" r="5" fill="%23333"/><circle cx="62" cy="40" r="5" fill="%23333"/><path d="M50 60 Q60 70 70 60 Q67 65 50 65 Q33 65 30 60 Q40 70 50 60Z" fill="%23ff6699"/><path d="M25 30 Q20 25 15 30 Q18 28 25 28 Q28 25 30 30 Q28 28 25 30Z" fill="%23ffcc99"/><path d="M75 30 Q80 25 85 30 Q82 28 75 28 Q72 25 70 30 Q72 28 75 30Z" fill="%23ffcc99"/></svg>') no-repeat center center;
            background-size: contain;
            transition: all 0.3s;
            cursor: pointer;
        }
        
        .cat:hover {
            transform: rotate(10deg) scale(1.1);
        }
        
        .hearts {
            position: absolute;
            width: 100%;
            height: 100%;
            top: 0;
            left: 0;
            pointer-events: none;
        }
        
        .heart {
            position: absolute;
            font-size: 20px;
            color: #ff4081;
            opacity: 0;
            animation: float 5s ease-in-out infinite;
        }
        
        .footer {
            margin-top: 50px;
            padding: 20px;
            font-size: 1.2rem;
            color: #663366;
        }
        
        .interactive-btn {
            background: #ff6699;
            color: white;
            border: none;
            padding: 15px 30px;
            font-size: 1.2rem;
            border-radius: 30px;
            cursor: pointer;
            margin: 20px 0;
            transition: all 0.3s;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
        }
        
        .interactive-btn:hover {
            background: #ff3377;
            transform: translateY(-3px);
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.3);
        }
        
        .balloon {
            position: absolute;
            width: 50px;
            height: 60px;
            background: #ff4d88;
            border-radius: 50%;
            animation: floatUp 15s infinite;
            box-shadow: 0 5px 10px rgba(0, 0, 0, 0.1);
        }
        
        .balloon:before {
            content: "";
            position: absolute;
            bottom: -15px;
            left: 50%;
            width: 2px;
            height: 15px;
            background: #ffccdd;
            transform: translateX(-50%);
        }
        
        /* Animations */
        @keyframes bounce {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-15px); }
        }
        
        @keyframes float {
            0% { transform: translateY(0) rotate(0deg); opacity: 0; }
            50% { opacity: 1; }
            100% { transform: translateY(-100px) rotate(20deg); opacity: 0; }
        }
        
        @keyframes floatUp {
            0% { transform: translateY(100vh); }
            100% { transform: translateY(-100px); }
        }
        
        @keyframes meow {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.1); }
        }
        
        /* Responsive design */
        @media (max-width: 768px) {
            .title { font-size: 2.5rem; }
            .subtitle { font-size: 1.5rem; }
            .message p { font-size: 1.2rem; }
            .cat { width: 100px; height: 100px; }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1 class="title">Happy Birthday Joannie! 🎉</h1>
            <h2 class="subtitle">To My Dearest BabyCat 🐱</h2>
        </header>
        
        <div class="cake-container">
            <div class="cake" id="cake"></div>
        </div>
        
        <button class="interactive-btn" id="surpriseBtn">Click for a Surprise!</button>
        
        <div class="message">
            <p>My dearest BabyCat,</p>
            <p>On this special day, I want to remind you how incredibly wonderful you are. Your smile brightens my day, your laughter is my favorite melody, and your love means everything to me.</p>
            <p>Just like a curious kitten exploring the world, you approach life with wonder and joy. Your playful spirit and loving heart make every day with you an adventure.</p>
            <p>May your birthday be filled with happiness, cuddles, and all the things that bring you joy. You deserve the world and more!</p>
            <p class="signature">Forever yours,<br>Your Secret Admirer</p>
        </div>
        
        <div class="cats">
            <div class="cat" id="cat1"></div>
            <div class="cat" id="cat2"></div>
            <div class="cat" id="cat3"></div>
        </div>
        
        <button class="interactive-btn" id="heartBtn">Send Love to BabyCat! 💖</button>
        
        <div class="hearts" id="hearts"></div>
        <div id="balloons"></div>
        
        <div class="footer">
            <p>Made with love for Joannie's Birthday - September 15th</p>
            <p>© 2023 - Your BabyCat's Secret Admirer</p>
        </div>
    </div>

    <script>
        // Create balloons
        function createBalloons() {
            const balloonsContainer = document.getElementById('balloons');
            const colors = ['#ff4d88', '#4d94ff', '#ffcc00', '#66ff66', '#bf80ff'];
            
            for (let i = 0; i < 15; i++) {
                const balloon = document.createElement('div');
                balloon.className = 'balloon';
                balloon.style.left = Math.random() * 100 + '%';
                balloon.style.animationDelay = Math.random() * 10 + 's';
                balloon.style.animationDuration = (10 + Math.random() * 10) + 's';
                balloon.style.background = colors[Math.floor(Math.random() * colors.length)];
                balloonsContainer.appendChild(balloon);
            }
        }
        
        // Cake interaction
        document.getElementById('cake').addEventListener('click', function() {
            this.style.animation = 'meow 0.5s';
            setTimeout(() => {
                this.style.animation = '';
            }, 500);
            
            // Create floating text
            const floatingText = document.createElement('div');
            floatingText.textContent = 'Make a wish!';
            floatingText.style.position = 'absolute';
            floatingText.style.color = '#ff4081';
            floatingText.style.fontWeight = 'bold';
            floatingText.style.fontSize = '1.5rem';
            floatingText.style.top = '50%';
            floatingText.style.left = '50%';
            floatingText.style.transform = 'translate(-50%, -50%)';
            floatingText.style.animation = 'float 3s forwards';
            document.querySelector('.cake-container').appendChild(floatingText);
            
            setTimeout(() => {
                floatingText.remove();
            }, 3000);
        });
        
        // Surprise button
        document.getElementById('surpriseBtn').addEventListener('click', function() {
            this.textContent = 'Meow! 🐾';
            this.style.background = '#ff3377';
            
            // Create cat emojis
            for (let i = 0; i < 20; i++) {
                const cat = document.createElement('div');
                cat.innerHTML = '🐱';
                cat.style.position = 'absolute';
                cat.style.fontSize = '2rem';
                cat.style.left = Math.random() * 100 + '%';
                cat.style.animation = `float ${3 + Math.random() * 2}s forwards`;
                document.body.appendChild(cat);
                
                setTimeout(() => {
                    cat.remove();
                }, 5000);
            }
            
            setTimeout(() => {
                this.textContent = 'Click for a Surprise!';
                this.style.background = '#ff6699';
            }, 3000);
        });
        
        // Heart button
        document.getElementById('heartBtn').addEventListener('click', function() {
            const heartsContainer = document.getElementById('hearts');
            
            for (let i = 0; i < 20; i++) {
                const heart = document.createElement('div');
                heart.className = 'heart';
                heart.innerHTML = '💖';
                heart.style.left = Math.random() * 100 + '%';
                heart.style.animationDelay = Math.random() * 2 + 's';
                heartsContainer.appendChild(heart);
                
                setTimeout(() => {
                    heart.remove();
                }, 5000);
            }
        });
        
        // Cat interactions
        const cats = document.querySelectorAll('.cat');
        cats.forEach(cat => {
            cat.addEventListener('click', function() {
                this.style.animation = 'meow 0.5s';
                setTimeout(() => {
                    this.style.animation = '';
                }, 500);
                
                // Create meow text
                const meowText = document.createElement('div');
                meowText.textContent = 'Meow!';
                meowText.style.position = 'absolute';
                meowText.style.color = '#ff4081';
                meowText.style.fontWeight = 'bold';
                meowText.style.fontSize = '1.5rem';
                meowText.style.top = (this.getBoundingClientRect().top - 30) + 'px';
                meowText.style.left = this.getBoundingClientRect().left + 'px';
                meowText.style.animation = 'float 3s forwards';
                document.body.appendChild(meowText);
                
                setTimeout(() => {
                    meowText.remove();
                }, 3000);
            });
        });
        
        // Initialize the page
        window.addEventListener('load', function() {
            createBalloons();
        });
    </script>
</body>
</html>
