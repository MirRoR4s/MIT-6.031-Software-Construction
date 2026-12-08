# [Reading 6: 规格说明](https://web.mit.edu/6.031/www/sp21/classes/06-specifications/)

**Software in 6.031**（6.031 中的软件）

| Safe from bugs                                   | Easy to understand                                           | Ready for change                                  |
| :----------------------------------------------- | :----------------------------------------------------------- | :------------------------------------------------ |
| Correct today and correct in the unknown future. | Communicating clearly with future programmers, including future you. | Designed to accommodate change without rewriting. |

| 远离 bug | 易于理解 | 易于变更 |
| :--- | :--- | :--- |
| 今天正确，在未知的将来也正确。 | 与未来的程序员（包括未来的你）清晰地沟通。 | 设计上能适应变更，无需重写。 |

**Objectives**（目标）

- Understand preconditions and postconditions in method specifications, and be able to write correct specifications

  了解方法规格说明中的前置条件和后置条件，并能够编写正确的规格说明

  ---

- Be able to write tests against a specification

  能够根据规格说明编写测试

  ---

- Know the difference between checked and unchecked exceptions in Java

  了解 Java 中已检查异常和未检查异常的区别

  ---

- Understand how to use exceptions for special results

  了解如何将异常用于特殊结果

  ---

## Introduction 引言

Specifications are the **linchpin** of teamwork. It’s impossible to delegate responsibility for implementing a method without a specification. The specification acts as a contract: the implementer is responsible for meeting the contract, and a client that uses the method can rely on the contract. In fact, we’ll see that like real legal contracts, specifications place demands on both parties: when the specification has a precondition, the client has responsibilities too.

规格说明是团队合作的纽带。在没有规格说明的情况下，不可能委派实现一个方法的责任。规格说明的作用类似于“合同”：实现者负责履行合同，使用方法的客户可以依赖该合同。实际上，我们会看到，就像真正的法律合同一样，规格说明对双方都提出了约束：当规格说明具有前置条件时，客户也有责任。

---

In this reading we’ll look at the role played by specifications of methods. We’ll discuss what preconditions and postconditions are, and what they mean for the implementer and the client of a method. We’ll also talk about how to use exceptions, an important language feature found in Java, Python, and many other modern languages, which allows us to make a method’s interface safer from bugs and easier to understand.

在本文中，我们将了解方法规格说明所扮演的角色。我们将讨论方法的前置条件和后置条件是什么，以及它们对方法的实现者和调用者的含义。我们还将讨论如何使用异常，这是 Java、Python 等许多现代编程语言的一项重要的语言特性，它使方法的接口更加不易出错并更易于理解。

---

Before we dive into the structure and meaning of specifications…

在深入探讨规格说明的结构和含义之前……

---

## Java needed for this reading（本篇阅读所需的 Java 知识）

请在 Java 教程（Java Tutorials）中阅读以下页面：

- [What is an Exception?](https://docs.oracle.com/javase/tutorial/essential/exceptions/definition.html)
- [The Catch or Specify Requirement](https://docs.oracle.com/javase/tutorial/essential/exceptions/catchOrDeclare.html)
- [The `try` block](https://docs.oracle.com/javase/tutorial/essential/exceptions/try.html)
- [The `catch` block](https://docs.oracle.com/javase/tutorial/essential/exceptions/catch.html)
- [Specifying the Exceptions Thrown by a Method](https://docs.oracle.com/javase/tutorial/essential/exceptions/declaring.html)
- [How to Throw Exceptions](https://docs.oracle.com/javase/tutorial/essential/exceptions/throwing.html)
- [Unchecked Exceptions – the Controversy](https://docs.oracle.com/javase/tutorial/essential/exceptions/runtime.html)
- [Advantages of Exceptions](https://docs.oracle.com/javase/tutorial/essential/exceptions/advantages.html)

---

## Behavioral equivalence 行为等价

Suppose you are working on a program containing this method, which finds the index of an integer in an array:

假设你正在开发一个程序，其中包含这样一个方法，用于查找整数在数组中的索引： 

---

```java
static int find(int[] arr, int val) {
    for (int i = 0; i < arr.length; i++) {
        if (arr[i] == val) return i;
    }
    return -1;
}
```

This `find` method has many *clients* in the program (places where the method is called). Now you’ve realized that frequently in this program, when `find` is called with a large array, the value it finds is likely to be either close to the start of the array (which is very fast to find), or close to the end (which is very slow, because it requires checking almost the entire array). So you have the clever idea to speed things up by searching from both ends of the array at the same time:

这个 `find` 方法在程序中有许多*客户端*（即调用该方法的地方）。现在你发现，在这个程序中，当 `find` 以很大的数组调用时，找到的值往往要么靠近数组开头（查找起来非常快），要么靠近数组末尾（查找起来非常慢，因为几乎要检查整个数组）。于是你想到一个聪明的加速办法：同时从数组的两端开始查找：

---

```java
static int find(int[] arr, int val) {
    for (int i = 0, j = arr.length-1; i <= j; i++, j--) {
        if (arr[i] == val) return i;
        if (arr[j] == val) return j;
    }
    return -1;
}
```

Is it safe to replace `find` with this new implementation? Can we make this change without introducing bugs? To determine *behavioral equivalence*, our question is whether we could substitute one implementation for the other.

用新的实现替换 `find` 是否安全？能否在不引入 bug 的前提下完成这次替换？要判定*行为等价*（behavioral equivalence），问题就在于：能否用一个实现替换另一个实现？

---

Not only do these implementations have different performance characteristics, they actually have different behavior. If `val` happens to appear *more than once* in the array, the original `find` always returns the lowest index at which it occurs. But the new `find` might return the lowest index or the highest index, whichever it finds first.

这两个实现不仅性能特点不同，行为实际上也不同。如果 `val` 在数组中出现*不止一次*，原来的 `find` 总是返回最小的索引；而新的 `find` 既可能返回最小的索引，也可能返回最大的索引，取决于哪一边先找到。

---

But when `val` occurs at exactly one index of the array, the two implementations behave the same: they both return that index. It may be that the clients never rely on the behavior outside of that case. Whenever they call the method, they will be passing in an array with exactly one element matching `val`. For such clients, these two versions of `find` are the same, and we could switch from one implementation to the other without issue.

但如果 `val` 恰好只在数组的一个索引处出现，两个实现的行为就一致：都返回那个索引。客户端可能永远不依赖该情况之外的行为：每当调用这个方法时，他们传入的数组里都恰好只有一个元素与 `val` 匹配。对这样的客户端来说，两个版本的 `find` 没有区别，从一种实现切换到另一种实现不会有任何问题。

---

The notion of behavioral equivalence is in the eye of the beholder — that is, the client. In order to make it possible to substitute one implementation for another, and to know when this is acceptable, we need a specification that states exactly what the client depends on.

行为等价取决于观察者的视角，这里的观察者就是客户端。要想让一种实现能够替换另一种实现，并且知道什么时候可以这样替换，我们就需要一份规格说明，确切地写明客户端所依赖的内容。

---

In this case, a specification that would allow these two implementations to be behaviorally equivalent might be:

在这种情况下，能让两个 `find` 实现行为等价的规格说明可能是这样的：

```java
static int find(int[] arr, int val)
```

- requires: `val` occurs exactly once in `arr`

  要求：`val` 在 `arr` 中恰好出现一次

- effects: returns index `i` such that `arr[i]` = `val`

  作用：返回使得 `arr[i] = val` 的索引 `i`

---

## Why specifications? 为什么需要规格说明？

Our `find` example showed how a specification can help make a program both ready for change and safe from bugs. Many of the nastiest bugs in programs arise because of misunderstandings about behavior at the interface between two pieces of code. Although every programmer has specifications in mind, not all programmers write them down. As a result, different programmers on a team have *different* specifications in mind. When the program fails, it’s hard to determine where the error is. Precise specifications in the code let you apportion blame (to code fragments, not people!), and can spare you the agony of puzzling over where a bug fix should go.

上面 `find` 的例子展示了规格说明如何帮助程序做到既易于变更又远离 bug。程序中许多最烦人的 bug，都源于对两段代码之间接口行为的误解。虽然每个程序员心中都有规格说明，但并非人人都会把它写下来。于是，同一个团队里不同程序员心中的规格说明是*不同的*。程序出错时，就很难确定错在哪里。代码中精确的规格说明能帮你分清责任（归咎于代码片段，而不是人！），也能让你不必为「bug 修复该放在哪里」而苦恼。

---

Specifications are good for the client of a module because they help make the module easier to understand. Having a specification lets you understand what the module does without having to read the module’s code. If you’re not convinced that reading a spec is easier than reading code, compare our spec for `find` on the left, with its tricky implementation on the right:

规格说明对模块的客户端也有好处，因为它让模块更易于理解。有了规格说明，不用阅读模块的代码，就能了解模块做什么。如果你怀疑读规格说明比读代码更省力，就把左边 `find` 的规格说明，和右边那个有些难缠的实现对比一下：

![Alt text](images/image.png)                                                      |

---

Specifications are good for the implementer of a method because they give the implementer freedom to change the implementation without telling clients. Specifications can make code faster, too. We’ll see that a specification can rule out certain states in which a method might be called. This restriction on the inputs might allow the implementer to skip an expensive check that is no longer necessary and use a more efficient implementation.

规格说明对方法的实现者也有好处：实现者可以在不告知客户端的情况下自由更换实现。规格说明还能让代码更快。我们会看到，规格说明可以排除方法被调用时可能处于的某些状态。对输入的这种限制，也许能让实现者省去一项原本必要、代价高昂的检查，改用更高效的实现。



---

![Alt text](images/image-1.png)

The contract acts as a *firewall* between client and implementer. It shields the client from the details of the *workings* of the module: as a client, you don’t need to read the source code of the module if you have its specification. And it shields the implementer from the details of the *usage* of the module: as an implementer, you don’t have to ask every client how they plan to use the module. This firewall results in *decoupling*, allowing the code of the module and the code of a client to be changed independently, so long as the changes respect the specification — each obeying its obligation.

这份合同在客户端与实现者之间起到*防火墙*的作用。它让客户端看不到模块*内部工作*的细节：只要有规格说明，客户端就无需阅读模块的源代码。它也让实现者看不到模块*使用方式*的细节：实现者不必逐一询问每个客户端打算如何使用模块。这道防火墙带来了*解耦*：只要改动遵守规格说明、各自履行自己的义务，模块代码和客户端代码就可以独立变更。

## Specification structure 规格说明的结构

Abstractly speaking, a *specification* of a method has several parts:

抽象地说，方法的规格说明由以下几个部分组成：

---

- a method signature, giving the name, parameter types, return type, and exceptions thrown

  方法签名：给出方法名、参数类型、返回类型以及会抛出的异常

  ---

- a *requires* clause, describing additional restrictions on the parameters

  requires 子句：描述对参数的额外约束

  ---

- an *effects* clause, describing the return value, exceptions, and other effects of the method

  effects 子句：描述返回值、异常以及方法的其它作用效果

  ---

Taken together, these parts form the *precondition* and the *postcondition* of the method.

以上部分结合起来就构成了方法的前置条件和后置条件。

---

The precondition is an obligation on the client (the caller of the method). It is a condition over the state in which the method is invoked. **One aspect of the precondition is the number and types of the parameters in the method signature. Additional conditions are written down in the *requires* clause, for example:**

前置条件是对客户端（方法的调用者）的约束。它约束的是方法被调用时所处的状态。**前置条件的一个方面是方法签名中参数的个数和类型。其余条件则写在 *requires* 子句中，例如：**

---

- narrowing a parameter type (e.g. `x >= 0` to say that an `int` parameter x must actually be a nonnegative `int`)

  收窄参数类型（例如 `x >= 0`，表示 `int` 参数 x 实际必须是非负的 `int`）

- interactions between parameters (e.g., `val` occurs exactly once in `arr`)

  参数间的交互，比如 `val` 仅在 `arr` 中出现一次

  ---

![Alt text](images/image-2.png)

The postcondition is an obligation on the implementer of the method. It includes the parts that Java can statically check: the return type and declared checked exceptions. Additional conditions are written down in the *effects* clause, including:

后置条件是对方法实现者的约束。它包含 Java 能静态检查的部分：返回类型和已声明的已检查异常。其余条件则写在 *effects* 子句中，包括：

---

- how the return value relates to the inputs

  返回值和输入的关联

- which exceptions are thrown, and when

  会抛出哪些异常，何时抛出

- whether and how objects are mutated

  是否修改对象，以及如何修改

In general, the postcondition is a condition on the state of the program *after* the method is invoked, assuming the precondition was true *before*.

一般来说，后置条件是对方法调用*之后*程序状态的约束，前提是调用*之前*前置条件成立。

---

The overall structure is a logical implication: *if* the precondition holds when the method is called, *then* the postcondition must hold when the method completes.

整体结构是一个逻辑蕴含：*如果*调用方法时前置条件成立，*那么*方法结束时后置条件也必须成立。

---

If the precondition does *not* hold when the method is called, the implementation is *not* bound by the postcondition. It is free to do anything, including never returning, throwing an exception, returning arbitrary results, making arbitrary mutations, etc.

如果调用方法时前置条件*不*成立，实现就*不受*后置条件的约束。它可以做任何事情：永不返回、抛出异常、返回任意结果、对对象做任意修改，等等。

---

阅读练习

---

## Specifications in Java（Java 中的规格说明）

Some languages (notably [Eiffel](http://en.wikipedia.org/wiki/Eiffel_(programming_language))) incorporate preconditions and postconditions as a fundamental part of the language, as expressions that the runtime system (or even the compiler) can automatically check to enforce the contracts between clients and implementers.

有些语言（以 [Eiffel](http://en.wikipedia.org/wiki/Eiffel_(programming_language)) 为代表）把前置条件和后置条件作为语言的基本组成部分，写成运行时系统（甚至编译器）能自动检查的表达式，以此强制执行客户端与实现者之间的合同。

---

Java does not go quite so far, but its static type declarations *are* effectively part of the precondition and postcondition of a method, a part that is automatically checked and enforced by the compiler. The rest of the contract — the parts that we can’t write as types — must be described in a comment preceding the method, and generally depends on human beings to check it and guarantee it.

Java 没有走得这么远，但它的静态类型声明*确实*有效地构成了方法前置条件和后置条件的一部分，而且这一部分由编译器自动检查和强制执行。合同剩下的部分——无法写成类型的那部分——必须写在方法前面的注释里，一般要靠人来检查和保证。

---

Java has a convention for documentation comments called [Javadoc](http://en.wikipedia.org/wiki/Javadoc), in which parameters are described by `@param` clauses and results are described by `@return` clauses. You should put the preconditions into `@param` where possible, and postconditions into `@return`. So a specification like this:

Java 有一种文档注释的书写惯例，叫做 [Javadoc](http://en.wikipedia.org/wiki/Javadoc)：参数用 `@param` 子句描述，结果用 `@return` 子句描述。前置条件应尽量写进 `@param`，后置条件写进 `@return`。因此，这样的规格说明：

```java
static int find(int[] arr, int val)
```

- requires: `val` occurs exactly once in `arr`

- effects: returns index `i` such that `arr[i]` = `val`

… might be rendered in Java like this:

……用 Java 写出来可能是这样：

```java
/**
 * Find a value in an array.
 * @param arr array to search, requires that val occurs exactly once
 *            in arr
 * @param val value to search for
 * @return index i such that arr[i] = val
 */
static int find(int[] arr, int val)
```

The [Java API documentation](https://docs.oracle.com/en/java/javase/15/docs/api/) is produced from Javadoc comments in the [Java standard library source code](http://hg.openjdk.java.net/jdk/jdk15/file/tip/src/java.base/share/classes/java). Documenting your specifications in Javadoc allows Eclipse to show you (and clients of your code) useful information, and allows you to [produce HTML documentation](http://help.eclipse.org/?topic=%2Forg.eclipse.jdt.doc.user%2Freference%2Fref-export-javadoc.htm) in the same format as the Java API docs.

[Java API 文档](https://docs.oracle.com/en/java/javase/15/docs/api/)就是由 [Java 标准库源代码](http://hg.openjdk.java.net/jdk/jdk15/file/tip/src/java.base/share/classes/java)中的 Javadoc 注释生成的。用 Javadoc 写规格说明，Eclipse 就能向你（以及你代码的客户端）展示有用的信息，还能让你[生成 HTML 文档](http://help.eclipse.org/?topic=%2Forg.eclipse.jdt.doc.user%2Freference%2Fref-export-javadoc.htm)，格式与 Java API 文档一致。

> Read: **[Javadoc](https://en.wikipedia.org/wiki/Javadoc)**.

> 阅读：**[Javadoc](https://en.wikipedia.org/wiki/Javadoc)**。

阅读练习

Javadoc

Concise Javadoc specs（简洁的 Javadoc 规格说明）

Back to Python（回到 Python）

![img](images/firewall-talk.svg+xml)

### What a specification may talk about（规格说明可以谈论什么）

A specification of a method can talk about the parameters and return value of the method, but it should never talk about local variables of the method or private fields of the method’s class. You should consider the implementation invisible to the reader of the spec. It’s behind the firewall as far as clients are concerned.

方法的规格说明可以谈论方法的参数和返回值，但绝不该谈论方法的局部变量，或方法所在类的私有字段。在规格说明的读者眼中，实现应当是不可见的。对客户端而言，实现就在防火墙后面。

In Java, the source code of the method is often unavailable to the reader of your spec, because the Javadoc tool only extracts the spec comments from your code and renders them as HTML.

在 Java 中，规格说明的读者往往看不到方法的源代码，因为 Javadoc 工具只从代码中提取规格说明注释，并渲染成 HTML。

---

## Do not allow null references（不要允许 null 引用）

In Java, references to objects and arrays can also take on the special value `null`, which means that the reference doesn’t point to an object. Null values are an unfortunate hole in Java’s type system.

在 Java 中，指向对象和数组的引用还可以取特殊值 `null`，表示这个引用不指向任何对象。null 值是 Java 类型系统上一个令人遗憾的漏洞。

Primitives cannot be `null`:

原始类型的值不能是 `null`：

```java
int size = null;     // illegal
double depth = null; // illegal
```

and the compiler will reject such attempts with static errors.

编译器会用静态错误拒绝这类尝试。

On the other hand, we can assign `null` to any non-primitive variable:

另一方面，可以把 `null` 赋给任何非原始类型的变量：

```java
String name = null;
int[] points = null;
```

and the compiler happily accepts this code at compile time. But you’ll get errors at runtime because you can’t call any methods or use any fields with one of these references:

编译器在编译时会欣然接受这样的代码。但运行时会报错，因为这样的引用既不能调用任何方法，也不能访问任何字段：

```java
name.length()   // throws NullPointerException  
points.length   // throws NullPointerException
```

Note, in particular, that `null` is not the same as an empty string `""` or an empty array. On an empty string or empty array, you *can* call methods and access fields. The length of an empty array or an empty string is 0. The length of a string variable that points to `null` isn’t anything: calling `length()` throws a `NullPointer­Exception`.

尤其要注意，`null` 不是空字符串 `""`，也不是空数组。对空字符串或空数组，你*可以*调用方法、访问字段。空数组或空字符串的长度是 0。而指向 `null` 的字符串变量没有长度可言：调用 `length()` 会抛出 `NullPointer­Exception`。

Also note that arrays of non-primitives and collections like `List` might be non-null but contain `null` as a value:

还要注意，非原始类型的数组和 `List` 之类的集合可能是非 null 的，但其中会包含 `null` 作为值：

![image-20231214090253551](images/image-20231214090253551.png)

```java
String[] names = new String[] { null };
List<Double> sizes = new ArrayList<>();
sizes.add(null);
```

These `null`s are likely to cause errors as soon as someone tries to use the contents of the collection.

只要有人试图使用集合的内容，这些 `null` 就很可能引发错误。

Null values are troublesome and unsafe, so much so that most methods simply avoid them entirely. As a general convention, **null values are disallowed in parameters and return values** unless the spec explicitly says otherwise. So every method has a precondition on the object and array types in its parameters that they be non-null – including elements of collections like arrays, sets, lists, and maps. Every method that can return object or array types implicitly has a postcondition that their values are non-null, again including elements of collection types.

null 值麻烦又不安全，以至于大多数方法干脆完全避开它们。一般约定：**参数和返回值中不允许出现 null 值**，除非规格说明明确表示允许。因此，每个方法对其参数中的对象类型和数组类型都有一个前置条件：必须非 null——数组、集合（set）、列表、映射等集合类型的元素也包括在内。每个可能返回对象类型或数组类型的方法都隐含一条后置条件：返回值非 null，集合类型的元素同样包括在内。

If a method allows null values in a parameter, it needs to explicitly state it, or if it might return a null value in a result, it should explicitly state it. But these are in general not good ideas. **Avoid `null`**.

如果方法允许参数中出现 null 值，就必须明确写出来；如果结果中可能返回 null 值，也应该明确写出来。但总的来说，这些都不是好主意。**避免使用 `null`**。

There are extensions to Java that allow you to forbid `null` directly in the type declaration, e.g.:

Java 的一些扩展允许在类型声明中直接禁止 `null`，例如：

```java
static boolean addAll(@NonNull List<T> list1, @NonNull List<T> list2)
```

where it can be [checked automatically](http://types.cs.washington.edu/checker-framework/) at compile time or runtime.

并可在编译期或运行期[自动检查](http://types.cs.washington.edu/checker-framework/)。

Google has their own [discussion of `null` in Guava, the company’s core Java libraries](https://github.com/google/guava/wiki/UsingAndAvoidingNullExplained). The project explains:

Google 在[公司核心 Java 库 Guava 的文档](https://github.com/google/guava/wiki/UsingAndAvoidingNullExplained)中专门讨论过 `null`。该项目解释道：

> Careless use of `null` can cause a staggering variety of bugs. Studying the Google code base, we found that something like 95% of collections weren’t supposed to have any null values in them, and having those **fail fast*** rather than silently accept `null` would have been helpful to developers.
>
> Additionally, `null` is unpleasantly ambiguous. It’s rarely obvious what a `null` return value is supposed to mean — for example, `Map.get(key)` can return `null` either because the value in the map is `null`, or the value is not in the map. Null can mean failure, can mean success, can mean almost anything. Using something other than `null` **makes your meaning clear**.

> 随意使用 `null` 会引发种类惊人的各种 bug。研究 Google 代码库后我们发现，大约 95% 的集合本不应含有任何 null 值；让这些集合**快速失败**，而不是默默接受 `null`，本会对开发者更有帮助。
>
> 此外，`null` 的含义暧昧得令人不快。`null` 返回值到底意味着什么，往往很不明显——例如 `Map.get(key)` 返回 `null`，可能是因为 map 中的值本身就是 `null`，也可能是因为键不在 map 里。null 可以表示失败，可以表示成功，几乎可以表示任何含义。用 `null` 以外的东西**能让你的意图清晰**。

(*Boldface added for emphasis.)

（\*粗体为强调所加。）

If you avoid using `null`, there is still sometimes a need for a parameter or return value to indicate that a value is missing. For example, what should [`Map.get(key)`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/util/Map.html#get(java.lang.Object)) return when the key is not found in the map? One good tool for this problem is [`Optional`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/util/Optional.html). You can think of `Optional<T>` like a very constrained `List<T>` of length at most 1. It either contains just one element of type `T`, or it is empty. The `isPresent()` method tests whether or not it is empty, and `get()` and `getOrElse()` unpack the value if present. The key advantage of `Optional<T>` is that it can be used *sparingly*, only in places where it’s sensible for the spec to allow for a missing value, and it clearly expresses the intention of the spec in those cases.

即使避免使用 `null`，有时仍需要用参数或返回值来表示缺少某个值。例如，当 map 中找不到键时，[`Map.get(key)`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/util/Map.html#get(java.lang.Object)) 应该返回什么？解决这个问题的一个好工具是 [`Optional`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/util/Optional.html)。可以把 `Optional<T>` 想象成一个长度至多为 1、约束极强的 `List<T>`：要么恰好包含一个 `T` 类型的元素，要么为空。`isPresent()` 方法测试它是否为空，`get()` 和 `getOrElse()` 在有值时取出该值。`Optional<T>` 的关键优点在于它可以*节制地*使用：只在规格说明允许缺少值确实合理的地方使用，并在这些场合清楚地表达了规格说明的意图。

阅读练习

NullPointerException accessing exercise.name()（访问 exercise.name() 时抛出 NullPointerException）

There are null exercises remaining（还有关于 null 的练习）

Null preconditions and postconditions（null 前置条件与后置条件）

---

## Include emptiness（把空值也纳入考虑）

Make sure to understand the difference between `null` and emptiness.

务必分清 `null` 和空值的区别。

Recall that in Python, `None` is not the same as the empty string `""`, the empty list `[ ]`, or the empty dictionary `{ }`. These empty objects like these are *valid objects* that simply happen to contain no elements. But you can use them with all the usual operations allowed by the type. For example, `len("")` returns 0, and `"" + "a"` returns `"a"`. That’s not true of `None` – `len(None)` and `None + "a"` both produce errors.

回想一下，在 Python 中，`None` 不等于空字符串 `""`、空列表 `[ ]` 或空字典 `{ }`。这些空对象是*有效的对象*，只是恰好不含任何元素。类型允许的所有常规操作都可以用在它们身上。例如 `len("")` 返回 0，`"" + "a"` 返回 `"a"`。`None` 就不同了：`len(None)` 和 `None + "a"` 都会报错。

The same idea translates to Java. The `null` reference is not a valid string, or list, or map, or any other object. But the empty string `""` is a valid `String` value, and the empty list `List.of()` is a valid list value.

同样的道理也适用于 Java。`null` 引用不是有效的字符串、列表、映射或任何其他对象。但空字符串 `""` 是有效的 `String` 值，空列表 `List.of()` 也是有效的列表值。

The upshot of this is that **empty values are always allowed as parameter or return values**, unless a spec explicitly disallows them.

由此得到的结论是：**空值总是可以用作参数或返回值**，除非规格说明明确禁止。

#### 阅读练习

Vacuous statements（空真陈述）

---

## Testing and specifications（测试与规格说明）

In testing, we talk about *black box tests* that are chosen with only the specification in mind, and *glass box tests* that are chosen with knowledge of the actual implementation ([*Testing*](https://web.mit.edu/6.031/www/sp21/classes/03-testing/#black_box_and_glass_box_testing)). But it’s important to note that **even glass box tests must follow the specification**. Your implementation may provide stronger guarantees than the specification calls for, or it may have specific behavior where the specification is undefined. But your test cases should not count on that behavior. Test cases must be [correct](https://web.mit.edu/6.031/www/sp21/classes/03-testing/#systematic_testing), obeying the contract just like every other client.

在测试中，我们区分只依据规格说明选择的*黑盒测试*，和在了解实际实现的基础上选择的*玻璃盒测试*（[*测试*](https://web.mit.edu/6.031/www/sp21/classes/03-testing/#black_box_and_glass_box_testing)）。但要注意：**即使是玻璃盒测试也必须遵守规格说明**。你的实现也许提供了超出规格说明的更强保证，也许在规格说明未定义之处有特定行为，但测试用例不应指望这些行为。测试用例必须是[正确的](https://web.mit.edu/6.031/www/sp21/classes/03-testing/#systematic_testing)，像所有其他客户端一样遵守合同。

---

For example, suppose you are testing this specification of `find`, slightly different from the one we’ve used so far:

例如，假设你在测试 `find` 的这份规格说明，它与前文用过的略有不同：

>  static int find(int[] arr, int val)
>
> requires: `val` occurs in `arr`
>
> effects: returns index `i` such that `arr[i]` = `val`

> 要求：`val` 在 `arr` 中出现
>
> 作用：返回满足 `arr[i]` = `val` 的索引 `i`

This spec has a strong precondition in the sense that `val` is required to be found; and it has a fairly weak postcondition in the sense that if `val` appears more than once in the array, this specification says nothing about which particular index of `val` is returned. Even if you implemented `find` so that it always returns the lowest index, your test case can’t assume that specific behavior:

这份规格说明的前置条件强，因为要求 `val` 必须能找到；后置条件则相当弱，因为如果 `val` 在数组中出现多次，这份规格说明对返回 `val` 的哪个索引只字未提。即使你实现的 `find` 总是返回最小索引，测试用例也不能假设这种特定行为：

```java
int[] array = new int[] { 7, 7, 7 };
int i = find(array, 7);
assertEquals(0, i);  // bad test case: assumes too much, more than the postcondition promises
assertEquals(7, array[i]);  // correct
```

Similarly, even if you implemented `find` so that it (sensibly) throws an exception when `val` isn’t found, instead of returning some arbitrary misleading index, your test case can’t assume that behavior, because it can’t call `find()` in a way that violates the precondition.

同样，即使你实现的 `find` 在找不到 `val` 时（明智地）抛出异常，而不是返回某个任意的误导性索引，测试用例也不能假设这种行为，因为测试不能以违反前置条件的方式调用 `find()`。

So what does glass box testing mean, if it can’t go beyond the spec? It means you are trying to find new test cases that exercise different parts of the implementation, but still checking those test cases in an implementation-independent way, following the spec.

那么，如果玻璃盒测试不能超出规格说明，它究竟意味着什么？它意味着：你要寻找能覆盖实现不同部分的新测试用例，但仍然依据规格说明、以与实现无关的方式检查这些用例。

### Testing units（测试单元）

Recall the [search engine example from *Testing*](https://web.mit.edu/6.031/www/sp21/classes/03-testing/#unit_and_integration_testing) with these methods:

回想[*测试*](https://web.mit.edu/6.031/www/sp21/classes/03-testing/#unit_and_integration_testing)中的搜索引擎例子，它有这几个方法：

```java
/** 
 * @return the contents of the file
 */
public static String load(File file) { ... }

/**
 * @return the words in string s, in the order they appear, 
 *         where a word is a contiguous sequence of 
 *         non-whitespace and non-punctuation characters
 */
public static List<String> extract(String s) { ... }

/**
 * @return an index mapping a word to the set of files
 *         containing that word, for all files in the input set
 */
public static Map<String, Set<File>> index(Set<File> files) { 
    ... calls load() and extract() ...
} 
```

We talked then about *unit testing*, the idea that we should write tests of each module of our program in isolation. A good unit test is focused on just a single specification. Our tests will nearly always rely on the specs of Java library methods, but a unit test for one method we’ve written shouldn’t fail if a *different* method fails to satisfy its spec. As we saw in the example, a test for `extract()` shouldn’t fail if `load()` doesn’t satisfy its postcondition.

当时我们谈到了*单元测试*：为程序的每个模块单独编写测试。好的单元测试只针对单一的规格说明。我们的测试几乎总要依赖 Java 库方法的规格说明，但为我们自己写的一个方法编写的单元测试，不应因为*另一个*方法不满足自己的规格说明而失败。正如例子所示：如果 `load()` 不满足自己的后置条件，测试 `extract()` 的用例不应失败。

Good *integration tests*, tests that use a combination of modules, will make sure that our different methods have compatible specifications: callers and implementers of different methods are passing and returning values as the other expects. Integration tests cannot replace systematically-designed unit tests. From the example, if we only ever test `extract` by calling `index`, we will only test it on a potentially small part of its input space: inputs that are possible outputs of `load`. In doing so, we’ve left a place for bugs to hide, ready to jump out when we use `extract` for a different purpose elsewhere in our program, or when `load` starts returning documents written in a new format, etc.

好的*集成测试*组合使用多个模块，能确保不同方法的规格说明相互兼容：不同方法的调用者和实现者都按对方的期望传入和返回值。集成测试无法取代系统化设计的单元测试。从上面的例子来看：如果只通过调用 `index` 来测试 `extract`，那测试就只覆盖了它输入空间中可能很小的一部分：即 `load` 的可能输出。这样做等于给 bug 留了藏身之处：一旦我们在程序的其他地方出于别的目的使用 `extract`，或者 `load` 开始返回新格式的文档，bug 就会跳出来。

阅读练习

gcd 1

gcd 2

## Specifications for mutating methods（会修改对象的方法的规格说明）

We discussed mutable vs. immutable objects in an earlier reading ([*Basic Java*](https://web.mit.edu/6.031/www/sp21/classes/02-basic-java/#mutating_values_vs_reassigning_variables)). But our specification examples thus far haven’t illustrated how to describe *side-effects* — changes to mutable objects — in the postcondition.

在更早的阅读（[*基础 Java*](https://web.mit.edu/6.031/www/sp21/classes/02-basic-java/#mutating_values_vs_reassigning_variables)）中，我们讨论过可变对象与不可变对象。但到目前为止的规格说明示例，还没有展示如何在后置条件中描述*副作用*，也就是对可变对象的修改。

---

So here’s a specification that describes a method that mutates an object:

下面这份规格说明描述的就是一个会修改对象的方法：

```java
static boolean addAll(List<T> list1, List<T> list2)
```

- requires:

  `list1` != `list2`

  要求：`list1` != `list2`

- effects:

  modifies `list1` by adding the elements of `list2` to the end of it, and returns true if `list1` changed as a result of call

  作用：把 `list2` 的元素加到 `list1` 的末尾，从而修改 `list1`；如果这次调用使 `list1` 发生改变，则返回 true

We’ve taken this, slightly simplified, from the Java [`List`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/util/List.html) interface. First, look at the postcondition. It gives two constraints: the first telling us how `list1` is modified, and the second telling us how the return value is determined.

这个例子（略有简化）取自 Java 的 [`List`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/util/List.html) 接口。先看后置条件。它给出两条约束：第一条说明 `list1` 如何被修改，第二条说明返回值如何确定。

![img](images/addall1.svg+xml)

------

![img](images/addall2.svg+xml)

------

![img](images/addall-infinitum.svg+xml)

Second, look at the precondition. It tells us that `list1` cannot be the same object as `list2`. The behavior of the method if you attempt to add the elements of a list to itself is undefined. You can easily imagine why the implementer of the method would want to impose this constraint: it’s not likely to rule out any useful applications of the method, and it makes it easier to implement. The specification allows a simple implementation in which you take an element from `list2` and add it to `list1`, then go on to the next element of `list2` until you get to the end.

再看前置条件。它告诉我们 `list1` 不能与 `list2` 是同一个对象。如果试图把一个列表的元素加进它自己，方法的行为是未定义的。不难想象实现者为什么要加上这条约束：它不太可能排除掉该方法的任何有用场景，又能让实现更简单。这份规格说明允许一种简单的实现：从 `list2` 取出一个元素加到 `list1`，再处理 `list2` 的下一个元素，直到取完为止。

If `list1` and `list2` are the same list, this simple algorithm will not terminate, as shown in the sequence of snapshot diagrams on the right — or practically speaking it will throw a memory error when the list object has grown so large that it consumes all available memory. Either outcome, infinite loop or crash, is permitted by the specification because of its precondition.

如果 `list1` 和 `list2` 是同一个列表，这个简单算法就不会终止，如右侧的快照图序列所示——或者实际一点说，当列表对象膨胀到耗尽全部可用内存时，它会抛出内存错误。无论死循环还是崩溃，都因这条前置条件而为规格说明所允许。

Remember also [the implicit precondition](https://web.mit.edu/6.031/www/sp21/classes/06-specifications/#do_not_allow_null_references) that `list1` and `list2` must be valid objects, rather than `null`. We omit saying this because it’s virtually always required of object references.

还要记住[那条隐含的前置条件](https://web.mit.edu/6.031/www/sp21/classes/06-specifications/#do_not_allow_null_references)：`list1` 和 `list2` 必须是有效的对象，而不是 `null`。我们省略不写，因为对对象引用来说，这几乎总是默认要求。

Here is another example of a mutating method:

再举一个会修改对象的方法的例子：

```java
static void sort(List<String> list)
```

- requires:

  nothing

  要求：无

- effects:

  puts `list` in sorted order, *i.e.* `list[i]` ≤ `list[j]` for all 0 ≤ `i` < `j` < `list.size()`

  作用：将 `list` 按排序后的顺序排列，即对所有满足 0 ≤ `i` < `j` < `list.size()` 的索引都有 `list[i]` ≤ `list[j]`

And an example of a method that does not mutate its argument:

再举一个不修改参数的方法的例子：

```java
static List<String> toLowerCase(List<String> list)
```

- requires:

  nothing

  要求：无

- effects:

  returns a new list `t`, same length as `list`, where `t[i]` = `list[i].toLowerCase()` for all valid indices `i`

  作用：返回一个新列表 `t`，长度与 `list` 相同，对所有合法索引 `i` 都有 `t[i]` = `list[i].toLowerCase()`

Just as `null` is implicitly disallowed unless stated otherwise, programmers also assume that **mutation is disallowed unless stated otherwise**. The spec of `to­Lower­Case` could explicitly state as an *effect* that “list is not modified”, but in the absence of a postcondition describing mutation, we demand no mutation of the inputs.

正如 `null` 在未加说明时被隐含禁止一样，程序员也默认：**未加说明就不允许修改**。`toLowerCase` 的规格说明本可以把「`list` 不被修改」明确写成一条*作用*，但只要没有描述修改的后置条件，我们就要求输入不被修改。

## Exceptions（异常）

Now that we’re writing specifications and thinking about how clients will use our methods, let’s discuss how to handle *exceptional* cases in a way that is safe from bugs and easy to understand.

既然我们已经开始写规格说明，并思考客户端将如何使用我们的方法，现在就来讨论如何以远离 bug、易于理解的方式处理*异常*情况。

A method’s *signature* — its name, parameter types, return type — is a core part of its specification, and the signature may also include *exceptions* that the method may trigger.

方法的*签名*——方法名、参数类型、返回类型——是规格说明的核心部分；签名中还可以包含方法可能触发的*异常*。

### Exceptions for signaling bugs（报告 bug 的异常）

You’ve probably already seen some exceptions in your Java programming so far, such as [`Index­OutOfBounds­Exception`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/IndexOutOfBoundsException.html) (thrown when a list index `foo.get(i)` is outside the valid range for the list `foo`) or [`Null­Pointer­Exception`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/NullPointerException.html) (thrown when trying to call a method on a `null` object reference). These exceptions generally indicate **bugs** in your code, and the information displayed by Java when the exception is thrown can help you find and fix the bug.

在目前为止的 Java 编程中，你可能已经见过一些异常，比如 [`Index­OutOfBounds­Exception`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/IndexOutOfBoundsException.html)（当列表索引 `foo.get(i)` 超出列表 `foo` 的有效范围时抛出），或 [`Null­Pointer­Exception`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/NullPointerException.html)（当试图在值为 `null` 的对象引用上调用方法时抛出）。这类异常通常表明代码中有 **bug**，Java 在异常抛出时显示的信息能帮你找到并修复 bug。

`Index­OutOfBounds` and `Null­Pointer­Exception` are probably the most common exceptions of this sort. Other examples include:

`Index­OutOfBounds` 和 `Null­Pointer­Exception` 这类异常大概最为常见。其他例子还有：

- [`ArithmeticException`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/ArithmeticException.html), thrown for arithmetic errors like integer division by zero.

  [`ArithmeticException`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/ArithmeticException.html)：发生算术错误时抛出，例如整数除以零。

- [`NumberFormatException`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/NumberFormatException.html), thrown by methods like `Integer.parseInt` if you pass in a string that cannot be parsed into an integer.

  [`NumberFormatException`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/NumberFormatException.html)：由 `Integer.parseInt` 之类的方法抛出，如果你传入的字符串无法解析成整数。

### Exceptions for special results（表示特殊结果的异常）

Exceptions are not just for signaling bugs. They can be used to improve the structure of code that involves functions with special results.

异常并不只用来报告 bug。它还可以用来改善含有特殊结果函数的代码结构。

An unfortunately common way to handle special results is to return special values. Lookup operations in the Java library are often designed like this: you get an index of -1 when expecting a positive integer, or a `null` reference when expecting an object. This approach is OK if used sparingly, but it has two problems. First, it’s tedious to check the return value. Second, it’s easy to forget to do it. (We’ll see that by using exceptions you can get help from the compiler in this.)

处理特殊结果时，一种颇为常见但并不理想的做法是返回特殊值。Java 库中的查找操作常常就是这样设计的：期望得到正整数时得到索引 -1，期望得到对象时得到 `null` 引用。偶尔用用还可以，但它有两个问题。第一，检查返回值很繁琐。第二，很容易忘记检查。（我们会看到，使用异常可以让编译器在这方面帮上忙。）

Also, it’s not always easy to find a ‘special value’. Suppose we have a `BirthdayBook` class with a lookup method. Here’s one possible method signature:

而且，「特殊值」也并不总是好找。假设有一个 `BirthdayBook` 类，带一个 lookup 方法。一种可能的方法签名是：

```java
class BirthdayBook {
    LocalDate lookup(String name) { ... }
}
```

([`LocalDate`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/time/LocalDate.html) is part of the Java API.)

（[`LocalDate`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/time/LocalDate.html) 是 Java API 的一部分。）

What should the method do if the birthday book doesn’t have an entry for the person whose name is given? Well, we could return some special date that is not going to be used as a real date. Bad programmers have been doing this for decades; they would return 9/9/99, for example, since it was *obvious* that no program written in 1960 would still be running at the end of the century. ([They were wrong, by the way.](http://en.wikipedia.org/wiki/Year_2000_problem))

如果生日簿里没有给定姓名那位的条目，方法该怎么办？嗯，我们可以返回一个不会被当作真实日期的特殊日期。糟糕的程序员几十年来一直这么干：比如返回 9/9/99，因为在他们看来*显然*不会有 1960 年写成的程序还能运行到世纪末。（[顺便说一句，他们错了。](http://en.wikipedia.org/wiki/Year_2000_problem)）

Here’s a better approach. The method throws an exception:

这里有一种更好的做法。方法抛出异常：

```java
LocalDate lookup(String name) throws NotFoundException {
    ...
    if ( ...not found... )
        throw new NotFoundException();
    ...
```

and the caller handles the exception with a `catch` clause. For example:

调用方用 `catch` 子句处理这个异常。例如：

```java
BirthdayBook birthdays = ...
try {
    LocalDate birthdate = birthdays.lookup("Alyssa");
    // we know Alyssa's birthday
} catch (NotFoundException nfe) {
    // her birthday was not in the birthday book
}
```

Now there’s no need for any special value, nor the checking associated with it.

这样就不需要任何特殊值，也不需要与之相伴的检查了。

阅读练习

第 1 个生日

第 2 个生日

第 3 个生日

第 4 个生日

## Checked and unchecked exceptions（已检查异常与未检查异常）

We’ve seen two different purposes for exceptions: special results and bug detection. As a general rule, you’ll want to use checked exceptions to signal special results, and unchecked exceptions to signal bugs.

我们已经见到异常的两种用途：表示特殊结果和检测 bug。一般规则是：用已检查异常表示特殊结果，用未检查异常表示 bug。

Some terminology: *checked* exceptions are called that because they are checked by the compiler:

一点术语：*已检查*异常得名于它们会被编译器检查：

- If a method might throw a checked exception, the possibility must be declared in its signature. `Not­Found­Exception` would be a checked exception, and that’s why the signature ends with `throws Not­Found­Exception`.

  如果方法可能抛出已检查异常，这种可能性必须在签名中声明。`NotFoundException` 就是一个已检查异常，这正是签名以 `throws NotFoundException` 结尾的原因。

- If a method calls another method that may throw a checked exception, it must either handle it, or declare the exception itself, since if it isn’t caught locally it will be propagated up to callers.

  如果方法调用了另一个可能抛出已检查异常的方法，它必须要么处理该异常，要么自己声明这个异常；因为如果不在本地捕获，异常就会向上传播给调用者。

So if you call `BirthdayBook`’s `lookup` method and forget to handle the `Not­Found­Exception`, the compiler will reject your code. This is very useful, because it ensures that exceptions that are expected to occur will be handled.

所以，如果你调用 `BirthdayBook` 的 `lookup` 方法却忘了处理 `Not­Found­Exception`，编译器会拒绝你的代码。这一点非常有用：它保证了预期会发生的异常一定会得到处理。

*Unchecked* exceptions, in contrast, are used to signal bugs. These exceptions are not expected to be handled by the code except perhaps at the top level. We wouldn’t want every method up the call chain to have to declare that it (might) throw all the kinds of bug-related exceptions that can happen at lower call levels: index out of bounds, null values, illegal arguments, assertion failures, etc.

相反，*未检查*异常用来报告 bug。这类异常一般不期望由代码处理，顶多在顶层处理一次。我们可不希望调用链上的每个方法都得声明自己（可能）抛出低层可能发生的各种与 bug 相关的异常：索引越界、null 值、非法参数、断言失败，等等。

As a result, for an unchecked exception the compiler will not check for `try`-`catch` or a `throws` declaration. Java still allows you to write a `throws` clause for an unchecked exception as part of a method signature, but this has no effect, and is thus a bit funny, and we don’t recommend doing it.

因此，对未检查异常，编译器不会检查 `try`-`catch` 或 `throws` 声明。Java 仍允许在方法签名中为未检查异常写 `throws` 子句，但这没有任何效果，因而显得有点滑稽，我们不建议这样做。
All exceptions may have a message associated with them. If not provided in the constructor (*e.g.*, [as described for `Runtime­Exception`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/RuntimeException.html#(java.lang.String))), the reference to the message string is `null`. This can result in confusing stack traces that start, for example:

所有异常都可以附带一条消息。如果构造器中未提供消息（例如[对 `Runtime­Exception` 的描述](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/RuntimeException.html#(java.lang.String))），消息字符串的引用就是 `null`。这会产生令人困惑的堆栈跟踪，开头可能像这样：

```text
birthday.NotFoundException: null
at birthday.BirthdayBook.lookup(BirthdayBook.java:42)
```

The “null” is misleading: in this case, it tells you the `NotFoundException` had no message string, not that a `null` value was responsible for the exception.

这个 “null” 有误导性：在这个例子里，它告诉你的是 `NotFoundException` 没有消息字符串，并不表示异常是由某个 `null` 值引起的。

### Exception hierarchy（异常的类层次）

![img](images/exception-hierarchy.png)

To understand how Java decides whether an exception is checked or unchecked, let’s look at the class hierarchy for Java exceptions.

要理解 Java 如何判定一个异常是已检查还是未检查，来看看 Java 异常的类层次。

[`Exception`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/Exception.html) is the normal base class of **checked** exceptions. The compiler applies static checking to methods using these exceptions. A checked exception must either be caught or declared when it’s possible for it to be thrown.

[`Exception`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/Exception.html) 是**已检查**异常的常规基类。编译器会对使用这些异常的方法做静态检查。已检查异常若有可能被抛出，就必须被捕获或声明。

However, [`RuntimeException`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/RuntimeException.html) and its subclasses are **unchecked** exceptions. `RuntimeException` and its subclasses don’t have to be declared in the `throws` clause of a method that throws them, and doesn’t have to be caught or declared by a caller of such a method.

而 [`RuntimeException`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/RuntimeException.html) 及其子类是**未检查**异常。抛出 `RuntimeException` 及其子类的方法不必在 `throws` 子句中声明它们，这类方法的调用者也不必捕获或声明它们。

In addition, [`Error`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/Error.html) and its subclasses are **unchecked** exceptions. This part of the hierarchy is reserved for errors produced by the Java runtime system, such as [`StackOverflow­Error`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/StackOverflowError.html) and [`OutOfMemory­Error`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/OutOfMemoryError.html). For some reason [`Assertion­Error`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/AssertionError.html) also extends `Error`, even though it indicates a bug in user code, not in the runtime. Errors should be considered unrecoverable, and should *not* be caught by your code.

此外，[`Error`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/Error.html) 及其子类也是**未检查**异常。类层次的这一部分保留给 Java 运行时系统产生的错误，例如 [`StackOverflow­Error`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/StackOverflowError.html) 和 [`OutOfMemory­Error`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/OutOfMemoryError.html)。出于某种原因，[`Assertion­Error`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/AssertionError.html) 也继承自 `Error`，尽管它表明的是用户代码中的 bug，而不是运行时的问题。错误（Error）应视为不可恢复的，你的代码*不应*捕获它们。

When you define your own exceptions, you should either subclass `Exception` (to make it a checked exception) or `RuntimeException` (to make it unchecked). Don’t subclass `Error`, because these kinds of exceptions are reserved by Java itself.

定义自己的异常时，要么继承 `Exception`（使其成为已检查异常），要么继承 `RuntimeException`（使其成为未检查异常）。不要继承 `Error`，这类异常由 Java 自己保留。

When you catch an exception with a `try-catch` statement, you should catch the most specific exception class possible. If you are expecting a `FileNotFoundException`, that’s what your `catch` statement should use. Catching a broad class of exceptions, like `Exception` or `RuntimeException` or `Error`, is not safe from bugs or ready for change, because it catches every possible subclass of these exceptions, which may interfere with static checking and hide bugs.

用 `try-catch` 语句捕获异常时，应尽量捕获最具体的异常类。如果预期出现 `FileNotFoundException`，`catch` 语句就该用它。捕获宽泛的异常类（如 `Exception`、`RuntimeException` 或 `Error`）既不远离 bug，也不易于变更：它会把所有可能的子类一网打尽，可能干扰静态检查、掩盖 bug。

One of the confusing aspects of the Java exception hierarchy is that `RuntimeException` is itself a subclass of `Exception`. So the whole `Exception` family includes both checked exceptions (its direct descendents) and unchecked exceptions (the `RuntimeException` branch of the family) But `Error` is *not* a subclass of `Exception`, so all the unchecked `Error`-like exceptions are outside the `Exception` family.

Java 异常层次中令人困惑的一点是：`RuntimeException` 本身就是 `Exception` 的子类。所以整个 `Exception` 家族既包括已检查异常（它的直接后代），也包括未检查异常（家族中的 `RuntimeException` 分支）。但 `Error` *不是* `Exception` 的子类，因此所有未检查的类似 `Error` 的异常都在 `Exception` 家族之外。

#### 阅读练习

直奔主题

别把那东西对着我

把它们全抓起来（Gotta catch 'em all）

有本事就来抓我（Catch me if you can）

The design pattern in the last exercise above – changing a low-level exception like `PathNotFoundException` into a higher-level exception like `RobotStuckException` – is called *exception translation*. Exception translation allows a module to be more ready for change by hiding its implementation, in this case the fact that it currently happens to use `findPath`.

上一个练习中的设计模式——把 `PathNotFoundException` 这样的低层异常转换成 `RobotStuckException` 这样更高层的异常——叫做*异常翻译*（exception translation）。异常翻译通过隐藏实现，让模块更易于变更：这里隐藏的是它目前碰巧使用 `findPath` 这一事实。

### How to declare exceptions in a specification（如何在规格说明中声明异常）

Since an exception is a possible output from a method, it may have to be described in the postcondition for the method. The Java way of documenting an exception as a postcondition is a `@throws` clause in the Javadoc comment. Java may also require the exception to be included in the method signature, using a `throws` declaration. This section discusses when to use each of these ways of indicating the possibility of an exception, and when not to.

异常是方法一种可能的输出，因此可能必须写进方法的后置条件。在 Java 中，把异常写进后置条件的文档方式，是 Javadoc 注释里的 `@throws` 子句；Java 也可能要求用 `throws` 声明把异常写进方法签名。本节讨论何时该用哪种方式表示可能抛出异常，何时不该。

**Exceptions that signal a special result** are always documented with a Javadoc `@throws` clause, specifying the conditions under which that special result occurs.

**表示特殊结果的异常**总是用 Javadoc 的 `@throws` 子句写文档，指明该特殊结果在什么条件下出现。

- For a *checked* exception, Java also requires the exception to be mentioned in a `throws` declaration in the method signature. For example, suppose `NotPerfectSquareException` were a checked exception. You would need to mention it in both `@throws` in the Javadoc and `throws` in the method signature, like this:

  对*已检查*异常，Java 还要求在方法签名的 `throws` 声明中提到该异常。例如，假设 `NotPerfectSquareException` 是一个已检查异常，就要在 Javadoc 的 `@throws` 和方法签名的 `throws` 两处都提到它，如下：

  ```java
  /**
  * Compute the integer square root.
  * @param x value to take square root of
  * @return square root of x
  * @throws NotPerfectSquareException if x is not a perfect square
  */
  int integerSquareRoot(int x) throws NotPerfectSquareException
  ```

- For an *unchecked* exception that signals a special result, Java allows but doesn’t require the `throws` clause. But it is better to omit the exception from the `throws` clause in this case, to avoid misleading a human programmer into thinking that the exception is checked. For example, suppose you defined `EmptyQueueException` as an unchecked exception. Then you should document it with `@throws`, but not include it in the method signature:

  对表示特殊结果的*未检查*异常，Java 允许但不要求 `throws` 子句。但这种情况下，最好把它从 `throws` 子句中省去，以免误导人类程序员，让人以为它是已检查异常。例如，假设你把 `EmptyQueueException` 定义为未检查异常，那就应该用 `@throws` 写文档，但不把它写进方法签名：

  ```java
  /**
  * Pops a value from this queue.
  * @return next value in the queue, and removes the value from the queue
  * @throws EmptyQueueException if this queue is empty
  */
  int pop()
  ```

**Exceptions that signal unexpected failures** – bugs in either the client or the implementation – are not part of the postcondition of a method, so they should not appear in either `@throws` or `throws`. For example, `NullPointerException` need never be mentioned in a spec. An implicit precondition already disallows null values, which means that a valid implementation is free to throw it without any warning if a client ever passes a null value. So this spec, for example, never mentions `NullPointerException`:

**表示意外失败的异常**——无论是客户端还是实现中的 bug——都不是方法后置条件的一部分，所以既不该出现在 `@throws` 里，也不该出现在 `throws` 里。例如，规格说明永远无需提到 `NullPointerException`。隐含的前置条件已经禁止 null 值，这意味着只要客户端真的传入了 null 值，合法的实现尽可以不加警告地抛出它。因此，下面这份规格说明从头到尾没有提到 `NullPointerException`：

```java
/**
 * @param list list of strings to convert to lower case
 * @return new list t, same length as list, 
 *         where t[i] is list[i] converted to lowercase for all valid indices i
 */
static List<String> toLowerCase(List<String> list)
```

#### 阅读练习

Throw all the things!（抛出所有的 Thing！）

A terrible thing（一件可怕的事）

## Summary（小结）

Before we wrap up, check your understanding with one last example:

收尾之前，用最后一个例子检查一下你的理解：

#### 阅读练习

Scrabble 1

Scrabble 2

A specification acts as a crucial firewall between the implementer of a module and its client. It makes separate development possible: the client is free to write code that uses the module without seeing its source code, and the implementer is free to write the code that implements the module without knowing how it will be used.

规格说明在模块的实现者与客户端之间充当一道关键的防火墙。它让分开开发成为可能：客户端可以自由编写使用模块的代码，而无需阅读模块的源代码；实现者也可以自由编写实现模块的代码，而无需知道它将如何被使用。

Let’s review how specifications help with the main goals of this course:

我们来回顾规格说明如何服务于本课程的主要目标：

- **Safe from bugs**. A good specification clearly documents the mutual assumptions that a client and implementer are relying on. Bugs often come from disagreements at the interfaces, and the presence of a specification reduces that. Using machine-checked language features in your spec, like static typing and exceptions rather than just a human-readable comment, can reduce bugs still more.

  **远离 bug**。好的规格说明清楚地记录了客户端与实现者相互依赖的共同假设。bug 常常源于接口处的不一致，而规格说明的存在能减少这种不一致。在规格说明中使用机器可检查的语言特性（如静态类型和异常），而不是只靠人读的注释，还能进一步减少 bug。

- **Easy to understand**. A short, simple spec is easier to understand than the implementation itself, and saves other people from having to read the code.

  **易于理解**。简短的规格说明比实现本身更易理解，也免得别人非读代码不可。

- **Ready for change**. Specs establish contracts between different parts of your code, allowing those parts to change independently as long as they continue to satisfy the requirements of the contract.

  **易于变更**。规格说明在代码的不同部分之间建立合同，只要继续满足合同的要求，这些部分就能独立变更。

## More practice（更多练习）

If you would like to get more practice with the concepts covered in this reading, you can visit the [question bank](https://qable.mit.edu:8001/practice.html#Specs). The questions in this bank were written in previous semesters by students and staff, and are provided for review purposes only – doing them will not affect your classwork grades.

如果想对本篇阅读涵盖的概念做更多练习，可以访问[题库](https://qable.mit.edu:8001/practice.html#Specs)。题目由往届学生和教师编写，仅供复习之用——做题不会影响你的课程成绩。

Collaboratively authored with contributions from: Saman Amarasinghe, Adam Chlipala, Srini Devadas, Michael Ernst, Max Goldman, John Guttag, Daniel Jackson, Rob Miller, Martin Rinard, and Armando Solar-Lezama. This work is licensed under [CC BY-SA 4.0](http://creativecommons.org/licenses/by-sa/4.0/).

协作撰写，贡献者：Saman Amarasinghe、Adam Chlipala、Srini Devadas、Michael Ernst、Max Goldman、John Guttag、Daniel Jackson、Rob Miller、Martin Rinard、Armando Solar-Lezama。本作品依 [CC BY-SA 4.0](http://creativecommons.org/licenses/by-sa/4.0/) 许可发布。

MIT EECS

  2021 春季课程网站存档　|　最新网站见 [mit.edu/6.031](http://web.mit.edu/6.031/)　|　[无障碍声明](http://accessibility.mit.edu/)