**Api de Endereco**

Api para consultar o endereço com base no cep.

**Estratégia utilizada**

A estratégia utilizada para o desenvolvimento da aplicação foi entender a necessidade do problema em questão, quebrar ele em pequenos problemas, e assim, ir modelando a aplicação com base neles, até resolver o problema como um todo.

**Arquitetura**

A arquitetura utilizada para o desenvolvimento da aplicação foi a em camadas. A qual possui 4 camadas, sendo controller, service, repository e entity.

O controller é o responsável por gerenciar as requisições e as respostas do fluxos, service é responsável por toda regra de negócio, repository é responsável pelas operações no banco de dados e a entity que é a representação da entidade(tabela do banco de dados na aplicação).


**Padrões**
- DTO - Data Transfer Object (DTO) é um padrão de projetos, que é utilizado para transportar informações(dados) entre diferentes aplicações, contextos, instâncias ou processos. 
- TDD - Desenvolvimento Orientado por Testes (Test Driven Development). A aplicação foi desenvolvida com base nos testes que foram escritos antes do fluxo da aplicação, baseando-se em pequenos ciclos de repetições.
- SOLID - Consiste em 5 princípios(Princípio da responsabilidade única, Princípio Aberto-Fechado, Princípio da substituição de Liskov, Princípio da Segregação da Interface e Princípio da inversão da dependência) que otimiza o desenvolvimento da aplicação, tornando fácil manter e estender o projeto.
- Clean Code - Consiste em utilizar técnicas simples de programação, o que facilita a escrita, leitura e manutenção do código. 

**Dados Mocados**

Os dados foram mocados no banco de dados em memória, o h2, pois sua configuração é simples, o que facilitou o desenvolvimento dos fluxos e testes da aplicação.

O usuário para testar a aplicação:

 email: usuario@teste.com
 senha: Usuario123