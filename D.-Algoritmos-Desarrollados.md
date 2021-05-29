### Algoritmo Genético

En el algoritmo genético cada cromosoma representa una posible solución para el orden de las piezas del rompecabezas de manera que se represente la imagen original. Entre más alto sea el fitness de un cromosoma, la solución estará más cerca de representar la imagen original. Para entender mejor el algoritmo, es recomendable comprender los siguientes conceptos:

* Gen: son bits que se utilizan para representar datos de un cromosoma. En este caso cada posición de las piezas del puzzle.
* Cromosoma: es un arreglo de bits que representan un puzzle armado. Se puede entender como un individuo.
* Fitness: es propio de un Cromosoma y se calcula según qué tanto se parezca a la imagen original.
* Población: es un conjunto de Cromosomas (individuos) de una determinada generación.

El funcionamiento del algoritmo consiste en:
1. Generar una población inicial con genes aleatorios.
2. Cruzar los mejores individuos para obtener la siguiente generación y seleccionar al mejor individuo de cada generación.
3. Repetir el paso dos hasta obtener un individuo con el mejor fitness posible.

Para la generación de la población inicial, cada individuo se genera utilizando una lista con los genes que debe tener, estos genes se representan como numeros enteros y el orden en el que se coloquen determina la posición de las piezas del puzzle. Al colocar los genes del cromosoma se realiza un parseo para representar los valores con el menor número de bits posibles.
¿Cómo se calcula el menor número de bits para representar un gen?
Para esto se calcula la menor cantidad de bits 
