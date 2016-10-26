## CT-R1-UNI-001 - Cadastrar produto
Testar as validações dos campos referente ao cadastro de Produto.
* **Versão**: 1.0.0 release 1
* **Analista**: Leandro Hinckel Silveira
* **Testador**:
* **Data de execução**:

## Pré-requisitos
1. Sistema operacional Windows 7.
2. Google Chrome, Mozilla Firefox e Internet explorer nas versões mais recentes.
3. Um usuário com login "gerente", senha "12345678" vinculado a um funcionário com cargo de "Gerente".

## Passos
1. Autenticar-se com o usuário "gerente" e senha "12345678".
 * O sistema autentica o usuário e exibe a página de minhas vendas.
2. Posicionar o ponteiro do mouse sobre o menu "Produto".
 * O sistema exibe os sub-itens de menu "Cadastrar" e "Consultar".
3. Clicar no sub-item "Cadastrar" do menu "Produto".
 * O sistema exibe a tela de "Formulário de Produto".
4. Testar o preenchimento dos campos da tela conforme a tabela de entrada de dados.
 * O sistema executa as validações dos campos conforme o usuário digita.

## Tabela de entrada de dados
* **sucessoTest**: Todos os campos são validados corretamente, e com a cor de borda verde e habilitando a opção "Salvar"
 * **Campo descrição**: Samsung Galaxy S4
 * **Campo preço**: R$ 4.000,00
 * **Campo quantidade**: 5

* **sucessoSemEstoqueTest**: Todos os campos são validados corretamente, e com a cor de borda verde e habilitando a opção "Salvar"
 * **Campo descrição**: Samsung Galaxy S4
 * **Campo preço**: R$ 4.000,00
 * **Campo quantidade**: 0

* **descricaoVaziaTest**: O campo descrição fica com a borda vermelha, com a mensagem "A descrição do produto é obrigatória" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
 * **Campo descrição**:
 * **Campo preço**: R$ 4.000,00
 * **Campo quantidade**: 5

* **precoVazioTest**: O campo preço fica com a borda vermelha, com a mensagem "O preço do produto é obrigatório" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
 * **Campo descrição**: Samsung Galaxy S7
 * **Campo preço**:
 * **Campo quantidade**: 5

* **quantidadeVaziaTest**: O campo quantidade fica com a borda vermelha, com a mensagem "A quantidade do produto é obrigatória" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
 * **Campo descrição**: Samsung Galaxy S7
 * **Campo preço**: R$ 4.000,00
 * **Campo quantidade**:

* **precoZeroTest**: O campo preço fica com a borda vermelha, com a mensagem "O preço do produto deve ser superior a 0,01" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
 * **Campo descrição**: Samsung Galaxy S7
 * **Campo preço**: R$ 0,00
 * **Campo quantidade**: 5

* **precoNegativoTest**: O campo preço fica com a borda vermelha, com a mensagem "O preço do produto deve ser superior a 0,01" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
 * **Campo descrição**: Samsung Galaxy S7
 * **Campo preço**: -R$ 50,00
 * **Campo quantidade**: 5

* **quantidadeNegativaTest**: O campo quantidade fica com a borda vermelha, com a mensagem "A quantidade do produto não pode ser inferior a zero" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
 * **Campo descrição**: Samsung Galaxy S7
 * **Campo preço**: R$ 4.000,00
 * **Campo quantidade**: -1