# [Reading 4: 代码评审](https://web.mit.edu/6.031/www/sp21/classes/04-code-review/)

> 你必须在课前一晚美东时间 22:00 之前完成本篇阅读中的练习。

#### Java Tutor 练习

继续在 Java 上取得进展，完成 Java Tutor 中接下来的三个类别：

![Eclipse 窗口](assets/04-code-review/small-eclipse-window.png)

- ✓ More Primitive Types（更多原始类型）1/1
- ✓ More Strings（更多字符串）1/1
- ✓ Variables（变量）1/1

**6.031 中的软件**

| 远离 bug | 易于理解 | 易于变更 |
| :--- | :--- | :--- |
| 今天正确，在未知的将来也正确。 | 与未来的程序员（包括未来的你）清晰地沟通。 | 设计上能适应变更，无需重写。 |

**目标**

在今天的课程中，我们将练习：

- 代码评审：阅读并讨论别人编写的代码
- 良好编码的通用原则：无论编程语言和程序用途是什么，每次代码评审都值得留意的内容

---

## 代码评审

代码评审是指由并非代码原作者的人，仔细、系统地研读源代码。它类似于给论文做校对。

代码评审实际上有两个目的：

- **改进代码。**发现 bug、预见潜在的 bug、检查代码是否清晰，并检查它是否符合项目的风格标准。
- **提升程序员。**代码评审是程序员相互学习、相互传授的重要途径：新的语言特性、项目设计或编码规范的变更、新的技术，都可以借此交流。在开源项目中尤其如此，许多讨论就发生在代码评审的过程中。

Apache、[Mozilla](http://blog.humphd.org/vocamus-1569/?p=1569) 等开源项目广泛实践代码评审，工业界也是如此。例如，在 [Google 的代码评审流程](https://google.github.io/eng-practices/review/)中，必须先由另一位工程师在代码评审中签字认可，才能把代码推送进主仓库。

代码评审为什么用得这么广？软件开发流程方面的主张很多（有些带着 Agile、Scrum 之类的流行词），但代码评审是有充分证据表明确实有效的实践。[Hillel Wayne](https://twitter.com/hillelogram/status/1120495752969641986) 收集了一些研究亮点：代码评审能发现 70-90% 的软件缺陷；Google 和 Microsoft 的绝大多数软件工程师都认为它有价值、值得做。

在 6.031 中，我们会在问题集里做代码评审，具体见课程网站上的 [Code Reviewing 文档](https://web.mit.edu/6.031/www/sp21/general/code-review.html)。

---

### 风格标准

多数公司和大型项目都有编码风格标准。这些标准可以细致到规定空白（缩进多深）以及花括号、圆括号的位置。这类问题常常引发[圣战](http://www.outpost9.com/reference/jargon/jargon_23.html#TAG897)（holy war），因为它们最终只是品味和风格之争。

6.031 没有官方风格指南。如果你刚学 Java、想要一份参考，[Google Java Style](http://google.github.io/styleguide/javaguide.html) 使用广泛，可读性好，值得借鉴，尤其有如下规则：

```java
if (isOdd(n)) {
    n = 3*n + 1;
}
```

- 关键字（`if`）后留一个空格，函数名（`isOdd`）后不留
- `{` 放在行尾，`}` 单独占一行
- 所有代码块都用 `{`…`}` 包起来，即使是空块或只有一条语句的块

Eclipse 自带自动格式化工具（*Source* → *Format*），默认规则与 Google 风格相近。

但在这门课上，我们不会规定你的花括号该放哪。这是每个程序员应有的个人决定。不过，保持自身一致很重要，遵循所在项目的约定则*非常*重要。如果你每碰到一个模块，就把它重排成自己的个人风格，队友会恨你，而且恨得有理。要有团队精神。

不过，有些规则相当合理，而且比摆放花括号更直接地指向我们的三大特性。本文余下部分讨论其中一些规则，至少是课程进行到当前阶段还相关的那些——目前我们主要在写基础的 Java。评审其他同学的代码时、检视自己的代码寻求改进时，都应当开始留意这些内容。但这并不是代码风格指南的完整清单。本学期稍后还会讨论更多主题——规格说明、带表示不变量的抽象数据类型、并发与线程安全——它们随后都会成为代码评审的素材。

---

### 坏味道示例 #1

程序员常说糟糕的代码有一种需要清除的「坏味道」（bad smell）；「代码卫生」（code hygiene）是它的另一种说法。先来看一段有坏味道的代码。

```java
public static int dayOfYear(int month, int dayOfMonth, int year) {
    if (month == 2) {
        dayOfMonth += 31;
    } else if (month == 3) {
        dayOfMonth += 59;
    } else if (month == 4) {
        dayOfMonth += 90;
    } else if (month == 5) {
        dayOfMonth += 31 + 28 + 31 + 30;
    } else if (month == 6) {
        dayOfMonth += 31 + 28 + 31 + 30 + 31;
    } else if (month == 7) {
        dayOfMonth += 31 + 28 + 31 + 30 + 31 + 30;
    } else if (month == 8) {
        dayOfMonth += 31 + 28 + 31 + 30 + 31 + 30 + 31;
    } else if (month == 9) {
        dayOfMonth += 31 + 28 + 31 + 30 + 31 + 30 + 31 + 31;
    } else if (month == 10) {
        dayOfMonth += 31 + 28 + 31 + 30 + 31 + 30 + 31 + 31 + 30;
    } else if (month == 11) {
        dayOfMonth += 31 + 28 + 31 + 30 + 31 + 30 + 31 + 31 + 30 + 31;
    } else if (month == 12) {
        dayOfMonth += 31 + 28 + 31 + 30 + 31 + 30 + 31 + 31 + 30 + 31 + 31;
    }
    return dayOfMonth;
}
```

接下来几节和几道练习会逐一挑出这个代码示例中的具体坏味道。

---

### 不要重复自己（DRY）

重复的代码危及「远离 bug」这一目标。如果两处存在相同或高度相似的代码，根本的风险是：两份拷贝里有同一个 bug，而维护者只修了其中一处，漏掉了另一处。

要像避免不看路就横穿马路那样避免重复。复制粘贴是诱惑极大的编程工具，每次用它，都应该感到一丝危险掠过脊背。复制的代码块越长，风险越大。

[Don't Repeat Yourself](http://en.wikipedia.org/wiki/Don't_repeat_yourself)（不要重复自己），简称 DRY，已成为程序员的信条。

`dayOfYear` 示例中充满了相同的代码。你会如何用 DRY 原则消除它们？

#### 阅读练习

##### 不要重复自己

`dayOfYear()` 中有一部分重复是重复出现的值。四月的天数在 `dayOfYear()` 里写了几次？

<details>
<summary>答案</summary>

8 次。四月有 30 天，这个 30 作为加数出现在 `month == 5` 到 `month == 12` 的每一个分支里——每往后一个月，就要把四月的天数再写一遍。这就是「重复出现的值」：同一个值被反复手写，而不是存进一个具名常量或数组。

</details>

---

##### 不要重复自己

重复代码有害的一个原因是：重复代码里的问题必须在多处修复，而不只在一处。假设历法改变，二月真的有 30 天而不是 28 天，这段代码里有几个数字必须修改？

<details>
<summary>答案</summary>

10 个。`month == 3` 分支里手工算出的 59（31+28）、`month == 4` 分支里的 90（31+28+31），以及 `month == 5` 到 `month == 12` 每个分支中显式写出的 28（共 8 处），全都编码着二月的天数。历法一变，这 10 个数字都要跟着改，漏掉任何一处都是 bug。

</details>

---

##### 不要重复自己

代码中的另一类重复是 `dayOfMonth+=`。假设有一个数组：
`int[] monthLengths = new int[] { 31, 28, 31, 30, ..., 31 };`
用下列哪个代码框架（skeleton）能充分 DRY 这段代码，使 `dayOfMonth+=` 只出现一次？

- `for (int m = 1; m < month; ++m) { ... }`
- `switch (month) { case 1: ...; break; case 2: ...; break; ... }`
- `while (m < month) { ...; m += 1; }`
- `if (month == 1) { ... } else { ... dayOfYear(month-1, dayOfMonth, year) ... }`

<details>
<summary>答案</summary>

`for` 循环、`while` 循环和递归的 `if`/`else` 框架都可以。前两者都能写成「遍历 1 到 month-1 的各月，累加 `monthLengths[m]`」，`dayOfMonth+=` 自然只出现一次。递归框架同样可行，例如 `dayOfYear(month, dayOfMonth, year) = dayOfYear(month-1, dayOfMonth, year) + monthLengths[month-1]`，把每月天数加一遍的操作也只写一次。`switch` 框架则做不到：每个 `case` 仍要各写一份代码，重复原样保留。

</details>

---

### 在需要处写注释

优秀的软件开发者会在代码中写注释，而且写得明智而克制。好的注释应当让代码更易于理解、更远离 bug（因为重要的假设都记录在案）、也更易于变更。

一类关键的注释是规格说明：它出现在方法或类的上方，记录方法或类的行为。在 Java 中，惯例是写成 Javadoc 注释，即以 `/**` 开头并包含 `@` 语法，例如方法的 `@param` 和 `@return`。下面是一个规格说明的例子：

```java
/**
 * Compute the hailstone sequence.
 * See http://en.wikipedia.org/wiki/Collatz_conjecture#Statement_of_the_problem
 * @param n starting number of sequence; requires n > 0.
 * @return the hailstone sequence starting at n and ending with 1.
 *         For example, hailstone(3)=[3,10,5,16,8,4,2,1].
 */
public static List<Integer> hailstoneSequence(int n) {
    ...
}
```

规格说明记录假设。前面已经几次提到规格说明，后续阅读还会详细讨论。

另一类关键注释标明代码的出处：这段代码是从别处复制或改写而来的。对职业软件开发者来说这一点至关重要；按照 [6.031 协作规范](https://web.mit.edu/6.031/www/sp21/general/collaboration.html)，改写网上找到的代码时也必须注明出处。例如：

```java
// 把一个网页读进字符串
// 参见 http://stackoverflow.com/questions/4328711/read-url-to-string-in-few-lines-of-java-code
String mitHomepage = new Scanner(new URL("http://www.mit.edu").openStream(), "UTF-8").useDelimiter("\\A").next();
```

注明出处的原因之一是避免侵犯版权。Stack Overflow 上的小段代码通常属于公有领域，但从其他来源复制的代码可能是专有的，或受制于更严格的其他开源许可证。原因之二是代码会过时：这段代码所出自的 [Stack Overflow 回答](http://stackoverflow.com/questions/4328711/read-url-to-string-in-few-lines-of-java-code)，从首次回答至今已演化了很多。

有些注释很糟糕，也没有必要。例如，把代码逐字直译成英文的注释无助于理解，因为应当假定读者至少懂 Java：

```java
while (n != 1) { // 检查 n 是否为 1   （不要写这样的注释！）
   ++i; // i 自增
   l.add(n); // 把 n 加入 l
}
```

但晦涩的代码应当加注释：

```java
int sum = n*(n+1)/2;  // 高斯求 1...n 之和的公式

// 这里用了 sin x ≈ x 的近似，只在 x 很小时成立
double moonDiameterInMeters = moonDistanceInMeters * apparentAngleInRadians;
```

[`dayOfYear` 代码](https://web.mit.edu/6.031/www/sp21/classes/04-code-review/#dayOfYear)需要一些注释——你会加在哪里？例如，`month` 的范围是 0 到 11 还是 1 到 12，你会在哪里说明？

#### 阅读练习

##### 在需要处写注释

哪些注释是对代码的有用补充？逐条独立考虑每条注释，就当其他注释不存在。

```java
/**
 * @param month month of the year, where January=1 and December=12  [C1]
 */
public static int dayOfYear(int month, int dayOfMonth, int year) {
    if (month == 2) {      // 我们在二月  [C2]
        dayOfMonth += 31;  // 加上一月已经过去的天数  [C3]
    } else if (month == 3) {
        dayOfMonth += 59;  // 此处 month 是 3  [C4]
    } else if (month == 4) {
        dayOfMonth += 90;
    }
    ...
    } else if (month == 12) {
        dayOfMonth += 31 + 28 + 31 + 30 + 31 + 30 + 31 + 31 + 30 + 31 + 31;
    }
    return dayOfMonth; // 答案  [C5]
}
```

- C1
- C2
- C3
- C4
- C5

<details>
<summary>答案</summary>

有用的注释是 **C1** 和 **C3**。

- **C1** 是规格说明式的 Javadoc：它记录了 `month` 参数的取值约定——一月为 1、十二月为 12。这个假设从代码本身读不出来，正需要注释来补。
- **C3** 解释了数字 31 的来历：它是「一月已经过去的天数」。把魔法数字和它的含义对应起来，读者才能看懂这行代码在算什么。
- **C2** 只是把 `month == 2` 复述一遍，懂 Java 的读者不需要这种翻译。
- **C4** 同样只是复述 `else if (month == 3)`，没有增加任何信息。
- **C5** 给 `return` 语句贴上「答案」的标签，毫无价值。

</details>

---

### 快速失败

*快速失败*（failing fast）是指代码应当尽早暴露自己的 bug。问题被观察到的时机越早（离原因越近），就越容易找到并修复。正如我们在[第一篇阅读](https://web.mit.edu/6.031/www/sp21/classes/01-static-checking/#static_checking_dynamic_checking_no_checking)中看到的：静态检查失败得比动态检查早，动态检查又早于产生一个可能破坏后续计算的错误答案。

`dayOfYear` 函数不满足快速失败——参数顺序传错时，它会不动声色地返回错误答案。实际上，就 `dayOfYear` 的设计而言，非美国人很可能按错误的顺序传参！它需要更多检查——要么静态检查，要么动态检查。

#### 阅读练习

##### 快速失败

```java
public static int dayOfYear(int month, int dayOfMonth, int year) {
    if (month == 2) {
        dayOfMonth += 31;
    } else if (month == 3) {
        dayOfMonth += 59;
    } else if (month == 4) {
        dayOfMonth += 90;
    } else if (month == 5) {
        dayOfMonth += 31 + 28 + 31 + 30;
    } else if (month == 6) {
        dayOfMonth += 31 + 28 + 31 + 30 + 31;
    } else if (month == 7) {
        dayOfMonth += 31 + 28 + 31 + 30 + 31 + 30;
    } else if (month == 8) {
        dayOfMonth += 31 + 28 + 31 + 30 + 31 + 30 + 31;
    } else if (month == 9) {
        dayOfMonth += 31 + 28 + 31 + 30 + 31 + 30 + 31 + 31;
    } else if (month == 10) {
        dayOfMonth += 31 + 28 + 31 + 30 + 31 + 30 + 31 + 31 + 30;
    } else if (month == 11) {
        dayOfMonth += 31 + 28 + 31 + 30 + 31 + 30 + 31 + 31 + 30 + 31;
    } else if (month == 12) {
        dayOfMonth += 31 + 28 + 31 + 30 + 31 + 30 + 31 + 31 + 30 + 31 + 31;
    }
    return dayOfMonth;
}
```

假设日期是 2019 年 2 月 9 日。这一天 `dayOfYear()` 的正确结果是 40，因为它是当年的第 40 天。

人们书写日期的方式多种多样，日期库表示日期的方式也各不相同。程序员过往的经验很容易导致对 `dayOfYear()` 的参数做出错误假设。

下面是程序员为表示 2019 年 2 月 9 日而调用 `dayOfYear()` 的几种可能写法。哪些写法有 bug？bug 会导致静态错误、动态错误，还是错误答案？

**1**

```java
dayOfYear(2, 9, 2019)
```

- 静态错误
- 动态错误
- 无错误，但答案错误
- 没有 bug，答案正确

**2**

```java
dayOfYear(1, 9, 2019)
```

- 静态错误
- 动态错误
- 无错误，但答案错误
- 没有 bug，答案正确

**3**

```java
dayOfYear(9, 2, 2019)
```

- 静态错误
- 动态错误
- 无错误，但答案错误
- 没有 bug，答案正确

**4**

```java
dayOfYear("February", 9, 2019)
```

- 静态错误
- 动态错误
- 无错误，但答案错误
- 没有 bug，答案正确

**5**

```java
dayOfYear(2019, 2, 9)
```

- 静态错误
- 动态错误
- 无错误，但答案错误
- 没有 bug，答案正确

**6**

```java
dayOfYear(2, 2019, 9)
```

- 静态错误
- 动态错误
- 无错误，但答案错误
- 没有 bug，答案正确

<details>
<summary>答案</summary>

1. **没有 bug，答案正确**：`month=2`、`dayOfMonth=9`，加上一月的 31 天，返回 40。
2. **无错误，但答案错误**：`month=1` 落不进任何分支，直接返回 9。程序员想要的可能是「二月从 0 开始计数」的写法，得到的是 1 月 9 日。
3. **无错误，但答案错误**：这是「日在前、月在后」的欧式写法，`month=9`、`dayOfMonth=2`，返回 245。
4. **静态错误**：`month` 形参是 `int`，传入 `String` 无法通过编译。
5. **无错误，但答案错误**：这是「年在前」的写法，`month=2019` 落不进任何分支，返回 2。
6. **无错误，但答案错误**：月份对了，但 `dayOfMonth=2019`，返回 2019+31=2050。

注意后四种写法都不触发任何静态或动态检查——这正是本节所说「不快速失败」的代价：参数顺序传错时，函数不动声色地给出错误答案。

</details>

---

##### 更快失败

以下设计改动（各自单独考虑）中，哪些能让代码在参数顺序传错时失败得更快？

```java
public static int dayOfYear(String month, int dayOfMonth, int year) {
    ...
}
```

- 不能更快失败
- 更快失败（静态错误）
- 更快失败（动态错误）

```java
public static int dayOfYear(int month, int dayOfMonth, int year) {
    if (month < 1 || month > 12) {
        return -1;
    }
    ...
}
```

- 不能更快失败
- 更快失败（静态错误）
- 更快失败（动态错误）

```java
public static int dayOfYear(int month, int dayOfMonth, int year) {
    if (month < 1 || month > 12) {
        throw new IllegalArgumentException();
    }
    ...
}
```

- 不能更快失败
- 更快失败（静态错误）
- 更快失败（动态错误）

```java
public enum Month { JANUARY, FEBRUARY, MARCH, ..., DECEMBER };
public static int dayOfYear(Month month, int dayOfMonth, int year) {
    ...
}
```

- 不能更快失败
- 更快失败（静态错误）
- 更快失败（动态错误）

```java
public static int dayOfYear(int month, int dayOfMonth, int year) {
    if (month == 1) {
        ...
    } else if (month == 2) {
        ...
    }
    ...
    } else if (month == 12) {
        ...
    } else {
        throw new IllegalArgumentException("month out of range");
    }
}
```

- 不能更快失败
- 更快失败（静态错误）
- 更快失败（动态错误）

<details>
<summary>答案</summary>

按代码块顺序：

1. **更快失败（静态错误）**。参数顺序传错时（例如日、月颠倒或年放在最前），第一个实参是 `int`，而形参要求 `String`，编译器直接拒绝。
2. **不能更快失败**。越界时只是悄悄返回 -1，并没有失败。调用方拿到一个哨兵值继续往下算，bug 依旧被掩盖——这正是「返回错误答案」的另一种形式。
3. **更快失败（动态错误）**。月份越界立刻抛出 `IllegalArgumentException`，问题在离原因最近的地方暴露。
4. **更快失败（静态错误）**。任何把 `int` 传给 `Month` 形参的错误顺序调用都无法通过编译，何况枚举本身还保证了月份值合法。
5. **更快失败（动态错误）**。与第 3 种同理：落进最后的 `else` 就抛异常，而不是返回错误答案。

</details>

### 避免魔法数字

计算机科学有个笑话：计算机科学家只认识 0 和 1，偶尔还有 2。

其余常量都被称为[魔法数字](https://en.wikipedia.org/wiki/Magic_number_(programming)#Unnamed_numerical_constants)，因为它们仿佛凭空出现，没有任何解释。

解释一个数字的办法之一是加注释，但远更好的办法是把它声明为具名常量，起一个清晰的好名字。

`dayOfYear` 中满是魔法数字，正好用来说明应当避免它们的几个理由：

- **数字不如名字易读。**在 `dayOfYear` 中，月份值 2、…、12 若写成 `FEBRUARY`、…、`DECEMBER`，会易读得多。
- **常量将来可能需要修改。**用具名常量，而不是在多处重复字面量数字，更易于变更。
- **常量可能依赖其他常量。**在 `dayOfYear` 中，神秘的 59 和 90 是尤其有害的例子。它们不仅没有注释、没有说明，实际上还是程序员*手工计算*的结果——把某些月份的天数加起来。这更难理解、更难应对变更，也无疑更不远离 bug。不要把手工算出的数字硬编码进代码，而应使用具名常量，让它以其他具名常量明确地算出这种关系。

那么看似恒定不变的常量呢？比如 π、三角形内角和、引力常数 `G`。不依赖其他常量的数学、物理基本常数，也有必要命名吗？首先，数字本身可能难以精确书写，多处重复并不远离 bug。`3.14159265358979323846` 和 `3.1415926538979323846` 哪个是对的，一眼能看出来吗？其次，即便是这些数字，也编码着将来可能改变的设计决策，比如精度的位数、度量的单位。设计决策一变，具名常量更易于跟着改。

如果代码里出现大量魔法数字，这可能是一个信号：应当退一步，把这些数字当作*数据*而不是具名常量，放进能让代码更简单的数据结构里。对 `dayOfYear` 来说，各月份的天数（30、31、28 等）若改存进数组、列表或映射之类的数据结构，例如 `MONTH_LENGTH[month]`，会更易读，也更符合 DRY。

#### 阅读练习

##### 避免魔法数字

在下面的代码中：

```java
if (month == 2) { ... }
```

一个正常的程序员对魔法数字 2 的含义，可能做何合理假设？

- 2 可能表示一月
- 2 可能表示二月
- 2 可能表示三月
- 2 可能表示公元 2 年

<details>
<summary>答案</summary>

「二月」和「三月」都是合理假设。月份从 1 开始计数时，2 是二月；不少日期库（例如 Java 旧的 `Calendar` 类）月份从 0 开始计数，此时 2 是三月。代码本身没有说明采用哪种约定，这正是魔法数字的问题。2 表示一月或公元 2 年则缺乏依据：变量名是 `month`，比较对象自然是月份，而无论哪种计数惯例，2 都不会是一月。

</details>

---

##### 想当然会怎样（What happens when you assume）

假设你在读一段代码，它用到了一个你不熟悉的海龟绘图库，看到了这行代码：

```java
turtle.rotate(3);
```

只看这一行（不查文档），对数字 3 的含义，你可能做出下列哪些假设？

- 3 可能表示顺时针 3 度
- 3 可能表示逆时针 3 度
- 3 可能表示顺时针 3 弧度
- 3 可能表示转 3 整圈

<details>
<summary>答案</summary>

前三个都可能。角度的单位（度还是弧度）和旋转的方向（顺时针还是逆时针）都没有写出来，任何一种组合都是说得通的猜测——这正是这个魔法数字危险的地方。「转 3 整圈」不太可能是合理假设：海龟转 3 整圈等于回到原方向，一个以整圈为单位的 `rotate` 接口几乎没有意义。这也说明为什么应写成 `turn(THREE_DEGREES_CLOCKWISE)` 这样的具名常量或方法。

</details>

---

##### 用名字代替数字

考虑这段代码，它的本意是画一个正五边形：

```java
for (int i = 0; i < 5; ++i) {
    turtle.forward(36);
    turtle.turn(72);
}
```

这段代码里的魔法数字使它三项代码质量标准全部不达标：不远离 bug（SFB）、不易于理解（ETU）、不易于变更（RFC）。

对下列每种改写，判断它改进了 SFB、ETU、RFC 中的哪几项，还是都没有改进。

**1**

```java
final int five = 5;
final int thirtySix = 36;
final int seventyTwo = 72;
for (int i = 0; i < five; ++i) {
    turtle.forward(thirtySix);
    turtle.turn(seventyTwo);
}
```

- 没有改进（甚至更糟）
- 更远离 bug
- 更易于理解
- 更易于变更

**2**

```java
int[] numbers = new int[] { 5, 36, 72 };
for (int i = 0; i < numbers[0]; ++i) {
    turtle.forward(numbers[1]);
    turtle.turn(numbers[2]);
}
```

- 没有改进（甚至更糟）
- 更远离 bug
- 更易于理解
- 更易于变更

**3**

```java
int x = 5;
for (int i = 0; i < x; ++i) {
    turtle.forward(36);
    turtle.turn(360.0 / x);
}
```

- 没有改进（甚至更糟）
- 更远离 bug
- 更易于理解
- 更易于变更

**4**

```java
final double oneRevolution = 360.0;
final int numSides = 5;
final int sideLength = 36;
for (int i = 0; i < numSides; ++i) {
    turtle.forward(sideLength);
    turtle.turn(oneRevolution / numSides);
}
```

- 没有改进（甚至更糟）
- 更远离 bug
- 更易于理解
- 更易于变更

<details>
<summary>答案</summary>

1. **没有改进（甚至更糟）**。`five`、`thirtySix`、`seventyTwo` 只是把数字拼成单词，没有说出它们的含义；换成六边形时仍要同时改名字和数值，反而多了几行噪音。
2. **没有改进（甚至更糟）**。把三个互不相关的数字塞进一个数组，再用 `numbers[0]`、`numbers[1]`、`numbers[2]` 取值——魔法数字变成了魔法下标，可读性更差，改起来也没省事。
3. **更远离 bug、更易于变更，但没有更易于理解**。转角改成 `360.0 / x` 之后，边数与转角的对应关系由代码自己维护：把 `x` 改成 6，转角自动变成 60 度，不会出现「改了边数忘了改转角」的 bug。但 `x` 这个名字什么也没说，`36` 也还是魔法数字，理解上没有获益。
4. **三项全部改进**。`numSides`、`sideLength`、`oneRevolution` 说出每个数字的含义（易于理解），转角由 `oneRevolution / numSides` 算出，边数与转角不会再脱节（远离 bug），画别的正多边形只需改 `numSides` 和 `sideLength`（易于变更）。

</details>

---

##### 时隐时现

下列哪几行代码中的 `0` 是魔法数字？

- `for (int i = 0; i < total; ++i) { ... }`
- `if (date.getMonth() == 0) { ... }`
- `if (list.size() == 0) { ... }`
- `int count = 0;`
- `setSortingAlgorithm(0);`

<details>
<summary>答案</summary>

第 2 行和第 5 行的 `0` 是魔法数字。`date.getMonth() == 0` 里的 0 实际指一月，读者必须先知道这个库的月份从 0 计数才能看懂——应写成具名常量或直接用库提供的 `JANUARY`。`setSortingAlgorithm(0)` 里的 0 在选某种排序算法，含义完全无从得知。其余三行的 0 都是惯例用法：循环计数器从 0 起、清零计数变量、`size() == 0` 判断空列表，含义一望即知，不必命名。

</details>

---

### 每个变量只有一个用途

在 `dayOfYear` 示例中，参数 `dayOfMonth` 被复用来计算一个截然不同的值——函数的返回值，而它并不是月中第几天。

不要复用参数，也不要复用变量。变量在编程中并不稀缺：尽管放心引入，起好名字，不再需要时就不要再用。如果一个变量前几行还表示一个意思，几行之后突然变了含义，读者会被弄糊涂。

这不仅关乎易于理解，也关乎远离 bug 和易于变更。

方法参数尤其应当保持不被修改。（这对易于变更很重要——将来，方法的其他部分可能需要知道方法最初的参数是什么，所以计算过程中不应把它们覆盖掉。）给方法参数用 `final`，并尽量给其他变量也用上，是个好习惯。`final` 关键字表明该变量绝不应被重新赋值，Java 编译器会静态检查这一点。例如：

```java
public static int dayOfYear(final int month, final int dayOfMonth, final int year) {
    ...
}
```

---

### 坏味道示例 #2

`dayOfYear` 里有一个**潜在的**（latent）bug：它完全没有处理**闰年**。作为修复的一部分，假设我们写一个判断闰年的方法。

```java
public static boolean leap(int y) {
    String tmp = String.valueOf(y);
    if (tmp.charAt(2) == '1' || tmp.charAt(2) == '3' || tmp.charAt(2) == 5 || tmp.charAt(2) == '7' || tmp.charAt(2) == '9') {
        if (tmp.charAt(3)=='2'||tmp.charAt(3)=='6') return true; /*R1*/
        else
            return false; /*R2*/
    }else{
        if (tmp.charAt(2) == '0' && tmp.charAt(3) == '0') {
            return false; /*R3*/
        }
        if (tmp.charAt(3)=='0'||tmp.charAt(3)=='4'||tmp.charAt(3)=='8')return true; /*R4*/
    }
    return false; /*R5*/
}
```

这段代码里藏着哪些 bug？又有哪些我们已讨论过的风格问题？

#### 阅读练习

##### 模拟执行 2016

调用下面的代码会发生什么？

```java
leap(2016)
```

1. 在 R1 行返回 true
2. 在 R2 行返回 false
3. 在 R3 行返回 false
4. 在 R4 行返回 true
5. 在 R5 行返回 false
6. 程序启动前出错
7. 程序运行时出错

<details>
<summary>答案</summary>

选 1：在 R1 行返回 true。`"2016"` 的第 3 个字符是 `'1'`，命中外层条件；第 4 个字符 `'6'` 满足 `charAt(3)=='6'`，于是直接在 R1 行返回 true。碰巧 2016 确实是闰年，这次答对了。

</details>

---

##### 模拟执行 2017

调用下面的代码会发生什么？

```
leap(2017)
```

1. 在 R1 行返回 true
2. 在 R2 行返回 false
3. 在 R3 行返回 false
4. 在 R4 行返回 true
5. 在 R5 行返回 false
6. 程序启动前出错
7. 程序运行时出错

<details>
<summary>答案</summary>

选 2：在 R2 行返回 false。`"2017"` 的第 3 个字符同样是 `'1'`，进入内层；但第 4 个字符 `'7'` 既不是 `'2'` 也不是 `'6'`，于是在 R2 行返回 false。2017 年确实不是闰年，这个答案也是对的。

</details>

---

##### 模拟执行 2050

调用下面的代码会发生什么？

```
leap(2050)
```

1. 在 R1 行返回 true
2. 在 R2 行返回 false
3. 在 R3 行返回 false
4. 在 R4 行返回 true
5. 在 R5 行返回 false
6. 程序启动前出错
7. 程序运行时出错

<details>
<summary>答案</summary>

选 4：在 R4 行返回 true。注意此时 `leap()` 返回的是错误答案，因为 2050 *不是*闰年。

原因在于程序中一个隐蔽的 bug：表达式 `tmp.charAt(2) == 5` 本应是 `tmp.charAt(2) == '5'`。它没有把 2050 的第三个字符与 `'5'` 比较并命中，而是拿这个字符与*整数* `5` 比较。字符的值实际上等价于整数 53（字符 `'5'` 的 Unicode 值），所以比较失败，代码转入另一分支，产生了错误答案。

你可能会问，Java 为什么允许字符与整数比较——为什么这不是静态类型错误？确实应该是。如果拿 `String` 与整数比较，Java 确实会报类型错误。但由于历史原因（继承自 C 和 C++ 语言），Java 中的字符是数值类型，与 `int`、`long` 一样，需要时会自动转换为整数。静态类型没有在这里救我们，因为 Java 的类型系统在有些地方很弱，比如这种自动数值转换。

这次失败也可以归因于代码缺乏 DRY。它包含 12 处不同的字符比较（对某些 `k` 和 `c` 的 `charAt(k)=='c'`），重复代码这么多，每一处都是潜在的 bug 藏身之处。代码在 2016 年正确，并不能让我们对 2050 年有太多信心，因为这个函数的执行路径实在太多。

</details>

---

##### 模拟执行 10016

调用下面的代码会发生什么？

```
leap(10016)
```

1. 在 R1 行返回 true
2. 在 R2 行返回 false
3. 在 R3 行返回 false
4. 在 R4 行返回 true
5. 在 R5 行返回 false
6. 程序启动前出错
7. 程序运行时出错

<details>
<summary>答案</summary>

选 5：在 R5 行返回 false。这段代码之所以出错，是因为它只对四位数年份有效。它把 10016 当作 1001 年处理（`charAt(2)`、`charAt(3)` 取到的是字符串中间的两个数字），于是 10016 这个闰年被判成非闰年。注意，这段代码并不快速失败——遇到意外输入时，它只是给出错误答案。

</details>

---

##### 模拟执行 916

调用下面的代码会发生什么？

```
leap(916)
```

1. 在 R1 行返回 true
2. 在 R2 行返回 false
3. 在 R3 行返回 false
4. 在 R4 行返回 true
5. 在 R5 行返回 false
6. 程序启动前出错
7. 程序运行时出错

<details>
<summary>答案</summary>

选 7：程序运行时出错。这段代码假设年份恰好有 4 位。当年份不足 4 位时，`tmp.charAt(3)` 试图查看字符串中的第 4 个数字，会以动态错误失败（`StringIndexOutOfBoundsException`），就像索引越过 Python 字符串末尾会报错一样。

</details>

---

##### 魔法数字

这段代码里有多少个魔法数字？若有数字出现多次，每次出现都计入。

<details>
<summary>答案</summary>

24 个。每个形如 `tmp.charAt(k) == 'n'` 的表达式都含两个魔法数字：`k` 和 `n`。这样的表达式有 12 个，共 24 个魔法数字。

其中一些数字实际上是 `char` 类型而不是 `int` 类型，但常量的类型对魔法数字这个概念并不重要。字符和字符串常量同样可以是魔法数字，理由与数字常量相同：来历不明、在计算中的用途不明，或者隐藏着对其他常量的依赖。

</details>

---

##### DRY 改写

假设你写了这个辅助函数：

```
public static boolean isDivisibleBy(int number, int factor) { return number % factor == 0; }
```

如果把 `leap()` 重写为使用 `isDivisibleBy(year, ...)`，并正确遵循[**闰年算法**](http://en.wikipedia.org/wiki/Leap_year#Algorithm)，代码里会有多少个魔法数字？

<details>
<summary>答案</summary>

3 个：剩下的三个魔法数字是 4、100 和 400。重写后的方法可能如下：

```java
public static boolean isLeapYear(int year) {
    if (isDivisibleBy(year, 400)) return true;
    else if (isDivisibleBy(year, 100)) return false;
    else return isDivisibleBy(year, 4);
}
```

从某种意义上说，这些数字确实是**不可再约减的**魔法。它们是人为规定的修正值，最初源于太阳年与太阳日的比值，很难给 4、100、400 起有意义名字。这三个数也不容易从基本原理推导出来，因为它们由标准组织确定，而非由算法得出。只要这三个魔法数字只出现在 `isLeapYear` 内部、在程序其他任何地方都不重复，软件工程师多半会容忍它们。

</details>

---

### 起好名字

好的方法名和变量名既长又自描述。用更好的名字描述方法和变量、让代码本身更可读，往往就能完全省去注释。

例如，可以把下面这行

```java
int tmp = 86400;  // tmp 是一天中的秒数（不要这样写！）
```

改写为：

```java
final int secondsPerDay = 86400;
```

总的来说，`tmp`、`temp`、`data` 这类变量名很糟糕，是程序员极端懒惰的症状。每个局部变量都是临时的，每个变量都是数据，这些名字因此通常毫无意义。最好用更长、更具描述性的名字，让代码本身一读就懂。

遵循语言的词汇命名约定。Python 和 Java 中，类名通常以大写字母开头，变量名和方法名以小写字母开头。但把多词词组写成方法或变量名时，两种语言做法不同：Python 用 snake_case（下划线分隔词组中的各单词），Java 用 camelCase（首个单词之后的每个单词首字母大写，如 `startsWith`、`getFirstName`）。

Java 还用**大写**区分全局常量（`public static final`）与变量及局部常量。`static final` 常量用 `ALL_CAPS_WITH_UNDERSCORES`（全大写加下划线）。而方法内声明的局部变量，包括上文 `secondsPerDay` 这样的局部常量，则用 camelCaseNames（小驼峰）。

在任何语言中，方法名通常是**动词短语**，如 `getDate`、`isUpperCase`；变量名和类名通常是名词短语。选短词、求简洁，但避免缩写。例如，`message` 比 `msg` 清晰，`word` 比 `wd` 好得多。记住，课内和现实中的许多队友并非以英语为母语，缩写对他们来说更难读懂。

完全避免单字母变量名，除非按惯例一目了然。例如笛卡尔坐标用 `x`、`y`，`for` 循环里的整数变量用 `i`、`j`，都属此类。但如果只是按字母表随手取 `e`、`f`、`g`、`h` 这样的变量名，代码就会**极其**难读。

[Effectively Naming Software Thingies](https://medium.com/@rabinovichsagi/effectively-naming-software-thingies-fcea9d78a699) 一文就命名给出了极好的建议。Robert Martin 的 [*Clean Code*](https://lib.mit.edu/record/cat00916a/mit.001511591)（第 2 章）也强烈推荐。

`leap` 方法有糟糕的名字：方法名本身，以及局部变量名。你会改用哪些名字？

#### 阅读练习

##### 更好的方法名

```java
public static boolean leap(int y) {
    String tmp = String.valueOf(y);
    if (tmp.charAt(2) == '1' || tmp.charAt(2) == '3' || tmp.charAt(2) == 5 || tmp.charAt(2) == '7' || tmp.charAt(2) == '9') {
        if (tmp.charAt(3)=='2'||tmp.charAt(3)=='6') return true;
        else
            return false;
    }else{
        if (tmp.charAt(2) == '0' && tmp.charAt(3) == '0') {
            return false;
        }
        if (tmp.charAt(3)=='0'||tmp.charAt(3)=='4'||tmp.charAt(3)=='8')return true;
    }
    return false;
}
```

下列哪些是 `leap()` 方法的好名字？

1. leap
2. isLeapYear
3. IsLeapYear
4. is_divisible_by_4

<details>
<summary>答案</summary>

只有 `isLeapYear`。它读起来像一个疑问句，返回值自然就是答案，而且说清了判断的对象是闰年——正文也点过名，`leap` 这个名字本身就在待改之列。

`IsLeapYear` 在别的编程语言里或许是个好名字，但按 Java 惯例，只有类名才首字母大写。

`is_divisible_by_4` 不仅违反 Java 惯例（camelCase），而且层次太低，实际上也不准确，因为闰年的计算比能否被 4 整除更复杂。

</details>

---

##### 更好的变量名

下列哪些是 `leap()` 内 `tmp` 变量的好名字？

1. leapYearString
2. yearString
3. temp
4. secondsPerDay
5. s

<details>
<summary>答案</summary>

在这些选项中，`yearString` 最好。它说明了值的含义（年份）和类型（字符串），一眼读懂。

`leapYearString` 不准确，因为这个年份未必是闰年，现在就这幺称呼为时过早。

`temp` 和 tmp 一样糟糕。

`secondsPerDay` 完全不准确。复制粘贴代码常常产生这种脱离上下文的名字，这也是要避免复制粘贴的又一个理由。

当字符串变量真的泛指任意字符串、别无更具体的含义时，`s` 是常见命名。在这里它是个糟糕的选择，因为这个字符串与年份变量相关，含义更具体，理应配上具体的名字。

</details>

---

##### 省掉注释

重命名这个变量，让注释可以完全删掉：

```java
int a = 18;  // 这个变量保存你第一次可以投票的年龄
```

把 `a` 重命名为：

`minimumVotingAge`, `ageCanVote`, `votingAge`, ...

<details>
<summary>答案</summary>

凡是把注释里的信息装进名字的都行，例如 `minimumVotingAge`、`ageCanVote`、`votingAge`。

`age` 不包含注释里的全部信息（没有说明是「可以投票」的年龄）。`storesTheAgeWhenYouCanFirstVote` 则明显冗长过度。

</details>

---

##### 类型

好名字暗示着自己的类型——能表示哪类值。下列哪些名字向读者传达了类型信息？

1. b
2. bookTitle
3. date
4. getAge()
5. previous
6. tmp
7. widthInPixels

<details>
<summary>答案</summary>

`bookTitle`、`date`、`getAge()`、`widthInPixels` 传达了类型信息。

脱离上下文后，`b` 和 `previous` 传达不了任何信息，`tmp` 是这条准则的著名反面典型。其余名字都约束了可能的取值，尽管未必明确说明类型，比如 `widthInPixels` 是 `int` 还是 `float`。

用暗示类型的名字，对 Python、JavaScript 这类动态类型语言的可读性尤其有帮助，因为它们的变量声明没有静态类型。

把这个思路推向极端的编程实践是[匈牙利命名法](https://en.wikipedia.org/wiki/Hungarian_notation)（Hungarian notation）：它把类型编码进高度缩写的前缀，例如用 `arru8NumberList` 表示 8 位无符号整数数组，可读性代价很大。

</details>

### 用空白帮助读者

使用一致的缩进。[leap](https://web.mit.edu/6.031/www/sp21/classes/04-code-review/#leap) 示例在这一点上很糟糕，[dayOfYear](https://web.mit.edu/6.031/www/sp21/classes/04-code-review/#dayOfYear) 示例好得多。实际上，`dayOfYear` 把所有数字整齐排成了列，便于人工比较核对，是空白用得好的典范。

在代码行内部加空格，让代码更易读。leap 示例有些行挤在一起——应当加几个空格。

缩进绝不要用制表符（tab），只用空格字符。注意，我们说的是*字符*，不是按键。不是说永远不能按 Tab 键，而是按下 Tab 键时，编辑器不应往源文件里放入制表符。这条规则的理由是：不同工具对制表符的处理不同，有时展开成 4 个空格，有时 2 个，有时 8 个。在命令行运行 git diff，或在另一个编辑器里查看源代码时，缩进可能就完全乱了。就用空格。把编程编辑器设置为：按 Tab 键时插入空格字符。6.031 的 Eclipse 安装已经这样配置好了。

### 坏味道示例 #3

这是第三个坏味道代码示例，将用来说明本文余下的要点。

```java
public static int LONG_WORD_LENGTH = 5;
public static String longestWord;

public static void countLongWords(String text) {
    String[] words = text.split(' ');
    if (words.length == 0) {
        System.out.println("0");
        return;
    }
    int n = 0;
    longestWord = "";
    for (String word: words) {
        if (word.length() > LONG_WORD_LENGTH) ++n;
        if (word.length() > longestWord.length()) longestWord = word;
    }
    System.out.println(n);
}
```

### 不要使用全局变量

避免全局变量。先拆解一下我们所说的*全局变量*（global variable）。全局变量是：

- 一个*变量*：值可以改变的名字
- 而且是*全局的*：在程序任何地方都能访问、也能修改

[Global Variables Are Bad](http://c2.com/cgi/wiki?GlobalVariablesAreBad) 一文很好地列出了全局变量的种种危险。

在 Java 中，全局变量声明为 `public static`。`public` 修饰符让它处处可访问，`static` 意味着该变量只有一个实例。

不过，再加上一个修饰符，变成 `public static final`，并且变量的类型不可变，这个名字就成了全局*常量*。全局常量在程序任何地方都可读，但绝不会被重新赋值或修改，风险随之消失。全局常量很常见，也很有用。

总的来说，应当把全局变量转化为参数和返回值，或者放进调用方法所用的对象里。后续阅读会介绍许多这样的技术。

---

#### 阅读练习

##### 找出全局变量

在上面的坏味道示例 #3 中，下列哪些是全局变量？

- `countLongWords`
- `n`
- `LONG_WORD_LENGTH`
- `longestWord`
- `text`
- `word`
- `words`

<details>
<summary>答案</summary>

`LONG_WORD_LENGTH` 和 `longestWord`。二者都声明为 `public static`，程序里任何代码都能读、都能改——这正是全局变量的定义。`countLongWords` 是方法；`text` 是它的参数；`n`、`words`、`word` 都是方法内局部变量，只在 `countLongWords` 执行期间存在。

</details>

---

##### final 的效果

把变量变成常量（加上 `final` 关键字）可以消除全局变量的风险。对下列每个变量，加上 `final` 之后会怎样？注意它在坏味道示例 #3 中的用法。

`n`：

- 变成常量
- 没有变成常量
- 程序启动前出错
- 程序运行时出错

`LONG_WORD_LENGTH`：

- 变成常量
- 没有变成常量
- 程序启动前出错
- 程序运行时出错

`longestWord`：

- 变成常量
- 没有变成常量
- 程序启动前出错
- 程序运行时出错

`word`：

- 变成常量
- 没有变成常量
- 程序启动前出错
- 程序运行时出错

`words`：

- 变成常量
- 没有变成常量
- 程序启动前出错
- 程序运行时出错

<details>
<summary>答案</summary>

- `n`：**程序启动前出错**。它在循环里被 `++n` 重新赋值，声明为 `final` 后编译器会静态地拒绝这份代码。
- `LONG_WORD_LENGTH`：**变成常量**。它在整个示例中只被读取，从未重新赋值。
- `longestWord`：**程序启动前出错**。它在方法里被赋值两次（`longestWord = ""` 和 `longestWord = word`），`public static final` 变量不允许这样的赋值，编译无法通过。
- `word`：**变成常量**。Java 允许把增强 `for` 循环的循环变量声明为 `final`，每轮迭代都会得到一个新的常量。
- `words`：**变成常量**。它只在声明时赋值一次，之后只被读取。（注意变成常量的是这个引用，数组内容仍可变。）

</details>

### 快照图中的各类变量

画快照图时，区分不同种类的变量很重要：

- 方法内的*局部变量*
- 对象实例内的*实例变量*
  - 实例变量也称为 *field*（尤其在 Java 中）、*property*（TypeScript/JavaScript）、*成员变量*（C++）或*属性*（Python）。
- 与类关联的*静态变量*

局部变量在方法被调用时产生，方法返回时消失。如果同一方法有多个调用在进行（例如因为递归），每个调用都有各自独立的局部变量。

实例变量在对象用 `new` 创建时产生，在对象不再可访问、被垃圾回收后消失。每个对象实例都有自己的实例变量。

静态变量在程序启动时产生（更准确地说，是在包含该变量的类首次加载时，因为加载可能推迟），并在程序余下的生命期中一直存在。

下面这段简单的代码用到了全部三种变量：

```java
class Payment {
    public double value;
    public static double taxRate = 0.05;
    public static void main(String[] args) {
        Payment p = new Payment();
        p.value = 100;
        taxRate = 0.05;
        System.out.println(p.value * (1 + taxRate));
    }
}
```

在接下来两道练习中，你将构造一幅快照图，展示这个程序的状态。

#### 阅读练习

##### 画出堆

在下面的输入框里，用 Snapdown 画出含有变量 `p`、`taxRate` 以及它们所指的值的快照图。

打开 *Snapdown help sidebar*（Snapdown 帮助侧栏）可以查看 Snapdown 语法的细节——它是一门用文本画图的小语言。侧栏的前三节——*Primitives*、*Objects* 和 *Fields*——对本题有用。

**点此显示 Snapdown 帮助侧栏**

```
p -> (TODO)
taxRate -> "change me! am I even the correct type?"
```

<details>
<summary>答案</summary>

```
p -> (Payment value -> 100)
taxRate -> 0.05
```

`p` 指向堆上的一个 `Payment` 对象，其 `value` 字段是 100；`taxRate` 是原始值，不需要放进对象里——直接让变量指向 0.05 即可。注意 `taxRate` 的类型是 `double`，初给的字符串须换成数值。

</details>

---

##### 画出栈

变量 `p` 是 `main()` 方法中的*局部*变量；变量 `Payment.taxRate` 是 `Payment` 类的*静态*变量。

用栈帧画一幅快照图，展示这两种变量的区别。侧栏中的 *Stack frames* 一节在这里有用。

图中务必用 `Payment.taxRate` 这个标签，标明 `taxRate` 是 `Payment` 类的一部分。

**点此显示 Snapdown 帮助侧栏**

```
// TODO: main() 方法
// main() 方法中应含一个名为 p 的变量

p -> (TODO)
taxRateChangeMyName -> "change me! am I even the correct type?"
```

<details>
<summary>答案</summary>

```
main() {
  p -> (Payment value -> 100)
}
Payment.taxRate -> 0.05
```

`p` 画在 `main()` 的栈帧里，随方法调用而生灭；`Payment.taxRate` 不属于任何栈帧，画在栈帧之外，从 `Payment` 类加载起就一直存在。这里还把初给的变量名改成了 `Payment.taxRate`，并把值换成了正确类型的 0.05。

（由于 Snapdown 是新工具：原站在题目下方还留了一个反馈框，请读者报告这组练习和 Snapdown 中任何难懂或不直观之处。）

</details>

### 方法应当返回结果，而不是打印出来

`countLongWords` 不易于变更。它把一部分结果送到了控制台 `System.out`。这意味着，如果想在别的场景使用它——比如数字要用于计算而不是给人看——就不得不重写。

一般而言，程序中只有最高层的部分才与人类用户或控制台交互。低层部分应当以参数接收输入、以返回值给出输出。这里唯一的例外是调试输出，它当然可以打印到控制台，但这种输出不应是设计的一部分，只是调试设计的一种手段。

---

#### 阅读练习

##### 返回结果

如果要把 `countLongWords` 改为返回它目前打印到控制台的结果，下列哪些方法签名*有能力*返回该值？给定选项中哪一个是*最佳*选择？

有能力返回该结果的方法签名：

```
public static void countLongWords(String text)
public static int countLongWords(String text)
public static double countLongWords(String text)
public static String countLongWords(String text)
public static List<Integer> countLongWords(String text)
```

返回该结果的最佳选择：

```
public static void countLongWords(String text)
public static int countLongWords(String text)
public static double countLongWords(String text)
public static String countLongWords(String text)
public static List<Integer> countLongWords(String text)
```

<details>
<summary>答案</summary>

有能力返回的是 `int`、`double`、`String` 和 `List<Integer>`：打印到控制台的结果是一个非负整数（`n`），这几种类型都装得下（`List<Integer>` 返回单元素列表）。

最佳选择是 `int`，因为它与方法能返回的值集合最贴近。其他类型允许过多非法的返回值，不利于远离 bug。

</details>

---

##### 返回两个结果

`countLongWords` 方法实际上有两个结果——目前打印到控制台的 `n`，以及目前存放在全局变量里的 `longestWord`。下列哪些方法签名既能返回这两个结果，又不用打印控制台、不用全局变量？给定选项中哪一个最佳？

有能力返回两个结果的方法签名：

```
public static void countLongWords(String text)
public static int countLongWords(String text)
public static String countLongWords(String text)
public static List<String> countLongWords(String text)
public static Pair<Integer,String> countLongWords(String text)
```

返回两个结果的最佳选择：

```
public static void countLongWords(String text)
public static int countLongWords(String text)
public static String countLongWords(String text)
public static List<String> countLongWords(String text)
public static Pair<Integer,String> countLongWords(String text)
```

<details>
<summary>答案</summary>

有能力返回两个结果的是 `String`、`List<String>` 和 `Pair<Integer,String>`（`void` 和 `int` 只能带回一个值）。

返回 `String` 理论上也可行，比如返回 `n + "," + longestWord`。但这是个糟糕的选择，因为它得不到静态检查的好处。调用者可能误把返回值当作 `longestWord` 来用（没有先拆出并去掉 `n`），Java 编译器却不会提示调用者做错了。

双元素 `List<String>` 稍好，一个元素放 `n`（转成 `String`），另一个放 `longestWord`。但静态检查依然薄弱：调用者可能搞混两者的顺序，Java 编译器不会报错。

`Pair<Integer,String>` 是最佳选择，它的思路对静态检查最好。返回值的两个部分清晰分离、类型明确，一个是整数，一个是字符串。遗憾的是，Java 没有内置的 `Pair` 类型，不过[一些第三方库](https://commons.apache.org/proper/commons-lang/apidocs/org/apache/commons/lang3/tuple/Pair.html)提供了它，需要时自己写一个也很容易。

</details>

---

### 避免特殊情况代码

程序员常常忍不住为看似特殊的情况写特殊代码——比如值为 0 的参数、空列表、空字符串。`countLongWords` 示例就掉进了这个陷阱：它对空的 `words` 列表做了特殊处理：

```java
    if (words.size() == 0) {
        System.out.println(0);
        return;
    }
    int n = 0;
    longestWord = "";
    for (String word: words) {
        if (word.length() > LONG_WORD_LENGTH) ++n;
        if (word.length() > longestWord.length()) longestWord = word;
    }
    System.out.println(n);
}
```

开头那个 `if` 语句没有必要。如果删掉它，当 `words` 列表为空时，`for` 循环什么也不做，照样打印 `0`。实际上，单独处理这个特殊情况反而引入了一个潜在 bug——空列表的处理方式，与恰好不含长单词的非空列表不一致。

**主动抵制单独处理特殊情况的诱惑。**一旦发现自己在为特殊情况写 `if` 语句，就停下来，更深入地思考一般情形的代码：要么确认它其实已经能处理你担心的特殊情况（事实往往如此！），要么再花一点功夫让它能处理。如果连一般情形的代码都还没写，就想先搞定容易的情况，那顺序就错了。先解决一般情形。

写更宽泛的一般情形代码是有回报的。它让方法更短、更易理解，bug 的藏身之处也更少。它多半更远离 bug，因为对所处理值的假设更少；也更易于变更，因为方法行为改变时需要更新的地方更少。

有些程序员为单独处理特殊情况辩护，理由是这样能为特殊情况立即返回硬编码的答案，提高方法的整体性能。例如写排序算法时，很容易想在方法开头先检查列表长度是否为 0 或 1，这样就能立即返回，完全不必排序；长度为 2 时，只做一次比较和可能的交换。这些优化或许确有道理——但前提是有证据表明它们确实影响程序速度！如果排序方法几乎从不在这些特殊情况下被调用，为它们添加代码只会增加复杂度、开销和 bug 的藏身之处，性能却毫无实际改善。先写干净、简单的一般情形算法，之后再优化，而且*仅当*确有帮助时才优化。

---

#### 阅读练习

##### 藏在特殊情况里的 bug

坏味道示例 #3（转引如下）以一个 `if` 语句开头：处理特殊情况、打印 `0` 并立即返回。但这使特殊情况的行为与其他同样会打印 `0` 的情形不一致，例如列表非空但恰好不含长单词的情形。一般情形代码中的哪一行，是特殊情况也需要执行的？

```java
         if (words.size() == 0) {
             System.out.println(0);
             return;
         }
/*A*/    int n = 0;
/*B*/    longestWord = "";
/*C*/    for (String word: words) {
/*D*/        if (word.length() > LONG_WORD_LENGTH) ++n;
/*E*/        if (word.length() > longestWord.length()) longestWord = word;
         }
/*F*/    System.out.println(n);
}
```

- A
- B
- C
- D
- E
- F

<details>
<summary>答案</summary>

选 B。特殊情况代码漏掉了清空全局变量 `longestWord` 这一步，而其他结果为 `0` 的情形都会执行 B 行清空它。这种行为的古怪差异，很容易给依赖此方法的代码带来意想不到的 bug。

注意，最好的修复办法*不是*把 `longestWord = ""` 复制进特殊情况的 `if` 语句，而是把特殊情况整个删掉。

</details>

---

## 总结

代码评审是用人工检查来改进软件质量的常用技术。它能发现代码中的许多问题。作为入门，本文讨论了良好代码的以下通用原则：

- 不要重复自己（DRY）
- 在需要处写注释
- 快速失败
- 避免魔法数字
- 每个变量只有一个用途
- 起好名字
- 用空白帮助读者
- 不要使用全局变量
- 方法应当返回结果，而不是打印出来
- 避免特殊情况代码

今天阅读的主题与良好软件的三大特性关联如下：

- **远离 bug。**代码评审靠人来找到 bug。DRY 的代码让你只在一处修复 bug，不必担心它蔓延到了别处。用清晰的注释记录假设，能降低其他程序员引入 bug 的概率。快速失败原则让 bug 尽早暴露。避免全局变量让与变量值相关的 bug 更容易定位，因为非全局变量在代码中只有有限的位置可被修改。
- **易于理解。**要发现晦涩难懂的代码，代码评审几乎是唯一途径，因为有别人在阅读并试图理解它。善用注释、避免魔法数字、每个变量只有一个用途、起好名字、用好空白，都能提高代码的可理解性。
- **易于变更。**评审由经验丰富的软件开发者完成时，这一目标受益最多：他们能预见什么可能变化，并建议防范办法。DRY 的代码更易于变更，因为改动只需做在一处。返回结果而不是打印结果，让代码更容易改作新用途。

有强有力证据支持的软件开发实践不止代码评审一种，另一项是：[睡觉](https://increment.com/teams/the-epistemology-of-software-quality/)。

### 就阅读内容提问

对这篇阅读、或其中某道阅读练习有疑问？把问题发到 Piazza，并附上一个能直接跳转到你所指内容的链接。取得这种链接的办法：把鼠标光标移进页面左侧的空白处，你想引用的段落或练习旁边会出现一个 `#` 链接；点一下这个 `#`，浏览器地址栏里就是你要的链接。

#### 阅读练习

##### 每个问题都是好问题

在本篇阅读中找到定义 *camelCase* 的那个段落，取得直通该段落的链接，粘贴到这里：

<details>
<summary>答案</summary>

定义 camelCase 的段落在「起好名字」一节（「遵循语言的词汇命名约定……」）。点击该段落旁的 `#` 链接后，地址栏会显示：

`https://web.mit.edu/6.031/www/sp21/classes/04-code-review/#@follow_lexical_naming`

</details>

---

##### 加入讨论（Jumping in）

找到直通本题的链接，粘贴到这里：

<details>
<summary>答案</summary>

本题本身的跳转链接是：

`https://web.mit.edu/6.031/www/sp21/classes/04-code-review/#@ex-summary-jumping_in`

同样是通过左侧空白处的 `#` 链接取得——每道练习的标题旁都有自己的 `#`。

</details>

---

## 记得完成练习

读到这里，你应该已经完成了上面的全部阅读练习。

完成阅读练习，能帮助你应对每次课堂开始时的 nanoquiz（课堂小测验），而且练习须在课前一晚美东时间 22:00 前提交。

读到这里，你还应已完成 Java Tutor 中的这些级别：

![Eclipse 窗口](assets/04-code-review/small-eclipse-window.png)

- ✓ More Primitive Types（更多原始类型）1/1
- ✓ More Strings（更多字符串）1/1
- ✓ Variables（变量）1/1

## 更多练习

如果想就本篇阅读涵盖的概念做更多练习，可以访问[题库](https://qable.mit.edu:8001/practice.html#Code%20Review)。题库中的题目由往届学生和教师编写，仅供复习使用——做题不会影响你的课程成绩。
