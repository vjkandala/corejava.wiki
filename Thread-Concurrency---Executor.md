
Executors Class - Contains Utility Methods for executorService 

https://docs.oracle.com/javase/7/docs/api/java/util/concurrent/Executors.html

Executor Interface - execute method  -- An Executor is normally used instead of explicitly creating threads and also maintains life cycle of thread.

https://docs.oracle.com/javase/7/docs/api/java/util/concurrent/Executor.html

ExecutorService Interface - submit method 

https://docs.oracle.com/javase/7/docs/api/java/util/concurrent/ExecutorService.html

Nice Explanation : 
https://dzone.com/articles/the-executor-framework

Ways to create Executor

// Creates a single thread ExecutorService

ExecutorService singleExecutorService = Executors.newSingleThreadExecutor();

// Creates a single thread ScheduledExecutorService

ScheduledExecutorService singleScheduledExecutorService = Executors.newSingleThreadScheduledExecutor();

// Creates an ExecutorService that use a pool of 10 threads

ExecutorService fixedExecutorService = Executors.newFixedThreadPool(10);

// Creates an ExecutorService that use a pool that creates threads on demand
// And that kill them after 60 seconds if they are not used

ExecutorService onDemandExecutorService = Executors.newCachedThreadPool();

// Creates a ScheduledExecutorService that use a pool of 5 threads

ScheduledExecutorService fixedScheduledExecutorService = Executors.newScheduledThreadPool(5);

CountDownLatch : 

http://www.javamadesoeasy.com/2015/03/countdownlatch-in-java.html

Cyclic Barrier : 

http://www.javamadesoeasy.com/2015/03/cyclicbarrier-in-java.html