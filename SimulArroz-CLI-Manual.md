-s --silent
::::Roda o modelo em modo silencioso, Os parâmetros ainda serão pedidos em tempo de execução,porém nenhuma mensagem de texto advinda do ''<code>standard output</code>'' será apresentada no terminal. 


-np --no-parameter
::::O modelo não irá pedir os parametros em tempo de execução, deve ser usado caso todos os parâmetros sejam passados via linha de comando e não em tempo de execução. 


-cc --cultivar-cycle <ins>&lt;tipo.subtipo></ins>
::::Defina qual será a cultivar utilizada durante a simulação, as opções disponíveis são:
<p />
::::1.1 IRGA421&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.1 VERY EARLY  <br />1.2 IRGA 416&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.2 EARLY <br />1.3 BRS QUERENCIA&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.3 INTERMEDIATE <br />1.4 IRGA 417&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.4 LATE <br />1.5 IRGA 420 <br />1.6 BRIRGA 409 <br />1.7 BRS 7 TAIM <br />1.8 IRGA 424 <br />1.9 TIO TAKA <br />1.10 EPAGRI 109  <br />1.11 EEA 406  <br />1.12 INOV CL  <br />1.13 QM1010 CL  <br />1.14 PRIME CL  <br />1.15 IRGA 424 RI  <br />1.16 GURI INTA CL  <br />1.17 PUITÁ INTA CL <br /> 

-i --input-file <ins>&lt;path></ins>
::::Define o caminho do arquivo de entrada de dados meteorológicos, o caminho pode ser absoluto ou relativo ao ''<code>working directory</code>''. Caso este parâmetro não seja usado nem seja definida uma <code>I/O-class</code> diferente da '''default''', o caminho será <code>./files/meteorologicFile.txt</code>.

-o --output-file <ins>&lt;filename></ins>
::::Define o caminho do arquivo de saída principal, o caminho pode ser absoluto ou relativo ao ''<code>working directory</code>''. Caso este parâmetro não seja usado nem seja definida uma <code>I/O-class</code> diferente da '''default''', o caminho será <code>./files/%firstYear%-%lastYear%-%firstDay%.txt</code>.

-doy --day-of-year <ins>&lt;day-of-year></ins>   
::::dia do ano em que deve ser realizada a semeadura realizada a semeadura.

-iy --initial-year <ins>&lt;year></ins>   
::::Ano inicial que define a primeira safra a ser simulada.

-fy --final-year <ins>&lt;year></ins>   
::::Ano final que define a última safra a ser simulada. Se este ano estiver além dos limites do arquivo meteorológico as simulações ocorrerão até o ultimo ano disponível no arquivo meteorológico.

-de --density <ins>&lt;pl/m²></ins>  
::::Densidade de plantas que deve ser usada em todas as simulações realizadas durante a execução. Caso este parâmetro não seja usado o valor default será 200 plantas por metro quadrado.

-co2  <ins>&lt;ppm></ins>   
::::CO2 de plantas que deve ser usada em todas as simulações realizadas durante a execução. Caso este parâmetro não seja usado o valor defauld será 400 partes por milhão.

-d --debug-Level <ins>&lt;debug-level></ins>
::::Ativa um dos níveis de debugging:
<p />
::::'''info''' : Level 1, menos detalhado.
<p />
:::::: SUBROTINA > |i, day(i), year(i)| VL: V VL: V ...
:::::: VL -> variável literal<br />V  -> valor da variável<br />
::::'''detailed''' : Level 2 mais detalhado.
<p />
:::::: SUBROTINA N > |i, day(i), year(i)| (PCl) | código original literal<br />SUBROTINA N > |i, day(i), year(i)| (PCl) | código atual literal<br />SUBROTINA N > |i, day(i), year(i)| (PC) | código atual (valores)
:::::: N  -> número da formula, dentro da subrotina, 1, 2, 3...<br />PC -> se formula estiver dentro de um if ou vários, colocar a regra em<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;parenteses, l indica literal literal
:::: É aconselhavel usar ferramentas para filtragem como '''<code>grep</code>''' pois todos o níveis geram uma grande quantidade de informação durante a execução.

-IO --IO-class <ins>&lt;I/O-class></ins>
::::Permite definir um <code>I/O-class</code> diferente do padrão.
::::Um <code>I/O-class</code> é um padrões de entrada e saída. Cada <code>I/O-classes</code> define qual será o caminho e o padrão dos arquivos de entrada e saída. Cada classe irá definir ao menos um arquivo de entrada (dados meteorológicos) e um arquivo de saída. Os <code>I/O-classes</code> atualmente são:
<p />
:::: '''default''': 
::::: A <code>I/O-class</code> '''default''' é a classe padrão, caso nenhuma classe seja especificada e não seja mudado o arquivo principal de entrada ou o de saída, a entrada e saída serão definidos por esta classe. Esta classe não é um padrão de longo termo e pode variar com o tempo.
<p />
::::: <ins>Arquivo de entrada</ins>:
:::::: Arquivo de dados meteorológico, cada linha representa um dia do ano e cada dia do ano possui variáveis separadas por espaços em branco. É obrigatório que a primeira linha seja um cabeçalho, não deve haver espaços no início e fim de linha nem linhas em branco. O caminho deste arquivo é: <code>./files/meteorologicFile.txt</code>, as variáveis e sua ardem são: <code>year yearDay tempMin</code>(°C)<code> tempMax</code>(°C) <code>radSol</code>(MJ m<sup>-2</sup>dia<sup>-1</sup>).

::::: <ins>Arquivo de saída 1</ins>:
:::::: Arquivo contendo as simulações DAY YEAR TMIN TMAX TMED SOLRAD DVS HS LAI GCROP WLVG WSTG WRTG DAS DAE
::::: <ins>Arquivo de saída 2</ins>:
:::::: sss
<p />
:::: '''CMUFSM''': 
::::: A <code>I/O-class</code> '''CMUFSM''' é uma classe definida para ser um padrão de longo termo, esta classe é usada para manter uma interface estável com a interface gráfica dos modelos.
<p />
::::: <ins>Arquivo de entrada</ins>:
:::::: Arquivo de dados meteorológico, cada linha representa um dia do ano e cada dia do ano possui variáveis separadas por espaços em branco. É obrigatório que a primeira linha seja um cabeçalho, não deve haver espaços no início e fim de linha nem linhas em branco. O caminho deste arquivo é: <code>./files/meteorologicFile.txt</code>, as variáveis e sua ardem são: <code>year yearDay tempMin</code>(°C)<code> tempMax</code>(°C) <code>radSol</code>(MJ m<sup>-2</sup>dia<sup>-1</sup>).
<p />

:::::<ins>Arquivo de saída 1</ins>:
::::::kkk

:::: -i e -o sobreescrevem caracteristicas da <code>I/O-class</code> vigente.

-h --help
::::Mostra este manual na linha de comando.

