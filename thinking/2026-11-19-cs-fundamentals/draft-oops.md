---
course_code: "CSF"
course_name: "CS Fundamentals — Placement Kit"
unit: "OOP"
tags: [cs-fundamentals, oop, placements, interview, concept]
last_updated: "2026-11-19"
description: "Multi-language OOP interview kit: four pillars, classic Q&A, and C++/Java/JS/Python differences with code snippets for placements."
confidence: high
---

## For future agent

This is the multi-language OOP interview companion for the placement kit: the four pillars, the classic interview Q&A, and a C++/Java/JavaScript/Python difference table with short code snippets. It deliberately does NOT re-teach Python OOP basics or dunder methods — those live in [[object-oriented-programming/overview]] and its module pages; link there instead of duplicating. Facts are distilled from the five extracted PDFs in `raw-sources/CS-Fundamentals/OOPs/`; anything those PDFs do not cover (vtable internals, ES6 `class`, Python MRO, Java default interface methods) is marked `(TBC)` — verify before treating as fact.

## Positioning

Cross-language companion to [[object-oriented-programming/overview]] (deep Python-first module: pillars, dunder, SOLID, design patterns) — this note adds the *cross-language* angle interviewers test when you list more than one language. Companions: [[dsa-interview-playbook]], [[c-interview-revision-plain-language]], [[python-interview-revision-plain-language]]; catalog at [[01-Areas/Programming/INDEX]].

## The four pillars

Source: `OOPs_OOPs-Interview-Questions.pdf.txt` (Q4), `OOPs_OOPS-Concepts-in-Java.pdf.txt`, `OOPs/README.md`.

### 1. Abstraction — hide the how, show the what

- **Definition**: show only essential data/information to the user, hide implementation details (Q35). Real-world example given: driving a car — you use the pedals, you don't need to know how the engine works.
- **Why it matters**: avoids unnecessary data exposure; solves the problem at *design* level (Java doc: abstraction = design level, encapsulation = implementation level).
- **Achieved by**: abstract class + abstract method (Q35). Java doc adds: interface and abstract class.
- **Snippet (java)**:

```java
public abstract class Employee {
    private int paymentPerHour;
    public Employee(String name, int paymentPerHour) { ... }
    public abstract int calculateSalary();   // subclasses must implement
}
public class Contractor extends Employee {
    @Override public int calculateSalary() { return getPaymentPerHour() * workingHours; }
}
```

### 2. Encapsulation — bundle data + code, lock it behind access modifiers

- **Definition**: wrapping data and the methods operating on it into a single unit (the class); data hidden from outside interface and misuse (Java doc).
- **Why it matters**: it is what makes data hiding possible; access specifiers "play a vital role in achieving one of the major functions of OOP, i.e. encapsulation" (Q13). A Java bean with all-private data members is called a fully encapsulated class.
- **Snippet (java)**:

```java
public class Person {
    private double id;          // not reachable from outside
    private String name;
    public String getName() { return name; }        // controlled access
    public void setName(String name) { this.name = name; }
}
// p1.name = "x";  -> compile-time error
```

### 3. Inheritance — IS-A, reuse without duplication

- **Definition**: a subclass obtains the data members and methods of a superclass, and may add its own (Java doc). Models "x is a y" (Python doc: a triangle is a shape).
- **Why it matters**: code reusability, less code; also the enabler of runtime polymorphism (Q28: "inheritance is required in order to achieve polymorphism" — polymorphism via overriding).
- **Types** (README + Java doc): single, multilevel, hierarchical, hybrid; **multiple only through interfaces in Java**. Java: `extends`. Python: `class Rectangle(Shape):`.
- **Limitations** (Q26): tight coupling (deleting a superclass method forces subclass refactoring); inherited functions slower than normal ones *(claim from source, unbenchmarked)*; needs careful implementation.
- **Snippet (python)**:

```python
class Counter:
    def __init__(self): self.value = 0
    def increment(self): self.value += 1
class CustomCounter(Counter):
    def __init__(self, size):
        Counter.__init__(self)      # call superclass ctor explicitly
        self.stepsize = size
    def increment(self): self.value += self.stepsize   # override
```

### 4. Polymorphism — one interface, many forms

- **Definition**: "one interface and multiple implementations"; performing a single action in different ways (Java doc). Real-world example given: one person is father at home, employee at office, passenger on a bus (Q33).
- **Two kinds** (README, Java doc):
  - **Compile-time (static binding)** — method overloading; the compiler resolves which method via number/types of parameters.
  - **Run-time (dynamic binding)** — method overriding; the JVM resolves via the actual object referred to.
- **Mechanism** (Java doc): *upcasting* — `A a = new B();` — a superclass reference holds a subclass object; the overridden method is chosen at run time. Runtime polymorphism **does not apply to data members** (field access is not overridden): `Bike obj = new Honda(); obj.speedlimit` prints the `Bike` value 90, not 150.
- **Snippet (cpp)**:

```cpp
class Shape { public: void draw() { cout << "drawing..."; } };
class Circle : public Shape { public: void draw() { cout << "circle"; } };
Shape* s = new Circle();
s->draw();   // "circle"  -- resolution happens at run time (see vtable (TBC))
```

## Classic interview Q&A

### Overloading vs overriding

| | Overloading | Overriding |
|---|---|---|
| Same name | yes | yes |
| Signature | **different** (param count/types) | **same** in child and parent |
| When resolved | compile time | run time |
| Also called | compile-time polymorphism / static binding | runtime polymorphism / dynamic binding |
| Purpose | readability; pick a variant by arguments | let subclass change behavior |

Overriding requires the same number and same types of parameters (Q31). Java example from source: `Dog dog = new Hound(); dog.bark();` invokes `Hound.bark()` ("bowl"), not `Dog.bark()` ("woof"). Constructors can be overloaded (change argument count/type) but **cannot be overridden** (Q15/Q16). Java `main()` can be overloaded as long as signatures differ.

```java
class Adder {
    static int add(int a, int b) { return a + b; }        // compile-time pick
    static int add(int a, int b, int c) { return a + b + c; }
}
```

### Compile-time vs run-time polymorphism — one-line answers

- *Compile-time*: "when the type of the object is determined by the compiler, it is known as static binding" (Java doc). Implemented by overloading.
- *Run-time*: "when the type of the object is determined at run-time, it is known as dynamic binding" (Java doc). Implemented by overriding, via a superclass reference (upcasting).
- C++ operator overloading is compile-time too: at a call, C++ picks exact match → promotion → conversion (deck). Operators that **cannot** be overloaded in C++ (Q29): `::`, `?:`, `.`, `.*`, `sizeof` (deck concurs: `::`, `.`, `sizeof`, `?:`).

### Abstract class vs interface

- **Abstract class** (Q19): declared `abstract`; cannot be instantiated, must be inherited; can hold both abstract and non-abstract methods; gives multiple derived classes a shared base definition. (Source also asserts "must have at least one abstract method" and "is always public" — treat as *stated*, language-dependent *(TBC)*.)
- **Interface**: Java achieves multiple and hybrid inheritance **only through interfaces**, because two superclass methods with the same name would be ambiguous in a child — Java rejects the two-class case at compile time rather than at run time (Java doc, `class C extends A,B`). Interface example from source:

```java
interface Payment { public void pay(); }
class CashPayment implements Payment { public void pay() { ... } }
Payment p = new CashPayment();   // upcast, run-time dispatch
```

- **Java 8+ default methods on interfaces**: NOT covered by these sources — `(TBC)`.
- **When to use which**: README lists it as a topic but gives no answer — `(TBC)`; the sourced rule of thumb is "abstraction via abstract class or interface, choose by whether you need shared state/implementation" *(inference, not in sources — mark before quoting)*.

### IS-A vs HAS-A (inheritance vs composition)

- **IS-A** = inheritance: one object in memory (the derived object) inheriting superclass structure/behavior (Q24).
- **HAS-A** = composition: a class holds references to objects of other classes in its instance variables — "a car has an engine" (Q22). Benefits stated: reuse existing code, design clean APIs, swap the internal implementation without touching external clients.
- In composition the parent holds references to all composed objects; in inheritance only the derived object exists (Q24).
- Python source models it as `class Department: def __init__(self): self.students = []` — department HAS-A student; `Rectangle(Shape)` is the IS-A side.

### Constructor / destructor rules and order

**Constructor rules** (Q15): no return type; same name as the class; cannot be `static`, `abstract`, `final`, or overridden. Constructor vs method (Q16): ctor invoked implicitly on object creation, not inherited, compiler supplies a default one in Java; methods are explicitly called, inherited, must have a return type.

**Constructor chaining** (Q25): a sequence of invoking constructors while initializing one object — one overloaded constructor calling another. In C++ this is *constructor delegation*, available since C++11.

**When C++ constructors run** (deck): declaring a variable of the class; creating a temporary; passing an object by value; a function returning the object; initializing a member of another object. A subclass constructor explicitly calls the superclass constructor (`super(name, paymentPerHour)` in Java, `Shape.__init__(self)` in Python) — base part is built first *(ordering claim = sourced for construction)*.

**Destructors (C++ only)** (deck): named `~X()`, no arguments, no return type, never called explicitly — invoked at end of scope, on `delete`, on temporaries, and on members of a destroyed object. `delete p` runs the destructor first, then recycles storage; `delete[] p` runs it on every array element. A destructor is required for composite objects holding dynamic data; trivial for value-only classes like `Point`.

**Destructor order (derived → base)**: not stated in these sources — `(TBC)`.

**Java**: no destructors; garbage collection instead (see GC below). Static initializer block runs **before** `main()` — JVM looks for the static block first (Q40).

### Virtual functions / vtable

- Sourced: `virtual` = "indicates that a method may be overridden by an inheritor"; `override` = overrides the virtual base method; `new` = **hides** the original (possibly non-virtual) method — the original is still reachable by upcasting to the base, "useful in some scenarios, but dangerous" (Q30).
- Sourced behaviorally: run-time dispatch through a superclass reference (Java `Shape s = new Circle(); s.draw();`).
- **vtable / vptr mechanism, pure-virtual functions, RTTI**: NOT in these sources — `(TBC)`. C++ deck covers classes, ctors, pointers, operators, memory — not virtual dispatch internals.

### Access specifiers

- Reserved keywords setting accessibility of classes/methods/members; also called access modifiers: `public`, `private`, `protected` (Q13). Java additionally has **default** (package-private).
- C++: class members are **private by default**, struct members **public by default**; struct does not support inheritance (Q12 — source's claim; note C++ structs can inherit in modern C++, source is simplified *(TBC)*).
- C++ `friend`: a function or another class declared `friend` inside class `C` gets access to `C`'s private members (deck):

```cpp
class Point {
    friend double distance(Point, Point);   // free function sees x, y
    friend class Triangle;                  // whole class granted access
};
```

### Static vs instance

- **Java variable kinds** (Q37): *instance* = object-level, created with `new`; *static* = class-level, stored in static memory, accessed `ClassName.variable`; *local* = method-level, stack-allocated, must be initialized before use, no access modifier; *reference* variable points to an object.
- Static block runs before `main` (Q40).
- **C++** (deck): static data live in the static segment, allocated once — a function-local `static int j` persists across calls: `count()` thrice prints `first 1 second 2 third 3`. Scope kinds: local, global, file (`static`), class. Extents: automatic (stack), dynamic (heap, `new`/`delete`), static.
- **Python** (doc): a class attribute (`company = "ucd"`) sits at the top of the class and is shared; an instance attribute (`self.age`) is set in `__init__` and belongs to that instance only.

### Shallow vs deep copy

- C++ (deck): with no user-defined copy constructor the compiler does a **shallow (memberwise) copy** — only top-level members. If the object owns dynamic members, a **deep copy** is required: define a copy constructor *and* an assignment operator.
- Copying happens at assignment (assignment operator) and at initialization / pass-by-value / return (copy constructor `C(const C&)`).
- Copy ctor vs `=` (Q23): copy ctor creates a *new* object with its own memory; assignment writes into an *already existing* object. No copy ctor → compiler supplies one; no `operator=` overload → bitwise copy.
- Rule-of-three sketch from source (IntVector): copy ctor delegates to a `copy()` helper that `new[]`s the array and copies element by element.

```cpp
IntVector::IntVector(const IntVector& someVector) { copy(someVector); }
void IntVector::copy(const IntVector& v) {
    low = v.low; high = v.high;
    value = new int[high - low + 1];
    for (int i = 0; i <= high - low; i++) value[i] = v.value[i];
}
```

### Garbage collection

- Sourced (deck): "In C and C++, garbage collecting is done by the programmer, whereas in Java and Scheme, the system performs the garbage collection."
- C++ failure modes named in source: **memory leak** (dynamic object with no pointer to it, or never-deleted unneeded object), **dangling pointer** (pointer to freed storage — effect indeterminate), **fragmentation** (first fit / best fit / worst fit allocation strategies).
- `delete` on NULL does nothing; deleting non-`new` memory is an error; after `delete`, set the pointer to NULL (deck advice).
- Java error vs exception (Q18): recoverable via try-catch; exceptions checked/unchecked, errors always unchecked and runtime-only (`StackOverflowError`, `OutOfMemoryError`).

### Rapid-fire extras

- **Pure OOP language** (Q9): everything is an object, no primitive types; requires encapsulation, inheritance, polymorphism, abstraction, all predefined and user-defined types as objects, all operations only through exposed methods. **Java is not pure** because its predefined primitive types are not objects.
- **Class vs object** (Q11): class = logical blueprint, no memory at runtime; object = real-world instance, occupies memory. A class can exist without objects; objects cannot exist without a class.
- **Coupling / cohesion** (Q28, Q32): loose coupling = objects independent and not modifying each other's state → flexible, reusable; tight coupling = changes ripple. Cohesion = how well a module's elements belong together; high cohesion ↔ loose coupling.
- **Composition vs inheritance as design choice**: reuse by extension vs reuse by holding references (Q24) — see IS-A/HAS-A above.

## Per-language difference table

| | **C++** | **Java** | **JavaScript** | **Python** |
|---|---|---|---|---|
| Class syntax | `class X { ... };` split into `X.h` (declaration) + `X.cpp` (definitions) | `class` + `extends`; single inheritance only | Source book (2014, ES5) has **no classes**: constructor functions + prototypes; ES6 `class` sugar is `(TBC)` — not in these sources | `class X:` with indent block; `self` explicit as first param of every method |
| Multiple inheritance | Supported per Q28's list of inheritance types; **virtual base / diamond handling not covered — `(TBC)`** | NOT with classes; only via interfaces; ambiguity rejected at compile time | N/A (single prototype chain, `Object.create`) | Not covered — `(TBC)` |
| Inheritance mechanism | Derived class from base; friends grant access | `extends` / `implements` | **Prototype chain**: instance → constructor's `.prototype` → its prototype → … → `Object.prototype`; `Object.create(proto, descriptors)` sets `[[Prototype]]` explicitly; `new` assigns the constructor's `.prototype` to the new object's `[[Prototype]]` | Subclass takes precedence over superclass functions; superclass ctor called explicitly (`Shape.__init__(self)`) |
| Method overloading | Full function + operator overloading (exact match → promotion → conversion) | Same-name/different-signature methods, incl. constructors and `main` | **No signatures ⇒ no overloading**; two same-name declarations → last one wins; mimic with `arguments.length` / `typeof` / `instanceof` | Not covered — `(TBC)` |
| Privacy / encapsulation | `private`/`protected`/`public`, class default private; `friend` escape hatch | Access modifiers incl. default (package-private); private fields + getters/setters | "All object properties are public"; convention `this._name`; real privacy via **module pattern** (IIFE returning an object, closure vars = private, methods = *privileged*) | Not covered — `(TBC)` (see dunder module) |
| `this` / self | Implicit object argument of member functions; `const` member fn won't modify it | `this` in instance methods | `this` = calling object, set **at call time**; global scope `this` = global object; change it with `call(thisVal, ...args)`, `apply(thisVal, array)`, `bind(thisVal)` (returns new fn, ES5) | `self` passed explicitly by Python on method call |
| Memory / GC | Programmer-managed: `new`/`delete`, `delete[]`, stack vs heap vs static segments; leaks & dangling pointers are your problem | JVM/system garbage collection; static block runs before `main` | Garbage collected *(not in sources — `(TBC)`)* | Not covered — `(TBC)` |
| Copy semantics | Shallow copy by default; deep copy needs copy ctor + `operator=` | References: assignment copies the reference, not the object *(TBC — not explicitly in sources)* | Objects are reference values; dereferencing discussed in Ch.1 | Not covered — `(TBC)` |
| Notable extras | Operator overloading except `:: . sizeof ?:`; type-conversion via `Y(X)` ctor; dangling pointers, fragmentation | Not a pure OOP language (primitives aren't objects); error vs exception split | Weakly typed: forget a method, add it later; **do not modify `Object.prototype`** (enumerable additions leak into every `for-in`) | Composition: `Department` holds `students`; polymorphism = different classes exposing the same functions treated identically (source never says "duck typing" — term `(TBC)`; **MRO not covered — `(TBC)`**) |

## Code snippet bank (one per language, quick drill)

```cpp
// C++: encapsulation + ctor + dtor + new/delete
class Point {
public:
    Point(); Point(double x1, double y1);       // overloads
    double getX() const;                        // const: won't modify *this
    friend double distance(Point, Point);
private:
    double x, y;
};
Point* r = new Point(3,4);   // heap, address returned
delete r;                    // runs ~Point() first, then frees storage
```

```java
// Java: run-time polymorphism via upcasting
class Shape { void draw() { System.out.println("drawing..."); } }
class Circle extends Shape { void draw() { System.out.println("drawing circle..."); } }
class Test {
    public static void main(String[] a) {
        Shape s = new Circle();   // upcasting
        s.draw();                 // "drawing circle..." -- dynamic binding
    }
}
```

```javascript
// JS: constructor + this set at call time + prototype sharing
function Person(name) {
    this.name = name;
    this.sayName = function() { console.log(this.name); };
}
var p1 = new Person("Nicholas");
console.log(p1 instanceof Person);   // true
// privacy via module pattern (closure = private data)
var person = (function() {
    var age = 25;                                   // private
    return {
        name: "Nicholas",
        getAge: function() { return age; },          // privileged
        growOlder: function() { age++; }
    };
}());
```

```python
# Python: class, __init__, self, class vs instance attribute
class Person:
    company = "ucd"                    # class attribute, shared
    def __init__(self, s):
        self.name = s                  # instance attribute, per object
    def hello(self):
        print("Hello", self.name)
t = Person("John")
t.hello()                              # self bound automatically: "Hello John"
```

## Source coverage

Raw files (staging = extracted PDF text) in `C:\Users\Asus\AppData\Local\Temp\opencode\csfund\`, originals under `raw-sources/CS-Fundamentals/OOPs/`:

- `OOPs_OOPs-Interview-Questions.pdf.txt` — primary Q&A (Q1–Q40): pillars, class/object, access specifiers, constructor rules, overloading vs overriding, composition, coupling/cohesion, copy ctor vs `=`, variables, pure-OOP. **Some tables in it are image-only and did not extract** (OOP vs structural, class vs object, inheritance vs polymorphism, abstraction levels diagrams) — partial text recovered from surrounding paragraphs; unrecovered cells marked where used.
- `OOPs_OOPS-Concepts-in-Java.pdf.txt` — Java: abstraction/encapsulation/inheritance/polymorphism with full code, inheritance types, why no multiple inheritance, static binding vs dynamic binding, upcasting, data-member non-polymorphism, error vs exception.
- `OOPs_OOP-in-CPP.pdf.txt` — C++ deck: classes/headers, constructors, pointers & references, `new`/`delete`, destructors, copy ctor vs assignment, shallow vs deep copy, friends, function/operator overloading, type conversion, scopes/extents, memory segments, leaks/dangling pointers/fragmentation, manual vs system GC.
- `OOPs_Python-OOP.pdf.txt` — Python: class/attribute/object, `self`, `__init__`, class vs instance attributes, inheritance & explicit superclass ctor call, overriding, composition, polymorphism via same-function objects. Slide diagrams are image-only; all claims come from the extracted text.
- `OOPs_Principles-of-OOP-JavaScript.pdf.txt` — Zakas, *The Principles of Object-Oriented JavaScript* (2014, ES5). Skimmed: TOC, Introduction, "The this Object", call/apply/bind, Overloading section, Constructors & Prototypes, Prototype Chaining, Constructor Stealing, Private and Privileged Members. **Book predates ES6** ⇒ `class` sugar, `let`/`const`, arrow-function `this` are outside these sources — `(TBC)`.
- `raw-sources/CS-Fundamentals/OOPs/README.md` — 4-pillar summary, topic checklist (SOLID, patterns, diamond problem listed but unanswered → `(TBC)` here).

Not extractable / (TBC) markers used: vtable internals; C++ virtual base & destructor order; Java default interface methods; when-to-use abstract-class-vs-interface; JS `class` sugar & GC; Python MRO, dunder catalogue, duck-typing terminology; C++ struct-inherits claim; Java reference-assignment copy semantics.
