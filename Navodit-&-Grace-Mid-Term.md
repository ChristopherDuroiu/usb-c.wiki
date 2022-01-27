# Terms

* Casting, specifically for Division
   * If two integers divide each other, result will be rounded to integer. If double is involved in division, result will be double.

```
System.out.println(1/3);
System.out.println(1 / 3);
System.out.println(1.0 / 3);
System.out.println(1 / 3.0);
System.out.println((double) 1 / 3);
```
```
Output:
0
0.3333333333333333
0.3333333333333333
0.3333333333333333
```

* Casting, specifically for Truncating or Rounding
   * When a double is converted to an integer, the decimal places are removed.

```
double number = 5.0 / 3;
int nearestInt = (int)(number + 0.5);
System.out.println(5.0/3);
System.out.println((int)number));
System.out.println(5.0/3 + nearestInt);
```
```
output:
1.6666666666666667
1
2
```
* Wrapper Classes, why wrap int, double
   * You can utilize methods on data types by creating a class for them (eg. Integer, Double). Concatenation, rules on mixed type Concatenation

```
ArrayList<Integer> myNumbers = new ArrayList<Integer>();
```

* Math class, specifically Random usage
    * The java.lang.Math.random() method returns a pseudorandom double type number greater than or equal to 0.0 and less than 1.0.
```
double rand = Math.random();
```

* Compound Boolean Expression
    * These are logic operators: || , && , true or false outputs 
```
Boolean a = True;
Boolean b = True;
if(a && b){
   System.out.println("Both values are the same")
} 
```
* Truth Tables
    * Table which outlines the combination of two boolean values. (T&F, T or F)

| A | B| A and B| A or B | Not A
| --- |:---:| ---:| -----:| -----:|
|False| False| False| False | True |
|False| True |False |True  | True  |
|True |False |False |True  |False  |
|True | True | True | True | False |

* Demorgan's law
    * Set of laws that determine the combination of 2 boolean variables with && / || / ! 
```
int x = 2;
int y = 3;
System.out.println(!(x < 3 && y > 2));

output: false
```

* Comparing Numbers
    * Can compare two integers with ==/>/</!=.equals()

```
int a = 10;     
int b =20;
if(a == b){
   system.out.println("a is the same as b");
}
```
* Comparing Strings
   * Can compare two strings with == or !=

```
String a = Navodit;
String b = Grace; 
if(a == b){
	System.out.println(“They are the same person”)
}
```

* Comparing Objects
   * Take an instance variable of an object and then convert it into hash to compare. 
```
Student a = new Student("Navodit", 10);
Student b = new Student("John", 11);
assertThat(a.equals(b)).isTrue();

```


* for loop, enhanced for loop
   * A loop that repeats for a certain amount of time. Enhanced for loop is used to iterate through elements in an array. 

```
    int[] numbers = {3, 9, 5, -5};
   
    for (int number: numbers) {
      System.out.println(number);
    }
```

* while loop versus do while loop
   * Iterate through a loop while the condition is true. Do while loop is similar but it is guaranteed to go through once because it checks the 
             condition after it runs the process.  
```
int a = 0;
while(a<5){
	System.out.println(a);
}
```
```
int i=10;
         do{
              System.out.println(i);
              i--;
         }while(i>1);
```
* Nested loops
    * A loop inside of another loop. Useful for two dimensional array
```
for (int row = 0; row < board.length; row++) {
    for (int col = 0; col < board[row].length; col++) {
       board[row][col] = row * col;
    }
 }
```

* Big O notation (Hash map, Binary Search, Single loop, Nested Loop)
    * describes the set of all algorithms that run no worse than a certain speed
    * Binary Search:
```
mid = (low + high)/2
if (x == arr[mid])
   return mid
else if (x > arr[mid]) // x is on the right side
   low = mid + 1
else                  // x is on the left side
   high = mid - 1
```

* Creating a Class, describe Naming Conventions
    * Identifiers can’t use reserved words. Identifiers can’t be words such as null, true and false as they are literals.
    * Classes should have a noun as their name and first letter of each interval should be capitalized.
    * Variable Names should be short and meaningful. First letter is not capitalized but every word after that is. Should avoif using "$" or "_", even though they are allowed.
    * Constants should be should be all uppercase with words separated by underscores ("_").
    * Methods should be verbs, in mixed case with the first letter lowercase, with the first letter of each internal word capitalized.  

* Class name starts with Capital letter.
    * Methods should start with lower case letters and have capital letters every new word

* Constructor, describe why there is no return
    * A constructor in Java is a special method that is used to initialize objects. The constructor is called when an object of a class is created. It can be used to set initial values for object attributes. 
    * It does not have a return because it is not directly called by your code. It's called by the memory allocation and object initialization code in the runtime.

* Accessor methods, relationship to getter
     * Method that returns the value of a certain instance variable. Need to be used if being called from another class.
 
* Mutator methods, relationship to setter, describe void return type.
     * Allow the change of instance variables outside of the class. Void return type is used because nothing has to be returned. 


```
public class Dog
{
    // Instance Variables
    String name;
    String breed;
    int age;
    String color;
 
   
    public Dog(String name, String breed,
                   int age, String color)
    {
        this.name = name;
        this.breed = breed;
        this.age = age;
        this.color = color;
    }
 
    
    public String getName()
    {
        return name;
    }

    public void setAge(String newName)
    {
       this.name = NewName
 ```

* Static variables, Class variables
     * Variables that can be anywhere in the class and don’t need to make an object to be able to use them.

* Static methods, Class methods
     * Be able to access methods without creating an object.

```
static int a = 10;

public static void main(String[] args){
   int b = 1;

   System.out.println(a + b);
}

```

* this Keyword
     * reference variable that refers to the current object
```
public class Main { 
  int x = 0; 
 
 
  public Main(int x) {
  	System.out.println(this.x);
    this.x = x; 
  } 

  public static void main(String[] args)  { 
    Main myObj = new Main(5); 
    System.out.println(myObj.x);
  } 
} 
```

* main method, tester methods
     * Method that is used to run and test certain functionalities of a class. After it is tested, the method can be deleted or be set to private. 

```

public static void newLine() {
    System.out.println();
}

public static void main(String[] args) {
    System.out.println("First line.");
    newLine();
    System.out.println("Second line.");
}
```

* Inheritance, extends
     * When the parent class’s properties extends over in another class, known as the child class
     * To extend these properties, the sub class needs to be initialized like so:

```
public class Weapon {
    private int damage;

    public void equip(){
        System.out.print("Gun Equipped");
    }

    public void getDamage(){
        System.out.println(damage);
    }

    public void setDamage(int x){
        damage = x;
    }

}
```
```
public class Shotgun extends Weapon { //Inheritance

    @Override
    public void equip() {
        System.out.println("Shotgun Equipped");
    }



}
```

* Subclass constructor, super Keyword
     * A class that is derived from another class. A class from which the subclass is derived is called a superclass
     * If a method in a subclass overrides a method in the superclass, then then method in the superclass can be called by super keyword
```
public class Superclass {

    public void printMethod() {
        System.out.println("Printed in Superclass.");
    }
}
```
```
public class Subclass extends Superclass {

    // overrides printMethod in Superclass
    public void printMethod() {
        super.printMethod();
        System.out.println("Printed in Subclass");
    }
    public static void main(String[] args) {
        Subclass s = new Subclass();
        s.printMethod();    
    }
}
```

 

* Overloading a method, same name different parameters Overriding a method, same signature of a method
     * Overriding is a feature that allows a subclass or child class to implement a method that one of its superclasses or parent classes has already implemented.
     * Forms of polymorphism

* Abstract Class, Abstract Method
     * An abstract class is a restricted class that does not have the ability to create objects and instead rely on inheritance.
     * Abstract Methods can only be used within abstract classes, and they lack bodies, which are provided by the subclass.
```
public class Main {
    public static void main(String [] args){

        Player player = new Player(); // Player Object

        player.Run(); // We only want to call this method
        player.Jump();
     }
```
```
public class Player{

    int health;
    int level;

    public void Run(){
       System.out.println("                        ,////,");
       System.out.println("                        /// 6|");
       System.out.println("                        //  _|");
       System.out.println("                       _/_,-'");
       System.out.println("                  _.-/'/   \\   ,/;,");
       System.out.println("               ,-' /'  \\_   \\ / _/");
       System.out.println("               `\\ /     _/\\  ` /");
       System.out.println("                 |     /,  `\\_/");
       System.out.println("                 |     \\'");
       System.out.println(" pb  /\\_        /`      /\\");
       System.out.println("   /' /_``--.__/\\  `,. /  \\");
       System.out.println("  |_/`  `-._     `\\/  `\\   `.");
       System.out.println("            `-.__/'     `\\   |");
       System.out.println("                          `\\  \\");
       System.out.println("                            `\\ \\");
       System.out.println("                              \\_\\__");
       System.out.println("                               \\___)");
    }

    public void Jump(){
       System.out.println(" \\O___");
       System.out.println(" __\\   \\");
       System.out.println("/  /");
       System.out.println("  /");

    }

}
```

* Object superclass methods: toString(), compare(), clone()
     * These things are the most important and are at the top of the priority list. These super class methods are at the absolute top of the hierarchy and have complete control.

```
  public String toString(){
    String topping = "";
    for (ToppingOptions t : toppings){
      topping += t + ", ";
    }
    return cheese + " cheese " + size + " pizza with " +  topping + "for $" + getPizzaPrice();
  }

}
```
* Polymorphism: any of overloading, overriding, late binding
     * Allows us to be able to perform methods in many different ways

* Late binding of object, referencing superclass object, ie Animal a = new Chicken(); Animal b = new Goat();
     * It is late bound when an object is assigned to a variable that is defined to be of type Object. Although this type of object can retain references to any other object, it lacks many of the advantages of early-bound objects.
```
class Animal {
  public void animalSound() {
    System.out.println("The animal makes a sound");
  }
}

class Pig extends Animal {
  public void animalSound() {
    System.out.println("The pig says: wee wee");
  }
}

class Dog extends Animal {
  public void animalSound() {
    System.out.println("The dog says: bow wow");
  }
}

class Main {
  public static void main(String[] args) {
    Animal myAnimal = new Animal();  // Create a Animal object
    Animal myPig = new Pig();  // Create a Pig object
    Animal myDog = new Dog();  // Create a Dog object
    myAnimal.animalSound();
    myPig.animalSound();
    myDog.animalSound();
  }
}
```
```
Output: 
The animal makes a sound
The pig says: wee wee
The dog says: bow wow
```


* Web API, REST, FETCH, Async, Request, Response, CRUD
   <img src = "https://github.com/ChristopherDuroiu/usb-c/blob/main/src/main/resources/static/images/navodit/crud.png" width=750>

   * [POJO](https://github.com/ChristopherDuroiu/usb-c/blob/main/src/main/java/com/example/sping_portfolio/controllers/student/User.java)