# [Reading 7: 设计规格说明](https://web.mit.edu/6.031/www/sp21/classes/07-designing-specs/)

You may want to read through this reading first, especially the section [About Access Control](https://web.mit.edu/6.031/www/sp21/classes/07-designing-specs/#about_access_control).

建议先通读本篇阅读，尤其是其中的[访问控制](https://web.mit.edu/6.031/www/sp21/classes/07-designing-specs/#about_access_control)一节。

**Software in 6.031**（6.031 中的软件）

| Safe from bugs                                   | Easy to understand                                           | Ready for change                                  |
| :----------------------------------------------- | :----------------------------------------------------------- | :------------------------------------------------ |
| Correct today and correct in the unknown future. | Communicating clearly with future programmers, including future you. | Designed to accommodate change without rewriting. |

| 远离 bug | 易于理解 | 易于变更 |
| :--- | :--- | :--- |
| 今天正确，在未知的将来也正确。 | 与未来的程序员（包括未来的你）清晰地沟通。 | 设计上能适应变更，无需重写。 |

**Objectives**（目标）

- Understand underdetermined specs, and be able to identify and assess specs that are not deterministic

  理解欠定的规格说明，能够识别并评估非确定性的规格说明

- Understand declarative vs. operational specs, and be able to write declarative specs

  理解声明式规格说明与操作式规格说明的区别，能够编写声明式规格说明

- Understand strength of preconditions, postconditions, and specs, and be able to compare spec strength

  理解前置条件、后置条件和规格说明的强度，能够比较规格说明的强弱

- Be able to write coherent, useful specifications of appropriate strength

  能够写出连贯、有用且强度合适的规格说明

## Introduction 引言

In this reading we’ll look at different specs for similar behaviors, and talk about the tradeoffs between them. We’ll look at three dimensions for comparing specs:

在本篇阅读中，我们会为相似的行为设计不同的规格说明，并讨论它们之间的权衡。比较规格说明时有三个维度：

- How **deterministic** it is. Does the spec define only a single possible output for a given input, or does it allow the implementor to choose from a set of legal outputs?

  它有多**确定**。对给定的输入，规格说明是只定义唯一一种可能的输出，还是允许实现者从一组合法输出中选择？

- How **declarative** it is. Does the spec just characterize *what* the output should be, or does it explicitly say *how* to compute the output?

  它有多**声明式**。规格说明是只刻画输出*应该*是什么，还是明确写出*如何*计算输出？

- How **strong** it is. Does the spec have a small set of legal implementations, or a large set?

  它有多**强**。满足规格说明的合法实现是只有少数几个，还是一大片？

Not all specifications we might choose for a module are equally useful, and we’ll explore what makes some specifications better than others.

对一个模块来说，可供选择的规格说明并非同样有用。我们会探究是什么让一些规格说明优于另一些。

## Deterministic vs. underdetermined specs（确定性与欠定的规格说明）

Consider these two implementations of `find`:

考虑 `find` 的两个实现：

```java
static int findFirst(int[] arr, int val) {
    for (int i = 0; i < arr.length; i++) {
        if (arr[i] == val) return i;
    }
    return arr.length;
}
```

---

```java

static int findLast(int[] arr, int val) {
    for (int i = arr.length - 1 ; i >= 0; i--) {
        if (arr[i] == val) return i;
    }
    return -1;
}
```

The subscripts `First` and `Last` are not actual Java syntax. We’re using them here to distinguish the two implementations for the sake of discussion. In the actual code, both implementations should be Java methods called `find`.

下标 `First` 和 `Last` 并不是真实的 Java 语法。这里用它区分两个实现，只是为了方便讨论。在实际代码中，两个实现都应是名为 `find` 的 Java 方法。

Since we’ll be talking about multiple specifications of `find` too, we’ll identify each specification with a superscript, like `ExactlyOne`:

后面还会讨论 `find` 的多个规格说明，因此我们用上标来标识每个规格说明，例如 `ExactlyOne`：

```java
static int findExactlyOne(int[] arr, int val)
```

- requires:

  `val` occurs **exactly once** in `arr`

  要求：`val` 在 `arr` 中**恰好出现一次**

- effects:

  returns index `i` such that `arr[i]` = `val`

  作用：返回满足 `arr[i]` = `val` 的索引 `i`

The `findExactlyOne` specification is **deterministic**: when presented with a state satisfying the precondition, the outcome is completely determined. Only one return value and one final state is possible. There are no valid inputs for which there is more than one valid output.

`findExactlyOne` 这份规格说明是**确定性的**：给定一个满足前置条件的状态，结果就完全确定了。返回值和最终状态都只可能有一种。不存在有多个合法输出的合法输入。

Both the `findFirst` and `findLast` implementations satisfy the specification, so if this is the specification on which the clients relied, the two implementations are substitutable for one another.

`findFirst` 和 `findLast` 这两个实现都满足该规格说明。如果客户端依赖的就是这份规格说明，那么两个实现可以互相替换。

Here is a slightly different specification:

下面是一份稍有不同的规格说明：

```java
static int findOneOrMore,AnyIndex(int[] arr, int val)
```

- requires:

  `val` occurs in `arr`

  要求：`val` 在 `arr` 中出现

- effects:

  returns index `i` such that `arr[i]` = `val`

  作用：返回满足 `arr[i]` = `val` 的索引 `i`

This specification is not deterministic. It doesn’t say which index is returned if `val` occurs more than once. It simply says that if you look up the entry at the index given by the returned value, you’ll find `val`. This specification allows multiple valid outputs for the same input.

这份规格说明不是确定性的。如果 `val` 出现多次，它没有说明会返回哪个索引，只说用返回的索引去查找数组元素，找到的就是 `val`。对同一输入，这份规格说明允许多个合法输出。

Note that this is different from *nondeterministic* in the usual sense of that word. Nondeterministic code sometimes behaves one way and sometimes another, even if called in the same program with the same inputs. This can happen, for example, when the code’s behavior depends on a random number, or when it depends on the timing of concurrent processes. But a specification which is not deterministic doesn’t have to have a nondeterministic implementation. It can be satisfied by a fully deterministic implementation.

注意，这不同于通常意义上的*非确定性*。非确定性的代码有时这样运行，有时那样运行，即使同一个程序用同样的输入调用也是如此。例如，代码的行为依赖随机数，或依赖并发进程的时序时，就会出现这种情况。但非确定性的规格说明并不要求实现也是非确定性的，它完全可以由一个完全确定性的实现来满足。

To avoid the confusion, we’ll refer to specifications that are not deterministic as **underdetermined**.

为了避免混淆，我们把非确定性的规格说明称为**欠定的**（underdetermined）。

This underdetermined `findOneOrMore,AnyIndex` spec is again satisfied by both `findFirst` and `findLast`, each resolving the underdeterminedness in its own (fully deterministic) way. A client of this spec can’t rely on which index will be returned if `val` appears more than once. The spec would be satisfied by a nondeterministic implementation, too — for example, one that tosses a coin to decide whether to start searching from the beginning or the end of the array. But in almost all cases we’ll encounter, underdeterminism in specifications offers a choice that is made by the implementor at implementation time. An underdetermined spec is typically implemented by a fully-deterministic implementation.

这份欠定的 `findOneOrMore,AnyIndex` 规格说明同样被 `findFirst` 和 `findLast` 满足，两者各自以自己的（完全确定性的）方式解决了欠定性。如果 `val` 出现多次，这份规格说明的客户端无法依赖具体返回哪个索引。一个非确定性的实现同样可以满足这份规格说明——例如抛硬币决定从头还是从尾开始搜索。但在几乎所有会遇到的情况下，规格说明中的欠定性给出的选择，都由实现者在实现时决定。欠定的规格说明通常由完全确定性的实现来实现。

#### 阅读练习

区分（Distinguished）

强与弱（Over/under）

## Declarative vs. operational specs（声明式与操作式规格说明）

For this dimension of comparison, there are two kinds of specifications. *Operational* specifications give a series of steps that the method performs; pseudocode descriptions are operational. *Declarative* specifications don’t give details of intermediate steps. Instead, they just give properties of the final outcome, and how it’s related to the initial state.

在这一维度上有两类规格说明。*操作式*规格说明给出方法执行的一系列步骤，伪代码描述就是操作式的。*声明式*规格说明不给出中间步骤的细节，只刻画最终结果的性质，以及它与初始状态的关系。

Almost always, declarative specifications are preferable. They’re usually shorter, easier to understand, and most importantly, they don’t inadvertently expose implementation details that a client may rely on (and then find no longer hold when the implementation is changed). For example, if we want to allow either implementation of `find`, we would *not* want to say in the spec that the method “goes down the array until it finds `val`,” since aside from being rather vague, this spec suggests that the search proceeds from lower to higher indices and that the lowest will be returned, which perhaps the specifier did not intend.

几乎在所有情况下，声明式规格说明都更可取。它们通常更短、更易于理解；最重要的是，不会不经意地暴露实现细节——客户端一旦依赖这些细节，实现一改，依赖就落空了。例如，如果我们想允许 `find` 的任一实现，就不该在规格说明里写方法「沿数组向下直到找到 `val`」：这种写法除了相当含糊之外，还暗示搜索从低索引走向高索引、返回的是最小索引，而设计规格说明的人未必是这个意思。

One reason programmers sometimes lapse into operational specifications is because they’re using the spec comment to explain the implementation for a maintainer. Don’t do that. When it’s necessary, use comments within the body of the method, not in the spec comment.

程序员有时会不自觉写成操作式规格说明，原因之一是想用规格说明注释向维护者解释实现。不要这样做。必要时，在方法体内写注释，而不是写在规格说明注释里。

For a given specification, there may be many ways to express it declaratively:

对同一个规格说明，可能有多种声明式的表述方式：

```java
static boolean startsWith(String str, String prefix)
```

- effects:

  returns true if and only if there exists String `suffix` such that `prefix` + `suffix` = `str`

  作用：当且仅当存在字符串 `suffix` 使得 `prefix` + `suffix` = `str` 时返回 true

```java
static boolean startsWith(String str, String prefix)
```

- effects:

  returns true if and only if there exists integer `i` such that `str.substring(0, i)` = `prefix`

  作用：当且仅当存在整数 `i` 使得 `str.substring(0, i)` = `prefix` 时返回 true

```java
static boolean startsWith(String str, String prefix)
```

- effects:

  returns true if and only if the first `prefix.length()` characters of `str` are the characters of `prefix`

  作用：当且仅当 `str` 的前 `prefix.length()` 个字符正是 `prefix` 的字符时返回 true

It’s up to us to choose the clearest specification for clients and maintainers of the code.

为代码的客户端和维护者选出最清晰的表述，是我们自己的责任。

Note that these `startsWith` specs have no preconditions, so we can omit *requires: nothing* for the sake of brevity.

注意，这些 `startsWith` 规格说明没有前置条件，所以为了简洁，我们省略了 *requires: nothing*（要求：无）。

#### 阅读练习

联合声明（Joint declaration）

## Stronger vs. weaker specs（更强与更弱的规格说明）

We discussed in the last reading ([*Specifications*](https://web.mit.edu/6.031/www/sp21/classes/06-specifications/#behavioral_equivalence)) how the presence of a spec allows you to replace one implementation with another safely, as long as both implementations satisfy the spec. But suppose you need to change not only the implementation but also the *specification itself*? Assume there are already clients that depend on the method’s current specification. How do you compare the behaviors of two specifications to decide whether it’s safe to replace the old spec with the new spec?

上一篇阅读（[*规格说明*](https://web.mit.edu/6.031/www/sp21/classes/06-specifications/#behavioral_equivalence)）讨论过：只要两个实现都满足同一份规格说明，就可以放心地用一个实现替换另一个。但如果要改的不只是实现，还有*规格说明本身*呢？假设已有客户端依赖方法当前的规格说明。如何比较两份规格说明的行为，才能判断用新规格说明替换旧的是否安全？

To answer that question, we compare the strength of the two specs. A specification S2 is *stronger* than a specification S1 if the set of implementations that satisfy S2 is a strict subset of those that match S1.

为了回答这个问题，我们比较两份规格说明的强度。如果满足规格说明 S2 的实现集合是满足 S1 的实现集合的严格子集，就说 S2 比 S1 *更强*。

This notion of stronger and weaker comes from predicate logic. A predicate P is stronger than a predicate Q (and Q is *weaker* than P) if the set of states that match P is a strict subset of those that match Q. Since a specification is a predicate over implementations, making a specification stronger means shrinking the set of implementations that satisfy it. It may help to think of “stronger” as more constrained, or tighter, while “weaker” is less constrained, looser.

强弱的概念来自谓词逻辑。如果匹配谓词 P 的状态集合是匹配 Q 的状态集合的严格子集，就说谓词 P 比 Q 强（Q 比 P *弱*）。规格说明就是关于实现的谓词，因此把规格说明变强，就是缩小满足它的实现集合。不妨把「更强」理解为约束更多、更紧，把「更弱」理解为约束更少、更松。

Note that it is also possible for predicates P and Q to be *incomparable* – neither stronger nor weaker – if neither is a subset of the other.

注意，两个谓词 P 和 Q 也可能*互不可比*（incomparable）：两者互不为子集，既不强于也不弱于对方。

To decide whether one specification is stronger or weaker than another, we compare the strengths of their preconditions and postconditions. A precondition is a predicate over the state of the input, so making a precondition stronger means shrinking the set of legal inputs. Similarly, a postcondition is a predicate over the state of the output, so a stronger postcondition shrinks the set of allowed outputs and effects.

要判断一份规格说明比另一份强还是弱，就要比较两者前置条件和后置条件的强弱。前置条件是关于输入状态的谓词，把前置条件变强，意味着合法输入的集合变小。同样，后置条件是关于输出状态的谓词，后置条件越强，允许的输出和作用就越少。

We can now state the rule:

现在可以给出这条规则：

> A specification S2 is stronger than or equal to a specification S1 if and only if
>
> - S2’s precondition is weaker than or equal to S1’s,
>   and
> - S2’s postcondition is stronger than or equal to S1’s, for the states that satisfy S1’s precondition.

> 当且仅当下列两条成立时，规格说明 S2 强于或等于规格说明 S1：
>
> - S2 的前置条件弱于或等于 S1 的前置条件；
> - 在满足 S1 前置条件的状态上，S2 的后置条件强于或等于 S1 的后置条件。

If this is the case, then an implementation that satisfies S2 can be used to satisfy S1 as well, and it’s safe to replace S1 with S2 in your program.

满足这两条时，满足 S2 的实现也可以用来满足 S1，在程序中用 S2 替换 S1 就是安全的。

This rule embodies several ideas. It tells you that you can always weaken the precondition, because placing fewer demands on a client will never upset them. And you can always strengthen the postcondition, which means making more promises to the client.

这条规则蕴含几个要点。前置条件永远可以放心地减弱：对客户端的要求更少，绝不会让客户端为难。后置条件永远可以放心地加强：也就是对客户端做出更多承诺。

For example, this spec for `find`:

例如，`find` 的这份规格说明：

```java
static int findExactlyOne(int[] a, int val)
```

- requires:

  `val` occurs **exactly once** in `a`

  要求：`val` 在 `a` 中**恰好出现一次**

- effects:

  returns index `i` such that `a[i]` = `val`

  作用：返回满足 `a[i]` = `val` 的索引 `i`

can be replaced with:

可以替换为：

```java
static int findOneOrMore,AnyIndex(int[] a, int val)
```

- requires:

  `val` occurs **at least once** in `a`

  要求：`val` 在 `a` 中**至少出现一次**

- effects:

  returns index `i` such that `a[i]` = `val`

  作用：返回满足 `a[i]` = `val` 的索引 `i`

which is stronger because it has a weaker precondition. This in turn can be replaced with:

它更强，因为前置条件更弱。这又可以替换为：

```java
static int findOneOrMore,FirstIndex(int[] a, int val)
```

- requires:

  `val` occurs **at least once** in `a`

  要求：`val` 在 `a` 中**至少出现一次**

- effects:

  returns **lowest** index `i` such that `a[i]` = `val`

  作用：返回满足 `a[i]` = `val` 的**最小**索引 `i`

which is stronger because it has a stronger postcondition.

它更强，因为后置条件更强。

What about this specification:

那这份规格说明呢：

```java
static int findCanBeMissing(int[] a, int val)
```

- requires:

  **nothing**

  要求：**无**

- effects:

  returns index `i` such that `a[i]` = `val`, **or -1 if no such `i`**

  作用：返回满足 `a[i]` = `val` 的索引 `i`，**若不存在这样的 `i` 则返回 -1**

Let’s compare to `findOneOrMore,FirstIndex`. Again the precondition is weaker, but for inputs that satisfy `findOneOrMore,FirstIndex`’s precondition, the postcondition is *also* weaker: the requirement for *lowest* index has been removed. Neither of these two specifications is stronger than the other: they are incomparable.

拿它和 `findOneOrMore,FirstIndex` 比较：前置条件同样更弱，但对满足 `findOneOrMore,FirstIndex` 前置条件的输入来说，后置条件*也*更弱了——*最小*索引的要求被去掉了。两份规格说明谁也不比谁强：它们不可比。

We’ll come back to `findCanBeMissing` in the exercises and compare it to our other specifications.

在练习中我们还会回到 `findCanBeMissing`，把它和其他规格说明比较。

## Diagramming specifications（图示规格说明）

Imagine (very abstractly) the space of all possible Java methods.

想象（非常抽象地）一个由所有可能的 Java 方法构成的空间。

Each point in this space represents a method implementation.

这个空间里的每个点代表一个方法实现。

First we’ll diagram `findFirst` and `findLast` defined [above](https://web.mit.edu/6.031/www/sp21/classes/07-designing-specs/#deterministic_vs_underdetermined_specs). Look back at the code and see that `findFirst` and `findLast` are *not specs*. They are implementations, with method bodies that implement their actual behavior. So we denote them as points in the space.

我们先画出[上文](https://web.mit.edu/6.031/www/sp21/classes/07-designing-specs/#deterministic_vs_underdetermined_specs)定义的 `findFirst` 和 `findLast`。回头看看代码：`findFirst` 和 `findLast` *不是规格说明*，它们是实现，方法体实现了实际的行为。所以我们把它们画成空间中的点。

![image-20231213205130793](images/image-20231213205130793.png)

A specification defines a *region* in the space of all possible implementations. A given implementation either behaves according to the spec, satisfying the precondition-implies-postcondition contract (it is inside the region), or it does not (outside the region).

一份规格说明在所有可能实现的空间中定义出一个*区域*。一个实现要么按照规格说明行事、满足「前置条件蕴含后置条件」的合同（在区域之内），要么不满足（在区域之外）。

Both `findFirst` and `findLast` satisfy `findOneOrMore,AnyIndex`, so they are inside the region defined by that spec.

`findFirst` 和 `findLast` 都满足 `findOneOrMore,AnyIndex`，所以都在这份规格说明定义的区域内。

![image-20231213205253399](images/image-20231213205253399.png)

We can imagine clients looking in on this space: the specification acts as a firewall.

可以想象客户端在一旁看着这个空间：规格说明充当防火墙。

- Implementors have the freedom to move around inside the spec, changing their code without fear of upsetting a client. This is crucial in order for the implementor to be able to improve the performance of their algorithm, the clarity of their code, or to change their approach when they discover a bug, etc.

  实现者可以在规格说明区域内自由移动，修改代码而不用担心打扰客户端。这一点至关重要：实现者由此才能改进算法性能、让代码更清晰，或在发现 bug 后改变做法，等等。

- Clients don’t know which implementation they will get. They must respect the spec, but also have the freedom to change how they’re using the implementation without fear that it will suddenly break.

  客户端不知道自己会得到哪个实现。他们必须遵守规格说明，但也可以自由改变使用实现的方式，不用担心代码突然坏掉。

How will similar specifications relate to one another? Suppose we start with specification S1 and use it to create a new specification S2.

相似的规格说明之间是什么关系？假设从规格说明 S1 出发，得到一份新的规格说明 S2。

If S2 is stronger than S1, how will these specs appear in our diagram?

如果 S2 强于 S1，两份规格说明在图中是什么样子？

- Let’s start by **strengthening the postcondition**. If S2’s postcondition is now stronger than S1’s postcondition, then S2 is the stronger specification.

  先看**加强后置条件**。如果 S2 的后置条件强于 S1 的后置条件，那么 S2 是更强的规格说明。

  Think about what strengthening the postcondition means for implementors: it means they have less freedom, the requirements on their output are stronger. Perhaps they previously satisfied `findOneOrMore,AnyIndex` by returning any index `i`, but now the spec demands the *lowest* index `i`. So there are now implementations *inside* `findOneOrMore,AnyIndex` but *outside* `findOneOrMore,FirstIndex`.

  想想加强后置条件对实现者意味着什么：自由变少了，对输出的要求更强了。也许他们过去靠返回任意索引 `i` 满足 `findOneOrMore,AnyIndex`，现在规格说明要求*最小*索引 `i`。于是现在有些实现*在* `findOneOrMore,AnyIndex` 之内，却在 `findOneOrMore,FirstIndex` 之外。

  Could there be implementations *inside* `findOneOrMore,FirstIndex` but *outside* `findOneOrMore,AnyIndex`? No. All of those implementations satisfy a stronger postcondition than what `findOneOrMore,AnyIndex` demands.

  会不会有实现*在* `findOneOrMore,FirstIndex` 之内、却在 `findOneOrMore,AnyIndex` 之外？不会。这些实现全都满足比 `findOneOrMore,AnyIndex` 要求更强的后置条件。

- Think through what happens if we **weaken the precondition**, which will again make S2 a stronger specification. Implementations will have to handle new inputs that were previously excluded by the spec. If they behaved badly on those inputs before, we wouldn’t have noticed, but now their bad behavior is exposed.

  再想想**减弱前置条件**会发生什么，这同样会让 S2 更强。实现必须处理以前被规格说明排除的新输入。这些输入过去表现糟糕也不会被发现，现在糟糕的行为就暴露出来了。

We see that when S2 is stronger than S1, it defines a *smaller* region in this diagram; a weaker specification defines a larger region.

可见 S2 强于 S1 时，它在图中定义的区域*更小*；更弱的规格说明定义的区域更大。

In our figure, since `findLast` iterates from the end of the array `arr`, it does not satisfy `findOneOrMore,FirstIndex` and is outside that region.

在我们的图中，`findLast` 从数组 `arr` 的末尾开始迭代，因此不满足 `findOneOrMore,FirstIndex`，在那个区域之外。

Another specification S3 that is neither stronger nor weaker than S1 might overlap (such that there exist implementations that satisfy only S1, only S3, and both S1 and S3) or might be disjoint. In both cases, S1 and S3 are incomparable.

另一份规格说明 S3，如果既不强于也不弱于 S1，则可能与 S1 重叠（即存在只满足 S1 的实现、只满足 S3 的实现、以及同时满足两者的实现），也可能毫不相交。无论哪种情况，S1 和 S3 都不可比。

![image-20231213210117043](images/image-20231213210117043.png)

#### 阅读练习

变得更强（Bulking up）

强度即真理（Strength is truth）

寻找 findExactlyOne（Finding findExactlyOne）

寻找 findCanBeMissing（Finding findCanBeMissing）

找到了（Found）

## Designing good specifications（设计好的规格说明）

What makes a good method? Designing a method means primarily writing a specification.

什么样的方法算是好方法？设计方法，主要就是写规格说明。

About the form of the specification: it should obviously be succinct, clear, and well-structured, so that it’s easy to read.

形式上，规格说明显然应当简洁、清晰、结构良好，易于阅读。

The content of the specification, however, is harder to prescribe. There are no infallible rules, but there are some useful guidelines.

但内容层面就难以一概而论了。没有万无一失的规则，只有一些有用的准则。

### The specification should be coherent（规格说明应当连贯）

A coherent spec makes sense to its clients as a single, complete unit. The spec shouldn’t have lots of different cases. Long argument lists, boolean flags that enable or disable behavior, and intricate logic, are all signs of trouble. Consider this specification:

连贯的规格说明对客户端来说是一个单一、完整的整体。规格说明不该有大量不同的情况。长长的参数列表、启用或关闭行为的布尔标志、复杂的逻辑，都是出问题的信号。考虑这份规格说明：

>static int sumFind(int[] a, int[] b, int val)
>
>- effects:
>
>  returns the sum of all indices in arrays `a` and `b` at which `val` appears

> 作用：返回数组 `a` 和 `b` 中 `val` 出现位置的所有索引之和

Is this a well-designed function? Probably not: it’s incoherent, since it does several things (finding in two arrays and summing the indexes) that are not really related. It would be better to split it into two separate functions, one that finds the indexes, and the other that sums them.

这是一个设计良好的函数吗？多半不是：它不连贯，因为它做了几件并不真正相关的事（在两个数组里查找，再对索引求和）。更好的做法是拆成两个独立的函数，一个负责查找索引，另一个负责求和。

Here’s another example, [the `countLongWords` method from *Code Review*](https://web.mit.edu/6.031/www/sp21/classes/04-code-review/#countLongWords):

再举一个例子，[代码评审（Code Review）中的 `countLongWords` 方法](https://web.mit.edu/6.031/www/sp21/classes/04-code-review/#countLongWords)：

```java
public static int LONG_WORD_LENGTH = 5;
public static String longestWord;

/**
 * Update longestWord to be the longest element of words, and print
 * the number of elements with length > LONG_WORD_LENGTH to the console.
 * @param text     text to search for long words
 */
public static void countLongWords(String text)
```

In addition to [terrible use of global variables](https://web.mit.edu/6.031/www/sp21/classes/04-code-review/#dont_use_global_variables), [printing instead of returning](https://web.mit.edu/6.031/www/sp21/classes/04-code-review/#methods_should_return_results_not_print_them), and [mentioning a local variable (`words`)](https://web.mit.edu/6.031/www/sp21/classes/06-specifications/#what_a_specification_may_talk_about), the specification is not coherent. It does two different things: counting words and finding the longest word. Separating those two responsibilities into two different methods will make them simpler (easy to understand) and more useful in other contexts (ready for change).

除了[糟糕地使用全局变量](https://web.mit.edu/6.031/www/sp21/classes/04-code-review/#dont_use_global_variables)、[打印而不是返回](https://web.mit.edu/6.031/www/sp21/classes/04-code-review/#methods_should_return_results_not_print_them)、[提到局部变量（`words`）](https://web.mit.edu/6.031/www/sp21/classes/06-specifications/#what_a_specification_may_talk_about)之外，这份规格说明也不连贯。它做了两件不同的事：统计单词数和找最长单词。把这两个职责拆到两个不同的方法里，各自会更简单（易于理解），在其他场景也更有用（易于变更）。

### The results of a call should be informative（调用的结果应当有信息量）

Consider the specification of a method that puts a value in a map, where keys are of some type `K` and values are of some type `V`:

考虑一个向映射中放入值的方法的规格说明，键的类型是 `K`，值的类型是 `V`：

```java
static V put(Map<K,V> map, K key, V val)
```

- requires:

  `val` may be `null`, and `map` may contain null values

  要求：`val` 可以是 `null`，`map` 也可以包含 null 值

- effects:

  inserts `(key, val)` into the mapping, overriding any existing mapping for `key`, and returns old value for `key`, unless none, in which case it returns `null`

  作用：把 `(key, val)` 插入映射，覆盖 `key` 已有的映射；返回 `key` 原来的值，若没有则返回 `null`

Note that the precondition explicitly permits null values, so the map can store `null`s. But the postcondition uses `null` as a special return value for a missing key. This means that if `null` is returned, you can’t tell whether the key was not bound previously, or whether it was in fact bound to `null`. This is not a very good design, because the return value is useless unless you know for sure that you didn’t insert `null`s.

注意，前置条件明确允许 null 值，所以这个 map 可以存储 `null`。但后置条件又把 `null` 用作键不存在时的特殊返回值。这意味着如果返回了 `null`，你分不清是这个键此前没有绑定过值，还是它恰好绑定到了 `null`。这个设计不太好：除非能确定没有插入过 `null`，否则返回值毫无用处。

### The specification should be strong enough（规格说明应当足够强）

Of course the spec should give clients a strong enough guarantee in the general case — it needs to satisfy their basic requirements. We must use extra care when specifying the special cases, to make sure they don’t undermine what would otherwise be a useful method.

当然，在一般情况下，规格说明要给客户端足够强的保证——它必须满足客户端的基本需求。描述特殊情况时则要格外小心，别让它们损害一个本会有用的方法。

For example, consider this spec:

例如，考虑这份规格说明：

```java
static void addAll(List<T> list1, List<T> list2)
```

- effects:

  appends the elements from `list2` to `list1` in order, unless it encounters a null element in `list2`, at which point it throws a `NullPointerException`

  作用：按顺序把 `list2` 的元素追加到 `list1`，一旦在 `list2` 中遇到 null 元素就抛出 `NullPointerException`

This spec is written in an inappropriately operational style, but let’s focus on a different problem. This spec is stronger than one that doesn’t mention null elements at all (because then nulls would be [implicitly disallowed](https://web.mit.edu/6.031/www/sp21/classes/06-specifications/#do_not_allow_null_references)). But it’s not strong enough to be useful to a client, because it allows an arbitrary amount of mutation to happen before the `NullPointerException` exception is thrown. If the exception is caught by the client, the client is left wondering which elements of `list2` actually made it to `list1`.

这份规格说明的写法是不合适的操作式风格，但我们先关注另一个问题。它比一份完全不提 null 元素的规格说明更强（因为不提就意味着 null [被隐含地禁止](https://web.mit.edu/6.031/www/sp21/classes/06-specifications/#do_not_allow_null_references)）。但对客户端来说，它还不够强、没什么用处：在抛出 `NullPointerException` 之前，它允许发生任意的修改。如果客户端捕获了这个异常，就没法知道 `list2` 的哪些元素真正进入了 `list1`。

We could improve the specification by strengthening it further, e.g.:

可以进一步把它加强来改进这份规格说明，例如：

```java
static void addAll(List<T> list1, List<T> list2)
```

- effects:

  appends the elements from `list2` to `list1` in order. If `list2` contains null elements, it throws a `NullPointerException` and no elements are appended to `list1`.

  作用：按顺序把 `list2` 的元素追加到 `list1`。如果 `list2` 包含 null 元素，就抛出 `NullPointerException`，且不向 `list1` 追加任何元素。

### The specification should also be weak enough（规格说明也应足够弱）

Consider this specification for a method that opens a file:

考虑这份打开文件的方法的规格说明：

```java
static File open(String filename)
```

- effects:

  opens a file named `filename`

  作用：打开名为 `filename` 的文件

This is a bad specification. It lacks important details: is the file opened for reading or writing? Does it already exist or is it created? And it’s too strong, since there’s no way it can guarantee to open a file. The process in which it runs may lack permission to open a file, or there might be some problem with the file system beyond the control of the program. Instead, the specification should say something much weaker: that it attempts to open a file, and if it succeeds, the file has certain properties.

这是一份糟糕的规格说明。它缺少重要细节：文件是以读还是以写的方式打开？文件已经存在还是新创建？而且它太强了：它根本不可能保证打开文件。运行它的进程可能没有打开文件的权限，文件系统也可能出程序无法控制的问题。规格说明应该写得弱得多：它尝试打开文件，如果成功，文件具有某些性质。

### The specification should use *abstract types* where possible（规格说明应尽可能使用*抽象类型*）

We saw early on in the [Java Collections section of *Basic Java*](https://web.mit.edu/6.031/www/sp21/classes/02-basic-java/#arraylists_and_linkedlists_creating_lists) that we can distinguish between more abstract notions like a `List` or `Set` and particular implementations like `ArrayList` or `HashSet`.

在[基础 Java（Basic Java）的 Java 集合一节](https://web.mit.edu/6.031/www/sp21/classes/02-basic-java/#arraylists_and_linkedlists_creating_lists)中我们早已看到，可以区分 `List`、`Set` 这类更抽象的概念和 `ArrayList`、`HashSet` 这类具体实现。

Writing our specification with *abstract types* gives more freedom to both the client and the implementor. In Java, this often means using an interface type, like `Map` or `Reader`, instead of specific implementation types like `HashMap` or `FileReader`. Consider this specification:

用*抽象类型*来写规格说明，给客户端和实现者都留出更多自由。在 Java 中，这通常意味着用接口类型（如 `Map`、`Reader`），而不用具体实现类型（如 `HashMap`、`FileReader`）。考虑这份规格说明：

```java
static ArrayList<T> reverse(ArrayList<T> list)
```

- effects:

  returns a new list which is the reversal of `list`, *i.e.* `newList[i]` = `list[n-i-1]` for all 0 ≤ `i` < `n`, where `n` = `list.size()`

  作用：返回一个新列表，元素是 `list` 的逆序，即对所有满足 0 ≤ `i` < `n` 的 `i` 都有 `newList[i]` = `list[n-i-1]`，其中 `n` = `list.size()`

This forces the client to pass in an `ArrayList`, and forces the implementor to return an `ArrayList`, even if there might be alternative `List` implementations that they would rather use. Since the behavior of the specification doesn’t depend on anything specific about `ArrayList`, it would be better to write this spec in terms of the more abstract `List`.

这迫使客户端必须传入 `ArrayList`，也迫使实现者必须返回 `ArrayList`，哪怕双方也许更愿意用别的 `List` 实现。既然这份规格说明的行为不依赖 `ArrayList` 的任何特殊之处，最好用更抽象的 `List` 来写它。

## Precondition or postcondition?（前置条件还是后置条件？）

Another design issue is whether to use a precondition, and if so, whether the method code should attempt to make sure the precondition has been met before proceeding. In fact, the most common use of preconditions is to demand a property precisely because it would be hard or expensive for the method to check it.

另一个设计问题是：要不要用前置条件？如果用了，方法代码是否应该在继续执行前设法确认前置条件已满足？实际上，前置条件最常见的用途，恰恰是要求某个方法自己检查起来困难或代价高昂的性质。

As mentioned above, a non-trivial precondition inconveniences clients, because they have to ensure that they don’t call the method in a bad state (that violates the precondition); if they do, there is no predictable way to recover from the error. So users of methods don’t like preconditions. That’s why the Java API classes, for example, tend to specify as a postcondition that they throw unchecked exceptions when arguments are inappropriate. This approach makes it easier to find the bug or incorrect assumption in the caller code that led to passing bad arguments. (Note that when the Java API docs state a requirement as if it were a precondition, but then also guarantee a particular error when the requirement is violated, that’s a postcondition, not a precondition.)

如前所述，非平凡的前置条件给客户端带来不便：他们必须确保不在坏状态下调用方法（即不违反前置条件）；一旦违反，也没有可预期的办法从错误中恢复。所以方法的用户不喜欢前置条件。正因如此，Java API 的类通常把它写成后置条件：当参数不合适时抛出未检查异常。这种做法更容易找出调用方代码中导致传入坏参数的 bug 或错误假设。（注意：Java API 文档有时先像前置条件一样陈述一条要求，接着又保证违反该要求时会发生特定错误——这其实是后置条件，不是前置条件。）

In general, it’s better to **fail fast**, as close as possible to the site of the bug, rather than let bad values propagate through a program far from their original cause. Even if, for example, `atan(y, x)` requires as a precondition that its input not be (0,0), it would still be helpful for it to check for that mistake and throw an exception with a clear error message, rather than returning a garbage value or a misleading exception.

一般而言，最好**快速失败**，尽可能靠近 bug 发生的地方，而不是让坏值传播到程序中远离根源的地方。例如，即使 `atan(y, x)` 的前置条件要求输入不是 (0,0)，它仍然值得检查这个错误并抛出一个带清晰错误信息的异常，而不是返回一个垃圾值或抛出误导性的异常。

Sometimes, it’s not feasible to check a condition without making a method unacceptably slow, and a precondition is often necessary in this case. If we wanted to implement the `find` method using binary search, we would have to require as a precondition that the array be sorted. Forcing the method to actually *check* that the array is sorted would defeat the entire purpose of the binary search: to obtain a result in logarithmic and not linear time.

有时，检查某个条件会让方法慢得无法接受，这种情况下前置条件往往是必要的。如果想用二分查找实现 `find`，就必须以前置条件要求数组已排序。强迫方法真的去*检查*数组是否有序，会毁掉二分查找的全部意义：以对数而非线性时间得到结果。

The decision of whether to use a precondition is an engineering judgment. The key factors are the cost of the check (in writing and executing code), and the scope of the method. If it’s only called locally in a class, the precondition can be discharged by carefully checking all the sites that call the method. But if the method is public, and used by other developers, it would be less wise to use a precondition. Instead, like the Java API classes, you should throw an exception as a postcondition.

是否使用前置条件是一种工程判断。关键因素是检查的代价（编写和执行代码的成本）和方法的适用范围。如果方法只在类内部局部调用，只要仔细检查所有调用点，就能确保前置条件成立。但如果方法是公开的、由其他开发者使用，用前置条件就欠妥。此时应当像 Java API 的类那样，以抛出异常作为后置条件。

## About access control（关于访问控制）

Read: **[Packages](http://docs.oracle.com/javase/tutorial/java/package/index.html)** (7 short pages) in the Java Tutorials.

阅读：Java 教程（Java Tutorials）中的 **[Packages（包）](http://docs.oracle.com/javase/tutorial/java/package/index.html)**（共 7 个短页面）。

Read: **[Controlling Access](http://docs.oracle.com/javase/tutorial/java/javaOO/accesscontrol.html)** (1 page) in the Java Tutorials.

阅读：Java 教程中的 **[Controlling Access（控制访问）](http://docs.oracle.com/javase/tutorial/java/javaOO/accesscontrol.html)**（共 1 页）。

Remember to complete this category in the Java Tutor:

记得在 Java Tutor 中完成这个类别：

![img](images/small-eclipse-window-17024670069391.png) 

**✓** Access（访问控制）1/1

 

 

We have been using *public* for almost all of our methods, without really thinking about it. The decision to make a method public or private is actually a decision about the contract of the class. Public methods are freely accessible to other parts of the program. Making a method public advertises it as a service that your class is willing to provide. If you make all your methods public — including helper methods that are really meant only for local use within the class — then other parts of the program may come to depend on them, which will make it harder for you to change the internal implementation of the class in the future. Your code won’t be as **ready for change**.

我们几乎给所有方法都用了 *public*，从没多想。把方法设为 public 还是 private，实际上是对类的合同做出的决定。public 方法可以被程序的其他部分自由访问。把方法设为 public，等于宣告它是类愿意提供的一项服务。如果所有方法都设为 public——包括那些其实只想在类内部使用的辅助方法——程序的其他部分就可能依赖它们，将来再想修改类的内部实现就更难了。代码就不那么**易于变更**了。

Making internal helper methods public will also add clutter to the visible interface your class offers. Keeping internal things *private* makes your class’s public interface smaller and more coherent (meaning that it does one thing and does it well). Your code will be **easier to understand**.

把内部辅助方法设为 public，还会让类的可见接口变得杂乱。把内部的东西保持 *private*，类的公共接口就更小、更连贯（也就是说只做一件事，并把它做好）。代码会更**易于理解**。

We will see even stronger reasons to use *private* in the next few classes, when we start to write classes with persistent internal state. Protecting this state will help keep the program **safe from bugs**.

接下来几节课开始编写带有持久内部状态的类时，我们还会看到使用 *private* 的更有力理由。保护好这些状态，有助于让程序**远离 bug**。

## About static vs. instance methods（关于静态方法与实例方法）

Read: **[the `static` keyword](http://www.codeguru.com/java/tij/tij0037.shtml#Heading79)** on CodeGuru.

阅读：CodeGuru 上的 **[the `static` keyword（`static` 关键字）](http://www.codeguru.com/java/tij/tij0037.shtml#Heading79)**。

We have also been using *static* for almost all of our methods, again without much discussion. *Static methods* are not associated with any particular instance of a class, while *instance* methods (declared without the `static` keyword) must be called on a particular object.

我们也几乎给所有方法都用了 *static*，同样没怎么讨论过。*静态方法*不与类的任何特定实例关联，而*实例方法*（声明时不带 `static` 关键字）必须在特定对象上调用。

Specifications for instance methods are written just the same way as specifications for static methods, but they will often refer to properties of the instance on which they were called.

实例方法的规格说明写法与静态方法完全相同，只是常常会引用调用时所针对实例的性质。

For example, by now we’re very familiar with this specification:

例如，这份规格说明我们已经很熟悉了：

```
static int find(int[] arr, int val)
```

- requires:

  `val` occurs in `arr`

  要求：`val` 在 `arr` 中出现

- effects:

  returns index `i` such that `arr[i]` = `val`

  作用：返回满足 `arr[i]` = `val` 的索引 `i`

Instead of using an `int[]`, what if we had a class `IntArray` designed for storing arrays of integers? The `IntArray` class might provide an instance method with the specification:

如果不使用 `int[]`，而是有一个专门存储整数数组的类 `IntArray` 呢？`IntArray` 类可能提供一个实例方法，规格说明如下：

```
int find(int val)
```

- requires:

  `val` occurs in **this array**

  要求：`val` 在**该数组**中出现

- effects:

  returns index `i` such that **the value at index `i` in this array** is `val`

  作用：返回索引 `i`，使得**该数组中索引 `i` 处的值**为 `val`

We’ll have much more to say about specifications for instance methods in future classes!

关于实例方法的规格说明，后续课程还有很多要讲！

#### 阅读练习

给我一个信号（Show me a sign）

这个看法可真怪（That’s an odd way of looking at it）

行为的怪癖（Behavioral oddities）

奇怪的文档（Odd doc）

## Summary（小结）

A specification acts as a crucial firewall between implementor and client — both between people (or the same person at different times) and between code. [As we saw last time](https://web.mit.edu/6.031/www/sp21/classes/06-specifications/#why_specifications), it makes separate development possible: the client is free to write code that uses a module without seeing its source code, and the implementor is free to write the implementation code without knowing how it will be used.

规格说明在实现者与客户端之间充当一道关键的防火墙——既隔开人与人（或同一个人的不同时期），也隔开代码与代码。[如上一篇所见](https://web.mit.edu/6.031/www/sp21/classes/06-specifications/#why_specifications)，它让独立开发成为可能：客户端可以自由编写使用模块的代码而无需看它的源代码，实现者也可以自由编写实现代码而无需知道它将如何被使用。

Declarative specifications are the most useful in practice. Preconditions (which weaken the specification) make life harder for the client, but applied judiciously they are a vital tool in the software designer’s repertoire, allowing the implementor to make necessary assumptions.

声明式规格说明在实践中最有用。前置条件会削弱规格说明，让客户端的日子更难过；但运用得当，它是软件设计者工具箱里的重要工具，让实现者能做出必要的假设。

As always, our goal is to design specifications that make our software:

一如既往，我们的目标是设计出让软件：

- **Safe from bugs**. Without specifications, even the tiniest change to any part of our program could be the tipped domino that knocks the whole thing over. Well-structured, coherent specifications minimize misunderstandings and maximize our ability to write correct code with the help of static checking, careful reasoning, testing, and code review.

  **远离 bug**。没有规格说明，程序任何一处哪怕最微小的改动，都可能像倒下的第一张多米诺骨牌，把整个程序带垮。结构良好、连贯的规格说明把误解降到最少，让我们能借助静态检查、仔细推理、测试和代码评审，最大限度地写出正确的代码。

- **Easy to understand**. A well-written declarative specification means the client doesn’t have to read or understand the code. You’ve probably never read the code for, say, [Python `dict.update`](https://hg.python.org/cpython/file/7ae156f07a90/Objects/dictobject.c#l1990), and doing so isn’t nearly as useful to the Python programmer as [reading the declarative spec](https://docs.python.org/3/library/stdtypes.html#dict.update).

  **易于理解**。一份写得好的声明式规格说明，意味着客户端不必阅读或理解代码。你可能从没读过 [Python `dict.update` 的代码](https://hg.python.org/cpython/file/7ae156f07a90/Objects/dictobject.c#l1990)，而读它对 Python 程序员的作用，远不如[读那份声明式规格说明](https://docs.python.org/3/library/stdtypes.html#dict.update)。

- **Ready for change**. An appropriately weak specification gives freedom to the implementor, and an appropriately strong specification gives freedom to the client. We can even change the specs themselves, without having to revisit every place they’re used, as long as we’re only strengthening them: weakening preconditions and strengthening postconditions.

  **易于变更**。恰当的弱规格说明给实现者自由，恰当的强规格说明给客户端自由。我们甚至可以改规格说明本身，而不必重新检查每一处使用——只要只在加强它们：减弱前置条件、加强后置条件。

## More practice（更多练习）

If you would like to get more practice with the concepts covered in this reading, you can visit the [question bank](https://qable.mit.edu:8001/practice.html#Designing Specs). The questions in this bank were written in previous semesters by students and staff, and are provided for review purposes only – doing them will not affect your classwork grades.

如果想对本篇阅读涵盖的概念做更多练习，可以访问[题库](https://qable.mit.edu:8001/practice.html#Designing Specs)。题目由往届学生和教师编写，仅供复习之用——做题不会影响你的课程成绩。

Collaboratively authored with contributions from: Saman Amarasinghe, Adam Chlipala, Srini Devadas, Michael Ernst, Max Goldman, John Guttag, Daniel Jackson, Rob Miller, Martin Rinard, and Armando Solar-Lezama. This work is licensed under [CC BY-SA 4.0](http://creativecommons.org/licenses/by-sa/4.0/).

协作撰写，贡献者：Saman Amarasinghe、Adam Chlipala、Srini Devadas、Michael Ernst、Max Goldman、John Guttag、Daniel Jackson、Rob Miller、Martin Rinard、Armando Solar-Lezama。本作品依 [CC BY-SA 4.0](http://creativecommons.org/licenses/by-sa/4.0/) 许可发布。

MIT EECS

  spring 2021 course site archive  |  latest site at [mit.edu/6.031](http://web.mit.edu/6.031/)  |  [accessibility](http://accessibility.mit.edu/)
