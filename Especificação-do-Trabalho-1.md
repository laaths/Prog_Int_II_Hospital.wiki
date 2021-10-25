Este trabalho consiste no desenvolvimento dos serviços Web (Web Services RESTful) com persistência da nossa aplicação Web. O objetivo deste trabalho é permitir os alunos aplicarem os conceitos e funcionalidades do REST e dos padrões de persistência vistos em aula. Nesse trabalho, a ideia é realizar o back-end do trabalho para futuramente unificar com o front-end.

# Instruções gerais

O trabalho possui um tema livre com algumas restrições quanto às funcionalidades, ou seja, o(s) aluno(s) poderá(ão) trabalhar com um domínio de aplicação de seu interesse. 

Com base nessa especificação, o(s) aluno(s) (um a quatro alunos) deverá(ão) desenvolver o back-end da aplicação. Para isso, todos os Web Services devem ser implementados e testados - utilizando a ferramenta Postman (vista em aula). Os Web Services deverão contemplar pelo menos dois CRUD de entidades e uma funcionalidade específica (podendo ser mais, de acordo com o número de integrantes), e essas funcionalidades deverão persistir seus dados em um banco de dados.

Caso o aluno não tenha ideia de trabalho, o aluno deverá realizar a aplicação biblioteca descrito no anexo do Escopo do Trabalho (abaixo). Nesse caso, o trabalho deverá ser realizado individualmente ou em dupla.

A aplicação desenvolvida deverá contemplar alguns assuntos vistos em aula. Assim, a avaliação será baseada de acordo com as funcionalidades a serem desenvolvidas e com os conceitos de REST (vistos em aula) empregados para o desenvolvimento dessa aplicação.

## Avaliação

O conceito desse trabalho será baseado de acordo com as funcionalidades realizadas no trabalho e com os conceitos de Web Services RESTful e persistência empregados no trabalho. Abaixo segue a relação de conceitos e features a serem realizadas no trabalho:

### Conceito C

- Apresentação de forma clara (para o professor);

- Dois a quatro Web Services RESTful realizando CRUD funcionando de forma correta com persistência (no mínimo dois e um para cada aluno);

- Testes dos Web Services corretamente.

### Conceito B

* Realizar as tarefas para alcançar o conceito C;

* Realizar uma/duas funcionalidade(s) de negócio (ou CRUD) que manipule duas entidades simultaneamente na aplicação como um todo (utilizando Web Services de forma correta e adequada) - uma funcionalidade para um ou dois integrantes e duas funcionalidades para três ou quatro integrantes;

* Utilizar autenticação aplicando técnicas de segurança adequadamente (OAuth e JWT);

- Utilização de um sistema de controle de versão (ex: git) e de um ambiente de colaboração e gerenciamento de código baseado nesse controle de versão (ex: GitHub, Bitbucket). Caso o trabalho seja em grupo, a colaboração deve estar evidenciada;

- Modelagem apropriada dos Web Services (retorno dos status code correto);

### Conceito A

- Aplicação completa, realizando todas as funcionalidades do conceito B com regras de negócio aplicadas corretamente;

- Tratamento de erros, regras de negócio e exceções;

- Uma das seguintes funcionalidades não vistas em aula: Implantar os Web Services em um servidor na nuvem: Heroku, Digital Ocean, etc; Swagger; Testes Unitários para as regras de negócio.

### Apresentação e Entrega

O trabalho deverá ser realizado individualmente ou em grupo com até quatro alunos. Os alunos deverão apresentar o trabalho de forma online (ou na aula, caso tenhamos retornado). A entrega deverá ser realizada pelo Blackboard da disciplina, anexando o projeto em um arquivo zipado (zip) contendo o código fonte, os testes realizados no Postman (JSON) e o package.json (não relacionarem a pasta /node_modules). Caso o grupo tenha utilizado o GitHub, deverá relacionar o link como comentário na entrega. Caso o grupo tenha implantado a aplicação, relacionar também o link da aplicação implantada no servidor. Todos alunos deverão realizar a entrega e a ordem da apresentação vai depender da ordem de entrega de todos os integrantes do grupo

**Data de entrega e apresentação: 09/11**
