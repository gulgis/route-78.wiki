Requisitos Funcionais
Código
Descrição
*RF1 O sistema poderá cadastrar/registrar os funcionários, onde será solicitado o nome, CPF, telefone, e endereço e será disponibilizado um login e uma senha para este funcionário onde este terá um tipo de acesso específico.
*RF2 O sistema poderá cadastrar/registrar os produtos (bikes), onde serão cadastradas novas bicicletas e será solicitado um modelo, modalidade, cor, aro, marcha, suspensão, preço da bike.


*RF3 O sistema poderá cadastrar as marcas, onde irá conter o código da marca e o nome da marca. 
*RF4 O sistema poderá cadastrar o cliente onde será solicitado o nome, CPF.
*RF5 O sistema deverá registrar as vendas dos produtos onde será solicitado a quantidade de produtos e respectivos códigos, hora da venda, valor total, valor recebido, código do funcionário que está realizando a venda e código do cliente que está realizando a compra.
*RF6 Funcionários – poderá ser alterado o nome, CPF, endereço e telefone, login e senha, se está ativo ou inativo e nível de acesso do funcionário (onde 1 é acesso total e 0 acesso parcial/limitado).


*RF7 Cliente - poderá ser alterado o nome, CPF, endereço e telefone.


*RF8 Bicicletas (Bikes) – poderá ser alterado o tipo do aro, cor, marcha, modalidade, modelo, preço, suspensão marca, e se a bike está disponível ou não.


*RF9 Marca – poderá ser alterado o nome da marca e se está ativa ou inativa.
*RF10 Os dados deste sistema não serão excluídos. Os dados serão armazenados dentro do banco como desativados, pois assim caso seja necessário recorrer a alguma informação de produto que não esteja mais a venda, funcionários que não estejam mais trabalhando na empresa, marcas de bikes que não se trabalha mais, os dados serão mantidos íntegros e acessíveis para o administrador ter um melhor controle e registro dos mesmos.


*RF1 Terá dentro do sistema relatórios dos:
Funcionários cadastrados na empresa/loja, onde serão apresentados o código do funcionário, nome, CPF, endereço, telefone e se este funcionário está ativo ou inativo.
Clientes cadastrados na loja, onde serão apresentados o código do cliente, nome, CPF, endereço e telefone.
Bikes cadastradas na loja, onde será apresentada a modelo, modalidade, cor, aro, marcha, suspensão, preço da bike e se está ativa ou inativa.
Marcas, onde será apresentado o nome da marca e se está ativa ou inativa.
Serão relatadas as vendas efetuadas relacionando qual o cliente efetuou a compra e qual o funcionário que realizou a venda da bike, hora, as bikes que foram vendidas, o valor total e valor recebido do cliente. 



Requisitos Não-Funcionais
Código
Descrição
* RNF1: No cadastro de clientes, colocar o CPF deve ser uma escolha opcional ao cliente.
* RNF2: O endereço e o telefone dos clientes não são campos obrigatórios. 
* RNF3: Os clientes podem possuir apenas um cadastro
* RNF4: Os clientes podem realizar mais de uma compra consecutiva.
* RNF5: Será permitido o cadastro de um endereço e um telefone por cliente
