* You have thread T1, T2, and T3. How will you ensure that thread T2 is run after T1 and thread T3 after T2?

Ans. it can be achieved by using the joinmethod of Thread class.
join() method which allows one thread to wait until another thread completes its execution. If t is a Thread object whose thread is currently executing, then t.join() will make sure that t is terminated before the next instruction is executed by the program.
https://www.geeksforgeeks.org/joining-threads-in-java/

* What is the advantage of new Lock interface over synchronized block in Java?

Ans. 

* What is the difference between the Runnable and Callable interfaces? How are they used?

Ans. The Runnable interface has a single run method. It represents a unit of computation that has to be run in a separate thread. The Runnable interface does not allow this method to return value or to throw unchecked exceptions.

The Callable interface has a single call method and represents a task that has a value. That’s why the call method returns a value. It can also throw exceptions. Callable is generally used in ExecutorService instances to start an asynchronous task and then call the returned Future instance to get its value.

* What is a daemon thread, what are its use cases? How can you create a daemon thread?

Ans. A daemon thread is a thread that does not prevent JVM from exiting. When all non-daemon threads are terminated, the JVM simply abandons all remaining daemon threads. Daemon threads are usually used to carry out some supportive or service tasks for other threads, but you should take into account that they may be abandoned at any time.
To start a thread as a daemon, you should use the setDaemon() method before calling start().