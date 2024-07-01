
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

# Comparable
The Comparable interface in Java defines elements' natural order for a particular class. When a class implements the Comparable interface, it must implement the compareTo method, which compares an instance of the class to another instance of the same. The compareTo method returns a negative integer, zero, or a positive integer, depending on whether the current instance is less than, equal to, or greater than the other instance, respectively:

```
@Override
    public int compareTo(Person other) {
        return Integer.compare(this.age, other.age);
    }
```

# Comparator
In Java, the Comparator interface defines custom comparison logic for collections (such as sorting lists) or objects. It allows sorting elements in a custom order, different than the natural ordering provided by the Comparable interface.

A Comparator implementation takes two arguments and returns an integer, positive if the first argument should be sorted after the second, negative if the first argument should be sorted before the second, or zero if they are equal.

```
public class StringLengthComparator implements Comparator<String> {
    @Override
    public int compare(String s1, String s2) {
        return Integer.compare(s1.length(), s2.length());
    }
}

Collections.sort(names, new StringLengthComparator());
```

To sort a list of objects of a custom class, you need to either implement the Comparable interface and define the compareTo method or provide a separate Comparator implementation to define the sorting logic.


# Collections
<img width="800" alt="image" src="https://user-images.githubusercontent.com/71403288/216845669-28ae391d-7144-414b-8954-91c578ec012f.png">


The collection interface extends another interface, Iterable, the root interface.

**Implementation breakdown**
> **Interfaces**: Map, List, Queue, Set

> **Implementation Styles**: Array, Hash, Link or Tree

## HashMap
HashMap implements the interface Map. HashMap uses a hash function to map keys to indices in an array, where the values are stored. When two keys hash maps to the same index, they are stored in a linked list at that index (known as a "bucket"). From Java 8, if more than eight items map to a bucket, the linked list will be converted into a balanced binary tree. When you retrieve a value, the hashmap uses the key's hash code to find the corresponding bucket and then searches the linked list for the key-value pair. The default capacity of HashMap is 16, and the load factor is 0.75. Some other key features include:

* Null keys and null values are allowed.
* The order of the elements in the HashMap is not guaranteed to be the same as the order in which they were inserted.
* HashMap is not synchronized, meaning multiple threads cannot access the HashMap simultaneously without external synchronization
* HashMap is faster than HashTable, but it is not thread-safe

## LinkedHashMap
LinkedHashMap is a class in Java that extends the HashMap class and implements the Map interface. It provides a hash table data structure that maintains a doubly-linked list running through all its entries. LinkedHashMap works similarly to HashMap, using a hash function to map keys to indices in an array where values are stored. When two keys hash the same index, they are stored in a linked list at that index (known as a "bucket"). The difference is that in LinkedHashMap, the linked list also maintains the insertion order, allowing you to iterate over the elements in a predictable order. Some key features of LinkedHashMap in Java include:

* Null keys and null values are allowed.
* The order of the elements in the LinkedHashMap is predictable and is the order in which they were inserted.
* LinkedHashMap is not synchronized, meaning multiple threads cannot access the LinkedHashMap simultaneously without external synchronization.
* LinkedHashMap is slower than HashMap due to the overhead of maintaining the doubly-linked list, but it provides a predictable iteration order.

## ArrayList
ArrayList is a class in Java that implements the List interface and provides a dynamic array data structure. ArrayList uses an array as its underlying data structure and automatically resizes the array when elements are added or removed. When the array is resized, a new array is created with a larger or smaller size and the elements are copied into the new array. The default capacity is 10. Some key features of ArrayList in Java include:

* Null elements are allowed.
* The order of elements in the ArrayList is maintained
* ArrayList is not synchronized, meaning multiple threads cannot access the ArrayList simultaneously without external synchronization.
* ArrayList provides constant-time performance for the get and set operations and linear-time performance for the add and remove operations (on average)

## Vector
Vector is a class in Java that implements the List interface and provides a dynamic array data structure with additional synchronization capabilities. It is similar to ArrayList but provides a thread-safe version of the dynamic array.

## Linked List
Linked List is a class in Java that implements both the List and Dequeue interfaces and provides a linked list data structure. Some key features of the LinkedList in Java include:

* Null elements are allowed
* The order of elements in the LinkedList is maintained
* LinkedList is not synchronized, meaning multiple threads cannot access the LinkedList simultaneously without external synchronization.
* LinkedList provides constant-time performance for the add, remove, and get first operations and linear-time performance for the get and set operations (on average)

## Priority Queue
PriorityQueue is a class in Java that implements the Queue interface and provides a priority queue data structure. In a priority queue, elements are stored based on their priority so that the element with the highest priority is always removed first. Some key features of the PriorityQueue in Java include:

* Null elements are allowed.
* The PriorityQueue is not synchronized, meaning multiple threads cannot access the PriorityQueue simultaneously without external synchronization
* The PriorityQueue provides logarithmic-time performance for the offer, poll, and peek operations

## HashSet
HashSet is a class in Java that implements the Set interface. Internally, HashSet is implemented using HashMap. Some key features of the HashSet in Java include:

* Null elements are allowed.
* The order of elements in the HashSet is not guaranteed and may change
* The HashSet is not synchronized, meaning multiple threads cannot access the HashSet simultaneously without external synchronization

## LinkedHashSet
LinkedHashSet is a class in Java that implements the Set interface, and internally it uses the LinkedHashMap. In a linked hash set, elements are stored in a doubly-linked list, allowing for fast iteration of the set in the order in which elements were inserted. Some key features of the LinkedHashSet in Java include:

* Null elements are allowed.
* The LinkedHashSet maintains the order of elements in which they were inserted.
* The LinkedHashSet is not synchronized, meaning multiple threads cannot access the LinkedHashSet simultaneously without external synchronization.

## TreeSet
TreeSet is a class in Java that implements the OrderedSet (> Set) interface and provides a Red-Black tree-based implementation of the set data structure. In a TreeSet, elements are stored in sorted order, allowing fast access to elements based on their value. Some key features of the TreeSet in Java include:

* Null elements are not allowed.
* The TreeSet maintains the elements in ascending order based on their natural order or a specified comparator.
* The TreeSet is not synchronized, meaning multiple threads cannot access the TreeSet simultaneously without external synchronization.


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