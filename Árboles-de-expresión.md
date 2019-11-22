* Una expresión  es una secuencia de "tokens" (componentes léxicos que siguen una estructura especifica)
*  Operadores/palabras clave...
* Un árbol de expresión es un árbol binario con las siguentes, propiedades:
1. Cada hoja es un operando
1. cada raíz son operadores
1. cada subárbol es una subexpresión

![](http://www.it.uc3m.es/java/2012-13/units/arboles/guides/2/img/ast_tree.jpg)
* Los compiladores usan árboles de expresión extensamente
*  Para convertir el árbol a expresión simplemente se debe recorrer el árbol con alguna de las siguentes formas:
1. Infijo(Hijo izq, raíz, hijoderecho)
1. Postfijo(Izquierdo,derecho,raíz)
1. Pre-fijo(raíz,izquierdo,derecho)