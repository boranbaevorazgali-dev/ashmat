<!DOCTYPE html>
<html lang="uz">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Matematika Dunyosi</title>
    <script src="https://polyfill.io/v3/polyfill.min.js?features=es6"></script>
    <script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
    
    <style>
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; line-height: 1.6; margin: 0; padding: 0; background-color: #f4f7f6; }
        header { background: #2c3e50; color: white; padding: 20px; text-align: center; }
        nav { background: #34495e; padding: 10px; text-align: center; }
        nav a { color: white; margin: 0 15px; text-decoration: none; font-weight: bold; }
        .container { max-width: 900px; margin: 20px auto; padding: 20px; background: white; border-radius: 8px; box-shadow: 0 0 10px rgba(0,0,0,0.1); }
        h2 { color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 5px; }
        .formula-box { background: #e8f4fd; padding: 15px; border-left: 5px solid #3498db; margin: 15px 0; font-size: 1.2em; }
        .footer { text-align: center; padding: 20px; color: #7f8c8d; font-size: 0.9em; }
        button { background: #27ae60; color: white; border: none; padding: 10px 20px; cursor: pointer; border-radius: 5px; }
        button:hover { background: #2ecc71; }
    </style>
</head>
<body>

<header>
    <h1>Matematika O'rganish Markazi</h1>
    <p>Formulalar va interaktiv misollar</p>
</header>

<nav>
    <a href="#algebra">Algebra</a>
    <a href="#geometriya">Geometriya</a>
    <a href="#kalkulyator">Kalkulyator</a>
</nav>

<div class="container">
    <section id="algebra">
        <h2>Algebra: Kvadrat tenglamalar</h2>
        <p>Kvadrat tenglamaning umumiy ko'rinishi quyidagicha:</p>
        <div class="formula-box">
            $$ax^2 + bx + c = 0$$
        </div>
        <p>Uning diskriminanti va ildizlarini topish formulalari:</p>
        <p>$$D = b^2 - 4ac$$</p>
        <p>$$x_{1,2} = \frac{-b \pm \sqrt{D}}{2a}$$</p>
    </section>

    <section id="geometriya">
        <h2>Geometriya: Pifagor teoremasi</h2>
        <p>To'g'ri burchakli uchburchakda gipotenuza kvadrati katetlar kvadratlarining yig'indisiga teng:</p>
        <div class="formula-box">
            $$a^2 + b^2 = c^2$$
        </div>
    </section>

    <section id="kalkulyator">
        <h2>Sodda Kalkulyator</h2>
        <input type="number" id="num1" placeholder="Son 1">
        <input type="number" id="num2" placeholder="Son 2">
        <button onclick="calculate()">Qo'shish</button>
        <p id="result">Natija: </p>
    </section>
</div>

<div class="footer">
    &copy; 2024 Matematika Sayti. Barcha huquqlar himoyalangan.
</div>

<script>
    function calculate() {
        const n1 = parseFloat(document.getElementById('num1').value);
        const n2 = parseFloat(document.getElementById('num2').value);
        if(!isNaN(n1) && !isNaN(n2)) {
            document.getElementById('result').innerText = "Natija: " + (n1 + n2);
        } else {
            alert("Iltimos, sonlarni kiriting!");
        }
    }
</script>

</body>
</html>
