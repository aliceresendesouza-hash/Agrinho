# Agrinho
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Meu Projeto Agro</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>

    <header>
        <h1>Meu Projeto Agro</h1>
    </header>

    <main>
        <p>Bem-vindo ao projeto! Vamos construir algo incrível.</p>
    </main>

    <script src="js/script.js"></script>
</body>
</html>
/* Estilos Gerais */
body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background-color: #f4f7f5;
    color: #2c3e50;
    margin: 0;
    padding: 0;
    display: flex;
    flex-direction: column;
    min-height: 100vh;
}

header {
    background-color: #2e7d32;
    color: white;
    text-align: center;
    padding: 2rem 1rem;
}

header h1 {
    margin: 0;
    font-size: 2rem;
}

/* Container Principal */
.container {
    flex: 1;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 2rem;
}

.calculator-box {
    background: white;
    padding: 2.5rem;
    border-radius: 8px;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
    width: 100%;
    max-width: 450px;
}

.calculator-box h2 {
    margin-top: 0;
    color: #2e7d32;
    border-bottom: 2px solid #e8f5e9;
    padding-bottom: 0.5rem;
}

/* Formulários */
.input-group {
    margin-bottom: 1.5rem;
    display: flex;
    flex-direction: column;
}

.input-group label {
    margin-bottom: 0.5rem;
    font-weight: 600;
}

.input-group input {
    padding: 0.75rem;
    border: 1px solid #cccccc;
    border-radius: 4px;
    font-size: 1rem;
}

.input-group input:focus {
    outline: none;
    border-color: #2e7d32;
    box-shadow: 0 0 5px rgba(46, 125, 50, 0.3);
}

/* Botão */
button {
    width: 100%;
    padding: 0.75rem;
    background-color: #2e7d32;
    color: white;
    border: none;
    border-radius: 4px;
    font-size: 1rem;
    font-weight: bold;
    cursor: pointer;
    transition: background 0.2s;
}

button:hover {
    background-color: #1b5e20;
}

/* Resultado */
#resultado {
    margin-top: 1.5rem;
    padding: 1rem;
    background-color: #e8f5e9;
    border-left: 4px solid #2e7d32;
    border-radius: 4px;
}

.hidden {
    display: none;
}

footer {
    text-align: center;
    padding: 1rem;
    background-color: #2c3e50;
    color: #ecf0f1;
    font-size: 0.9rem;
}
// Aguarda o HTML carregar completamente
document.addEventListener('DOMContentLoaded', () => {
    const btnCalcular = document.getElementById('btn-calcular');
    const inputArea = document.getElementById('area');
    const inputDensidade = document.getElementById('densidade');
    const containerResultado = document.getElementById('resultado');
    const txtTotalSementes = document.getElementById('total-sementes');

    btnCalcular.addEventListener('click', () => {
        // Obtém os valores inseridos pelo usuário
        const areaHectares = parseFloat(inputArea.value);
        const densidadeM2 = parseFloat(inputDensidade.value);

        // Validação simples para evitar campos vazios ou negativos
        if (isNaN(areaHectares) || areaHectares <= 0 || isNaN(densidadeM2) || densidadeM2 <= 0) {
            alert('Por favor, insira valores válidos e maiores que zero.');
            return;
        }

        // Regra de Negócio: 1 Hectare = 10.000 metros quadrados
        const areaMetrosQuadrados = areaHectares * 10000;
        const totalSementes = areaMetrosQuadrados * densidadeM2;

        // Exibe o resultado formatado com separador de milhar
        txtTotalSementes.textContent = totalSementes.toLocaleString('pt-BR');
        
        // Remove a classe 'hidden' para mostrar o resultado na tela
        containerResultado.classList.remove('hidden');
    });
});
