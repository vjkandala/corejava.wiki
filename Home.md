Java Basics

1. Java Application are platform Independent but JVM is platform Dependent 

2. .java - > .class (compile) / ByteCode -> JVM to run this byte code

3. JVM is virtual machine which run intepretes bytecode 

4. The JDK is a superset of the JRE, and contains everything that is in the JRE, plus tools such as the compilers and debuggers necessary for developing applets and applications.

5. Java Runtime Environment contains JVM, class libraries, and other supporting files. It does not contain any development tools such as compiler, debugger, but JDK contains compilers and debuggers.
( Reference - [stack overflow](https://stackoverflow.com/questions/11547458/what-is-the-difference-between-jvm-jdk-jre-openjdk),[eureka](https://www.edureka.co/blog/what-is-java/?utm_source=blog&utm_medium=left-menu&utm_campaign=java-tutorial))

6. Features of Java : 
	a. Simple
           b. Object Oriented
	c. Secured
            d. Portable 

Basic Oops Concepts : 
1. Class - Blueprint of an Entity (https://www.tutorialspoint.com/java/java_object_classes.htm)
2. Object - creates instances based on the class which has both state(variable) and behavior(Method).
3. Abstraction - Hiding Internal things and showing the functionality.(https://www.journaldev.com/12496/oops-concepts-java-example).
4. Encapsulation -  used for access restriction to a class members and methods.(https://www.journaldev.com/12496/oops-concepts-java-example)
5. Inheritance - Inheriting from properties and behaviours from parent to child - IS A Relationship
6. Ploymorphism- object behaves differently in different situations(https://www.journaldev.com/12496/oops-concepts-java-example)
7. Association - Two Types - Aggregation(Loose Couple) and Composition(Tight Coupled)
https://javarevisited.blogspot.com/2014/02/ifference-between-association-vs-composition-vs-aggregation.html#axzz6jXWifmQA

ex: 
       
       //Composition - Tight Coupled
	
       private final Files files;
	
	Test(){
		files = new Files();
	}
	
     // Aggregate - Loose Coupled
	private List<Files> fileList;
	


Nice Explanation (http://chiragkanzariya.blogspot.com/2012/11/oops-concept-with-real-world-example.html)