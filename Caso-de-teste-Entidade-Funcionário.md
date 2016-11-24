## CT-R5-UNI-001 - Entidade Funcionário
Testar as validações dos campos referente ao cadastro de Funcionário.
* **Versão**: 1.0.0 release 1
* **Analista**: Leandro Hinckel Silveira
* **Testador**:
* **Data de execução**:

## Pré-requisitos
1. Sistema operacional Windows 7.
2. Google Chrome, Mozilla Firefox e Internet explorer nas versões mais recentes.
3. Um usuário com login "admin", senha "12345678" vinculado a um funcionário com cargo "Administrador".

## Passos
1. Autenticar-se com o usuário "admin" e senha "12345678".
 * O sistema autentica o usuário e exibe a página de minhas vendas.
2. Posicionar o ponteiro do mouse sobre o menu "Funcionário".
 * O sistema exibe os sub-itens de menu "Cadastrar" e "Consultar".
3. Clicar no sub-item "Cadastrar" do menu "Funcionário".
 * O sistema exibe a tela de "Formulário de Funcionário".
4. Testar o preenchimento dos campos da tela conforme a tabela de entrada de dados.
 * O sistema executa as validações dos campos conforme o usuário digita.

## Tabela de entrada de dados
* **sucessoTest**: Todos os campos são validados corretamente, e com a cor de borda verde e habilitando a opção "Salvar".
    * **Campo nome**: Leandro
    * **Campo cpf**: 204.267.623-39
    * **Combo cargo**: Cargo: Vendedor

* **nomeVazioTest**: O campo nome fica com a borda vermelha, com a mensagem "O nome do funcionário é obrigatório" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
    * **Campo nome**:
    * **Campo cpf**: 204.267.623-39
    * **Combo cargo**: Cargo: Vendedor

* **nomeMinimoTest**: O campo nome fica com a borda vermelha, com a mensagem "O nome do funcionário deve possuir entre 3 e 80 caracteres" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
    * **Campo nome**: Le
    * **Campo cpf**: 204.267.623-39
    * **Combo cargo**: Cargo: Vendedor

* **nomeMaximoTest**: O campo nome fica com a borda vermelha, com a mensagem "O nome do funcionário deve possuir entre 3 e 80 caracteres" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
    * **Campo nome**: NomeeNomeeNomeeNomeeNomeeNomeeNomeeNomeeNomeeNomeeNomeeNomeeNomeeNomeeNomeeNomeeeee
    * **Campo cpf**: 204.267.623-39
    * **Combo cargo**: Cargo: Vendedor

* **cpfVazioTest**: O campo nome fica com a borda vermelha, com a mensagem "O CPF do funcionário é obrigatório" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
    * **Campo nome**: Leandro
    * **Campo cpf**: 
    * **Combo cargo**: Cargo: Vendedor

* **cpfInvalidoTest**: O campo nome fica com a borda vermelha, com a mensagem "O CPF é inválido" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
    * **Campo nome**: Leandro
    * **Campo cpf**: 204.268.828-89
    * **Combo cargo**: Cargo: Vendedor