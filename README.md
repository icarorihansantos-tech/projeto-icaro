<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Super Votação - Start</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>Painel de Interação Interativo</h1>
        <p>Vote no seu tema favorito do Start!</p>
    </header>

    <main>
        <section class="card-container">
            <article class="card">
                <h2>Desenvolvimento Web</h2>
                <p>Aprenda a criar sites incríveis do zero.</p>
                <div class="contador-votos">
                    Votos: <span id="votos-web">0</span>
                </div>
                <button class="btn-votar" onclick="votar('web')">Votar em Web</button>
            </article>

            <article class="card">
                <h2>Ciência de Dados</h2>
                <p>Explore o universo dos dados e IA.</p>
                <div class="contador-votos">
                    Votos: <span id="votos-dados">0</span>
                </div>
                <button class="btn-votar" onclick="votar('dados')">Votar em Dados</button>
            </article>
        </section>
    </main>

    <footer>
        <p>&copy; 2026 Alura Start. Desenvolvido com foco em acessibilidade.</p>
    </footer>

    <script src="script.js"></script>
</body>
</html>
/* Reset básico e tipografia */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

body {
    background-color: #f4f4f9;
    color: #333;
    display: flex;
    flex-direction: column;
    min-height: 100vh;
}

header, footer {
    background-color: #4A148C; /* Roxo Alura */
    color: white;
    text-align: center;
    padding: 1.5rem;
}

/* Flexbox no container principal */
.card-container {
    display: flex;
    justify-content: center;
    align-items: center;
    flex-wrap: wrap; /* Quebra linha se não couber na tela */
    gap: 20px;
    padding: 40px 20px;
    flex: 1; /* Garante que o main ocupe o espaço restante */
}

/* Estilo dos Cards */
.card {
    background: white;
    border-radius: 8px;
    box-shadow: 0 4px 8px rgba(0,0,0,0.1);
    padding: 20px;
    width: 280px;
    text-align: center;
    transition: transform 0.2s;
}

.card:hover {
    transform: translateY(-5px);
}

.contador-votos {
    font-size: 1.2rem;
    font-weight: bold;
    margin: 15px 0;
    color: #4A148C;
}

.btn-votar {
    background-color: #00C853; /* Verde de ação */
    color: white;
    border: none;
    padding: 10px 20px;
    border-radius: 5px;
    cursor: pointer;
    font-weight: bold;
    font-size: 1rem;
    width: 100%;
}

.btn-votar:hover {
    background-color: #00E676;
}

/* Foco visível para acessibilidade */
.btn-votar:focus {
    outline: 3px solid #FFD600;
}
// Objeto para armazenar o estado da aplicação (os votos)
let placarVotos = {
    web: 0,
    dados: 0
};

// Função principal de votação
function votar(tecnologia) {
    // Validação de segurança simples (Lógica Condicional)
    if (placarVotos[tecnologia] >= 10) {
        alert("Limite de 10 votos atingido para esta categoria!");
        return; // Interrompe a função
    }

    // Incrementa o contador do objeto
    placarVotos[tecnologia]++;

    // Manipulação do DOM: Atualiza o texto na tela
    if (tecnologia === 'web') {
        const spanWeb = document.getElementById('votos-web');
        spanWeb.textContent = placarVotos.web;
    } else if (tecnologia === 'dados') {
        const spanDados = document.getElementById('votos-dados');
        spanDados.textContent = placarVotos.dados;
    }

    // Feedback visual opcional no console
    console.log(`Voto computado para ${tecnologia}. Total atual: ${placarVotos[tecnologia]}`);
}
