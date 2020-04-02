Esta es una pequeña descripción de los errores con los que vamos a trabajar en clase.

Primero que nada, en general el valor real de una variable ![x] no lo vamos a conocer, sino que lo vamos a estar estimando con ![xh].

Si conociésemos el valor real. podríamos calcular los errores como:

**Error Absoluto:** ![E_a] \\
**Error Relativo:** ![E_r] \\

Lo que vamos a hacer en métodos iterativos es calcular el error usando la estima anterior y la actual:

**Error Absoluto:** ![Ea] \\
**Error Relativo:** ![Er] \\






[x]: http://chart.apis.google.com/chart?cht=tx&chl=x
[xh]: http://chart.apis.google.com/chart?cht=tx&chl=\hat{x}
[E_a]: http://chart.apis.google.com/chart?cht=tx&chl=E_a=|\hat{x}-x|
[E_r]: http://chart.apis.google.com/chart?cht=tx&chl=E_r=\frac{|\hat{x}-x|}{x}
[Ea]: http://chart.apis.google.com/chart?cht=tx&chl=E_i=|\hat{x}_i-\hat{x}_{i-1}|
[Er]: http://chart.apis.google.com/chart?cht=tx&chl=E_r=\abs{\frac{\hat{x}_i-\hat{x}_{i-1}}{\hat{x}_{i-1}}}
