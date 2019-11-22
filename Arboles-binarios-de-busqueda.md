* cómo se elimina un elemento?
* Hay tres posibles
*  Si el nodo por eliminar es una hoja

En este caso simplemente se "corta" la referencia
* Si el nodo por eliminar tiene un solo hijo

En este caso, se "salta" el nodo por eliminar y su hijo lo remplaza
* Si el nodo por eliminar tiene dos hijos.En este caso:
1. Se busca el elemento menor en el subárbol derecho, o el mayor en el subárbol izquierdo
1. Se copia el elemento encontrado en 1 en el nodo por eliminar
1. Se ejecuta el proceso de eliminación a partir de la posición en la que se copió el elemento encontrado en 1


