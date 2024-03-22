**Lessons:**
* _23-02-2024_ - [Lesson 01 - Introduction and Modern VMs, e.g. JVM, Node](#lesson-01)
* _26-02-2024_ - [Lesson 02 - Types of Programming Languages. JVM Metadata, Classpath and Java Type System introduction](#lesson-02)
* _01-03-2024_ - [Lesson 03 - JVM programs distribution and running](#lesson-03)
* _04-03-2024_ - [Lesson 04 - Members and static vs instance (non-static)](#lesson-04)
* _08-03-2024_ - [Lesson 05 - Lesson 05 - Types compatibility](#lesson-05)

## <a name="lesson-01">Lesson 01 - Introduction and Modern VMs, e.g. JVM, Node</a>

_23-02-2024 (G0.08)_

* Bibliography and Lecturing methodology: github and slack.
* Tools: `javac`, `javap`, `kotlinc`, JDK 17 and `gradle`.
* Program outline in 3 parts:
  1. Java Type System and Reflection;
  2. Metaprogramming and Performance;
  3. Lazy processing.
* Project in 3 parts according to program outline.
* _Managed Runtime_ or _Execution Environment_ or informally _virtual machine_ (VM) or _runtime_.
* _Execution Environment_ includes:
  * Compiler,
  * Programming languages,
  * Standard libraries,
  * Dependency manager (e.g. gradle, maven)
  * Central Repository (e.g. Maven Central Repository, Nuget, NPM, etc)
* Examples of languages targeting JVM: Java, kotlin, Scala, Clojure.
* Examples of languages targeting Node: JavaScript, TypeScript, Kotlin.
* JVM runs `.class` files with **bytecode**
* JVM translates **bytecode** to machine code (e.g. IA-32, AMD64, etc depending of the CPU)
* In Javascript ecosystem modules are deployed in source code i.e. Javascript.
* Distinguish between Programming Language `<versus>` VM

## <a name="lesson-02">Lesson 02 - Types of Programming Languages. JVM Metadata, Classpath and Java Type System introduction</a>

_26-02-2024 (G0.08)_

### Programming Languages

* Compiled vs non compiles programming languages
  * Compilation -> Transalation in compile time. 
    * Translation occurs only once
  * Interpretation -> Translation/Interpretation at runtime
    * Translation occurs each time the program runs
* The need for Virtual Machines
  * Reduce the number of needed compilers 
  * Code portability

***

### Java Virtual Machine

* One file `.class` for each _class_ definition
* **Metadata**:
  * _data that provides information about other data_
  * In a `.class` the metadata provides a **description** and **structure** of a **Type**.
* Using javap -c -p AppKt.class to inspect **metadata** and **bytecode** definition of class `AppKt`
* CLASSPATH
  * e.g. `-cp . - local folder`
  * e.g. `-cp '.:~/JetBrains/IntelliJIdea2022.2/plugins/Kotlin/lib/*'`
  * (for windows use ; rather than :)
***


## <a name="lesson-03">Lesson 03 - JVM programs distribution and running</a>

_01-03-2024 (G0.08)_

* The **fully qualified name** of a class includes its _package name_.
* In the JVM the types are always used with its full qualified name. 
* Distributing Java Programs
  * Jar file creation
  * Executable jar file creation including the main class fully qualified name in `META-INF\MANIFEST.MF`

## <a name="lesson-04">Lesson 04 - Members and static vs instance (non-static)</a>

_04-03-2024 (G0.08)_

* _Type System_ - Set of **rules** and principles that specify how types are **defined** and **behave**.
* Two kinds of types: **Primitive** and **Reference** types.
* Classes have **Members**
* **Members** may be: _Fields_ or _Methods_.
* There are **NO properties** in Java Type System.
* Using `javap -p StudentPerson.class` to inspect **metadata**
* The **fully qualified name** of a class includes its _package name_.
* **Constructor** is a method with the name `<init>` returning void.


* Member access syntax: `Receiver.Member`.
* The **Receiver** is the target of the member access and it is a **Type** (for static members) or an **Object** (for non-static/instance members).
* JOL - _Java Object Layout_:
  * `java -jar jol-cli.jar internals -cp ./build/classes pt.isel.SavingsAccount`
  * (linux replace `;` by `:` on `-cp` (_classpath_))
* **Object header** = **mark word** (used for hash, locks, GC, etc) + **class word** (class-specific metadata).
* Fields alignment, reorder and padding gap.
* **Immutable** values:
  * **constant** value calculated at **compile time**, e.g. Kotlin `const`
  * **immutable**,  yet dynamically initializable

## <a name="lesson-05">Lesson 05 - Types compatibility</a>

_08-03-2024 (G0.08)_

* Class inheritance and interface implementation
* Polymorphism / dynamic method dispatch
* At runtime there are always to types to consider in a variable
  * The variable type - Can be any, including non-concrete types (e.g abstract classes and interfaces)
  * The underlying object type: must be of a compatible type
* A type D is compatible with type B if:
  * D and B are the same type
  * D is a derived type from B
  * B is an interface and D is a type that extends or implements B


## <a name="aula-06">Lesson 06 - Boxing and Unboxing</a>

_11-03-2024 (G0.08)_

* Static initializer: initializes static fields.
* Boxing and Unboxing.
* 
* Interfaces represent abstract types that cannot be instantiated too.
* Abstract classes cannot be directly instantiated.
* 
* Nested classes.
* Inner classes: non-static in Java or inner in Kotlin.
* Override
* Names collision and Member access ambiguity
* Methods call resolution
* Anonymous classes.


### Nested, Inner, Abstract classes, Virtual Methods
* **Nested** classes.
* **Inner** classes: non-static in Java or `inner` in Kotlin.
* **Abstract** classes cannot be directly instantiated.
* **Interfaces** represent **abstract** types that cannot be instantiated too.
* **Override**
* Names **collision** and Member access ambiguity
* Methods call **resolution**: Fields, Methods, and Virtual Methods.

### Anonymous Types

* **Anonymous Classes** in Java
* **Object Expressions** in Kotlin
* Resulting types from compilation:
  * Java: **always** includes a field `this$0` to the outer class (i.e. inner)
  * Kotlin: **only** includes a field `this$0` if it uses the outer class scope.
