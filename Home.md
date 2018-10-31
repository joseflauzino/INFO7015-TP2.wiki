# Trabalho Prático 2
Descrever... (falar que é uma rede movel emulada)

## Exercício A
<p align="justify">No controlador implementado inicialmente, a janela de congestionamento é definida de forma fixa. Desse modo, no intuito de compreender o comportamento obtido se o tamanho da janela for alterado foi realizado várias simulações, cada uma com um tamanho de janela diferente.</p>

<p align="justify">O resultado obtido com essas simulações pode ser observado na figura a seguir.</p>

<a href="https://raw.githubusercontent.com/joseflauzino/INFO7015-TP2/master/datagrump/exerciseA/plot.png"><img src="https://raw.githubusercontent.com/joseflauzino/INFO7015-TP2/master/datagrump/exerciseA/plot.png" alt="Figura 1">Figura 1</img></a>

<p align="justify">A Figura 1 apresenta a potência (taxa de transferência/atraso) alcançada com cada tamanho específico da janela de congestionamento. Os tamanhos testados foram: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 30, 40, 50, 60, 70, 80, 90, 100, 120, 140, 160, 180, 200, 220, 240, 280, 300 e 350.</p>

<p align="justify">Observando o gráfico da Figura 1 é possível visualizar o comportamento geral, porém fica difícil idêntificar quais foram os valores exatos, ou ainda qual tamanho de janela resultou em maior potência. Para proporcionar melhor visualização, a Figura 2 foi gerada a partir dos mesmos dados da Figura 1, porém apresentando apenas os valores iniciais (justamente onde se encontram os resultados mais expressivos).</p>

<a href="https://raw.githubusercontent.com/joseflauzino/INFO7015-TP2/master/datagrump/exerciseA/plot_zoom.png"><img src="https://raw.githubusercontent.com/joseflauzino/INFO7015-TP2/master/datagrump/exerciseA/plot_zoom.png" alt="Figura 2"><font size="10">Figura 2</font></img></a>

Na Figura 2 fica evidente que a maior potência foi obtida com o tamanho da janela de congestionamento igual a X, onde o valor alcançado foi Y.