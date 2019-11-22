* Son árboles n-arios(Pueden tener más de 2 hijos)
*  Optimizados para estar almacenados en el disco. Los árboles vistos hasta el momento asumen que están en memoria completamente
*  No es factible si hay muchos datos
*  El problema de tener una estructura en disco es la latencia asociada a estos
* Los discos son sumamente lentos en comparación a la memoria principal
*  Los B-trees están optimizados para no tener tantas operaciones en el disco
* Un B-tree gráficamente:

![](https://cdn-images-1.medium.com/max/1600/1*pE4SEz7CprzFd7Zww-axfQ.jpeg)
* Los B-trees reducen la profundidad del árbol
* Siempre está balanceado
*  Los nodos se llaman páginas
*  A excepción de la raíz, los nodos siempre están medio llenos
* Un B-tree de orden m tienen las siguientes características
1. Todas las hojas están en el mismo nivel
1. Todos los nodos tienen a lo sumo m ramas(y m-1 llaves)
1. como mínimo cada nodo(excepto la raíz) tiene al menos m/z ramas
