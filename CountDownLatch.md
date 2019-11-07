CountDownLatch (introduced in JDK 5) is a utility class which blocks a set of threads until some operation completes.
A CountDownLatch is initialized with a counter(Integer type); this counter decrements as the dependent threads complete execution. But once the counter reaches zero, other threads get released.

Example: https://www.baeldung.com/java-countdown-latch