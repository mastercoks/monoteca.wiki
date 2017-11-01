# INTRODUÇÃO

Este documento apresenta uma visão geral do sistema Monoteca, fornecendo aos desenvolvedores as informações necessárias para desenvolvê-lo, bem como para realizar teste, etc.

# VISÃO GERAL DO DOCUMENTO

**Descrição geral do sistema:** Contém uma visão geral do sistema como seus objetivos, forma de funcionamento e o tipo de pessoas que irão utilizá-lo.

**Casos de uso:** Define todo o sistema de maneira detalhada, suas etapas, seus atores e as ações, além das entradas e saídas de cada situação a ser implementada.

# CASO DE USO
![caso de uso](https://raw.githubusercontent.com/mastercoks/monoteca/coqueiro-branch/resources/caso-de-uso.png)

# DESCRIÇÃO GERAL DO SISTEMA

A Monoteca trata-se de uma biblioteca virtual voltada para monografias de diversas áreas que podem ser acessadas por qualquer pessoa com fins estudantis. 

Utilizando este sistema um universitário também poderá cadastrar suas monografias através de um prévio cadastro contendo suas informações como nome completo, cpf, endereço, área na qual é formado assim como a instituição em que se formou. A partir de então o cadastro de sua monografia é feito descrevendo informações a seu respeito que facilitem sua prévia visualização. 

Tais cadastros são feitos de maneira rigorosa para garantir que outras pessoas estejam acessando um conteúdo seguro e confiável. Por este mesmo motivo o cadastro da monografia só pode ser feito pelo próprio autor.

# DESCRIÇÃO DOS CASOS DE USO

Definidos em níveis de navegação.

### Fazer Login

Para fazer o login é necessário colocar seu nome de usuário, escolhido na hora do cadastro, bem como sua senha para acessar o sistema. Este caso de uso permite o usuário pesquisar e visualizar as monografias disponíveis no site, podendo filtrar a busca como o visitante pode fazer. A diferença está no fato de que ele poderá cadastrar monografia(s).

### Fazer cadastro

Este caso de uso permite o usuário se cadastrar. Para isso é necessário colocar suas informações como nome completo, CPF, curso, universidade e finalmente escolher um nome de usuário, que pode ser o próprio e-mail, e senha para acessar o sistema. 

### Pesquisar Monografias

Este caso de uso permite o usuário ou o visitante efetuar uma busca de monografia pelo título.

### Cadastrar Monografia

Este caso de uso permite o usuário logado cadastrar uma monografia. Para isso é necessário especificar seu título, o autor, a categoria, bem como o resumo para pré-visualização, as palavras-chave para facilitar a busca e as citações.

### Gerenciar Monografia

Este caso de uso permite o usuário que tem monografias cadastradas gerenciá-las. Dentre as opções disponíveis está a de remover apenas uma ou apenas alterar alguma de suas informações.

### Alterar Informações

Este caso de uso permite o usuário editar uma monografia. Dentre as opções disponíveis está a de alterar quaisquer coisas exceto o conteúdo da mesma.

### Remover Monografia

Este caso de uso permite o usuário remover uma monografia.

### Exibir Monografia

Este caso de uso permite o usuário que efetuou uma pesquisa selecionar um dentre os resultados exibidos.

### Reportar 

Neste caso de uso, o usuário que esteja cadastrado e logado no sistema poderá informar que existe algum problema na monografia selecionada.

### Baixar Monografia

Este caso de uso permite o usuário fazer o download após visualização prévia do resumo.
