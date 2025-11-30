# CT-1 Demo Question (Theory)


Write the Output of the following Program

#### Program 1

```java
public class MyClass {  
    static {  
        System.out.println("Static Block1");  
        new Class2();  
    }  
    {  
        System.out.println("Instance Block1");  
    }  
    public static void main(String[] args) {  
        new Class2();  
        System.out.println("This is Main Function");  
    }  
    {  
        System.out.println("Instance Block2");  
    }  
}  
  
class Class2 {  
    int number =10;  
    Class2() {  
        System.out.println(number);  
    }  
    {  
        System.out.println("Hello World");  
        number +=5;  
    }  
    static {  
        new MyClass();  
    }  
  
}
```

Output:
```
Static Block1
Instance Block1
Instance Block2
Hello World
15
Hello World
15
This is Main Function
```


### Program 2

```java
 class MyClass {
     static {
         System.out.println("My Class Static Block");
     }
}


public class MainClass {
    int i;
    static int cnt = 10;
    static {
        System.out.println("Welcome to Main Class");

    }
    {
        cnt = 50;
        System.out.println("Hello World");
        new MyClass2();
    }

    public static void main(String[] args) {
        System.out.println("This is Main Function");
        System.out.println(cnt);
        MainClass m = new MainClass ();
        System.out.println(m.cnt);

    }
}

class MyClass2 {
    {
        System.out.println("This is MyClass2");
    }
    static {
        MainClass.cnt += 3;
        System.out.println("Static block of MyClass2");

    }
}
```

Output:
```
Welcome to Main Class
This is Main Function
10
Hello World
Static block of MyClass2
This is MyClass2
53
```
