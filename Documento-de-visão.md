**Universidade Estadual do sudoeste da Bahia - UESB**<br>
**Departamento de Ciências Exatas e Tecnológicas - DCET**<br>
**Curso: Ciência da Computação**<br>
**Docente: Maisa**<br>
**Discentes:** <br>
	
* **[José Pedro Cavalcante Maioli Menezes](https://github.com/ma0li)**<br>
* **[Matheus Alves de Oliveira](https://github.com/Matheusalvz)**<br>
* **[Matheus Coqueiro Andrade](https://github.com/mastercoks)**<br>
* **[Yuri Rodrigues Santos Silva](https://github.com/yurirssilva)**

# TESTE DE SOFTWARE: DOCUMENTO DE VISÃO

## Introdução
A Monoteca trata-se de uma biblioteca virtual voltada para monografias de diversas áreas que podem ser acessadas por qualquer pessoa com fins estudantis. <br>
Utilizando este sistema um universitário também poderá cadastrar suas monografias através de um prévio cadastro contendo suas informações como nome completo, cpf, endereço, área na qual é formado assim como a instituição em que se formou. A partir de então o cadastro de sua monografia é feito descrevendo informações a seu respeito que facilitem sua prévia visualização. <br>
Tais cadastros são feitos de maneira rigorosa para garantir que outras pessoas estejam acessando um conteúdo seguro e confiável. Por este mesmo motivo o cadastro da monografia só pode ser feito pelo próprio autor.

## Definição do Problema
Considerando o fato de que as bibliotecas convencionais exigem o deslocamento, o que resulta em determinadas limitações, uma biblioteca virtual tende a solucionar tais problemas uma vez que pode ser acessada de qualquer lugar. <br>
Outro fato é que as monografias de qualidade que podem contribuir para diversos fins muitas vezes não podem ser ‘acessadas’ facilmente. Uma vez que esses arquivos se encontram no sistema, qualquer um pode acessar, contribuindo ainda mais para disseminação do conhecimento e aprendizagem.

## Stakeholders
Na engenharia de requisitos, os stakeholders são definidos como pessoas ou organizações que serão afetadas pelo sistema e que direta ou indiretamente tem influência sobre os requisitos.<br>
Basicamente, os stakeholders do projeto Monoteca podem ser divididos em dois grupos: os desenvolvedores, responsáveis pelo projeto e desenvolvimento de artefatos do sistema e os usuários finais, que utilizarão o sistema já desenvolvido.
* Desenvolvedores: Gerente do Projeto, Programador, Analista de Sistemas.
* Usuários Finais: Todos aqueles que farão download e upload de arquivo.

| Nome 	| Descrição 	| Responsabilidades 	|
|----------------------	|-------------------------------------------------------------------------------------------------------------------------------	|------------------------------------------------------------------------------------------------	|
| Gerente de projeto 	| É o responsável pela garantir a qualidade do produto ou serviço de software. 	| Acompanhar o projeto, provendo as informações necessárias para o desenvolvimento da aplicação. 	|
| Programador 	| Especialista no desenvolvimento da aplicação. 	| Desenvolver o software de acordo os requisitos. 	|
| Testador de Software 	| É responsável por todas as atividades dentro do processo de desenvolvimento que garantem a qualidade e eficiência do sistema. 	| Efetuar testes com o objetivo de encontrar todas as falhas existentes no software. 	|

Definição dos Requisitos
REQUISITOS FUNCIONAIS (CASOS DE USO)
Definidos em níveis de navegação.
Tela inicial
[RF001] Modo de Navegação
Descrição do caso de uso: Deve permitir que o usuário escolha se deseja apenas visualizar as monografias do site, fazer o login ou efetuar um cadastro, caso ainda não tenha, para ter opções adicionais. 
Prioridade:
⌧
Essencial
◻
Importante
◻
Desejável
Entradas e pré-condições: Acessar o site.
Saídas e pós-condição: Abrirá uma nova tela de acordo a opção do usuário.

[RF002] Visitante
Descrição do caso de uso: Permite o usuário pesquisar e visualizar as monografias disponíveis no site, podendo filtrar a busca por título, data de publicação, autor, área ou ID (código de identificação único de cada monografia).
Prioridade:
⌧
Essencial
◻
Importante
◻
Desejável
Entradas e pré-condições: Escolher opção visitante.
Saídas e pós-condição: Abrirá uma nova tela de navegação no modo visitante para o usuário. 

[RF003] Cadastro
Descrição do caso de uso: Permite o usuário se cadastrar. Para isso é necessário colocar suas informações como nome completo, endereço, curso, universidade e finalmente escolher um nome de usuário e senha para acessar o sistema. 
Prioridade:
⌧
Essencial
◻
Importante
◻
Desejável
Entradas e pré-condições: Escolher opção cadastrar-se.
Saídas e pós-condição: Abrirá uma nova tela de navegação no modo visitante para o usuário.

[RF004] Login
Descrição do caso de uso: Nesta etapa o usuário deve logar-se. Para isso é necessário colocar seu nome de usuário, escolhido na hora do cadastro, bem como sua senha para acessar o sistema. Este caso de uso permite o usuário pesquisar e visualizar as monografias disponíveis no site, podendo filtrar a busca como o visitante pode fazer. A diferença está no fato de que ele poderá cadastrar sua(s) monografia(s).
Prioridade:
⌧
Essencial
◻
Importante
◻
Desejável
Entradas e pré-condições: Fazer o login.
Saídas e pós-condição: Abrirá uma nova tela de navegação no modo autor para o usuário com opção de cadastrar, gerenciar ou pesquisar monografias.

[RF005] Cadastrar Monografia
Descrição do caso de uso: Permite o usuário logado cadastrar uma monografia. Para isso é necessário especificar seu título, o autor (próprio usuário), a categoria, bem como o resumo para pré-visualização, as palavras-chave para facilitar a busca e as citações.
Prioridade:
⌧
Essencial
◻
Importante
◻
Desejável
Entradas e pré-condições: Escolher opção ‘Cadastrar monografia’.
Saídas e pós-condição: Abrirá uma nova tela para cadastrar uma nova monografia. Após o cadastro é gerado um ID, código de identificação único para cada documento.

[RF006] Gerenciar Monografia
Descrição do caso de uso: Permite o usuário que tem monografias cadastradas gerenciá-las. Dentre as opções disponíveis está a de remover apenas uma ou todas elas do sistema ou apenas editar suas informações.
Prioridade:
⌧
Essencial
◻
Importante
◻
Desejável
Entradas e pré-condições: Escolher opção ‘Gerenciar monografias’.
Saídas e pós-condição: Abrirá uma nova tela de gerenciamento que exibe todas as monografias juntamente com a opção de editar ou remover.

[RF007] Editar Monografia
Descrição do caso de uso: Permite o usuário editar uma monografia. Dentre as opções disponíveis está a de alterar quaisquer coisas exceto o conteúdo da mesma.
Prioridade:
□
Essencial
⌧
Importante
◻
Desejável
Entradas e pré-condições: Escolher opção ‘Editar monografia’.
Saídas e pós-condição: Abrirá uma nova tela para edição das informações que é possível alterar.

[RF008] Remover Monografia
Descrição do caso de uso: Permite o usuário remover uma monografia.
Prioridade:
⌧
Essencial
□
Importante
◻
Desejável
Entradas e pré-condições: Escolher opção ‘Remover monografia’.
Saídas e pós-condição: Abrirá uma nova tela confirmando e exclusão e posteriormente a mesma é removida do sistema.

[RF009] Pesquisar monografias
Descrição do caso de uso Permite o usuário ou o visitante efetuar uma busca pelo título.
Prioridade:
⌧
Essencial
◻
Importante


□
Desejável
Entradas e pré-condições: Escolher opção ‘Pesquisar monografias’.
Saídas e pós-condição: Abrirá uma nova tela com todas as monografias encontradas de acordo os títulos. 
[RF010] Visualizar mais populares
Descrição do caso de uso: Permite o usuário ou o visitante ver as monografias mais populares baseando-se na busca de outras pessoas.
Prioridade:
⌧
Essencial
◻
Importante


□
Desejável
Entradas e pré-condições: Escolher opção ‘Pesquisar monografias’.
Saídas e pós-condição: Abrirá uma nova tela com todas as monografias encontradas de acordo os títulos. 



[RF011] Filtrar Pesquisa
Descrição do caso de uso: Permite o usuário ou o visitante efetuar uma busca mais refinada com escolha por palavra-chave, data de publicação, nome do autor, área ou pelo ID.
Prioridade:
◻
Essencial
◻
Importante


⌧
Desejável
Entradas e pré-condições: Escolher opção ‘Filtrar Pesquisa’.
Saídas e pós-condição: Abrirá uma nova tela com todas as monografias encontradas de acordo os parâmetros de busca definidos. 

[RF012] Download
Descrição do caso de uso: Permite o usuário fazer o download após prévia do resumo.
Prioridade:
⌧
Essencial
◻
Importante


□
Desejável
Entradas e pré-condições: Escolher opção ‘Download’.
Saídas e pós-condição: Abrirá uma nova tela confirmando a opção de download. 

REQUISITOS NÃO FUNCIONAIS

[NF001] Tempo de Resposta
Descrição do caso de uso: O sistema deve responder rapidamente garantido que o usuário possa navegar de maneira mais pratica entre as monografias.
Prioridade:
⌧
Essencial
◻
Importante


□
Desejável

[NF002] Interface intuitiva amigável
Descrição do caso de uso: A interface deve ser intuitiva, pois se trata de um sistema aberto que poderá ser acessado por pessoas que não possuem grande domínio da informática. Também deve ser amigável, pois está voltado para os jovens universitário que sempre buscam informações em monografias. 
Prioridade:
□
Essencial
⌧
Importante


□
Desejável
















[NF003] Segurança
Descrição do caso de uso: Deve-se garantir a segurança nos conteúdos. Por este motivo o upload de uma monografia deve ser feito pelo seu próprio autor, garantindo-se a confiabilidade das informações.
Prioridade:
□
Essencial
⌧
Importante


□
Desejável

[NF004] Compatibilidade
Descrição do caso de uso: Deve-se pensar na compatibilidade, pois o sistema será acessado em diferentes sistemas operacionais e dispositivos moveis.
Prioridade:
⌧
Essencial
◻
Importante


□
Desejável

Visão Geral – Escopo
Este projeto contemplará funcionalidades da visão do vendedor já citadas na seção de requisitos.
Uma visão geral do escopo será melhor detalhada após entrevista com a cliente, visando melhor entendimento dos requisitos solicitados. 

Gerenciamento de Requisitos
O gerenciamento de mudanças de requisitos trata as seguintes etapas:
O cliente solicita uma mudança de requisito à fábrica;
O responsável da fábrica por receber essa mudança sugerida é o Analista de Sistemas;
O Analista de Sistemas juntamente com o Gerente de Projeto analisarão tal mudança e avaliarão o impacto da mesma no sistema;
O Gerente do Projeto juntamente com o cliente negociam a mudança pretendida;
Como resultado dessa negociação ocorrerá ou não a mudança solicitada.


