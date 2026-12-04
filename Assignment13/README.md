
   ____      _
  / __ \    | | ___  _ __
 / / _` |_  | |/ _ \| '_ \
| | (_| | |_| | (_) | | | |
 \ \__,_|\___/ \___/|_| |_|
  \____/




2.1
8-queens:
92 

Result value: #130421715866360 
Used 112 cpu milli-seconds
Number of GC: 0


4 queens 
2 

Result value: #135109155635960 
Used 788 cpu milli-seconds
Number of GC: 0


The three categories of tests are programs that succeed, programs with type errors in both micro-Java and Java and programs with type errors in micro-Java

We did not change any of the test and this is the output of running the test suite:
Programs that succeed.
ex01.java: ERROR
ex02.java: ERROR
ex03.java: ERROR
ex04.java: ERROR
ex05.java: ERROR
ex06.java: ERROR
ex07.java: ERROR
ex08.java: ERROR
ex09.java: ERROR
ex09.java: ERROR
ex10.java: ERROR
ex11.java: ERROR
ex12.java: ERROR
ex13.java: ERROR
ex14.java: ERROR
ex15.java: ERROR
ex15.java: ERROR
ex15.java: ERROR
ex16.java: ERROR
ex17.java: ERROR
ex18.java: ERROR
ex19.java: ERROR
ex20.java: ERROR
ex21.java: ERROR
ex22.java: ERROR
ex23.java: ERROR
ex24.java: ERROR
ex25.java: ERROR
ex26.java: ERROR
ex27.java: ERROR
ex28.java: ERROR
ex29.java: ERROR
ex30.java: ERROR
ex31.java: ERROR
ex33.java: ERROR
ex34.java: ERROR
ex34.java: ERROR
ex34.java: ERROR
ex34.java: ERROR
ex35.java: ERROR
ex35.java: ERROR
ex35.java: ERROR
ex35.java: ERROR
ex36.java: OK
ex37.java: ERROR
ex37.java: ERROR
ex37.java: ERROR
ex37.java: ERROR
ex38.java: ERROR
ex38.java: ERROR
ex38.java: ERROR
ex38.java: ERROR
ex38.java: ERROR
ex39.java: ERROR
ex39.java: ERROR
ex39.java: ERROR
ex39.java: ERROR
ex39.java: ERROR
ex40.java: ERROR
ex40.java: ERROR
ex40.java: ERROR
ex41.java: ERROR
ex41.java: ERROR
ex41.java: ERROR
ex42.java: ERROR
ex43.java: ERROR
ex43.java: ERROR
ex43.java: OK
ex43.java: ERROR
ex44.java: ERROR
ex44.java: ERROR
ex44.java: ERROR
ex44.java: ERROR
ex45.java: OK
ex45.java: ERROR
ex45.java: ERROR
ex45.java: ERROR
ex46.java: ERROR
ex47.java: ERROR
ex48.java: ERROR
ex48.java: ERROR
ex49.java: ERROR
ex50.java: OK
ex50.java: OK
ex51.java: ERROR
ex52.java: ERROR
ex53.java: ERROR
ex55.java: ERROR
ex55.java: ERROR
ex56.java: ERROR
ex56.java: ERROR
ex56.java: ERROR
ex57.java: ERROR
ex57.java: ERROR
ex58.java: ERROR
ex59.java: ERROR
ex63.java: ERROR
ex70.java: OK
ex71.java: ERROR
ex73.java: ERROR
ex74.java: ERROR
ex75.java: ERROR
ex77.java: ERROR
Programs with type errors in both micro-Java and Java.
exF01.java: OK
exF02.java: OK
exF03.java: OK
exF04.java: OK
exF05.java: OK
exF06.java: OK
exF07.java: OK
exF08.java: OK
exF09.java: OK
exF10.java: OK
exF11.java: OK
exF12.java: OK
exF13.java: OK
exF14.java: OK
exF15.java: OK
exF16.java: OK
exF17.java: OK
exF18.java: OK
exF19.java: OK
exF20.java: OK
exF21.java: OK
exF22.java: OK
exF23.java: OK
exF24.java: OK
exF25.java: OK
exF26.java: OK
exF27.java: OK
exF28.java: OK
exF29.java: OK
exF30.java: OK
exF31.java: OK
exF32.java: OK
exF33.java: OK
exF34.java: OK
exF35.java: OK
exF36.java: OK
exF37.java: OK
exF38.java: OK
exF39.java: OK
exF44.java: OK
exF45.java: OK
exF47.java: OK
exF61.java: OK
Programs with type errors in micro-Java.
exF40.java: OK
exF41.java: OK
exF42.java: OK
exF43.java: OK
exF59.java: OK
exF60.java: OK
exF62.java: OK
exF63.java: OK


Compiling with javac does not work:
> javac ex55.java 
Picked up _JAVA_OPTIONS: -Djava.util.prefs.userRoot=/home/natthias/.config/java -Djavafx.cachedir=/home/natthias/.cache/openjfx
ex55.java:45: error: method print in class BData cannot be applied to given types;
    print(this.data);
    ^
  required: no arguments
  found:    boolean
  reason: actual and formal argument lists differ in length
ex55.java:61: error: method print in class IData cannot be applied to given types;
    print(this.data);
    ^
  required: no arguments
  found:    int
  reason: actual and formal argument lists differ in length
ex55.java:142: error: cannot find symbol
      println();
      ^
  symbol:   method println()
  location: class LinkedList
ex55.java:211: error: cannot find symbol
          print (col.get(j).getI());  
          ^
  symbol:   method print(int)
  location: class Main
ex55.java:214: error: cannot find symbol
        println();
        ^
  symbol:   method println()
  location: class Main
ex55.java:225: error: cannot find symbol
    println();
    ^
  symbol:   method println()
  location: class Main
ex55.java:226: error: cannot find symbol
    println(numSol);
    ^
  symbol:   method println(int)
  location: class Main
7 errors


2.2
Class label:
VERBOSE: Compiling file JavaEx/ex01.java

VERBOSE: Class Environment: 
  A (L2_class_A): Object:
  Field Environment with next offset 2:
    A.i:int -> 1
  vTable Environment with next offset 0:

  B (L3_class_B): A:
  Field Environment with next offset 3:
    A.i:int -> 1
    B.i:int -> 2
  vTable Environment with next offset 0:

  Main (L5_class_Main): Object:
  Field Environment with next offset 1:

  vTable Environment with next offset 1:
    (main, ()) -> (0,L4_main)
  Object (L1_class_Object): :
  Field Environment with next offset 1:

  vTable Environment with next offset 0:

What is the purpose of the class label for class B?
    a unique identifier for the class vtable

What is the index of field B.i in instance objects of type B?
    2

How many bytecode instructions are generated?
    74


Compilled with debug:

What label is used for the main method called when running the program?
    LABEL L4_main
What is the label of the class containing the main method and what is the index of the main method in the virtual method table?
    - LABEL L5_class_Main
    - 1


Compile ex02.java with -debug

Explain the bytecode instructions used to create an instance object for the main method, load command line arguments and call the main method.
    - the PUSHLAB puts the label for the main class onto the stack
    - The HEAPALLOC 4 1 allocates space for the main class (size 1) on the heap
    - HEAPCOPY 1 copies the label (L10_class_Main) for main class into the heap
    - LDARGS copies command line arguments to the stack, here we need 0 argument
    - VCALL calls method 0 which is the main method in the main class's vtable


Explain what code line addresses contains the class descriptor, that is, virtual method table, for class B
    LABEL L8_class_B
        284: LabelAddr L4_f
        285: LabelAddr L5_fSuper
        286: LabelAddr L6_i2Super
        287: LabelAddr L7_g

Explain what code line addresses contain the code for method f() in class B.
    LABEL L4_f
        288: GETBP
        289: CSTI 0
        291: ADD
        292: STACKADDR
        293: LDD
        294: CSTI 3
        296: HEAPADDR
        297: LDD
        298: RET 1
        300: INCSP 0

Explain the bytecode instructions for method f() in class B. For instance, what index in the instance object is used to access field this.i2.
    LABEL L4_f #xxx: JON: LOAD THIS POINTER
        288: GETBP
        289: CSTI 0
        291: ADD
        292: STACKADDR
        293: LDD #xxx JON: 
        put b.i2 onto the stack
        294: CSTI 3
        296: HEAPADDR
        297: LDD
        return b.i2
        298: RET 1
        300: INCSP 0
    
    the index of b.i2 is 3


2.3
Label for super.f(2):
    L2_f

Label for a.f(1)
    L2_f


number of methods, their method signatures, and offsets in the virtual method tables
    A: 3 methods:
        signature: f, (boolean): offset 1
        signature: f, (C): offset 0
        signature: g, (C): offset 2
    B 8 methods
        signature: f, (boolean): offset 1
        signature: f, (C): offset 0
        signature: f, (D): offset 3
        signature: g, (C):offset 2
        signature: g, (D): offset 4
        signature: superf, (boolean): offset 7
        signature: superf, (C): offset 5
        signature: superf, (D): offset 6
    C 0 methods
    D 0 methods
    Main 1 method
        siganture: main, (): offset 0

local variable environment
    rho[
        a:  A1,
        b:  B1,
        d:  D1,
        c:  C1,
        c2: C2,
        d2: D2,
        c3: D3,
        ba: B2,
        c4: D2,
        c5: C3,
        c6: C4,
        c7: D4,
        O:  D5,
    ]

2.4


14:
class env:
    B
    field env:
        B.x:int -> 1
    vtable env:
        B.m, () -> 0
class env:
    C
    field env:
        B.x:int -> 1
        C.x:boolean -> 2
    vtable env:
        B.m, () -> 0
class env:
    Main
    field env:
    vtable env:
        Main.main, () -> 0
class env:
    Object
    field env:
    vtable env:

15:
class env:
    Main
    field env:
    vtable env:
        Main.main, (int) -> 0
class env:
    Object
    field env:
    vtable env:
class env:
    Node
    field env:
        Node.next:Node -> 1
        Node.prev:Node -> 2
        Node.Item:int -> 3
    vtable env:
class env:
    LinkedList
    field env:
        LinkedList.first:Node -> 1
        LinkedList.last:Node -> 2
    vtable env:
        LinkedList.addLast (int) -> 0
        LinkedList.printForwards () -> 1
        LinkedListprintBackwards () -> 2


From the -verbose output: and ours looks nice

14:
VERBOSE: Class Environment: 
  B (L3_class_B): Object:
  Field Environment with next offset 2:
    B.x:int -> 1
  vTable Environment with next offset 1:
    (m, ()) -> (0,L2_m)
  C (L4_class_C): B:
  Field Environment with next offset 3:
    B.x:int -> 1
    C.x:boolean -> 2
  vTable Environment with next offset 1:
    (m, ()) -> (0,L2_m)
  Main (L6_class_Main): Object:
  Field Environment with next offset 1:

  vTable Environment with next offset 1:
    (main, ()) -> (0,L5_main)
  Object (L1_class_Object): :
  Field Environment with next offset 1:

  vTable Environment with next offset 0:


15:
VERBOSE: Class Environment: 
  LinkedList (L8_class_LinkedList): Object:
  Field Environment with next offset 3:
    LinkedList.first:Node -> 1
    LinkedList.last:Node -> 2
  vTable Environment with next offset 3:
    (addLast, (int)) -> (0,L5_addLast)
    (printBackwards, ()) -> (2,L7_printBackwards)
    (printForwards, ()) -> (1,L6_printForwards)
  Main (L3_class_Main): Object:
  Field Environment with next offset 1:

  vTable Environment with next offset 1:
    (main, (int)) -> (0,L2_main)
  Node (L4_class_Node): Object:
  Field Environment with next offset 4:
    Node.item:int -> 3
    Node.next:Node -> 1
    Node.prev:Node -> 2
  vTable Environment with next offset 0:

  Object (L1_class_Object): :
  Field Environment with next offset 1:

  vTable Environment with next offset 0: