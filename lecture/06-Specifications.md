# [Reading 6: 规格说明](https://web.mit.edu/6.031/www/sp21/classes/06-specifications/)

**6.031 中的软件**

| 远离 bug | 易于理解 | 易于变更 |
| :--- | :--- | :--- |
| 今天正确，在未知的将来也正确。 | 与未来的程序员（包括未来的你）清晰地沟通。 | 设计上能适应变更，无需重写。 |

**目标**

- 了解方法规格说明中的前置条件和后置条件，并能够编写正确的规格说明
- 能够根据规格说明编写测试
- 了解 Java 中已检查异常和未检查异常的区别
- 了解如何将异常用于特殊结果

## 引言

规格说明是团队合作的纽带。在没有规格说明的情况下，不可能委派实现一个方法的责任。规格说明的作用类似于“合同”：实现者负责履行合同，使用方法的客户可以依赖该合同。实际上，我们会看到，就像真正的法律合同一样，规格说明对双方都提出了约束：当规格说明具有前置条件时，客户也有责任。

---

在本文中，我们将了解方法规格说明所扮演的角色。我们将讨论方法的前置条件和后置条件是什么，以及它们对方法的实现者和调用者的含义。我们还将讨论如何使用异常，这是 Java、Python 等许多现代编程语言的一项重要的语言特性，它使方法的接口更加不易出错并更易于理解。

---

在深入探讨规格说明的结构和含义之前……

## 本篇阅读所需的 Java 知识

请在 Java 教程（Java Tutorials）中阅读以下页面：

- [What is an Exception?](https://docs.oracle.com/javase/tutorial/essential/exceptions/definition.html)
- [The Catch or Specify Requirement](https://docs.oracle.com/javase/tutorial/essential/exceptions/catchOrDeclare.html)
- [The `try` block](https://docs.oracle.com/javase/tutorial/essential/exceptions/try.html)
- [The `catch` block](https://docs.oracle.com/javase/tutorial/essential/exceptions/catch.html)
- [Specifying the Exceptions Thrown by a Method](https://docs.oracle.com/javase/tutorial/essential/exceptions/declaring.html)
- [How to Throw Exceptions](https://docs.oracle.com/javase/tutorial/essential/exceptions/throwing.html)
- [Unchecked Exceptions – the Controversy](https://docs.oracle.com/javase/tutorial/essential/exceptions/runtime.html)
- [Advantages of Exceptions](https://docs.oracle.com/javase/tutorial/essential/exceptions/advantages.html)

同时，继续在 Java 上取得进展，完成 Java Tutor 中的这两个类别：

![Eclipse 中的 Java Tutor 面板](assets/06-Specifications/small-eclipse-window.png)

- ✓ Comments & Assertions（注释与断言）1/1
- ✓ Exceptions（异常）1/1

## 行为等价

假设你正在开发一个程序，其中包含这样一个方法，用于查找整数在数组中的索引：

```java
static int find(int[] arr, int val) {
    for (int i = 0; i < arr.length; i++) {
        if (arr[i] == val) return i;
    }
    return -1;
}
```

---

这个 `find` 方法在程序中有许多*客户端*（即调用该方法的地方）。现在你发现，在这个程序中，当 `find` 以很大的数组调用时，找到的值往往要么靠近数组开头（查找起来非常快），要么靠近数组末尾（查找起来非常慢，因为几乎要检查整个数组）。于是你想到一个聪明的加速办法：同时从数组的两端开始查找：

```java
static int find(int[] arr, int val) {
    for (int i = 0, j = arr.length-1; i <= j; i++, j--) {
        if (arr[i] == val) return i;
        if (arr[j] == val) return j;
    }
    return -1;
}
```

---

用新的实现替换 `find` 是否安全？能否在不引入 bug 的前提下完成这次替换？要判定*行为等价*（behavioral equivalence），问题就在于：能否用一个实现替换另一个实现？

---

这两个实现不仅性能特点不同，行为实际上也不同。如果 `val` 在数组中出现*不止一次*，原来的 `find` 总是返回最小的索引；而新的 `find` 既可能返回最小的索引，也可能返回最大的索引，取决于哪一边先找到。

---

但如果 `val` 恰好只在数组的一个索引处出现，两个实现的行为就一致：都返回那个索引。客户端可能永远不依赖该情况之外的行为：每当调用这个方法时，他们传入的数组里都恰好只有一个元素与 `val` 匹配。对这样的客户端来说，两个版本的 `find` 没有区别，从一种实现切换到另一种实现不会有任何问题。

---

行为等价取决于观察者的视角，这里的观察者就是客户端。要想让一种实现能够替换另一种实现，并且知道什么时候可以这样替换，我们就需要一份规格说明，确切地写明客户端所依赖的内容。

---

在这种情况下，能让两个 `find` 实现行为等价的规格说明可能是这样的：

```java
static int find(int[] arr, int val)
```

- 要求：`val` 在 `arr` 中恰好出现一次

- 作用：返回使得 `arr[i] = val` 的索引 `i`

#### 阅读练习

**少了点什么**

上面的 `find` 实现和规格说明之间有一个奇怪的差异：两个实现都以 `return -1` 结尾，但规格说明完全没有提到 -1！这是为什么？（选出所有适用项）

- 这份规格说明还不完整，需要我们补全它
- 当 `find` 被合法调用时，`return -1` 语句永远不会执行到
- 规格说明中「返回索引 i……」这句话已经涵盖了这种情况：让 i == -1 就行了
- 规格说明只需要描述方法被合法调用时的行为

<details>
<summary>答案</summary>

勾选第 2、4 项。规格说明的前置条件要求 `val` 在 `arr` 中恰好出现一次，因此合法调用时循环一定会找到 `val` 并提前返回，`return -1` 根本执行不到。而规格说明本来也只需要约束合法调用：前置条件不成立时，实现不受后置条件约束，返回什么都不违反规格说明。第 1 项错在这份规格说明对合法输入而言是完整的；第 3 项错在 i == -1 时 `arr[i] = val` 无从谈起，何况这种输入本就不合法。

</details>

---

**顺序很重要**

上面这份 `find` 规格说明能让实现安全地完成替换——但前提是这份规格说明在恰当的时机已经存在！下面哪种做事顺序最远离 bug？（单选）

其中：C 表示其他人编写使用 `find` 的客户端代码；I1 表示你编写最初的正向搜索 `find` 实现；I2 表示你编写新的双向搜索 `find` 实现；S 表示你编写上面展示的 `find` 规格说明；T 表示你为 `find` 编写测试套件。

- C, I1, I2, S, T
- I1, C, S, I2
- I1, C, I2
- S, T, I1, C, I2
- I1, T, C, I2, S

<details>
<summary>答案</summary>

S, T, I1, C, I2。先写规格说明，客户端和测试才能依赖同一份合同；接着按测试先行的方式写测试套件（只依据规格说明）；然后写出第一个实现，用测试检验它；此后客户端随时可以开始使用；最后把实现换成 I2 也安全——客户端依赖的只是规格说明，测试套件还能重新验证新实现。其他顺序都让客户端代码或实现在规格说明存在之前就已成定局，日后改动便没有可靠的依据。

</details>

---

**表现良好**

考虑 `find` 的这两个实现，它们不仅在数组中搜索的方向不同，搜索失败时返回的结果也不同：

```java
static int find(int[] a, int val) {
    for (int i = 0; i < a.length; i++) {
        if (a[i] == val) return i;
    }
    return a.length;
}
```

```java
static int find(int[] a, int val) {
    for (int i = a.length - 1 ; i >= 0; i--) {
        if (a[i] == val) return i;
    }
    return -1;
}
```

如上文所述，假设客户端只会在确知 `val` 在 `a` 中恰好出现一次时才调用 `find` 方法。

在这种情况下，这两个 `find` 实现行为等价吗？（单选）

- 是
- 否

<details>
<summary>答案</summary>

是。当 `val` 恰好出现一次时，两个实现都会返回那个唯一的匹配索引；搜索失败时返回值的差异（`a.length` 与 -1）对这类客户端没有任何影响。

</details>

---

**最好的行为**

现在改变规格说明。假设客户端现在关心 `find` 方法应当：

- （若 `val` 在 `a` 中）返回某个满足 `a[i] == val` 的索引 `i`；
- （否则）返回某个不是有效数组索引的整数 `j`。

在这种情况下，上一题的两个 `find` 实现行为等价吗？（单选）

- 是
- 否

<details>
<summary>答案</summary>

是。`val` 在数组中时，两个实现都返回匹配索引；`val` 不在数组中时，一个返回 `a.length`，另一个返回 -1，两者都不是有效数组索引，都满足新规格说明的要求。

</details>

## 为什么需要规格说明？

上面 `find` 的例子展示了规格说明如何帮助程序做到既易于变更又远离 bug。程序中许多最烦人的 bug，都源于对两段代码之间接口行为的误解。虽然每个程序员心中都有规格说明，但并非人人都会把它写下来。于是，同一个团队里不同程序员心中的规格说明是*不同的*。程序出错时，就很难确定错在哪里。代码中精确的规格说明能帮你分清责任（归咎于代码片段，而不是人！），也能让你不必为「bug 修复该放在哪里」而苦恼。

---

规格说明对模块的客户端也有好处，因为它让模块更易于理解。有了规格说明，不用阅读模块的代码，就能了解模块做什么。如果你怀疑读规格说明比读代码更省力，就把左边 `find` 的规格说明，和右边那个有些难缠的实现对比一下：

| 规格说明 | 实现 |
| :--- | :--- |
| `static int find(int[] arr, int val)`<br>要求：`val` 在 `arr` 中恰好出现一次<br>作用：返回满足 `arr[i] = val` 的索引 `i` | `static int find(int[] arr, int val) {`<br>`    for (int i = 0, j = arr.length-1; i <= j; i++, j--) {`<br>`        if (arr[i] == val) return i;`<br>`        if (arr[j] == val) return j;`<br>`    }`<br>`    return -1;`<br>`}` |

---

规格说明对方法的实现者也有好处：实现者可以在不告知客户端的情况下自由更换实现。规格说明还能让代码更快。我们会看到，规格说明可以排除方法被调用时可能处于的某些状态。对输入的这种限制，也许能让实现者省去一项原本必要、代价高昂的检查，改用更高效的实现。

---

![防火墙图：规格说明隔开客户端与实现者](assets/06-Specifications/firewall.svg)

这份合同在客户端与实现者之间起到*防火墙*的作用。它让客户端看不到模块*内部工作*的细节：只要有规格说明，客户端就无需阅读模块的源代码。它也让实现者看不到模块*使用方式*的细节：实现者不必逐一询问每个客户端打算如何使用模块。这道防火墙带来了*解耦*：只要改动遵守规格说明、各自履行自己的义务，模块代码和客户端代码就可以独立变更。

## 规格说明的结构

抽象地说，方法的规格说明由以下几个部分组成：

- 方法签名：给出方法名、参数类型、返回类型以及会抛出的异常

- requires 子句：描述对参数的额外约束

- effects 子句：描述返回值、异常以及方法的其它作用效果

以上部分结合起来就构成了方法的前置条件和后置条件。

---

前置条件是对客户端（方法的调用者）的约束。它约束的是方法被调用时所处的状态。**前置条件的一个方面是方法签名中参数的个数和类型。其余条件则写在 *requires* 子句中，例如：**

- 收窄参数类型（例如 `x >= 0`，表示 `int` 参数 x 实际必须是非负的 `int`）

- 参数间的交互，比如 `val` 仅在 `arr` 中出现一次

---

后置条件是对方法实现者的约束。它包含 Java 能静态检查的部分：返回类型和已声明的已检查异常。其余条件则写在 *effects* 子句中，包括：

- 返回值和输入的关联

- 会抛出哪些异常，何时抛出

- 是否修改对象，以及如何修改

一般来说，后置条件是对方法调用*之后*程序状态的约束，前提是调用*之前*前置条件成立。

---

整体结构是一个逻辑蕴含：*如果*调用方法时前置条件成立，*那么*方法结束时后置条件也必须成立。

![防火墙图：满足前置条件蕴含满足后置条件](assets/06-Specifications/firewall-implies.svg)

---

如果调用方法时前置条件*不*成立，实现就*不受*后置条件的约束。它可以做任何事情：永不返回、抛出异常、返回任意结果、对对象做任意修改，等等。

![防火墙图：违反前置条件时实现不受约束](assets/06-Specifications/firewall-unsat.svg)

#### 阅读练习

**逻辑蕴含**

这是我们一直在看的规格说明：

```java
static int find(int[] arr, int val)
```

- 要求：`val` 在 `arr` 中恰好出现一次

- 作用：返回满足 `arr[i] = val` 的索引 `i`

作为 `find` 的实现者，下面哪些做法是合法的？（选出所有适用项）

- 若 `arr` 为空，返回 0
- 若 `arr` 为空，抛出异常
- 若 `val` 在 `arr` 中出现两次，抛出异常
- 若 `val` 在 `arr` 中出现两次，先把 `arr` 中所有值清零，再抛出异常
- 若 `arr` 非空但 `val` 未出现，随机选一个索引，把它设为 `val`，然后返回该索引
- 若 `arr[0]` 就是 `val`，继续检查数组其余部分，返回找到 `val` 的最大索引（若没有再次找到则返回 0）

<details>
<summary>答案</summary>

全部合法。前五种情况（空数组、`val` 出现两次、`val` 未出现）都违反了前置条件，而前置条件不成立时实现不受后置条件约束，做什么都不违反规格说明。最后一种情况在合法输入下同样满足后置条件：`val` 恰好出现一次且就在 `arr[0]` 时，其余位置不会再出现 `val`，返回的 0 正是满足 `arr[i] = val` 的那个索引。

</details>

---

**逻辑实现**

作为 `find` 的实现者，为什么你会选择在 `arr` 为空时抛出异常？（单选）

- DRY
- 快速失败
- 避免魔数
- 一个变量只有一个用途
- 避免全局变量
- 返回结果，而不是打印

<details>
<summary>答案</summary>

快速失败。空数组意味着前置条件被违反（`val` 不可能在其中出现），此时立刻抛出异常，能把问题暴露在离根源最近的地方，而不是带着坏状态继续运行，让错误传播到远离根源的地方才被发现。

</details>

## Java 中的规格说明

有些语言（以 [Eiffel](http://en.wikipedia.org/wiki/Eiffel_(programming_language)) 为代表）把前置条件和后置条件作为语言的基本组成部分，写成运行时系统（甚至编译器）能自动检查的表达式，以此强制执行客户端与实现者之间的合同。

---

Java 没有走得这么远，但它的静态类型声明*确实*有效地构成了方法前置条件和后置条件的一部分，而且这一部分由编译器自动检查和强制执行。合同剩下的部分——无法写成类型的那部分——必须写在方法前面的注释里，一般要靠人来检查和保证。

---

Java 有一种文档注释的书写惯例，叫做 [Javadoc](http://en.wikipedia.org/wiki/Javadoc)：参数用 `@param` 子句描述，结果用 `@return` 子句描述。前置条件应尽量写进 `@param`，后置条件写进 `@return`。因此，这样的规格说明：

```java
static int find(int[] arr, int val)
```

- 要求：`val` 在 `arr` 中恰好出现一次

- 作用：返回满足 `arr[i] = val` 的索引 `i`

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

[Java API 文档](https://docs.oracle.com/en/java/javase/15/docs/api/)就是由 [Java 标准库源代码](http://hg.openjdk.java.net/jdk/jdk15/file/tip/src/java.base/share/classes/java)中的 Javadoc 注释生成的。用 Javadoc 写规格说明，Eclipse 就能向你（以及你代码的客户端）展示有用的信息，还能让你[生成 HTML 文档](http://help.eclipse.org/?topic=%2Forg.eclipse.jdt.doc.user%2Freference%2Fref-export-javadoc.htm)，格式与 Java API 文档一致。

> 阅读：**[Javadoc](https://en.wikipedia.org/wiki/Javadoc)**。

#### 阅读练习

**Javadoc**

给定这份规格说明：

```java
static boolean isPalindrome(String word)
```

- 要求：`word` 只含字母和数字
- 作用：当且仅当 `word` 是回文时返回 true

下面是一次有缺陷的 Javadoc 书写尝试：

```java
/*
 * Check if a word is a palindrome.
 * A palindrome is a sequence of characters
 * that reads the same forwards and backwards.
 * @param String word
 * @requires word contains only alphanumeric characters
 * @effects returns true if and only if word is a palindrome
 * @return boolean
 */
```

这份 Javadoc 注释中哪些行有问题？（选出所有适用项）

- `/*`
- ` * Check if a word is a palindrome.`
- ` * A palindrome is a sequence of characters`（连同下一行 `that reads the same forwards and backwards.`）
- ` * @param String word`
- ` * @requires word contains only alphanumeric characters`
- ` * @effects returns true if and only if word is a palindrome`
- ` * @return boolean`
- ` */`

<details>
<summary>答案</summary>

有问题的行是：`/*`、`@param String word`、`@requires ...`、`@effects ...`、`@return boolean`。Javadoc 注释必须以 `/**` 开头，`/*` 只会变成普通注释，工具不会提取；`@param` 应写参数名和描述，写类型是重复签名已有的信息；`@requires` 和 `@effects` 都不是 Javadoc 标签——前置条件应写进 `@param`，后置条件应写进 `@return`；`@return boolean` 只重复了返回类型，没有描述结果意味着什么。其余各行没有问题：摘要句和回文的定义写得清楚，`*/` 是标准的注释结尾。

</details>

---

**简洁的 Javadoc 规格说明**

对下面这份用 Javadoc 写的规格说明：

```java
/**
 * Find the winner of a standard 3x3 tic-tac-toe game.
 * @param board   a completely-full board of 'X' or 'O', in row-major order
 * @return 'X' or 'O'
 * @throws TieException if the board is a tie
 */
static String endGame(char[][] board) throws TieException
```

从方法签名开始，指出每一行贡献的信息属于哪一类：前置条件的一部分、后置条件的一部分、两者都有、都不是。（每行单选）

（1）`static String endGame(char[][] board) throws TieException`
（2）`Find the winner of a standard 3x3 tic-tac-toe game.`
（3）`@param board   a completely-full board of 'X' or 'O', in row-major order`
（4）`@return 'X' or 'O'`
（5）`@throws TieException if the board is a tie`

<details>
<summary>答案</summary>

（1）两者都有：签名中参数的个数和类型属于前置条件，返回类型 `String` 与声明的 `throws TieException` 属于后置条件，这些正是 Java 能静态检查的部分。
（2）后置条件的一部分：这句话描述方法计算什么、输出是什么。
（3）前置条件的一部分：它约束输入必须是完全填满、按行主序排列的棋盘。
（4）后置条件的一部分：返回值只能是 'X' 或 'O'。
（5）后置条件的一部分：抛出 `TieException` 是一种可能的输出，属于 effects 描述的内容。

</details>

---

**回到 Python**

对下面这份用 Python 文档字符串写的规格说明（例子改编自 6.0001 的猜单词游戏），同样指出每一行贡献的信息属于哪一类（前置条件的一部分、后置条件的一部分、两者都有、都不是）：

```python
def guess(secret_word, letters_guessed):
    '''
    secret_word: string, the word the user is guessing
    letters_guessed: list (of letters), which letters have been guessed so far
    returns: string, secret_word with not-yet-guessed letters replaced by underscores (_)
    '''
```

（1）`def guess(secret_word, letters_guessed):`
（2）`secret_word: string, the word the user is guessing`
（3）`letters_guessed: list (of letters), which letters have been guessed so far`
（4）`returns: string, secret_word with not-yet-guessed letters replaced by underscores (_)`

<details>
<summary>答案</summary>

（1）前置条件的一部分。函数签名固定了参数的个数和位置，这是调用方的义务；但 Python 是动态类型的，签名里没有类型声明，也声明不了返回类型或异常，因此它对后置条件没有贡献。
（2）前置条件的一部分：给出参数的类型和含义。
（3）前置条件的一部分：同上。
（4）后置条件的一部分：描述返回值的类型，以及它与输入的关系。

</details>

![防火墙图：规格说明可以谈论什么](assets/06-Specifications/firewall-talk.svg)

### 规格说明可以谈论什么

方法的规格说明可以谈论方法的参数和返回值，但绝不该谈论方法的局部变量，或方法所在类的私有字段。在规格说明的读者眼中，实现应当是不可见的。对客户端而言，实现就在防火墙后面。

在 Java 中，规格说明的读者往往看不到方法的源代码，因为 Javadoc 工具只从代码中提取规格说明注释，并渲染成 HTML。

## 不要允许 null 引用

在 Java 中，指向对象和数组的引用还可以取特殊值 `null`，表示这个引用不指向任何对象。null 值是 Java 类型系统上一个令人遗憾的漏洞。

原始类型的值不能是 `null`：

```java
int size = null;     // illegal
double depth = null; // illegal
```

编译器会用静态错误拒绝这类尝试。

另一方面，可以把 `null` 赋给任何非原始类型的变量：

```java
String name = null;
int[] points = null;
```

编译器在编译时会欣然接受这样的代码。但运行时会报错，因为这样的引用既不能调用任何方法，也不能访问任何字段：

```java
name.length()   // throws NullPointerException  
points.length   // throws NullPointerException
```

尤其要注意，`null` 不是空字符串 `""`，也不是空数组。对空字符串或空数组，你*可以*调用方法、访问字段。空数组或空字符串的长度是 0。而指向 `null` 的字符串变量没有长度可言：调用 `length()` 会抛出 `NullPointer­Exception`。

还要注意，非原始类型的数组和 `List` 之类的集合可能是非 null 的，但其中会包含 `null` 作为值：

![快照图：数组 names 与列表 sizes 中含有 null](assets/06-Specifications/contain-null.svg)

```java
String[] names = new String[] { null };
List<Double> sizes = new ArrayList<>();
sizes.add(null);
```

只要有人试图使用集合的内容，这些 `null` 就很可能引发错误。

null 值麻烦又不安全，以至于大多数方法干脆完全避开它们。一般约定：**参数和返回值中不允许出现 null 值**，除非规格说明明确表示允许。因此，每个方法对其参数中的对象类型和数组类型都有一个前置条件：必须非 null——数组、集合（set）、列表、映射等集合类型的元素也包括在内。每个可能返回对象类型或数组类型的方法都隐含一条后置条件：返回值非 null，集合类型的元素同样包括在内。

如果方法允许参数中出现 null 值，就必须明确写出来；如果结果中可能返回 null 值，也应该明确写出来。但总的来说，这些都不是好主意。**避免使用 `null`**。

Java 的一些扩展允许在类型声明中直接禁止 `null`，例如：

```java
static boolean addAll(@NonNull List<T> list1, @NonNull List<T> list2)
```

并可在编译期或运行期[自动检查](http://types.cs.washington.edu/checker-framework/)。

Google 在[公司核心 Java 库 Guava 的文档](https://github.com/google/guava/wiki/UsingAndAvoidingNullExplained)中专门讨论过 `null`。该项目解释道：

> Careless use of `null` can cause a staggering variety of bugs. Studying the Google code base, we found that something like 95% of collections weren’t supposed to have any null values in them, and having those **fail fast*** rather than silently accept `null` would have been helpful to developers.
>
> Additionally, `null` is unpleasantly ambiguous. It’s rarely obvious what a `null` return value is supposed to mean — for example, `Map.get(key)` can return `null` either because the value in the map is `null`, or the value is not in the map. Null can mean failure, can mean success, can mean almost anything. Using something other than `null` **makes your meaning clear**.

> 随意使用 `null` 会引发种类惊人的各种 bug。研究 Google 代码库后我们发现，大约 95% 的集合本不应含有任何 null 值；让这些集合**快速失败**，而不是默默接受 `null`，本会对开发者更有帮助。
>
> 此外，`null` 的含义暧昧得令人不快。`null` 返回值到底意味着什么，往往很不明显——例如 `Map.get(key)` 返回 `null`，可能是因为 map 中的值本身就是 `null`，也可能是因为键不在 map 里。null 可以表示失败，可以表示成功，几乎可以表示任何含义。用 `null` 以外的东西**能让你的意图清晰**。

（\*粗体为强调所加。）

即使避免使用 `null`，有时仍需要用参数或返回值来表示缺少某个值。例如，当 map 中找不到键时，[`Map.get(key)`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/util/Map.html#get(java.lang.Object)) 应该返回什么？解决这个问题的一个好工具是 [`Optional`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/util/Optional.html)。可以把 `Optional<T>` 想象成一个长度至多为 1、约束极强的 `List<T>`：要么恰好包含一个 `T` 类型的元素，要么为空。`isPresent()` 方法测试它是否为空，`get()` 和 `getOrElse()` 在有值时取出该值。`Optional<T>` 的关键优点在于它可以*节制地*使用：只在规格说明允许缺少值确实合理的地方使用，并在这些场合清楚地表达了规格说明的意图。

#### 阅读练习

**访问 exercise.name() 时抛出 NullPointerException**

在 Java 程序中，下面哪些变量有可能取 `null` 值？如果拿不准，可以在一个小程序里自己试试。选出所有适用项：

- `int a;`
- `char b;`
- `double c;`
- `int[] d;`
- `String e;`
- `String[] f;`
- `Double g;`
- `List<Integer> h;`
- `final MouseTrap i;`
- `static final String j;`

<details>
<summary>答案</summary>

后七个：`int[] d;`、`String e;`、`String[] f;`、`Double g;`、`List<Integer> h;`、`final MouseTrap i;`、`static final String j;`。原始类型 `int`、`char`、`double` 的值永远不能是 `null`；数组、`String`、包装类型 `Double`、`List` 都是引用类型，可以指向 `null`。`final` 只禁止重新赋值，不禁止赋 `null`：`final MouseTrap i = null;` 和 `static final String j = null;` 都能通过编译。

</details>

---

**还有关于 null 的练习**

```java
public static String none() {
    return null;          // (1)
}

public static void main(String[] args) {
    String a = none();    // (2)
    String b = null;      // (3)
    if (a.length() > 0) { // (4)
        b = a;            // (5)
    }
    return b;             // (6)
}
```

哪一行包含静态错误？（下拉选择：1 / 2 / 3 / 4 / 5 / 6）

把那一行注释掉再运行 `main`……哪一行包含动态错误？（下拉选择：1 / 2 / 3 / 4 / 5 / 6）

<details>
<summary>答案</summary>

静态错误在第 (6) 行：`main` 的返回类型是 `void`，不能 `return b;` 返回一个值，编译器报「不兼容的类型：意外的返回值」。注释掉第 (6) 行后，动态错误在第 (4) 行：`a` 指向 `null`，对它调用 `a.length()` 会抛出 `NullPointerException`。

</details>

---

**null 前置条件与后置条件**

（在原文页面中点击每个方法名，可以在旁边的框里查看它的 Javadoc。）

下面哪些方法的规格说明中，「参数不能为 `null`」是一条前置条件？（选出所有适用项）

- [`String.startsWith(String str)`](https://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/String.html#startsWith(java.lang.String))
- [`BigInteger(String val)`](https://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/math/BigInteger.html#%3Cinit%3E(java.lang.String))
- [`File(String pathname)`](https://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/io/File.html#%3Cinit%3E(java.lang.String))

下面哪些方法的规格说明中，「返回值不为 `null`」是一条后置条件？（选出所有适用项）

- [`List.toArray()`](https://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/util/Collection.html#toArray())
- [`Map.get()`](https://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/util/Map.html#get(java.lang.Object))
- [`String.substring()`](https://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/String.html#substring(int,int))

对 `"hello".startsWith(null)` 这个调用来说，下面哪些是合法的结果？（选出所有适用项）

- 返回 true
- 返回 false
- 抛出 `NullPointerException`
- 抛出 `AssertionError`
- 让程序退出

<details>
<summary>答案</summary>

第一问：三个都不选。`String` 的类文档写明「除非另有说明，向本类的构造器或方法传入 null 参数都会抛出 NullPointerException」；`BigInteger` 的类文档写明「本类的所有方法和构造器收到 null 的对象引用参数时都会抛出 NullPointerException」；`File(String)` 的文档则直接声明 `@throws NullPointerException`。规格说明一旦保证了违反要求时会出现特定错误，这就是后置条件而不是前置条件——Java API 的惯例正是把「参数不合适时抛未检查异常」写成后置条件，而不是给客户端强加前置条件。

第二问：`List.toArray()` 和 `String.substring()`。能返回对象或数组类型的每个方法都隐含「返回值非 null」的后置条件，除非规格说明明确允许 null；`Map.get()` 明确写了键不存在时返回 null，因此没有这条后置条件。

第三问：只有「抛出 NullPointerException」。`startsWith` 的规格说明保证了传入 null 前缀时会抛出 NullPointerException，这是对这种输入承诺的唯一结果；返回 true、返回 false、抛出 `AssertionError` 或退出程序都违反这条后置条件。（本地验证：`"hello".startsWith(null)` 确实抛出 NullPointerException。）

</details>

## 把空值也纳入考虑

务必分清 `null` 和空值的区别。

回想一下，在 Python 中，`None` 不等于空字符串 `""`、空列表 `[ ]` 或空字典 `{ }`。这些空对象是*有效的对象*，只是恰好不含任何元素。类型允许的所有常规操作都可以用在它们身上。例如 `len("")` 返回 0，`"" + "a"` 返回 `"a"`。`None` 就不同了：`len(None)` 和 `None + "a"` 都会报错。

同样的道理也适用于 Java。`null` 引用不是有效的字符串、列表、映射或任何其他对象。但空字符串 `""` 是有效的 `String` 值，空列表 `List.of()` 也是有效的列表值。

由此得到的结论是：**空值总是可以用作参数或返回值**，除非规格说明明确禁止。

#### 阅读练习

**空真陈述**

考虑类型签名为下面这样的方法：

```java
String computeSomething(List<String> list)
```

在 `list` 上写怎样的前置条件，才允许调用 `computeSomething(List.of())`？（选出所有适用项）

- 要求：`list` 中所有字符串都只使用大写字母
- 要求：`list` 中每个字符串的长度都非零
- 要求：`list` 由 Athena 用户名组成
- 要求：对所有合法索引 i 都有 `list.get(i).toUpperCase().equals(list.get(i))`

在 `list` 上写怎样的前置条件，才允许调用 `computeSomething(List.of(""))`？（选出所有适用项，选项同上）

在 `list` 上写怎样的前置条件，才允许调用 `computeSomething(List.of(null))`？（选出所有适用项，选项同上）

<details>
<summary>答案</summary>

第一问：四条都可以。空列表不含任何元素，所有「每个元素都如何」的全称条件对空列表都空真（vacuously true）——这正是题目标题的含义。

第二问：第 1、4 条。空字符串不含任何字符，「只使用大写字母」同样空真；`"".toUpperCase().equals("")` 也成立。第 2 条不行：空字符串长度为 0。第 3 条不行：空字符串不是 Athena 用户名。

第三问：一条都不行。`null` 根本不是字符串，四条条件都无法成立；何况本篇阅读的默认约定本来就禁止参数和集合元素取 null。事实上 `List.of()` 自身就拒绝 null 元素——`List.of(null)` 会直接抛出 `NullPointerException`，调用根本到不了 `computeSomething`。

</details>

## 测试与规格说明

在测试中，我们区分只依据规格说明选择的*黑盒测试*，和在了解实际实现的基础上选择的*玻璃盒测试*（[*测试*](https://web.mit.edu/6.031/www/sp21/classes/03-testing/#black_box_and_glass_box_testing)）。但要注意：**即使是玻璃盒测试也必须遵守规格说明**。你的实现也许提供了超出规格说明的更强保证，也许在规格说明未定义之处有特定行为，但测试用例不应指望这些行为。测试用例必须是[正确的](https://web.mit.edu/6.031/www/sp21/classes/03-testing/#systematic_testing)，像所有其他客户端一样遵守合同。

---

例如，假设你在测试 `find` 的这份规格说明，它与前文用过的略有不同：

> `static int find(int[] arr, int val)`
>
> 要求：`val` 在 `arr` 中出现
>
> 作用：返回满足 `arr[i]` = `val` 的索引 `i`

这份规格说明的前置条件强，因为要求 `val` 必须能找到；后置条件则相当弱，因为如果 `val` 在数组中出现多次，这份规格说明对返回 `val` 的哪个索引只字未提。即使你实现的 `find` 总是返回最小索引，测试用例也不能假设这种特定行为：

```java
int[] array = new int[] { 7, 7, 7 };
int i = find(array, 7);
assertEquals(0, i);  // bad test case: assumes too much, more than the postcondition promises
assertEquals(7, array[i]);  // correct
```

同样，即使你实现的 `find` 在找不到 `val` 时（明智地）抛出异常，而不是返回某个任意的误导性索引，测试用例也不能假设这种行为，因为测试不能以违反前置条件的方式调用 `find()`。

那么，如果玻璃盒测试不能超出规格说明，它究竟意味着什么？它意味着：你要寻找能覆盖实现不同部分的新测试用例，但仍然依据规格说明、以与实现无关的方式检查这些用例。

### 测试单元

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

当时我们谈到了*单元测试*：为程序的每个模块单独编写测试。好的单元测试只针对单一的规格说明。我们的测试几乎总要依赖 Java 库方法的规格说明，但为我们自己写的一个方法编写的单元测试，不应因为*另一个*方法不满足自己的规格说明而失败。正如例子所示：如果 `load()` 不满足自己的后置条件，测试 `extract()` 的用例不应失败。

好的*集成测试*组合使用多个模块，能确保不同方法的规格说明相互兼容：不同方法的调用者和实现者都按对方的期望传入和返回值。集成测试无法取代系统化设计的单元测试。从上面的例子来看：如果只通过调用 `index` 来测试 `extract`，那测试就只覆盖了它输入空间中可能很小的一部分：即 `load` 的可能输出。这样做等于给 bug 留了藏身之处：一旦我们在程序的其他地方出于别的目的使用 `extract`，或者 `load` 开始返回新格式的文档，bug 就会跳出来。

#### 阅读练习

**gcd 1**

Alice 写了下面的代码：

```java
public static int gcd(int a, int b) {
    if (a > b) {
        return gcd(a-b, b);
    } else if (b > a) {
        return gcd(a, b-a);
    }
    return a;
}
```

Bob 写了下面的测试：

```java
@Test public void gcdTest() {
    assertEquals(6, gcd(24, 54));
}
```

测试通过了！可是规格说明在哪里？（判断每句话的真假）

- Alice 应该在 `gcd` 的前置条件里写上 `a > 0`
- Alice 应该在 `gcd` 的前置条件里写上 `b > 0`
- Alice 应该在 `gcd` 的前置条件里写上 `gcd(a, b) > 0`
- Alice 应该在 `gcd` 的前置条件里写上 `a and b are integers`

<details>
<summary>答案</summary>

前两句为真。递归用减法逐步逼近，只要 `a`、`b` 都是正数，较大者严格减小，递归必然终止；而只要有一方为 0 或负数，这段代码就会无限递归（本地验证：`gcd(24, 0)` 和 `gcd(-24, 54)` 都抛出 StackOverflowError），所以两个正数要求都必须写进前置条件。第三句为假：前置条件是客户端自己就能检查的输入约束，写成 `gcd(a, b) > 0` 是循环引用，客户端不调用方法就无法检查它。第四句为假：「a 和 b 是整数」已经由 `int` 参数类型静态保证了，写进前置条件纯属重复。

</details>

---

**gcd 2**

（判断每句话的真假）

- 如果 Alice 在前置条件里加上了 `a > 0`，Bob 就应该测试 `a` 为负数的情况
- 如果 Alice 没有在前置条件里加 `a > 0`，Bob 就应该测试 `a` 为负数的情况

<details>
<summary>答案</summary>

第一句为假：`a` 为负数违反前置条件，而测试用例必须遵守合同——即使做玻璃盒测试，也不能以违反前置条件的方式调用方法，这正是本篇阅读反复强调的一点。第二句为真：没有这条前置条件时，负数输入是合法输入，而 Alice 的实现遇到负数会无限递归；Bob 的测试恰恰应该暴露这个 bug。

</details>

## 会修改对象的方法的规格说明

在更早的阅读（[*基础 Java*](https://web.mit.edu/6.031/www/sp21/classes/02-basic-java/#mutating_values_vs_reassigning_variables)）中，我们讨论过可变对象与不可变对象。但到目前为止的规格说明示例，还没有展示如何在后置条件中描述*副作用*，也就是对可变对象的修改。

---

下面这份规格说明描述的就是一个会修改对象的方法：

```java
static boolean addAll(List<T> list1, List<T> list2)
```

- 要求：`list1` != `list2`

- 作用：把 `list2` 的元素加到 `list1` 的末尾，从而修改 `list1`；如果这次调用使 `list1` 发生改变，则返回 true

这个例子（略有简化）取自 Java 的 [`List`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/util/List.html) 接口。先看后置条件。它给出两条约束：第一条说明 `list1` 如何被修改，第二条说明返回值如何确定。

![快照图：list1 与 list2 指向同一个列表](assets/06-Specifications/addall1.svg)

------

![快照图：追加仍在继续](assets/06-Specifications/addall2.svg)

------

![快照图：追加永不停止](assets/06-Specifications/addall-infinitum.svg)

再看前置条件。它告诉我们 `list1` 不能与 `list2` 是同一个对象。如果试图把一个列表的元素加进它自己，方法的行为是未定义的。不难想象实现者为什么要加上这条约束：它不太可能排除掉该方法的任何有用场景，又能让实现更简单。这份规格说明允许一种简单的实现：从 `list2` 取出一个元素加到 `list1`，再处理 `list2` 的下一个元素，直到取完为止。

如果 `list1` 和 `list2` 是同一个列表，这个简单算法就不会终止，如右侧的快照图序列所示——或者实际一点说，当列表对象膨胀到耗尽全部可用内存时，它会抛出内存错误。无论死循环还是崩溃，都因这条前置条件而为规格说明所允许。

还要记住[那条隐含的前置条件](https://web.mit.edu/6.031/www/sp21/classes/06-specifications/#do_not_allow_null_references)：`list1` 和 `list2` 必须是有效的对象，而不是 `null`。我们省略不写，因为对对象引用来说，这几乎总是默认要求。

再举一个会修改对象的方法的例子：

```java
static void sort(List<String> list)
```

- 要求：无

- 作用：将 `list` 按排序后的顺序排列，即对所有满足 0 ≤ `i` < `j` < `list.size()` 的索引都有 `list[i]` ≤ `list[j]`

再举一个不修改参数的方法的例子：

```java
static List<String> toLowerCase(List<String> list)
```

- 要求：无

- 作用：返回一个新列表 `t`，长度与 `list` 相同，对所有合法索引 `i` 都有 `t[i]` = `list[i].toLowerCase()`

正如 `null` 在未加说明时被隐含禁止一样，程序员也默认：**未加说明就不允许修改**。`toLowerCase` 的规格说明本可以把「`list` 不被修改」明确写成一条*作用*，但只要没有描述修改的后置条件，我们就要求输入不被修改。

## 异常

既然我们已经开始写规格说明，并思考客户端将如何使用我们的方法，现在就来讨论如何以远离 bug、易于理解的方式处理*异常*情况。

方法的*签名*——方法名、参数类型、返回类型——是规格说明的核心部分；签名中还可以包含方法可能触发的*异常*。

### 报告 bug 的异常

在目前为止的 Java 编程中，你可能已经见过一些异常，比如 [`Index­OutOfBounds­Exception`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/IndexOutOfBoundsException.html)（当列表索引 `foo.get(i)` 超出列表 `foo` 的有效范围时抛出），或 [`Null­Pointer­Exception`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/NullPointerException.html)（当试图在值为 `null` 的对象引用上调用方法时抛出）。这类异常通常表明代码中有 **bug**，Java 在异常抛出时显示的信息能帮你找到并修复 bug。

`Index­OutOfBounds` 和 `Null­Pointer­Exception` 这类异常大概最为常见。其他例子还有：

- [`ArithmeticException`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/ArithmeticException.html)：发生算术错误时抛出，例如整数除以零。

- [`NumberFormatException`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/NumberFormatException.html)：由 `Integer.parseInt` 之类的方法抛出，如果你传入的字符串无法解析成整数。

### 表示特殊结果的异常

异常并不只用来报告 bug。它还可以用来改善含有特殊结果函数的代码结构。

处理特殊结果时，一种颇为常见但并不理想的做法是返回特殊值。Java 库中的查找操作常常就是这样设计的：期望得到正整数时得到索引 -1，期望得到对象时得到 `null` 引用。偶尔用用还可以，但它有两个问题。第一，检查返回值很繁琐。第二，很容易忘记检查。（我们会看到，使用异常可以让编译器在这方面帮上忙。）

而且，「特殊值」也并不总是好找。假设有一个 `BirthdayBook` 类，带一个 lookup 方法。一种可能的方法签名是：

```java
class BirthdayBook {
    LocalDate lookup(String name) { ... }
}
```

（[`LocalDate`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/time/LocalDate.html) 是 Java API 的一部分。）

如果生日簿里没有给定姓名那位的条目，方法该怎么办？嗯，我们可以返回一个不会被当作真实日期的特殊日期。糟糕的程序员几十年来一直这么干：比如返回 9/9/99，因为在他们看来*显然*不会有 1960 年写成的程序还能运行到世纪末。（[顺便说一句，他们错了。](http://en.wikipedia.org/wiki/Year_2000_problem)）

这里有一种更好的做法。方法抛出异常：

```java
LocalDate lookup(String name) throws NotFoundException {
    ...
    if ( ...not found... )
        throw new NotFoundException();
    ...
```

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

这样就不需要任何特殊值，也不需要与之相伴的检查了。

#### 阅读练习

**第 1 个生日**

假设我们正在使用 `BirthdayBook` 中会抛出 `NotFoundException` 的 `lookup` 方法。假设 `birthdays` 变量已经初始化并指向一个 `BirthdayBook`，而且生日簿里没有 Elliot 的条目。

下面这段代码会发生什么？（下拉选择）

```java
try {
    LocalDate birthdate = birthdays.lookup("Elliot");
}
System.out.println("done");
```

- 静态错误：语法不正确
- 静态错误：没有这样的方法或构造器
- 静态错误：变量未声明
- 动态错误：DateTimeException
- 动态错误：NotFoundException
- 动态错误：NullPointerException
- 没有错误：打印 “done”

<details>
<summary>答案</summary>

静态错误：语法不正确。`try` 块后面必须紧跟至少一个 `catch` 子句或一个 `finally` 子句，这段代码两者都没有，无法通过编译。

</details>

---

**第 2 个生日**

下面这段代码会发生什么？（下拉选择，选项同上一题）

```java
try {
    LocalDate birthdate = birthdays.lookup("Elliot");
} catch (NotFoundException nfe) {
    birthdate = LocalDate.now();
}
System.out.println("done");
```

<details>
<summary>答案</summary>

静态错误：变量未声明。`birthdate` 声明在 `try` 块内部，作用域到块尾就结束了；`catch` 子句里的 `birthdate = LocalDate.now()` 引用了一个已经不存在的变量，编译器报「找不到符号」。

</details>

---

**第 3 个生日**

下面这段代码会发生什么？（下拉选择，选项同第 1 个生日）

```java
try {
    LocalDate birthdate = birthdays.lookup("Elliot");
} catch (Exception NotFoundException) {
}
System.out.println("done");
```

<details>
<summary>答案</summary>

没有错误：打印 “done”。这里的 catch 参数虽然起了个怪名字 `NotFoundException`，但它的类型是 `Exception`，语法完全合法；`lookup` 抛出的 `NotFoundException` 是 `Exception` 的子类，会被这个 catch 子句捕获，空的 catch 体什么都不做，程序继续执行并打印 “done”。（本地验证通过。）当然，像这样捕获宽泛的 `Exception` 违背了本篇阅读的建议：它会连带吞掉各种报告 bug 的异常。

</details>

---

**第 4 个生日**

下面这段代码会发生什么？（下拉选择，选项同第 1 个生日）

```java
try {
    LocalDate birthdate = birthdays.lookup("Elliot");
} catch (NotFoundException nfe) {
    throw new DateTimeException("Missing reference birthday", nfe);
}
System.out.println("done");
```

（[`DateTimeException`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/time/DateTimeException.html) 由 Java API 提供。）

<details>
<summary>答案</summary>

动态错误：DateTimeException。`lookup("Elliot")` 抛出 `NotFoundException` 之后，catch 子句抛出一个新的 `DateTimeException`（未检查异常），它不会被这里捕获，而是向上传播并终止程序，`System.out.println("done")` 永远执行不到。

</details>

## 已检查异常与未检查异常

我们已经见到异常的两种用途：表示特殊结果和检测 bug。一般规则是：用已检查异常表示特殊结果，用未检查异常表示 bug。

一点术语：*已检查*异常得名于它们会被编译器检查：

- 如果方法可能抛出已检查异常，这种可能性必须在签名中声明。`NotFoundException` 就是一个已检查异常，这正是签名以 `throws NotFoundException` 结尾的原因。

- 如果方法调用了另一个可能抛出已检查异常的方法，它必须要么处理该异常，要么自己声明这个异常；因为如果不在本地捕获，异常就会向上传播给调用者。

所以，如果你调用 `BirthdayBook` 的 `lookup` 方法却忘了处理 `NotFoundException`，编译器会拒绝你的代码。这一点非常有用：它保证了预期会发生的异常一定会得到处理。

相反，*未检查*异常用来报告 bug。这类异常一般不期望由代码处理，顶多在顶层处理一次。我们可不希望调用链上的每个方法都得声明自己（可能）抛出低层可能发生的各种与 bug 相关的异常：索引越界、null 值、非法参数、断言失败，等等。

因此，对未检查异常，编译器不会检查 `try`-`catch` 或 `throws` 声明。Java 仍允许在方法签名中为未检查异常写 `throws` 子句，但这没有任何效果，因而显得有点滑稽，我们不建议这样做。

所有异常都可以附带一条消息。如果构造器中未提供消息（例如[对 `RuntimeException` 的描述](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/RuntimeException.html#%3Cinit%3E(java.lang.String))），消息字符串的引用就是 `null`。这会产生令人困惑的堆栈跟踪，开头可能像这样：

```text
birthday.NotFoundException: null
at birthday.BirthdayBook.lookup(BirthdayBook.java:42)
```

这个 “null” 有误导性：在这个例子里，它告诉你的是 `NotFoundException` 没有消息字符串，并不表示异常是由某个 `null` 值引起的。

### 异常的类层次

![Java 异常的类层次](assets/06-Specifications/exception-hierarchy.png)

要理解 Java 如何判定一个异常是已检查还是未检查，来看看 Java 异常的类层次。

[`Exception`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/Exception.html) 是**已检查**异常的常规基类。编译器会对使用这些异常的方法做静态检查。已检查异常若有可能被抛出，就必须被捕获或声明。

而 [`RuntimeException`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/RuntimeException.html) 及其子类是**未检查**异常。抛出 `RuntimeException` 及其子类的方法不必在 `throws` 子句中声明它们，这类方法的调用者也不必捕获或声明它们。

此外，[`Error`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/Error.html) 及其子类也是**未检查**异常。类层次的这一部分保留给 Java 运行时系统产生的错误，例如 [`StackOverflow­Error`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/StackOverflowError.html) 和 [`OutOfMemory­Error`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/OutOfMemoryError.html)。出于某种原因，[`Assertion­Error`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/AssertionError.html) 也继承自 `Error`，尽管它表明的是用户代码中的 bug，而不是运行时的问题。错误（Error）应视为不可恢复的，你的代码*不应*捕获它们。

定义自己的异常时，要么继承 `Exception`（使其成为已检查异常），要么继承 `RuntimeException`（使其成为未检查异常）。不要继承 `Error`，这类异常由 Java 自己保留。

用 `try-catch` 语句捕获异常时，应尽量捕获最具体的异常类。如果预期出现 `FileNotFoundException`，`catch` 语句就该用它。捕获宽泛的异常类（如 `Exception`、`RuntimeException` 或 `Error`）既不远离 bug，也不易于变更：它会把所有可能的子类一网打尽，可能干扰静态检查、掩盖 bug。

Java 异常层次中令人困惑的一点是：`RuntimeException` 本身就是 `Exception` 的子类。所以整个 `Exception` 家族既包括已检查异常（它的直接后代），也包括未检查异常（家族中的 `RuntimeException` 分支）。但 `Error` *不是* `Exception` 的子类，因此所有未检查的类似 `Error` 的异常都在 `Exception` 家族之外。

#### 阅读练习

**直奔主题**

假设我们在造一个机器人，想为下面这个函数写规格说明：

```java
public static List<Point> findPath(Point initial, Point goal)
```

它负责寻路：确定机器人从 `initial` 移动到 `goal` 要经过的一串 `Point`，绕开途中可能出现的障碍物。在后置条件里，我们约定 `findPath` 只搜索长度不超过某个上限（在别处设置）的路径，找不到就抛出异常。我们该选哪种写法？（单选）

- 抛出已检查的 NoPathException
- 抛出未检查的 NoPathException
- 抛出已检查的 PathNotFoundException
- 抛出未检查的 PathNotFoundException

<details>
<summary>答案</summary>

抛出已检查的 PathNotFoundException。找不到路径是调用方必须处理的预期特殊结果，而不是 bug，所以应当用已检查异常——编译器会强制调用方处理或声明它。命名上则遵循 Java API 的既有惯例：文件找不到时抛的是 FileNotFoundException，同类情况就叫 XxxNotFoundException。后面的练习会沿用「已检查的 PathNotFoundException」这一选择。

</details>

---

**别把那东西对着我**

为 `findPath` 定义这个异常时，我们选哪个父类？（单选）

- `Exception`
- `Error`
- `RuntimeException`

<details>
<summary>答案</summary>

`Exception`。继承 `Exception` 得到的是已检查异常，编译器会强制调用方处理或声明它，这正是「特殊结果」类异常需要的。继承 `RuntimeException` 会把它变成未检查异常，那是留给报告 bug 的；`Error` 及其子类则由 Java 运行时系统保留，不应使用。

</details>

---

**把它们全抓起来（Gotta catch 'em all）**

Louis Reasoner 不喜欢已检查异常。每当 Java 编译器要求他捕获一个已检查异常时，他就直接把正在写的代码整体包进一个 `try-catch` 块。下面是他使用我们刚设计好异常的 `findPath` 方法的一种方式：

```java
public void driveRobotAround() {
    try {
        ... // Louis 的代码

        path = findPath(initial, goal); // 该方法抛出已检查的 PathNotFoundException

        ... // Louis 的更多代码

    } catch (Exception e) { // Louis 让编译器满意了
        return;
    }
}
```

在下面的各种情形中，他的做法分别表现如何？（每题选出所有适用项）

`findPath()` 因为太多障碍物挡路而抛出 `PathNotFoundException`（PathNotFoundException 是 Exception 的子类）：

- 这个异常是已检查异常
- 这个异常是未检查异常
- 这个异常被 Louis 的 catch 子句捕获
- 这个异常未被捕获
- 显示异常的堆栈跟踪，便于调试
- 这个异常被悄悄忽略

`findPath()` 因为构造点列表的代码有 bug 而抛出 `IndexOutOfBoundsException`（它是 RuntimeException 的子类，而 RuntimeException 是 Exception 的子类）：

（选项同上）

`findPath()` 因为死循环不断创建 Point 对象、最终耗尽内存而抛出 `MemoryError`（MemoryError 是 Error 的子类）：

（选项同上）

Louis 自己在这段方法里的部分代码因为对 `null` 引用调用方法而抛出 `NullPointerException`（它是 RuntimeException 的子类，而 RuntimeException 是 Exception 的子类）：

（选项同上）

<details>
<summary>答案</summary>

（a）已检查异常；被 Louis 的 catch 子句捕获；被悄悄忽略。`PathNotFoundException` 继承自 `Exception` 且不在 `RuntimeException` 分支上，是已检查异常；`catch (Exception e)` 能捕获它，catch 体只是 `return`，问题被无声吞掉，什么堆栈跟踪都不会显示。

（b）未检查异常；被捕获；被悄悄忽略。它虽然是未检查异常，但仍是 `Exception` 的子孙，照样落进 `catch (Exception e)` 的罗网，同样被静默吞掉——这正是捕获宽泛异常类的危害：真正的 bug 被藏了起来。

（c）未检查异常；未被捕获；显示异常的堆栈跟踪。`Error` 及其子类也是未检查异常，但 `Error` 不是 `Exception` 的子类，`catch (Exception e)` 抓不到它；它一路向上传播，最终由 Java 运行时打印堆栈跟踪并终止程序。

（d）未检查异常；被捕获；被悄悄忽略。同（b）：这个报告 bug 的未检查异常照样被 `catch (Exception e)` 吞掉，Louis 对自己代码里的 bug 也一无所知。

</details>

---

**有本事就来抓我（Catch me if you can）**

Alyssa Hacker 处理已检查异常的方式精确得多。她捕获方法抛出的那个具体异常类，并把 `try-catch` 块的范围缩到最小。下面是她调用 `findPath()` 的方式：

```java
public void driveRobotAround() {
    ... // Alyssa 的代码

    try {
        path = findPath(initial, goal); // 该方法抛出已检查的 PathNotFoundException
    } catch (PathNotFoundException e) { // 那就在这里精确地捕获它
        // 见下面的问题
    }

    ... // Alyssa 的更多代码
}
```

如果 `findPath()` 恰好抛出了下面的某个异常，哪些会被 Alyssa 的 catch 子句捕获？（选出所有适用项）

- IOException
- MemoryError
- NullPointerException
- PathNotFoundException
- RuntimeException

Alyssa 的 catch 子句里写下面哪些代码比较好？（选出所有适用项）

- `e.printStackTrace();`
- `return;`
- `throw new RobotStuckException();`

<details>
<summary>答案</summary>

第一问：只有 PathNotFoundException。catch 子句只捕获所写类型及其子类；IOException 与 PathNotFoundException 没有继承关系，NullPointerException 和 RuntimeException 位于 `RuntimeException` 分支上（前者是后者的子类，与 PathNotFoundException 平级或更高），MemoryError 则根本不在 `Exception` 家族里——它们都不会被捕获。

第二问：只有 `throw new RobotStuckException();`。找不到路径是这一层模块应当向上反映的特殊情况，把它翻译成更高层的异常，正好隐藏了「本模块目前碰巧用 `findPath` 实现」这一细节。`e.printStackTrace();` 把特殊结果当 bug 打印，既不处理问题，也泄漏低层细节；`return;` 则像 Louis 一样悄悄放弃，调用方无从知道出了什么问题。

</details>

上一个练习中的设计模式——把 `PathNotFoundException` 这样的低层异常转换成 `RobotStuckException` 这样更高层的异常——叫做*异常翻译*（exception translation）。异常翻译通过隐藏实现，让模块更易于变更：这里隐藏的是它目前碰巧使用 `findPath` 这一事实。

### 如何在规格说明中声明异常

异常是方法一种可能的输出，因此可能必须写进方法的后置条件。在 Java 中，把异常写进后置条件的文档方式，是 Javadoc 注释里的 `@throws` 子句；Java 也可能要求用 `throws` 声明把异常写进方法签名。本节讨论何时该用哪种方式表示可能抛出异常，何时不该。

**表示特殊结果的异常**总是用 Javadoc 的 `@throws` 子句写文档，指明该特殊结果在什么条件下出现。

- 对*已检查*异常，Java 还要求在方法签名的 `throws` 声明中提到该异常。例如，假设 `NotPerfectSquareException` 是一个已检查异常，就要在 Javadoc 的 `@throws` 和方法签名的 `throws` 两处都提到它，如下：

  ```java
  /**
  * Compute the integer square root.
  * @param x value to take square root of
  * @return square root of x
  * @throws NotPerfectSquareException if x is not a perfect square
  */
  int integerSquareRoot(int x) throws NotPerfectSquareException
  ```

- 对表示特殊结果的*未检查*异常，Java 允许但不要求 `throws` 子句。但这种情况下，最好把它从 `throws` 子句中省去，以免误导人类程序员，让人以为它是已检查异常。例如，假设你把 `EmptyQueueException` 定义为未检查异常，那就应该用 `@throws` 写文档，但不把它写进方法签名：

  ```java
  /**
  * Pops a value from this queue.
  * @return next value in the queue, and removes the value from the queue
  * @throws EmptyQueueException if this queue is empty
  */
  int pop()
  ```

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

**抛出所有的 Thing！（Throw all the things!）**

看下面这段分析一些 `Thing` 对象的代码：

```java
static Set<Thing> allTheThings;

static void analyzeEverything() {
    analyzeThings();
}

static void analyzeThings() {
    try {
        for (Thing t : allTheThings) {
            analyzeOneThing(t);
        }
    } catch (AnalysisException ae) {
        return;
    }
}

static void analyzeOneThing(Thing t) throws AnalysisException {
    // ...
    // ... 可能会越过某个列表的末尾
    // ...
}
```

`AnalysisException` 是一个**已检查**异常。调用 `analyzeEverything` 可能抛出下面哪些异常？（选出所有适用项）

- `IndexOutOfBoundsException`
- `IOException`
- `NullPointerException`
- `AnalysisException`
- `OutOfMemoryError`

<details>
<summary>答案</summary>

IndexOutOfBoundsException、NullPointerException、OutOfMemoryError。`analyzeThings` 里的 catch 只捕获 `AnalysisException`，这三个未检查异常都能从它眼皮底下溜走：`analyzeOneThing` 的注释提示它可能抛 `IndexOutOfBoundsException`；若 `allTheThings` 为 null 或集合里有 null 元素，会抛 `NullPointerException`；任何分配内存的代码都可能抛 `OutOfMemoryError`。`IOException` 不可能——它是已检查异常，必须声明才会出现，而这里没有任何方法声明它。`AnalysisException` 也逃不出去：`analyzeOneThing` 抛出的每一个 `AnalysisException` 都被 `analyzeThings` 捕获并吞掉了。

</details>

---

**一件可怕的事（A terrible thing）**

再次调用 `analyzeEverything`……如果 `analyzeOneThing` 在执行中抛出了 `AnalysisException`，可能出现什么情况？（选出所有适用项）

- 程序可能终止，并把 `AnalysisException` 显示为原因
- 我们可能没有对 `allTheThings` 里的所有 `Thing` 对象都调用 `analyzeOneThing`
- 我们可能对某些 `Thing` 对象多次调用 `analyzeOneThing`

<details>
<summary>答案</summary>

只有第二项。`AnalysisException` 被捕获后，`analyzeThings` 立即返回，循环就此中断，排在后面的 `Thing` 再也不会被分析。程序不会终止或显示异常——异常被悄悄吞掉了；循环也不会重复调用——它只是提前结束。

</details>

## 小结

收尾之前，用最后一个例子检查一下你的理解：

#### 阅读练习

**Scrabble 1**

假设我们正在编写下面的方法……

```java
/**
 * @param tiles     a string of 7 uppercase letters.
 * @param crossings contains only uppercase letters, without duplicates.
 * @return a list of words where each word can be made by taking
 *         letters from tiles and at most 1 letter from crossings.
 */
public static List<String> scrabble(String tiles, String crossings) {
    if (tiles.length() != 7) { throw new RuntimeException(); }
    return new ArrayList<>();
}
```

哪些部分属于 `scrabble` 的**后置条件**？（选出所有适用项）

- `tiles` 只含大写字母
- `crossings` 没有重复字母
- `scrabble` 接收两个参数
- `scrabble` 返回一个字符串列表

哪些部分属于 `scrabble` 的**前置条件**？（选出所有适用项）

- `tiles` 的长度为 7
- `crossings` 是由大写字母组成的字符串
- `scrabble` 的两个参数类型是 String 和 String
- `scrabble` 返回一个空的 ArrayList

<details>
<summary>答案</summary>

后置条件：只有「`scrabble` 返回一个字符串列表」。返回类型是 Java 能静态检查的后置条件部分（`@return` 描述的完整后置条件也属于这一类，只是不在选项里）；前三项分别来自 `@param` 的约束和参数个数，都属于前置条件。

前置条件：前三项都对。「长度为 7」来自 `@param tiles` 写的「7 个大写字母」；大写字母约束来自 `@param crossings`；参数个数和类型属于签名中的前置条件部分。「返回一个空的 ArrayList」是这段实现的行为，规格说明从未承诺——恰恰相反，`@return` 承诺返回能拼出的单词列表。

</details>

---

**Scrabble 2**

下面哪些是规格说明中**由 Java 静态检查**的部分？（选出所有适用项）

- `tiles` 是由大写字母组成的字符串
- `crossings` 没有重复字母
- 当 `tiles.length() != 7` 时，`scrabble` 抛出 RuntimeException
- `scrabble` 接收两个参数

`scrabble` 的实现满足它的规格说明吗？（单选）

- 满足
- 不满足，因为它在 `tiles` 长度非法时抛出 RuntimeException
- 不满足，因为即使传入的 `tiles` 和 `crossings` 能拼出合法单词，它也返回空的结果列表

<details>
<summary>答案</summary>

第一问：只有「`scrabble` 接收两个参数」。参数个数和类型由编译器静态检查；字符串内容和有没有重复是运行时的值，静态检查管不到；抛异常更是运行时行为。

第二问：选最后一项。`@return` 承诺返回所有可由 `tiles` 的字母加上至多一个 `crossings` 的字母拼出的单词，而实现永远返回空的 `ArrayList`——只要输入能拼出至少一个合法单词，空列表就违反了后置条件。长度不对时抛 `RuntimeException` 并不违规：那种调用违反了前置条件，实现本来就不受后置条件约束。

</details>

规格说明在模块的实现者与客户端之间充当一道关键的防火墙。它让分开开发成为可能：客户端可以自由编写使用模块的代码，而无需阅读模块的源代码；实现者也可以自由编写实现模块的代码，而无需知道它将如何被使用。

我们来回顾规格说明如何服务于本课程的主要目标：

- **远离 bug**。好的规格说明清楚地记录了客户端与实现者相互依赖的共同假设。bug 常常源于接口处的不一致，而规格说明的存在能减少这种不一致。在规格说明中使用机器可检查的语言特性（如静态类型和异常），而不是只靠人读的注释，还能进一步减少 bug。

- **易于理解**。简短的规格说明比实现本身更易理解，也免得别人非读代码不可。

- **易于变更**。规格说明在代码的不同部分之间建立合同，只要继续满足合同的要求，这些部分就能独立变更。

## 更多练习

如果想对本篇阅读涵盖的概念做更多练习，可以访问[题库](https://qable.mit.edu:8001/practice.html#Specs)。题目由往届学生和教师编写，仅供复习之用——做题不会影响你的课程成绩。

协作撰写，贡献者：Saman Amarasinghe、Adam Chlipala、Srini Devadas、Michael Ernst、Max Goldman、John Guttag、Daniel Jackson、Rob Miller、Martin Rinard、Armando Solar-Lezama。本作品依 [CC BY-SA 4.0](http://creativecommons.org/licenses/by-sa/4.0/) 许可发布。

MIT EECS

2021 春季课程网站存档　|　最新网站见 [mit.edu/6.031](http://web.mit.edu/6.031/)　|　[无障碍声明](http://accessibility.mit.edu/)
