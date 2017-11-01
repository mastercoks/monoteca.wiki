# INTRODUÇÃO

Este documento especifica as regras negociais da Monoteca fornecendo aos
desenvolvedores e testadores as informações necessárias para o projeto e
implementação, assim como para a realização dos testes e homologação do
Sistema, no que tange às regras de negócio.

# REGRAS​ ​DE​ ​NEGÓCIO

## SEGURANÇA​ ​E​ ​ÁREA​ ​RESTRITA

**RN[2.1.1]​ ​-​ ​Tipo​ ​de​ ​Documento​ ​Recebido**

Para o funcionamento da Monoteca, o sistema deverá permitir o cadastro de
monografias no formato PDF, as quais receberão numeração automática.

**RN[2.1.2]​ ​-​ ​Rota​ ​de​ ​armazenamento**

Para o funcionamento da Monoteca, o Administrador do Sistema deverá definir
as rotas de armazenamento dos arquivos recebidos, podendo ser a alteradas
posteriormente.

## USUÁRIOS

**RN[2.2.1]​ ​-​ ​Cadastrar​ ​Usuário**

Todo usuário deve se cadastrar no sistema para ter permissões especiais.

**RN[2.2.2]​ ​-​ ​Preenchimento​ ​obrigatório**

Todos os campos do cadastro são obrigatórios.

**RN[2.2.3]​ ​-​ ​Perfil​ ​de​ ​Acesso​ ​ao​ ​Upload**

Somente usuários com perfil cadastrado no sistema terão acesso ao módulo de
upload e gerenciamento de monografias.

**RN[2.2.4]​ ​-​ ​Cadastro​ ​de​ ​Senha**

O usuário deverá cadastrar uma senha de no mínimo 6 e no máximo 8 caracteres. A
senha não poderá conter dados que estejam presentes no cadastro do usuário.

**RN[2.2.6]​ ​-​ ​Diretivas​ ​de​ ​Senha**

A senha deverá seguir requisitos de complexidade:

* O campo senha não poderá aceitar os comandos copiar e colar;
* O campo senha não poderá ficar em branco;
* Deve conter pelo menos dois números.

**RN[2.2.7]​ ​-​ ​Regra​ ​de​ ​Preenchimento**

Para que sejam aceitos, o campo “Nome” deverá conter no mínimo 8 caracteres e o
campo “e-mail” deverá conter um domínio.

**RN[2.2.8]​ ​-​ ​Alteração​ ​do​ ​Cadastro**

O cadastro poderá ser atualizado quando houver alteração dos dados do usuário.
Todos os campos estarão habilitados para atualização, exceto os campos Nome e
CPF.

**RN[2.2.9]​ ​-​ ​Exclusão​ ​de​ ​Cadastro**

O usuário terá seu cadastro excluído se permanecer inativo por um longo período de
tempo e não possui nenhum arquivo no sistema.

## ​LOGAR​ ​NO​ ​SISTEMA

**RN[2.3.1]​ ​-​ ​Acesso​ ​ao​ ​Sistema**

Para utilizar os módulos do sistema, o usuário deverá efetuar o login.

**RN[2.3.2]​ ​-​ ​Preenchimento​ ​obrigatório**

Deverá obrigatoriamente preencher os campos usuário e senha.

**RN[2.3.3]​ ​-​ ​Validação**

Os dados informados nos campos usuário e senha deverão ser validados junto ao
cadastro de usuários no banco de dados.

## MONOGRAFIAS​ ​RECEBIDAS

**RN[2.4.1]​ ​–​ ​Inclusão​ ​de​ ​arquivos​ ​recebidos**

Apenas usuários cadastrados no sistema podem ter seus arquivos incluídos no
sistema.

**RN[2.4.2]​ ​–​ ​Qualidade​ ​do​ ​arquivo**

O arquivo deve ser digitalizado e legível.

**RN[2.4.3]​ ​–​ ​Duplicidade​ ​do​ ​arquivo**

O sistema não poderá permitir a duplicidade de monografias.

**RN[2.4.3]​ ​–​ ​Confiabilidade​ ​do​ ​arquivo**

O sistema deve permitir que apenas arquivos que se tratem de monografias sejam
publicados. Qualquer outro tipo deve ser rejeitado.

A confiabilidade poderá ser definida pelos próprios visitantes. Para isso deve ser
disponibilizada uma forma de avaliar o conteúdo em questão.

**RN[2.4.3]​ ​–​ ​Software​ ​necessário**

É necessário que exista um leitor PDF instalado na máquina, preferencialmente o
Adobe Reader, com o objetivo de permitir a visualização dos arquivos.

## PESQUISA​ ​DE​ ​MONOGRAFIAS

**RN[2.5.1]​ ​–​ ​Consulta​ ​e​ ​Download**

Qualquer indivíduo, registrado ou não no sistema, pode fazer a busca bem como o
Download das monografias.