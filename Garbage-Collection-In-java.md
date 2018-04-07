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

