import Conditonals.SortAscending;

abstract class Animal {
abstract  void makeSound();
}
class Dog extends Animal{
public void makeSound(){
System.out.println(" Woof");
}
void describe(){
System.out.println("Dog Say Woof \n");
}

}
class Cat extends Animal{
public void makeSound(){
System.out.println("Meow");
}
void describe(){
System.out.println("Cat Says Meow");

    }
}
class Cow extends Animal{
public void makeSound(){
System.out.println("Moo");
}
void describe(){
System.out.println("Cow says Moo \n");
}

    public static void main(String[] args) {
        Cow cow  = new Cow();
        cow.makeSound();
        cow.describe();

        Dog dog  = new Dog();
        dog.makeSound();
        dog.describe();

        Cat cat  = new Cat();
        cat.makeSound();
        cat.describe();

    }
}