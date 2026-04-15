# html-JAVASCRIPT  
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portfólio Pessoal</title>
    <style>
        /* Resetando margens e preenchimentos */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        /* Estilo geral */
        body {
            font-family: Arial, sans-serif;
            background-color: #f0f0f0;
            color: #333;
        }

        /* Cabeçalho */
        header {
            background-color: #4CAF50;
            padding: 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        header .logo h1 {
            color: white;
        }

        header nav ul {
            list-style: none;
            display: flex;
        }

        header nav ul li {
            margin-left: 20px;
        }

        header nav ul li a {
            color: white;
            text-decoration: none;
            font-weight: bold;
        }

        /* Seções */
        section {
            padding: 40px;
            margin: 20px 0;
        }

        section h2 {
            font-size: 2em;
            margin-bottom: 20px;
        }

        .projeto {
            display: inline-block;
            width: 45%;
            margin-right: 5%;
            text-align: center;
        }

        .projeto img {
            width: 100%;
            height: auto;
            border-radius: 8px;
        }

        /* Formulário de Contato */
        form label {
            display: block;
            margin: 10px 0 5px;
        }

        form input {
            width: 100%;
            padding: 10px;
            margin-bottom: 20px;
            border: 1px solid #ccc;
            border-radius: 4px;
        }

        form button {
            padding: 10px 20px;
            background-color: #4CAF50;
            color: white;
            border: none;
            border-radius: 4px;
            cursor: pointer;
        }

        form button:hover {
            background-color: #45a049;
        }

        /* Responsividade */
        @media (max-width: 768px) {
            header {
                flex-direction: column;
                align-items: flex-start;
            }

            header nav ul {
                flex-direction: column;
            }

            .projeto {
                width: 100%;
                margin-right: 0;
            }

            form {
                width: 100%;
            }
        }
    </style>
</head>
<body>

    <header>
        <div class="logo">
            <h1>Meu Portfólio</h1>
        </div>
        <nav>
            <ul>
                <li><a href="#sobre">Sobre</a></li>
                <li><a href="#projetos">Projetos</a></li>
                <li><a href="#contato">Contato</a></li>
            </ul>
        </nav>
    </header>

    <section id="sobre">
        <h2>Sobre Mim</h2>
        <p>Olá, sou um desenvolvedor web apaixonado por criar soluções criativas na web.</p>
    </section>

    <section id="projetos">
        <h2>Meus Projetos</h2>
        <div class="projeto">
            <img src="https://via.placeholder.com/400x300" alt="Projeto 1">
            <p>Projeto 1 - Descrição breve</p>
        </div>
        <div class="projeto">
            <img src="https://via.placeholder.com/400x300" alt="Projeto 2">
            <p>Projeto 2 - Descrição breve</p>
        </div>
    </section>

    <section id="contato">
        <h2>Contato</h2>
        <form>
            <label for="nome">Nome:</label>
            <input type="text" id="nome" name="nome" required>
            <label for="email">Email:</label>
            <input type="email" id="email" name="email" required>
            <button type="submit">Enviar</button>
        </form>
    </section>

    <footer>
        <p>&copy; 2026 Meu Portfólio | Todos os direitos reservados.</p>
    </footer>

    <script>
        // Interatividade do formulário
        document.querySelector("form").addEventListener("submit", function(event) {
            event.preventDefault();  // Impede o envio real do formulário
            alert("Formulário enviado com sucesso!");
        });
    </script>

</body>
</html>
