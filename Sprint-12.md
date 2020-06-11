### Planejamento do Sprint 12
* [x] **Jordan**  :  Game Design, Level Design, Sons, Inimigos IA.
* [x] **Sabrynna** :  Modelagem de inimigos e Personagem. Texturização de todos os objetos. 
* [x] **Eric**: Lista de Sons 2
* [x] **Renan** : Ícones 2
* [x] **Laleson** : Descrição 3, Nome dos Personagens, Livro.

### Patrol
Assim como todos os inimigos de um jogo rogue like, geralmente a mecânica de seguir o jogador é quase que robotizada. Por tanto, isso funciona muito bem em jogos 2D, mas em 3D a coisa é um pouco diferente. Pensando nisso, tivemos que pensar em algo bem orgânico. Após dezenas de testes, começamos a fazer o inimigo a seguir um determinado local na sala. E isso funcionava perfeitamente, mas isso era robótico demais. Um problema encontrado era o giro do inimigo em direção á próxima marcação, pois ele não ocorria, era sempre aquela coisa feia de se ver. Por tanto trabalhamos incansavelmente em deixar o inimigo o menos robótico possível. A ideia final, foi criar um sistema que gerasse as marcações randomicamente de acordo com o mapa que ali estava sendo usado, para que os inimigos pudessem sempre andar em rotas totalmente únicas umas das outras, quando o jogador entrasse na sala. Afinal, é pra ser um jogo que tem que despertar o Replay do jogador, então é preciso que tudo não parece pré-programado. Criando esse gerador de rotas, foi mais fácil entender a movimentação dos inimigos e a partir dela, criar um sistema próprio de movimentação altamente editável e também universal, sendo um código, servindo para todos. 

### Lata Radioativa
O primeiro inimigo a ser feito, foi a Lata Radioativa. Ela foi a cobaia do projeto em todos os sentidos dele. A partir desse modelo, conseguimos fazer com que todos os outros dessem certo. Os testes nela, duraram o sprint inteiro. Visando deixar no minimo perfeito e sem problemas futuros.

### Blueprints
Para encerrarmos os inimigos, era preciso auxiliar a modeladora, pois alguns inimigos estavam dando bastante trabalho, por tanto criamos blueprints para ela se basear e isso ajudou tanto, que no dia seguinte já tínhamos a ase de tudo, mas só a base, pois modelagem requer muito esforço e tempo. 

*Mosquito*

![](https://i.imgur.com/WiEzBJo.png)

*Cafeteira Guerreira*

![](https://i.imgur.com/uKSO1jo.png)

### Personagem
Após o desenho base dos personagens, começamos também a nos preparar para o inicio de modelagem deles. Com isso, começamos a ver o que poderia nos atrasar mais na confecção deles e o tópico levantado foi a modelagem do corpo padrão de ambos. Já que são dois personagens fisiologicamente diferentes, iria dar um trabalho duplo. Pensando nisso, tentamos resolver esse problema. O Sotfware FUSE da adobe, foi a melhor ferramenta encontrada para tal. Estudamos umas horas sobre ela e decidimos testar um modelo de teste. Só para ver se funcionava perfeitamente. E esse foi o resultado:

![](https://i.imgur.com/45e5iHm.png)

![](https://i.imgur.com/rHwDMPN.png)

![](https://i.imgur.com/3ACK6to.png)

![](https://i.imgur.com/TpWCwTS.png)

![](https://i.imgur.com/xoc62oA.png)

![](https://i.imgur.com/VRIGDxt.png)

![](https://i.imgur.com/EUoi9Iq.png)

Os personagens finais não iriam ser esses modelos, mas  serviram de ideia de tamanho, roupagem e animação. Agora estava tudo mais "fácil", só precisávamos ver se dava para modificar isso e transformar no nosso modelo original. 

### Armas 
Finalizamos o PFD e Auxilio no Sprint 12. Contendo todas as especificações das armas, confira:

![](https://i.imgur.com/UrQsATa.png)

![](https://i.imgur.com/G68vT4V.png)

![](https://i.imgur.com/2Ly9ixE.png)

![](https://i.imgur.com/HCWaOEz.png)

Ao todo, foram mais de 80 armas, porém usamos apenas apenas 60 no projeto por conta do tempo tivemos que descartar granadas e escudos. 

### Nome
A escolha do nome foi bem aleatória, digamos que decidimos listar todos os possíveis nomes mais interessantes para a personalidade que tínhamos imposto e os melhores foram **Nix** e **Ed** de Edward. O nome, já animou a todos, pois fazia muito tempo que não sabíamos como chama-los. 

### Dublagem
Com muita persistência em ter isso no projeto, conseguimos que um estúdio dublasse nosso jogo, totalmente gratuito. Conversamos uma semana com eles, afinal eram quatro pessoas, dois adultos e dois adolescentes, para os papeis de Nix, Ed, Mentora e Vilão principal. Criamos um PFD contendo todas as falas separadas para cada um, e demos um prazo de 15 dias. Eles toparam e só aguardamos. 

![](https://i.imgur.com/4VRmm1A.png)

### Inimigo IA
Continuando a programação da Base da Inteligencia Artificial Orgânica dos inimigos, criamos a ideia de ataque corpo a corpo e ataque em área, já com o auxilio do PDF dos inimigos. Ele deixou tudo mais fácil para a ideia geral de criar um sistema que intercalasse diversas habilidades. 

### Interface
O inicio da programação e arte da interface levou muitos dias, pois tudo no jogo possui sua especificação na tela do jogador, nada fica de fora. confira todas as mecânicas de interface implementadas nesse sprint 12:

- Vida
- Atenção! 
- Energia
- Nível
- Sistema de Moeda
- Pegar arma
- Trocar de arma
- Onda Surpresa [Todas]
- Iniciar
- Limpar a Sala

### Efeitos visuais
Aproveitando o embalo da interface, foi também iniciada a sub interface do jogo, ou melhor, os efeitos que auxiliam a melhor imersão do jogador. O primeiro deles foi a animação de partículas quando o jogador está com pouca vida, mostrando um simbolo de exclamação em seu personagem e também na interface. Por fim, o efeito de subir de nivel também foi colocado no final do sprint. 

### Efeitos de Inimigos
Pensando já na programação dos inimigos mosquito e cabeça de capacete, foi criado a lógica de Paralisamento e Lentidão que os inimigos iriam atribuir ao personagem em alguns casos de ataque. Sendo assim, essa habilidade sendo aleatória, o próprio inimigo iria decidir em que momento usar. 

### Texturização 
Para encerrar o sprint, a sabrynna texturizou todas as modelagens 3D de ambiente do jogo, para evitar problemas futuros na hora de colocar. O motivo disso era verificar o que de fato estava bom para o uso, afinal alguns materiais vieram de fato, péssimos para a reutilização. 

### Planejamento do Sprint 13
* **Jordan**  :  Game Design, Level Design, Sons, Inimigos IA, Soundtrack e Menu.
* **Sabrynna** :  Modelagem de inimigos, Sons 3 e Personagem. 
* **Eric**: Sons 3
* **Renan** : Ícones 3
* **Laleson** : Livro e descrição inimigos. 
