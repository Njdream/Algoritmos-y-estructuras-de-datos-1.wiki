Existen 2 tipos de "tipos" (palabras reservadas):
1. Primitivos
1. Por referencia
*        Primitivos              Por referencia
*        int                     Object
*        float                   String
*        double
*        char
*        short
*        byte

Nota: Por referencia significa que la variable guarda la posición en la memoria donde se encuentra el valor asignado

	Primitivo
* int x=5;
* int y=x;
* 	  `x-----5`
* 	  `y-----5`

Copia el valor que tiene la variable que le asignamos

	Por referencia
* String a =”ey!”;
* String b=a;
*	1------ey!
* 	a------1)
* 	b------1)

En este caso lo que copia es la dirección donde esta guardado el valor 


Para un String totalmente independiente tiene que utilizarse “new”
Ejemplo:
* String c= new String(“casa”);
* String d= new String(c);
* 1)----“casa”
* c-----1
* 3)----“casa”
* d-----3
