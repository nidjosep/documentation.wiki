
# JVM (Java Virtual Machine)
The JVM specification is both a specification and a virtual machine. The Java Virtual Machine (JVM) implements the JVM specification. JVM is responsible for running compiled java code (byte code), which is platform dependent. However, JVM implementations are platform specific.

# JRE (Java Runtime Environment)
JRE is a set of software tools that provides a runtime environment for executing Java code. It includes the JVM (Java Virtual Machine) and a set of libraries and tools necessary for running Java applications. The set of libraries includes rt.jar, which is a set of Java standard class libraries that provide a comprehensive set of APIs for performing common tasks such as reading and writing to the file system, networking, and graphical user interfaces.

In addition to the JVM and the rt.jar library, the JRE also includes other tools, such as the Java plugin for web browsers and the Java Web Start technology for launching Java applications over the network.

# JDK (Java Development Kit)
JDK is a fully loaded development kit for Java, including JRE and the development tools necessary to build, run and debug Java applications.

# Java - Compiler or Interpreter
Java is a compiled and interpreted language. A bytecode is generated when a Java program is compiled, a platform-independent representation of the program's instructions. The bytecode is then executed by the Java Virtual Machine (JVM), which acts as an interpreter, translating the bytecode into machine code that the underlying hardware can execute.

# JIT (Just-In-Time) Compiler
JIT is a component of the Java Virtual Machine (JVM) that is responsible for improving the performance of Java applications by compiling Java bytecode into native machine code just before it is executed.

When a Java program is executed, the JVM first interprets the bytecode, a compact and portable representation of the program's instructions. The JIT compiler then analyzes the frequently executed sections of the code and compiles them into native machine code, which can be executed more efficiently by the underlying hardware.

The JIT compiler is designed to balance performance and resource usage. It dynamically compiles only the code frequently executed, allowing the JVM to maintain good performance even when executing complex applications. The JIT compiler can also optimize the code for the specific hardware and operating system it runs on, further improving performance.

# Memory Allocation

In the case of Java, the variable references are stored in the stack, and the actual objects are created in the heap. Hence, we compare two objects using ==, the address hashes are compared (For example, instance1 == instance2 always returns false).

However, the equality check for strings will return true for literals because of the concept of string pools. Literals are stored in a separate space in the Heap named String pools. The literals are re-used from the same pool. String a = “123”; String b = “123” a == b => will return true.

At the same time, String c = new String (“123”) won’t use string pools; instead, it will create a new instance of 123 in the Heap. In this case, we may use the intern() method to force the usage of string pools.

Moreover, Java maintains an Integer pool from -128 to 127. The Integer.valueOf() method is also implemented to use the integer pool.

```
public static Integer valueOf(int i) {
    if(i >= -128 && i <= IntegerCache.high)
        return IntegerCache.cache[i + 128];
    else
        return new Integer(i);
}
```

# Garbage Collection
JVM is responsible for garbage collection in Java and uses the Mark & Sweep method to perform the same.

## Mark and Sweep 
1. Mark all memory allocations in the heap that has a valid reference from stack
2. Remove unmarked or unreferenced memory allocations in heap during the sweep phase 

## Young & Old Generation 
The young generation is the heap space at which the objects are placed immediately when they are created. GC happens more often in this space as most variable scopes are supposed to end quickly. Mark and sweep move unreferenced allocations to S1 first, then to S0 and later to the old generation. 

System.gc() is a request or suggestion to Java runtime. It does not either guarantee a gc call or a call to the finalize() method, which is supposed to be executed just before deleting an instance. 

Note: Runtime threads are paused when mark and sweep execute.

# Lambda Expressions
A lambda expression is a concise way to define an anonymous function in Java. It is a shorthand syntax for representing an instance of a functional interface, which is an interface that defines exactly one abstract method. Lambda expressions were introduced in Java 8 to improve the readability and conciseness of functional code.

```
Function<Integer, Integer> square = x -> x * x;
```

# Functional Interfaces
A functional interface in Java is an interface that contains only one abstract method. These interfaces are designed to be used as a functional type and can be used to represent a function as an object. Some examples of functional interfaces in Java include:

## Consumer
java.util.function.Consumer<T> is a functional interface representing an operation that takes a single input argument and returns no result.
```
Consumer<String> printItem = n -> System.out.println(n); Students.forEach(printItem);
```

## Supplier
java.util.function.Supplier<T> - a functional interface representing a supplier of results.
```
Supplier<Double> rand = () => Math.random() * 100
rand.get()
```

## Predicate
java.util.function.Predicate<T> - a functional interface that represents a predicate (a function that returns a boolean value) and can be used to test an input argument against some condition.
```
IntPredicate isEven = n -> n % 2 == 0 
isEven.test(3);
```

## Function
java.util.function.Function<T, R> - a functional interface representing a function that takes one argument and returns a result.
```
Function<String, String> Fn = n -> n * n;
```

## BiFunction
java.util.function.BiFunction<T, U, R> - a functional interface representing a function that takes two arguments and returns a result.
```
BiFunction<Integer, Integer, Integer> add = (a, b) -> a + b;
```

# Collections
<img width="800" alt="image" src="https://user-images.githubusercontent.com/71403288/216845669-28ae391d-7144-414b-8954-91c578ec012f.png">

The collection interface extends another interface, Iterable, the root interface.

**Implementation breakdown**
> **Interfaces**: List, Map, Queue, Set

> **Implementation Styles**: Array, Hash, Link or Tree



# Stream API

The Stream API in Java is a powerful and flexible mechanism for processing collections in a functional and declarative way. It was introduced in Java 8 as a part of the java.util.stream package and provides a way to represent a sequence of elements as a stream and perform operations on the elements in the stream.

```
Stream<Integer> myStream = Stream.of(1, 4, 10);
Arrays.stream() List.stream().filter(i -> i < 5).forEach(System.out::println)
```

_**Note**: In the above example, **filter** accepts a **predicate**, and **forEach** accepts a **consumer** as documented in the Lamda functions section._

## Parallel Streams 
Parallel Streams are a type of stream that allows the processing of elements in parallel using multiple cores or processors. Parallel streams are designed to improve the performance of stream operations on large data sets by dividing the work into smaller tasks and processing them in parallel. The parallel functionality is applied only to sub-streams, not to individual elements within those sub-streams. The processing of elements within each sub-stream is still done sequentially. Parallelism is achieved by processing different sub-streams concurrently.

```
myList.parallelStream().forEach(System.out::println)
```

However, it's important to be aware of the challenges of parallel processing and carefully design and implement parallel stream processing to ensure optimal performance and scalability. When splitting into substreams, there is a performance overhead, which should be only used when the stream is so large or the task performed on each item is complex and time-consuming.

## Non-Terminal Stream Operations
* filter
* map => accepts one item and returns one item
* flatMap => Converts stream to sub-streams => flatMap(i -> i.stream()).map(i -> i + 2)
* distinct
* limit

eg.
```
batchA = {s1, s2, s3}
batchB = {s3, s5, s6}
batchC = {s7, s8, s9} 

combinedBatch = {batchA, batchB, batchC}

List<Integer> studentIDs = combinedBatch.stream()
        .flatMap(Collection::stream) //equivalent to x -> x.stream(), which is splitting each item into separate sub-streams
        .filter(s -> s.marks < 10)
        .map(s -> s.id)
        .distinct()
        .limit(1).toList();
```

## Terminal Stream Operations
* collect
* toArray
* min
* max
* reduce
* forEach
* toArray
* sorted
* anyMatch //returns true if at least one value match
* allMatch //returns true if all values match
* noneMatch //returns true if none of the values match
* findAny
* findFirst

eg.
```
//gives a single value as a response, max and min are internally using reduce
Optional<String> names = combinedBatch.stream()
        .flatMap(Collection::stream)
        .map(s -> s.name)
        .distinct()
        .reduce((a, b) -> a + "," + b);
````