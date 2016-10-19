## Timetabling por algoritmo genético - Horários de Aula da Escola de Engenharia Elétrica, Mecânica e Computação -EMC


* [Introdução](#introdução)
* [Definição do problema](#definição-do-problema)
* [O Algoritmo Genético](#o-algoritmo-genético)
* [O gene](#o-gene)
* [O cromossomo](#o-cromossomo)
* [O Crossover](#o-crossover)
* [A Mutação](#a-mutacao)
* [A População Inicial](#a-populacao-inicial)
* [Hard constraints](#hard-constraints)
* [Soft constraints](#soft-constraints)
* [Implementação](#implementacao)
* [Vantagens e desvantagens da abordagem orientada a objeto](#vantagens-e-desvantagens-da-abordagem-orientada-a-objeto)
* [Resultados](#resultados)
* [Bibliografia](#bibliografia)


##Introdução


Este trabalho consiste no projeto, implementação e experimentação de algoritmos genéticos, para solução do problema conhecido como _Timetabling Problems_. O que foi selecionado para a nossa turma é conhecido por _University Course Timetabling Problem_ (UCTP), que consiste na elaboração de horários de aulas de uma Universidade que cursos para seus(suas) estudantes.


##Definição do problema

O Problema de Geração de Horários Escolares, conhecido na literatura como Timetabling Problem, trata da definição dos horários para todas as aulas de uma escola, considerando um conjunto limitado de horários e satisfazendo um conjunto de restrições. A solução manual do problema, além de ser trabalhosa e lenta, pode ocasionar soluções de qualidade muito ruim. Mesmo encontrando um quadro viável de horários é um problema NPDifícil, dificultando o uso de técnicas exatas para instâncias de ordem mais elevada. O problema de _Timetabling_: [O PROBLEMA DE GERAÇÃO DE HORÁRIOS: UM FOCO NA ELIMINAÇÃO DE JANELAS E AULAS ISOLADAS]( http://repositorio.ufla.br/bitstream/1/5521/1/MONOGRAFIA_O_problema_de_gera%C3%A7%C3%A3o_de_hor%C3%A1rios_um_foco_na_elimina%C3%A7%C3%A3o_de_janelas_e_aulas_isoladas.pdf)

##O Algoritmo Genético


##O gene


##O cromossomo

<img src="https://github.com/ronaldogomes/Genetic-Algorithm-Timetabling/blob/master/wiki-img/cromossomo.png" width="500px"> 


####Descrição
O cromossomo é uma tabela de horário completa envolvendo os cursos de Engenharia de Computação, Engenharia Mecânica e Engenharia Elétrica. Foi usado um HashTable afim de reduzir uso de memória e dar melhor organização ao individuo.

A HashTable tem como chave de acesso o código do timeslot e como valor um ArryList de gene.
##O Crossover


##A Mutação

##A População Inicial
A população inicial é gerada aleatoriamente sem preocupações quanto a susceptibilidade dos indivíduos, ao passar por pela função de avaliação o cromossomo é marcado como válido ou invalido. Dessa forma poderá ocorrer da geração da população inicial tomar muito tempo de execução. 


##Hard constraints
####Físicas 
* (_v_) Um professor não pode ministrar duas ou mais disciplinas simultaneamente.
* (_v_) Um Estudante não pode se matricular em duas ou mais disciplinas simultaneamente.
* (_v_) Os horários devem se restringir entre às 7h e 22h de segunda a sexta e sábado das 7h às 12h.
* (_v_) Uma sala não deve ter duas ou mais disciplinas ministradas simultaneamente.
* (_v_) Uma disciplina está ligada à um período.
* (_v_) O tamanho da sala limita a quantidade de alunos. 
* ( ) Todas as disciplinas devem conter carga horária completa. 
* (_v_) As disciplinas do mesmo período não devem se chocar ( ter o mesmo timeslot).
* ( ) A oferta da disciplina deve obedecer ao turno do curso de origem.
* ( ) Disciplinas com pré-requisito
<img src= "https://github.com/ronaldogomes/Genetic-Algorithm-Timetabling/blob/master/wiki-img/HardsConstraints.png"> 

####Determinadas
* ( ) Horários que as disciplinas devem ocorrer 
* ( ) Horários indisponíveis dos professores

##Soft constraints
* Buracos nos horários do professor

##Implementação

TimeSlot = (DiaSemana-1)*24+1



##Vantagens e desvantagens da abordagem orientada a objeto
####Vantagens:
* Maior facilidade para reutilização de código e por consequência do projeto
* Possibilidade de se trabalhar em um nível maior de abstração
* Utilização de um único padrão conceitual durante todo o processo de desenvolvimento
* Possibilidade de se construir sistemas muito mais complexos, pela incorporação de funções prontas
* Menor custo para desenvolvimento e manutenção de sistemas

####Desvantagens:
* Complexidade no aprendizado para desenvolvedores de linguagens estruturadas
* Maior esforço na modelagem do sistema
* Funcionalidades limitadas por interface
* Dependência de funcionalidades já implementadas em superclasses no caso da herança, implementações espalhadas em classes diferentes

##Resultados
##Bibliografia
