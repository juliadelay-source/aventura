<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8">
  <title>Aventura Misteriosa</title>

  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #1e1e2f, #3a3a6a);
      color: white;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      text-align: center;
    }

    .container {
      max-width: 600px;
      padding: 20px;
    }

    h1 {
      font-size: 3em;
      margin-bottom: 20px;
    }

    p {
      font-size: 1.2em;
      margin-bottom: 40px;
      color: #ddd;
    }

    button {
      background-color: #ffcc00;
      border: none;
      padding: 15px 30px;
      font-size: 1.2em;
      border-radius: 10px;
      cursor: pointer;
      transition: 0.3s;
    }

    button:hover {
      background-color: #ffdb4d;
      transform: scale(1.05);
    }
  </style>
</head>

<body>
  <div class="container">
    <h1>🌟 Aventura Misteriosa 🌟</h1>
    <p>Prepare-se para uma jornada cheia de escolhas, segredos e desafios.</p>

    <button onclick="iniciarJogo()">Iniciar Aventura</button>
  </div>

  <script>
    function iniciarJogo() {
      // Aqui você pode levar para outra página ou começar a história
      window.location.href = "inicio.html";
    }
  </script>
</body>
</html>
