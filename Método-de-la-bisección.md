Este Método numérico permite ~encontrar~ aproximar la raíz de una función dado un intervalo cerrado ![ab] siempre que la función sea contínua en el mismo y cumpla que: ![fafbm0] (presentar cambio de signo)

El método propone hallar el candidato a raiz ![hc] cómo:

![hcCalc] 

Luego evaluar la función ![fhc] y reemplazar uno de los extremos:

```matlab
if (f(a)*f(c))<0
    b=c;
else
    a=c;
end
```

y realizar esta iteración la cantidad de veces necesarias.

### Algunas consideraciones:

* El intervalo de búsqueda se reduce a la mitad en cada iteración.
* El error también.
* Es posible calcular el error en el paso i-esimo a priori, sin calcular el intervalo.


[ab]: http://chart.apis.google.com/chart?cht=tx&chl=[a,b]
[fafbm0]: http://chart.apis.google.com/chart?cht=tx&chl=f(a)f(b)<0
[hc]: http://chart.apis.google.com/chart?cht=tx&chl=\hat{c}
[hcCalc]: http://chart.apis.google.com/chart?cht=tx&chl=\hat{c}=\frac{a%2Bb}{2}
