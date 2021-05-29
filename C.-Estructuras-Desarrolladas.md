***
### Lista Simplemente Enlazada 
En este caso cada nodo tiene un único enlace al siguiente nodo de la lista, esto a diferencia de una lista doblemente enlazada donde esta cuanta con una conexión hacia el nodo anterior y al siguiente, cabe aclarar que el último elemento de la lista siempre apuntará a nulo, en nuestro caso este tipo de lista fue implementada para almacenar primeramente un historial de la matriz sobre la cual se aplica el Backtraking, dicho historial es crucial a la hora de este análisis ya que nos permite analizar el estado previo de la matriz que se encuentra en ejecución, por otra parte esta estructura de datos nos permite almacenar el camino el cual se deberá sugerir para la hora de la iteración de la computadora.
* Ejemplo:




    void Pathlist::insert(int x, int y) {

        temporal = new Pathnode;
        temporal->setPos(x, y);
        if (counter == 0){
            head = temporal;
            tail = temporal;
            temporal->setNext(nullptr);
            counter++;

        }else{
            tail->setNext(temporal);
            tail = temporal;
            counter++;
        }

    }


    void Pathlist::remove() {

        temporal = head;
        Pathnode *prev;
        while (temporal->getNext() != nullptr){
            prev =  temporal;
            temporal = temporal->getNext();
        }
        prev->setNext(nullptr);
        tail = prev;
        counter--;
        delete temporal;

    }


    void Pathlist::show() {

        for (temporal = head; temporal != nullptr; temporal =  temporal->getNext()) {
            std::cout << temporal->getX();
            std::cout << "<->";
            std::cout << temporal->getY() << std::endl;
        }
    }

