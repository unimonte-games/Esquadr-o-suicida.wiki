### Esperado para o Sprint 5
* [x] **Jordan** : Programação [Keys, StartMap e RandomRoom]
* [x] **Sabrynna** e **Eric** : Lista de Objetos 2
* [ ] **Laelson Junior** : Conceitos V3

Iniciando pela programação, no Sprint 5 foram implementados as seguintes mecânicas : 
### Player 
A ideia para a mecânica do jogador foi baseada em _Soul Knight_ de principio, sendo elas :

* Vida em Corações : O jogador possui 3 Corações. 
* Barra de Vida :  Quando a barra é zerada, o jogador perde um Coração.
* Barra de Energia :  Essa barra é sincronizada com a utilidade dos itens, pois eles vão usar energia.

O momento de mexer em tempo real no personagem foi deixado para a Fase 3 do projeto, por tanto isso é apenas uma mecânica temporária. 

### Movimento de Câmera
Algo que levou tempo e muita dedicação foi entender qual seria a melhor câmera para o nosso projeto, então ocorreram muitos e muitos testes até que conseguimos um resultado satisfatório. A câmera irá dar um zoom para dentro quando os dois jogadores estiverem próximos e ela irá dar um zoom para longe quando os dois estiverem mais longe. 

* Visão ampla dos dois jogadores afastados.

![](https://i.imgur.com/D4Telcu.png) 

* Visão próxima quando estão perto.

![](https://i.imgur.com/Cf6hiB0.png)

* Jogador se afasta novamente e a câmera ganha uma nova pespectiva

![](https://i.imgur.com/CofVPWn.png)

### Chave Final
Todo nível haverá uma chave única que irá ser a responsável para abrir a porta de saída, encontra-la e a missão principal do jogador. 

### Chave de Portas
Todas as portas sejam elas com quebra-cabeças ou comuns, poderão ter a opção de ser abertas com chaves coletadas pelos jogadores. Por exemplo, na sala possui um porta Color. O jogador encerra a Wave atual, elimina todos os inimigos e desbloqueia a porta Color, porém é necessário ainda ter a quantidade de chaves de porta em questão se ela pedir. No entanto, portas com Chaves são como se fossem a terceiro tipo de objetivo que uma sala pode conter. 

### Quantidade de Chaves
Cada jogador poderá usar no máximo três chaves e ele poderá jogar fora alguma que tem e pegar outra. As chaves funcionam como um inventário pessoal de cada jogador. Cada porta ou bau só pode ser aberto por um jogador, isso obriga os jogadores a trocarem chaves ou guardarem algumas somente para si. 

### Baú 
Bem presente em jogos de roguelike, os baus servem para o jogador ganhar alguma melhoria durante seu progresso e sabendo disso, estava certo desde o principio a sua utilidade no jogo. O Conceito deles foi separada em três tipos de raridade:

* Comum
* Épico
* Lendário 

Essa hierarquia serviria também para classificar o nível de poder dos itens mais pra frente.

####  Baú Comum
* **Item**: Apenas Itens de nível comum.
* **Quantidade** : 1 Item
* **Raridade** : Esse tipo de baú estaria presente em maior quantidade no nível. 

####  Baú Épico
* **Item**: Um item Épico e a probabilidade de vir outro item aleatório entre comum e épico.  
* **Quantidade** : 2 itens. 
* **Raridade** : Esse tipo de baú apareceria as vezes em algum nível. 

####  Baú Lendário
* **Item**: Um item Lendário e a probabilidade de vir mais 2 itens aleatórios de qualquer nível.
* **Quantidade** : 3 Itens.
* **Raridade** : Esse tipo de baú seria raro de ser visto em algum nível. 

#### Chaves de Baús
Cada baú irá possuir um tipo de chave com o mesmo nível de raridade do seu baú de origem,  sendo elas : 

* Chave de Baú Comum
* Chave de Baú épico
* Chave de Baú Lendário

### Auxiliar Kit
A Caixa Kit é como se fosse um baú alternativo, porém diferentemente dos baús que tem itens divididos por raridade e exclusivos para itens modificados, os kits são itens sortidos dos soldados e humanos que ali foram abandonados. Existem dois tipos de Kits : 

* Weapon Kit
* Medic Kit

#### Weapon Kit
A Caixa de Armas contém dentro dela armas referente aos soldados que lutaram no conflito com a energia, podendo ser desde pistolas comuns a armas potentes de tecnologia avançada. 

* **Item**: Uma arma humana aleatória. 
* **Quantidade** : 1 item.
* **Raridade** : O nível de raridade é equivalente ao baú épico, aparece as vezes.

#### Medic Kit
A Caixa de Medicamento contém dentro dela itens auxiliares referente aos médicos que lutaram no conflito com a energia, podendo ser desde capsulas de vida comuns a escudos avançadas.

* **Item**: Um item auxiliar aleatório.
* **Quantidade** : 1 item.
* **Raridade** : O nível de raridade é equivalente ao baú épico, aparece as vezes.

#### Card Acess
Os Cartões de acesso, são chaves alternativas que servem para abrir o Weapon Kit e Medic Kit, existem dois tipos de cartões : 

* Card Medic
* Card Weapon 

### Objetos Lista 2

Lista feita pela Sabrynna :

* [x] Veículos Diversos (10)
* [x] Troncos (5)
* [x] Lata lixo (1)
* [x] Casas quebradas (5)
* [x] Arvores Diversas (10)
* [x] Vegetação (5)
* [x] Praça (1)
* [x] Fontes de Água (1)
* [x] Flores (5)

Lista feita pelo Eric 

* [ ] Areia (1) _(deletado)_
* [x] Raízes de Arvores (3) 
* [x] Orelhões (1)
* [x] Placas de Transito (5)
* [x] Rochas/Pedras (5)
* [x] Caixas de Correio (1)
* [ ] Outdoor (1) _(descartado)_
* [ ] Parada de Ônibus (1) _(descartado)_
* [x] Bancos (3)   _(1, descartado)_
* [x] Postes de Luz 

### Planejamento do Sprint 6 
* **Jordan** :  Teste Geral de todas as mecânicas feitas na Fase 1, Arte do Inimigo 1.
* **Sabrynna** : Lista Extra de Objetos, Modelagem do Inimigo 1, 
* **Laelson Junior** - Conceitos V3.
* **Eric** - Preparativos para a apresentação do Estúdio. 