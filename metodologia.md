|Data|Versão|Descrição|Autor|
|----|------|---------|-----|
|30/04/2019|1.0.0|Documento inicial|João Carlos|
|30/04/2019|2.0.0|Metodologia|João Carlos|
|30/04/2019|2.1.0|Introdução|Matheus Filipe|


## Introdução
Esse documento tem como objetivo explanar sobre a estratégia e processos envolvendo a metodologia escolhida para o desenvolvimento do projeto. Para a resolução do projeto escolhido foi decidido que a melhor metodologia seria o Scrum por se adaptar melhor a forma de trabalho usual em que os integrantes tanto da equipe de MDS quanto EPS estão acostumados. A metodologia Scrum está centrada principalmente nos ciclos processuais denominados Sprint e Daily Meeting e esses processos são designados para o desenvolvimento de uma pequena característica, ou funcionalidade do produto alvo desejado dentro de uma ampla lista de outras funcionalidades que por sua vez formam o chamado Product Backlog.   


### Papéis e Responsabilidades

#### Product Owner
Representa o cliente para o time de desenvolvimento.
O PO deve estar sempre conversando com o cliente e servirá de 
stakeholder ao time que irá desenvolver o software. Responsável também pelo levantamento do orçamento
e questões relacionadas ao projeto na parte financeira e negocial.
Organizar o Product Backlog em ordem de prioridade, de forma a entregar valor ao cliente e manter a coesão do produto;
Assegurar que os Desenvolvedores entendam o Product Backlog no nível de especificação necessário;
Trabalhar a venda do produto de software;
Mostrar a visão do produto em documentos como Canvas.

#### Scrum Master
Priorizar e gerenciar riscos relacionados ao projeto. Por sua vez,
está sempre conversando com o time de desenvolvimento, buscando soluções de como melhorar o processo de desenvolvimento do software.
O SM define pareamentos, revisa a sprint, faz a retrospectiva e 
Garantir que o Product Backlog seja feito, de acordo com a priorização do Product Owner, pelos Desenvolvedores;
Certificar-se que os rituais ageís sejam realizados por toda a equipe da forma como foi descrito;
Mapear o progresso da equipe e do desenvolvimento do produto, assim como suas falhas e questões a melhorar;


#### Arquiteto de Software
arquiteto define a estrutura do projeto, levanta possíveis soluções
e, por sua vez, ferramentas que atenderão o projeto. Juntamente com o DevOps
, auxilia no processo de levantamento da solução em deploy.
Mapear, juntamente ao Product Owner e DevOps, a arquitetura necessária para o desenvolvimento do produto;
Desenhar e diagramar a arquitetura do produto;
Garantir que a arquitetura seja implementada pelos Desenvolvedores.

#### DevOps
Responsável por facilitar o processo de desenvolvimento
da equipe através de ferramentas de integração contínua, análise de cobertura de testes,
Docker e afins. O DevOps é responsável por garantir que as métricas
definidas pela equipe sejam devidamente validadas.

#### Dev Team
Desenvolver as funcionalidades priorizadas pelo Product Owner e selecionadas pelo Scrum Master dentro da Sprint;
Manter a qualidade do produto em relação a código.
Atividades da Metodologia


#### Sprint
Trata-se de período definido pela equipe, que no caso do nosso projeto é um período de uma semana, onde são realizado as tarefas definidas pelo Scrum Master, mas priorizadas pelo Product Owner. Assim que este período é encerrado, entrega-se um valor ao cliente, como foi definido.

No projeto: a Sprint tem início no domingo e seu término no sábado seguinte.
#### Planejamento da Sprint
Reunião semanal (marcada para todos os sábados do semestre), onde o objetivo é planejar o que acontecerá na Sprint. O Tech Leader e o Product Manager definem as atividades que serão passadas à equipe durante a semana. Pelo fato do Product Manager estar a par do que o cliente deseja, ele define o que será priorizado. O arquiteto e o DevOps definem possíveis soluções ao time de desenvolvimento, com o objetivo de facilitar o trabalho de todos e entregar as demandas com a melhor qualidade possível. Ao final da reunião, as demandas que serão feitas durante a Sprint serão pontuadas por todo o time.

#### Daily Meeting
Reunião diária (feita através de Hangouts), com período máximo de 15 minutos, cujo objetivo é comunicação interna do time. Todos devem dizer o que foi feito durante o dia anterior, o que foi feito no dia atual e se há algo que o impede. Caso haja, o Tech Leader tentará achar uma solução para o problema para que a demanda seja entregue independente dos problemas do time.

#### Sprint Review
Realizado durante aos sábados do semestre, antes do planejamento da sprint, a Sprint Review tem o objetivo de discutir o que foi feito durante a Sprint. A equipe de desenvolvimento (MDS) mostra o que foi feito, e o PO avaliará se a entrega satisfaz o cliente. Caso satisfaça, e atenda os critérios de aceitação, a demanda vai para a branch principal do projeto. Na Sprint Review também são discutidos pontos a respeito do que foi negativo, positivo e o que pode-se melhorar nas sprits subsequentes.

#### Pair Programming
Dois membros da equipe de Desenvolvimento, trabalham juntos para realizar uma tarefa.

#### Integração Contínua
Prática de testar as modificações do código que foi submetida ao repositório remoto do projeto. Todo o funcionamento da integração continua é pensado e efetivado pelo DevOps do projeto.

#### Scrum Board
Metodologia que consistem em um quadro divido em colunas decididas pelo Scrum Master e em cada uma destas colunas é colocado as tarefas que devem ser feitas, é muito semelhante ao Kanban porém são diferentes muitas pessoas interpretam o Scrum board
como sendo o Kanban porém existem peculiaridades que distinguem eles como por exemplo o
Scrum board apesar de ter todos os campos que o kanban e vice versa o Scrum board é resetado a
cada sprint e logo em seguida gera mais uma sequencia de tarefas entre outras peculiaridades.
