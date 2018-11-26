# **Enfriamiento Simulado.**

El algoritmo de enfriamiento simulado trata de reducir el recorrido que se realiza para que sea más optimo, utilizare el ejemplo del proyecto de Pasos para explicarlo, en el proyecto se utiliza el problema del cartero, el cual tiene que entregar una serie de cartas a distintas casas, pero para esto realiza un recorrido el cual le obliga a realizar un recorrido muy largo, para esto se aplica el algoritmo de enfriamiento simulado en el cual busca el recorrida más corto.
Para poder emplearlo en el ejemplo del cartero, el algoritmo busca las casas que están mas cercanas, una vez ubicadas el algoritmo realiza un recorrido mas corto que el principal, y así se consigue el camino más óptimo.

# **Funciones**

## Permutacion_aleatoria(n)

En esta función tratamos de buscar una Permutacion aleatoria desde el numero 1 a un numero que quieran definir, en este caso usaremos de 1 a 5, como se puede apreciar en la imagen, al retornar la permutación con el código nos dará como resultado una permutación en este caso se retornaría (2,3,1,4,5), pero puede dar cualquier otra permutación.

![Permutacion](https://northcentralus1-mediap.svc.ms/transform/thumbnail?provider=spo&inputFormat=jpg&cs=fFNQTw&docid=https%3A%2F%2Falumnosuady-my.sharepoint.com%3A443%2F_api%2Fv2.0%2Fdrives%2Fb!5jiDjlkDBU6_xCSfSE2xBoZ3rGHMqPJMo8D1eFIGFRiUO8FkCzg4S4qeJzwClBTo%2Fitems%2F01FMSVKIN3GXF3TTRRCJCZA6HDJJTMKSYP%3Fversion%3DPublished&encodeFailures=1&ctag=%22c%3A%7BB9CB35BB-31CE-4512-9078-E34A66C54B0F%7D%2C2%22&width=958&height=884&srcWidth=&srcHeight=)

## f(puntos, x)

En esta función se busca realizar el calculo de la distancia al recorrer los puntos, pero primero hay que conseguir el recorrido respecto a la permutación, utilizando la permutación anterior (2,3,1,4,5) se ubican los puntos en un plano Utilizando la expresión (puntos, x), en el cual la variable puntos es una lista que contiene las coordenadas de los puntos, la segunda variable “X”se refiere a la permutación actual.

(Imagen)

Una vez ubicadas conseguimos un recorrido dibujado como se ve en la siguiente imagen.

(Imagen)

Después de recorrer los puntos en el orden correcto, luego se debe calcular la distancia del recorrido utilizando el código, con el código se debe retornar la distancia total del primer punto al ultimo esto lo llamaremos como "Solucion actual".

### Modifica(x,n)

En esta función se toma dos parámetros, el primero es la permutación original obtenida en la función de "permutacion_aletoria", y el segundo es el numero de puntos que ya están determinados. En terminos comunes esta función solo tiene un proposito el cual es la retornación de otra permutación diferente a la original, para poder realizar esto se plantea mediante variables de la siguiente forma:
* X: es la permutación original en este caso es (2,3,1,4,5).
* n: son los números de puntos y en total son 5 puntos.

Para poder obtener la modificación se determina mediante el código en el cual la permutacion original se le realiza un swap, un swap es un intercambio de variable en una lista en este caso es en una permutación, luego de realizar el cambio se obtiene una nueva permatación en este caso se cambio el 2 por el lugar 5, como se puede apreciar en la imagen.

(Imagen)

## Cambio(distancia_actual, distancia_nueva, temperatura)

En esta función tiene como objetivo determinar si se necesita hacer un cambio al recorrido llamado "Solución actual", en caso de necesitar el cambio conseguimos un nuevo recorrido por lo general es mas corta este nuevo resultado se conoce como "Solución nueva", todo esto se realiza mediante la formula:

(Formula)

En realidad, lo que hace esta formula es simular la probabilidad de lanzar una moneda al aire para decidir si se hace el cambio o no. En pocas palabras esta función solo tiene que ver si el primer recorrido (Solución actual) es el mas optimo de realizar, en caso que no se determina el nuevo recorrido (Solución nueva), todo esto se consigue con la comparación de sus distancias mediante el código.

## actualiza_temp(temperatura_inicial, temperatura_final, número de interaciones)

Esta función busca realizar una actualizacion de la temperatura dependiendo del numero de iteraciones, como se puede ver en la imagen.

(Imagen)

En la imagen se puede apreciar que los valores los cuales son:
* Temperatura inicial tiene el valor de 100.
* Temperatura final es 0.01.
* Número de interaciones es 15.

Para poder calcular la temperatura actualizada se utiliza la fórmula:
**temperatura = (temperatura inicial) / (iteraciones)** 

Para calcular solo hay que sustituir los valores en la formula, en este ejemplo se retorna la temperatura con un resultado de 6.66; con el parámetro de temperatura final tiene una función de poner un "Stop" a la función, ya que si la temperatura es mas baja ahí se queda.