# TestesCypress

O que a página faz?
Permite cadastrar nome, email, usuário e senha
Mostra mensagens claras de erro e sucesso
Exibe todos os cadastros em uma lista dinâmica
Impede cadastros duplicados
Possui um botão para limpar toda a lista

Testes criados no Cypress

Foram desenvolvidos 5 testes:
Carregamento inicial
Confere se tudo aparece na tela como deveria.

Campos obrigatórios
Garante que o sistema avise quando o usuário tenta enviar o formulário vazio.

Cadastro funcionando
Preenche o formulário e verifica se o cadastro entra na lista.

Evitar duplicados
Confere se o sistema bloqueia cadastrar a mesma pessoa duas vezes.

Limpar lista
Testa o botão que apaga todos os cadastros.

Como rodar os testes no Cypress
Abra o Cypress
No terminal, dentro da pasta do projeto:
npx cypress open


Isso vai abrir a interface gráfica do Cypress.

Selecione o tipo de teste
Clique em E2E Testing (teste de ponta a ponta)
Escolha um navegador disponível (Chrome, Edge, Firefox)

Escolha o arquivo de teste
Na tela principal do Cypress, você verá a lista de testes disponíveis.
Clique no arquivo:
cadastro.cy.js
Isso vai abrir a página de teste e começar a execução.

Observe os testes sendo executados
O Cypress vai:
Abrir sua página no navegador escolhido
Simular cliques e digitação no formulário
Verificar mensagens de erro e sucesso
Adicionar cadastros à lista
Testar duplicados e limpar a lista


Verifique os resultados
Cada teste será marcado com V se passou
E com X se houver algum erro
Você pode clicar em cada teste para ver passo a passo das ações e prints automáticos do estado da página.

Fechar e abrir o Cypress novamente com npx cypress open
