## CT-R2-UNI-001 - Entidade cliente
Testar as validações dos campos referente ao cadastro de Cliente.
* **Versão**: 1.0.0 release 1
* **Analista**: Leandro Hinckel Silveira
* **Testador**:
* **Data de execução**:

## Pré-requisitos
1. Sistema operacional Windows 7.
2. Google Chrome, Mozilla Firefox e Internet explorer nas versões mais recentes.
3. Um usuário com login "vendedor", senha "12345678" vinculado a um funcionário com qualquer cargo.

## Passos
1. Autenticar-se com o usuário "vendedor" e senha "12345678".
 * O sistema autentica o usuário e exibe a página de minhas vendas.
2. Posicionar o ponteiro do mouse sobre o menu "Cliente".
 * O sistema exibe os sub-itens de menu "Cadastrar" e "Consultar".
3. Clicar no sub-item "Cadastrar" do menu "Cliente".
 * O sistema exibe a tela de "Formulário de Cliente".
4. Testar o preenchimento dos campos da tela conforme a tabela de entrada de dados.
 * O sistema executa as validações dos campos conforme o usuário digita.

## Tabela de entrada de dados
* **sucessoTest**: Todos os campos são validados corretamente, e com a cor de borda verde e habilitando a opção "Salvar"
 * **Campo nome**: Leandro
 * **Campo CPF**: 760.427.142-10
 * **Campo e-mail**: systock@gmail.com

* **cpfInvalidoTest**: O campo CPF fica com a borda vermelha, com a mensagem "O CPF é inválido" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
 * **Campo nome**: Leandro
 * **Campo CPF**: 296.978.229-41
 * **Campo e-mail**: systock@gmail.com

* **emailInvalidoTest1**: O campo E-mail fica com a borda vermelha, com a mensagem "O e-mail do cliente é inválido" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
 * **Campo nome**: Leandro
 * **Campo CPF**: 760.427.142-10
 * **Campo e-mail**: systock@

* **emailInvalidoTest2**: O campo E-mail fica com a borda vermelha, com a mensagem "O e-mail do cliente é inválido" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
 * **Campo nome**: Leandro
 * **Campo CPF**: 760.427.142-10
 * **Campo e-mail**: @gmail.com

* **emailInvalidoTest3**: O campo E-mail fica com a borda vermelha, com a mensagem "O e-mail do cliente é inválido" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
 * **Campo nome**: Leandro
 * **Campo CPF**: 760.427.142-10
 * **Campo e-mail**: systock@gmail.

* **emailInvalidoTest4**: O campo E-mail fica com a borda vermelha, com a mensagem "O e-mail do cliente é inválido" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
 * **Campo nome**: Leandro
 * **Campo CPF**: 760.427.142-10
 * **Campo e-mail**: @

* **nomeVazioTest**: O campo nome fica com a borda vermelha, com a mensagem "O nome do cliente é obrigatório" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
 * **Campo nome**: 
 * **Campo CPF**: 760.427.142-10
 * **Campo e-mail**: systock@gmail.com

* **nomeMinimoTest**: O campo nome fica com a borda vermelha, com a mensagem "O nome do cliente deve possuir entre 3 e 80 caracteres" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
 * **Campo nome**: Le
 * **Campo CPF**: 760.427.142-10
 * **Campo e-mail**: systock@gmail.com

* **nomeMaximoTest**: O campo nome fica com a borda vermelha, com a mensagem "O nome do cliente deve possuir entre 3 e 80 caracteres" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
 * **Campo nome**: NomeeNomeeNomeeNomeeNomeeNomeeNomeeNomeeNomeeNomeeNomeeNomeeNomeeNomeeNomeeNomeeeee
 * **Campo CPF**: 760.427.142-10
 * **Campo e-mail**: systock@gmail.com

* **cpfVazioTest**: O campo CPF fica com a borda vermelha, com a mensagem "O CPF do cliente é obrigatório" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
 * **Campo nome**: Leandro
 * **Campo CPF**: 
 * **Campo e-mail**: systock@gmail.com

* **emailVazioTest**: O campo nome fica com a borda vermelha, com a mensagem "O e-mail do cliente é obrigatório" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
 * **Campo nome**: Leandro
 * **Campo CPF**: 760.427.142-10
 * **Campo e-mail**: