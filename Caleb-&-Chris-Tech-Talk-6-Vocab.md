* Casting, specifically for Division
```
double a = 1.0/2; // java assumes 2 doubles and b = 0.5
double b = 1/4.0; // java assumed 2 doubles and b = 0.25
```
* Casting, specifically for Truncating or Rounding
```
int c = 1/2; // java truncates integer division to 0
int d = 5/4 ; // java truncates integer division to 1
```

* Wrapper Classes, why wrap int, double: Integer class must be capitalized and is a wrapper class (not to be confused with the data type, int) , Can create and display objects by wrapping around statements like System.out.println
```
public class Main {
  public static void main(String[] args) {
    Integer myInt = 5;
    Double myDouble = 5.99;
    Character myChar = 'A';
    System.out.println(myInt);
    System.out.println(myDouble);
    System.out.println(myChar);
  }
```
* Concatenation, rules on mixed type Concatenation
```
normal concatenation: 
String s="Sachin"+" Tendulkar";  
   System.out.println(s);//Sachin Tendulkar 

mixed type:
String s=50+30+"Sachin"+40+40;  
   System.out.println(s);//80Sachin4040

After a string literal, all the + will be treated as string concatenation operator.
```

* Math class, specifically Random usage: Math class methods - already defined, returns numbers, static (part of java.lang.Math package)
```
examples of class usage:
Math.min(5, 10);
Math.sqrt(64);
Math.abs(-4.7);
Math.random();

full class with random:
import java.lang.Math;
  
class Gfg2 {
  
    // driver code
    public static void main(String args[])
    {
        // define the range
        int max = 10;
        int min = 1;
        int range = max - min + 1;
  
        // generate random numbers within 1 to 10
        for (int i = 0; i < 10; i++) {
            int rand = (int)(Math.random() * range) + min;
  
            // Output is different everytime this code is executed
            System.out.println(rand);
        }
    }
}

```
* Compound Boolean Expression: == MEAN equal to , != MEAN not equal to , Relational operators evaluate to  || True or False , A two-way selection is written when there are two sets of statements - one to be executed when the boolean condition = true, and another set for when the boolean condition = false. 
```
public class TestNum
{
   public static void main(String[] args)
   {
     int score = 10; // Try -10 and 110
     if (score < 0 || score > 100)
     {
         System.out.println("Score has an illegal value.");
     }
     if (score >= 0 && score <= 100)
     {
         System.out.println("Score is in the range 0-100");
     }

   }
}
```
* Truth Tables:  mathematical table used in logic—specifically in connection with Boolean algebra, boolean functions, and propositional calculus

| A | B| A && B| A ll B | !A
| --- |:---:| ---:| -----:| -----:|
|True| False| False| True | False |
|False| True |False |True  | True  |
|False |False |False |False | True  |
|True | True | True | True | False |

* De Morgan's Law: show how to handle the negation of a complex conditional, which is a conditional statement with more than one condition joined by an and" && " , or or " || ".

* Comparing Numbers
```
public int compareTo(Number n1, Number n2) {
    // ignoring null handling
    BigDecimal b1 = new BigDecimal(n1.doubleValue());
    BigDecimal b2 = new BigDecimal(n2.doubleValue());
    return b1.compareTo(b2);
}
```
* Comparing Strings
```
String a = Computer;
String b = Phone; 
if(a == b){
	System.out.println(“They are both working together”)
}
```


* Comparing Objects
```
Integer a = new Integer(1);
Integer b = new Integer(1);

assertThat(a.equals(b)).isTrue();
```
* for loop, enhanced for loop: For loops are loops that iterate a variable through a list and allow the variable to be manipulated in the loop. 3 different parts for a loop header - (initialization, Boolean expression, increment/decrement) Before the first Boolean expression is evaluated, the initialization statement is  executed. Loop control variable. Both for loops and while loops can be used interchangeably when coding. If we are repeating statements for a unknown # of time, a while loop is better because it isolates the Boolean expression. 
```
String[] cars = {"Volvo", "BMW", "Ford", "Mazda"};
for (String i : cars) {
  System.out.println(i);
}
```
* while loop versus do while loop: These iteration statements change the control of the statements until a condition is met. A boolean expression is evaluated b4 each of the iterations including the 1st. If “true” the loop is created. If “false” the iteration ceases/dies. 

* nested loops: An enhanced for loop has a variable in the header , In each iteration, the variable is assigned to a copy of an element without using the element’s index. Assigning a new value doesn’t change the value stored in the array.

* Big O notation (Hash map, Binary Search, Single loop, Nested Loop)

* Creating a Class, describe Naming Conventions

* Constructor, describe why there is no return: Constructor needs to initialize the above instance variables, so you must set gradeLevel, name, and age. When a constructor is called, the parameters are local variables, so the variables are only defined inside that constructor. The parameter names are different from the instance variables.

* Accessor methods, relationship to getter

* Mutator methods, relationship to setter, describe void return type

* Static variables, Class variables

* Static methods, Class methods

* this Keyword: In a non-static method/constructor, “This” is a reference to the object - which is called by method/constructor. 
“This” can be used to pass the object as a parameter in a method. 

* main method, tester methods

* Inheritance, extends: Inheritance can be used to create class hierarchy where the parent classes are called “superclasses” and the child classes are called “subclasses”
Benefits to inheritance:
- You don’t need rewrite the methods for every subclass
- Makes high-level classes more reusable
- Organizes the code
- Easier to maintain the program

* Subclass constructor, super Keyword: Keyword: Super can be used to call a superclass's constructors and methods. Superclass method can be called in a subclass by using Super with the method name and passing appropriate parameters. 


* Overloading a method, same name different parameters

* Overriding a method, same signature of a method: Subclasses of Object often override the equals and toString methods with class-specific implementations. Inherit methods - public methods in the superclass become public methods of the subclass. Override methods  - new and different implementation of an already existing method in the superclass

* Abstract Class, Abstract Method

* Object superclass methods: toString(), compare(), clone():  Subclasses of Object often override the equals and toString methods with class-specific implementations.

* Late binding of object, referencing superclass object, ie Animal a = new Chicken(); Animal b = new Goat();

* Polymorphism: any of overloading, overriding, late binding: Utilize the Object class through inheritance. At compile time, methods in or inherited by the declared type determine the correctness of a non-static method call. When you run-time - the actual type is executed for a non-static method call. 
