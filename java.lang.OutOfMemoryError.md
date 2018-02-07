**Different types of java.lang.OutOfMemoryError**

1. **Exception in thread: java.lang.OutOfMemoryError: Java heap space**
2. **Exception in thread: java.lang.OutOfMemoryError: GC Overhead limit exceeded**
3. **Exception in thread: java.lang.OutOfMemoryError: Requested array size exceeds VM limit**
4. **Exception in thread: java.lang.OutOfMemoryError: Metaspace**
5. **Exception in thread: java.lang.OutOfMemoryError: request size bytes for reason. Out of swap space?**
6. **Exception in thread: java.lang.OutOfMemoryError: Compressed class space**
7. **Exception in thread: java.lang.OutOfMemoryError: reason stack_trace_with_native_method**
8. **Out of memory:Kill process or sacrifice child**
9. **Exception in thread : java.lang.OutOfMemoryError: permgen**


java.lang.OutOfMemoryError is the commonly an indication of a memory leak in java. 
Now, let’s discuss all of them in detail

**JVM Heap memory (Hotspot heap structure)  in java consists of following elements>**
**Young Generation**
**a) Eden,**
**b) S0 (Survivor space 0)**
**c) S1 (Survivor space 1)**
**Old Generation (Tenured)**
Permanent Generation.

**Scenarios where OutOfMemoryError may be thrown**
Usually, whenever there is insufficient space to allocate an object in the Java heap OutOfMemoryError is thrown.


What happens when there is insufficient space to allocate an object in the Java heap > The garbage collector is unable make some space available to accommodate a new object, and even the java heap cannot be expanded to create new object. (See how to adjust heap size using -Xms and -Xmx jvm parameters) 


OutOfMemoryError may also be thrown when there is an insufficient native memory to support the loading of a Java class. 


OutOfMemoryError may also be thrown when an excessive amount of time is being by jvm in performing garbage collection and very little memory is being freed.


OutOfMemoryError exception can also be thrown by native library code when a native allocation cannot be satisfied (Example - if swap space is low)

