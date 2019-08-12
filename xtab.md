# Introduction
**xtab** (pronounced ex-ta-bee) is a minimally-but-statically typed low-level compiled programming language with inspiration from C, C++ and the Python programming languages. `xtac` is the official compiler of **xtab** whose source file extension is `.xtab`.

**xtab** is a **productivity-oriented** programming language. That is to say, **xtab**, like Python, is designed to make the eureka-to-implementation process as quick and friction-less as possible. This is achieved through an **almost typeless API**, **fast compilation**, **native high-level types** and a **rich standard library**.

**xtab** is also a *somewhat* **statically typed** language, like C and C++ (and unlike Python which is dynamically typed). This means that the type of each and every **xtab** expression and statement is known at compile-time, even though, in most instances, the programmer is not required to declare the types. Although `xtac` uses **type deduction** to discover types in all instances, low-level programming (and productivity) sometimes requires that the developer override compiler decisions on typing, hence the *somewhat* part. To enable this, `xtac` allows explicit conversions between unrelated types (when appropriate), like in C and C++.

**xtab** is **not strictly object-oriented**. The one and only structure in **xtab** is the `struct`, like in C. In fact, `xtac` lays out `struct` fields exactly as a modern C/C++ compiler would do it. But unlike C, a `struct` can contain both fields and member functions (among other statements). This is used as a form of encapsulation or namespacing. In addition, functions can also be declared outside of `struct`s and even within a `struct`, it is possible to easily decouple member functions from their containing `struct`s. Although **xtab does not have a unified type system**, inheritance is possible. A `struct` can inherit fields and functions from another `struct` declared as `abstract struct { ... }` thus allowing **static polymorphic programming** or **structural sub-typing**.

Generic programming in **xtab** is achieved through a C++-like **template programming paradigm**. `struct`s in **xtab** can be declared as `struct X (T) { ... }` where `T` is 

On the other hand, functions in **xtab**, for the most part, use **parametric polymorphism**. Each function in **xtab** with one or more untyped arguments is more or less a C++ template. This means that for each unique type passed to such a function, a new instance of the function is generated although `xtac` aggressively removes as many near-duplicates as it can during compilation. This method of programming makes **xtab** feel like a scripting language and thus accelerates production. Because of this feature, unrelated `struct`s can be passed to a function and `xtac` will use a **structure-based type system** to allow or disallow compilation.

**xtab** has **a transparent foreign function interface** (FFI) to enable full x64 application binary interface (ABI) compatibility with libraries compiled from other languages, such as C. This is how **xtab** interacts with APIs from Windows, SQLite to ZLib (amongst many others).

Memory management in **xtab** is what we would call *semi-automatic* **manual memory management**. First, borrowing from the C++ resource acquisition is-initialization (RAII) approach, `struct`s can have a lexical scope lifetime.

## Hello world
To build the canonical "Hello World" application, create the file `/source/main.xtab` and run `xtac.exe` in the parent folder of `/source/`. If the file contains the following:

`
println("Hello World")
`

the console output will be `Hello World`. `xtac` creates the x64 binary `app.exe` in the `/source/.bin/` folder and executes it as a process.
