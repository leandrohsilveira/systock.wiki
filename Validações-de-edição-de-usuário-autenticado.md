## CT-R7-UNI-001 - Validações de edição de usuário autenticado 
Testar as validações dos campos na página de alterar dados do usuário autenticado 
* **Versão**: 1.0.0 release 1
* **Analista**: Leandro Hinckel Silveira
* **Testador**:
* **Data de execução**:

## Pré-requisitos
1. Sistema operacional Windows 7.
2. Google Chrome, Mozilla Firefox e Internet explorer nas versões mais recentes.
3. Um usuário com login "vendedor", senha "12345678" vinculado a um funcionário com qualquer cargo.

> OBS: o nome do funcionário vinculado ao usuário "vendedor" é relevante para o teste e será referenciado como "NOME_DO_FUNCIONARIO"

## Passos
1. Autenticar-se com o usuário "vendedor" e senha "12345678".
 * O sistema autentica o usuário e exibe a página de minhas vendas.
2. Posicionar o ponteiro do mouse sobre o menu "Olá, NOME_DO_FUNCIONARIO".
 * O sistema exibe os sub-itens de menu "Editar meu usuário", "Trocar senha" e "Logout".
3. Clicar no sub-item "Editar meu usuário".
 * O sistema exibe a tela de "Meus dados".
4. Marcar a opção "Alterar senha".
 * O sistema habilita, abaixo da opção marcada, 3 novos campos chamados "Senha atual", "Nova senha" e "Confirmar senha".
5. Testar o preenchimento dos campos da tela conforme a tabela de entrada de dados.
 * O sistema executa as validações dos campos conforme o usuário digita.

## Tabela de entrada de dados
* **sucessoTest**: Todos os campos são validados corretamente, e com a cor de borda verde e habilitando a opção "Salvar"
    * **Campo nome**: Teste
    * **Campo senha atual**: 12345678
    * **Campo nova senha**: 87654321
    * **Campo confirmar senha**: 87654321

* **senhaAtualVaziaTest**: O campo senha atual fica com a borda vermelha, com a mensagem "A senha atual é obrigatória" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
    * **Campo nome**: Teste
    * **Campo senha atual**:
    * **Campo nova senha**: 87654321
    * **Campo confirmar senha**: 87654321

* **senhaAtualMinimoTest**: O campo senha atual fica com a borda vermelha, com a mensagem "A senha atual deve possuir entre 8 e 32 caracteres" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
    * **Campo nome**: Teste
    * **Campo senha atual**: 1234567
    * **Campo nova senha**: 87654321
    * **Campo confirmar senha**: 87654321

* **senhaAtualMaximoTest**: O campo senha atual fica com a borda vermelha, com a mensagem "A senha atual deve possuir entre 8 e 32 caracteres" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
    * **Campo nome**: Teste
    * **Campo senha**: 123456789012345678901234567890123
    * **Campo nova senha**: 87654321
    * **Campo confirmar senha**: 87654321

* **novaSenhaVaziaTest**: O campo nova senha fica com a borda vermelha, com a mensagem "A nova senha é obrigatória" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
    * **Campo nome**: Teste
    * **Campo senha atual**: 12345678
    * **Campo nova senha**:
    * **Campo confirmar senha**:

* **novaSenhaMinimoTest**: O campo nova senha fica com a borda vermelha, com a mensagem "A nova senha deve possuir entre 8 e 32 caracteres" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
    * **Campo nome**: Teste
    * **Campo senha atual**: 12345678
    * **Campo nova senha**: 1234567
    * **Campo confirmar senha**:

* **novaSenhaMaximoTest**: O campo nova senha fica com a borda vermelha, com a mensagem "A nova senha deve possuir entre 8 e 32 caracteres" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
    * **Campo nome**: Teste
    * **Campo senha atual**: 12345678
    * **Campo nova senha**: 123456789012345678901234567890123
    * **Campo confirmar senha**:

* **confirmacaoSenhaVaziaTest**: O campo senha fica com a borda vermelha, com a mensagem "A confirmação de senha é obrigatória" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
    * **Campo nome**: Teste
    * **Campo senha atual**: 12345678
    * **Campo nova senha**: 87654321
    * **Campo confirmar senha**:

* **confirmacaoSenhaInvalidaTest**: O campo senha fica com a borda vermelha, com a mensagem "A confirmação deve ser igual a nova senha informada" abaixo e o botão de salvar fica desabilitado impedindo o cadastro. Os demais campos são validados corretamente.
    * **Campo nome**: Teste
    * **Campo senha atual**: 12345678
    * **Campo nova senha**: 87654321
    * **Campo confirmar senha**: 123