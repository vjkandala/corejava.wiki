
Executors Class - Contains Utility Methods for executorService 

https://docs.oracle.com/javase/7/docs/api/java/util/concurrent/Executors.html

Executor Interface - execute method  -- An Executor is normally used instead of explicitly creating threads and also maintains life cycle of thread.

https://docs.oracle.com/javase/7/docs/api/java/util/concurrent/Executor.html

ExecutorService Interface - submit method 

https://docs.oracle.com/javase/7/docs/api/java/util/concurrent/ExecutorService.html

Nice Explanation : 
https://dzone.com/articles/the-executor-framework

Ways to create Pools - https://www.youtube.com/watch?v=sIkG0X4fqs4&list=PLhfHPmPYPPRk6yMrcbfafFGSbE2EPK_A6&index=6&ab_channel=DefogTech

// Creates a single thread ExecutorService

ExecutorService singleExecutorService = Executors.newSingleThreadExecutor(); - Uses Blocking Queue

// Creates a single thread ScheduledExecutorService

ScheduledExecutorService singleScheduledExecutorService = Executors.newSingleThreadScheduledExecutor();

// Creates an ExecutorService that use a pool of 10 threads

ExecutorService fixedExecutorService = Executors.newFixedThreadPool(10); - Uses Blocking Queue

// Creates an ExecutorService that use a pool that creates threads on demand
// And that kill them after 60 seconds if they are not used

ExecutorService onDemandExecutorService = Executors.newCachedThreadPool();

// Creates a ScheduledExecutorService that use a pool of 5 threads

ScheduledExecutorService fixedScheduledExecutorService = Executors.newScheduledThreadPool(5); - Uses Delay Queue

CountDownLatch : 

CountDownLatch works in latch principle,  main thread will wait until count reaches Zero. 

Main thread of application,  which calls CountDownLatch.await() will wait until count reaches zero or its interrupted by another Thread. 

One of the disadvantage of CountDownLatch is that its not reusable once count reaches to zero you can not use CountDownLatch any more, but don't worry Java concurrency API has another concurrent utility called CyclicBarrier for such requirements.

Yes, you understood correctly.  CountDownLatch works in latch principle, main thread will wait until gate is open. One thread waits for n number of threads specified while creating CountDownLatch in Java.

Any thread, usually main thread of application, which calls CountDownLatch.await() will wait until count reaches zero or its interrupted by another thread. All other thread are required to do count down by calling CountDownLatch.countDown() once they are completed or ready.

As soon as count reaches zero, Thread awaiting starts running. One of the disadvantages/advantages of CountDownLatch is that it's not reusable once count reaches to zero you can not use CountDownLatch any more.

https://stackoverflow.com/questions/17827022/how-is-countdownlatch-used-in-java-multithreading

http://javarevisited.blogspot.com/2012/07/countdownlatch-example-in-java.html

https://www.youtube.com/watch?v=Jzh3ZQc2kb8&t=56s

Cyclic Barrier : 

CyclicBarrier it also the does the same thing but there is different you can not reuse CountDownLatch once the count reaches zero.

We can reuse CyclicBarrier by calling reset() method which resets Barrier to its initial State. 

CountDownLatch is a good for one-time events like application start-up time and CyclicBarrier can be used to in case of the recurrent event e.g. concurrently calculating a solution of the big problem etc.

http://javarevisited.blogspot.com/2012/07/cyclicbarrier-example-java-5-concurrency-tutorial.html

https://www.youtube.com/watch?v=r1PdmOLrfc4&t=38s

http://www.javamadesoeasy.com/2015/03/cyclicbarrier-in-java.html

Completable Future : 

https://www.youtube.com/watch?v=ImtZgX1nmr8 - Nice Explanation
https://www.callicoder.com/java-8-completablefuture-tutorial/
