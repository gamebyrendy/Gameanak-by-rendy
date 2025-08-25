<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Ceria Anak Pintar! 🌟</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Fredoka+One:wght@400&family=Nunito:wght@400;600;700;800&display=swap');
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Nunito', sans-serif;
            background: linear-gradient(135deg, #E3F2FD 0%, #FCE4EC 25%, #FFF9C4 50%, #E8F5E8 75%, #F3E5F5 100%);
            min-height: 100vh;
            overflow-x: hidden;
            position: relative;
        }
        
        .game-container {
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 20px;
            position: relative;
        }
        
        .header {
            position: absolute;
            top: 20px;
            left: 50%;
            transform: translateX(-50%);
            text-align: center;
            z-index: 100;
        }
        
        .title {
            font-family: 'Fredoka One', cursive;
            font-size: 2.5rem;
            color: #FF6B9D;
            text-shadow: 3px 3px 0px #FFE5F1;
            margin-bottom: 10px;
        }
        
        .score-container {
            display: flex;
            gap: 20px;
            align-items: center;
        }
        
        .score {
            font-size: 1.2rem;
            font-weight: 700;
            color: #4ECDC4;
            background: white;
            padding: 8px 16px;
            border-radius: 20px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }
        
        .quiz-card {
            background: white;
            border-radius: 25px;
            padding: 40px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            text-align: center;
            max-width: 600px;
            width: 100%;
            margin: 20px;
            position: relative;
            overflow: hidden;
        }
        
        .quiz-card::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: linear-gradient(45deg, transparent, rgba(255,255,255,0.1), transparent);
            transform: rotate(45deg);
            animation: shine 3s infinite;
        }
        
        @keyframes shine {
            0% { transform: translateX(-100%) translateY(-100%) rotate(45deg); }
            50% { transform: translateX(100%) translateY(100%) rotate(45deg); }
            100% { transform: translateX(-100%) translateY(-100%) rotate(45deg); }
        }
        
        .question-number {
            font-size: 1rem;
            font-weight: 600;
            color: #9C27B0;
            margin-bottom: 20px;
            background: #F3E5F5;
            padding: 8px 16px;
            border-radius: 15px;
            display: inline-block;
        }
        
        .question {
            font-size: 2.2rem;
            font-weight: 800;
            color: #2E7D32;
            margin-bottom: 30px;
            line-height: 1.3;
            text-shadow: 1px 1px 2px rgba(0,0,0,0.1);
        }
        
        .options {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin-top: 30px;
        }
        
        .option-btn {
            background: linear-gradient(135deg, #FF6B9D, #FF8A80);
            color: white;
            border: none;
            padding: 20px;
            border-radius: 20px;
            font-size: 1.4rem;
            font-weight: 700;
            font-family: 'Nunito', sans-serif;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 5px 15px rgba(255,107,157,0.3);
            position: relative;
            overflow: hidden;
        }
        
        .option-btn:nth-child(1) {
            background: linear-gradient(135deg, #FF6B9D, #FF8A80);
            box-shadow: 0 5px 15px rgba(255,107,157,0.3);
        }
        
        .option-btn:nth-child(2) {
            background: linear-gradient(135deg, #4ECDC4, #81E6D9);
            box-shadow: 0 5px 15px rgba(78,205,196,0.3);
        }
        
        .option-btn:nth-child(3) {
            background: linear-gradient(135deg, #FFD93D, #FFE066);
            box-shadow: 0 5px 15px rgba(255,217,61,0.3);
        }
        
        .option-btn:nth-child(4) {
            background: linear-gradient(135deg, #A78BFA, #C4B5FD);
            box-shadow: 0 5px 15px rgba(167,139,250,0.3);
        }
        
        .option-btn:hover {
            transform: translateY(-3px) scale(1.05);
            box-shadow: 0 8px 25px rgba(0,0,0,0.2);
        }
        
        .option-btn:active {
            transform: translateY(-1px) scale(1.02);
        }
        
        .option-btn.correct {
            animation: correctAnswer 0.8s ease-out;
        }
        
        .option-btn.wrong {
            animation: wrongAnswer 0.8s ease-out;
        }
        
        @keyframes correctAnswer {
            0% { transform: scale(1); }
            25% { transform: scale(1.1); background: #4CAF50; }
            50% { transform: scale(1.15); }
            100% { transform: scale(1); }
        }
        
        @keyframes wrongAnswer {
            0% { transform: translateX(0); }
            25% { transform: translateX(-10px); background: #F44336; }
            50% { transform: translateX(10px); }
            75% { transform: translateX(-5px); }
            100% { transform: translateX(0); }
        }
        
        .feedback {
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            font-size: 3rem;
            font-weight: 800;
            z-index: 1000;
            pointer-events: none;
        }
        
        .feedback.correct {
            color: #4CAF50;
            animation: correctFeedback 2s ease-out forwards;
        }
        
        .feedback.wrong {
            color: #F44336;
            animation: wrongFeedback 2s ease-out forwards;
        }
        
        @keyframes correctFeedback {
            0% { transform: translate(-50%, -50%) scale(0); opacity: 0; }
            20% { transform: translate(-50%, -50%) scale(1.2); opacity: 1; }
            100% { transform: translate(-50%, -50%) scale(1.5); opacity: 0; }
        }
        
        @keyframes wrongFeedback {
            0% { transform: translate(-50%, -50%) scale(0); opacity: 0; }
            20% { transform: translate(-50%, -50%) scale(1.2); opacity: 1; }
            100% { transform: translate(-50%, -50%) scale(1); opacity: 0; }
        }
        
        .decorations {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1;
        }
        
        .floating-element {
            position: absolute;
            font-size: 2rem;
            animation: float 4s ease-in-out infinite;
            opacity: 0.7;
        }
        
        @keyframes float {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            50% { transform: translateY(-20px) rotate(10deg); }
        }
        
        .confetti-particle {
            position: fixed;
            width: 10px;
            height: 10px;
            pointer-events: none;
            z-index: 1000;
        }
        
        .next-btn {
            background: linear-gradient(135deg, #4CAF50, #66BB6A);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 25px;
            font-size: 1.2rem;
            font-weight: 700;
            font-family: 'Nunito', sans-serif;
            cursor: pointer;
            margin-top: 20px;
            transition: all 0.3s ease;
            box-shadow: 0 5px 15px rgba(76,175,80,0.3);
        }
        
        .next-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 20px rgba(76,175,80,0.4);
        }
        
        .character {
            position: fixed;
            bottom: 20px;
            right: 20px;
            font-size: 4rem;
            animation: bounce 2s ease-in-out infinite;
            z-index: 50;
        }
        
        @keyframes bounce {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-15px); }
        }
        
        @media (max-width: 768px) {
            .title {
                font-size: 2rem;
            }
            .quiz-card {
                padding: 30px 20px;
                margin: 10px;
            }
            .question {
                font-size: 1.8rem;
            }
            .option-btn {
                font-size: 1.2rem;
                padding: 15px;
            }
            .options {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <div class="game-container">
        <!-- Header -->
        <div class="header">
            <h1 class="title">Kuis Ceria Anak Pintar! 🌟</h1>
            <div class="score-container">
                <div class="score">Skor: <span id="scoreValue">0</span> 🏆</div>
                <div class="score">Benar: <span id="correctCount">0</span> ✅</div>
            </div>
        </div>
        
        <!-- Quiz Card -->
        <div class="quiz-card">
            <div class="question-number" id="questionNumber">Pertanyaan 1 dari 10</div>
            <div class="question" id="questionText">Bersiap untuk pertanyaan pertama! 🤔</div>
            <div class="options" id="optionsContainer">
                <!-- Options akan diisi oleh JavaScript -->
            </div>
            <button class="next-btn" id="nextBtn" style="display: none;">Pertanyaan Selanjutnya 🚀</button>
        </div>
        
        <!-- Karakter Lucu -->
        <div class="character" id="character">🦄</div>
        
        <!-- Dekorasi -->
        <div class="decorations" id="decorations"></div>
    </div>

    <script>
        let currentQuestion = 0;
        let score = 0;
        let correctAnswers = 0;
        let answered = false;
        
        const characters = ['🦄', '🐻', '🐱', '🐶', '🐸', '🦊'];
        let currentCharacter = 0;
        
        const questions = [
            {
                type: 'math',
                question: '3 × 4 = ?',
                options: ['12', '10', '14', '16'],
                correct: 0
            },
            {
                type: 'riddle',
                question: 'Aku punya ekor tapi bukan kucing, siapa aku?',
                options: ['🐭 Tikus', '🐟 Ikan', '🐸 Katak', '🐛 Ulat'],
                correct: 0
            },
            {
                type: 'math',
                question: '7 × 2 = ?',
                options: ['12', '14', '16', '18'],
                correct: 1
            },
            {
                type: 'riddle',
                question: 'Aku bisa terbang tapi bukan burung, siapa aku?',
                options: ['🦋 Kupu-kupu', '🐝 Lebah', '🦇 Kelelawar', '✈️ Pesawat'],
                correct: 0
            },
            {
                type: 'math',
                question: '5 × 6 = ?',
                options: ['25', '30', '35', '40'],
                correct: 1
            },
            {
                type: 'riddle',
                question: 'Aku hidup di air tapi bukan ikan, siapa aku?',
                options: ['🐸 Katak', '🦆 Bebek', '🐢 Kura-kura', '🦭 Anjing Laut'],
                correct: 0
            },
            {
                type: 'math',
                question: '8 × 3 = ?',
                options: ['21', '24', '27', '30'],
                correct: 1
            },
            {
                type: 'riddle',
                question: 'Aku punya sayap tapi tidak bisa terbang, siapa aku?',
                options: ['🐧 Penguin', '🦆 Bebek', '🦅 Elang', '🦋 Kupu-kupu'],
                correct: 0
            },
            {
                type: 'math',
                question: '9 × 4 = ?',
                options: ['32', '36', '40', '44'],
                correct: 1
            },
            {
                type: 'riddle',
                question: 'Aku sangat lambat tapi selalu sampai tujuan, siapa aku?',
                options: ['🐌 Siput', '🐢 Kura-kura', '🦥 Kungkang', '🐛 Ulat'],
                correct: 1
            }
        ];
        
        function createDecorations() {
            const decorations = document.getElementById('decorations');
            const elements = ['⭐', '🎈', '🌟', '💖', '🎀', '🌈', '☁️', '🦋'];
            
            for (let i = 0; i < 12; i++) {
                const element = document.createElement('div');
                element.className = 'floating-element';
                element.textContent = elements[Math.floor(Math.random() * elements.length)];
                element.style.left = Math.random() * 100 + '%';
                element.style.top = Math.random() * 100 + '%';
                element.style.animationDelay = Math.random() * 4 + 's';
                element.style.animationDuration = (Math.random() * 2 + 3) + 's';
                decorations.appendChild(element);
            }
        }
        
        function displayQuestion() {
            if (currentQuestion >= questions.length) {
                showFinalScore();
                return;
            }
            
            answered = false;
            const question = questions[currentQuestion];
            
            document.getElementById('questionNumber').textContent = `Pertanyaan ${currentQuestion + 1} dari ${questions.length}`;
            document.getElementById('questionText').textContent = question.question;
            document.getElementById('nextBtn').style.display = 'none';
            
            const optionsContainer = document.getElementById('optionsContainer');
            optionsContainer.innerHTML = '';
            
            question.options.forEach((option, index) => {
                const button = document.createElement('button');
                button.className = 'option-btn';
                button.textContent = option;
                button.onclick = () => selectAnswer(index, button);
                optionsContainer.appendChild(button);
            });
        }
        
        function selectAnswer(selectedIndex, buttonElement) {
            if (answered) return;
            answered = true;
            
            const question = questions[currentQuestion];
            const isCorrect = selectedIndex === question.correct;
            
            // Animasi tombol
            buttonElement.classList.add(isCorrect ? 'correct' : 'wrong');
            
            // Highlight jawaban yang benar
            const buttons = document.querySelectorAll('.option-btn');
            buttons[question.correct].classList.add('correct');
            
            // Disable semua tombol
            buttons.forEach(btn => btn.style.pointerEvents = 'none');
            
            if (isCorrect) {
                score += 10;
                correctAnswers++;
                showFeedback('Benar! 🎉✨', 'correct');
                createConfetti();
                changeCharacter();
            } else {
                showFeedback('Oops! Coba lagi ya! 😅', 'wrong');
            }
            
            updateScore();
            
            setTimeout(() => {
                document.getElementById('nextBtn').style.display = 'block';
            }, 2000);
        }
        
        function showFeedback(message, type) {
            const feedback = document.createElement('div');
            feedback.className = `feedback ${type}`;
            feedback.textContent = message;
            document.body.appendChild(feedback);
            
            setTimeout(() => {
                feedback.remove();
            }, 2000);
        }
        
        function createConfetti() {
            const colors = ['#FF6B9D', '#4ECDC4', '#FFD93D', '#A78BFA', '#FF8A80'];
            
            for (let i = 0; i < 50; i++) {
                const confetti = document.createElement('div');
                confetti.className = 'confetti-particle';
                confetti.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
                confetti.style.left = Math.random() * 100 + 'vw';
                confetti.style.top = '-10px';
                confetti.style.borderRadius = Math.random() > 0.5 ? '50%' : '0';
                
                document.body.appendChild(confetti);
                
                // Animasi jatuh
                const animation = confetti.animate([
                    { transform: 'translateY(-10px) rotate(0deg)', opacity: 1 },
                    { transform: `translateY(100vh) rotate(${Math.random() * 360}deg)`, opacity: 0 }
                ], {
                    duration: Math.random() * 2000 + 1000,
                    easing: 'cubic-bezier(0.25, 0.46, 0.45, 0.94)'
                });
                
                animation.onfinish = () => confetti.remove();
            }
        }
        
        function changeCharacter() {
            currentCharacter = (currentCharacter + 1) % characters.length;
            document.getElementById('character').textContent = characters[currentCharacter];
        }
        
        function updateScore() {
            document.getElementById('scoreValue').textContent = score;
            document.getElementById('correctCount').textContent = correctAnswers;
        }
        
        function nextQuestion() {
            currentQuestion++;
            displayQuestion();
        }
        
        function showFinalScore() {
            const percentage = Math.round((correctAnswers / questions.length) * 100);
            let message = '';
            let emoji = '';
            
            if (percentage >= 80) {
                message = 'Luar Biasa! Kamu sangat pintar! 🌟';
                emoji = '🏆';
            } else if (percentage >= 60) {
                message = 'Bagus sekali! Terus belajar ya! 👏';
                emoji = '🎉';
            } else {
                message = 'Tetap semangat! Kamu pasti bisa lebih baik! 💪';
                emoji = '🌈';
            }
            
            document.getElementById('questionText').innerHTML = `
                <div style="font-size: 3rem; margin-bottom: 20px;">${emoji}</div>
                <div style="font-size: 1.8rem; margin-bottom: 20px;">${message}</div>
                <div style="font-size: 1.4rem; color: #666;">
                    Skor Akhir: ${score} poin<br>
                    Jawaban Benar: ${correctAnswers} dari ${questions.length}<br>
                    Persentase: ${percentage}%
                </div>
            `;
            
            document.getElementById('optionsContainer').innerHTML = `
                <button class="option-btn" onclick="restartGame()" style="grid-column: 1 / -1;">
                    Main Lagi! 🎮
                </button>
            `;
            
            document.getElementById('nextBtn').style.display = 'none';
            createConfetti();
        }
        
        function restartGame() {
            currentQuestion = 0;
            score = 0;
            correctAnswers = 0;
            answered = false;
            updateScore();
            displayQuestion();
        }
        
        // Event listeners
        document.getElementById('nextBtn').onclick = nextQuestion;
        
        // Inisialisasi game
        createDecorations();
        displayQuestion();
        
        // Animasi karakter saat diklik
        document.getElementById('character').onclick = function() {
            this.style.transform = 'scale(1.2)';
            setTimeout(() => {
                this.style.transform = 'scale(1)';
            }, 200);
        };
    </script>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'974c5beab44cb403',t:'MTc1NjEzODIyMS4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>

