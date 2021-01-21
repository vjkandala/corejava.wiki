
Features : 

* 1. Default Method and Static Method 
* 2. Functional Interfaces 
* 3. Lamda Expression
* 4. Method References 
* 5. Stream API
* 6. Date API 
* 7. Optional

http://www.baeldung.com/java-8-interview-questions
https://www.journaldev.com/2389/java-8-features-with-examples

Default and Static Method : 

Default Method which can have Implementation in the interface and this method no need to override in the Implementation class.During Diamond Problem if both interface have same method then compiler makes sure it is overrides.

https://www.journaldev.com/2752/java-8-interface-changes-static-method-default-method

Functional Interfaces : 

@Functional Interfaces makes sure we have only one abstract method which is used in the lambda express.

http://www.logicbig.com/tutorials/core-java-tutorial/java-8-enhancements/java-functional-interfaces/

Method References : 4 Types 
* a. Reference to Static Method - ContainingClass::methodName
* b. Reference to Object Method - containingInstance::methodName
* c. Reference to an Instance Method of an Object of a Particular Type - ContainingType::methodName
* d. Reference to Constructor - ClassName::new

http://www.baeldung.com/java-8-new-features
http://www.logicbig.com/tutorials/core-java-tutorial/java-8-enhancements/method-references/

Lambda Expression : Lambda expressions are new alternative to anonymous classes with an obvious benefit of avoiding boilerplate code

InterfaceWithOneMethod interfaceInstance = (Parameter List) -> {Method Body};

http://www.logicbig.com/tutorials/core-java-tutorial/java-8-enhancements/lambda-expression/

Stream :
http://www.logicbig.com/tutorials/core-java-tutorial/java-util-stream/stream-api-intro/

Difference between Sequential and Parallel Stream :

http://www.logicbig.com/tutorials/core-java-tutorial/java-util-stream/sequential-vs-parallel/

Functional Style vs Imperative Style : 

Imperative Style 

for(String name : listOfString){
 System.out.println("name")
}

Functional Style 

listOfString.forEach(System.out::println);

https://www.youtube.com/watch?v=vHwToYEYvsU&list=PLTyWtrsGknYdqY_7lwcbJ1z4bvc5yEEZl

Map Reduce : 
http://www.java67.com/2016/09/map-reduce-example-java8.html

Java 8 Streams with Examples(ZaneAcademy)
https://www.youtube.com/watch?v=CaERsnos5p4&list=PLSM8fkP9ppPoiRtiyZA9ryXSg6LtyNb-3&index=3

Difference Between PartioningBy and GroupingBy
https://www.youtube.com/watch?v=R57Nv_yD9xU

Java 8 Basics :
https://www.youtube.com/watch?v=YgLBOV9MJRI&list=PLSg8jHkYTg9H70Okvb5M7iWAk3EPpTn_q

Java 8 :
https://www.journaldev.com/2774/java-8-stream

Reduce :
https://www.geeksforgeeks.org/stream-reduce-java-examples/

https://www.baeldung.com/java-8-sort-lambda

https://mkyong.com/java8/java-8-how-to-sort-list-with-stream-sorted/