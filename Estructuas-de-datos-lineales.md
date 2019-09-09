TDA
(tipo de datos abstractos)
* Fundamento matemático
1. Listas enlazadas
* add
* addFirst
* addLast
* remove
* removefirst
1. Árboles
1. Grafos
1. Set/conjuntos
1. Maps/Diccionarios
1. Colas/Pilas


**Arrays**
* Una colección finita y bien definida de elementos de x tipo
*Cada elemento esta contiguo una al otro en memoria

`int[]a=new int[8];
a[0]=10;
a[7]=20;
`

* + Lectura/Escritura
* - Eliminacion/Insercción en posiciones aleatorias si no hay espacio
* - No puede crecer/decrecer por demanda

**Matrices**
* Array multidimensional

`For(int i = 0; i<a.length;i++){
sout.out(a[i]);
}
for(int i:a){ "for each
.sys.out(i)
}
`
* Filas y columnas filas columnas
int[][]m = new int  [z]     [z]
*No todos los elementos están contiguos
´for(int=0;i<a.length;i++){
for(int j=0;j<a[i].length;j++){
sys.out(a[i][j]);
}
´

List-ArrayList
     -Linkedlist

**Listas enlazadas**
* Estructura de datos dinámico
* Crece o decrece por demanda
* No esta contigua en memoria
* Lista secuencia de elementos
* Cada elemento es un nodo

* Un nodo es un objeto compuesto por dos elementos:
1. El valor que guarda o dato
1. Referencia al siguiente elemento de la lista

* La lista tiene una referencia al primer elemento
* La referencia al primero debe protegerse
* El último nodo apunta a null

* +Crece y decrece 
* +Inserción en posiciones aleatoria es rapida
* - Lectura/búsqueda es lenta


**Listas simples**
´Public boid addFirst(int element){
if(this.first==null){
this.first=new node(element);
}else{
Node temp=new Node(element);
temp.next=this.first;
this.first=temp;
}
´

´public void delete first(){
if(this.first==null){
return;
}else{
Node temp=this.first;
this.first=temp.next;
temp.next=null;
}
´

**Listas dobles**
*Puedo navegar hacia atrás

´void addFirst(int element){
if(this.first=null){
this.first=new Node(element);
}else{
Node n= new node(element);
n.next=this.first;
this.first.prev=n;
this.first=n;
}
Node n= new Node(element);
n.next=this.first;
this.first=n;
this.first.next.prev=this.first
}
´

**Listas circulares**
* Es una lista en la que cada nodo tiene un sucesor y un predecesor
1. El sucesor del "último" es el "primero"
1. El predecesor del "primero" es el "último"
* Iniciando en cualquier nodo, se puede recorrer la lista completa

* El "first" apunta al "último elemento"
* Son útiles cuando se necesita acceder rápidamente el inicio/fin de la lista
*El recorrido se detiene cuando el current es igual al first

**Pilas**
* Conjuntos de elementos colocados uno sobre el otro
* Únicamente se puede acceder el último elemento insertado
* Siempre se inserta al final (el final se llama tope)
* Naturaleza LIFO(Last input, first output)

*Tiene 3 operaciones:
1. Push: Insertar un elemento en el tope
1. Pop: Eliminar el elemento en el tope
1. Peek: Ver el elemento en el tope
* Se puede implementar con listas o con Arrays

´Class stack{
private int maxsize;
private object[] stackarray;
private in topPosition=-1;

void push(object newObject){
if(topPosition<maxsize){
stackarray[++topPosition]=newObject;
}
}
object pop(){
return stackarray[topPosition--];
´

