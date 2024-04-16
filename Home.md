Welcome to the AulaFront wiki!

Formulario
html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Formulário da Empresa</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="container">
    <h1>Formulário da Empresa</h1>
    <form id="formulario" onsubmit="enviarFormulario(event)">
      <label for="nome">Nome:</label>
      <input type="text" id="nome" name="nome" required>
      
      <label for="email">E-mail:</label>
      <input type="email" id="email" name="email" required>
      
      <label for="ambiente">Ambiente:</label>
      <select id="ambiente" name="ambiente">
        <option value="interno">Interno</option>
        <option value="externo">Externo</option>
      </select>
      
      <label for="cardapio">Cardápio:</label>
      <input type="text" id="cardapio" name="cardapio" required>
      
      <label for="mesa">Mesa:</label>
      <input type="number" id="mesa" name="mesa" required>

      <button type="submit">Enviar</button>
    </form>
    <p id="mensagem"></p>
  </div>

  <script src="script.js"></script>
</body>
</html>

css
body {
  font-family: Arial, sans-serif;
}

.container {
  max-width: 400px;
  margin: 0 auto;
}

label, input, select, button {
  display: block;
  margin-bottom: 10px;
}

button {
  padding: 5px 10px;
  cursor: pointer;
}

js

function enviarFormulario(event) {
  event.preventDefault(); // Impede o envio do formulário padrão
  var formulario = document.getElementById("formulario");
  var mensagem = document.getElementById("mensagem");
  var dados = new FormData(formulario);

  // Enviar dados para o servidor (simulação)
  setTimeout(function() {
    mensagem.textContent = "O formulário foi enviado com sucesso!";
    formulario.reset();
  }, 1000);
}

calculadora
html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Calculadora</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="container">
    <h1>Calculadora</h1>
    <input type="number" id="numero1" placeholder="Número 1">
    <select id="operacao">
      <option value="soma">Soma</option>
      <option value="subtracao">Subtração</option>
    </select>
    <input type="number" id="numero2" placeholder="Número 2">
    <button onclick="calcular()">Calcular</button>
    <p id="resultado"></p>
  </div>

  <script src="script.js"></script>
</body>
</html>

css
body {
  font-family: Arial, sans-serif;
}

.container {
  max-width: 400px;
  margin: 0 auto;
  text-align: center;
}

input, select, button {
  margin: 10px;
  padding: 5px;
}

button {
  cursor: pointer;
}

js
function calcular() {
  var numero1 = parseFloat(document.getElementById("numero1").value);
  var operacao = document.getElementById("operacao").value;
  var numero2 = parseFloat(document.getElementById("numero2").value);
  var resultado = 0;

  if (operacao === "soma") {
    resultado = numero1 + numero2;
  } else if (operacao === "subtracao") {
    resultado = numero1 - numero2;
  }

  document.getElementById("resultado").innerText = "Resultado: " + resultado;
}
