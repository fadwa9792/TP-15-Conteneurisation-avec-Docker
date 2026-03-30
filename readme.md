<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>TP 15 - Docker Spring Boot</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 40px;
            background-color: #f5f5f5;
            line-height: 1.6;
        }
        h1, h2, h3 {
            color: #2c3e50;
        }
        pre {
            background: #272822;
            color: #f8f8f2;
            padding: 10px;
            overflow-x: auto;
            border-radius: 5px;
        }
        code {
            color: #e74c3c;
        }
        .section {
            background: white;
            padding: 20px;
            margin-bottom: 20px;
            border-radius: 10px;
            box-shadow: 0 0 5px rgba(0,0,0,0.1);
        }
        .screenshot {
            border: 2px dashed #aaa;
            padding: 15px;
            text-align: center;
            margin-top: 10px;
            color: #777;
        }
    </style>
</head>

<body>

<h1>TP 15 – Conteneurisation Spring Boot avec Docker</h1>

<div class="section">
<h2> Objectif</h2>
<p>Conteneuriser une application Spring Boot et la déployer avec une base de données MySQL en utilisant Docker et Docker Compose.</p>
</div>





<div class="section">
<h2>🐳 Build Docker</h2>
<pre>docker build -t ens/springdocker:1.0 .</pre>
<div class="screenshot">
    <p><strong> Build Docker réussi</strong></p>
    <img src="screens/build.jpg" alt="docker build" width="700">
</div>
</div>

<div class="section">
<h2>🖼️ Vérification image</h2>
<pre>docker images</pre>
<div class="screenshot">
    <p></p>
    <img src="screens/docker-images.jpg" alt="docker screens" width="700">
</div>
</div>

<div class="section">
<h2>🧩 Docker Compose</h2>

<div class="section">
<div class="screenshot">
    <p></p>
    <img src="screens/docker-compose-up.jpg" alt="docker compose up" width="700">
</div>
</div>

<div class="section">
<h2>🔍 Conteneurs actifs</h2>
<pre>docker ps</pre>
<div class="screenshot">
    <p></p>
    <img src="screens/docker-compose-file.jpg" alt="docker ps" width="700">
</div>
</div>

<div class="section">
<h2> Docker Desktop</h2>
<div class="screenshot">
    <p></p>
    <img src="screens/docker-desktop.jpg" alt="docker desktop" width="700">
</div>
</div>

<div class="section">
<h2> Logs</h2>
<pre>docker-compose logs -f</pre>
<div class="screenshot">
    <p></p>
    <img src="screens/logs.jpg" alt="logs spring boot" width="700">
</div>
</div>





<div class="section">
<h2> Arrêt</h2>
<pre>docker-compose down</pre>
<div class="screenshot">
    <p><strong>📸 Arrêt des conteneurs</strong></p>
    <img src="screens/stop.jpg" alt="docker stop" width="700">
</div>
</div>

<div class="section">
<h2>📦 Docker Hub</h2>
<pre>
docker tag ens/springdocker:1.0 username/springdocker:1.0
docker push username/springdocker:1.0
</pre>
</div>


<div class="section">
<h2>👨‍💻 Auteur</h2>
<p>Nom : Boukarrnaoui fadwa</p>
</div>

</body>
</html>