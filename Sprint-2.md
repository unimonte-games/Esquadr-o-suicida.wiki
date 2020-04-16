### Visão isométrica 
Foi bem complicado conseguir ajustar a câmera do projeto de uma forma que ficasse bem útil ao nosso tipo de Gameplay, levando em consideração que os jogos Roguelike tendem a serem voltados para a Plataforma 2D.  Por tanto, pesquisas foram feitas e o jogo **Utopia 9** foi o primeiro contato com esse gênero no mundo do 3D. 

![](https://i.ytimg.com/vi/RKmCQ3OzEOY/maxresdefault.jpg) 

O Utopia 9, acabou que nos inspirou na questao de efeitos visuais, pois o jogo que realmente nos deu alguma luz para onde seguirmos foi o **Dual Shot**, um roguelike 3D com uma mecânica diferenciada.

![](https://i.ytimg.com/vi/UZW3gwLzkJc/maxresdefault.jpg)

Além de ajudar na questão de movimento de câmera do projeto, também foi um divisor de águas sobre o entorno do cenário. Decidimos deixar "escuro" também e as transições indiretas para cada sala. Inicialmente, era para ser um projeto totalmente procedural, mas abortamos essa ideia para não ter que explorar recursos e mecânicas que não tínhamos experiencia, então o fechamos a ideia no que era realmente possível no nosso nível e tempo de projeto. 

### Git Hub

Começamos a utilizar o Git hub no Sprint 2. Fizemos uma reunião para essa escolha de usar o Git Kraken e qual seria as vantagens. Os membros do projeto, já tinham trabalhado com essa ferramenta e não tinham uma boa experiencia, mas em prol de ganhar mais conhecimento, decidimos forçar ao máximo o uso, para aprendermos na marra a sua real utilidade. 

### Versão e Tags
O Principal aspecto utilizado na organização geral do projeto usando a plataforma Git, foi a ideia de separar os envios com títulos intuitivos, misturando o número de versão com a informação de Tag indicando qual tipo de atualização ocorre naquela ação.
![](https://i.imgur.com/sjWsbpx.png)

As Primeiras Tags do Projeto :
* **Sem Tag** - Atualização de Programação. Eles precisam ser preenchidos com nome da ação ou Script. _Ex. : 2.1 - Door Controller._
* **M3D** - Atualização de Modelagem 3D, é preciso preencher qual modelo está Adicionando. _Ex. : 3.14.3 - M3D - Door 3_
* **A3D** - Atualização de Modelagem 3D Adicional, fora das listas, sendo opção do membro da equipe. _Ex. : 1.19.1 - A3D - Book _ 
* **E3D** - Atualização de Modelagem 3D Adicional da lista Extra. _Ex. : 4.5.17 - E3D - Sword 17 _

O uso desse sistema é para padronizar e organizar ao máximo as atualizações na plataforma Git Hub. 

### Waves
A programação das Waves foi a primeira mecânica feita no projeto sendo elas : 
* Wave Normal : Apenas uma orda de inimigos aparece
* Wave Multipla : Várias ordas acontecem, mas para ir para a próxima é preciso vencer a anterior.
* Wave Continua : Vários ordas acontecem, mas ocorre a cada determinado tempo, sem esperar o jogador vencer a anterior. 

![](https://i.imgur.com/YL6W4qv.png)

A ideia era o Controlador das Waves ser inteligente para poder gerar qualquer tipo de Wave de uma forma simples para o usuário, então a criação desse sistema iria desencadear toda a raiz do projeto, sendo assim de suma importância pro jogo. 

### Portas
Os Tipos de portas padrões do jogo, já estavam consolidadas e prontas para o desenvolvimento, sendo elas : 
* Color : Cada jogador, deverá ficar na marcação que corresponde sua cor para desbloquear a porta de saída da sala.
* Double : Ambos os jogadores deverão ficar na mesma marcação e aguardar o portão desbloquear com um contador de tempo. 
* Timer : Um dos jogadores teria que ficar numa marcação e seria impedido de usar habilidades. Enquanto isso, um contador é gerado para abrir o portão. 
* Fixed : Alavancas vão ser espalhadas pelo cenário e elas servem para abrir uma única porta em uma sala diferente.

O conceito das portas, era para que elas fossem no esquema de quebra-cabeça visando a jogabilidade em dupla.

### Gameplay 
O jogador teria que vencer o puzzle enquanto mata os inimigos de acordo com a wave que vier para passar de sala, como se fosse 2 missões. O jogo seria voltado na jogabilidade estratégica entre os jogadores. Também já estávamos pensando sobre o desenrolar do jogo para apenas um jogador. 

### Ideia de Montagem
O Planejamento era que fosse feito as partes mais importantes do projeto até o fim da fase 2. Sendo todas as mecânicas do jogo e conseguir o máximo de outras coisas importantes como modelagem 3D do ambiente, sons e ideias para itens, antes de começarmos a mexer com Animação, IA e Personagem.

### Ambiente
A ambientação do jogo foi planejada para ser recheada de vegetação e estruturas abandonadas, com referencias diretas ao filme "Eu sou a lenda" e o jogo "The Last of Us".


![](https://g1.globo.com/Noticias/Cinema/foto/0,,12528490,00.jpg)

![](https://upload.wikimedia.org/wikipedia/pt/e/eb/The_Last_of_Us_cidade.jpg)

![](https://uploads.jovemnerd.com.br/wp-content/uploads/2019/09/Last-of-Us-2-Neil-Druckmann.png)

O grupo preferiu adicionar um segundo mundo também, para encaixar no roteiro. Seria feito também uma especie de Instalação Cientifica que os personagens iriam adentrar. O jogo teria dois ambientes : Floresta e Laboratório.

### Objetos 3D
Fizemos uma reunião para decidir todos os Modelos 3D do Laboratório.  Todos do grupo listaram as suas ideias e filtramos as melhores. Essa tarefa foi direcionada a Sabrynna e o Eric, mas eles não iriam produzir e sim baixar os modelos, para poupar tempo. Os itens foram : 

* Microscópio
* Mesas
* Cadeiras
* Mesas Quebradas
* Cadeira Quebrada
* Lousa
* Potes de Química
* Tecnologia Sci fi
* Extintores
* Computadores
* Seringas
* Armas quebradas
* Cilindros de Oxigênio
* Faixa de Atenção
* Barricadas
* Placa de Piso Molhado
* Lonas de Isolamento
* Caixas 
* Ossos
* Roupas de Medico
* Esqueleto

A Escolha de não modelar, foi para acelerar a produtividade do grupo e também, resolvemos adiantar isso, para dar tempo do Junior terminar os conceitos dos Inimigos a tempo deles serem modelados, pois para criarmos os primeiros BluePrints era preciso muitas versões. 

### Planejamento para o Sprint 3 : 

* **Jordan** : Base dos scripts de Portas e jogabilidade do Level Design
* **Sabrynna** e **Eric** : Objetos de Cenario 1 
* **Laelson Junior** : Conceitos do Inimigos 
