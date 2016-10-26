### Descrição
* **ID**: EU-R4-001
* **Titulo**: Cadastrar venda
* **Assunto**: Confirmar cadastro da venda
* **Requisito**: R4 - Manter venda

### Objetivo
Como um Vendedor, escolher a situação da venda (aberta ou concluida) e confirmar o cadastro;

### Conversação

1. O vendedor seleciona uma opção do combo de "Situação", localizado abaixo dos totais da venda, as opções são:
    * venda aberta;
    * venda concluída;
2. o sistema atualiza as validações dos campos da venda conforme a opção selecionada no combo "Situação" conforme **RN001**;
3. o vendedor pressiona a tecla "Enter" ou clica no botão "Salvar";
4. o sistema redireciona para a página de "Consultar vendas" exibindo a mensagem "Os dados da venda foram salvos com sucesso";

#### Validações:
* **RN001**: Se a opção "venda concluída" for selecionada, o campo "Encontrar cliente..." passa a ser obrigatório, e o botão "Salvar" será habilitado apenas quando um item for adicionado na venda, e o cliente for selecionado.

### Confirmação
O sistema redirecionou para a URL "https://systock.herokuapp.com/#/app/vendas" (Consultar vendas), exibindo a mensagem "Os dados da venda foram salvos com sucesso" e a venda recém cadastrada aparece em primeiro na tabela.