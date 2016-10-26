## CT-R2-UNI-001 - Entidade cliente
Testar as validações dos campos referente ao cadastro de Cliente.
* **Versão**: 1.0.0 release 1
* **Analista**: Leandro Hinckel Silveira
* **Testador**:
* **Data de execução**:

## Pré-requisitos
1. Sistema operacional Windows 7.
2. Google Chrome, Mozilla Firefox e Internet explorer nas versões mais recentes.
3. Um usuário com login "admin", senha "12345678" vinculado a um funcionário com cargo "Administrador".
4. Um funcionário com nome "Leandro", CPF "463.061.876-77" e qualquer cargo.

## Passos
1. Autenticar-se com o usuário "admin" e senha "12345678".
 * O sistema autentica o usuário e exibe a página de minhas vendas.
2. Posicionar o ponteiro do mouse sobre o menu "Usuário".
 * O sistema exibe os sub-itens de menu "Cadastrar" e "Consultar".
3. Clicar no sub-item "Cadastrar" do menu "Usuário".
 * O sistema exibe a tela de "Formulário de Usuário".
4. Testar o preenchimento dos campos da tela conforme a tabela de entrada de dados.
 * O sistema executa as validações dos campos conforme o usuário digita.

## Tabela de entrada de dados
* **sucessoTest**: Todos os campos são validados corretamente, e com a cor de borda verde e habilitando a opção "Salvar"
    * **Campo login**: leandro
    * **Campo senha**: 12345678
    * **Campo confirmar senha**: 12345678
    * **Campo Encontrar funcionário**: Leandro - 46306187677

* **loginVazioTest**: O campo login fica com a borda vermelha, com a mensagem "O login é obrigatório" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
    * **Campo login**: 
    * **Campo senha**: 12345678
    * **Campo confirmar senha**: 12345678
    * **Campo Encontrar funcionário**: Leandro - 46306187677

* **loginInvalidoTest**: O campo login fica com a borda vermelha, com a mensagem "O login deve começar com pelo menos um caracter alfabetico e ter entre 3 e 16 caracteres alfanumericos" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
    * **Campo login**:
        * lea.
        * lea.nd
        * 1
        * 123
        * lea123.
        * lea123.a
    * **Campo senha**: 12345678
    * **Campo confirmar senha**: 12345678
    * **Campo Encontrar funcionário**: Leandro - 46306187677

* **loginMinimoTest**: O campo login fica com a borda vermelha, com a mensagem "O login deve possuir entre 3 e 16 caracteres" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
    * **Campo login**: le
    * **Campo senha**: 12345678
    * **Campo confirmar senha**: 12345678
    * **Campo Encontrar funcionário**: Leandro - 46306187677

* **loginMaximoTest**: O campo login fica com a borda vermelha, com a mensagem "O login deve possuir entre 3 e 16 caracteres" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
    * **Campo login**: leandrohinckelsilveira
    * **Campo senha**: 12345678
    * **Campo confirmar senha**: 12345678
    * **Campo Encontrar funcionário**: Leandro - 46306187677

* **senhaVaziaTest**: O campo senha fica com a borda vermelha, com a mensagem "A senha é obrigatória" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
    * **Campo login**: leandro
    * **Campo senha**: 
    * **Campo confirmar senha**: 
    * **Campo Encontrar funcionário**: Leandro - 46306187677

* **senhaMinimoTest**: O campo senha fica com a borda vermelha, com a mensagem "A senha deve possuir entre 8 e 32 caracteres" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
    * **Campo login**: leandro
    * **Campo senha**: 1234567
    * **Campo confirmar senha**: 
    * **Campo Encontrar funcionário**: Leandro - 46306187677

* **senhaMaximoTest**: O campo senha fica com a borda vermelha, com a mensagem "A senha deve possuir entre 8 e 32 caracteres" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
    * **Campo login**: leandro
    * **Campo senha**: 123456789012345678901234567890123
    * **Campo confirmar senha**: 
    * **Campo Encontrar funcionário**: Leandro - 46306187677

* **confirmacaoSenhaVaziaTest**: O campo senha fica com a borda vermelha, com a mensagem "A confirmação de senha é obrigatória" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
    * **Campo login**: leandro
    * **Campo senha**: 12345678
    * **Campo confirmar senha**: 
    * **Campo Encontrar funcionário**: Leandro - 46306187677

* **confirmacaoSenhaInvalidaTest**: O campo senha fica com a borda vermelha, com a mensagem "A confirmação deve ser igual a senha informada" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
    * **Campo login**: leandro
    * **Campo senha**: 12345678
    * **Campo confirmar senha**: 123
    * **Campo Encontrar funcionário**: Leandro - 46306187677

