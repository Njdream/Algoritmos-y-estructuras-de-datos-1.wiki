**Arboles Binarios**
* Un árbol es una estructura jerárquica, es decir, la forma en la que se conectan los elementos, permite identificar niveles de importancia.

* Los árboles se componen de nodos. Cada nodo contiene un dato y una o más referencias a otros nodos.

* En un árbol binario, cada nodo tiene a lo sumo dos nodos.

* Existen árboles N-arios, en los que los nodos pueden tener más de dos nodos.

* Estructura básica de un árbol binario:



* Un árbol binario de búsqueda (BST) cumple la condición:
-El hijo derecho es mayor que la raíz. -El hijo izquierdo es menor que la raíz. -Estas condiciones se cumple en cualquier parte del árbol.

* Un BST provee búsquedas rápidas y eliminaciones/inserciones eficientes.
* **¿Cómo se define un nodo en Java?**
Class Nodo{
    int element;
    Nodo rigth;
    Nodo left;
}

* **¿Cómo se define el árbol?**
Class BTS{
    nodo root = null;
    boolean idEmpty(){
        return root == null;
        }
}
* **¿Cómo se busca en el árbol?**
al usar otra función no se usa contains(e,root), se usa contains(e), esto para no dar detalles de la programación
public boolean contains(int e){
    returns this.contains(e,root);
}

private boolean contains(int element/*acronimo:e*/, Nodo current){
    if(current == null){
        return false;
    }else if(element<current.element){
        return contains(e,current.left);
    }else if(element>current.element){
        return contains(e,current.right){
    }else{
        return true;
        }
    }
}



*si el dato no está en el árbol, entonces en algún momento pasará a (current==null), y al retornar false no se introduce nada en la lista
* **¿Cómo encontrar el mayor/menor?**
`public Nodo findMin(){`

    `return this.findMin(this.root);`

    `}`
`private Nodo findMin(Nodo current){`

    `if(current==null){`

        `return null;`

    `}else if(current.left == null){`

        `return current;`

    `}else {`

        `return findMin(current.left);`

        `}`

    `}`

 `}`

* **¿Cómo se inserta en un árbol?**
`public void insert(int e){`

    `root=this.insert(e,this.root);`

    `}`

`private insert(int e, Nodo current){`

    `if(current == null){`

        `return newNodo(e);`

    `}else if(e<current.element){`

        `current.left = insert(e,current.left);`

    `}else{`

        `current.rigth = insert(e,current.rigth);`

     `}`

     `return current;`

  `}`