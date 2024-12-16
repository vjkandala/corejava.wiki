
Features of Java : 

* Object Oriented 
* Secured - jvm will verify proper byte code or not.
* Portable - Write Once run anywhere
* Multi Threaded

* Encapsulation - Data Hiding
* Abstraction - Hiding the implementation details showing functionality 
* Polymorphism - Exhibit different behaviors in different situation - Overload and Overriding
* Inheritance - Inheriting property from parent to child

Reference : http://www.javamadesoeasy.com/2015/06/4-oops-object-oriented-programming.html

* Constructor : 

1. Will have same Name of class with no return type

2. Only access modifiers are allowed 

3. No inheritance with constructors and constructor first statement will be super() or this().

4. interface will not have constructors unlike abstract classes.

5. Constructors can be overridden

6. If Constructors throws runtime exceptions its fine but with checkedException need to be handled.

Runtime Exception ex : 
public final class Demo4 {
    
    Demo4() throws NullPointerException{
        
    }

    public static void main(String args[]) {
        Demo4 d = new Demo4();
    }
}

Checked Exception : 

public final class Demo4 {
    Demo4() throws IOException{
    }

    public static void main(String args[]) {
        try {
            Demo4 d = new Demo4();
        }catch (Exception ex){         
        }
    }
}

* Abstraction Vs Interface 

1. In Interface variable are public static final and method are public abstraction - 100 % abstraction but abstraction can have both abstract and implementation methods 

2. Interface solves multiple inheritance / Diamond Problem

3. Interface will not have constructors 

4. By Default all interface are abstract.

http://www.javamadesoeasy.com/2015/06/10-differences-between-interface-and.html

* Method Overloading vs Overriding 

* Overloading : 

1. Same method name with different ordering of arguments

2. Wont consider Access Specifier, Return types or exception

3. overload can happen in same class or subclass both 

4. Private, static and final methods can be overloaded

http://www.javamadesoeasy.com/2015/06/method-overloading-in-java-in-detail.html

* Overidding : 

1. Should have same method with same arguments 

2. Consider access specifier, Return type and exception 

3. Override happen in the subclass

4. private/static/final class can't be overridden

5. Restrictive access level can't impose to the access specifiers

6. Method overriding by changing the return type, but only Covariant return type are allowed. 

7. can throw exception - checked Exception, Unchecked Exception 

* Checked Exception - 

Overriding method must not throw new or broader checked exception in java.
though Overriding method may throw new narrower(subclass) of checked exception.

* Unchecked Exception/Runtime Exception - 
Overriding method can throw any runtime exception in java.
http://www.javamadesoeasy.com/2015/06/method-overriding-in-java-in-detail.html

https://beginnersbook.com/2014/01/exception-handling-in-method-overriding-with-example/#:~:text=Rule%3A%20An%20overriding%20method%20(the,class)%20throws%20exceptions%20or%20not.&text=The%20overriding%20method%20can%20throw,declared%20in%20the%20overridden%20method.

* Difference between Overloading and overriding ?

http://www.javamadesoeasy.com/2015/06/10-difference-between-method.html

* Static : 

http://www.javamadesoeasy.com/2015/05/static-keyword-in-java-variable-method.html

Two Types of Variables : 
1. Static - Class Level Variables
2. Non Static - Object Level Variables 

For example, let's say we are working on a banking application. Non-static variables on a bank account

would be account number. For example 123 and 456 or two different account numbers and balance, each account

will have its own balance, 5000 in one account and 10000 in one account.

So non-static variables are different for each object. They are object level variables.

Each object will have its own values for the non-static variables. Whereas static variables, for example

the bank name is common.

Let's say we are developing this application for Chase Bank.

Then the banks name would be Chase, which is common across accounts.

So this is static.

https://gehc2.udemy.com/course/corejavamadeeasy/learn/lecture/5585364#overview