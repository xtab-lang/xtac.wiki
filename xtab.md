# Introduction
**xtab** (pronounced ex-ta-bee) is a minimally-but-statically typed low-level compiled programming language with inspiration from C, C++ and the Python programming languages. `xtac` (pronounced ex-ta-see) is the official compiler of **xtab** whose source file extension is `.xtab`.

**xtab** is a **productivity-oriented** programming language. That is to say, **xtab** is designed to make the eureka-to-implementation process as quick and friction-less as possible. This is achieved through an **almost typeless API**, *relatively* **fast compilation**, **native high-level types** and a **rich standard library**.

**xtab** is also a *somewhat* **statically typed** language. This means that the type of each and every **xtab** expression and statement is known at compile-time, even though, in most instances, the programmer is not required to declare the types. Although `xtac` uses **type deduction** (not *type inference*) to discover types, low-level programming (and productivity) sometimes requires that the developer override some compiler decisions on typing, hence the *somewhat* part.

Generic programming in **xtab** is achieved through a C++-like **template programming paradigm**. `struct`s in **xtab** can be declared as `struct X (T) { ... }` where `T` is a type parameter enabling **parametric polymorphism**.

Functions in **xtab**, for the most part, also use **parametric polymorphism** . Specifically, each function in **xtab** with one or more untyped arguments is more or less a simple C++ template. This means that for each unique type passed to such a function, a new instance of the function is generated although `xtac` aggressively removes as many near-duplicates as it can during compilation. This method of programming makes **xtab** feel like a scripting language. Because of this feature, unrelated `struct`s can be passed to a function and `xtac` will use a **structural typing** to allow or disallow compilation.

**xtab** has **a transparent foreign function interface** (FFI) to enable full x64 application binary interface (ABI) compatibility with libraries compiled from other languages, such as C. This is how **xtab** directly interacts with APIs from Windows, SQLite to ZLib (amongst many others).

Memory management in **xtab** is what we would call *semi-automatic* **manual memory management**. Local variables have a lexical scope lifetime with the possibility of automatic deallocation if explicitly required by the programmer.

## Hello world
To build the canonical "Hello World" application, create the file `/source/main.xtab` and run `xtac.exe` in the parent folder of `/source/`. If the file contains the following:

`
println("Hello World")
`

the console output will be `Hello World`. `xtac` creates the x64 binary `app.exe` in the `/source/.bin/` folder and executes it as a process.
