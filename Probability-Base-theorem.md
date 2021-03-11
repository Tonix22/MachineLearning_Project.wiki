# Redes bayesianas

## Notación

<img src="https://latex.codecogs.com/gif.latex?P(x,y)&space;=&space;P(x\cap&space;y)" title="P(x,y) = P(x\cap y)" />

## Conditional Probability 

**Diagrama de conjuntos**

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/9b/Conditional_probability.svg/1280px-Conditional_probability.svg.png" alt="drawing" width="300"/>

Imagen1 Diagrama de conjuntos con distintas probabilidades

**Ecuacion de probabilidad condicional**

<img src="https://latex.codecogs.com/gif.latex?P(A|B)&space;=&space;\frac{P(A&space;\cap&space;B)}{P(B)}" title="P(A|B) = \frac{P(A \cap B)}{P(B)}" />

[[images/ADadoB.jpg | height = 80px]]

Dicho de otra forma

<img src="https://latex.codecogs.com/gif.latex?P(Efecto|Causa)&space;=&space;\frac{P(Efecto&space;\cap&space;Causa)}{P(Causa)}" title="P(Efecto|Causa) = \frac{P(Efecto \cap Causa)}{P(Causa)}" />

**Demostración**

Demonstración basada en la imagen 1

P(A) = 0.30 + 0.10 + 0.12 = 0.52. 
Sin embargo, las probabilidades condicionales se pueden ver de la siguiente forma.  

P(A|B1) = 1 // esto se debe a que siempre que pase B1 va pasar A 

<img src="https://latex.codecogs.com/gif.latex?P(A|B_2)&space;=&space;\frac{.12}{.12&plus;.04}&space;=&space;.75" title="P(A|B_2) = \frac{.12}{.12+.04} = .75" />

P(A|B3) = 0.

## Teorema de Bayes

Segun la fenomenologia, es cómun preguntar la probabilidad de un effecto dado una causa, pero se puede invertir el analisis?
puedo yo preguntar cual sera la probabiliad de mi causa si llegara a tener un efecto?. Estariamos de cierta forma anticipando. Para esto surge el teorema de bayes. 

[[images/Visualizacionbayes.png| height = 200px]]

Demonstración del teorema

Evento A dado B

<img src="https://latex.codecogs.com/gif.latex?P(A|B)&space;=&space;\frac{P(A\cap&space;B)}{P(B)}" title="P(A|B) = \frac{P(A\cap B)}{P(B)}" />

Evento B dado A

<img src="https://latex.codecogs.com/gif.latex?P(B|A)&space;=&space;\frac{P(B\cap&space;A)}{P(A)}" title="P(B|A) = \frac{P(B\cap A)}{P(A)}" />

Podemos Igualar ambas ecuaciones con el siguiente termino

<img src="https://latex.codecogs.com/gif.latex?P(A\cap&space;B)=P(B\cap&space;A)" title="P(A\cap B)=P(B\cap A)" />

Se genera la igualdad de ambas por la intersección

<img src="https://latex.codecogs.com/gif.latex?P(A|B)*P(B)&space;=&space;P(B|A)*P(A)" title="P(A|B)*P(B) = P(B|A)*P(A)" />

**Theorema de bayes**

<img src="https://latex.codecogs.com/gif.latex?P(A|B)=&space;\frac{P(B|A)*P(A)}{P(B)}" title="P(A|B)= \frac{P(B|A)*P(A)}{P(B)}" />


## ¿Como generar las probabilidades?

<img src="https://latex.codecogs.com/gif.latex?P&space;=&space;\frac{Casos\quad&space;Favorables}{Casos\quad&space;posibles}" title="P = \frac{Casos\quad Favorables}{Casos\quad posibles}" />

Dado la siguiente ecuación podemos pensar de la siguiente forma, tengo un escenario o juego con cierto numero de posibles movidas, las cuales pueden estar acotadas por una cierta estrategia. Para saber el numero de casos favorables, es necesario correr multiples veces el mismo escenario, para saber cuantas veces se cumple dicha condicion y cuantas no, de esta forma iremos calculando las probabilidades.  

## Redes bayesianas
Las aristas representan dependencias condicionales; los nodos que no se encuentran conectados representan variables las cuales son condicionalmente independientes de las otras. Cada nodo tiene asociado una función de probabilidad que toma como entrada un conjunto particular de valores de las variables padres del nodo y devuelve la probabilidad de la variable representada por el nodo.

<img src="https://upload.wikimedia.org/wikipedia/commons/9/97/Red_Bayesiana_Simple.png" alt="drawing" width="600"/>

### D-Separation
Esta definición puede ser más general mediante la definición de la "d" de separación de dos nodos, donde d es direccional


<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/e/eb/Diagram_of_a_Markov_blanket.svg/225px-Diagram_of_a_Markov_blanket.svg.png" alt="drawing" width="200"/>

Sea P un camino (es decir, una colección de aristas, que es como un camino, pero cada una de cuyas aristas pueden tener cualquier dirección) de un nodo de u a v. Entonces P se dice que es d-separado por un conjunto de nodos Z si y sólo si (al menos) uno de cumple lo siguiente:

1. P contiene una cadena dirigida, x ... ← m ← … y o y … → m → … x , de manera tal que el nodo medio de m está en Z.
2. P contiene una divergencia, x ... ← m → … y , de manera tal que el nodo medio de m está en Z.
3. P contiene una convergencia, x ... →  m ← … y de manera tal que el nodo medio de m está en Z.

Así, u y v se dice que están d-separados por Z si todas las rutas entre ellos son d-separados. Si U y V no son d-separados, se les llama d-conectado. 





