### Esperado para o Sprint 8
* [x] **Jordan**  :  Programação das Mecânicas : Keys, Baus, Trap/bonus, Wave Surprise, Count Door e Sistema Inicial do Item de Arma.  Cenas de Teste das Mecânicas. Ilustração 3. Concept V4 [Cafeteira, Boss Final. Ultima Forma, Personagens 1 e 2]. Iniciar Wiki
* [x] **Sabrynna** : Lista de Novas Portas (5x). Inicio da Texturização dos Modelos 3D. Modelagem Inimigo 2
* [x] **Eric** : Criação de 2 SoundTrack pro jogo [Musica de Ação]. Inventar  um Ataque para cada Inimigo do jogo [Exceto os Bosses]. Criar 2x Itens Dinâmicos
* [x]  **Laelson Junior** : Terminar o Boss Final [Concept]. Desenhar a Logo do Jogo. Listar ideias para Waves Surpresa (o quanto quiser). Criar 2x Itens Dinâmicos. Inventar um Ataque para cada Inimigo do jogo [Exceto os Bosses]. Criar o roteiro de uma cutscene para o inicio bem trabalhada. 
* [x]  **Eric** :  Criar 2x Itens Dinamicos. Inventar 1 ataque para cada inimigo do Jogo [Exceto os Bosses]. Criar Ícones. 

### Energy System
Foi implementado o sistema de energia ou melhor, a moeda do jogo. A energia  é dropada somente dos inimigos. Ela possui uma raridade de drop em cada inimigo, servindo para definir com que frequência acontece o instanciamento. Cada inimigo também possui um valor randômico de minimo e máximo  referente a quantidade de energias podem ser dropados naquela ocasião. E por fim, cada energia também possui um valor randômico após surgir no mapa. Para melhorar a jogabilidade, as energias seguem o jogador quando ele se aproxima, para que ele não precise passar por cima literalmente, o que tornava isso muito difícil. 

### Spawn Controller
A atualização das marcações de caminhos aleatórios para os inimigos, foi atualizada para uma versão que ajudava a identificar os melhores locais da sala, podendo também definir a quantidade de spawns poderiam ser gerados. 

### Interface das Chaves
As chaves precisavam de uma interface de fácil acesso no jogo, por tanto começamos a trabalhar em algo que pudesse ser rápido e pratico. 

### Ondas Surpresas
A ideia das ondas surpresas foi após o término das mecânicas principais, o grande motivo delas existirem é para dar uma nova missão na sala atual, fazendo o jogador ter um novo desafio aleatório após "encerrar" a sala. Foi planejado que as ondas surpresas ocorreriam apenas se o jogador destruísse todos os inimigos sem fazer o quebra-cabeça da fase, como uma "punição". De inicio, foi estranho, mas jogando ficou mais entendível a proposta. Foi criado 4 ondas surpresas, confira : 

- Onda Surpresa! : Uma nova onda de inimigos.
- Onda Resgate : Um dos jogadores é "sequestrado" e impossibilitado de se defender, o outro jogador tem que ajuda-lo, sem que ele seja derrotado. 
- Onda Proteção! : Um dos jogadores é o alva absoluto dos inimigos. O segundo jogador precisa evitar que ele seja derrotado.
- Onda Trégua. : Os jogadores não podem derrotar inimigos. A cada inimigo destruído, nasce mais 2. Depois de um determinado tempo, eles vencem a onda e todos os inimigos são destruídos. Apenas sobreviva. 
- Onda Roleta! : é definido um tipo de inimigo e a onda, será apenas contido com esse tipo. 

### Onda Alvo
Foi criado também a nova onda principal do jogo, seria subsequente a onda repetição. No caso, é uma evolução da onda repetição, porem cada jogador ganharia uma sub-missão para completar, sendo ela um tipo de inimigo único para destruir com uma determinada quantidade. Iriam vir vários tipos de inimigos e você ganharia um ponto ao matar o inimigo que está na sua missão. Após ambos os jogadores encerrarem, a sala é vencida. 

### Portão Fixo
Foi atualizado o portão fixo nesse sprint. Agora ele funciona perfeitamente. Ele consiste em liberar alavancas por todo o mapa, para desbloquear uma determinada porta. 

### Urso, Armadilha ou Bonus?
No inicio, queríamos por armadilhas no jogo, durante as salas, mas isso seria algo mais trabalhoso com o número de mecânicas já implementadas no projeto. Por tanto, juntamos essa ideia em apenas um item. O urso seria quase que um easter egg do jogo. Ele surgiria as vezes no mapa, no qual o jogador após aproximar dele, iria randomizar uma ação, receber uma armadilha ou um grande bônus. O jogador iria decidir se tentava a sorte ou não, pois o dano da armadilha é bem alto, em alguns casos ou level, poderia ser um dano que custaria a partida.

### Novas Mecânicas 
A sabrynna criou uma lista com novas mecânicas para quebra-cabeças, porém não tínhamos isso no planejamento, entao ficou algo para talvez, algum momento após entrega. Mesmo assim, confira:

- Porta com alavanca : Os jogadores teriam que puxar várias alavancas no cenário para abrir a porta.
- Porta com Senha: Eles teriam que fazer uma senha para abrir a porta que seria encontrada em algum lugar no mapa.
- Porta Quebra-Cabeça : O jogador teria que completar um quebra-cabeça de peças montáveis para abrir a porta. 
- Porta Caixas : Os jogadores precisariam arrastar objetos nos lugares certos para completar a sala. 
- Porta Exclusiva : Apenas um jogador poderia entrar em um lugar da sala. 
- Porta Caminho : Os jogadores tem que virar as peças de uma quebra-cabeça e montar um caminho de fios. 
- Porta Botão : O jogador teria que apertar um botão freneticamente. 

### Ilustração 
O Gigante de pedra foi a terceira ilustração do projeto, confira:

*Conceito*

![](https://i.imgur.com/bpe3fBY.png)

*Versão Final*

![](https://i.imgur.com/y8Ehx7A.png)


### Ícones de interface 
O Renan tinha feito os ícones para o jogo, mas sinceramente todos ficaram horríveis e foram descartados, porém confira: 

![](https://i.imgur.com/gdelPHE.png)

![](https://i.imgur.com/7F9mMMt.png)

![](https://i.imgur.com/ponHkcS.png)

![](https://i.imgur.com/kHOTSfN.png)

Não vou por todos aqui, por que meu deus.. enfim, no próximo sprint a ideia da interface será feita. 

### Logo da Empresa
O Renan também fez o logo da empresa, mas ficou bem ruim também. Descartamos, mas confira:

![](https://i.imgur.com/kmoWjJM.png)

![](https://i.imgur.com/SjQwoa2.png)

![](https://i.imgur.com/GzUaqgi.png)

### Soundtrack
Para dar uma atmosfera bem divertida e animada para o gameplay, a playlist foi selecionada de musicas da internet. Com musicas pop e hip hop. A ideia é que os personagens lutam com um headset e também uma caixa de som da JBL ligada. Foi feito a seleção de 19 faixas para o volume 1.

### Ataque dos inimigos
Finalizamos os ataques dos inimigos para começarmos a programar eles, montamos um PDF com todas as especificações para auxiliar.  Confira os primeiros inimigos já finalizados:

![](https://i.imgur.com/Usiy2DP.png)

![](https://i.imgur.com/sNwf7CW.png)

![](https://i.imgur.com/VRUPkaK.png)


### Planejamento do Sprint 9
* **Jordan**  : Controle para Xbox, Level Engine, Defesa, Vida, Concept V4 - Personagem 1, Cafeteira, Boss Final [Ultima Forma]
* **Sabrynna** :  Modelagem dos Inimigos 3, 4 e 5.
* **Eric** : Item List : Refazer os Itens que foram Rejeitados de uma forma melhor. Criar no minimo três Ataques para cada Semi Boss. Pesquisa para chaves [Porta, Bau comum, Bau Épico, Bau Lendário]
* **Laleson** : Terminar o Boss Final, Desenhar a Logo do Jogo, Criar o roteiro de uma cutscene para o inicio bem trabalhada, Ilustração do Menu, Descrição dos Itens, Criar no minimo três Ataques para cada Semi Boss.
* **Renan** : Criar Ícones para itens, Item List : Refazer os Itens que foram Rejeitados de uma forma melhor,  Criar no minimo três Ataques para cada Semi Boss, Pesquisa para chaves [Porta, Bau comum, Bau Épico, Bau Lendário].
