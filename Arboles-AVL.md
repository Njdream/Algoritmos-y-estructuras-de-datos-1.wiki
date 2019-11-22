* Uno de los supuestos de los arboles es que proveen búsquedas rápidas
* Dependiendo del orden de inserción se puede obtener un árbol como

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRDIswIDLY1TUFwPHhN3MlWf4Brx3eXwJpokiFeZ8KPeWdeOiFJfg&s)

si no estuvieran los nodos C y E.
* Qué sucede en este caso?
*  Se pierde la rapidez para buscar y se reduce a una búsqueda secuencial

*  AVL significa Adelson-Velskii y Landis
*  Es un árbol binario de búsqueda con una condición de balance, para asegurar que la profundidad sea óptima:
*  La altura a la izquierda no puede diferencias más de 1 con respecto a la derecha
*  Cada nodo tiene el factor de balance como atributo
*  Cómo se inserta en un AVL?
*  Iguala que en un BST
*   Puede resultar en una violación del balance
*   en caso de violación, se aplica una rotacion
*   Hay varios casos (II,DD,ID,DI)
