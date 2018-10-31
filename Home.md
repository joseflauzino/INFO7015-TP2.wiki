# Trabalho Prático 2
Descrever... (falar que pe uma rede movel emulada)

## Exercício A
No controller implementado inicialmente, a janela de congestionamento é definida de forma fixa. Desse modo, no intuito de compreender o comportamento obtido se o tamanho da janela for alterado, foi realizado vários experimentos, cada um com um tamanho de janela diferente.

O resultado obtido pode ser observado na figura a seguir.

<img src="https://raw.githubusercontent.com/joseflauzino/INFO7015-TP2/master/datagrump/exerciseA/plot.png" alt="Figura 2">Figura 2</img>

<p align="justify">A Figura 1 apresenta a potência (throughput/queuing delay) alcançada com cada tamanho específico da janela de congestionamento. Os tamanhos testados foram: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 30, 40, 50, 60, 70, 80, 90, 100, 120, 140, 160, 180, 200, 220, 240, 280, 300 e 350.
Observando o gráfico da Figura 1 é possível visualizar o comportamento geral, porém fica difícil idêntificar quais foram os valores exatos, ou ainda qual tamanho de janela resultou em maior potência. Para proporcionar melhor visualização, a Figura 2 foi gerada a partir dos mesmos dados da Figura 1, porém com foco nos valores de janela com resultados mais expressivos.</p>

<img src="https://raw.githubusercontent.com/joseflauzino/Congestion_Control/master/plot_zoom.png" alt="Figura 2"></img>

<p align="justify">Na Figura 1 fica evidente que determinados tamanhos para a janela faz com que a potência seja maior, no entanto fica fácil identificar exatamente qual pode ser o melhor valor. Para isso, a Figura 2 foi gerada a partir dos mesmos dados, no entanto com um enfoque nos tamanhos de janela com maior potência obtida.</p>
<img src="https://raw.githubusercontent.com/joseflauzino/INFO7015-TP2/master/datagrump/exerciseA/plot_zoom.png"></img>
Figura 2

<p align="justify">Assim podemos observar que o tamanho da janela com o maior aproveitamento é 13.</p>