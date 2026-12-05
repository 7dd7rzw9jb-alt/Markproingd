<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Скилл в GD — Гайд</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: #0a0a1f;
            color: #e0e0ff;
            min-height: 100vh;
            overflow-x: hidden;
        }

        /* ===== HERO СЕКЦИЯ С КУБИКОМ ===== */
        .hero {
            position: relative;
            height: 70vh;
            min-height: 500px;
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
            background: radial-gradient(ellipse at center, #0d1b3e 0%, #050518 100%);
        }

        /* Размытый кубик как в Electrodynamix */
        .cube-blur {
            position: absolute;
            width: 300px;
            height: 300px;
            background: linear-gradient(135deg, #00d4ff 0%, #0066ff 50%, #6600ff 100%);
            filter: blur(80px);
            opacity: 0.6;
            animation: float 8s ease-in-out infinite;
            z-index: 1;
        }

        .cube-blur-2 {
            position: absolute;
            width: 200px;
            height: 200px;
            background: linear-gradient(135deg, #00ffaa 0%, #00d4ff 100%);
            filter: blur(60px);
            opacity: 0.4;
            animation: float 10s ease-in-out infinite reverse;
            top: 20%;
            left: 20%;
            z-index: 1;
        }

        .cube-blur-3 {
            position: absolute;
            width: 250px;
            height: 250px;
            background: linear-gradient(135deg, #ff00aa 0%, #6600ff 100%);
            filter: blur(70px);
            opacity: 0.3;
            animation: float 12s ease-in-out infinite;
            bottom: 10%;
            right: 15%;
            z-index: 1;
        }

        @keyframes float {
            0%, 100% { transform: translate(0, 0) rotate(0deg); }
            25% { transform: translate(30px, -40px) rotate(5deg); }
            50% { transform: translate(-20px, 30px) rotate(-5deg); }
            75% { transform: translate(40px, 20px) rotate(3deg); }
        }

        /* Сетка на фоне как в GD */
        .grid-bg {
            position: absolute;
            inset: 0;
            background-image: 
                linear-gradient(rgba(0, 212, 255, 0.05) 1px, transparent 1px),
                linear-gradient(90deg, rgba(0, 212, 255, 0.05) 1px, transparent 1px);
            background-size: 50px 50px;
            z-index: 2;
        }

        /* Кубик по центру (чёткий, с свечением) */
        .cube-center {
            position: relative;
            z-index: 3;
            width: 120px;
            height: 120px;
            background: linear-gradient(135deg, #00d4ff 0%, #0066ff 100%);
            border: 3px solid #00ffaa;
            box-shadow: 
                0 0 40px rgba(0, 212, 255, 0.8),
                0 0 80px rgba(0, 102, 255, 0.5),
                inset 0 0 30px rgba(255, 255, 255, 0.3);
            animation: pulse 3s ease-in-out infinite;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 3em;
            color: white;
            text-shadow: 0 0 20px rgba(255, 255, 255, 0.8);
        }

        @keyframes pulse {
            0%, 100% { 
                transform: scale(1) rotate(0deg);
                box-shadow: 0 0 40px rgba(0, 212, 255, 0.8), 0 0 80px rgba(0, 102, 255, 0.5);
            }
            50% { 
                transform: scale(1.05) rotate(3deg);
                box-shadow: 0 0 60px rgba(0, 212, 255, 1), 0 0 120px rgba(0, 102, 255, 0.7);
            }
        }

        .hero-content {
            position: relative;
            z-index: 4;
            text-align: center;
            padding: 20px;
        }

        .hero-content h1 {
            font-size: 4em;
            font-weight: 800;
            margin-bottom: 15px;
            background: linear-gradient(90deg, #00d4ff, #00ffaa, #00d4ff);
            background-size: 200% 100%;
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            animation: shimmer 3s linear infinite;
            text-shadow: 0 0 40px rgba(0, 212, 255, 0.5);
            letter-spacing: 2px;
        }

        @keyframes shimmer {
            0% { background-position: 0% 50%; }
            100% { background-position: 200% 50%; }
        }

        .hero-content p {
            font-size: 1.3em;
            color: #a0c0ff;
            max-width: 600px;
            margin: 0 auto;
            line-height: 1.6;
        }

        /* ===== ВКЛАДКИ ===== */
        .tabs-container {
            max-width: 1200px;
            margin: -60px auto 40px;
            padding: 0 20px;
            position: relative;
            z-index: 5;
        }

        .tabs-nav {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            background: rgba(10, 10, 31, 0.8);
            backdrop-filter: blur(20px);
            padding: 15px;
            border-radius: 16px;
            border: 1px solid rgba(0, 212, 255, 0.2);
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.5);
            margin-bottom: 20px;
        }

        .tab-btn {
            flex: 1;
            min-width: 120px;
            padding: 14px 20px;
            background: rgba(74, 74, 191, 0.2);
            border: 1px solid rgba(122, 122, 212, 0.3);
            border-radius: 10px;
            color: #a0c0ff;
            font-size: 1em;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            text-transform: lowercase;
            letter-spacing: 0.5px;
        }

        .tab-btn:hover {
            background: rgba(74, 74, 191, 0.4);
            color: #00d4ff;
            border-color: rgba(0, 212, 255, 0.5);
            transform: translateY(-2px);
        }

        .tab-btn.active {
            background: linear-gradient(135deg, #00d4ff 0%, #0066ff 100%);
            color: white;
            border-color: #00ffaa;
            box-shadow: 0 4px 20px rgba(0, 212, 255, 0.5);
        }

        .tab-content {
            background: rgba(20, 20, 50, 0.6);
            backdrop-filter: blur(20px);
            border: 1px solid rgba(0, 212, 255, 0.2);
            border-radius: 16px;
            padding: 40px;
            min-height: 400px;
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.5);
            animation: fadeIn 0.4s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .tab-panel {
            display: none;
        }

        .tab-panel.active {
            display: block;
            animation: fadeIn 0.4s ease;
        }

        .tab-panel h2 {
            font-size: 2em;
            margin-bottom: 20px;
            color: #00d4ff;
            text-transform: lowercase;
            text-shadow: 0 0 20px rgba(0, 212, 255, 0.4);
        }

        .tab-panel h3 {
            font-size: 1.3em;
            margin: 20px 0 10px;
            color: #00ffaa;
        }

        .tab-panel p {
            font-size: 1.05em;
            line-height: 1.8;
            color: #c0d0ff;
            margin-bottom: 15px;
        }

        .tab-panel strong {
            color: #00ffaa;
            font-weight: 600;
        }

        .tab-panel ul {
            list-style: none;
            padding: 0;
        }

        .tab-panel li {
            padding: 12px 0 12px 30px;
            position: relative;
            color: #c0d0ff;
            font-size: 1.05em;
            line-height: 1.6;
            border-bottom: 1px solid rgba(122, 122, 212, 0.1);
        }

        .tab-panel li:last-child {
            border-bottom: none;
        }

        .tab-panel li::before {
            content: '▸';
            position: absolute;
            left: 0;
            color: #00d4ff;
            font-weight: bold;
            font-size: 1.2em;
        }

        .highlight {
            background: linear-gradient(90deg, #00d4ff, #00ffaa);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            font-weight: 700;
        }

        .tip-box {
            background: rgba(0, 212, 255, 0.1);
            border-left: 4px solid #00d4ff;
            padding: 15px 20px;
            margin: 20px 0;
            border-radius: 8px;
        }

        .tip-box p {
            margin: 0;
            color: #e0f0ff;
        }

        /* ===== АДАПТИВ ===== */
        @media (max-width: 768px) {
            .hero {
                height: 50vh;
                min-height: 350px;
            }
            .hero-content h1 {
                font-size: 2.5em;
            }
            .hero-content p {
                font-size: 1em;
            }
            .cube-center {
                width: 80px;
                height: 80px;
                font-size: 2em;
            }
            .tabs-container {
                margin-top: -40px;
            }
            .tab-btn {
                min-width: 100px;
                padding: 10px 12px;
                font-size: 0.9em;
            }
            .tab-content {
                padding: 25px;
            }
            .tab-panel h2 {
                font-size: 1.5em;
            }
        }

        @media (max-width: 480px) {
            .tabs-nav {
                gap: 5px;
                padding: 10px;
            }
            .tab-btn {
                min-width: calc(50% - 5px);
                flex: 0 0 calc(50% - 5px);
            }
        }
    </style>
</head>
<body>

<!-- HERO СЕКЦИЯ -->
<section class="hero">
    <div class="grid-bg"></div>
    <div class="cube-blur"></div>
    <div class="cube-blur-2"></div>
    <div class="cube-blur-3"></div>
    <div class="cube-center">⚡</div>
    <div class="hero-content">
        <h1>Скилл в GD</h1>
        <p>Полный гайд по прокачке скилла, механикам и психологии в Geometry Dash. От Easy Demon до Extreme.</p>
    </div>
</section>

<!-- ВКЛАДКИ -->
<div class="tabs-container">
    <nav class="tabs-nav">
        <button class="tab-btn active" data-tab="skill">⚡ скилл</button>
        <button class="tab-btn" data-tab="mechanics">🎮 механики</button>
        <button class="tab-btn" data-tab="training">🏋️ тренировки</button>
        <button class="tab-btn" data-tab="psychology">🧠 психология</button>
        <button class="tab-btn" data-tab="settings">⚙️ настройки</button>
        <button class="tab-btn" data-tab="levels">📊 уровни</button>
    </nav>

    <div class="tab-content">

        <!-- ВКЛАДКА: СКИЛЛ -->
        <div class="tab-panel active" id="skill">
            <h2>что такое скилл в гд</h2>
            <p>Скилл — это не просто скорость нажатий. Это комбинация <span class="highlight">мышечной памяти</span>, таймингов, знания механик и умения читать уровень.</p>
            <p>Чем выше скилл, тем сложнее уровни ты можешь проходить с меньшим количеством попыток.</p>

            <div class="tip-box">
                <p><strong>💡 Главный совет:</strong> Смотри на свою иконку, а не на шипы. Контролируй траекторию, а не препятствия. Это главное отличие топ-игрока от новичка.</p>
            </div>

            <h3>Из чего состоит скилл</h3>
            <ul>
                <li><strong>Мышечная память</strong> — автоматические движения пальцев</li>
                <li><strong>Тайминги</strong> — точность нажатий в нужный момент</li>
                <li><strong>Чтение уровня</strong> — умение предугадывать препятствия</li>
                <li><strong>Психология</strong> — спокойствие и концентрация</li>
                <li><strong>Знание механик</strong> — понимание каждой иконки</li>
            </ul>
        </div>

        <!-- ВКЛАДКА: МЕХАНИКИ -->
        <div class="tab-panel" id="mechanics">
            <h2>механики</h2>
            <p>Каждая иконка в GD имеет свою специфику. Чтобы быть скиловым, нужно уметь играть на всех.</p>

            <ul>
                <li><strong>Куб</strong> — база всего. Простые прыжки, двойные, тройные. Основа для всех остальных механик.</li>
                <li><strong>Корабль</strong> — плавность и контроль высоты. Учись держать диагональ и не врезаться в потолок/пол.</li>
                <li><strong>Вейв</strong> — микро-клики. Не спамь, а делай короткие нажатия. Держи угол под 45°.</li>
                <li><strong>НЛО</strong> — ритм. Нажимай в такт музыке, держи высоту короткими импульсами.</li>
                <li><strong>Паук</strong> — тайминги. Прыжок вверх/вниз по клику. Важно не спешить.</li>
                <li><strong>Робот</strong> — длинные и короткие прыжки. Зажал — высоко, тапнул — низко.</li>
            </ul>

            <div class="tip-box">
                <p><strong>🎯 Совет:</strong> Не пытайся выучить всё сразу. Сфокусируйся на одной механике в неделю и тренируй её на специальных уровнях.</p>
            </div>
        </div>

        <!-- ВКЛАДКА: ТРЕНИРОВКИ -->
        <div class="tab-panel" id="training">
            <h2>тренировки</h2>
            <p>Правильная тренировка = быстрый прогресс. Большинство игроков тренируются неправильно и поэтому застревают.</p>

            <h3>Метод 20%</h3>
            <p>Разбей уровень на части по 20%. Тренируй каждую часть по 15 минут, не проходи уровень целиком. Это в 10 раз эффективнее.</p>

            <h3>Practice Mode</h3>
            <p>Ставь чекпоинты <strong>прямо перед</strong> сложными моментами. 100 раз в обычном режиме ≠ прогресс. 20 раз в практике = результат.</p>

            <h3>Боты</h3>
            <p>Поставь бота (через Megahack или TGBot) на сложный момент. Смотри, <strong>куда именно</strong> он нажимает и какую траекторию держит. Копируй движения.</p>

            <h3>Тренажёры</h3>
            <p>Ищи в поиске уровни с тегами: <em>Wave Practice</em>, <em>Ship Control</em>, <em>Timings</em>, <em>Click Practice</em>.</p>

            <div class="tip-box">
                <p><strong>⏱️ Расписание:</strong> 15 мин практика → 5 мин отдых → 15 мин практика. Не играй больше часа без перерыва.</p>
            </div>
        </div>

        <!-- ВКЛАДКА: ПСИХОЛОГИЯ -->
        <div class="tab-panel" id="psychology">
            <h2>психология</h2>
            <p>Твой скилл падает, когда ты злишься. Мозг в состоянии стресса хуже обрабатывает тайминги. 80% прогресса — это голова.</p>

            <h3>Правило 3 смертей</h3>
            <p>Умер 3 раза на одном моменте? <strong>Закрой игру на 10 минут.</strong> Тильт убивает скилл. Вернёшься — пройдёшь с первой попытки.</p>

            <h3>Правило 20 минут</h3>
            <p>Не можешь пройти момент 20 минут подряд? <strong>Закрой GD.</strong> Мышечная память закрепляется во время отдыха. Это не магия — это нейробиология.</p>

            <h3>Не лезь выше головы</h3>
            <p>Закрыл Hard Demon? Фарми его до 10-20 попыток, потом лезь на Insane. <strong>Постепенный прогресс > резкие скачки.</strong></p>

            <h3>Выгорание</h3>
            <p>Делай перерывы. GD никуда не денется. Если не хочется играть — не играй. Форсирование = тильт = откат скилла.</p>

            <div class="tip-box">
                <p><strong>🧘 Лайфхак:</strong> Перед сложным уровнем сделай 5 глубоких вдохов. Это реально помогает сосредоточиться.</p>
            </div>
        </div>

        <!-- ВКЛАДКА: НАСТРОЙКИ -->
        <div class="tab-panel" id="settings">
            <h2>настройки</h2>
            <p>Правильные настройки = честные тайминги. Плохие настройки могут отнимать у тебя 30% скилла.</p>

            <ul>
                <li><strong>FPS:</strong> 60+ обязательно, идеал 144+, топ 240+. Чем выше — тем честнее тайминги.</li>
                <li><strong>Music Offset:</strong> ОБЯЗАТЕЛЬНО настрой в настройках игры. Если музыка отстаёт или спешит — ты никогда не поставишь ровный скилл.</li>
                <li><strong>Звук кликов:</strong> Включи. Обратная связь помогает мозгу ловить ритм, особенно в мемпхитах и 1.9 волнах.</li>
                <li><strong>Полный экран:</strong> Обязательно. В окне есть задержка ввода.</li>
                <li><strong>V-Sync:</strong> Отключи. Добавляет инпут-лаг.</li>
                <li><strong>Частота опроса мыши/клавиатуры:</strong> 1000 Hz идеал. Проверяется в софте производителя.</li>
                <li><strong>Разрешение:</strong> Ниже = больше FPS. 1280x720 часто лучше, чем 1920x1080.</li>
            </ul>

            <div class="tip-box">
                <p><strong>🔧 Проверка:</strong> Зайди в уровень и посчитай FPS в правом верхнем углу. Если меньше 60 — снижай графику.</p>
            </div>
        </div>

        <!-- ВКЛАДКА: УРОВНИ -->
        <div class="tab-panel" id="levels">
            <h2>био про уровни</h2>
            <p>Каждый уровень в GD — это набор механик. Чтобы прогрессировать, нужно понимать, какие механики ты знаешь, а какие нет.</p>

            <h3>Easy Demon ⭐</h3>
            <p>База: куб, простые прыжки, базовый вейв. Здесь ты учишься читать уровень и не паниковать.</p>

            <h3>Medium Demon ⭐⭐</h3>
            <p>Добавляется корабль, НЛО, первые серьёзные тайминги. Начинается настоящий скилл.</p>

            <h3>Hard Demon ⭐⭐⭐</h3>
            <p>Плотный вейв, пауки, быстрые переходы между иконками. Нужно уверенно чувствовать все механики.</p>

            <h3>Insane Demon ⭐⭐⭐⭐</h3>
            <p>Мемпхиты, сложные переходы, точные тайминги до кадра. Здесь отделяются середнячки от скиловых.</p>

            <h3>Extreme Demon ⭐⭐⭐⭐⭐</h3>
            <p>Всё вышеперечисленное на максимуме. Сотни тысяч попыток, идеальная мышечная память и стальные нервы.</p>

            <div class="tip-box">
                <p><strong>📈 Правило прогресса:</strong> Не прыгай через сложность. Easy → Medium → Hard → Insane → Extreme. Каждый этап — фундамент для следующего.</p>
            </div>
        </div>

    </div>
</div>

<script>
    const tabBtns = document.querySelectorAll('.tab-btn');
    const tabPanels = document.querySelectorAll('.tab-panel');

    tabBtns.forEach(btn => {
        btn.addEventListener('click', () => {
            // Убираем active у всех кнопок
            tabBtns.forEach(b => b.classList.remove('active'));
            // Добавляем active нажатой
            btn.classList.add('active');

            // Скрываем все панели
            tabPanels.forEach(p => p.classList.remove('active'));
            // Показываем нужную
            const target = document.getElementById(btn.dataset.tab);
            target.classList.add('active');
        });
    });
</script>

</body>
</html>
