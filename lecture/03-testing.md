# Reading 3: Testing

> 原文：<https://web.mit.edu/6.031/www/sp21/classes/03-testing/>

> **阅读练习与 Java Tutor 练习须在课前一晚完成。**你必须在美东时间 2 月 21 日（星期日）22:00 之前完成本篇阅读中的练习。

#### Java Tutor 练习

继续在 Java 上取得进展，完成 Java Tutor 中的接下来三个类别：

![Eclipse 窗口](assets/03-testing/small-eclipse-window.png)

- ✓ Equality（相等）1/1
- ✓ Lists & Arrays（列表与数组）1/1
- ✓ Methods（方法）1/1

#### 6.031 中的软件

| 远离 bug | 易于理解 | 易于变更 |
| --- | --- | --- |
| 今天正确，在未知的将来也正确。 | 与未来的程序员（包括未来的你）清晰地沟通。 | 设计上能适应变更，无需重写。 |

#### 目标

在今天的课程之后，你应该：

- 理解测试的价值，并了解测试先行编程的过程；
- 能够从正确性、全面性和规模上评判一个测试套件；
- 能够通过划分输入空间并挑选好的测试用例，为一个方法设计测试套件；
- 能够通过测量代码覆盖率来评判一个测试套件；
- 理解黑盒测试与玻璃盒测试、单元测试与集成测试、自动化回归测试，并知道何时使用它们。

## 验证

测试是一个更一般化的过程的例子，这个过程称为**验证**（validation）。验证的目的是发现程序中的问题，从而增强你对程序正确性的信心。验证包括：

- 对程序进行**形式推理**，这通常称为 verification（**形式验证**）。形式验证会构造出程序正确性的形式化证明。手工完成形式验证非常繁琐，支持自动验证的工具也仍是一个活跃的研究领域。尽管如此，程序中一些小而关键的部分还是可以得到形式验证的，例如操作系统的调度器、虚拟机中的字节码解释器，或[操作系统中的文件系统](http://www.csail.mit.edu/crash_tolerant_data_storage)。
- **代码评审**。让别人仔细阅读你的代码，并对它进行非正式的推理，可能是发现 bug 的好办法。这很像请别人校对你写的文章。我们会在[另一篇阅读](https://web.mit.edu/6.031/www/sp21/classes/04-code-review/)中讨论代码评审。
- **测试**。在精心挑选的输入上运行程序，并检查结果。

即使有最好的验证，软件也很难达到完美的质量。下面列出一些典型的**残余缺陷率**（residual defect rate，即软件发布后遗留的 bug），单位是每 kloc（一千行源代码）：

- 1 - 10 个缺陷/kloc：典型的工业软件。
- 0.1 - 1 个缺陷/kloc：经过高质量验证的软件。Java 库或许能达到这个正确性水平。
- 0.01 - 0.1 个缺陷/kloc：最优秀的安全关键验证。NASA 和 Praxis 之类的公司可以达到这个水平。

对大型系统来说，这也许令人沮丧。例如，如果你发布了一百万行典型的工业级源代码（1 个缺陷/kloc），就意味着你漏掉了 1000 个 bug！

## 为什么软件测试是困难的

可惜，下面这些方法在软件领域效果都不佳。

**穷举测试**不可行。可能的测试用例空间通常大到无法穷举。想象一下穷举测试 32 位浮点乘法 `a*b`：测试用例有 2⁶⁴ 个！

**随意测试**（「随便试一下，看能不能用」）不太可能发现 bug，除非程序烂到随便选一个输入都更可能失败而不是成功。随意测试也无法增强我们对程序正确性的信心。

**随机测试或统计测试**在软件上效果不佳。其他工程学科可以测试小的随机样本（例如 1% 的出厂硬盘），进而推断整批产品的缺陷率。物理系统可以用许多技巧来加快时间，比如在 24 小时内开关冰箱 1000 次，以代替 10 年的使用。这些技巧能得出已知的失效率（比如硬盘的平均寿命），但它们假设缺陷空间是连续或均匀的。对物理制品来说，这个假设成立。

但对软件来说并非如此。软件的行为在可能的输入空间中是不连续、离散地变化的。系统可能在很大范围的输入上都运行良好，然后在某一个边界点上突然失效。[著名的奔腾除法 bug](http://www.willamette.edu/~mjaneba/pentprob.html) 大约每 90 亿次除法才出现 1 次。栈溢出、内存耗尽错误和数值溢出 bug 往往突然发生，而且每次都以同样的方式发生，而不是带有概率性的变化。这与物理系统不同：物理系统通常有看得见的证据表明系统正在接近失效点（比如桥上的裂缝），或者失效以概率方式分布在失效点附近（因此统计测试在到达失效点之前就能观察到一些失效）。

因此，必须仔细而系统化地选择测试用例。系统化测试的技术正是本篇阅读的核心主题。

#### 阅读练习

**大海捞针（Needle in a haystack）**

下面是一个有 bug 的方法：

```java
/**
 * @param bits an array of 32 true/false values
 * @return the Boolean AND of all values in the array
 */
boolean andAll(boolean[] bits) {
  boolean result = bits[0];
  for (int i = 1; i < 31; i++) {
    result = result && bits[i];
  }
  return result;
}
```

编写这个方法的 Louis Reasoner 认为它应该能工作，并在下面两个**随意挑选**的测试用例上试了试。每个测试用例的结果是什么？

`andAll([true, true, true, ..., true, true]) // 32 个 true 值`

- 正确地返回 true
- 正确地返回 false
- 错误地返回 true
- 错误地返回 false

`andAll([false, true, false, true, ..., false, true]) // 32 个值，false 与 true 交替`

- 正确地返回 true
- 正确地返回 false
- 错误地返回 true
- 错误地返回 false

Louis 很满意。但遗憾的是，他的代码里有一个**差一**（off-by-one）错误。哪个表达式有 bug？

- `bits[0]`
- `i = 1`
- `i < 31`
- `i++`

哪个数字最接近**穷举**测试这个函数所需的测试用例数量？

- 数十
- 数百
- 数千
- 数百万
- 数十亿
- 数万亿

若用**随机测试**（即从所有可能的输入中均匀随机地选一个输入来尝试）来发现这个差一错误，哪个最接近发现 bug 的概率？

- 1/32
- 1/2³¹
- 1/2³²
- 1/2⁶⁴

<details>
<summary>答案</summary>

（a）正确地返回 true。32 个值全为 true，正确的 AND 结果就是 true；有 bug 的代码只漏掉了 bits[31]（也是 true），返回的同样是 true，侥幸蒙对了。

（b）正确地返回 false。bits[0] 是 false，AND 一路下来仍是 false，漏掉的 bits[31]（true）并不影响结果，所以返回的 false 恰好也是正确答案。

（c）`i < 31`。循环只遍历到下标 30，漏掉了最后一个元素 bits[31]；条件应当写成 `i < 32`（或 `i <= 31`）。

（d）数十亿。输入是 32 个布尔值的数组，共 2³² ≈ 43 亿种组合，穷举需要数十亿个测试用例。

（e）1/2³²。这个 bug 只有在「前 31 个值全为 true 且 bits[31] 为 false」时才会改变结果，概率是 (1/2)³¹ × (1/2) = 1/2³²。

</details>

**真实的事故（A real crash）**

20 世纪 90 年代，为欧洲空间局（ESA）设计制造的阿丽亚娜 5 号（Ariane 5）运载火箭，在首次发射 37 秒后自毁。

原因是一个未被发现的控制软件 bug。阿丽亚娜 5 号的导航软件是从阿丽亚娜 4 号复用而来的，而后者是一枚较慢的火箭。当速度计算把一个 64 位浮点数（用 Java 的术语说是 `double`，尽管这个软件并非用 Java 编写）转换成 16 位有符号整数（`short`）时，这个小小的整数溢出了，并导致抛出异常。出于效率原因，异常处理器被禁用了，于是导航软件崩溃。失去导航的火箭也随之坠毁。这次失败的代价是 10 亿美元。

这个故事体现了哪些道理？

- 即使是高质量的安全关键软件，也可能残留 bug。
- 测试所有可能的输入是解决这个问题的最佳办法。
- 与许多物理工程系统不同，软件表现出不连续的行为。
- 静态类型检查本可以发现这个 bug。

<details>
<summary>答案</summary>

勾选第 1 项和第 3 项。复用自久经考验的阿丽亚娜 4 号的导航软件仍然带着残留 bug 爆炸了，说明再高质量的安全关键软件也会有漏网之鱼；软件在广泛输入范围内运行正常、却在速度超出旧火箭范围这一点上突然崩溃，正是「行为不连续」的体现。第 2 项错在穷举所有输入不可行（输入空间近乎无穷）；第 4 项错在这个 bug 是值溢出而非类型错误——从 `double` 到 `short` 的转换在类型上完全合法，静态类型检查管不了具体数值是否越界。

</details>

## 测试先行编程

在深入之前，我们需要先定义一些术语：

- **模块**（module）是软件系统的一部分，可以独立于系统其余部分进行设计、实现、测试和推理。本篇阅读将聚焦于函数形式的模块，用 Java 方法来表示。在后续的阅读中，我们会放宽视野，考虑更大的模块，比如一个包含多个相互作用方法的类。
- **规格说明**（specification，简称 spec）描述模块的行为。对函数来说，规格说明给出参数的类型及对参数的额外约束（例如 `sqrt` 的参数必须非负），还给出返回值的类型以及返回值与输入的关系。在 Java 代码中，规格说明由方法签名和其上方描述方法功能的注释组成。
- 模块有一个提供其行为的**实现**（implementation），以及使用该模块的**客户端**（client）。对函数来说，实现就是方法体，客户端是调用该方法的其他代码。模块的规格说明同时约束客户端和实现。几节课之后，我们会详细讨论规格说明、实现和客户端。
- **测试用例**（test case）是特定的一组输入，连同规格说明所要求的预期输出行为。
- **测试套件**（test suite）是针对某个模块的一组测试用例。

你已经在问题集 0 中见过并使用过这些概念。当时你得到了一些 Java 方法的规格说明，并被要求为每一个编写实现；你还得到了每个方法的一个测试套件，可以运行它来检查你的实现是否遵守规格说明。

事实证明，从零开始设计程序时，这是一个值得遵循的好模式。在**测试先行编程**（test-first programming）中，你甚至会在编写任何代码之前，先写规格说明和测试。单个函数的开发按以下顺序进行：

1. **规格说明**：为函数编写规格说明。
2. **测试**：编写检验规格说明的测试。
3. **实现**：编写实现。

一旦实现通过了你写的测试，工作就完成了。

测试先行编程最大的好处是远离 bug。不要把测试留到开发结束时，那时你手里已经堆了一大摞未经验证的代码。把测试留到最后只会让调试更漫长、更痛苦，因为 bug 可能藏在代码的任何地方。一边开发一边测试，体验要好得多。

#### 阅读练习

**测试先行编程**

在对某个方法进行测试先行编程时，你会在哪个阶段……

……第一次写下方法签名：

- 1. 规格说明
- 2. 测试
- 3. 实现

……写下方法的第一个 `return` 语句：

- 1. 规格说明
- 2. 测试
- 3. 实现

……写下模块的第一个客户端：

- 1. 规格说明
- 2. 测试
- 3. 实现

……第一次写下注释：

- 1. 规格说明
- 2. 测试
- 3. 实现

<details>
<summary>答案</summary>

（a）1. 规格说明。规格说明由方法签名加上方描述行为的注释构成，写签名正是在写规格说明。

（b）3. 实现。`return` 语句是方法体的一部分，属于实现阶段的工作。

（c）2. 测试。测试套件正是规格说明的第一个客户端——它按规格说明调用模块；测试先行编程让客户端先于实现出现。

（d）1. 规格说明。最先写下的注释就是方法上方描述其行为的注释，也就是规格说明本身。

</details>

## 系统化测试

我们要的不是穷举、随意或随机化的测试，而是**系统化**的测试。系统化测试（systematic testing）指有原则地选择测试用例，目标是设计出具备三个理想性质的测试套件：

- **正确**。正确的测试套件是规格说明的一个合法客户端，它毫无异议地接受规格说明的所有合法实现。这给了我们自由：可以改变模块的内部实现方式，而不必随之修改测试套件。
- **全面**。全面的测试套件能发现实现中真实存在的 bug——由程序员容易犯的错误引起的那类 bug。
- **小**。测试用例少的小测试套件写起来更快，规格说明演化时也更容易更新。小测试套件运行起来也更快。测试套件又小又快，你就能更频繁地运行测试。

按这些标准衡量：穷举测试很全面，但规模大到不可行；随意测试往往很小，但不全面；随机化测试只有付出规模巨大的代价，才能换来全面性。

设计一个既全面又小的测试套件，需要端正态度。平时写代码时，你的目标是让程序正常工作；而作为测试套件的设计者，你想的是**让它失败**。这个差别微妙而重要。优秀的测试者会故意捅一捅程序所有可能脆弱的地方，好让这些弱点得以消除。

需要摆出测试心态，这是支持测试先行编程的又一个论据。人们总是忍不住把已经写好的代码当成珍宝、当成易碎的蛋壳，只轻轻测一下，看着它跑通就满足。然而，要做到**全面**的测试，你必须下狠手。测试先行编程让你在写下任何代码之前，就先戴上测试的帽子、摆出这种毫不留情的视角。

#### 阅读练习

**正确性与全面性**

一个测试套件是**正确的**，如果：

- 在有 bug 的实现上运行时，它的所有测试用例都失败
- 在有 bug 的实现上运行时，有某个测试用例失败
- 在合法的实现上运行时，它的所有测试用例都通过
- 在合法的实现上运行时，有某个测试用例通过

测试套件 T₁ 比 T₂ 更**全面**，如果：

- T₁ 中测试用例的数量比 T₂ 中的多
- 在 T₁ 上至少挂掉一个测试的有 bug 实现，是在 T₂ 上至少挂掉一个测试的有 bug 实现的真超集
- 通过 T₁ 所有测试的合法实现，是通过 T₂ 所有测试的合法实现的真超集

空测试套件不含任何测试用例。假设规格说明不是平凡的，空测试套件是：

- 正确的
- 全面的
- 小的

<details>
<summary>答案</summary>

（a）只有「在合法的实现上运行时，它的所有测试用例都通过」。正确性的定义是：测试套件作为合法客户端，对规格说明的**每一个**合法实现都不提出异议。前两个选项说的是发现 bug 的能力，属于全面性，与正确性无关。

（b）只有第二个选项。全面性的本质是能抓住更多有 bug 的实现：T₁ 抓住的 bug 实现集合是 T₂ 抓住的真超集，才说明 T₁ 严格更全面。测试用例的多少本身不说明问题（空话连篇的大套件可能毫无鉴别力）；第三个选项谈的是对合法实现的接受度，属于正确性维度。

（c）正确、小。空套件对任何合法实现都不抱怨，所以是正确的；它不含任何用例，当然最小。但它抓不到任何 bug，所以不全面。

</details>

## 通过分区选择测试用例

创建一个好的测试套件，是一个既有挑战性、也很有意思的设计问题。我们想挑选一组测试用例：它足够小，便于编写和维护，运行也快；同时又足够全面，能找出程序里的 bug。

![partitioning a function's input space](assets/03-testing/partition.png)

为此，我们把输入空间划分成若干**子域**（subdomain），每个子域由一组输入构成。（「子域」这个名字源于它是**域**（domain）——数学函数的输入空间——的子集。）这些子域合在一起构成一个**分区**（partition）：一组互不相交的集合，完全覆盖输入空间，使每个输入恰好落在一个子域里。然后我们从每个子域各选一个测试用例，这就得到了测试套件。

子域背后的想法是：把输入空间分成一个个「相似输入」的集合，程序在这些输入上有相似的行为；然后每个集合只用一个代表。通过挑选彼此不相似的测试用例，并迫使测试去探索随机测试可能到达不了的输入空间区域，这种方法能最充分地利用有限的测试资源。

#### 示例：`abs()`

我们从 Java 库里一个简单的例子开始：[`Math`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/Math.html) 类中的整数 [`abs()`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/Math.html#abs(int)) 函数：

```java
/**
 * ...
 * @param a  the argument whose absolute value is to be determined
 * @return the absolute value of the argument.
 */
public static int abs(int a)
```

（这不是 `abs` 完整的规格说明，稍后我们还会回到它。不过作为开头已经够用了。）

从数学上看，这个方法是如下类型的函数：

**abs : int → int**

![partitioning-abs](assets/03-testing/abs-partition.png)

这个函数的输入空间是一维的，由 *a* 的所有可能取值构成。想一想绝对值函数的行为，我们可以先把输入空间划分成这两个子域：{ *a* | *a* ≥ 0 } 和 { *a* | *a* < 0 }。在第一个子域上，`abs` 应原样返回 *a*；在第二个子域上，`abs` 应返回其相反数。

为了紧凑地书写分区，我们省去每个集合描述中的 { *a* | … } 框架，只写一个谓词列表，如下：

```java
// partition: a >= 0; a < 0
```

为测试套件挑选测试用例时，我们从分区的每个子域中任取一个值 *a*，例如：

- *a* = 17，覆盖子域 *a* ≥ 0
- *a* = -3，覆盖子域 *a* < 0

#### 示例：`max()`

再看 Java 库中的另一个例子：同样位于 [`Math`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/Math.html) 类中的整数 [`max()`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/Math.html#max(int,int)) 函数。

```java
/**
 * ...
 * @param a  an argument
 * @param b  another argument
 * @return the larger of a and b.
 */
public static int max(int a, int b)
```

从数学上看，这个方法是接收两个参数的函数：

**max : int × int → int**

![partitioning-max](assets/03-testing/max-partition.png)

于是我们得到一个二维输入空间，由所有整数对 (*a*,*b*) 构成。现在来划分它。从规格说明看，选择子域 { (*a*,*b*) | *a* < *b* } 和 { (*a*,*b*) | *a* > *b* } 是合理的，因为规格说明在这两个子域上要求不同的行为。但不能到此为止，因为这些子域还不是输入空间的一个**分区**。分区必须完全覆盖可能输入的集合，所以还需要加上 { (*a*,*b*) | *a* = *b* }。紧凑写出来，分区是这样的：

```java
// partition: a < b; a > b; a = b
```

相应的测试套件可以是：

- (*a*,*b*) = (1, 2)，覆盖 *a* < *b*
- (*a*,*b*) = (10, -8)，覆盖 *a* > *b*
- (*a*,*b*) = (9, 9)，覆盖 *a* = *b*

#### 阅读练习

**平方根（Square root）**

假设你要为下面这个整数平方根函数划分输入空间：

```java
/**
 * @param x   must be nonnegative
 * @returns nearest int to the square root of x
 */
public static int sqrt(int x)
```

评估下列候选分区的质量。它们提出的子域是否互不相交、是否完整覆盖（从而构成一个分区）？它们是否正确——也就是每个子域都能被一个合法的测试用例覆盖？一个好的分区应当三项全部达标。

```java
// partition: x < 0; x >= 0
```

- 子域互不相交
- 子域完整覆盖
- 子域正确

```java
// partition: x is a perfect square; x is an integer > 0 but not a perfect square
```

- 子域互不相交
- 子域完整覆盖
- 子域正确

```java
// partition: x=0, x=1, x=7, x=16
```

- 子域互不相交
- 子域完整覆盖
- 子域正确

<details>
<summary>答案</summary>

（a）互不相交 ✓，完整覆盖 ✓，正确 ✗。{x < 0} 与 {x ≥ 0} 划清了界限、盖住了所有整数，但规格说明要求 x 非负，所以 {x < 0} 这个子域里没有任何合法输入，不可能用合法测试用例覆盖。

（b）互不相交 ✓，完整覆盖 ✗，正确 ✓。两个子域里的输入（完全平方数，以及大于 0 的非完全平方数）都满足前置条件，但所有负数输入不属于任何一个子域，输入空间没有被盖全。

（c）互不相交 ✓，完整覆盖 ✗，正确 ✓。四个单值子域彼此不重叠、各自都是合法输入，但除 0、1、7、16 之外的输入全部遗漏，谈不上完整覆盖。

</details>

**所有公约数中最大的那个（The greatest of all common divisors）**

再考虑下面这个规格说明：

```java
/**
 * @param x an integer
 * @param y an integer, where x and y are not both 0
 * @return the greatest common divisor of x and y
 */
public static int gcd(int x, int y);
```

评估下列 `gcd` 的候选分区。

```java
// partition: x and y are not both 0
```

- 子域互不相交
- 子域完整覆盖
- 子域正确

```java
// partition: x is divisible by y; y is divisible by x; x and y are relatively prime
```

- 子域互不相交
- 子域完整覆盖
- 子域正确

<details>
<summary>答案</summary>

（a）互不相交 ✓，完整覆盖 ✗，正确 ✓。只有一个子域谈不上重叠；子域内也确实有合法输入。但分区必须覆盖**所有可能的输入**，而 (x, y) = (0, 0) 虽然违反前置条件、仍是可能的输入，却被排除在子域之外。

（b）互不相交 ✗，完整覆盖 ✗，正确 ✓。三个子域会互相重叠：例如 x = y = 3 同时满足「x 被 y 整除」和「y 被 x 整除」，x = y = 1 甚至三项全占。同时也有输入谁都不沾边：例如 (x, y) = (6, 4)，6 不被 4 整除、4 不被 6 整除、二者也非互素。不过三个子域各自都有合法输入（如 (4, 2)、(2, 4)、(2, 3)），所以「正确」一项达标。

</details>

### 在分区中纳入边界

bug 经常出现在子域之间的**边界**（boundary）处。例如：

- 0 是正数与负数之间的边界
- 数值类型的最大值和最小值，例如 `int` 或 `double`
- 集合类型的「空」：空字符串、空列表、空集合
- 序列的第一个和最后一个元素，例如字符串或列表

为什么 bug 常常发生在边界处？一个原因是程序员经常犯**差一错误**（off-by-one mistake），比如把 `<` 写成 `<=`，或者把计数器初始化成 0 而不是 1。另一个原因是，有些边界在代码中可能需要按特殊情况处理。还有一个原因是，边界可能是代码行为发生不连续的地方。例如，当 `int` 变量增长超过最大正值时，它会突然变成负数。

事实证明，Java 的 [`abs()`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/Math.html#abs(int)) 函数在其中某个边界上的行为非常出人意料，规格说明对此有如下描述：

```java
/**
 * ...
 * Note that if the argument is equal to the value of Integer.MIN_VALUE, 
 * the most negative representable int value, the result is that same value, 
 * which is negative.
 * ...
 */
```

也就是说，`abs` 有可能返回负整数！这是[二进制补码表示](https://en.wikipedia.org/wiki/Two%27s_complement#Most_negative_number)的一个特性。理解它有一个简单的办法：[`Integer.MIN_VALUE`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/Integer.html#MIN_VALUE) 是 -2³¹，而 [`Integer.MAX_VALUE`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/Integer.html#MAX_VALUE) 是 2³¹-1，于是 `Integer.MIN_VALUE` 取相反数刚好超出 `int` 的范围。我们当然应当把这些边界值纳入测试。

我们把边界作为只含单个元素的子域纳入分区，这样测试套件就必然会把该边界值选作测试用例。对 `abs` 来说，我们为每个相关的边界添加子域：

- *a* = 0，因为 `abs` 在正数和负数上的行为不同
- *a* = `Integer.MIN_VALUE`（可能的最小 `int` 值），因为规格说明在那里点名了不同寻常的行为
- *a* = `Integer.MAX_VALUE`（最大的正 `int` 值），出于对称与完整

原来的两个子域随之收窄，把边界值排除在外：{ *a* | 0 < *a* < `Integer.MAX_VALUE` } 和 { *a* | `Integer.MIN_VALUE` < *a* < 0 }。

现在这才是 `abs` 输入空间的一个分区：五个子域互不相交，并且完全覆盖了输入空间。一种紧凑写法如下：

```java
// partition:
//     a = Integer.MIN_VALUE
//     Integer.MIN_VALUE < a < 0
//     a = 0
//     0 < a < Integer.MAX_VALUE
//     a = Integer.MAX_VALUE
```

于是测试套件可以是：

- *a* = 0
- *a* = `Integer.MIN_VALUE`
- *a* = `Integer.MAX_VALUE`
- *a* = 17，覆盖子域 0 < *a* < `Integer.MAX_VALUE`
- *a* = -3，覆盖子域 `Integer.MIN_VALUE` < *a* < 0

#### 阅读练习

**边界（Boundaries）**

对于这个函数：

```java
/**
 * @param winsAndLosses  a string of length at most 5 consisting of 'W' or 'L' characters
 * @return the fraction of characters in winsAndLosses that are 'W'
 */
double winLossRatio(String winsAndLosses);
```

下列哪些是适合用来测试这个函数的边界值？

- `""`
- `"LLLLL"`
- `"WLW"`
- `"WWWWW"`
- `"xxxxx"`

<details>
<summary>答案</summary>

选 `""`、`"LLLLL"`、`"WWWWW"`。`""` 是空字符串——「空」是集合类型的经典边界（此时分母为 0，行为很可能特殊）；`"LLLLL"` 和 `"WWWWW"` 的长度达到上限 5，处在「合法长度」与「非法长度」的边界上，同时分别对应 W 占比为 0 和 1 这两个输出极端。`"WLW"` 长度居中、字符混杂，是典型的内部取值，不是边界；`"xxxxx"` 含非法字符（规格说明只允许 'W' 或 'L'），根本不是合法测试用例。

</details>

#### 示例：`BigInteger.multiply()`

来看一个稍微复杂些的例子。[`BigInteger`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/math/BigInteger.html) 是 Java 库内置的一个类，能表示任意大小的整数，不像原始类型 `int` 和 `long` 那样只有有限的范围。`BigInteger` 有一个 [`multiply`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/math/BigInteger.html#multiply(java.math.BigInteger)) 方法，把两个 `BigInteger` 值相乘：

```java
/**
 * @param val another BigInteger
 * @return a BigInteger whose value is (this * val).
 */
public BigInteger multiply(BigInteger val)
```

例如，可以像这样使用它：

```java
BigInteger a = new BigInteger("9500000000"); // 95 亿
BigInteger b = new BigInteger("2");
BigInteger ab = a.multiply(b); // 结果应为 190 亿
```

这个例子说明：虽然方法声明中只显式出现一个参数，`multiply` 实际上是**两个**参数的函数——一个是你调用方法时所用的对象（上例中的 `a`），另一个是你在圆括号里传入的参数（上例中的 `b`）。在 Python 中，接收方法调用的对象会在方法声明里显式写成名为 `self` 的参数；在 Java 中，参数里不提接收对象，它的名字是 `this` 而不是 `self`。

因此应当把 `multiply` 看成接收两个输入的函数：两个输入的类型都是 `BigInteger`，产生一个 `BigInteger` 类型的输出：

**multiply : BigInteger × BigInteger → BigInteger**

我们又一次得到二维输入空间，由所有整数对 (*a*,*b*) 构成。想一想乘法的符号规则，可以从这些子域入手：

- *a* 和 *b* 都是正数
- *a* 和 *b* 都是负数
- *a* 是正数，*b* 是负数
- *a* 是负数，*b* 是正数

还有一些乘法的边界值值得检查：

- *a* 或 *b* 为 0，因为结果恒为 0
- *a* 或 *b* 为 1，即乘法的单位元

最后，既然 `BigInteger` 的目的就是表示任意大的整数，我们就务必尝试非常大的整数——至少要比最大的 `long` 还大，后者约为 2⁶³，是一个 19 位的十进制整数。

- *a* 或 *b* 的绝对值较小或较大（即小到能用 `long` 值表示，或大到 `long` 装不下）

![partitioning multiply()](assets/03-testing/multiply-partition.png)

把这些观察汇总成 (*a*,*b*) 整个空间的一个分区。我们独立地从下列取值中选 *a* 和 *b*：

- 0
- 1
- 小正整数（≤ `Long.MAX_VALUE` 且 > 1）
- 小负整数（≥ `Long.MIN_VALUE` 且 < 0）
- 大正整数（> `Long.MAX_VALUE`）
- 大负整数（< `Long.MIN_VALUE`）

这样会得到 6 × 6 = 36 个子域，划分整数对的空间。

要从这个分区得到测试套件，我们从网格的每个方格里任取一对 (*a*,*b*)，例如：

- (*a*,*b*) = (0, 0)，覆盖 (0, 0)
- (*a*,*b*) = (0, 1)，覆盖 (0, 1)
- (*a*,*b*) = (0, 8392)，覆盖 (0, 小正整数)
- (*a*,*b*) = (0, -7)，覆盖 (0, 小负整数)
- ……
- (*a*,*b*) = (-10⁶⁰, -10⁸¹⁰)，覆盖 (大负数, 大负数)

右图展示了二维 (*a*,*b*) 空间如何被这个分区划分，图中的点就是我们可能选来完全覆盖该分区的测试用例。

### 使用多个分区

到目前为止的例子都只在整个输入空间上使用一个分区——一组互不相交的子域。对多参数的函数来说，这样做代价可能很高。每个参数都可能有值得关注的行为变化和若干边界值，如果把各参数的行为作**笛卡尔积**（Cartesian product）来构成输入空间的单一分区，测试套件的规模就会发生组合爆炸。`multiply` 已经让我们领教过这一点：笛卡尔积分区有 6 × 6 = 36 个子域，需要 36 个测试用例来覆盖。对有 *n* 个参数的函数，笛卡尔积方法产生的测试套件规模是 *n* 的指数级，很快就无法人工编写。

![partitioning multiply() with separate a and b partitions](assets/03-testing/multiply-a-b-partition.png)

另一种做法，是把输入 *a* 和 *b* 的特征当作输入空间的两个独立分区。一个分区只考虑 *a* 的值：

- 满足 *a* = 0、1、小正数、小负数、大正数、大负数的 (*a*,*b*)

另一个分区只考虑 *b* 的值：

- 满足 *b* = 0、1、小正数、小负数、大正数、大负数的 (*a*,*b*)

右图展示了这两个分区。每个输入对 (*a*,*b*) 在每个分区中恰好属于一个子域。

这两个分区可以紧凑地写成：

```java
// partition on a:
//   a = 0
//   a = 1
//   a is small integer > 1
//   a is small integer < 0
//   a is large positive integer
//   a is large negative integer
//      (where "small" fits in long, and "large" doesn't)
// partition on b:
//   b = 0
//   b = 1
//   b is small integer > 1
//   b is small integer < 0
//   b is large positive integer
//   b is large negative integer
```

我们仍然希望每个子域都有测试用例覆盖，但现在一个测试用例可以覆盖来自不同分区的多个子域，测试套件因此更高效。如右图所示，只需 6 个测试用例就能完全覆盖这两个分区。

![partitioning multiply() on the signs of a and b](assets/03-testing/multiply-sign-partition.png)

独立地划分 *a* 和 *b* 有一个风险：你可能不再测试它们之间的相互作用。比如乘法的符号处理是潜在的 bug 来源，而结果的符号同时取决于 *a* 和 *b* 的符号。为此可以再加一个分区来捕捉这种交互：

```java
// partition on signs of a and b:
//    a and b are both positive
//    a and b are both negative
//    a positive and b negative
//    a negative and b positive
//    one or both are 0
```

现在有了三个分区，分别有 6 个、6 个和 5 个子域，但覆盖它们并不需要 6 × 6 × 5 个测试用例的笛卡尔积。一个由 6 个精心挑选的测试用例组成的套件，就能覆盖所有三个分区的子域。

随着对规格说明思考得越来越深、观察到更多可能引发 bug 的行为变化，我们可以继续以这种方式添加分区。只要精心挑选测试用例，新增的分区应当只需补充很少（甚至不需要）额外的测试用例。

有时我们也会对多个分区使用笛卡尔积方法，以得到更全面的测试套件。但即便如此，笛卡尔积也可能比预期的小。当来自不同分区的子域互斥时，笛卡尔积就不会为这种特定的子域组合生成子域。下面的一个练习会展示这种例子。

不过，作为测试先行编程的起点，一个覆盖了若干精心挑选分区之全部子域的小测试套件，已经在规模与全面性之间取得了很好的平衡。之后，套件还可以随玻璃盒测试、代码覆盖率测量和回归测试进一步扩充，这些内容将在本篇阅读的后文出现。

#### 阅读练习

**一个分区 vs. 多个分区**

回顾上面这个关于 *a* 的分区：

```java
// partition on a:
//   a = 0
//   a = 1
//   a is small integer > 1
//   a is small integer < 0
//   a is large positive integer
//   a is large negative integer
//      (where "small" fits in long, and "large" doesn't)
```

这个分区实际上混合了几个不同的关注点：*a* 的符号、*a* 的绝对值（小或大），以及边界值 0 和 1。

我们可以改为把这些关注点当作相互独立的分区。从下面的选项中选出一个子集，使它们都是合法的分区，并且合起来涵盖同样的关注点：

- `partition on a: 0, 1`
- `partition on a: 0`
- `partition on a: 1`
- `partition on a: 0, positive, negative`
- `partition on a: positive, negative`
- `partition on a: 1, !=1`
- `partition on a: small (fits in long), large (doesn't fit in long)`

<details>
<summary>答案</summary>

选后三项：`0, positive, negative`、`1, !=1`、`small, large`。三者都是合法分区：{0}/{正}/{负} 盖住了所有取值并顺带覆盖边界 0；{1}/{≠1} 同样完整覆盖并覆盖边界 1；{小}/{大} 按「能否装进 long」一分为二，也完整覆盖。三者合起来恰好还原了原分区混合的三个关注点。其余选项都不完整：`0, 1`、`0`、`1` 各自只列出单点，漏掉其余所有取值；`positive, negative` 则漏掉了 0。

</details>

**覆盖每个子域 vs. 覆盖笛卡尔积**

再看上面这个关于 `a` 的分区：

```java
// partition on a:
//   a = 0
//   a = 1
//   a is small integer > 1
//   a is small integer < 0
//   a is large positive integer
//   a is large negative integer
//      (where "small" fits in long, and "large" doesn't)
```

这个分区有 6 个子域，因此 6 个不同的 `a` 值就能覆盖它——每个子域选一个。

假设我们改用下面这三个关于 `a` 的分区：

```java
// partition on a: 0, positive, negative
// partition on a: 1, !=1
// partition on a: small (fits in long), large (doesn't fit in long)
```

如果只想覆盖这三个分区的每个子域，需要多少个不同的 `a` 值？

如果想要覆盖这三个分区的笛卡尔积，需要多少个不同的 `a` 值？

<details>
<summary>答案</summary>

（a）3 个。0 和 1 各自只能覆盖自己的单值子域，必须单独出现；再取一个绝对值很大的负数（如 -10¹⁰⁰），它同时覆盖「负数」「≠1」「大」三个子域。三个值合起来：0（0、≠1、小）、1（1、正、小）、大负数（负、≠1、大），7 个子域全部覆盖。

（b）6 个。名义上是 3 × 2 × 2 = 12 种组合，但其中 6 种是空组合：0 不等于 1（组合 (0,1,*) 为空）；0 装得进 long（组合 (0,≠1,大) 为空）；1 也装得进 long（组合 (正,1,大) 为空）；负数不等于 1（组合 (负,1,*) 为空）。剩下的非空组合是 (0,≠1,小)、(正,1,小)、(正,≠1,小)、(正,≠1,大)、(负,≠1,小)、(负,≠1,大)，共 6 种——这正是「互斥的子域组合会让笛卡尔积变小」的实例。

</details>

**用输出表达的分区（Partitions expressed on outputs）**

有时从函数的**输出**入手来考虑和书写输入空间分区会很方便，因为行为的变化在输出上可能更明显。例如：

```java
// partition on a.multiply(b): 0, positive, negative
```

它是下面这个三子域分区的简写：

 { (*a*,*b*) | `a.multiply(b)` = 0 }  
 { (*a*,*b*) | `a.multiply(b)` > 0 }  
 { (*a*,*b*) | `a.multiply(b)` < 0 }

用这种写法，覆盖下面三个分区需要多少个测试用例？

```java
// partition on a: 0, positive, negative
// partition on b: 0, positive, negative
// partition on a.multiply(b): 0, positive, negative
```

覆盖下面两个分区需要多少个测试用例？

```java
// partition on value of abs(x): same as x, different from x
// partition on sign of abs(x): 0, positive, negative
```

注意第二个分区是正确的，因为正如上文（「在分区中纳入边界」一节）所说，`Math.abs(x)` 确实可能返回负整数。

<details>
<summary>答案</summary>

（a）4 个。三个分区共有 9 个子域，一个测试用例恰好能同时覆盖 a 的符号、b 的符号和乘积的符号各一个子域。取 (0,0)（a=0、b=0、积=0）、(正,正)（a>0、b>0、积>0）、(负,正)（a<0、b>0、积<0）、(正,负)（a>0、b<0、积<0），9 个子域全部覆盖。3 个不够：积为 0 的用例必须让 a 或 b 为 0，若取 (0,0)，剩下两个用例既要盖住 a 的正负、又要盖住 b 的正负，就只能同取异号或同取同号，总有一个「积的符号」子域覆盖不到。

（b）3 个。5 个子域分别是：{abs(x)=x}（即 x ≥ 0）、{abs(x)≠x}（即 x < 0）、{abs(x)=0}（即 x=0）、{abs(x)>0}（x ≠ 0 且 ≠ `Integer.MIN_VALUE`）、{abs(x)<0}（x = `Integer.MIN_VALUE`）。取 x=0（同、零）、x=3（同、正）、x=`Integer.MIN_VALUE`（异、负）即可全覆盖。只用 2 个不够：x=0 与 x=`Integer.MIN_VALUE` 都是无可替代的必选值，而它们都盖不住 {abs(x)>0}。

</details>

**分区（Partitioning）**

考虑下面的规格说明：

```java
/**
 * Reverses the end of a string.
 *
 *                          012345                     012345
 * For example: reverseEnd("Hello, world", 5) returns "Hellodlrow ,"
 *                               <----->                    <----->
 *
 * With start == 0, reverses the entire text.
 * With start == text.length(), reverses nothing.
 *
 * @param text    string that will have its end reversed
 * @param start   the index at which the remainder of the input is reversed,
 *                requires 0 <= start <= text.length()
 * @return input text with the substring from start to the end of the string reversed
 */
public static String reverseEnd(String text, int start)
```

对 `start` 参数而言，下面哪些是合理的分区？

- `start = 0; start = 5; start = 100`
- `start < 0; start = 0; start > 0`
- `start = 0; 0 < start < text.length(); start = text.length()`
- `start < text.length(); start = text.length(); start > text.length()`

对 `text` 参数而言，下面哪些是合理的分区？

- text 含一些字母；text 不含字母但含一些数字；text 既不含字母也不含数字
- `text.length() = 0; text.length() > 0`
- text.length() = 0; text.length()-start 为奇数; text.length()-start 为偶数（> 0）
- text 是长度从 0 到 100 的所有可能的字符串
- text 是 `""` 或 `"Hello, world"`
- 某个测试用例中的 text 应为空字符串

<details>
<summary>答案</summary>

（a）只有第三个。它完整覆盖合法输入且贴合规格说明点明的边界：start = 0（整个反转）、内部值、start = text.length()（什么都不反转）。第一个只列出三个孤立取值（100 还可能非法），谈不上覆盖；第二个把 start < 0 和 start > text.length() 这些非法输入也划了进来；第四个同样包含非法的 start > text.length()。

（b）选第二、三个。`text.length() = 0; text.length() > 0` 抓住「空」这个经典边界；`text.length() = 0; text.length()-start 为奇数; 为偶数 (> 0)` 在空串之外还区分被反转部分的奇偶长度——奇数长度的反转会有一个原地不动的中间字符，行为与偶数情形不同，很可能藏着 bug。第一个「字母/数字」的划分与反转行为毫无关系；第四个是穷举而非分区；第五个只是两个具体取值，覆盖不了输入空间；第六个根本不是分区，只是一条选测试用例的建议。

</details>

## 使用 JUnit 进行自动化单元测试

经过充分测试的程序，会为其包含的每一个模块都配有测试。在可能的情况下单独测试某个模块，这样的测试称为**单元测试**（unit test）。

[JUnit](http://junit.org/junit5/) 是一个被广泛采用的 Java 单元测试库，我们在 6.031 中会大量使用它。JUnit 单元测试写成一个方法，方法前面带有 `@Test` 注解。单元测试方法通常包含一个或多个对被测模块的调用，然后用 `assertEquals`、`assertTrue`、`assertFalse` 这样的断言方法检查结果。

例如，我们为上面的 `max` 挑选的测试，用 JUnit 实现出来可能是这样：

```java
public class MaxTest {
  ...

  @Test
  public void testALessThanB() {
      assertEquals(2, Math.max(1, 2));
  }

  @Test
  public void testBothEqual() {
      assertEquals(9, Math.max(9, 9));
  }

  @Test
  public void testAGreaterThanB() {
      assertEquals(10, Math.max(10, -9));
  }
}
```

注意 `assertEquals` 参数的顺序很重要。第一个参数应当是**期望**结果，通常是测试想看到的常量；第二个参数是**实际**结果，即代码实际算出的东西。如果把两者调换，测试失败时 JUnit 给出的错误信息就会令人困惑。[所有比较值的 JUnit 断言](https://junit.org/junit5/docs/current/api/org.junit.jupiter.api/org/junit/jupiter/api/Assertions.html#method.summary)始终遵循这一顺序：期望在前，实际在后。断言还可以把一个可选的消息字符串作为最后一个参数，用它可以让你把测试失败说得更清楚。

如果测试方法中的某个断言失败，该方法立即返回，JUnit 会为该测试记录一次失败。一个测试类可以包含任意多个 `@Test` 方法，用 JUnit 运行测试类时，这些方法各自独立运行。即使某个测试方法失败了，其余方法照样运行。

#### 阅读练习

**assertEquals**

补全空缺，完成这个针对 `Math.abs()` 的 JUnit 测试用例：

```java
public class AbsTest {
    @Test
    public void test() {
      int result = Math.abs(-3);
      ____________________
    }
}
```

<details>
<summary>答案</summary>

`assertEquals(3, result);`——期望值 3 在前，实际值 `result` 在后。

</details>

**assertTrue**

考虑下面这个 JUnit 测试，它想测的是一个从输入集合中随机取数的 `pickRandomly()` 方法：

```java
@Test
public void testDrawFromSet() {
  Set<Integer> set = Set.of(293, 384, 10, 5, -3, 99);
  int result = pickRandomly(set);
  ASSERTION HERE
}
```

放在代码中 ASSERTION HERE 的位置上，哪个断言既正确、又对调试有帮助？

- `assertEquals(-3, result);`
- `assertTrue(set.contains(result));`
- `assertTrue(set.contains(result), "expected result to be from " + set + " but actually was " + result);`

<details>
<summary>答案</summary>

第三个。`pickRandomly` 从集合中随机取数，结果可能是集合里任何一个元素，所以第一个断言把结果硬定为 -3 是错的。第二个断言虽然正确，但失败时只会报告「期望 true」，信息量太少。第三个同样正确，还附带一条包含集合内容和实际结果的失败消息，能直接告诉你错在哪里，对调试真正有用。

</details>

## 记录你的测试策略

把你创建测试套件所用的测试策略写下来，是个好习惯：包括各个分区、它们的子域，以及每个测试用例被选来覆盖哪些子域。把策略写下来，读者就能清楚地看到你的测试套件有多全面。

把分区和子域记录在 JUnit 测试类顶部的注释里。例如，要记录我们测试 `max` 的策略，可以在 `MaxTest.java` 中这样写：

```java
public class MaxTest {
  /*
   * Testing strategy
   *
   * partition:
   *    a < b
   *    a > b
   *    a = b
   */
```

每个测试用例的上方都应有一条注释，说明它覆盖了哪个（哪些）子域，例如：

```java
  // covers a < b
  @Test
  public void testALessThanB() {
      assertEquals(2, Math.max(1, 2));
  }
```

大多数测试套件会有不止一个分区，大多数测试用例也会覆盖不止一个子域。例如，下面是为 `multiply` 设计的策略，用了七个分区：

```java
public class Multiply {
  /*
   * Testing strategy
   *
   * cover the cartesian product of these partitions:
   *   partition on a: positive, negative, 0
   *   partition on b: positive, negative, 0
   *   partition on a: 1, !=1
   *   partition on b: 1, !=1
   *   partition on a: small (fits in a long value), or large (doesn't fit)
   *   partition on b: small, large
   * 
   * cover the subdomains of these partitions:
   *   partition on signs of a and b:
   *      both positive
   *      both negative
   *      different signs
   *      one or both are 0
   */
```

然后每个测试用例都有一条注释，标明它是被选来覆盖哪些子域的，例如：

```java
  // covers a is positive, b is negative, 
  //        a fits in long value, b fits in long value,
  //        a and b have different signs
  @Test
  public void testDifferentSigns() {
      assertEquals(BigInteger.valueOf(-146), BigInteger.valueOf(73).multiply(BigInteger.valueOf(-2)));
  }

  // covers a = 1, b != 1, a and b have same sign
  @Test
  public void testIdentity() {
      assertEquals(BigInteger.valueOf(33), BigInteger.valueOf(1).multiply(BigInteger.valueOf(33)));
  }
```

#### 阅读练习

**各归其位（Put that there）**

假设你正在为 `Math.java` 中的 `max(int a, int b)` 方法编写测试套件。按照惯例，你把 JUnit 测试放进另一个文件 `MathTest.java`。

下面这些测试文档分别应该放在哪里？

`a` 参数的分区：

- 写在 `Math.java` 开头的注释里
- 写在 `MathTest.java` 开头的注释里
- 写在 `max()` 方法正前方的注释里
- 写在某个 JUnit 测试方法正前方的注释里

注解 `@Test`：

- 放在 `Math` 类正前方
- 放在 `MathTest` 类正前方
- 放在 `max()` 方法正前方
- 放在某个 JUnit 测试方法正前方

注释「covers a < b」：

- 写在 `Math.java` 开头的注释里
- 写在 `MathTest.java` 开头的注释里
- 写在 `max()` 方法正前方的注释里
- 写在某个 JUnit 测试方法正前方的注释里

注释「@return the max of a and b」：

- 写在 `Math.java` 开头的注释里
- 写在 `MathTest.java` 开头的注释里
- 写在 `max()` 方法正前方的注释里
- 写在某个 JUnit 测试方法正前方的注释里

<details>
<summary>答案</summary>

（a）`MathTest.java` 开头的注释。分区属于测试策略，写在测试类的策略注释里。

（b）某个 JUnit 测试方法正前方。`@Test` 注解标记的就是一个个测试方法。

（c）某个 JUnit 测试方法正前方。「covers a < b」说明该测试用例覆盖的子域，紧贴它所属的测试方法。

（d）`max()` 方法正前方。`@return` 是规格说明的一部分，而规格说明写在实现代码中方法的上方。

</details>

## 黑盒测试与玻璃盒测试

回顾上文：**规格说明**描述的是函数的行为——参数的类型、返回值的类型，以及它们之间的约束和关系。

**黑盒测试**（black box testing）指只依据规格说明来挑选测试用例，而不看函数的实现。我们前面一直在做的正是这件事：给 `abs`、`max` 和 `multiply` 分区、找边界，全程没有看过这些函数的真实代码。事实上，按测试先行编程的思路，那时我们甚至还没**写**这些函数的代码。

**玻璃盒测试**（glass box testing，通常所说的白盒测试）指在了解函数实际实现方式的前提下挑选测试用例。例如，实现若会根据输入选择不同的算法，你就应该围绕算法切换的那些点来分区；实现若维护了一个记住先前输入答案的内部缓存，你就应该测试重复输入。

拿 `BigInteger.multiply` 来说，最终实现它时，我们也许决定用 `int` 值表示小整数、用十进制数字列表表示大整数。这个决定引入了新的边界值（大概在 `Integer.MAX_VALUE` 和 `Integer.MIN_VALUE` 处），以及围绕它们的一个新分区。

做玻璃盒测试时，务必小心：测试用例不应**要求**规格说明没有明确指定的具体实现行为。例如，规格说明若说「输入格式糟糕时抛出异常」，你的测试就不该仅仅因为当前实现抛的是 `NullPointerException` 就专门检查这种异常。这个规格说明允许抛出**任何**异常，所以测试用例也应同样宽泛，这样才是正确的，也保住了实现者的自由。关于这一点，讲规格说明的那节课上还有更多可说。

#### 阅读练习

**黑盒测试与玻璃盒测试**

考虑下面这个函数：

```java
/**
 * Sort a list of integers in nondecreasing order.  Modifies the list so that 
 * values.get(i) <= values.get(i+1) for all 0<=i<values.size()-1
 */
public static void sort(List<Integer> values) {
    // 根据列表大小选择合适的算法
    if (values.size() < 10) {
        radixSort(values);
    } else if (values.size() < 1000*1000*1000) {
        quickSort(values);
    } else {
        mergeSort(values);
    }
}
```

下面哪些测试用例可能是玻璃盒测试产生的边界值？

- `values = []`（空列表）
- `values = [1, 2, 3]`
- `values = [9, 8, 7, 6, 5, 4, 3, 2, 1, 0]`
- `values = [0, 0, 1, 0, 0, 0, 0]`

<details>
<summary>答案</summary>

只有 `[9, 8, 7, 6, 5, 4, 3, 2, 1, 0]`。玻璃盒测试围绕实现里算法切换的点来分区，这个实现有两个切换点：列表大小 10（基数排序与快速排序的分界）和 10⁹（快速排序与归并排序的分界）。这个用例的大小恰好是 10，正踩在第一个分界上。空列表虽然也是（黑盒意义上的）边界，但大小 0 与实现中的切换点无关；`[1, 2, 3]`（大小 3）和 `[0, 0, 1, 0, 0, 0, 0]`（大小 7）都在同一个算法区域内部，重复元素之类的特征也不是这里的分界。

</details>

## 覆盖率

评判一个测试套件的办法之一，是看它对程序的执行有多彻底。这个概念称为**覆盖率**（coverage）。下面是三种常见的覆盖率：

- **语句覆盖**（statement coverage）：每条语句是否都被某个测试用例运行过？
- **分支覆盖**（branch coverage）：对程序中每个 `if` 或 `while` 语句，真、假两个方向是否都分别被某个测试用例走到过？
- **路径覆盖**（path coverage）：分支的每一种可能组合——即穿过程序的每一条路径——是否都被某个测试用例走过？

![EclEmma code coverage tool for Eclipse](assets/03-testing/eclemma.png)

分支覆盖比语句覆盖更强（要达到它需要更多测试），路径覆盖又比分支覆盖更强。工业界常以 100% 语句覆盖为目标，但就连这个目标也很少能完全达到，因为总有一些不可达的防御性代码（比如「绝不应该走到这里」的断言）。100% 分支覆盖是非常值得追求的目标，而安全关键的工业代码还有更严苛的标准（例如 [MC/DC](https://en.wikipedia.org/wiki/Modified_condition/decision_coverage)，修正条件/判定覆盖）。遗憾的是，100% 路径覆盖不可行，需要指数级规模的测试套件。

一种标准的测试做法是不断增加测试，直到测试套件达到足够的语句覆盖，也就是让程序中每条可达语句都至少被一个测试用例执行过。实践中，语句覆盖通常由代码覆盖率工具来测量，它统计测试套件运行每条语句的次数。有了这样的工具，玻璃盒测试就很容易了：先测量黑盒测试的覆盖率，再补充测试用例，直到所有重要语句都被记录为已执行。

Eclipse 的一个优秀代码覆盖率工具是 [EclEmma](http://www.eclemma.org/)，如右图所示。在 EclEmma 里，被测试套件执行过的行显示为绿色，尚未覆盖的行显示为红色。某一行若含有一个只朝一个方向执行过的分支——永远为真而从未为假，或反过来——则显示为黄色。如果你的覆盖率工具给出右图这样的结果，下一步就是设计一个能让 `if` 判断至少为真一次的测试用例，并把它加入测试套件，让黄色和红色的行变绿。

安装好 EclEmma 后（6.031 的 Eclipse 安装中已装好），通过 Run → Coverage As 即可获得代码覆盖率高亮。

#### 阅读练习

**使用覆盖率工具**

你的 Eclipse 里应该已经装好 [EclEmma](http://www.eclemma.org/)。

接着新建一个名为 `Hailstone.java` 的 Java 类（可以为它建一个新项目，或直接放进第 2 课练习的项目），其中包含这段代码：

```java
public class Hailstone {
    public static void main(String[] args) {
        int n = 3;
        while (n != 1) {
            if (n % 2 == 0) {
                n = n / 2;
            } else {
                n = 3 * n + 1;
            }
        }
    }
}
```

选择 Run → Coverage As → Java Application，在开启 EclEmma 代码覆盖率高亮的情况下运行这个类。

改变 `n` 的初始值，就能观察到 EclEmma 以不同方式高亮不同的代码行。

`n=3` 时，执行结束后 `n = n/2` 这一行是什么颜色？

- 绿色
- 黄色
- 红色
- 白色

`n=16` 时，执行结束后 `n = 3 * n + 1` 这一行是什么颜色？

- 绿色
- 黄色
- 红色
- 白色

`n` 的初始值取多少，能让 `while (n != 1)` 这一行在执行后变成黄色？

<details>
<summary>答案</summary>

（a）绿色。从 3 出发的冰雹序列是 3 → 10 → 5 → 16 → 8 → 4 → 2 → 1，途中出现多个偶数，`n = n/2` 被执行过。

（b）红色。从 16 出发一路都是偶数（16 → 8 → 4 → 2 → 1），只走除法分支，`n = 3 * n + 1` 从未被执行。

（c）1。黄色表示一个分支只朝一个方向执行过。取 n=1 时，循环条件只被判定为假、循环体一次都没进，`while` 行便只走了「假」方向。（若条件永远为真，程序会无限循环，根本跑不完。）

</details>

## 单元测试与集成测试

到目前为止，我们讨论的都是孤立地测试单个模块的**单元测试**。隔离地测试模块能让调试容易得多。当某个模块的单元测试失败时，你可以更有把握地断定 bug 就在那个模块里，而不是在程序的任何地方。

与单元测试相对，**集成测试**（integration test）测试多个模块的组合，甚至整个程序。如果你手里只有集成测试，那么测试一旦失败，你就得满程序搜捕 bug——它可能在任何地方。集成测试依然重要，因为程序可能在模块的连接处出问题。例如，一个模块期待的输入与另一个模块实际提供的输入并不一致。但如果一套全面的单元测试已让你对各个模块的正确性有了信心，那么排查 bug 的搜索范围就会小得多。

假设你在构建一个文档搜索引擎。其中两个模块可能是 `load()`（加载文件）和 `extract()`（把文档拆分成一个个单词）：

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
```

这两个方法可能又被另一个模块 `index()` 用来建立搜索引擎的索引：

```java
/**
 * @return an index mapping a word to the set of files
 *         containing that word, for all files in the input set 
 */
public static Map<String, Set<File>> index(Set<File> files) { 
    ...
    for (File file : files) {
        String doc = load(file);
        List<String> words = extract(doc);
        ...
    }
    ...
} 
```

在测试套件中，我们希望有：

- 只针对 `load` 的单元测试，用各种文件来测它
- 只针对 `extract` 的单元测试，用各种字符串来测它
- 针对 `index` 的单元测试，用各种文件集合来测它

程序员有时会犯这样的错误：为 `extract` 写的测试用例，其正确性依赖于 `load`。例如，某个测试用例先用 `load` 加载文件，再把结果作为输入传给 `extract`。但这不是对 `extract` 的单元测试。一旦测试失败，我们无法判断失败源于 `load` 还是 `extract` 的 bug。

更好的做法是孤立地思考和测试 `extract`。让测试分区涉及逼真的文件内容是合理的，因为 `extract` 在程序中就是这样使用的；但不要在测试用例里真的调用 `load`，因为 `load` 可能本身就有 bug！正确的做法是把文件内容存成字符串字面量，直接传给 `extract`。这样写出的才是孤立的单元测试，一旦失败，你就能更有把握地断定 bug 就在被测的那个模块里。

注意，`index` 的单元测试没法轻易照此隔离。测试用例调用 `index` 时，检验的不只是 `index` 内部的代码，还包括 `index` 调用的所有方法。测试若失败，bug 可能在其中任何一个方法里。这正是我们要为 `load` 和 `extract` 单独写测试的原因：分别增强对这两个模块的信心，把问题定位到把它们连接起来的 `index` 代码上。

要隔离 `index` 这样较高层的模块，可以为它调用的模块编写**桩**（stub）版本。例如，`load` 的桩完全不访问文件系统，无论传给它什么 `File`，都返回一份模拟的文件内容。类的桩常被称为**模拟对象**（mock object）。桩是构建大型系统时的重要技术，但在 6.031 中我们一般不会用到。

#### 阅读练习

**披萨披萨（Pizza pizza）**

假设你在开发一个新披萨食谱。做披萨涉及三个「模块」（子食谱）：

- 制作饼皮的面团
- 制作酱料
- 准备奶酪和其他配料

你做好饼皮的面团，单独烤一下，看看烤出来有多脆、多好吃。这是：

- 单元测试
- 集成测试
- 不是测试

你决定从特产店买一份现成的混合香料。你用这些香料做了酱料，然后尝了尝味道。这是：

- 单元测试
- 集成测试
- 不是测试

你把酱料和配料铺在饼皮上一起烤，看看饼皮顶着这些湿漉漉的东西还能不能烤好。这是：

- 单元测试
- 集成测试
- 不是测试

<details>
<summary>答案</summary>

（a）单元测试。只测试「面团」这一个模块，其余模块一概不参与。

（b）单元测试。被测的是「酱料」这一个模块；香料是从外面买来的现成输入，并非出自你自己那个可能出错的模块（自制香料）——正如给 `extract` 传字符串字面量而不是调用 `load`。酱料单独尝、不与其他模块组合，是隔离的单元测试。

（c）集成测试。酱料、配料和饼皮三个模块组合在一起烤，测试的正是它们之间（尤其是潮湿的酱料对饼皮的）相互作用。

</details>

## 自动化回归测试

没有什么比完全自动化更能让测试易于运行、也更可能真正被运行。**自动化测试**（automated testing）指自动地运行测试并自动检查其结果。

在模块上运行测试的代码称为**测试驱动器**（test driver，也叫 test harness 或 test runner）。测试驱动器不应该是那种提示你输入、再把结果打印出来让你人工检查的交互式程序；它应当自己在固定的测试用例上调用模块，并自动检查结果是否正确。测试驱动器的输出要么是「全部测试通过」，要么是「以下测试失败：……」。像 JUnit 这样的优秀测试框架，正好支持构建并运行这种带一套自动化测试的测试驱动器。

注意，JUnit 之类的自动化测试框架只是让运行测试变容易，好的测试用例仍要靠你自己去构思。自动生成测试是一个难题，至今仍是计算机科学活跃的研究课题。

有了测试自动化之后，每次修改代码都重新运行测试就非常重要。软件工程师从惨痛的经验中懂得：对大型或复杂程序的任何改动都是危险的。无论你是在修另一个 bug、加一个新功能，还是优化代码让它更快，一个守住正确行为基线的自动化测试套件——哪怕只有寥寥几个测试——都能在关键时刻救你一命。改代码期间频繁运行测试，可以防止程序**回归**（regress）——即修 bug、加新功能时又引入别的 bug。每次改动后运行全部测试，称为**回归测试**（regression testing）。

每当发现并修复一个 bug，就把触发该 bug 的输入作为测试用例加进自动化测试套件。这种测试用例称为**回归测试用例**（regression test）。这有助于用好的测试用例充实你的套件。记住：能引出 bug 的测试才是好测试——而每个回归测试都曾在某个版本的代码里引出过 bug！保存回归测试还能防止有人改回去、让 bug 复活。这个 bug 可能很容易再犯，毕竟它已经发生过一次了。

这个思想还引出了**测试先行调试**（test-first debugging）。bug 一出现，立刻写一个能触发它的测试用例，并立刻加进测试套件。等你找到并修复 bug 时，所有测试用例都已通过，调试就此完成，而且还为这个 bug 留下了一个回归测试。

实践中，自动化测试和回归测试这两个思想几乎总是结合使用。回归测试只有在测试能频繁、自动地运行时才现实；反过来，如果项目里已经建立了自动化测试，顺手用它来防回归即可。因此，**自动化回归测试**是现代软件工程的一项最佳实践。

#### 阅读练习

**回归测试**

下面哪一项最好地定义了回归测试？

- 每当修改代码，都应当运行一整套测试。
- 代码中的每个组件都应有一组测试，穷尽其规格说明中的所有角落情况。
- 测试应当在写代码之前完成，作为检查你对规格说明理解的方式。
- 当新测试暴露出 bug 时，应当在所有旧版本的代码上运行它，直到找到引入 bug 的那个版本。

**运行自动化测试**

下面哪些是重新运行全部 JUnit 测试的好时机？

- 在执行 git add/commit/push 之前
- 在重写某个函数使其更快之后
- 在使用代码覆盖率工具时
- 在你自认为修好一个 bug 之后

<details>
<summary>答案</summary>

（回归测试）「每当修改代码，都应当运行一整套测试」。这正是回归测试的定义：改动之后重跑全部测试，守住已有行为。第二项说的是单元测试的全面性；第三项说的是测试先行编程；第四项描述的是用版本历史定位 bug 的过程，与回归测试无关。

（运行自动化测试）选「git add/commit/push 之前」「重写函数求快之后」「自认为修好 bug 之后」。提交前跑测试避免把坏代码推上仓库；性能重写也是危险的改动，必须验证行为没变；修完 bug 更要确认真的修好了、且没碰坏别处。而「使用覆盖率工具时」并不是为了验证行为而重跑测试的时机——覆盖率工具运行测试只是为了测量覆盖情况，与回归无关。

</details>

## 迭代的测试先行编程

让我们回到本篇阅读开头引入的测试先行编程思想，并对它加以细化。高效的软件工程并不遵循线性流程。请实践**迭代式**的测试先行编程：随时准备回过头去，修改先前步骤中的成果：

1. 为函数写规格说明。
2. 编写检验规格说明的测试。发现问题时，**迭代**规格说明和测试。
3. 编写实现。发现问题时，**迭代**规格说明、测试和实现。

每一步都在帮助验证前几步。写测试是理解规格说明的好办法。规格说明可能不正确、不完整、含糊，或者漏掉角落情况；尝试写测试能提早暴露这些问题，免得你浪费时间给一个有缺陷的规格说明写实现。类似地，写实现的过程也可能帮你发现缺失或错误的测试，或促使你重新审视、修改规格说明。

既然可能需要回过头迭代，就没必要在某一步上投入大量时间做到完美，再进下一步。**为迭代做好计划：**

- 对于大型规格说明，先只写其中一部分，接着测试并实现这一部分，然后再带着更完整的规格说明进入下一轮迭代。
- 对于复杂的测试套件，先挑几个重要的分区，为它们建一个小套件；先写一个能通过这些测试的简单实现，再带着更多分区迭代测试套件。
- 对于棘手的实现，先写一个简单的暴力实现，用它检验规格说明、验证测试套件；然后带着「规格说明是好的、测试是对的」的信心，再去攻更难的实现。

迭代是每一种现代软件工程过程（如 [Agile](https://en.wikipedia.org/wiki/Agile_software_development) 和 [Scrum](https://en.wikipedia.org/wiki/Scrum_(software_development))）的共同特征，其有效性有充分的实证支持。迭代要求一种与学生做作业、答考题不同的心态：不是力求从头到尾一次完美解出，而是尽快得到一个粗糙的解，然后稳步打磨、改进，这样必要时才有时间推翻重来。当问题很难、解空间未知时，迭代最能充分利用你的时间。

#### 阅读练习

**测试技术**

在测试先行编程中、任何代码尚未写就时，下面哪些技术有助于选择测试用例？

- 黑盒
- 回归
- 静态类型
- 分区
- 边界
- 玻璃盒
- 覆盖率

<details>
<summary>答案</summary>

黑盒、分区、边界。三者都只依赖规格说明：分区把输入空间分成行为相似的地带，边界圈出容易出错的取值，全程不需要看实现。回归要等 bug 出现后才有素材；静态类型是编译器做的事，不帮你选用例；玻璃盒和覆盖率都要求已有实现代码，与「代码尚未写就」矛盾。

</details>

**迭代（Iterating）**

假设你在写一个二分查找方法，而且要求交出的不只是一个能用的实现，还要有一份给客户端看的清晰规格说明和一套有用的测试套件。

二分查找虽然原理容易理解，却[出了名的难以正确实现](http://googleresearch.blogspot.com/2006/06/extra-extra-read-all-about-it-nearly.html)，所以你想尽一切办法确保把它做对。

在实现二分查找算法之前，下面哪些步骤有助于验证你的规格说明？

- 黑盒测试
- 玻璃盒测试
- 运行 JUnit
- 写一个简单的线性查找算法

在实现二分查找算法之前，下面哪些步骤有助于验证你的测试套件？

- 写一个简单的线性查找算法
- 在简单实现上运行代码覆盖率工具
- 运行 Java 编译器做静态类型检查

在开始棘手的实现之前，先找出并清除规格说明与测试套件中的 bug，为什么有好处？

- 这样 bug 出现时，你可以假定它多半在实现代码里，而不是在规格说明或测试里
- 因为修规格说明里的 bug 可能迫使实现大改
- 因为修测试套件里的 bug 可能迫使实现大改

<details>
<summary>答案</summary>

（a）黑盒测试、写一个简单的线性查找算法。从规格说明出发设计黑盒测试，能逼你直面规格说明中含糊、缺失的角落；写一个简单的暴力实现（线性查找），则能实际运行这些测试来检验规格说明是否讲得通。玻璃盒测试需要看实现，而实现还不存在；单纯「运行 JUnit」在没有任何实现可跑的情况下，验证不了规格说明。

（b）写一个简单的线性查找算法、在简单实现上运行代码覆盖率工具。让一套已知正确的简单实现跑你的测试，通过则说明测试与正确行为一致；再用覆盖率工具测量它，能看到测试有没有漏掉大块行为。而静态类型检查只验证类型，既不检验测试的预期值，也不检验覆盖的完整性。

（c）前两项。规格说明和测试先经过验证，之后测试一旦失败，就可以把火力集中在实现上，调试的搜索范围大幅缩小；而且规格说明的 bug 若留到实现之后才发现，修规格往往意味着推倒重来、实现大改。第三项不对：修测试套件里的 bug（比如改错的预期值）只会影响测试本身，并不强迫实现跟着变。

</details>

## 总结

在本篇阅读中，我们看到了这些思想：

- 测试先行编程。先写测试，再写代码。
- 用分区和边界值做系统化测试，设计正确、全面且小的测试套件。
- 用玻璃盒测试和语句覆盖来充实测试套件。
- 对每个模块做单元测试，尽可能隔离。
- 用自动化回归测试防止 bug 卷土重来。
- 迭代开发。预先计划好返工。

本篇阅读的主题，与好软件的三个关键属性的联系如下：

- **远离 bug。**测试讲的是在代码里找 bug；测试先行编程讲的是尽早发现 bug——就在你引入它们之后不久。
- **易于理解。**系统化测试配上记录在案的测试策略，让人更容易看懂测试用例是怎样选的、测试套件有多全面。
- **易于变更。**正确的测试套件只依赖规格说明中的行为，因此实现可以在规格说明的范围内自由变更。我们还讨论了自动化回归测试，它在代码变更时帮助防止 bug 卷土重来。

---

### 留给读者的练习

读到这里，你应该已经完成了上面的全部阅读练习。

完成阅读练习，能帮助你应对每次课堂开始时的 nanoquiz；练习还须在课前一晚美东时间 22:00 前提交。

读到这里，你还应已完成 Java Tutor 中的这些级别：

![Eclipse 窗口](assets/03-testing/small-eclipse-window.png)

- ✓ Equality（相等）1/1
- ✓ Lists & Arrays（列表与数组）1/1
- ✓ Methods（方法）1/1

## 更多练习

如果你想多练习本篇阅读涵盖的概念，可以访问[题库](https://qable.mit.edu:8001/practice.html#Testing)。题库中的题目由往届学生和教师编写，仅供复习使用——做题不会影响你的课程成绩。
