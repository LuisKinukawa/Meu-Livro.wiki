## Cadastro na plataforma

Nome de caso de uso: Cadastro na plataforma

Atores envolvidos: Doador, Leitor, Sebo

Descrição: Criação de conta na plataforma

Regras de negócio: Contas são criadas após validação de email

Pré-condições: Formulário de criação de conta

Pós-condições: Usuário cadastrado 

### Fluxo Principal

Leitor/Doador/Sebo: 

      1- Preenche informações como nome, senha, tipo( leitor, doador, sebo) email e endereço
      
      4- Responde email de confirmação

Sistema: 
      2- Verifica se o email e nome não estão cadastrados

      3- Manda email de confirmação para usuário

      5- Cadastra usuário

### Fluxo Alternativo (email já cadastrado)

Leitor/Doador/Sebo: 

      1- faz login na plataforma
      

Sistema: 

      2- Verifica se login e senha estão corretos

 
## Cadastro de livros para doação

Nome de caso de uso: Cadastro de livros

Atores envolvidos: Doador, Sebo

Descrição: Cadastro de livros para doação

Regras de negócio: Livros são cadastrados após confirmação via email

Pré-condições: Formulário de cadastro de livro

Pós-condições: Livro cadastrado 

### Fluxo Principal

Doador/Sebo: 
      1- Preenche informações do livro como nome, autor, gênero e estado de conservação
      
      2- Posta fotos do livro

      4- Responde email de confirmação

Sistema: 

      3- Manda email de confirmação para usuário

      5- Cadastra livro


### Fluxo Alternativo (livro já cadastrado)

Sistema: 
      1- Envia notificação que um exemplar do livro já foi cadastrado pelo usuário 
      
      2- Pede para usuário verificar se quer cadastrar outra unidade

      4- Cadastra livro

Doador/Sebo: 

      3- Confirma cadastro de outra unidade


## Envio de livros

Nome de caso de uso: Envio de livros

Atores envolvidos: Doador, Sebo e Leitor

Descrição: Envio de livros para leitor

Regras de negócio: Leitor deve solicitar envio de livro

Pré-condições: Livro deve estar cadastrado e disponível

Pós-condições: Livro enviado 

### Fluxo Principal

Leitor: 
      
      1- Envia solicitação para receber livro
      
      4- Confirma com doador a forma de envio

Doador/Sebo: 

      2- Confirma interesse do leitor

      3- Combina com leitor a forma de envio e endereço

      5- Envia livro

## Recebimento de livros


Nome de caso de uso: Recebimento de livros

Atores envolvidos: Doador, Sebo e Leitor

Descrição: Recebimento de livros 

Regras de negócio: Doador/Sebo deve ter enviado livro a ser doado

Pré-condições: Leitor solicitou envio e doador enviou

Pós-condições: Livro recebido 

### Fluxo Principal

Doador/Sebo: 
      
      1- Envia livro para leitor
      
Leitor: 

      2- Recebe o livro

### Fluxo Alternativo (Não recebimento de livro)

Leitor: 
      
      1- Indica para doador que livro não chegou no prazo

Doador/Sebo: 

      2- Verifica com transportadora

      3- Informa leitor sobre novo prazo


## Avaliação do doador e do livro


Nome de caso de uso: Avaliação de livro recebido

Atores envolvidos: Leitor

Descrição: Leitor avalia o estado do livro e o doador

Regras de negócio: Leitor deve ter recebido livro

Pré-condições: Recebimento cadastrado no sistema

Pós-condições: Livro avaliado 

### Fluxo Principal

Leitor: 
      
      1- Recebe livro
      
      2- Preenche avaliação do livro e doador com informações como notas de 1 a 5 para estado do livro e nota de 1 a 5 para doador

Sistema: 

      3- Confirma avaliação do leitor

