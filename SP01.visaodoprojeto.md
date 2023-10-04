# Visão de projeto #

Este wiki tem como objetivo a documentação da criação de um software desenvolvido pela empresa PDG reparações que permita ajudar diversas pessoas na resolução dos problemas nas suas habitações, neste caso  em todo o tipo de reparações.

Descrição do problema:
----------------------------------------------------
Milhares de pessoas passam por problemas nas suas habitações, sejam avarias de algum produto ou algum outro problema na sua casa, levando a uma serie de trabalhos para encontrar o profissional perfeito para resolver o seu problema, o que muitas vezes não é fácil, seja por:
* Falta de conhecimento de profissionais específicos para aquela reparação; 
* Pouco tempo para procurar.



Objetivos e benefícios:
-----------------------------------------------------
Com o nosso software, o cliente poderá usufruir de vários benefícios:
* Uma procura facilitada de profissionais que necessita;
* Facilitar a comunicação entre trabalhador/cliente;
* Resolução do problema no menor período de tempo possível;


Stakeholders:
-----------------------------------------------------
* Administradores da PDG( presidente e diretores executivos);
* Trabalhadores(os que se vão registar na aplicação e vão resolver os pedidos dos clientes);
* Clientes (os que vão utilizar a aplicação para fazer os pedidos);



Diagrama de Contexto:
-----------------------------------------------------
O diagrama de contexto, figura a seguir, mostra quem utilizará o sistema e seus principais componentes.

![Diagrama de Contexto](https://media.discordapp.net/attachments/1157683511751344148/1159119665986031638/image.png?ex=651eb9cf&is=651d684f&hm=fe8dfda105e72e3c883b9a2a91e18e53484c651654d7a302253eb4116f304dbe&=&width=1248&height=662)

Atores:
-----------------------------------------------------
* Cliente > Representa os utilizadores da aplicação/website, que necessitam de uma reparação na sua habitação, este tem de criar uma conta para poder ter acesso aos serviços e de seguida requisitar aquele que pretende.
* Gestor >  Representa quem faz toda a gestão do processo, não só profissional mas por todo o desenrolar do processo da reparação, assim como a cobrança e o pagamento ,ao cliente e trabalhador respetivamente.
* Profissional > Representa o trabalhador que irá executar o serviço pretendido pelo cliente.
* Sistema > Sistema externo utilizado pela empresa PDG Reparações para todo o aramazenamento de informação e para a autenticação do utilizador.

Componentes:
-----------------------------------------------------
O nosso sistema é constituído por 3 componentes principais.
* Escolha do tipo de reparação > Apresenta os tipos de reparação disponiveis ao cliente. Dentro do tipo de reparação escolhida, são apresentados os profissionais que realizam esse trabalho, onde pode escolher um profissional para o realizar.
* Gestão do processo de reparação > O gestor recebe relatórios sobre as interações entre os clientes e os profissionais, se necessário pode intervir em certas situações. Regista os pagamentos entre cliente e trabalhador.
* Receção do pedido de reparação > O trabalhador vai fornecer os dados sobre as reparações que realiza. Depois de um cliente selecionar o profissional, este vai receber os dados sobre a reparação.




[Voltar a pagina inicial](https://github.com/pedro28rei/repo_M05/wiki)