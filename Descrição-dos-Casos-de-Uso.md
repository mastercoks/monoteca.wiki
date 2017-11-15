**Universidade Estadual do sudoeste da Bahia - UESB**<br>
**Departamento de Ciências Exatas e Tecnológicas - DCET**<br>
**Curso: Ciência da Computação**<br>
**Docente: Maísa Soares dos Santos Lopes**<br>
**Discentes:** <br>
	
* **[José Pedro Cavalcante Maioli Menezes](https://github.com/ma0li)**<br>
* **[Matheus Alves de Oliveira](https://github.com/Matheusalvz)**<br>
* **[Matheus Coqueiro Andrade](https://github.com/mastercoks)**<br>
* **[Yuri Rodrigues Santos Silva](https://github.com/yurirssilva)**

# INTRODUÇÃO

Este documento apresenta uma visão geral do sistema Monoteca, fornecendo aos desenvolvedores as informações necessárias para desenvolvê-lo, bem como para realizar teste, etc.

# VISÃO GERAL DO DOCUMENTO

**Descrição geral do sistema:** Contém uma visão geral do sistema como seus objetivos, forma de funcionamento e o tipo de pessoas que irão utilizá-lo.

**Casos de uso:** Define todo o sistema de maneira detalhada, suas etapas, seus atores e as ações, além das entradas e saídas de cada situação a ser implementada.

# DIAGRAMA DE CLASSE
![diagrama de classe](https://raw.githubusercontent.com/mastercoks/monoteca/coqueiro-branch/resources/Class%20Diagram0.jpg)

# DIAGRAMA DE CASO DE USO
![diagrama de caso de uso](https://raw.githubusercontent.com/mastercoks/monoteca/coqueiro-branch/resources/caso-de-uso.png)

# DESCRIÇÃO GERAL DO SISTEMA

A Monoteca trata-se de uma biblioteca virtual voltada para monografias de diversas áreas que podem ser acessadas por qualquer pessoa com fins estudantis. 

Utilizando este sistema um universitário também poderá cadastrar suas monografias através de um prévio cadastro contendo suas informações como nome completo, cpf, endereço, área na qual é formado assim como a instituição em que se formou. A partir de então o cadastro de sua monografia é feito descrevendo informações a seu respeito que facilitem sua prévia visualização. 

Tais cadastros são feitos de maneira rigorosa para garantir que outras pessoas estejam acessando um conteúdo seguro e confiável. Por este mesmo motivo o cadastro da monografia só pode ser feito pelo próprio autor.

# DESCRIÇÃO DOS CASOS DE USO

Definidos em níveis de navegação.

### Fazer Login

Para fazer o login é necessário colocar seu nome de usuário, escolhido na hora do cadastro, bem como sua senha para acessar o sistema. Este caso de uso permite o usuário pesquisar e visualizar as monografias disponíveis no site, podendo filtrar a busca como o visitante pode fazer. A diferença está no fato de que ele poderá cadastrar monografia(s).

**Prioridade:**
- [x] Essencial
- [ ] Importante
- [ ] Desejável

**Atores**: Usuário

**Entradas e pré-condições:** Fazer o login. O usuário precisa ter uma conta previamente cadastrada no sistema.

**Fluxo Principal:** 
1. O ator decide se autenticar no sistema. 
2. O sistema solicita as informações obrigatórias para a autenticação (email e senha)
3. O ator informa os dados de autenticação.
4. O sistema valida os dados de autenticação.
5. O sistema registra em histórico (log) a autenticação realizada pelo ator. Os seguintes dados são armazenados: usuário, grupo de usuário, data e hora.
6. O sistema habilita as ações relacionadas ao grupo de usuário ao qual pertence o ator. 
7. O sistema informa que a autenticação foi realizada com sucesso. O usuário é redirecionado para a tela de pós-login. O caso de uso se encerra. 

**Saídas e pós-condição:** Abrirá uma nova tela de navegação no modo autor para o usuário com opção de cadastrar, gerenciar ou pesquisar monografias.

**Fluxo Alternativo:** 
1. No passo 4 do Fluxo Principal, caso haja algum erro na autenticação relacionado aos dados informados o sistema informa o erro ao ator.
2. O fluxo retorna ao passo 2 do fluxo principal.

**Fluxo Alternativo 2:** 
1. No passo 1 do Fluxo Alternativo 1, caso aconteça o erro de autenticação após um número configurável de tentativas o sistema bloqueia o ator. 
2. O sistema registra em histórico (log) o bloqueio do ator. 
3. O sistema informa o bloqueio ao ator.

### Fazer cadastro

Este caso de uso permite o usuário se cadastrar. Para isso é necessário colocar suas informações como nome completo, CPF, curso, universidade, email (que funcionará como dado de login) e senha para acessar o sistema. 

**Prioridade:**
- [x] Essencial
- [ ] Importante
- [ ] Desejável

**Atores**: Visitante

**Entradas e pré-condições:** Escolher opção cadastrar-se.

**Fluxo Principal:** 
1. O ator decide cadastrar-se no sistema. 
2. O sistema solicita as informações obrigatórias para o cadastro (nome, email, CPF, instituição de ensino, curso e senha de no mínimo 8 caracteres)
3. O ator informa os dados pessoais e submete o formulário de cadastro.
4. O sistema valida os dados de cadastro.
5. O sistema informa ao ator que seu cadastro foi criado com sucesso. O visitante (agora usuário) é redirecionado para a tela de login. O caso de uso se encerra.

**Saídas e pós-condição:** Abrirá uma nova tela de login para o visitante (agora usuário).

**Fluxo Alternativo 1:** No passo 3 do fluxo principal, o sistema informa ao ator caso algum campo tenha sido deixado em branco OU o CPF informado estiver num formato inválido OU o email estiver num formato inválido OU senha informada seja inferior a 8 caracteres.

**Fluxo Alternativo 2:** No passo 4 do fluxo principal, o sistema informa ao ator caso já existir um cadastro com o CPF informado e redireciona o ator para a tela de login, onde ele poderá se autenticar ao iniciar o processo de recuperação de senha junto ao sistema.

### Pesquisar Monografias

Este caso de uso permite o usuário ou o visitante efetuar uma busca de monografia pelo título.

**Prioridade:**
- [x] Essencial
- [ ] Importante
- [ ] Desejável

**Atores:** Visitante, Usuário

**Entradas e pré-condições:** Escolher opção ‘Pesquisar monografias’.

**Fluxo Principal:**
1. Usuário ou visitante decide pesquisar uma monografia;
2. Atores são apresentados a um formulário de pesquisa por nome, autor ou palavras-chave;
3. Sistema retorna resultados de busca, se existentes. No topo da página, o campo de busca é mantido para uma nova pesquisa. No final dos resultados, há botões de navegação para página anterior, posterior, voltar à tela inicial do sistema.

**Saídas e pós-condição:** Abrirá uma nova tela com todas as monografias encontradas de acordo o filtro selecionado (nome, autor, palavras-chave. 

**Fluxo Alternativo 1:** No passo 3, sistema detecta busca vazia (ilegal) ou tentativas de invasão do sistema (SQL Injection, XSS, CRSF, LFI, RFI) e bloqueia requisição e IP do usuário/visitante.

### Cadastrar Monografia

Este caso de uso permite o usuário logado cadastrar uma monografia. Para isso é necessário especificar seu título, o autor, a categoria, bem como o resumo para pré-visualização, as palavras-chave para facilitar a busca e as citações.

**Prioridade:**
- [x] Essencial
- [ ] Importante
- [ ] Desejável

**Atores:** Usuário

**Entradas e pré-condições:** Escolher opção ‘Cadastrar monografia’.

**Saídas e pós-condição:** Abrirá uma nova tela para cadastrar uma nova monografia. Após o cadastro é gerado um ID, código de identificação único para cada documento.

**Fluxo Alternativo 1:**

**Fluxo Alternativo 2:**

### Gerenciar Monografia

Este caso de uso permite o usuário que tem monografias cadastradas gerenciá-las. Dentre as opções disponíveis está a de remover apenas uma ou apenas alterar alguma de suas informações.

**Prioridade:**
- [x] Essencial
- [ ] Importante
- [ ] Desejável

**Atores:** Usuário

**Entradas e pré-condições:** Escolher opção ‘Gerenciar monografias’.

**Saídas e pós-condição:** Abrirá uma nova tela de gerenciamento que exibe todas as monografias juntamente com a opção de editar ou remover.

**Fluxo Alternativo 1:**

**Fluxo Alternativo 2:**

### Alterar Informações

Este caso de uso permite o usuário editar uma monografia. Dentre as opções disponíveis está a de alterar quaisquer coisas exceto o conteúdo da mesma.

**Prioridade:**
- [ ] Essencial
- [x] Importante
- [ ] Desejável

**Atores:** Usuário

**Entradas e pré-condições:** Escolher opção ‘Editar monografia’.

**Saídas e pós-condição:** Abrirá uma nova tela para edição das informações que é possível alterar.

**Fluxo Alternativo 1:**

**Fluxo Alternativo 2:**

### Remover Monografia

Este caso de uso permite o usuário remover uma monografia.

**Prioridade:**
- [x] Essencial
- [ ] Importante
- [ ] Desejável

**Entradas e pré-condições:** Escolher opção ‘Remover monografia’.

**Saídas e pós-condição:** Abrirá uma nova tela confirmando e exclusão e posteriormente a mesma é removida do sistema.

### Exibir Monografia

Este caso de uso permite o usuário que efetuou uma pesquisa selecionar um dentre os resultados exibidos.

**Prioridade:**
- [x] Essencial
- [ ] Importante
- [ ] Desejável

**Entradas e pré-condições:** 

**Saídas e pós-condição:** 

**Fluxo Alternativo 1:**

**Fluxo Alternativo 2:**

### Reportar 

Neste caso de uso, o usuário que esteja cadastrado e logado no sistema poderá informar que existe algum problema na monografia selecionada.

**Prioridade:**
- [ ] Essencial
- [x] Importante
- [ ] Desejável

**Entradas e pré-condições:**

**Saídas e pós-condição:**

**Fluxo Alternativo 1:**

**Fluxo Alternativo 2:**

### Baixar Monografia

Este caso de uso permite o usuário fazer o download após visualização prévia do resumo.

**Prioridade:**
- [x] Essencial
- [ ] Importante
- [ ] Desejável

**Entradas e pré-condições:** 

**Saídas e pós-condição:** 

**Fluxo Alternativo 1:**

**Fluxo Alternativo 2:**