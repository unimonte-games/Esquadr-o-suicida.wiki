### Esperado para o Sprint 10
* [x] **Jordan**  : Shop, Itens Dinâmicos, Portas, IA dos inimigos, Personagem.
* [x] **Sabrynna** :  Modelagem - Finalizar Inimigos  2 a 5 e começar 6 a 10.
* [x] **Eric** e **Renan** :  Lista 3 de Itens.
* [x] **Laleson** : Terminar o Boss Final e Itens Descrição 2.

### Drop Key - Habilidade
Nessa "vibe" de armadilha, foi programado também um detalhe amais. Quando o jogador jogar fora alguma chave no mapa, e deixasse ela lá, para ir para outras salas e talvez voltar e pega-la novamente, foi criado uma habilidade. Ela consiste em randomizar um tempo para essa chave permanecer na fase após ser descartada e quando esse tempo estourasse, iria abrir um "campo" de força feito por uma planta. O jogador iria se deparar por um inimigo novo, mas ele não iria se mover, apenas teria que destruir essa planta, e assim, pegar a chave de volta. 

### Conectores
Começou a programação de algo de extrema importante para o projeto, os conectores de sala. Foi um grande trabalho criar um sistema que fizesse a conexão das salas de forma rápida e sem ter que fazer isso manualmente. Foi preciso mais de 5 dias para que isso funcionasse de uma forma eficaz. Fizemos mais testes que imaginamos, mas no fim tudo deu certo. 

### Deletando arquivos antigos
O grupo notou que o projeto estava muito grande, então decidimos deletar tudo que foi usado nas primeiras versões do projeto. 

### Pegando Objetos
Para ajudar na jogabilidade para um jogador, criamos a programação de entender objetos no cenário e carrega-los. Isso ajudaria a fazer alguns puzzles após algum jogador ser derrotado. Afinal, como fazer um puzzle em dupla se o outro morreu? Por isso a ideia foi colocar objetos no lugar da marcação do segundo jogador. Fazendo os puzzles serem tanto para dupla, quanto para solo.

### Trocar Nível
Foi implementado o sistema de níveis para trocar ao final do mapa. Ele é ativado após o jogador pegar a chave final e usa-la para abrir o portal do fim. 

### Solo Jogador
Foi necessário atualizar todas as mecânicas para quando no modo dupla, algum jogador morresse. Afinal, se estiverem fazendo uma missão em dupla, como iriam resolver o quebra-cabeças sem a presença de um? Esse sprint praticamente foi voltado a configurar todas as mecânicas possíveis para um jogador. As Atualizaçoes foram as seguintes:

- Color 
- Double
- Timer
- Transitions 
- Target Wave
- Rescue, Surprise Wave.
- Protect, Surprise Wave.
- Car, Dinamic Item
- Balloon, Dinamic Item
- Camera

Após atualizar todas as essas mecânicas para Solo Player, foi atualizado também, as ocasiões para outras partes do jogo que iriam ter conflitos:

- Quando o jogador morresse na Surprise Wave Rescue!
- Quando o jogador morresse na Surprise Wave Protect.
- Quando o jogador morresse na Wave Target.
- Iniciar apenas com um jogador.

### Armas
Eric e Renan tiveram a função de melhorar as armas selecionadas pela equipe e torna-las melhores para o jogo.

### Hit
Foi atualizado o sistema de colisões de danos do jogo, afinal o que existia era apenas da versão inicial. 

### Map System Triggers
 A ideia de criar mapas que poderiam ser encaixados automaticamente poderia ter sido uma ideia arriscada de inicio, mas nesse ponto do projeto, se tornou necessária. Então partimos para a luta em colocar isso em pratica. Isso evitaria de colocar todas as portas em cada sala, referente as transições, de uma forma otimizada e que nos pouparia tempo. 

### Planejamento do Sprint 11
* **Jordan**  : Shop, Itens Dinâmicos, Portas, IA dos inimigos, Personagem entre outros.
* **Sabrynna** :  Modelagem - Finalizar Inimigos  2 a 5 e começar 6 a 10.
* **Eric**:  Lista de Sons 1
* **Renan** : Lista de Icones 1
* **Laleson** : Terminar o Boss Final e Itens Descrição 3.