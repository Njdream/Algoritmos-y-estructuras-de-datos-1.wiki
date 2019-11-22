* **dijkstra**
* **La ruta más corta entre un nodo y el resto**
* Es uno de los problemas más comunes de grafos
* Edgar Dijsktra propone un algoritmo que calcula la ruta más corta:
1. Grafo con peso
1. Grafo dirigido

![](https://image.jimcdn.com/app/cms/image/transf/none/path/s075f076504dfea8d/image/i58f7cc7829895608/version/1427305224/image.png)

* Pasos:
Asignar a todos los nodos infinitos menos al incial
* A:0
* B: ∞
* D: ∞
* C: ∞

Calcular el valor de todos los nodos a partir de A
* A:0
* B: 9
* D: 8
* C: 7
* Selecciona el nodo menor y nos movemos a este se recalculan las diastancias usando el nuevo nodo como "puente"
* A: 0
* B: 9
* D: 8
* C: 7

* Se sigue seleccionando el menor no visitado y se recalcula





* **Algoritmo de Warshall**
* Permite determinar si hay camino entre cualquier par de nodos del grafo
* Calcula la matriz de caminos de un grafo G de n vértices representado por la matriz de adyacencia A
* Define una secuencia de matrices P0,P1...,Pn
* Los elementos de cada matriz Pk[i,j] tiene un cero si no hay camino, o 1 si hay camino de Vi a V a traves Vk

* Algortimo de camino m[as corto para todos los vértices
*  se podria aplicar Dijkstra para todos los vértices, pero sería ineficiente
*  El algoritmo de Floyd-Warshall es más directo para calcular las rutas óptimas para todos los vértices
* El grafo se representa con la matriz de pesos. Si no hay arco/arista se considera infinito
* La diagonal es infinito
*  AL igual que warshall genera n matrices de nyn. En cada paso, se incorpora un nuevo vértice y se evalúan las rutas.
* De igual forma, se generan n matrices de predecesores

