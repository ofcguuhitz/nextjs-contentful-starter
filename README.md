<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Arreios Profissionais para Agricultores</title>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family: 'Poppins', sans-serif;
}

body{
    background-color:#ffffff;
    color:#3e2a1f;
}

header{
    background:#4e342e;
    padding:20px;
    text-align:center;
    color:white;
}

header img{
    max-width:150px;
    margin-bottom:10px;
}

.hero{
    padding:60px 20px;
    text-align:center;
    background:#f5f1ed;
}

.hero h1{
    font-size:36px;
    margin-bottom:20px;
}

.hero p{
    font-size:18px;
    margin-bottom:30px;
}

.btn{
    background:#6d4c41;
    color:white;
    padding:15px 30px;
    border:none;
    border-radius:5px;
    text-decoration:none;
    font-weight:600;
    transition:0.3s;
}

.btn:hover{
    background:#4e342e;
}

.section{
    padding:60px 20px;
    max-width:1000px;
    margin:auto;
}

.section h2{
    text-align:center;
    margin-bottom:30px;
}

.benefits{
    display:grid;
    grid-template-columns: repeat(auto-fit, minmax(250px,1fr));
    gap:20px;
}

.card{
    background:#f5f1ed;
    padding:20px;
    border-radius:8px;
}

.offer{
    text-align:center;
    background:#6d4c41;
    color:white;
    padding:50px 20px;
}

.offer h2{
    margin-bottom:20px;
}

.whatsapp-float{
    position:fixed;
    bottom:20px;
    right:20px;
    background:#25D366;
    color:white;
    padding:15px 20px;
    border-radius:50px;
    text-decoration:none;
    font-weight:bold;
    box-shadow:0 4px 10px rgba(0,0,0,0.3);
}

footer{
    background:#4e342e;
    color:white;
    text-align:center;
    padding:20px;
    margin-top:40px;
}

@media(max-width:768px){
    .hero h1{
        font-size:28px;
    }
}
</style>
</head>

<body>

<header>
    <!-- COLOQUE SUA LOGO AQUI -->
    <img src="logo.png" alt="Logo da Empresa">
    <h2>Arreios Profissionais</h2>
</header>

<section class="hero">
    <h1>Arreios Resistentes para o Dia a Dia no Campo</h1>
    <p>Conforto para o cavalo, segurança para o agricultor e durabilidade que aguenta o trabalho pesado.</p>
    <a href="https://wa.me/5599991846049" class="btn">Falar no WhatsApp</a>
</section>

<section class="section">
    <h2>Por que escolher nossos arreios?</h2>
    <div class="benefits">
        <div class="card">
            <h3>Couro de Alta Qualidade</h3>
            <p>Material resistente, feito para durar anos no campo.</p>
        </div>
        <div class="card">
            <h3>Conforto para o Animal</h3>
            <p>Design pensado para não machucar e aumentar o rendimento.</p>
        </div>
        <div class="card">
            <h3>Ideal para Agricultores</h3>
            <p>Projetado especialmente para quem trabalha diariamente com cavalos.</p>
        </div>
    </div>
</section>

<section class="offer">
    <h2>Garanta já o seu arreio!</h2>
    <p>Atendemos todo o Brasil. Enviamos para todas as plataformas de venda.</p>
    <br>
    <a href="https://wa.me/5599991846049" class="btn">Solicitar Orçamento</a>
</section>

<a href="https://wa.me/5599991846049" class="whatsapp-float">
    WhatsApp
</a>

<footer>
    © 2026 - Todos os direitos reservados
</footer>

</body>
</html>
