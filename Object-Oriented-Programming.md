## Basic of OOP
The foundation of Object Oriented Programming are:
- `Class` which is a blueprint that can contain `variables` and `method`.
- `Object` that declared based on selected class.
```java
 public class Dog {
    static int population = 0;
    // instances
    private String name;
    private String color;
    private String race;
    private int age;
    // parameterized contructor
    Dog(String name, String color, String race, int age) {
        // pass the constructor
        this.name = name;
        this.color = color;
        this.race = race;
        this.age = age;
        // static variable increment
        population++;
    }
    // method
    public void Bark() {
        System.out.println(name + ": BARK!");
    }
    public void Describe() {
        System.out.println(name + " is a " + age + " years old " 
                           + color + " " + race);
    }
    static void countPopulation() {
        System.out.println("Dog population is : " + population);
    }
}
```
The variables `name`, `color`, and `race` is an instance which initialized whenever the object is created. It can not be accessed beyond the class, and every new class declaration will creates its own instances. However, the `population` will be only created once and its value is shared between every object of the same class. Static variables and methods are independent from any instances. `countPopulation()` is declared as a `static` because only a `static` method can access `static` `variable`.

```java
        // declare new object
        Dog Jack = new Dog("Jack", "brown", "golden retriever", 4);
        Jack.Describe(); // Jack is a 4 years old brown golden retriever
        Jack.Bark(); // Jack: BARK!
        Jack.countPopulation(); // Dog population is : 1
        // declare another object
        Dog Joe = new Dog("Joe", "white", "husky", 2);
        Joe.Describe(); // Joe is a 2 years old white husky
        Joe.Bark(); // Joe: BARK!
        Joe.countPopulation(); // Dog population is : 2
        Dog.countPopulation(); // Dog population is : 2
```
It shows that each object has their own instances values, such as different name, age, and race. However, both object shares the value of `population` and `countpopulation()` method can be called through object (although the compiler will give warning saying static method should be called in a static way) and using default class.   
***
## Abstraction
```java
public abstract class Art {
    // abstract method
    abstract void Describe();
    abstract String Type();

    // concrete method
    public final void Remind()
    {
        System.out.println("This is a " + Type());
    }
}
```
Code above is an example of abstract class declaration, named `Art`. Since there are different types of arts, and different way to describe them, the class also contain abstract methods. Abstract method has no implementation and it can be said that they only give the general idea of what kinds of method is available. Thing to note is, an abstract method must be implemented in the extension.
```java
public class Painting extends Art{
    private String painter;
    private String location;
    Painting(String painter){
        this.painter = painter;
    }
    public void setLocation(String location){
        this.location = location;
    }
    @Override
    void Describe() {
        System.out.println("Created by "+ painter + " is now at " + location);        
    }
    @Override
    String Type() {
        return "Painting";
    }
}
```
The class `Painting` extend the `Art` class. It has its own properties and methods, but also has implement the method to `Describe` and return its own `Type`.
```java
       Art monalisa = new Painting("Leonardo Da Vinci");
       // Casting
        ((Painting) monalisa).setLocation("Louvre Museum");
     
        Painting starrynight = new Painting ("Vincent van Gogh");
        starrynight.setLocation("Museum of Modern Art");
```
New object can be declared by its superclass (`Art`) or the subclass (`Painting`). Since `monalisa` is declared as an `Art`, it needs to be casted to `Painting` in order to access `setLocation()`. On the other hand, `starrynight` is declared directly as a `Painting`, hence it can use the `setLocation()` method without casting.   
```java
public class Scenery extends Art{
    private String location;
    Scenery (String location) {
        this.location = location;
    }
    @Override
    void Describe() {
        System.out.println("Go to "+location+" to see this");        
    }
    @Override
    String Type() {
        return "Scenery";
    }
}
```
```java
public class Song extends Art {
    private String genre;
    private String artist;
    private String title;
    public void register(String genre, String artist, String title){
        this.genre = genre;
        this.artist = artist;
        this.title = title;
    } 
    @Override
    void Describe() {
        System.out.println(title + " is a " + genre + " by " + artist);        
    }
    @Override
    String Type() {
        return "Song";
    }
}
```
`Art` is extended into `Scenery` and `Song` with their own properties and methods. Below are different variations of implementations
```java
        Art monalisa = new Painting("Leonardo Da Vinci");
        ((Painting) monalisa).setLocation("Louvre Museum");
        
        Song mockingbird = new Song();
        mockingbird.register("rap", "Eminem", "Mockingbird");

        Scenery machupichu = new Scenery ("Peru");       
        
        monalisa.Describe(); // Created by Leonardo Da Vinci is now at Louvre Museum
        mockingbird.Describe(); // Mockingbird is a rap by Eminem
        machupichu.Describe(); // Go to Peru to see this

        // in case you forgot what they are
        monalisa.Remind(); // This is a Painting
        mockingbird.Remind(); // This is a Song
        machupichu.Remind(); // This is a Scenery
```
The major difference is `monalisa` declared as an `Art`, hence it need to be casted it order to call method in `Painting`. However, it can directly call method to `Describe()` (which has been overriden) and to `Remind()` (declared in the abstract class) directly as how `mockingbird` and `machupichu` does. The `Remind()` method in the `Art` class can not be overriden since its declared with a `final` keyword, which mean the implementation is final and cant be changed further. If a `class` has `final` keyword, it cant be inherited and if a `variable` has `final` keyword, it cant be changed. 