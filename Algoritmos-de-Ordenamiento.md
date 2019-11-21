* Mantener listas de elementos ordenados es importante para facilitar las búsquedas
* Una lista de elementos desordenados no permite realizar búsquedas de manera eficiente
* Hay muchos algoritmos de ordenamiento
* La meta es encontrar algoritmos cada vez más eficientes

* **Selection Sort**
* Consiste en buscar el menor elemento, sacarlo de la lista original este vacía
* Este enfoque es costoso en términos de espacio
* Se puede mejorar
Static void SelectSort(){
int end=size-1;
for(int current=0;current<end;current++){
swap(current,minimo(current,end));
}
}
* **BubbleSort**
* Consiste en "Empujar" el mayor hacia el final de la lista
* Únicamente se comparan elementos adyacentes

* **Insertion Sort**
* La lista se divide en dos partes:
* Elementos ordenados
* Elementos desordenados

* Este algoritmo saca el primer eliminado de la lista desordenado y lo inserta en la lista ordenada
* No existen dos listas aparte, la división es "lógica"
* Al insertar en la lista ordenada, se van corriendo los elementos hasta encontrar la posicion que le corresponde al elemento por insertar


* **MergeSort**
* Parte el array en dos
* Llama recursivamente e cada mitad
* Cuando la recursion llega a array de un elemento, se devuelve y empieza a unir un orden cada subarray

* **Quicksort**
* El más popular de los algoritmos de ordenamiento
* El más rápido en la mayoría de casos
* Particiona el arreglo en dos y se llama recursivamente en cada mitad
*  El paso inciial es calcular el pivote(elemento central del arreglo)
* Iterativamente compara los elementos previos y posteriores al pivote contra el valor del pivote
* Hacer swap de los elementos para colocarlos en la mitad que le corresponde
* Cuando los indices se cruzan,se recorre en cada mitad

* **Radixsort**
* Utiliza un enfoque distinto al reto de algoritmos de ordenamiento vistos hasta el momento
* Los algoritmos vistos consideran la llave (el elemento de la lista) como una unidad divisible
*  Por ejemplo 100 se considera el numero 100
* Sin embargo, Radixsort divide la llave en cada uno de sus dígitos y ordena por cada uno de estos

* Binary search
* Buscar un elemento en una lsita/array ordenado
* Compara el elemento central dela rray contra el elemento buscado
* si el central == buscado, termina sino:
* Central>buscado, se busca en la mitad inferior 
* Central<buscado, se busca en la mitad superior

