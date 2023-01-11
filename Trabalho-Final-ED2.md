
# Introdução

Este é o projeto do grupo 1 da disciplina de Estruturas de Dados 2, nosso propósito é elaborar a visualização de um grafo contendo dados de algum dataset da nossa escolha.

# Objetivo 

Nosso objetivo é analisar uma base de dados sobre as olimpíadas, e estudar a hipótese de que se países que sediam o evento tem mais chance de ganhar a maior quantidade de medalhas.

# Necessidade 

Esportes são essenciais no cotidiano, e as olímpiadas sempre foram um grande incentivo para esta prática. Os jogos olímpicos vieram com o objetivo de contribuir para a construção de um mundo melhor e mais pacífico, e além disso, mostram também uma reflexão sobre o esforço do ser humano em busca do seu melhor, de se superar e de ir além. 

Esse conjunto de fatores impulsionou a escolha do tema. A principal necessidade do nosso projeto é entender se o país que sedia as olímpiadas tem mais chances de obter o maior número de medalhas. É fato que quando um evento desse porte acontece em um loca, há aumento de verba para investimento no esporte, o recrutamento de um maior número de atletas e o apoio da torcida, que costuma lotar as arenas para apoiar seus representantes. Mas será através da análises de dados que essa ideia será testada.

Tendo isso em conta, o público alvo do nosso projeto são pessoas que gostam de esporte, e de eventos que envolvem isso.

# Sobre o Dataset

O dataset **_"Summer Olympics Medals (1976-2008)"_** foi extraído do [Kaggle](https://www.kaggle.com/datasets/divyansh22/summer-olympics-medals) e possui somente um dataframe, que tem o nome **_Summer-Olympic-medals-1976-to-2008.csv_**.

O dataframe possui as seguintes colunas/atributos:
- **City** - Cidade onde foram realizados os jogos olímpicos.
- **Year** - Ano onde foram realizados os jogos olímpicos.
- **Sport** - Categoria esportiva (por exemplo, esportes aquáticos, atletismo, etc.).
- **Discipline** - Disciplina dentro do esporte (por exemplo, mergulho, natação, etc.).
- **Event** - Nome do evento dentro da disciplina específica (por exemplo, 100m borboleta, basquete, etc.).
- **Athlete** - Atleta.
- **Gender** - Gênero.
- **Country_Code** - Código de 3 caracteres do país.
- **Country** - País que o atleta vencedor pertence.
- **Event_gender** - Gêneros que participaram do evento (Masculino, Feminino ou Evento Comum).
- **Medal** - Medalha.

Exemplo:

| City | Year | Sport | Discipline | Event | Athlete | Gender | Country_Code | Country | Event_gender | Medal |
| --- | ----------- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Montreal | 1976 | Athletics | Athletics | 1500m | KAZANKINA, Tatiana | Women | URS | Soviet Union | W | Gold |
| Barcelona| 1992 | Basketball | Basketball | basketball | EWING, Patrick Aloysius | Men | USA | United States | M | Gold |
| Atlanta | 1996| Equestrian| Jumping| team| MIRANDA NETO, Alvaro | Men| BRA| Brazil  | X | Bronze|
| Sydney| 2000| Athletics| Athletics| long jump| DRECHSLER, Heike | Women| GER| Germany| W | Gold|
| Beijing | 2008| Volleyball | Volleyball | volleyball | STEINBRECHER, Marianne | Women | BRA | Brazil | W | Gold |

# Escopo

O grafo que será gerado a partir da base de dados estará disposto desta forma:

![](https://user-images.githubusercontent.com/72577690/204155021-0409ccbd-091d-4f3c-b983-c6ec41429a4a.png)

# Tratamento e Análise de Dados

Inicialmente, os CSVs do dataset passaram por um tratamento de dados utilizando Pandas. Foi criado um caminho para o arquivo do CSV e uma lista de strings contendo as colunas que seriam usadas (Dentre as quais, foram:'Year','Discipline', 'Country', 'Medal'). Os dados dessas colunas foram filtrados de forma que apenas contivessem linhas da Tabela das Olímpiadas de Beijing (2008). Essas mesmas linhas foram agrupadas de forma que pudéssemos obter uma contagem de medalhas para cada país por cada modalidade de esporte. 

Utilizando as arestas que foram criadas nas classes, preenchendo o grafo com vértices e usando os algoritmos de busca implementados foi criada a visualização do grafo.

# Classes

- Classe Country 

Nesta classe, o método `___init___` (construtor da classe) instancia o objeto com os atributos de nome e resultado de um objeto Country. O método `___str___` na classe é um utilitário que retorna uma string que representa o objeto para ser impressa. O atributo results é uma lista que guarda objetos de "Results". Cada objeto Result representa uma aresta com peso, guardando dois nós conexos do grafo (Country e Discipline) e o número de medalhas conquistadas pelo país na modalidade.

- Classe Discipline

Tem a lógica parecida com a última classe, onde o método construtor cria os atributos de nome e resultado para o objeto Discipline, desta vez. O terceiro método na classe garante que os atributos sejam anexados como strings no método. Esta classe tem um atributo que guarda listas, denominado "Results", no último método é inserido um novo elemento no final dessa lista, servindo como matriz adjacente.

- Classe Olympics

Classe base para armazenar os dados do grafo em memória. A implementação do grafo foi feita através de uma matriz de adjacências, em que a classe Olympics possui duas listas que armazenam os nós (que são instâncias de objetos das classes Country e Discipline). Dessa forma, cada nó (Country ou Discipline) possui uma lista de Results, que representa quantas medalhas cada país recebeu naquela modalidade (no grafo, são arestas com pesos). Possui métodos para buscar, adicionar e remover nós, além de uma visualização gráfica com as bibliotecas networkx e pyplot. 

- Classe Result

Classe feita para "printar" os resultados de uma equipe. Seu construtor recebe o nome do país, a modalidade e a quantidade de medalhas adquirida nessa modalidade. 

# Algoritmos
Os algoritmos utilizados foram o de "busca em largura" e "busca em profundidade"

## Busca em profundidade

Formalmente, um algoritmo de busca em profundidade realiza uma busca não-informada que progride através da expansão do primeiro nó filho da árvore de busca, e se aprofunda cada vez mais, até que o alvo da busca seja encontrado ou até que ele se depare com um nó que não possui filhos (nó folha). Então a busca retrocede (backtrack) e começa no próximo nó.

## Busca em largura

Formalmente, uma busca em largura é um método de busca não-informada (ou desinformada) que expande e examina sistematicamente todos os vértices de um grafo direcionado ou não-direcionado. Em outras palavras, podemos dizer que o algoritmo realiza uma busca exaustiva num grafo passando por todas as arestas e vértices do grafo. Sendo assim, o algoritmo deve garantir que nenhum vértice ou aresta será visitado mais de uma vez.

# Resultado
Visualização do grafo:
![003083d7-02da-415d-9a80-836efb7eeb0d](https://user-images.githubusercontent.com/88741244/210661392-56075169-d133-4c4a-b58a-e0f90db4d575.png)