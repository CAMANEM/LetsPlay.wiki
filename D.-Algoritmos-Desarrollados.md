# Algoritmo Genético

En el algoritmo genético cada cromosoma representa una posible solución para el orden de las piezas del rompecabezas de manera que se represente la imagen original. Entre más alto sea el fitness de un cromosoma, la solución estará más cerca de representar la imagen original. Para entender mejor el algoritmo, es recomendable comprender los siguientes conceptos:

* Gen: son bits que se utilizan para representar datos de un cromosoma. En este caso cada posición de las piezas del puzzle.
* Cromosoma: es un arreglo de bits que representan un puzzle armado. Se puede entender como un individuo.
* Fitness: es propio de un Cromosoma y se calcula según qué tanto se parezca a la imagen original.
* Población: es un conjunto de Cromosomas (individuos) de una determinada generación.

El **funcionamiento** del algoritmo consiste en:
1. Generar una población inicial con genes aleatorios.
2. Cruzar los mejores individuos para obtener la siguiente generación y seleccionar al mejor individuo de cada generación.
3. Repetir el paso dos hasta obtener un individuo con el mejor fitness posible.

Para la generación de la población inicial, cada individuo se genera utilizando una lista con los genes que debe tener, estos genes se representan como numeros enteros y el orden en el que se coloquen determina la posición de las piezas del puzzle. Al colocar los genes del cromosoma se realiza un parseo para representar los valores con el menor número de bits posibles.

### ¿Cómo se calcula el menor número de bits para representar un gen?

Para esto se calcula la menor cantidad de bits que se requieren para representar el número de piezas en los que en los que se dividió la imagen. Ej: si la imagen se dividió en 9 piezas, se calcula la cantidad de bits que se requieren para representar un 9. Esto permite ahorrar los bits que se desperdiciarían si se utilizara un numero entero (32) para cada gen.

Ahora bien, el número de genes será igual al número de piezas.

A continuación se muestra el constructor para un cromosoma de primera generación:

     Chromosome::Chromosome(const int *_puzzle_size, const int *_total_bits, const int *_bits_per_gene) {
    
            genes.resize(*_total_bits);
            int bit_position = *_total_bits-1;
            std::vector<int> values;
    
            for (int i = 0; i < *_puzzle_size; i++) {
                values.push_back(i);
            }
    
            // Recorre cada gen(rango de bits) y elige un numero aleatorio para cada gen
            for (int i = 0; i < *_puzzle_size; i++) {
    
                std::bitset<32> binary_number(randInt(&values) );
    
                // Escribe el numero aleatorio en el debido gen. Se va escribiendo de derecha a izquierda,
                for (int j = *_bits_per_gene-1; 0 <= j; j--) {
    
                    genes.set(bit_position, binary_number[j]);
                    bit_position--;
                }
            }
            setFitness(_puzzle_size, _total_bits, _bits_per_gene);
        }

Para el cruce, se toman dos cromosomas y se calcula la mejor posición del cromosoma a partir del cual realizar el cruce de genes. A partir de dicho punto se intercambian los genes(bits) y se obtiene un nuevo Cromosoma. Es importante aclarar que si un hijo presenta un mismo gen más de una vez, su fitness será igual a cero. Esto se debe a que si se repiten genes es lo mimo que si se repitieran piezas en el puzzle.

***

# Backtracking

Lo que busca el algoritmo es encontrar un posible camino desde un punto de partida hasta uno de llegada, donde el primero de estos será siempre la posición en la que se encuentre la bola a la hora de realizar el análisis, por otra parte, el punto de llegada siempre será la cancha del jugador.

La implementación de este se realizó mediante dos listas enlazadas, una en la cual se va almacenando el estado de la matriz después de cada iteración, donde al llegar a analizar una posición la cual no cuanta con salida, solicita a esta lista la última matiz almacenada y bajo esta se busca un nuevo camino por el cual llegar al punto final o de llegada, adicionalmente se cuenta con otra lista la cual va almacenando el camino que posteriormente se deberá mostrar en la parte grafica.

Finalmente se cuanta con una matriz booleana, la cual representa en el caso de ser false el estado, una posición de no retorno o una posición la cual si se analiza no tendrá una salida:
A continuación se muestra el análisis de algunas de las posiciones en la matriz, al igual que la llamada recursiva requerida para este análisis:




    bool Backtracking::Path(int matrix[9][13], int i, int j) {

        if (matrix[i+1][j] == 4 || matrix[i-1][j] == 4 || matrix[i][j+1] == 4 || matrix[i][j-1] == 4 ){
            std::cout << "FOUND" << std::endl;
            path.show();
            founded = true;

        }
        else{
            if (!founded){
                if (counter == 0){
                    matrix[i][j] = 1;
                }
                counter++;

                // Top edge
                if (i == 0 ){
                    //TRC
                    if (j == 12){

                        if (matrix[i+1][j] == 0 && visited[i+1][j]){
                            matrix[i+1][j] = 1;
                            track.insert(matrix);
                            path.insert(i+1, j);
                            Path(matrix,i+1, j);

                        }
                        else if (matrix[i][j-1] == 0 && visited[i][j-1]){
                            matrix[i][j-1] = 1;
                            track.insert(matrix);
                            path.insert(i, j-1);
                            Path(matrix, i, j-1);
                        }
                        else{
                            visited[i][j] = false;
                            memcpy(matrix, track.tail->matrix, sizeof(int) * 9 * 13);
                            track.remove();
                            Path(matrix, i, j);
                        }}













