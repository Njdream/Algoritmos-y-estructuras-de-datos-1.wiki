Delegar la construcción de na clase compleja a una clase complementaria

***

public class Phone {
private camara;
private radio;
private touchID;
private waterproof;
public phone(Builder builder){
this.camara=builder.camara;
public static class Builder{
camara;
radio;
touchID;
waterproof;
public builder with(camara(pcamara)){
this.camara=p
return this;
}
public phone build(){
return newPhone(this)
Phone p2= new phone.Builder()
.withCamara();
.withRadio();
.build();

***

