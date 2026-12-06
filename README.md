<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Евгений Касперский — известный программист</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, sans-serif;
            line-height: 1.6;
            color: #222;
            background: #f4f6f9;
        }

        header {
            background: linear-gradient(135deg, #1a3d7c 0%, #2e6dd6 100%);
            color: #fff;
            padding: 60px 20px;
            text-align: center;
        }

        header h1 {
            font-size: 2.8rem;
            margin-bottom: 10px;
        }

        header p {
            font-size: 1.2rem;
            opacity: 0.9;
        }

        nav {
            background: #142a52;
            padding: 15px;
            text-align: center;
            position: sticky;
            top: 0;
            z-index: 100;
        }

        nav a {
            color: #fff;
            text-decoration: none;
            margin: 0 15px;
            font-weight: 500;
            transition: color 0.3s;
        }

        nav a:hover {
            color: #7fb0ff;
        }

        .container {
            max-width: 1000px;
            margin: 0 auto;
            padding: 40px 20px;
        }

        section {
            background: #fff;
            border-radius: 12px;
            padding: 35px;
            margin-bottom: 30px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.06);
        }

        section h2 {
            color: #1a3d7c;
            margin-bottom: 20px;
            font-size: 1.8rem;
            border-left: 5px solid #2e6dd6;
            padding-left: 15px;
        }

        .hero {
            display: flex;
            gap: 30px;
            align-items: center;
            flex-wrap: wrap;
        }

        .hero img {
            width: 220px;
            height: 220px;
            object-fit: cover;
            border-radius: 50%;
            border: 5px solid #2e6dd6;
            box-shadow: 0 4px 15px rgba(0,0,0,0.15);
        }

        .hero-info p {
            margin-bottom: 10px;
        }

        .hero-info strong {
            color: #1a3d7c;
        }

        ul.facts {
            list-style: none;
        }

        ul.facts li {
            padding: 10px 0 10px 30px;
            position: relative;
            border-bottom: 1px solid #eee;
        }

        ul.facts li::before {
            content: "✔";
            position: absolute;
            left: 0;
            color: #2e6dd6;
            font-weight: bold;
        }

        .timeline {
            position: relative;
            padding-left: 30px;
            border-left: 3px solid #2e6dd6;
        }

        .timeline-item {
            margin-bottom: 25px;
            position: relative;
        }

        .timeline-item::before {
            content: "";
            position: absolute;
            left: -40px;
            top: 6px;
            width: 16px;
            height: 16px;
            background: #2e6dd6;
            border-radius: 50%;
            border: 3px solid #fff;
            box-shadow: 0 0 0 2px #2e6dd6;
        }

        .timeline-item h3 {
            color: #1a3d7c;
            margin-bottom: 5px;
        }

        .timeline-item .year {
            font-weight: bold;
            color: #2e6dd6;
            display: inline-block;
            margin-bottom: 5px;
        }

        blockquote {
            background: #eef3fc;
            border-left: 5px solid #2e6dd6;
            padding: 20px;
            margin: 20px 0;
            font-style: italic;
            font-size: 1.1rem;
            border-radius: 6px;
        }

        footer {
            background: #142a52;
            color: #fff;
            text-align: center;
            padding: 25px; 
            font-size: 0.9rem; }

        @media (max-width: 600px) {
            .hero {
                flex-direction: column;
                text-align: center;
            }
            header h1 {
                font-size: 2rem;
            }
        }
    </style>
</head>
<body>

    <header>
        <h1>Евгений Валентинович Касперский</h1>
        <p>Известный программист, предприниматель, основатель «Лаборатории Касперского»</p>
    </header>

    <nav>
        <a href="#about">О нём</a>
        <a href="#bio">Биография</a>
        <a href="#facts">Факты</a>
        <a href="#quotes">Цитаты</a>
    </nav>

    <div class="container">

        <section id="about" class="hero">
            <img src="https://static2.banki.ru/ugc/10/2c/ea/imageHIlpjk.jpg"
                 alt="Евгений Касперский"
                 onerror="this.src='https://via.placeholder.com/220?text=Фото'">
            <div class="hero-info">
                <p><strong>Дата рождения:</strong> 4 октября 1965 года</p>
                <p><strong>Место рождения:</strong> Новороссийск, СССР</p>
                <p><strong>Профессия:</strong> Программист, специалист по кибербезопасности</p>
                <p><strong>Известен как:</strong> Основатель и CEO «Лаборатории Касперского»</p>
            </div>
        </section>

        <section id="bio">
            <h2>Биография</h2>
            <p>Евгений Касперский — один из наиболее известных в мире специалистов по информационной безопасности. Он начал интересоваться программированием ещё в школе, а профессиональную карьеру начал в закрытом НИИ при Министерстве обороны СССР.</p>
            <p>В 1989 году он впервые столкнулся с компьютерным вирусом «Cascade», что положило начало его увлечению антивирусными технологиями. В 1997 году вместе с группой единомышленников он основал компанию «Лаборатория Касперского», которая сегодня является одним из мировых лидеров в области кибербезопасности.</p>

            <h3 style="margin-top:25px; margin-bottom:15px; color:#1a3d7c;">Карьерная хронология</h3>
            <div class="timeline">
                <div class="timeline-item">
                    <span class="year">1987</span>
                    <h3>Начало карьеры</h3>
                    <p>Работа в НИИ при Министерстве обороны СССР.</p>
                </div>
                <div class="timeline-item">
                    <span class="year">1989</span>
                    <h3>Первый вирус</h3>
                    <p>Обнаружил вирус «Cascade» и разработал утилиту для его удаления.</p>
                </div>
                <div class="timeline-item">
                    <span class="year">1991</span>
                    <h3>Антивирусный проект</h3>
                    <p>Начал работу над проектом «Антивирус Касперского» (AVP).</p>
                </div>
                <div class="timeline-item">
                    <span class="year">1997</span>
                    <h3>Основание компании</h3>
                    <p>Стал соучредителем «Лаборатории Касперского» и её генеральным директором.</p>
                </div>
                <div class="timeline-item">
                    <span class="year">2019</span>
                    <h3>Признание</h3>
                    <p>Вошёл в список самых влиятельных людей в области кибербезопасности.</p>
                </div>
            </div>
        </section>

        <section id="facts">
            <h2>Интересные факты</h2>
            <ul class="facts">
                <li>Автор множества статей и книг по информационной безопасности.</li>
                <li>Продукция «Лаборатории Касперского» защищает более 400 миллионов пользователей по всему миру.</li>
                <li>Увлекается фотографией, горными лыжами и путешествиями.</li>
                <li>Любит водить автомобили и участвует в гонках.</li>
<li>Касперский — известный борец за права пользователей в интернете и цифровую приватность.</li>
                <li>Лично участвовал в расследованиях крупных кибератак, включая Stuxnet и Lazarus.</li>
            </ul>
        </section>

        <section id="quotes">
            <h2>Цитаты</h2>
            <blockquote>
                «Безопасность — это не продукт, это процесс.»
            </blockquote>
            <blockquote>
                «Люди боятся киберпреступности, потому что о ней мало знают. Но знание — это защита.»
            </blockquote>
            <blockquote>
                «Главная проблема интернета не в технологиях, а в людях.»
            </blockquote>
        </section>

    </div>

    <footer>
        <p>© 2026 Сайт-визитка, посвящённый Евгению Касперскому.</p>
    </footer>

</body>
</html>
проект (Биография Касперского)
