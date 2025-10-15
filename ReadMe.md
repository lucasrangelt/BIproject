# Introdução
Esse projeto de visualização de dados serve para explorar os programas Microsoft Power BI e Tableau, que são as mais usadas ferramentas de Business Intelligence no mundo.

Trabalharemos com dois pequenos arquivos CSV. O primeiro é uma tabela com venda e lançamento de títulos de video games, e será usado no Tableau. O segundo é uma tabela com informações sobre venda de produtos e será usado no Power BI.

![1_Arquivos_CSV](1_Arquivos_CSV.png)

# Ferramentas que Usei
- Usei ***GIT/GitHub*** para subir meu projeto para o repositório e torná-lo público, facilitando assim o acesso de todos.
- Usei ***Power BI*** e ***Tableau*** para organizar e visualizar os dados coletados.
- Usei ***VS Code*** para criar e editar o arquivo ReadMe.md e estabelecer Source Control.

# A Análise
Esse projeto se dividirá em duas partes:

Primeiramente, as visualizações em Tableau. Depois, as visualizações em Power BI. Em ambas, serão exploradas formatações, combinações e funções fundamentais da ferramenta.

Na primeira página do Tableau, temos um gráfico de barras mostrando as vendas por gênero de jogo. As barras são separadas conforme o ano de lançamento, sendo que a última barra de cada grupo corresponde ao ano mais recente (2016 para a maioria dos grupos). É visível que conforme os anos foram passando, mais jogos venderam. Isso mostra uma maturidade na indústria dos videogames. Também é possível de se perceber que alguns gêneros, como luta, corrida e aventura tiveram um pico de vendas em anos passados e agora caíram um pouco. Isso indica que esses gêneros estão mais fracos atualmente. Vemos também uma predominância dos gêneros de ação, esportes e tiro pela maior parte do tempo.

![2_Tableau_p1](2_Tableau_p1.png)

Na segunda página temos um gráfico de área mostrando as médias das notas dos jogos pela data de lançamento. Vemos que ao passar do tempo, essa média diminui drasticamente de 8,5 para 6,5 e a quantidade de jogos lançados também aumenta. Isso mostra que as empresas possivelmente estão focando em quantidade em vez de qualidade.

![3_Tableau_p2](3_Tableau_p2.png)

Na última página temos um gráfico de dispersão para entendermos melhor as avaliações por gênero de jogo e suas vendas. Jogos que têm o gênero "ação" também têm uma nota muito menor do que outros como role-playing, esportes e estratégia. Justamente por estar no maior grupo e ter a menor nota, fortalece a teoria de que as empresas estão trocando qualidade por quantidade.

![4_Tableau_p3](4_Tableau_p3.png)

No Power BI, temos na primeira página um relatório com as vendas de produtos de uma empresa, por categoria. As vendas são separadas em dois gráficos: um por quantidade de unidades e outro por lucro total. Vemos que, apesar das menores quantidades, os maiores lucros vêm das categorias "eletrônicos" e "eletrodomésticos".

![5_PowerBI_p1](5_PowerBI_p1.png)

Na segunda página, temos dois gráficos mostrando o lucro por data e por região. No primeiro gráfico, é possível de se analisar que há uma queda enorme no lucro por mês desde o começo do ano. No segundo gráfico, vemos que os lucros estão quase igualmente distribuídos, apesar da região da América do Norte ter uma participação um pouco maior.

![6_PowerBI_p2](6_PowerBI_p2.png)

Na terceira página, temos as unidades vendidas e o lucro total por modo de pagamento. Percebemos que o cartão de débito é o modo que de longe menos gera lucro, mas é muito utilizado para comprar várias unidades de preço baixo, enquanto o cartão de crédito é o mais usado de modo geral.

![7_PowerBI_p3](7_PowerBI_p3.png)

Na última página, temos um agrupamento de todas as dashboards já vistas no arquivo até agora. Apesar de ser considerada uma página "poluída" por alguns, por conter tantas informações, facilita o processo de filtragem de produtos, tempo, local, etc. para conseguir obter novas informações caso haja alguma necessidade.

![8_PowerBI_p4](8_PowerBI_p4.png)

# O Que Aprendi e Conclusões

Aprendi a importar dados para ambas as ferramentas (mais especificamente formato CSV) e explorei diversas opções de personalização (fontes, tamanhos de letra, bordas, cores, etc.) e apliquei aos meus relatórios e gráficos.

Analisei os resultados e fiz minhas deduções das possíveis causas para os cenários resultados de filtros e combinações de dados extraídos das tabelas.