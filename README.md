
<!DOCTYPE html>
<html lang="nl">
<head>
    <meta charset="UTF-8">
    <title>MijnSite | One File</title>

    <style>
        /* RESET */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background: #f4f6f8;
            color: #333;
        }

        /* NAVBAR */
        .navbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 30px;
            background: #0077ff;
        }

        .navbar h1 {
            color: white;
        }

        .navbar a {
            color: white;
            text-decoration: none;
            margin-left: 15px;
            cursor: pointer;
        }

        .navbar a.active {
            text-decoration: underline;
            font-weight: bold;
        }

        /* CONTENT */
        .container {
            padding: 30px;
            display: grid;
            gap: 20px;
            max-width: 800px;
            margin: auto;
        }

        .card {
            background: white;
            padding: 20px;
            border-radius: 8px;
            animation: fadeIn 0.4s ease;
        }

        button {
            margin-top: 10px;
            padding: 10px 15px;
            border: none;
            border-radius: 5px;
            background: #0077ff;
            color: white;
            cursor: pointer;
        }

        a.project-link {
            color: #0077ff;
            text-decoration: underline;
            cursor: pointer;
        }

        /* FOOTER */
        .footer {
            text-align: center;
            padding: 15px;
            background: #222;
            color: white;
            margin-top: 40px;
        }

        /* PAGINA’S */
        .page {
            display: none;
        }

        .page.active {
            display: block;
        }

        /* ANIMATIE */
        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(10px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
    </style>
</head>
<body>

    <!-- NAVBAR -->
    <header class="navbar">
        <h1>MijnSite</h1>
        <nav>
            <a id="homeLink" class="active">Home</a>
            <a id="aboutLink">Over</a>
        </nav>
    </header>

    <!-- HOME -->
    <main id="home" class="container page active">
        <section class="card">
            <h2>Welkom 👋</h2>
            <p>Dit is de homepagina, alles in één HTML-bestand.</p>
            <!-- Knop naar YouTube -->
            <button id="alertBtn">Klik mij</button>
            <!-- Klikbare tekst naar je live website -->
            <p>
                Bezoek ook mijn project: 
                <a class="project-link" href="https://MyronGaines.github.io/mijn-website/" target="_blank">
                    mijn-website
                </a>
            </p>
        </section>
    </main>

    <!-- ABOUT -->
    <main id="about" class="container page">
        <section class="card">
            <h2>Over</h2>
            <p>Dit is de tweede “pagina”, maar zonder nieuw bestand.</p>
        </section>
    </main>

    <!-- FOOTER -->
    <footer class="footer">
        © 2026 MijnSite
    </footer>

    <!-- JAVASCRIPT -->
    <script>
        // Navigatie tussen pagina’s
        const homeLink = document.getElementById("homeLink");
        const aboutLink = document.getElementById("aboutLink");

        const homePage = document.getElementById("home");
        const aboutPage = document.getElementById("about");

        homeLink.addEventListener("click", () => {
            homePage.classList.add("active");
            aboutPage.classList.remove("active");

            homeLink.classList.add("active");
            aboutLink.classList.remove("active");
        });

        aboutLink.addEventListener("click", () => {
            aboutPage.classList.add("active");
            homePage.classList.remove("active");

            aboutLink.classList.add("active");
            homeLink.classList.remove("active");
        });

        // Knop naar YouTube
        const alertBtn = document.getElementById("alertBtn");
        alertBtn.addEventListener("click", () => {
            window.open("https://www.youtube.com/@MyronGainesX", "_blank");
        });
    </script>

</body>
</html>
