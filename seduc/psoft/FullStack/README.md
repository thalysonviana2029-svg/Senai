<h1><strong>Imagens das Requisições:</strong></h1>

<img width="1406" height="748" alt="Captura de tela 2026-12-08 103615" src="https://github.com/user-attachments/assets/d71664cf-1d1f-43c7-b4e1-eafcc2097124" />

<img width="1427" height="805" alt="Captura de tela 2026-12-08 103703" src="https://github.com/user-attachments/assets/5ef17c4b-de2e-41b6-80a8-13709607cee0" />

<img width="1433" height="787" alt="Captura de tela 2026-12-08 104120" src="https://github.com/user-attachments/assets/4a44b3f7-b03d-4139-8268-010b7bf47dd3" />

<img width="1434" height="779" alt="Captura de tela 2026-12-08 104145" src="https://github.com/user-attachments/assets/4d99536d-411f-42c2-81af-3d22c9c6d81b" />

<img width="1437" height="772" alt="Captura de tela 2026-12-08 104207" src="https://github.com/user-attachments/assets/11035dd9-b855-48d2-adf6-6f4c622aec08" />

<img width="1424" height="741" alt="Captura de tela 2026-12-08 135206" src="https://github.com/user-attachments/assets/357e40ca-c6b0-46bd-9367-4f746139e4ce" />

<hr></hr>

<h1><strong>Imagem do Navegador(tela login):</strong></h1>

<img width="1916" height="886" alt="Captura de tela 2026-12-09 092619" src="https://github.com/user-attachments/assets/f48ea32f-11b7-4f7a-98df-b8090482115b" />

<h1><strong>Imagens do Bando de Dados:</strong></h1>

<img width="1515" height="730" alt="Captura de tela 2026-12-09 092645" src="https://github.com/user-attachments/assets/7fee04f8-a765-4fd9-bf6d-061f79651edf" />

<img width="1519" height="637" alt="Captura de tela 2026-12-09 092703" src="https://github.com/user-attachments/assets/e15bd1c8-7a2c-47cc-813b-54fcf3b7cfa6" />

<h1><strong>Códigos do Front-End:</strong></h1>

<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cadastro de Usuários</title>
    <link rel="stylesheet" href="css/cadastro.css">
    <script src="js/script.js" defer></script>
</head>
<body>
    <main class="container">
        <header>
            <h1>Cadastro de Usuários</h1>
            <p>Exemplo de FullStack de tela de cadastro de usuários</p>

        </header>

        <section class="cadastrar">
            <label for="login">Login: </label>
            <input type="text" id="login" maxlength="120">

            <label for="senha">Senha: </label>
            <input type="password" id="senha">

            <div class="botoes">
                    <button type="submit" id="btnCadastrar">Cadastrar Usuário</button>
                    <button type="button" id="btnCancelar" class="secundario" hidden>Cancelar</button>
            </div>

            <div class="titulo-lista">
                <h2>Usuários cadastrados</h2>
                <button type="button" id="btnAtualizar" class="secundario">Atualizar lista</button>
            </div>
        </section>

    </main>
    
</body>
</html>
