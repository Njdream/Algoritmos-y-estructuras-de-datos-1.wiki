Patrón que permite restringir la instanciación de una clase únicamente se puede instanciar una sola clase
`public class Singleton{
   private singleton(){
   }
   public void do something(){
   }
   public static singleton getInstance(){
          if(instance==null){
          instance=new singleton();
          }
          return instance;
          }
         }
    main:
        singleton.getInstance().dosomething();
        singleton var= singleton.getInstance();
`