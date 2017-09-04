NAME
:: SimulArroz-CLI - Interface de linha de comando do modelo Simularroz

SYNOPSIS
:: SimulArroz-CLI [-s|--silent] [-h|--help] [-i|--input-file&nbsp;&lt;path>] [-o|--output-file&nbsp;&lt;filename>]<br />[-p|--parameters&nbsp;&nbsp;-cc|--cultivar-cycle&nbsp;&lt;tipo.subtipo>&nbsp;&nbsp;-doy|--day-of-year&nbsp;&lt;day-of-year>&nbsp;&nbsp;-iy|--initial-year&nbsp;&lt;year>&nbsp;&nbsp;-fy|--final-year&nbsp;&lt;year>&nbsp;&nbsp;-de|--density&nbsp;&lt;pl/m²>&nbsp;&nbsp;-co2&nbsp;&lt;ppm>]<br />[-d|--debug-Level&nbsp;&lt;debug-level>] [-IO|--IO-class&nbsp;&lt;I/O-class>]

OPTIONS
:: -s --silent
::::Roda o modelo em modo silencioso, as variáveis ainda serão pedidos em tempo de execução,porém nenhuma mensagem de texto advinda do ''standard output'' será apresentada no terminal. 

::-p --parameter
::::O modelo não irá pedir variáveis em tempo de execução, deve ser usado caso todas as variáveis sejam passados via linha de comando. 

::-i --input-file &lt;path>
::::Define o caminho do arquivo de entrada de dados meteorológicos, o caminho pode ser absoluto ou relativo ao ''working directory''. Caso este parâmetro não seja usado nem seja definida uma ''I/O-class'' diferente da <ins>default</ins>, o caminho será <ins>./files/meteorologicFile.txt</ins>.

::-o --output-file &lt;filename>
::::Define o caminho do arquivo de saída principal, o caminho pode ser absoluto ou relativo ao ''working directory''. Caso este parâmetro não seja usado, a ''I/O-class'' vigente definirá o caminho do arquivo de saída principal.

::-d --debug-Level &lt;debug-level>
::::Ativa um dos níveis de debugging:
<p />
:::::<ins>info</ins> : Level 1, menos detalhado.
<p />
::::::: SUBROTINA > |i, day(i), year(i)| VL: V VL: V ...
::::::: VL -> variável literal<br />V  -> valor da variável<br />
:::::<ins>detailed</ins> : Level 2 mais detalhado.
<p />
::::::: SUBROTINA N > |i, day(i), year(i)| (PCl) | código original literal<br />SUBROTINA N > |i, day(i), year(i)| (PCl) | código atual literal<br />SUBROTINA N > |i, day(i), year(i)| (PC) | código atual (valores)
::::::: N  -> número da formula, dentro da subrotina, 1, 2, 3...<br />PC -> se formula estiver dentro de um if ou vários, colocar a regra em<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;parenteses, l indica literal literal
:::: É aconselhavel usar ferramentas para filtragem como <code>grep</code> pois todos o níveis geram uma grande quantidade de informação durante a execução.

::-IO --IO-class &lt;I/O-class>
::::Permite definir um ''I/O-class'' diferente do padrão.
::::Um ''I/O-class'' é um padrões de entrada e saída. Cada ''I/O-classes'' define qual será o caminho e o padrão dos arquivos de entrada e saída. Cada classe irá definir ao menos um arquivo de entrada (dados meteorológicos) e um arquivo de saída. Os ''I/O-classes'' atualmente são:
<p />
::::: <ins>default</ins> : 
:::::: A ''I/O-class'' <ins>default</ins> é a classe padrão, caso nenhuma classe seja especificada e não seja mudado o arquivo principal de entrada ou o de saída, a entrada e saída serão definidos por esta classe. Esta classe não é um padrão de longo termo e pode variar com o tempo.
<p />
:::::: <ins>Arquivo de entrada</ins>:
::::::: Arquivo de dados meteorológico, cada linha representa um dia do ano e cada dia do ano possui variáveis separadas por espaços em branco. É obrigatório que a primeira linha seja um cabeçalho, não deve haver espaços no início e fim de linha nem linhas em branco. 
::::::: O caminho deste arquivo é: <ins>./files/meteorologicFile.txt</ins>, as variáveis e sua ardem são: <ins>year yearDay tempMin(°C) tempMax(°C) radSol(MJ m<sup>-2</sup>dia<sup>-1</sup>)</ins>.
:::::: <ins>Arquivo de saída 1</ins>:
::::::: Arquivo contendo os dados diários de simulação, cada linha representa um dia de simulação. Pode conter mais de uma safra. 
:::::::O camonhp deste arquivo é <ins>./files/%firstYear%-%lastYear%-%firstDay%.txt</ins>, as variáveis e a ordem são: <ins>DAY YEAR TMIN TMAX TMED SOLRAD DVS HS LAI GCROP WLVG WSTG WRTG DAS DAE</ins>
:::::: <ins>Arquivo de saída 2</ins>: 
::::::: Arquivo contendo os dados relevantes de produtividade de cada ano simulado, cada linha representa uma safra simulada.
::::::: O caminho deste arquivo é: <ins>./files/%firstYear%-%lastYear%-%firstDay%-Prod.txt</ins>, as variáveis e sua ardem são: <ins>RENDkghaMS RENDkgha13 RENDscha sterilSpik</ins>.
<p />
::::: <ins>CMUFSM</ins> : 
:::::: A ''I/O-class'' <ins>CMUFSM</ins> é uma classe definida para ser um padrão de longo termo, esta classe é usada para manter uma interface estável com a interface gráfica dos modelos.
<p />
:::::: <ins>Arquivo de entrada</ins>:
::::::: Arquivo de dados meteorológico, cada linha representa um dia do ano e cada dia do ano possui variáveis separadas por espaços em branco. É obrigatório que a primeira linha seja um cabeçalho, não deve haver espaços no início e fim de linha nem linhas em branco. 
::::::: O caminho deste arquivo é: <ins>./files/meteorologicFile.txt</ins>, as variáveis e sua ardem são: <ins>year yearDay tempMin(°C) tempMax(°C) radSol(MJ m<sup>-2</sup>dia<sup>-1</sup>)</ins>.
::::::<ins>Arquivo de saída 1</ins>:
::::::: Arquivo contendo os dados diários de simulação, cada linha representa um dia de simulação. Pode conter mais de uma safra. 
:::::::O caminho deste arquivo é <ins>./files/%firstYear%result.txt</ins>, as variáveis e a ordem são: <ins>DAY YEAR TMIN TMAX TMED SOLRAD DVS HS LAI GCROP WLVG WSTG WRTG WGTG RENDkghaMS RENDkgha13 RENDscha sterilSpik</ins>

:::: -i e -o sobreescrevem caracteristicas da ''I/O-class'' vigente.

::-h --help
::::Mostra este manual na linha de comando.

