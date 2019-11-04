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
