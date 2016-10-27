## CT-R8-UNI-001 - Validações de login
Testar as validações dos campos na página de login
* **Versão**: 1.0.0 release 1
* **Analista**: Leandro Hinckel Silveira
* **Testador**:
* **Data de execução**:

## Pré-requisitos
1. Sistema operacional Windows 7.
2. Google Chrome, Mozilla Firefox e Internet explorer nas versões mais recentes.

## Passos
1. Acessar o sistema desautenticado.
 * O sistema exibe a página "Login".
5. Testar o preenchimento dos campos da tela conforme a tabela de entrada de dados.
 * O sistema executa as validações dos campos conforme o usuário digita.

## Tabela de entrada de dados
* **sucessoTest**: Todos os campos são validados corretamente, ficam com a cor de borda verde e habilitando a opção "Login"
    * **Campo login**: admin
    * **Campo senha**: 12345678

* **novaSenhaVaziaTest**: O campo login fica com a borda vermelha, com a mensagem "O login é obrigatório" abaixo e o botão de "Login" fica desabilitado impedindo a autenticação. Os demais campos são validados corretamente.
    * **Campo login**: 
    * **Campo senha**: 12345678

* **novaSenhaVaziaTest**: O campo senha fica com a borda vermelha, com a mensagem "A senha é obrigatória" abaixo e o botão de "Login" fica desabilitado impedindo a autenticação. Os demais campos são validados corretamente.
    * **Campo login**: admin
    * **Campo senha**: