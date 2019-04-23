|Data|Versão|Descrição|Autor|
|----|------|---------|-----|
|26/03/2019|0.0.1|Criação do documento|Amanda Pires|
|27/03/2019|0.1.0|Tópicos: 1.1, 1.2, 1.3, 1.4, 1.5|Daniel de Sousa|
|28/03/2019|0.2.0|Tópicos: 6.1, 6.2, 6.3|Nathalia Lorena Cardoso|
|29/03/2019|0.3.0|Tópicos: 7.1, 7.2, 7.3|Nathalia Lorena Cardoso|
|27/03/2019|0.4.0|Tópicos: 2.1, 2.2|Lude Ribeiro|
|27/03/2019|0.5.0|Tópicos: 4.1, 4.2, 4.3|Débora Vilela|
|03/04/2019|0.6.0|Correção de indentação|Débora Vilela|
|27/03/2019|0.7.0|Tópicos: 3, 3.1, 3.2|Pedro Miranda|
|21/04/2019|0.7.1|Revisão do documento|Amanda Pires|
|23/04/2019|0.8.0|Tópicos 2.1 e 2.2|Lude Ribeiro|
|23/04/2019|0.8.1|Tópicos: 2.3|Pedro Miranda|
---

## Documento de Visão

### 1. Introdução

#### 1.1. Propósito
<p align="justify">Este documento tem como objetivo principal mostrar as características e propostas do desenvolvimento da MindsY. Além disso, explicar a área de atuação do projeto.</p>

#### 1.2. Escopo
<p align="justify">Atualmente deseja-se fazer várias atividades em tempos muito curtos, e isso nas mais diversas áreas, uma dessas áreas, a psicologia. A necessidade constante de aplicar testes é algo natural na vida de um psicólogo.</p>

<p align="justify">Para diagnosticar um paciente é necessário estudá-lo para saber o que de fato está acontecendo com o mesmo, e para isso, testes dos mais variados tipos são feitos. Déficit de atenção e dislexia são temas que geram dúvidas entre os profissionais da área, por exemplo, na elaboração dos testes podem haver dúvidas. Vidas humanas estão sobre análise, qualquer diagnóstico errado pode comprometer a integridade do paciente.</p>

<p align="justify">O projeto MindsY vem para automatizar testes neuropsicológicos, inserindo dados e gerando correlações dos resultados para facilitar na realização de relatórios e posteriormente, no diagnóstico do paciente.</p>


#### 1.3. Definições, acrônimos e abreviações

|Sigla|Significado|
|----|------|
|MDS |Método de Desenvolvimento de Software|
|EPS | Engenharia de Produto de Software|
|CRP | Conselho Regional de Psicologia|

#### 1.4. Referências
>Saiba como conferir se um psicólogo tem registro profissional. Disponível em: http://g1.globo.com/rio-de-janeiro/noticia/2011/04/saiba-como-conferir-se-um-psicologo-tem-registro-profissional.html Acesso em: 27 de março de 2018.

>1º Trabalho Prático: Documento de Visão - UFF – Universidade Federal Fluminense.
Disponível em: http://www2.ic.uff.br/~bianca/engsoft2/index_arquivos/trabalhopratico1/focus.pdf. Acesso em: 27 de março de 2018.

>TDAH ou Dislexia: como diferenciar? Disponível em: https://neurosaber.com.br/tdah-ou-dislexia-como-diferenciar/. Acesso em: 27 de março de 2018.
#### 1.5. Visão geral
<p align="justify">O documento expoẽ de forma pragmática a fundamentação, o planejamento e a construção da MindsY. Enfatizando a visão de negócio, as barreiras que serão solucionadas, o perfil da equipe incluindo perfis de usuário, principais necessidades dos envolvidos e dos usuários, resumo sobre benefícios para o cliente e recursos de suporte existentes assim como as principais capacidades da aplicação de forma clara e objetiva e a documentação que será necessária para o bom andamento do projeto.</p>


### 2. Posição

#### 2.1. Oportunidade de Negócios

<p align="justify">A partir da dificuldade de se analisar manualmente o agrupamento de dados com base em um alto número de casos, foi constatada a necessidade de se criar um sistema a fim de automatizar o processo que a partir de uma análise de um agrupamento de dados, estariam disponibilizadas informações úteis de um grupo mais variado de casos anteriormente analisados para que possa ser realizado um diagnóstico mais apurado e preciso a partir de uma amostragem maior, o que possibilitaria que um número maior de pacientes fossem atendidos com diagnósticos mais precisos, consequentemente mais qualificados, facilitando assim o pós diagnóstico, juntamente ao médico.

#### 2.2. Instrução do problema

<p align="justify">O problema atual encontra-se no fator de tempo já que hoje é demandado uma grande porção para que seja realizado um relatório e a análise estatisticamente deste à mão (papel e caneta), o que afeta tanto o profissional, neste caso o psicólogo, dado o tempo gasto para gerar um único diagnóstico, assim como também afeta pacientes, pela alta demanda de pacientes atual o que com a perda de tempo demasiada torna impossível que novos pacientes em fila de espera possam ser atendidos. A solução pode estar na automatização do serviço por meio de um sistema que faça a interpretação dos casos antes analisados, gerando uma base de dados e estatisticas, a partir de gráficos e tabelas, tornando assim possível que o diagnóstico e o relatório sejam feitos de forma mais precisa e com um custo de tempo muito menor se comparado ao atual sistema, feito de forma manual.</p>

#### 2.3. Instrução de Posição do Produto

<p align="justify">Para um psicólogo o trabalho de gerar tabelas e analisar os dados por paciente é um tempo gasto a ser relatado. A MindsY é um software que além de gerar dados estatísticos como, por exemplo, Média Ponderada, Pontuação final, Tabelas e Gŕaficos, a partir de um dados comparativos, com base na amostragem geral de pacientes consultados.
Primeiro o(a) psicólogo(a) criará o relatório do paciente de maneira manual e, posteriormente, conseguirá visualizar dados comparativos auxiliares, a fim de, tornar um diagnóstico mais preciso.</p>


### 3. Descrição das partes interessadas
- **Cliente:** Instituições de Psicologia.
- **Usuários:** Associação de Psicólogos.
- **Equipe:** é composta por graduandos em Engenharia de Software pela Universidade de Brasília, no Campus Gama, discentes das disciplinas de Engenharia de Produto de Software e Métodos de Desenvolvimento de Software.
#### 3.1. Perfil do Usuário

<p align="justify">Os usuários serão os Psicólogos interessados em automatizar a tarefa de análise de casos gerais e individuais.</p>

#### 3.2. Alternativas e Concorrência

<p>Não foi encontrada concorrência, no mercado, após uma breve procura por parte do cliente.</p>

### 4. Visão geral do produto

#### 4.1. Perspectiva do Produto

<p align="justify">O software oferecerá de forma automatizada e eficiente a correlação entre testes neuropsicológicos por meio da junção de dados em tabelas e, posterior a isso, gráficos serão gerados para apresentar os resultados dos testes de maneira clara, precisa e eficaz para um melhor diagnóstico do paciente. Com isso, espera-se uma redução no tempo utilizado para a criação dos relatórios e consequentemente, mais tempo para atender outros pacientes.


#### 4.2. Resumo das Capacidades

|Benefícios para o cliente|Recursos de Suporte|
|-------------------------|-------------------|
|Redução de tempo gasto em relatórios|A automatização de etapas para a criação do formulário permitirá um relatório em um prazo menor que o atual.|
|Maior disponibilidade para atendimento|Com a utilização do sistema, os neuropsicólogos terão mais tempo para atendimento de novos pacientes.|
|Acesso restrito ao sistema|O login com CRP permitirá acesso unicamente do neuropsicólogo.|
|Precisão no diagnóstico|A correlação entre os resultados de diversos testes e a apresentação dos resultados em estatística permitirá maior precisão no diagnóstico.|


#### 4.3. Licenciamento e Instalação

<p align="justify">Para a utilização do software, o acesso será restrito por meio de login com o CRP do usuário, garantindo segurança dos dados dos pacientes.


### 5. Recursos do produto

* Exibir gráficos comparativos que permitam interpretar o diagnóstico do paciente para cada tipo de teste.
* Automatizar o preenchimento de tabelas com os dados correlacionados dos pacientes.
* Gerar relatórios estatísticos para testes neuropsicológicos.



### 6. Restrições
#### 6.1. Restrições de Escopo

<p align="justify">O projeto faz parte de uma disciplina do curso de Engenharia de Software da Universidade de Brasília, possuindo um prazo de quatro meses para ser desenvolvido. Dessa forma, a implementação dos principais requisitos possui um tempo limitado para serem realizados.</p>

#### 6.2. Restrição de desenvolvimento e implantação

<p align="justify">Como o grupo não possui conhecimentos técnicos necessários para o desenvolvimento imediato do projeto, será necessário um estudo sobre as linguagens Python, HTML, CSS e os frameworks  Flask e Angular para o nivelamento da equipe.</p>

#### 6.3. Restrições de Uso

* Acessibilidade a um browser, por exemplo, Google Chrome, Mozilla Firefox, Safari, etc.
* Acesso somente pelo computador.
* Acesso exclusivo a neuropsicólogos e psicólogos.



### 7. Requisitos do Produto

#### 7.1. Requisitos do Sistema

<p align="justify">O sistema poderá ser acessado por computador que possua acesso à internet e browsers como Google Chrome, Mozilla Firefox, etc. Os usuários (psicólogos e neuropsicólogos) deverão primeiramente cadastrar-se com dados de e-mail, CRP (Conselho Regional de Psicologia) e senha, em seguida, realizar o login para acompanhar os relatórios de cada paciente.</p>


#### 7.2. Requisitos do Desempenho

<p align="justify">O sistema deve gerar correlações e gráficos de testes que devem ser precisos para gerar diagnósticos conclusivos  aos psicólogos e neuropsicólogos.</p>

#### 7.3.  Requisitos de Privacidade

<p align="justify">O sistema deve garantir que o acesso seja feito somente por psicólogos e neuropsicólogos, permitindo o sigilo dos relatórios.</p>
