<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday, Best Friend!</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #ffeaa7;
            color: #2d3436;
            text-align: center;
            padding: 50px;
            margin: 0;
            overflow-x: hidden;
            position: relative;
        }
        h1 {
            color: #e17055;
            font-size: 3em;
        }
        p {
            font-size: 1.5em;
            margin: 20px;
        }
        .signature {
            font-style: italic;
            color: #00b894;
        }
        .balloon {
            font-size: 4em;
            animation: float 3s ease-in-out infinite;
        }
        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-20px); }
        }
        /* Confetti Styles */
        #confetti-container {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: -1;
        }
        .confetti {
            position: absolute;
            font-size: 2em;
            pointer-events: none;
            animation: fall linear forwards;
            transform-origin: center;
        }
        @keyframes fall {
            to {
                transform: translateY(100vh) rotate(360deg);
            }
        }
        /* Game Styles */
        #game-section {
            position: relative;
            transition: all 0.5s ease-out;
        }
        #loading-screen {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: #ffeaa7;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            z-index: 10;
            transition: opacity 0.5s ease-out;
        }
        .loader {
            border: 8px solid #f3f3f3;
            border-top: 8px solid #e17055;
            border-radius: 50%;
            width: 60px;
            height: 60px;
            animation: spin 1s linear infinite;
        }
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
        #game-container {
            margin: 50px auto;
            display: none;
            grid-template-columns: repeat(4, 80px);
            grid-gap: 10px;
            justify-content: center;
            max-width: 400px;
        }
        .card {
            width: 80px;
            height: 80px;
            background: #fff;
            border: 2px solid #e17055;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2em;
            cursor: pointer;
            transition: transform 0.6s;
            transform-style: preserve-3d;
            position: relative;
        }
        .front, .back {
            position: absolute;
            width: 100%;
            height: 100%;
            backface-visibility: hidden;
            border-radius: 8px;
        }
        .back {
            background: #fff;
        }
        .front {
            background: #fff;
            transform: rotateY(180deg);
        }
        .card.flipped {
            transform: rotateY(180deg);
        }
        .card.matched {
            background: #00b894;
            cursor: default;
        }
        .move-counter {
            font-size: 1.2em;
            margin: 10px;
        }
        #restart-game {
            background: #e17055;
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            display: block;
            margin: 20px auto;
        }
        /* Enhanced Heart Button */
        .heart-btn {
            position: relative;
            display: inline-block;
            width: 50px;
            height: 45px;
            margin: 20px;
            cursor: pointer;
            transition: transform 0.3s ease;
            animation: pulse 2s infinite;
        }
        .heart-btn:hover {
            animation: none;
            transform: scale(1.1);
        }
        .heart-btn:active {
            transform: scale(1.2);
        }
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }
        .heart-btn:before,
        .heart-btn:after {
            content: "";
            background-color: #e17055;
            border-radius: 50% 50% 0 0;
            height: 40px;
            position: absolute;
            width: 25px;
            transform: rotate(-45deg);
            transform-origin: 0 100%;
            left: 25px;
            top: 0;
            transition: background-color 0.3s ease;
        }
        .heart-btn:after {
            left: 0;
            transform: rotate(45deg);
            transform-origin: 100% 100%;
        }
        .heart-btn:hover:before,
        .heart-btn:hover:after {
            background-color: #ff6b6b;
        }
        .heart-btn span {
            position: absolute;
            top: 10px;
            left: 10px;
            width: 30px;
            height: 30px;
            background: #e17055;
            transform: rotate(-45deg);
            z-index: 1;
            border-radius: 50% 0 50% 0;
        }
        .heart-btn:hover span {
            background: #ff6b6b;
        }
        #play-next {
            display: none;
            text-align: center;
        }
        #play-next p {
            margin-top: 10px;
            font-size: 1em;
        }
        /* Messages Styles */
        #messages-section {
            margin: 50px auto;
            max-width: 600px;
            text-align: left;
            background: rgba(255, 255, 255, 0.8);
            padding: 20px;
            border-radius: 15px;
            border: 2px solid #00b894;
            display: none;
            transform: scale(0.9);
            transition: transform 0.5s ease, opacity 0.5s ease;
            opacity: 0;
        }
        #messages-section.revealed {
            transform: scale(1);
            opacity: 1;
            animation: fadeIn 1s ease-in;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        #messages-section h2 {
            color: #e17055;
            text-align: center;
            margin-bottom: 20px;
        }
        #messages-section ol {
            font-size: 1.1em;
            line-height: 1.5;
            padding-left: 20px;
        }
        .message-line {
            margin: 10px 0;
            padding: 8px;
            background: rgba(255, 234, 167, 0.3);
            border-left: 4px solid #00b894;
            border-radius: 5px;
            opacity: 0;
            overflow: hidden;
            border-right: 2px solid transparent;
        }
        .message-line.typing {
            border-right: 2px solid #000;
            animation: blink 1s infinite;
        }
        @keyframes blink {
            0%, 50% { border-color: transparent; }
            51%, 100% { border-color: #000; }
        }
        /* Fireworks Canvas */
        #fireworks-canvas {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 100;
            display: none;
        }
        audio { display: none; }
    </style>
</head>
<body>
    <audio id="bgMusic" loop>
        <source src="happy-birthday.mp3" type="audio/mpeg">
        Your browser does not support the audio element.
    </audio>
    <canvas id="fireworks-canvas"></canvas>
    <div id="confetti-container"></div>
    <div id="birthdayCard">
        <h1>Happy Birthday, PW dude! 🎂</h1>
        <p class="balloon">🎈</p>
        <p>Do you know👀 that you are such a friend in my life 💌that I will never forget you till my last breath.....🧿🫁</p>
        <p>Thank you for being such a great friend...💓May your birthday be as amazing as you... 💙</p>
        <p>Once again.....😁 Happy birthday to a truly wonderful friend......❤️</p>

        <!-- Memory Game with Loading -->
        <div id="game-section">
            <div id="loading-screen">
                <div class="loader"></div>
                <p>Loading the fun game...</p>
            </div>
            <h2>Match the Birthday Icons!</h2>
            <p class="move-counter">Moves: <span id="moves">0</span></p>
            <div id="game-container"></div>
            <button id="restart-game">Restart Game</button>
            <p>Match all pairs to unlock more confetti!</p>
            <div id="play-next" class="heart-btn">
                <span></span>
                <p>Click heart to continue 💖</p>
            </div>
        </div>

        <!-- Birthday Messages -->
        <div id="messages-section">
            <h2>16 Reasons You're the Best Friend Ever 💖</h2>
            <ol id="message-list">
                <li class="message-line">You’re not just my friend, you’re my world....🌍❤️</li>
                <li class="message-line">You make every dull day shine bright....✨</li>
                <li class="message-line">Our bond is built on laughter and trust.....🌸</li>
                <li class="message-line">You know my silence better than my words....🧿</li>
                <li class="message-line">With you, every memory feels golden....👀</li>
                <li class="message-line">You’re my crime partner and peace of mind...☘️</li>
                <li class="message-line">Sometimes annoying, but always worth it!!!😄</li>
                <li class="message-line">No one can replace the place you hold....🫀</li>
                <li class="message-line">You make friendship feel like magic.....💓</li>
                <li class="message-line">From jokes to tears, we’ve shared it all...😁😍</li>
                <li class="message-line">You turn small moments into big smiles...☺️</li>
                <li class="message-line">Life’s better, louder, happier with you....🫸😻</li>
                <li class="message-line">Never change, even when we grow old...🙂‍↕️</li>
                <li class="message-line">You’re my best friend, my forever constant...💌</li>
                <li class="message-line">I’m so lucky to have you, bandariya..😅</li>
                <li class="message-line">Wishing you endless joy, love, and cake today!..🎂🥹</li>
            </ol>
            <button id="next-line" style="display:none;">Next 💕</button>
        </div>
    </div>

    <script>
        // Confetti Animation
        const confettiContainer = document.querySelector('#confetti-container');
        const showConfetti = () => {
            const confetti = document.createElement('div');
            const emojis = ['🎉', '🎊', '✨', '🎈', '🎁', '💖'];
            confetti.textContent = emojis[Math.floor(Math.random() * emojis.length)];
            confetti.classList.add('confetti');
            confetti.style.left = Math.random() * innerWidth + 'px';
            confetti.style.top = '-10px';
            confetti.style.animationDuration = (Math.random() * 3 + 2) + 's';
            confetti.style.fontSize = (Math.random() * 1 + 1) + 'em';
            confettiContainer.appendChild(confetti);
            setTimeout(() => { confetti.remove(); }, 5000);
        };
        setInterval(() => { showConfetti(); }, 300);

        // Music Playback
        let audio = document.getElementById('bgMusic');
        const playMusic = () => {
            audio.play().catch(e => console.log('Autoplay prevented'));
            document.removeEventListener('click', playMusic);
            document.removeEventListener('touchstart', playMusic);
        };
        document.addEventListener('click', playMusic);
        document.addEventListener('touchstart', playMusic);

        // Loading Screen
        const loadingScreen = document.getElementById('loading-screen');
        const gameContainer = document.getElementById('game-container');
        setTimeout(() => {
            loadingScreen.style.opacity = '0';
            setTimeout(() => {
                loadingScreen.style.display = 'none';
                gameContainer.style.display = 'grid';
                createBoard();
            }, 500);
        }, 2000);

        // Memory Game Logic
        const cards = ['🎂', '🎂', '🎉', '🎉', '🎈', '🎈', '🎁', '🎁'];
        let hasFlippedCard = false;
        let lockBoard = false;
        let firstCard, secondCard;
        let moves = 0;
        const movesEl = document.getElementById('moves');
        const playNext = document.getElementById('play-next');
        const gameSection = document.getElementById('game-section');
        const messagesSection = document.getElementById('messages-section');

        function shuffle(array) {
            for (let i = array.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [array[i], array[j]] = [array[j], array[i]];
            }
        }

        function createBoard() {
            shuffle(cards);
            gameContainer.innerHTML = '';
            cards.forEach((emoji) => {
                const cardEl = document.createElement('div');
                cardEl.classList.add('card');
                cardEl.dataset.emoji = emoji;
                cardEl.innerHTML = `<div class="back"></div><div class="front">${emoji}</div>`;
                cardEl.addEventListener('click', flipCard);
                gameContainer.appendChild(cardEl);
            });
            moves = 0;
            movesEl.textContent = moves;
        }

        function flipCard() {
            if (lockBoard) return;
            if (this === firstCard) return;
            this.classList.add('flipped');
            if (!hasFlippedCard) {
                hasFlippedCard = true;
                firstCard = this;
                return;
            }
            secondCard = this;
            moves++;
            movesEl.textContent = moves;
            checkForMatch();
        }

        function checkForMatch() {
            let isMatch = firstCard.dataset.emoji === secondCard.dataset.emoji;
            isMatch ? disableCards() : unflipCards();
            if (isMatch) {
                for (let i = 0; i < 10; i++) showConfetti();
                firstCard.classList.add('matched');
                secondCard.classList.add('matched');
                if (document.querySelectorAll('.matched').length === cards.length) {
                    alert('You won! Great memory, bestie!');
                    playNext.style.display = 'block';
                }
            }
        }

        function disableCards() {
            lockBoard = true;
            setTimeout(() => {
                firstCard.removeEventListener('click', flipCard);
                secondCard.removeEventListener('click', flipCard);
                resetBoard();
            }, 1500);
        }

        function unflipCards() {
            lockBoard = true;
            setTimeout(() => {
                firstCard.classList.remove('flipped');
                secondCard.classList.remove('flipped');
                resetBoard();
            }, 1000);
        }

        function resetBoard() {
            [hasFlippedCard, lockBoard] = [false, false];
            [firstCard, secondCard] = [null, null];
        }

        document.getElementById('restart-game').addEventListener('click', createBoard);

        // Heart Click to Reveal Messages
        playNext.addEventListener('click', () => {
            // Burst confetti on click
            for (let i = 0; i < 15; i++) {
                setTimeout(showConfetti, i * 50);
            }
            gameSection.style.display = 'none';
            messagesSection.style.display = 'block';
            messagesSection.classList.add('revealed');
            // Start first line typing
            typeNextLine(0);
        });

        // Typewriter Effect for Messages
        const messageLines = document.querySelectorAll('.message-line');
        const nextBtn = document.getElementById('next-line');
        let currentLineIndex = 0;
        let charIndex = 0;
        let typingInterval;

        function typeNextLine(lineIdx) {
            if (lineIdx >= messageLines.length) {
                fireworks();
                return;
            }
            const line = messageLines[lineIdx];
            const text = line.innerHTML; // Preserve emojis
            line.innerHTML = '';
            charIndex = 0;
            line.classList.add('typing');
            typingInterval = setInterval(() => {
                if (charIndex < text.length) {
                    line.innerHTML += text.charAt(charIndex);
                    charIndex++;
                } else {
                    clearInterval(typingInterval);
                    line.classList.remove('typing');
                    line.style.opacity = '1';
                    currentLineIndex = lineIdx + 1;
                    if (currentLineIndex < messageLines.length) {
                        nextBtn.style.display = 'block';
                    }
                }
            }, 100);
        }

        nextBtn.addEventListener('click', () => {
            nextBtn.style.display = 'none';
            typeNextLine(currentLineIndex);
        });

        // Fireworks Finale
        const canvas = document.getElementById('fireworks-canvas');
        const ctx = canvas.getContext('2d');
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;
        let particles = [];

        function fireworks() {
            canvas.style.display = 'block';
            const colors = ['#ff0000', '#ff8000', '#ffff00', '#80ff00', '#00ff00', '#00ff80', '#00ffff', '#0080ff', '#0000ff', '#8000ff', '#ff00ff', '#ff0080'];
            const centerX = canvas.width / 2;
            const centerY = canvas.height / 2;
            for (let i = 0; i < 50; i++) {
                particles.push({
                    x: centerX,
                    y: centerY,
                    vx: (Math.random() - 0.5) * 10,
                    vy: (Math.random() - 0.5) * 10,
                    color: colors[Math.floor(Math.random() * colors.length)],
                    life: 100,
                    decay: Math.random() * 2 + 1
                });
            }
            animateFireworks();
        }

        function animateFireworks() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            particles.forEach((p, index) => {
                ctx.beginPath();
                ctx.arc(p.x, p.y, 3, 0, Math.PI * 2);
                ctx.fillStyle = p.color;
                ctx.fill();
                p.x += p.vx;
                p.y += p.vy;
                p.vy += 0.1; // gravity
                p.life -= p.decay;
                if (p.life <= 0) {
                    particles.splice(index, 1);
                }
            });
            if (particles.length > 0) {
                requestAnimationFrame(animateFireworks);
            } else {
                canvas.style.display = 'none';
            }
        }

        createBoard();
    </script>
</body>
</html>
