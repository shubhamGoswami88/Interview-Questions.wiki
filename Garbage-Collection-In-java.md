**Young Generation**

New objects are allocated in Young generation.


Minor garbage collection occurs in Young Generation.


## When minor garbage collection?

When the young generation fills up, this causes a minor garbage collection.
All the unreferenced (dead) objects are cleaned up from young generation.


###  When are objects moved from young to old generation in JVM heap?

Some of the objects which aren't cleaned up survive in the young generation and gets aged.  Eventually, such objects are moved from young to old generation.


### What is Stop the World Event?

Minor garbage collections are called Stop the World events. 
All the non-daemon threads running in the application are stopped during minor garbage collections (i.e. the application stops for while). 
Daemon threads perform minor garbage collection. (Daemon threads are low priority threads which runs intermittently in background for doing garbage collection

1a) Eden,
1b) S0 (Survivor space 0)
1c) S1 (Survivor space 1)


### The Old Generation is used for storing the long surviving aged objects (Some of the objects which aren't cleaned up survive in young generation and gets aged.  Eventually such objects are moved from young to old generation).


# Major garbage collection occurs in Old Generation.


At what time (or what age) objects are moved from young to old generation in JVM heap?
There is some threshold set for young generation object and when that age is met, the object gets moved to the old generation during gc(garbage collection) in java. 


# What is major garbage collection in java?

When the old generation fills up, this causes a major garbage collection. Objects are cleaned up from old generation.
Major collection is much slower than minor garbage collection in jvm heap because it involves all live objects. 


# Major garbage collection are Stop the World Event in java?

Major garbage collections are also called Stop the World events. 
All the non-daemon threads running in application are stopped during major garbage collections. 
Daemon threads performs major garbage collection.


# Major gc(garbage collections) in responsive applications in java?

Major garbage collections should be minimized for responsive applications because applications must not be stopped for long.


# Optimizing Major gc(garbage collections) in responsive applications in java?

Selection of appropriate garbage collector for the old generation space affects the length of the “Stop the World” event for a major garbage collection.  

# #  Permanent Generation or (Permgen) - (full garbage collection occurs in permanent generation in java)


Permanent generation Space contains metadata required by JVM to describe the classes and methods used in the application.


The permanent generation is included in a full garbage collection in java.


The permanent generation space is populated at runtime by JVM based on classes in use in the application. 


The permanent generation space also contains Java SE library classes and methods in java.


JVM garbage collects those classes when classes are no longer required and space may be needed for other classes in java.

