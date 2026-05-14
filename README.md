<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Налоговый консалтинг и аутсорсинг бухгалтерии в Алматы</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">

<style>

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

html{
    scroll-behavior:smooth;
}

body{
    font-family:'Inter', sans-serif;
    background:#f5f7fb;
    color:#1b1f28;
    line-height:1.7;
}

.container{
    width:90%;
    max-width:1200px;
    margin:auto;
}

header{
    position:fixed;
    width:100%;
    top:0;
    z-index:1000;
    background:rgba(7,15,30,0.96);
    backdrop-filter:blur(10px);
    padding:20px 0;
}

.nav{
    display:flex;
    justify-content:space-between;
    align-items:center;
}

.logo{
    color:#fff;
    font-size:24px;
    font-weight:700;
}

.logo span{
    color:#c9a227;
}

.nav-links{
    display:flex;
    gap:35px;
}

.nav-links a{
    color:#fff;
    text-decoration:none;
    font-size:15px;
    transition:0.3s;
}

.nav-links a:hover{
    color:#c9a227;
}

.hero{
    background:
    linear-gradient(rgba(7,15,30,0.88), rgba(7,15,30,0.88)),
    url('https://images.unsplash.com/photo-1554224155-8d04cb21cd6c?q=80&w=1400&auto=format&fit=crop') center/cover;
    min-height:100vh;
    display:flex;
    align-items:center;
    color:white;
    padding-top:80px;
}

.hero-content{
    max-width:760px;
}

.hero-badge{
    display:inline-block;
    background:rgba(201,162,39,0.12);
    border:1px solid rgba(201,162,39,0.4);
    color:#c9a227;
    padding:12px 18px;
    border-radius:100px;
    font-size:14px;
    margin-bottom:30px;
}

.hero h1{
    font-size:64px;
    line-height:1.15;
    margin-bottom:28px;
    font-weight:800;
}

.hero p{
    font-size:22px;
    color:#d8dbe3;
    margin-bottom:40px;
}

.hero-buttons{
    display:flex;
    gap:20px;
    flex-wrap:wrap;
}

.btn{
    display:inline-block;
    padding:18px 34px;
    border-radius:10px;
    text-decoration:none;
    font-weight:600;
    transition:0.3s;
}

.btn-primary{
    background:#c9a227;
    color:white;
}

.btn-primary:hover{
    background:#b38f1f;
    transform:translateY(-3px);
}

.btn-secondary{
    border:1px solid rgba(255,255,255,0.2);
    color:white;
}

.btn-secondary:hover{
    background:rgba(255,255,255,0.06);
}

section{
    padding:110px 0;
}

.section-title{
    font-size:48px;
    text-align:center;
    margin-bottom:20px;
    color:#07101f;
}

.section-subtitle{
    max-width:820px;
    margin:0 auto 70px;
    text-align:center;
    color:#5d6470;
    font-size:19px;
}

.about-grid{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:40px;
}

.about-card{
    background:white;
    padding:45px;
    border-radius:24px;
    box-shadow:0 15px 40px rgba(0,0,0,0.05);
}

.about-card h3{
    margin-bottom:25px;
    font-size:30px;
    color:#07101f;
}

.about-card p{
    margin-bottom:18px;
    color:#555;
}

.stats{
    display:grid;
    grid-template-columns:repeat(4,1fr);
    gap:25px;
    margin-top:60px;
}

.stat-card{
    background:white;
    padding:35px;
    border-radius:20px;
    text-align:center;
    box-shadow:0 10px 30px rgba(0,0,0,0.04);
}

.stat-number{
    font-size:42px;
    font-weight:800;
    color:#c9a227;
    margin-bottom:10px;
}

.services{
    background:#ffffff;
}

.services-grid{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
    gap:30px;
}

.service-card{
    background:#f8fafc;
    padding:40px;
    border-radius:24px;
    transition:0.3s;
    border:1px solid #edf0f5;
}

.service-card:hover{
    transform:translateY(-6px);
    box-shadow:0 18px 40px rgba(0,0,0,0.06);
}

.service-card h3{
    font-size:28px;
    margin-bottom:25px;
    color:#07101f;
}

.service-card ul{
    padding-left:18px;
}

.service-card li{
    margin-bottom:14px;
    color:#4f5661;
}

.expertise{
    background:#07101f;
    color:white;
}

.expertise .section-title{
    color:white;
}

.expertise-grid{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:30px;
    margin-top:50px;
}

.expertise-card{
    background:#111c31;
    padding:35px;
    border-radius:22px;
}

.expertise-card h4{
    color:#c9a227;
    margin-bottom:18px;
    font-size:24px;
}

.cases-grid{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(320px,1fr));
    gap:30px;
}

.case-card{
    background:white;
    padding:40px;
    border-radius:24px;
    border-top:5px solid #c9a227;
    box-shadow:0 12px 30px rgba(0,0,0,0.04);
}

.case-card h3{
    margin-bottom:20px;
    color:#07101f;
}

.cta{
    background:
    linear-gradient(rgba(7,15,30,0.9), rgba(7,15,30,0.9)),
    url('https://images.unsplash.com/photo-1520607162513-77705c0f0d4a?q=80&w=1400&auto=format&fit=crop') center/cover;
    color:white;
    text-align:center;
}

.cta h2{
    font-size:54px;
    margin-bottom:25px;
}

.cta p{
    max-width:760px;
    margin:auto auto 40px;
    color:#d6d9e0;
    font-size:20px;
}

footer{
    background:#020712;
    color:#cfd3dc;
    padding:70px 0;
}

.footer-grid{
    display:grid;
    grid-template-columns:2fr 1fr 1fr;
    gap:40px;
}

.footer-title{
    color:white;
    font-size:24px;
    margin-bottom:20px;
}

.footer-links a{
    display:block;
    color:#cfd3dc;
    text-decoration:none;
    margin-bottom:12px;
}

.footer-links a:hover{
    color:#c9a227;
}

.contact-info p{
    margin-bottom:14px;
}

.bottom{
    margin-top:50px;
    padding-top:25px;
    border-top:1px solid rgba(255,255,255,0.08);
    text-align:center;
    color:#8b93a1;
}

@media(max-width:992px){

    .hero h1{
        font-size:46px;
    }

    .about-grid{
        grid-template-columns:1fr;
    }

    .stats{
        grid-template-columns:1fr 1fr;
    }

    .footer-grid{
        grid-template-columns:1fr;
    }

}

@media(max-width:768px){

    .nav-links{
        display:none;
    }

    .hero h1{
        font-size:38px;
    }

    .hero p{
        font-size:18px;
    }

    .section-title{
        font-size:36px;
    }

    .stats{
        grid-template-columns:1fr;
    }

    .cta h2{
        font-size:38px;
    }

}

</style>
</head>

<body>

<header>
    <div class="container">
        <div class="nav">

            <div class="logo">
                GK <span>Tax Advisory</span>
            </div>

            <div class="nav-links">
                <a href="#about">О компании</a>
                <a href="#services">Услуги</a>
                <a href="#expertise">Экспертиза</a>
                <a href="#cases">Кейсы</a>
                <a href="#contacts">Контакты</a>
            </div>

        </div>
    </div>
</header>

<section class="hero">

    <div class="container">

        <div class="hero-content">

            <div class="hero-badge">
                Налоговый консалтинг и аутсорсинг в Алматы
            </div>

            <h1>
                Бухгалтерия и налоги под контролем эксперта с опытом работы в налоговых органах и крупнейших компаниях Казахстана
            </h1>

            <p>
                Комплексное сопровождение бизнеса:
                бухгалтерский аутсорсинг, налоговый консалтинг,
                контроль рисков и подготовка к проверкам
            </p>

            <div class="hero-buttons">

                <a href="#contacts" class="btn btn-primary">
                    Получить консультацию
                </a>

                <a href="#services" class="btn btn-secondary">
                    Посмотреть услуги
                </a>

            </div>

        </div>

    </div>

</section>

<section id="about">

    <div class="container">

        <h2 class="section-title">
            Экспертиза, основанная на 20+ годах практики
        </h2>

        <p class="section-subtitle">
            Опыт работы в налоговых органах, консалтинге и крупных корпоративных структурах
            позволяет видеть риски бизнеса заранее и выстраивать безопасную систему учета
        </p>

        <div class="about-grid">

            <div class="about-card">

                <h3>Профессиональный опыт</h3>

                <p>
                    Опыт работы в Налоговом комитете Министерства финансов РК,
                    участие в методологии по НДС и совершенствовании налогового законодательства.
                </p>

                <p>
                    Практика в KAZ Minerals, КазРосГаз, налоговом консалтинге
                    и сопровождении сложных корпоративных структур.
                </p>

                <p>
                    Глубокая специализация:
                    НДС, КПН, трансфертное ценообразование,
                    налоги по нерезидентам и налоговые проверки.
                </p>

            </div>

            <div class="about-card">

                <h3>Почему бизнесу нужен аутсорсинг</h3>

                <p>
                    Ошибки в бухгалтерии и налогах приводят к штрафам,
                    доначислениям и рискам для бизнеса.
                </p>

                <p>
                    Мы обеспечиваем системный контроль учета,
                    прозрачность отчетности и снижение налоговых рисков.
                </p>

                <p>
                    Вы получаете не просто бухгалтера,
                    а профессиональное сопровождение бизнеса на уровне корпоративной экспертизы.
                </p>

            </div>

        </div>

        <div class="stats">

            <div class="stat-card">
                <div class="stat-number">20+</div>
                <p>лет опыта</p>
            </div>

            <div class="stat-card">
                <div class="stat-number">100+</div>
                <p>сложных кейсов</p>
            </div>

            <div class="stat-card">
                <div class="stat-number">KAZ</div>
                <p>корпоративный опыт</p>
            </div>

            <div class="stat-card">
                <div class="stat-number">CAP</div>
                <p>профессиональная квалификация</p>
            </div>

        </div>

    </div>

</section>

<section id="services" class="services">

    <div class="container">

        <h2 class="section-title">
            Услуги
        </h2>

        <p class="section-subtitle">
            Полное сопровождение бухгалтерии, налогов и финансового контроля бизнеса
        </p>

        <div class="services-grid">

            <div class="service-card">

                <h3>Бухгалтерский аутсорсинг</h3>

                <ul>
                    <li>Ведение бухгалтерского и налогового учета</li>
                    <li>Подготовка и сдача отчетности</li>
                    <li>Ведение налоговых регистров</li>
                    <li>Расчет налогов и контроль обязательств</li>
                    <li>Сопровождение бухгалтерии компании</li>
                </ul>

            </div>

            <div class="service-card">

                <h3>Налоговый консалтинг</h3>

                <ul>
                    <li>Консультации по НДС и КПН</li>
                    <li>Налоги по нерезидентам</li>
                    <li>Анализ договоров и операций</li>
                    <li>Налоговое планирование</li>
                    <li>Оптимизация налоговой нагрузки</li>
                </ul>

            </div>

            <div class="service-card">

                <h3>Проверки и налоговые риски</h3>

                <ul>
                    <li>Аудит прошлых периодов</li>
                    <li>Подготовка к налоговым проверкам</li>
                    <li>Сопровождение камерального контроля</li>
                    <li>Подготовка ответов и пояснений</li>
                    <li>Выявление и устранение ошибок</li>
                </ul>

            </div>

        </div>

    </div>

</section>

<section id="expertise" class="expertise">

    <div class="container">

        <h2 class="section-title">
            Ключевая экспертиза
        </h2>

        <div class="expertise-grid">

            <div class="expertise-card">
                <h4>НДС</h4>
                <p>
                    Возврат НДС, налоговые риски,
                    корректность учета и сопровождение проверок
                </p>
            </div>

            <div class="expertise-card">
                <h4>КПН</h4>
                <p>
                    Анализ налоговой нагрузки,
                    корректность вычетов и учет расходов
                </p>
            </div>

            <div class="expertise-card">
                <h4>Трансфертное ценообразование</h4>
                <p>
                    Контроль рисков и сопровождение операций
                    с взаимосвязанными сторонами
                </p>
            </div>

            <div class="expertise-card">
                <h4>Налоговые проверки</h4>
                <p>
                    Подготовка позиции компании,
                    сопровождение и минимизация рисков
                </p>
            </div>

        </div>

    </div>

</section>

<section id="cases">

    <div class="container">

        <h2 class="section-title">
            Практические кейсы
        </h2>

        <p class="section-subtitle">
            Реальные задачи бизнеса и профессиональные решения
        </p>

        <div class="cases-grid">

            <div class="case-card">

                <h3>Аудит и восстановление учета</h3>

                <p>
                    Проведен анализ прошлых налоговых периодов,
                    выявлены ошибки и внедрена корректная система учета.
                </p>

            </div>

            <div class="case-card">

                <h3>Подготовка к налоговой проверке</h3>

                <p>
                    Подготовлены документы, налоговая позиция
                    и сопровождение взаимодействия с проверяющими органами.
                </p>

            </div>

            <div class="case-card">

                <h3>Снижение налоговых рисков</h3>

                <p>
                    Проведен анализ договоров и операций,
                    разработаны рекомендации по безопасной модели учета.
                </p>

            </div>

        </div>

    </div>

</section>

<section class="cta">

    <div class="container">

        <h2>
            Передайте бухгалтерию под контроль эксперта
        </h2>

        <p>
            Аутсорсинг бухгалтерии — это не просто учет,
            а защита бизнеса, снижение рисков и уверенность в отчетности
        </p>

        <a href="#contacts" class="btn btn-primary">
            Получить консультацию
        </a>

    </div>

</section>

<footer id="contacts">

    <div class="container">

        <div class="footer-grid">

            <div>

                <div class="footer-title">
                    GK Tax Advisory
                </div>

                <p>
                    Профессиональный бухгалтерский аутсорсинг
                    и налоговый консалтинг в Алматы
                </p>

            </div>

            <div class="footer-links">

                <div class="footer-title">
                    Разделы
                </div>

                <a href="#about">О компании</a>
                <a href="#services">Услуги</a>
                <a href="#expertise">Экспертиза</a>
                <a href="#cases">Кейсы</a>

            </div>

            <div class="contact-info">

                <div class="footer-title">
                    Контакты
                </div>

                <p>📍 Алматы, Казахстан</p>
                <p>📞 +7 701 599 9294</p>
                <p>✉ gauhark@list.ru</p>

            </div>

        </div>

        <div class="bottom">
            © 2026 GK Tax Advisory. Все права защищены.
        </div>

    </div>

</footer>

</body>
</html>
