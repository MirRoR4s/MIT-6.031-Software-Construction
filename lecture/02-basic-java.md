# Reading 2: Basic Java

> 原文：<https://web.mit.edu/6.031/www/sp21/classes/02-basic-java/>

> **课前一晚截止：**你必须在美东时间 2 月 18 日（星期四）22:00 之前完成本篇阅读中的阅读练习和 Java Tutor 练习。这些练习按你投入的努力程度评分，而不是按对错评分，详见[课程通用信息](https://web.mit.edu/6.031/www/sp21/general/#classes_readings_and_nanoquizzes)。

> **阅读练习的计分：**页面右侧有一个红色的大 **log in**（登录）按钮。只有登录之后完成阅读练习，你才能获得学分。再次提醒：要拿到全部学分，需要认真细致地对待这些练习。

> **课前截止：**你必须在美东时间 2 月 19 日（星期五）11:00 上课之前完成[问题集 0 第一部分](https://web.mit.edu/6.031/www/sp21/psets/ps0/)。

#### 目标

- 学习 Java 的基本语法和语义
- 从编写 Python 过渡到编写 Java

#### 6.031 中的软件

| 远离 bug | 易于理解 | 易于变更 |
|----------|----------|----------|
| 今天正确，在未知的未来同样正确。 | 与未来的程序员（包括未来的你）清晰地沟通。 | 设计上无需重写即可适应变化。 |

## Java 入门

> 阅读 **[From Python to Java](http://kennethalambert.com/pythontojava/)** 的前六节（共 27 页短文）：
>
> - Program Structure and Execution（程序结构与执行）
> - Data Types and Expressions（数据类型与表达式）
> - Simple Statements（简单语句）
> - Terminal Input and Output（终端输入与输出）
> - Control Statements（控制语句）
> - Objects and Interfaces（对象与接口）

在 Eclipse 的 Java Tutor 中，完成前两个类别：Basic Java 和 Numbers & Strings。

完成这些类别之后，Eclipse 中的 Java Tutor 面板应当显示这些类别全部带绿色对勾：

![Eclipse 中的 Java Tutor 面板](assets/02-basic-java/small-eclipse-window.png)

面板中 Basic Java 和 Numbers & Strings 两个类别都显示「✓ 2/2」，表示已全部完成。

接下来回答几个问题，检验你对 Java 基础与 Python 基础之间差异的理解：

#### 阅读练习

**语言基础**

假设我们正在编辑一个 Java 函数的函数体，声明并使用局部变量：

```java
int a = 5;     // (1)
if (a > 10) {  // (2)
    int b = 2; // (3)
} else {       // (4)
    b = 4;     // (5)
}              // (6)
b *= 3;        // (7)
```

最早在哪一行出现编译错误？（选项为第 1 行至第 7 行，下拉选择。）

<details>
<summary>答案</summary>

第 5 行。`b` 在第 3 行声明于 `if` 分支的花括号内，其作用域到第 4 行的 `}` 结束。因此第 5 行的 `b = 4;` 引用了一个不存在的变量，编译器会报「找不到符号」。第 7 行同样会报错，但第 5 行更早。

</details>

**修复 bug**

假设我们只想要一个名为 `b` 的变量，选出能修复 bug、让这段代码通过编译的**最小**改动集合：

- 在第 1 行之后声明 `int b;`
- 在第 2 行之前赋值 `b = 0;`
- 用赋值 `b = 2;` 代替第 3 行
- 用声明并赋值 `int b = 4;` 代替第 5 行
- 用声明并赋值 `int b *= 3;` 代替第 7 行

<details>
<summary>答案</summary>

选「在第 1 行之后声明 `int b;`」和「用赋值 `b = 2;` 代替第 3 行」这两项。只在方法作用域里声明 `b` 还不够：Java 不允许在内层作用域中再次声明同名局部变量，第 3 行的 `int b = 2;` 会报「变量已定义」错误，所以必须改为赋值。这样改动后，`if` 和 `else` 两个分支都为外层的 `b` 赋值，第 7 行的 `b *= 3;` 也能通过编译器的赋值检查，整段代码可以编译。

其余选项无论单独还是组合都无法通过编译：不声明 `b`，第 5、7 行都会因超出作用域而报错；在第 5 行才声明，第 7 行同样超出作用域；`int b *= 3;` 本身就不是合法的声明语法。

</details>

**你又是谁？（Who are you again?）**

如果我们完成了上面要求的所有改动，再把 if-else 中 `else` 子句的函数体注释掉，会发生什么？

- `b` 的值将是 0
- `b` 的值将是 3
- `b` 的值将是 6
- 在运行程序之前，Java 编译器就会报错
- 运行程序时，在执行到最后一行之前报错
- 运行程序时，执行到最后一行时报错

<details>
<summary>答案</summary>

在运行程序之前，Java 编译器就会报错。`else` 分支的函数体被注释掉后，只有 `if` 分支为 `b` 赋值；而 `a > 10` 为假，`if` 分支实际不会执行。Java 的编译器会发现 `b` 可能尚未初始化就被第 7 行使用，直接拒绝编译（「variable b might not have been initialized」）。

</details>

**数字与字符串**

下面这段 Python 代码能正确地把华氏温度换算成摄氏温度吗？

```python
fahrenheit = 212.0
celsius = (fahrenheit - 32) * 5 / 9
```

- 能
- 不能：整数运算会让 `celsius` 变成 0
- 不能：整数运算会让 `celsius` 向下取整

<details>
<summary>答案</summary>

能。`fahrenheit` 是浮点数，Python 3 的 `/` 是真除法，整个表达式按浮点运算，结果正是 100.0，既不会变成 0，也不会向下取整。

</details>

**双份「double」（Double shot）**

我们把上一个练习中的 Python 代码改写成 Java。

先用 Java 改写第一行：

- `int fahrenheit = 212.0;`
- `Integer fahrenheit = 212.0;`
- `float fahrenheit = 212.0;`
- `Float fahrenheit = 212.0;`
- `double fahrenheit = 212.0;`
- `Double fahrenheit = 212.0;`

<details>
<summary>答案</summary>

`double fahrenheit = 212.0;`。`212.0` 是 `double` 字面量：赋给 `int` 或 `Integer` 会因类型不兼容而报错；赋给 `float`（以及 `Float`）会报「可能损失精度」。`Double fahrenheit = 212.0;` 虽然能靠自动装箱通过编译，但本课程的原则是能用原始类型就不用包装类型：原始类型的相等比较更简单、更不易出错（参见下文「== 与 equals()」）。

</details>

接着改写第二行，其中 `???` 就是你上面选定的类型。

选一个既远离 bug 又易于理解的写法：

- `??? celsius = (fahrenheit - 32) * 5/9;`
- `??? celsius = (fahrenheit - 32) * (5 / 9);`
- `??? celsius = (fahrenheit - 32) * (5.0 / 9);`

<details>
<summary>答案</summary>

`??? celsius = (fahrenheit - 32) * (5.0 / 9);`。`(5 / 9)` 是两个 `int` 相除，整数除法得到 0，`celsius` 会永远是 0.0。第一种写法在本例中结果碰巧正确——表达式从左到右求值，左操作数已是 `double`，整个表达式都按浮点运算——但它的正确性依赖求值顺序，读者也容易把它误读成 `(fahrenheit - 32) × (5/9)`；日后一旦调整表达式顺序或改变 `fahrenheit` 的类型，就可能悄悄引入整数除法。写出 `5.0 / 9` 则把「这里要做浮点除法」的意图表达得清清楚楚，既安全又易懂。

</details>

**适合打印（Fit to print）**

结果应该怎么打印？

- `System.out.println(fahrenheit, " -> ", celsius);`
- `System.out.println(fahrenheit + " -> " + celsius);`
- `System.out.println("%s -> %s" % (fahrenheit, celsius));`
- `System.out.println(Double.toString(fahrenheit) + " -> " + Double.toString(celsius));`

<details>
<summary>答案</summary>

`System.out.println(fahrenheit + " -> " + celsius);`。Java 的 `println` 不接受多个参数（第一种写法是静态错误），也没有 Python 那样的 `%` 格式化运算符（第三种同样是静态错误）。字符串拼接 `+` 会自动把 `double` 转成文本，简单直接。第四种写法也能编译并打印同样的结果，但绕了一大圈，不如直接拼接清晰。

</details>

> 注意，这个页面不会记录你之前做过的练习。刷新页面后，所有练习都会重置。

> 如果你是在册学生，可以在 [Omnivore](https://omni.mit.edu/6.031/sp21/user/classes/) 上查看自己已经完成过哪些练习。

## 快照图

画图描述运行时正在发生的事情，有助于我们理解一些微妙的问题。**快照图**表示程序运行时的内部状态——栈（正在执行的方法及其局部变量）和堆（当前存在的对象）。

我们在 6.031 中使用快照图，原因如下：

- 通过图片相互交流（课堂上和团队会议上）。
- 用来阐明一些概念：原始类型与对象类型、不可变的值与不可重赋值的引用、指针别名（pointer aliasing）、栈与堆、抽象与具体表示。
- 为后续课程中更丰富的设计记法铺路。例如，快照图可以推广为 6.170 课程中的对象模型（object model）。

尽管本课程中的图都以 Java 为例，这套记法适用于任何现代编程语言，例如 Python、JavaScript、C++、Ruby。

最简单的一种快照图，画出一个变量名和指向变量值的箭头：

![快照图：变量与原始类型的值](assets/02-basic-java/primitives.svg)

```java
int n = 1;
double x = 3.5;
```

当值是对象值（而非原始值）时，用一个标有类型的圆圈表示：

![快照图：对象值](assets/02-basic-java/objects.svg)

```java
BigInteger val = new BigInteger("1234567890");
```

快照图的语法刻意保持灵活，不必总是展示所有细节。这样我们可以画简单的图，聚焦于想讨论的程序状态的特定方面。

例如，下图中展示一个字符串变量的几种画法，在快照图里都是合理的：

![快照图：字符串值的多种画法](assets/02-basic-java/strings.svg)

```java
String s = "hello";
```

不同场景下我们会使用不同的画法。有时我们关心 `s` 的具体值，有时并不关心；有时我们想强调 `String` 是对象值（而非原始值），有时这一点又无关紧要。

想展示对象值的更多细节时，我们会在圆圈内部写上字段名，并画箭头指向字段的值：

![快照图：对象内部的字段](assets/02-basic-java/fields.svg)

```java
Point pt = new Point(5, -3);
```

要更多细节，变量还可以标注声明的类型。有人喜欢写 `x:int` 而不是 `int x`，两种写法都可以。

#### 阅读练习

**原始类型与对象**

下面的哪些是 Java 的原始类型？选出所有适用的选项。

- BigInteger
- char
- int
- float
- List
- String

下面哪些是区分原始类型与对象类型的准确规则？选出所有适用的选项。

- 原始类型都是数值；对象类型是字符串和字符
- 原始类型按惯例用小写；对象类型按惯例首字母大写
- 对象类型可以包含内部结构（指向其他原始值或对象的引用）；原始类型没有内部结构
- 一个原始值占用少量固定大小的内存；一个对象值占用的内存大小不定，有时可能很大

<details>
<summary>答案</summary>

第一问：`char`、`int`、`float`。Java 只有八种原始类型，`char` 和 `float` 位列其中；`BigInteger`、`List`、`String` 都是对象类型（类）。

第二问：后三条都是准确的说法。原始类型里还有 `boolean` 和 `char`，并非全是数值；`BigInteger` 则是数值型的对象类型，所以第一条是错的。「小写对大写」只是命名惯例，但作为经验法则确实成立，也有助于分辨。

</details>

## 修改值与重新赋值变量

快照图为我们提供了一种把「改变变量」和「改变值」区分开来的可视化手段：

- 给变量或字段赋值时，改变的是变量箭头的指向。可以让它指向另一个值。
- 改变一个可变对象（例如数组或列表）的内容时，改变的是这个值内部的引用。

#### 重新赋值与不可变的值

例如，有一个 `String` 变量 `s`，我们可以把它从值 `"a"` 重新赋值为 `"ab"`：

![快照图：重新赋值一个变量](assets/02-basic-java/reassignment.svg)

```java
String s = "a";
s = s + "b";
```

`String` 是**不可变**类型的一个例子：这种类型的值一经创建就永远不会再改变。不可变性是本课程的一个主要设计原则，后续阅读材料中还会深入讨论。

在快照图中，想强调 `String` 这类对象的不可变性时，就给它画双线边框，如图所示。

#### 可变的值

相比之下，`StringBuilder`（Java 的另一个内置类）是一个表示字符串的**可变**对象，它提供了一些会改变对象值的方法：

![快照图：修改一个对象](assets/02-basic-java/mutation.svg)

```java
StringBuilder sb = new StringBuilder("a");
sb.append("b");
```

这两幅快照图看起来截然不同，这是好事：可变与不可变的差异，将在让代码远离 bug 方面扮演重要角色。

#### 不可重赋值的引用

Java 还为引用提供了一种不可变性：只赋值一次、之后不再重新赋值的变量。要让一个引用**不可重赋值**（unreassignable），声明时使用关键字 `final`：

![快照图：不可重赋值的引用画成双线箭头](assets/02-basic-java/final-variable.svg)

```java
final int n = 5;
```

在这段代码中，`n` 永远不能重新赋值；在它的整个生命周期里，`n` 都指向值 5。如果 Java 编译器无法确信你的 `final` 变量在运行时只会赋值一次，就会产生编译错误。所以，`final` 为不可重赋值的引用提供了静态检查。

在快照图中，想突出「可否重新赋值」这一性质时，我们用双线箭头表示不可重赋值（`final`）的引用。下图中的对象，`id` 永不改变（不能重新赋成别的数字），`age` 却可以改变：

![快照图：final 字段与可重赋值字段](assets/02-basic-java/final-and-reassignable-fields.svg)

注意，我们可以让一个**不可重赋值的引用**指向一个**可变的值**：即使始终指向同一个对象，这个对象的值也可以改变：

![快照图：指向可变 StringBuilder 值的不可重赋值引用](assets/02-basic-java/mutation-through-final.svg)

```java
final StringBuilder sb = new StringBuilder("a");
sb.append("b");
```

我们也可以让一个**可重赋值的引用**（reassignable reference）指向一个**不可变的值**：变量之所以能「变」，是因为它可以改指另一个对象：

![快照图：指向不可变 String 值的可重赋值引用](assets/02-basic-java/reassignment-of-immutable.svg)

```java
String s = "a";
s = "ab";
```

双线有助于强调快照图中「不可改变」的部分。但当可重赋值性或可变性显而易见、或者与讨论无关时，我们会保持图的简洁，只用单线箭头和单线边框。

#### 阅读练习

**重新赋值与修改**

下面这个函数对参数既做了修改、又做了重新赋值：

```java
void f(String s, StringBuilder sb) {
  s.concat("b");
  s += "c";
  sb.append("d");
}
```

假设这样调用它：

```java
String t = "a";
StringBuilder tb = new StringBuilder(t);
f(t, tb);
```

这段代码运行后，`t` 指向的字符序列是什么？

- `abcd`
- `abc`
- `acd`
- `ac`
- `ad`
- `a`

同一时刻，`tb` 指向的字符序列是什么？（选项同上。）

<details>
<summary>答案</summary>

`t` 指向 `"a"`，`tb` 指向 `"ad"`。

Java 按值传递参数：`f` 内部的 `s` 只是 `t` 的一份引用拷贝。`s.concat("b")` 返回的新字符串没有赋给任何变量，直接被丢弃；`s += "c"` 只把局部变量 `s` 重新指向新串 `"ac"`，对 `t` 没有影响。而 `sb` 与 `tb` 指向同一个 `StringBuilder` 对象，`sb.append("d")` 改变的是这个对象本身，所以 `tb` 变成了 `"ad"`。

</details>

## == 与 equals()

Java 有两种不同的值相等测试方式，用哪一种取决于值是原始值还是对象：

- `==` 运算符比较原始类型的值。例如，`5 == 5` 返回 true，`'a' == 'a'` 也是。
- `.equals()` 方法比较对象的值。例如，`"abc".equals("abc")` 返回 true。

Python 不区分原始值和对象值，两种用途都用 `==`。这容易在 Java 里造成混淆和错误——为要比较的类型用错了相等测试方式。

幸运的是，对原始类型误用 `equals()` 很容易被发现：`5.equals(5)` 会产生静态错误，因为 Java 不允许在原始类型上调用任何方法。

但反过来的错误——用 `==` 比较对象值是否相等——就麻烦得多，因为 Java 中的 `==` 是重载的。用在对象类型上时，`==` 测试的是两个表达式是否指向内存中的同一个对象。用我们一直在画的快照图来说：两个引用的箭头指向同一个对象气泡，二者才是 `==`。在 Python 里，这个运算符叫 `is`。

因此，如果程序状态如下图所示，那么：

![快照图：x 与 y 指向同一个字符串对象，z 指向另一个内容相同的字符串对象](assets/02-basic-java/string-equality.svg)

- `x.equals(y)` 返回 true，因为 x 和 y 的字符相同
- `x == y` 返回 true，因为 x 和 y 指向同一个对象
- `x.equals(z)` 返回 true，因为 x 和 z 的字符相同
- `x == z` 返回 **false**，因为 x 和 z 指向不同的对象

一般规则如下：

- 比较原始值（如 int、char、double）时，用 `==`。
- 比较对象值（如列表、数组、字符串及其他对象）时，用 `equals()`。

另外请记住，在 Java 中：

- `char` 值是原始值，表示恰好一个字符。`char` 字面量总是用单引号，如 `'a'`。
- `String` 值是对象，表示零个或多个字符组成的字符串。`String` 字面量用双引号，如 `"abc"` 和 `""`。

#### 阅读练习

**哪个是哪个（Which is which）**

下面是一个接收多个参数的函数 `f`：

```java
void f(String s1, String s2, int i1, int i2, char c1, char c2)
```

如果 `f` 用下面的表达式比较参数值是否相等，会发生什么？（每空的选项均为：静态错误 / 动态错误 / 无错误但这是一个 bug / 正确。）

- `s1 == s2`
- `i1 == i2`
- `s1 == i1`
- `c1 == c2`
- `s1.equals(s2)`
- `i1.equals(i2)`

<details>
<summary>答案</summary>

- `s1 == s2`：无错误但这是一个 bug。能通过编译，但 `==` 比较的是两个引用是否指向同一个对象，而不是字符内容，通常与比较字符串的意图不符。
- `i1 == i2`：正确。`==` 正是比较原始 `int` 值的方式。
- `s1 == i1`：静态错误。`String` 与 `int` 不可比较，编译器直接拒绝。
- `c1 == c2`：正确。`char` 是原始类型，`==` 比较的就是字符值。
- `s1.equals(s2)`：正确。`equals()` 比较字符串的内容。
- `i1.equals(i2)`：静态错误。原始类型 `int` 上不能调用方法，编译器报「int 无法解引用」。

</details>

**优化掩盖了 bug（Optimization hides a bug）**

假设你有这样的代码：

```java
String s = "foobar";
String t = "foobar";
if (s == t) { ... }
```

下面哪种说法是对的？

- `s == t` 是静态错误，因为 `==` 不能用于字符串
- `s == t` 永远返回 false，因为字符串之间永远不 `==`
- `s == t` 可能返回 true，因为 Java 可能聪明地为 `s` 和 `t` 复用同一个 `String` 对象
- `s == t` 永远返回 true，因为 `s` 和 `t` 的字符序列相同，都是 `"foobar"`

<details>
<summary>答案</summary>

「可能返回 true」这条是对的。Java 编译器可能对内容相同的字符串字面量做驻留（interning），让 `s` 和 `t` 复用同一个 `String` 对象，此时 `s == t` 恰好为 true。这恰恰掩盖了 bug：对对象用 `==` 本来就是错误的相等测试方式，只是碰巧「能工作」；一旦换一种构造字符串的方式，比较就会悄悄失效。

</details>

## Java 集合

### List、Set 与 Map

**Java 的 `List` 与 Python 的 list 相似。**`List` 包含零个或多个对象组成的有序集合，同一个对象可以出现多次。我们可以向 `List` 添加元素、从中移除元素，`List` 会随之伸缩以容纳其内容。

`List` 的常用操作举例：

| Java | 描述 | Python |
|------|------|--------|
| `int count = lst.size();` | 统计元素个数 | `count = len(lst)` |
| `lst.add(e);` | 在末尾追加一个元素 | `lst.append(e)` |
| `if (lst.isEmpty()) ...` | 判断列表是否为空 | `if not lst: ...` |
| `lst.contains(e)` | 判断某元素是否在列表中 | `e in lst` |

在快照图中，我们把 `List` 画成一个对象，索引像字段一样标注在内：

![快照图：名为 cities 的列表，含三个字符串元素：Boston、Bogotá 和 Barcelona](assets/02-basic-java/collections-list.svg)

这个 `cities` 列表可以表示一段从 Boston 到 Bogotá 再到 Barcelona 的旅程。

**`Map` 与 Python 的字典（dictionary）相似。**在 Python 中，映射的**键**（key）必须是可哈希（hashable）的。Java 也有类似的要求，等我们讨论 Java 对象之间的相等性如何工作时再展开。

`Map` 的常用操作举例：

| Java | 描述 | Python |
|------|------|--------|
| `map.put(key, val)` | 添加映射 key → val | `map[key] = val` |
| `map.get(key)` | 取某个键对应的值 | `map[key]` |
| `map.containsKey(key)` | 判断映射中是否包含某个键 | `key in map` |
| `map.remove(key)` | 删除一个映射 | `del map[key]` |

在快照图中，我们把 `Map` 画成一个包含若干键值对的对象：

![快照图：名为 turtles 的映射，含三个条目：Buster、Buckminster 和 Bob](assets/02-basic-java/collections-map.svg)

这个 `turtles` 映射把 `Turtle` 对象关联到 `String` 键上：Bob、Buckminster 和 Buster。

**`Set` 是零个或多个互不相同的对象构成的无序集合。**像数学上的集合或 Python 的 set 一样——而与 `List` 不同——一个对象不能在集合中出现多次，要么在集合里，要么不在。与映射的键一样，Python set 中的对象必须可哈希，Java 也有类似的要求。

`Set` 的常用操作举例：

| Java | 描述 | Python |
|------|------|--------|
| `s1.contains(e)` | 判断集合是否包含某个元素 | `e in s1` |
| `s1.containsAll(s2)` | 判断 s1 ⊇ s2 | `s1.issuperset(s2)`<br>`s1 >= s2` |
| `s1.removeAll(s2)` | 从 s1 中移除 s2 | `s1.difference_update(s2)`<br>`s1 -= s2` |

在快照图中，我们把 `Set` 画成一个字段没有名字的对象：

![快照图：三个整数构成的集合：-7、42 和 1024](assets/02-basic-java/collections-set.svg)

这是一个整数集合，没有特定的顺序：42、1024 和 -7。

### 字面量

Python 为创建列表提供了方便的语法：

```python
lst = [ "a", "b", "c" ]
```

创建映射也一样：

```python
map = { "apple": 5, "banana": 7 }
```

**Java 没有。**不过 Java 为数组提供了字面量语法：

```java
String[] arr = { "a", "b", "c" };
```

但这创建的是数组（array），不是 `List`。我们可以用工具函数 [`List.of`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/util/List.html) 从参数创建一个 `List`：

```java
List.of("a", "b", "c");
```

用 `List.of` 创建的 `List` 有一个重要限制：它是不可变的！列表创建之后，我们不能再添加、移除或替换元素。

Java 还提供了 [`Set.of`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/util/Set.html) 创建不可变集合，以及 [`Map.of`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/util/Map.html) 创建不可变映射：

```java
Set.of("a", "b", "c");
Map.of("apple", 5, "banana", 7);
```

### 泛型：声明 List、Set 与 Map 变量

与 Python 的集合类型不同，使用 Java 集合时，我们可以限制集合中所含对象的类型。添加元素时，编译器可以执行静态检查，确保我们只添加合适类型的元素；取出元素时，其类型也保证符合预期。

声明几个集合变量的语法如下：

```java
List<String> cities;        // 一个由 String 组成的 List
Set<Integer> numbers;       // 一个由 Integer 组成的 Set
Map<String,Turtle> turtles; // 一个以 String 为键、以 Turtle 为值的 Map
```

由于泛型的工作方式，我们不能创建原始类型的集合。例如，`Set<int>` 是行不通的。不过，正如我们[之前看到的](https://web.mit.edu/6.031/www/sp21/classes/01-static-checking/#Integer_int)，`int` 有一个可用的 `Integer` 包装类型（例如 `Set<Integer> numbers`）。

为了让这些包装类型的集合更好用，Java 会做一些自动转换。如果我们声明了 `List<Integer> sequence`，下面这段代码可以工作：

```java
sequence.add(5);              // 把 5 包装成 Integer 对象，追加到序列末尾
int second = sequence.get(1); // 取出第二个 Integer 元素，拆包成 int
```

### ArrayList 与 LinkedList：创建 List

很快我们就会看到，Java 帮助我们把类型的**规格说明**（它做什么？）与**实现**（代码是什么？）区分开来。

`List`、`Set` 和 `Map` 都是**接口**：它们定义了相应类型如何运作，但不提供实现代码。这有不少好处，其中一种潜在的好处是：我们这些类型的使用者，可以在不同场合选用不同的实现。

下面是创建真正的 `List` 的方式：

```java
List<String> firstNames = new ArrayList<String>();
List<String> lastNames = new LinkedList<String>();
```

如果赋值号两边的泛型类型参数相同，Java 能推断出意图，帮我们省些打字：

```java
List<String> firstNames = new ArrayList<>();
List<String> lastNames = new LinkedList<>();
```

[`ArrayList`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/util/ArrayList.html) 和 [`LinkedList`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/util/LinkedList.html) 是 `List` 的两种实现。两者都提供 `List` 的全部操作，这些操作的行为必须与 `List` 文档中的描述一致。在这个例子中，`firstNames` 和 `lastNames` 的行为完全相同；即使把两者所用的 `ArrayList` 与 `LinkedList` 互换，代码也不会出问题。

遗憾的是，这种选择能力也是一种负担：我们从不在意 Python 列表内部如何工作，为什么要在意 Java 列表是 `ArrayList` 还是 `LinkedList`？既然唯一的差别是性能，在 6.031 中我们就不去在意。

拿不准时，用 `ArrayList`。

如果你想初始化一个 `ArrayList` 或 `LinkedList`，可以把另一个集合作为参数传给它：

```java
List<String> firstNames = new ArrayList<>(List.of("Huey", "Dewey", "Louie"));
List<String> lastNames = new ArrayList<>(Set.of("Duck"));
```

`List.of` 与 `ArrayList` 的一个关键差异是可变性。`List.of("Huey", "Dewey", "Louie")` 得到的是一个包含三个字符串的不可变列表，而 `new ArrayList<>(List.of("Huey", "Dewey", "Louie"))` 得到的是以这三个字符串完成初始化的可变列表。如果你需要一个带初始内容的可变列表，这样写比多次调用 `add()` 更简单。

### HashSet 与 HashMap：创建 Set 与 Map

[`HashSet`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/util/HashSet.html) 是我们创建 `Set` 的默认选择：

```java
Set<Integer> numbers = new HashSet<>();
```

Java 还通过 [`TreeSet`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/util/TreeSet.html) 实现提供了[有序集合](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/util/SortedSet.html)（sorted set）。

而创建 `Map` 的默认选择是 [`HashMap`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/util/HashMap.html)：

```java
Map<String,Turtle> turtles = new HashMap<>();
```

### 迭代

那么我们可能有：

```java
List<String> cities        = new ArrayList<>();
Set<Integer> numbers       = new HashSet<>();
Map<String,Turtle> turtles = new HashMap<>();
```

一个非常常见的任务是遍历我们的 cities、numbers、turtles 等等。

在 Python 中：

```python
for city in cities:
    print(city)

for num in numbers:
    print(num)

for key in turtles:
    print("%s: %s" % (key, turtles[key]))
```

Java 为遍历 `List` 和 `Set` 中的元素提供了相似的语法。

Java 的写法如下：

```java
for (String city : cities) {
    System.out.println(city);
}

for (int num : numbers) { 
    System.out.println(num);
}
```

注意上面第二个例子：尽管 `numbers` 是 `List<Integer>`，我们声明的却是 `int num` 而不是 `Integer num`。这是因为 Java 本来就会在 `int` 和 `Integer` 之间自动转换，而且在任何可能的地方，使用更简单的原始类型 `int` 都优于 `Integer` 包装对象。例如，`int` 的相等比较更简单、更不易出错，参见前文「== 与 equals()」。

我们不能这样遍历 `Map` 本身，但可以像 Python 中那样遍历它的键：

```java
for (String key : turtles.keySet()) {
    System.out.println(key + ": " + turtles.get(key));
}
```

在底层，这种 `for` 循环使用 [`Iterator`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/util/Iterator.html)（迭代器），这是本课程后面会见到的一种设计模式。

**警告**：遍历集合时，小心不要修改它。添加、移除或替换元素会破坏迭代，甚至可能让程序崩溃。其中的原因会在以后的课上详细讨论。注意这条警告同样适用于 Python。下面这段代码的行为可能与你预期的不一样：

```python
numbers = [100,200,300]
for num in numbers:
    numbers.remove(num) # 危险！！！修改了我们正在遍历的列表
print(numbers) # 此时列表理应是空的——真的是吗？
```

#### 用索引迭代

如果需要，Java 提供了另外几种 `for` 循环，可以用索引来遍历列表：

```java
for (int ii = 0; ii < cities.size(); ii++) {
    System.out.println(cities.get(ii));
}
```

除非真的需要索引值 `ii`，否则这种写法很啰嗦，也给 bug 留下了更多藏身之处（下标从 1 而不是 0 开始、用 `<=` 而不是 `<`、某处把 `ii` 误写成别的变量名，等等）。能不用就不用。

#### 阅读练习

**集合**

用 `List` 代替数组，改写下面的变量声明。这里只声明变量，不用任何值初始化。

`String[] names;`

<details>
<summary>答案</summary>

`List<String> names;`

</details>

`int[] numbers;`

<details>
<summary>答案</summary>

`List<Integer> numbers;`。泛型集合不能用原始类型做类型参数，要用包装类型 `Integer`。

</details>

`char[][] grid;`

<details>
<summary>答案</summary>

`List<List<Character>> grid;`。把二维数组的每一行都换成一个 `List<Character>`。

</details>

**X 标记之处（X marks the spot）**

Java 的 `Map` 用法和 Python 字典一样。

运行下面这段代码之后：

```java
Map<String, Double> treasures = new HashMap<>();
String x = "palm";
treasures.put("beach", 25.);
treasures.put("palm", 50.);
treasures.put("cove", 75.);
treasures.put("x", 100.);
treasures.put("palm", treasures.get("palm") + treasures.size());
treasures.remove("beach");
double found = 0;
for (double treasure : treasures.values()) {
    found += treasure;
}
```

下面各表达式的值是什么？

`treasures.get(x)`

`treasures.get("x")`

`found`

<details>
<summary>答案</summary>

`treasures.get(x)` 是 54：`x` 的值是 `"palm"`；执行 `put("palm", ...)` 那一行时映射中恰有 4 个条目，所以 `"palm"` 的值变成 50 + 4 = 54。

`treasures.get("x")` 是 100：`"x"` 是另一个键，值未被改动。

`found` 是 229：移除 `"beach"` 后剩三个条目，54 + 75 + 100 = 229。

</details>

## 枚举

有时，一个类型只有一小批固定的不可变值，例如：

- 一年中的月份：一月、二月、……、十一月、十二月
- 一周中的日子：星期一、星期二、……、星期六、星期日
- 罗盘的方位：北、南、东、西
- 可用的颜色：黑、灰、红、……

当值的集合小而有限时，把这些值全都定义为命名常量是合理的。Java 把它称为**枚举**（enumeration），并用 `enum` 结构来表达。

```java
public enum Month { 
    JANUARY, FEBRUARY, MARCH, APRIL, 
    MAY, JUNE, JULY, AUGUST, 
    SEPTEMBER, OCTOBER, NOVEMBER, DECEMBER;
}

public enum PenColor { 
    BLACK, GRAY, RED, PINK, ORANGE, 
    YELLOW, GREEN, CYAN, BLUE, MAGENTA;
}
```

可以在变量声明或方法声明中使用 `PenColor` 这样的枚举类型名：

```java
PenColor drawingColor;
```

引用枚举值时，就像引用命名的静态常量一样：

```java
drawingColor = PenColor.RED;
```

注意，枚举是一种全新的、独立的类型。较老的语言（如 Python 2 和早期的 Java）往往用数值常量或字符串字面量来表示这种有限的值集合。枚举的类型安全性更好，它能捕获诸如类型不匹配这样的错误：

```java
int month = TUESDAY;  // 若用整数，这里不会报错
Month month = DayOfWeek.TUESDAY; // 若用枚举，这里是静态错误
```

还有拼写错误：

```java
String color = "REd";        // 不报错，拼写错误捕获不到
PenColor drawingColor = PenColor.REd; // 枚举值拼错时是静态错误
```

[Python 3 也有枚举](https://docs.python.org/3.4/library/enum.html)，与 Java 的类似，但没有静态类型检查。

## Java API 文档

本篇阅读前面的若干小节中，有不少链接指向 [Java 平台 API](https://docs.oracle.com/en/java/javase/15/docs/api/) 中各类的文档。

API 的全称是应用编程接口（application programming interface）。如果你想编写一个与 Facebook 通信的应用，Facebook 会发布 API（实际上不止一个，面向不同的语言和框架）供你编程使用。Java API 是一组庞大而通用的工具，几乎可以用来编写任何程序。

- **[`java.lang.String`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/String.html)** 是 `String` 的全名。只要写出双引号括起来的字符串字面量，我们就能创建 `String` 类型的对象。
- **[`java.lang.Integer`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/Integer.html)** 以及其他原始类型的包装类。在大多数情况下，Java 会在原始类型与包装（或称「装箱 boxed」）类型之间自动转换。
- **[`java.util.List`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/util/List.html)** 类似 Python 的列表，但 Python 的列表是语言的一部分，而 Java 的 `List` 是用……Java 实现的！
- **[`java.util.Map`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/util/Map.html)** 类似 Python 的字典。
- **[`java.io.File`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/io/File.html)** 表示磁盘上的一个文件。看看 `File` 提供的方法：我们可以测试文件是否可读、删除文件、查看文件最后的修改时间……
- **[`java.io.FileReader`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/io/FileReader.html)** 让我们能读取文本文件。
- **[`java.io.BufferedReader`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/io/BufferedReader.html)** 让我们能高效地读入文本，还提供了一个非常有用的功能：一次读入一整行。

我们来仔细看看 [`BufferedReader`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/io/BufferedReader.html) 的文档。这里有很多东西涉及我们尚未讨论的 Java 特性！别慌，专注于下面**加粗**的部分。

![BufferedReader 文档页面](assets/02-basic-java/bufferedreader-1.png)

右上角是**搜索框**。可以用它跳转到某个类或接口，也可以直接跳到某个具体的方法。

在 _Class BufferedReader_ 标题下面，是 `BufferedReader` 的类层次结构（class hierarchy）和已实现接口的列表。`BufferedReader` 对象可以使用所有这些类型的全部方法（再加上它自己的方法）。

接下来是直接子类（direct subclass）；对接口来说，则是实现它的类。这能帮我们发现，例如，[`HashMap`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/util/HashMap.html) 是 [`Map`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/util/Map.html) 的一种实现。

再往下是**类的描述**。这些描述有时有点晦涩，但**要理解一个类，首先应读的就是这里**。

![BufferedReader 文档中的类描述](assets/02-basic-java/bufferedreader-2.png)

想创建新的 `BufferedReader` 时，首先该看的是**构造器摘要**（constructor summary）。构造器并不是 Java 中获得新对象的唯一途径，但它是常见的途径。

![BufferedReader 文档中的构造器摘要](assets/02-basic-java/bufferedreader-3.png)

接下来：**方法摘要**列出了我们能在 `BufferedReader` 对象上调用的所有方法。

摘要的下方是每个方法和构造器的详细描述。**点击某个构造器或方法即可查看详细描述。**要理解一个方法做什么，首先应读的就是这里。

每个详细描述包括：

- **方法签名**（method signature）：包括返回类型、方法名和参数，还有异常（exception）。目前只需知道，异常通常表示方法可能遇到的错误。
- 完整的**描述**。
- **参数**：对各个方法参数的说明。
- 方法**返回值**的描述。

### 规格说明

这些详细描述就是**规格说明**。有了它们，我们使用 `String`、`Map` 或 `BufferedReader` 这样的工具时，不必再去阅读或理解其实现代码。

阅读、编写、理解和分析规格说明，将是 6.031 最早的主要任务之一，几次课之后就会开始。

#### 阅读练习

**阅读 Javadoc**

使用 [Java API 文档](https://docs.oracle.com/en/java/javase/15/docs/api/)回答……

假设我们有一个 `TreasureChest` 类。运行下面这段代码之后：

```java
Map<String, TreasureChest> treasures = new HashMap<>();
treasures.put("beach", new TreasureChest(25));
TreasureChest result = treasures.putIfAbsent("beach", new TreasureChest(75));
```

`result` 是什么？

- 25 份宝藏
- 75 份宝藏
- 另一个数量的宝藏
- `null`

<details>
<summary>答案</summary>

25 份宝藏。查阅 `Map.putIfAbsent` 的 Javadoc：若键已存在，该方法返回**当前**映射的值，不放入新值。`"beach"` 已映射到含 25 份宝藏的 `TreasureChest`，所以 `result` 就是原来那个箱子，新箱子并没有放入映射。

</details>

**且慢！（Avast!）**

运行下面这段代码之后（假设 `result` 已提前声明为变量）：

```java
Map<String, String> translations = new HashMap<>();
translations.put("green", "verde");
result = translations.replace("green", "verde", "ahdar");
```

`result` 的值是什么？

- `"green"`
- `"verde"`
- `"ahdar"`
- `true`
- `false`
- `1`
- `null`
- 代码无法编译，因为 `result` 没有合适的静态类型

<details>
<summary>答案</summary>

`true`。三个参数的 `Map.replace(key, oldValue, newValue)` 只有在键当前恰好映射到 `oldValue` 时才执行替换，并返回一个 `boolean` 表示是否替换成功。这里 `"green"` 当前映射到 `"verde"`，替换发生，所以 `result` 是 `true`（替换之后映射变为 `"green" → "ahdar"`）。

</details>

---

## 阅读练习

到这里，你应当已经完成了上面所有的阅读练习。完成阅读练习能帮助你准备每次课开始时的 nanoquiz（课堂小测验）。要查看阅读练习的完成情况，请访问 Omnivore 上的 [classes/02-basic-java](https://omni.mit.edu/6.031/sp21/user/classes/02-basic-java)。练习必须在课前一晚美东时间 22:00 之前提交。

到这里，你还应当完成下图所示的 Java Tutor 关卡。Java Tutor 练习同样在课前一晚美东时间 22:00 截止。

![Java Tutor 关卡](assets/02-basic-java/small-eclipse-window.png)

面板中 Basic Java 和 Numbers & Strings 两个类别都已完成（✓ 2/2）。

## 更多练习

如果你想对本篇阅读材料涵盖的概念做更多练习，可以访问[题库](https://qable.mit.edu:8001/practice.html#Basic%20Java)。题库中的题目由往届学生和教师编写，仅供复习使用——做题不会影响你的课程成绩。
