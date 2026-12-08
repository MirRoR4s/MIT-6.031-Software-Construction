# [Reading 7: 设计规格说明](https://web.mit.edu/6.031/www/sp21/classes/07-designing-specs/)

#### Java Tutor 练习

继续在 Java 上取得进展，完成 Java Tutor 中的这个类别：

![Eclipse 中的 Java Tutor 面板](assets/07-designing-specification/small-eclipse-window.png)

**✓** Access（访问控制）1/1

建议先通读本篇阅读，尤其是其中的[访问控制](https://web.mit.edu/6.031/www/sp21/classes/07-designing-specs/#about_access_control)一节。

**6.031 中的软件**

| 远离 bug | 易于理解 | 易于变更 |
| :--- | :--- | :--- |
| 今天正确，在未知的将来也正确。 | 与未来的程序员（包括未来的你）清晰地沟通。 | 设计上能适应变更，无需重写。 |

**目标**

- 理解欠定的规格说明，能够识别并评估非确定性的规格说明
- 理解声明式规格说明与操作式规格说明的区别，能够编写声明式规格说明
- 理解前置条件、后置条件和规格说明的强度，能够比较规格说明的强弱
- 能够写出连贯、有用且强度合适的规格说明

## 引言

在本篇阅读中，我们会为相似的行为设计不同的规格说明，并讨论它们之间的权衡。比较规格说明时有三个维度：

- 它有多**确定**。对给定的输入，规格说明是只定义唯一一种可能的输出，还是允许实现者从一组合法输出中选择？

- 它有多**声明式**。规格说明是只刻画输出*应该*是什么，还是明确写出*如何*计算输出？

- 它有多**强**。满足规格说明的合法实现是只有少数几个，还是一大片？

对一个模块来说，可供选择的规格说明并非同样有用。我们会探究是什么让一些规格说明优于另一些。

## 确定性与欠定的规格说明

考虑 `find` 的这两个实现：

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

下标 `First` 和 `Last` 并不是真实的 Java 语法。这里用它区分两个实现，只是为了方便讨论。在实际代码中，两个实现都应是名为 `find` 的 Java 方法。

后面还会讨论 `find` 的多个规格说明，因此我们用上标来标识每个规格说明，例如 `ExactlyOne`：

```java
static int findExactlyOne(int[] arr, int val)
```

- 要求：`val` 在 `arr` 中**恰好出现一次**

- 作用：返回满足 `arr[i]` = `val` 的索引 `i`

`findExactlyOne` 这份规格说明是**确定性的**：给定一个满足前置条件的状态，结果就完全确定了。返回值和最终状态都只可能有一种。不存在有多个合法输出的合法输入。

`findFirst` 和 `findLast` 这两个实现都满足该规格说明。如果客户端依赖的就是这份规格说明，那么两个实现可以互相替换。

下面是一份稍有不同的规格说明：

```java
static int findOneOrMore,AnyIndex(int[] arr, int val)
```

- 要求：`val` 在 `arr` 中出现

- 作用：返回满足 `arr[i]` = `val` 的索引 `i`

这份规格说明不是确定性的。如果 `val` 出现多次，它没有说明会返回哪个索引，只说用返回的索引去查找数组元素，找到的就是 `val`。对同一输入，这份规格说明允许多个合法输出。

注意，这不同于通常意义上的*非确定性*。非确定性的代码有时这样运行，有时那样运行，即使同一个程序用同样的输入调用也是如此。例如，代码的行为依赖随机数，或依赖并发进程的时序时，就会出现这种情况。但非确定性的规格说明并不要求实现也是非确定性的，它完全可以由一个完全确定性的实现来满足。

为了避免混淆，我们把非确定性的规格说明称为**欠定的**（underdetermined）。

这份欠定的 `findOneOrMore,AnyIndex` 规格说明同样被 `findFirst` 和 `findLast` 满足，两者各自以自己的（完全确定性的）方式解决了欠定性。如果 `val` 出现多次，这份规格说明的客户端无法依赖具体返回哪个索引。一个非确定性的实现同样可以满足这份规格说明——例如抛硬币决定从头还是从尾开始搜索。但在几乎所有会遇到的情况下，规格说明中的欠定性给出的选择，都由实现者在实现时决定。欠定的规格说明通常由完全确定性的实现来实现。

#### 阅读练习

**区分（Distinguished）**

仍用上面这两个实现：

```java
static int findFirst(int[] arr, int val) {
    for (int i = 0; i < arr.length; i++) {
        if (arr[i] == val) return i;
    }
    return arr.length;
}
```

```java
static int findLast(int[] arr, int val) {
    for (int i = arr.length - 1 ; i >= 0; i--) {
        if (arr[i] == val) return i;
    }
    return -1;
}
```

考虑这份规格说明：

```java
static int find(int[] arr, int val)
```

- 要求：无

- 作用：返回满足 `arr[i]` = `val` 的**最大**索引 `i`，**若不存在这样的 `i` 则返回 -1**

哪些输入能证明 `findFirst` 不满足这份规格说明？（选出所有适用项）

- `[ 1, 2, 2 ], 2`
- `[ 1, 2, 3 ], 2`
- `[ 1, 2, 2 ], 4`
- 以上都不对，`findFirst` 满足这份规格说明！

哪些输入能证明 `findLast` 不满足这份规格说明？（选出所有适用项，选项同上）

<details>
<summary>答案</summary>

对 `findFirst`：选 `[ 1, 2, 2 ], 2` 和 `[ 1, 2, 2 ], 4`。前者中 `findFirst` 返回 1（最先找到的匹配），规格说明却要求返回最大索引 2；后者中数组没有 4，规格说明要求返回 -1，`findFirst` 却返回 `arr.length`（即 3）。而 `[ 1, 2, 3 ], 2` 中 2 只出现一次，`findFirst` 返回的 1 恰好是最大（唯一）索引，不构成反例。

对 `findLast`：选「以上都不对」。`findLast` 从末尾向前搜索，恰好总是返回最大匹配索引；找不到时返回 -1，也符合要求。它完全满足这份规格说明。

</details>

---

**确定还是欠定（Over/under）**

对下面每份规格说明，判断它是确定性的还是欠定的。（每份单选）

1.

```java
static int find(int[] arr, int val)
```

- 要求：`val` 在 `arr` 中**恰好出现一次**

- 作用：返回满足 `arr[i]` = `val` 的索引 `i`

2.

```java
static int find(int[] arr, int val)
```

- 要求：**无**

- 作用：返回满足 `arr[i]` = `val` 的**最大**索引 `i`，**若不存在这样的 `i` 则返回 -1**

3.

```java
static int find(int[] arr, int val)
```

- 要求：`val` 在 `arr` 中出现

- 作用：返回满足 `arr[i]` = `val` 的**最大**索引 `i`

每份的选项均为：

- 确定性的
- 欠定的

<details>
<summary>答案</summary>

三份都是确定性的。第 1 份的前置条件保证匹配唯一，唯一的合法输出就是那个索引（正文中的 `findExactlyOne` 正是确定性规格说明的例子）。第 2、3 份虽然允许 `val` 出现多次，但「最大索引」是唯一的，找不到时返回 -1 也只有一个选择——每个输入都只有一种合法输出。判断是否欠定，要看规格说明给每个输入留下几个合法输出，而不是输入中允许几个匹配。

</details>

## 声明式与操作式规格说明

在这一维度上有两类规格说明。*操作式*规格说明给出方法执行的一系列步骤，伪代码描述就是操作式的。*声明式*规格说明不给出中间步骤的细节，只刻画最终结果的性质，以及它与初始状态的关系。

几乎在所有情况下，声明式规格说明都更可取。它们通常更短、更易于理解；最重要的是，不会不经意地暴露实现细节——客户端一旦依赖这些细节，实现一改，依赖就落空了。例如，如果我们想允许 `find` 的任一实现，就不该在规格说明里写方法「沿数组向下直到找到 `val`」：这种写法除了相当含糊之外，还暗示搜索从低索引走向高索引、返回的是最小索引，而设计规格说明的人未必是这个意思。

程序员有时会不自觉写成操作式规格说明，原因之一是想用规格说明注释向维护者解释实现。不要这样做。必要时，在方法体内写注释，而不是写在规格说明注释里。

对同一个规格说明，可能有多种声明式的表述方式：

```java
static boolean startsWith(String str, String prefix)
```

- 作用：当且仅当存在字符串 `suffix` 使得 `prefix` + `suffix` = `str` 时返回 true

```java
static boolean startsWith(String str, String prefix)
```

- 作用：当且仅当存在整数 `i` 使得 `str.substring(0, i)` = `prefix` 时返回 true

```java
static boolean startsWith(String str, String prefix)
```

- 作用：当且仅当 `str` 的前 `prefix.length()` 个字符正是 `prefix` 的字符时返回 true

为代码的客户端和维护者选出最清晰的表述，是我们自己的责任。

注意，这些 `startsWith` 规格说明没有前置条件，所以为了简洁，我们省略了 *requires: nothing*（要求：无）。

#### 阅读练习

**联合声明（Joint declaration）**

给定这份规格说明：

```java
static String join(String delimiter, String[] elements)
```

- 作用：把 `elements` 中的字符串依次拼接起来，但每拼一步，若后面还有元素，就插入一个 `delimiter`

把这份规格说明改写成声明式（而不是操作式）的写法，该选哪个？（单选）

- 作用：返回把所有元素添加进一个 [`new StringJoiner(delimiter)`](http://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/util/StringJoiner.html) 后的结果
- 作用：返回循环遍历 elements、交替追加元素和分隔符的结果
- 作用：返回按顺序连接的 elements，相邻两个元素之间插入 delimiter

<details>
<summary>答案</summary>

第三项。它只刻画最终结果的性质——元素按序连接、相邻元素之间插入分隔符——不描述任何计算步骤。第一项把另一个类的行为当作规格内容，还暴露了实现手段；第二项则是典型的操作式写法（「循环」「交替」都是步骤）。

</details>

## 更强与更弱的规格说明

上一篇阅读（[*规格说明*](https://web.mit.edu/6.031/www/sp21/classes/06-specifications/#behavioral_equivalence)）讨论过：只要两个实现都满足同一份规格说明，就可以放心地用一个实现替换另一个。但如果要改的不只是实现，还有*规格说明本身*呢？假设已有客户端依赖方法当前的规格说明。如何比较两份规格说明的行为，才能判断用新规格说明替换旧的是否安全？

为了回答这个问题，我们比较两份规格说明的强度。如果满足规格说明 S2 的实现集合是满足 S1 的实现集合的严格子集，就说 S2 比 S1 *更强*。

强弱的概念来自谓词逻辑。如果匹配谓词 P 的状态集合是匹配 Q 的状态集合的严格子集，就说谓词 P 比 Q 强（Q 比 P *弱*）。规格说明就是关于实现的谓词，因此把规格说明变强，就是缩小满足它的实现集合。不妨把「更强」理解为约束更多、更紧，把「更弱」理解为约束更少、更松。

注意，两个谓词 P 和 Q 也可能*互不可比*（incomparable）：两者互不为子集，既不强于也不弱于对方。

要判断一份规格说明比另一份强还是弱，就要比较两者前置条件和后置条件的强弱。前置条件是关于输入状态的谓词，把前置条件变强，意味着合法输入的集合变小。同样，后置条件是关于输出状态的谓词，后置条件越强，允许的输出和作用就越少。

现在可以给出这条规则：

> 当且仅当下列两条成立时，规格说明 S2 强于或等于规格说明 S1：
>
> - S2 的前置条件弱于或等于 S1 的前置条件；
> - 在满足 S1 前置条件的状态上，S2 的后置条件强于或等于 S1 的后置条件。

满足这两条时，满足 S2 的实现也可以用来满足 S1，在程序中用 S2 替换 S1 就是安全的。

这条规则蕴含几个要点。前置条件永远可以放心地减弱：对客户端的要求更少，绝不会让客户端为难。后置条件永远可以放心地加强：也就是对客户端做出更多承诺。

例如，`find` 的这份规格说明：

```java
static int findExactlyOne(int[] a, int val)
```

- 要求：`val` 在 `a` 中**恰好出现一次**

- 作用：返回满足 `a[i]` = `val` 的索引 `i`

可以替换为：

```java
static int findOneOrMore,AnyIndex(int[] a, int val)
```

- 要求：`val` 在 `a` 中**至少出现一次**

- 作用：返回满足 `a[i]` = `val` 的索引 `i`

它更强，因为前置条件更弱。这又可以替换为：

```java
static int findOneOrMore,FirstIndex(int[] a, int val)
```

- 要求：`val` 在 `a` 中**至少出现一次**

- 作用：返回满足 `a[i]` = `val` 的**最小**索引 `i`

它更强，因为后置条件更强。

那这份规格说明呢：

```java
static int findCanBeMissing(int[] a, int val)
```

- 要求：**无**

- 作用：返回满足 `a[i]` = `val` 的索引 `i`，**若不存在这样的 `i` 则返回 -1**

拿它和 `findOneOrMore,FirstIndex` 比较：前置条件同样更弱，但对满足 `findOneOrMore,FirstIndex` 前置条件的输入来说，后置条件*也*更弱了——*最小*索引的要求被去掉了。两份规格说明谁也不比谁强：它们不可比。

在练习中我们还会回到 `findCanBeMissing`，把它和其他规格说明比较。

## 图示规格说明

想象（非常抽象地）一个由所有可能的 Java 方法构成的空间。

这个空间里的每个点代表一个方法实现。

我们先画出[上文](https://web.mit.edu/6.031/www/sp21/classes/07-designing-specs/#deterministic_vs_underdetermined_specs)定义的 `findFirst` 和 `findLast`。回头看看代码：`findFirst` 和 `findLast` *不是规格说明*，它们是实现，方法体实现了实际的行为。所以我们把它们画成空间中的点。

![实现空间：findFirst 与 findLast 是两个点](assets/07-designing-specification/space1.svg)

一份规格说明在所有可能实现的空间中定义出一个*区域*。一个实现要么按照规格说明行事、满足「前置条件蕴含后置条件」的合同（在区域之内），要么不满足（在区域之外）。

`findFirst` 和 `findLast` 都满足 `findOneOrMore,AnyIndex`，所以都在这份规格说明定义的区域内。

![实现空间：findOneOrMore,AnyIndex 的区域包含 findFirst 与 findLast](assets/07-designing-specification/space2.svg)

可以想象客户端在一旁看着这个空间：规格说明充当防火墙。

- 实现者可以在规格说明区域内自由移动，修改代码而不用担心打扰客户端。这一点至关重要：实现者由此才能改进算法性能、让代码更清晰，或在发现 bug 后改变做法，等等。

- 客户端不知道自己会得到哪个实现。他们必须遵守规格说明，但也可以自由改变使用实现的方式，不用担心代码突然坏掉。

相似的规格说明之间是什么关系？假设从规格说明 S1 出发，得到一份新的规格说明 S2。

如果 S2 强于 S1，两份规格说明在图中是什么样子？

- 先看**加强后置条件**。如果 S2 的后置条件强于 S1 的后置条件，那么 S2 是更强的规格说明。

  想想加强后置条件对实现者意味着什么：自由变少了，对输出的要求更强了。也许他们过去靠返回任意索引 `i` 满足 `findOneOrMore,AnyIndex`，现在规格说明要求*最小*索引 `i`。于是现在有些实现*在* `findOneOrMore,AnyIndex` 之内，却在 `findOneOrMore,FirstIndex` 之外。

  会不会有实现*在* `findOneOrMore,FirstIndex` 之内、却在 `findOneOrMore,AnyIndex` 之外？不会。这些实现全都满足比 `findOneOrMore,AnyIndex` 要求更强的后置条件。

- 再想想**减弱前置条件**会发生什么，这同样会让 S2 更强。实现必须处理以前被规格说明排除的新输入。这些输入过去表现糟糕也不会被发现，现在糟糕的行为就暴露出来了。

可见 S2 强于 S1 时，它在图中定义的区域*更小*；更弱的规格说明定义的区域更大。

在我们的图中，`findLast` 从数组 `arr` 的末尾开始迭代，因此不满足 `findOneOrMore,FirstIndex`，在那个区域之外。

另一份规格说明 S3，如果既不强于也不弱于 S1，则可能与 S1 重叠（即存在只满足 S1 的实现、只满足 S3 的实现、以及同时满足两者的实现），也可能毫不相交。无论哪种情况，S1 和 S3 都不可比。

![实现空间：更强的规格说明区域更小，findLast 落在 findOneOrMore,FirstIndex 之外](assets/07-designing-specification/space3.svg)

#### 阅读练习

**变得更强（Bulking up）**

当一份规格说明被加强时：（选出所有适用项）

- 满足它的实现变少
- 满足它的实现变多
- 能使用它的客户端变少
- 能使用它的客户端变多
- 以上都不对

<details>
<summary>答案</summary>

勾选第 1、4 项。加强规格说明就是缩小满足它的实现集合，图中对应的区域变小。同时它对客户端做出更多承诺——前置条件更弱，意味着原本不能合法调用的客户端现在也能调用了——所以能使用它的客户端变多。

</details>

---

**强度即真理（Strength is truth）**

对于两份规格说明 A 和 B，下面哪些说法可能成立？（选出所有适用项）

- 1. A 可以强于 B，且 A 的前置条件比 B 弱
- 2. A 可以强于 B，且 A 的前置条件与 B 相同
- 3. A 可以强于 B，且 A 的前置条件比 B 强
- 4. A 可以强于 B，且 A 的前置条件与 B 不可比
- 5. A 与 B 可能互不可比

<details>
<summary>答案</summary>

第 1、2、5 项。按「当且仅当」规则，A 强于或等于 B 要求 A 的前置条件弱于或等于 B 的，且在 B 的前置条件覆盖的状态上 A 的后置条件强于或等于 B 的：前置条件更弱（第 1 项）或相同（第 2 项）都可以配合足够强的后置条件成立。第 3、4 项直接违反「前置条件弱于或等于」这一要求，不可能出现。互不可比（第 5 项）当然可能，比如 `findOneOrMore,FirstIndex` 与 `findCanBeMissing`。

</details>

---

**寻找 findExactlyOne（Finding findExactlyOne）**

再看这些 `find` 规格说明：

```java
static int findExactlyOne(int[] a, int val)
```

- 要求：`val` 在 `a` 中恰好出现一次

- 作用：返回满足 `a[i]` = `val` 的索引 `i`

```java
static int findOneOrMore,AnyIndex(int[] a, int val)
```

- 要求：`val` 在 `a` 中至少出现一次

- 作用：返回满足 `a[i]` = `val` 的索引 `i`

```java
static int findOneOrMore,FirstIndex(int[] a, int val)
```

- 要求：`val` 在 `a` 中至少出现一次

- 作用：返回满足 `a[i]` = `val` 的最小索引 `i`

```java
static int findCanBeMissing(int[] a, int val)
```

- 要求：无

- 作用：返回满足 `a[i]` = `val` 的索引 `i`，若不存在这样的 `i` 则返回 -1

我们已经知道 `findOneOrMore,FirstIndex` 强于 `findOneOrMore,AnyIndex`，后者又强于 `findExactlyOne`。`findExactlyOne` 在图中的位置是？（单选）

- ![区域示意图](assets/07-designing-specification/find1-small.svg)
  findOneOrMore,FirstIndex 包含 findExactlyOne
- ![区域示意图](assets/07-designing-specification/find1-between.svg)
  findOneOrMore,AnyIndex 包含 findExactlyOne；findOneOrMore,FirstIndex 与 findExactlyOne 不相交
- ![区域示意图](assets/07-designing-specification/find1-large.svg)
  findExactlyOne 包含 findOneOrMore,AnyIndex
- ![区域示意图](assets/07-designing-specification/find1-outside.svg)
  findExactlyOne 与 findOneOrMore,AnyIndex 不相交

<details>
<summary>答案</summary>

第三项。`findExactlyOne` 是三者中最弱的（区域最大）：任何满足更强规格说明的实现都自动满足它——`val` 恰好出现一次时，满足任一更强规格说明的实现都会返回那个唯一索引。反过来却不然：比如「`val` 恰好出现一次时返回正确索引，出现多次时返回 0」满足 `findExactlyOne`（多余的情况不受约束），却不满足 `findOneOrMore,AnyIndex`。所以 `findExactlyOne` 的区域把 `findOneOrMore,AnyIndex`（进而连同 `findOneOrMore,FirstIndex`）整个包住。

</details>

---

**寻找 findCanBeMissing（Finding findCanBeMissing）**

来确定 `findCanBeMissing` 在图中的位置。规格说明同上一题。

`findCanBeMissing` 与 `findExactlyOne` 相比如何？（单选）

- findCanBeMissing 弱于 findExactlyOne
- findCanBeMissing 强于 findExactlyOne
- findCanBeMissing 与 findExactlyOne 不可比

`findCanBeMissing` 与 `findOneOrMore,AnyIndex` 相比如何？（单选，选项同上）

`findCanBeMissing` 与 `findOneOrMore,FirstIndex` 相比如何？（单选，选项同上）

<details>
<summary>答案</summary>

前两问：`findCanBeMissing` 强于对方。它的前置条件（无）比两者都弱；而在两者前置条件覆盖的输入上——`val` 出现——「若不存在这样的 `i` 则返回 -1」这条分支用不上，它与对方对合法输出的要求一致（都要求返回一个匹配索引）。前置条件更弱、相应状态上后置条件不弱，所以 `findCanBeMissing` 强于 `findExactlyOne` 和 `findOneOrMore,AnyIndex`。

第三问：不可比。与 `findOneOrMore,FirstIndex` 相比，`findCanBeMissing` 的前置条件更弱，但「最小索引」的要求也被去掉了，后置条件同样更弱——一弱一强无法比较，这正是正文分析过的情形。

</details>

---

**找到了（Found）**

`findCanBeMissing` 在图中的位置是？（单选，规格说明同「寻找 findExactlyOne」）

- ![区域示意图](assets/07-designing-specification/find4-small.svg)
  findOneOrMore,FirstIndex 包含 findCanBeMissing
- ![区域示意图](assets/07-designing-specification/find4-overlap2.svg)
  findOneOrMore,FirstIndex 与 findCanBeMissing 不相交，findOneOrMore,AnyIndex 与 findCanBeMissing 重叠但互不包含
- ![区域示意图](assets/07-designing-specification/find4-overlap23.svg)
  findCanBeMissing 与 findOneOrMore,AnyIndex 和 findOneOrMore,FirstIndex 都重叠，且互不包含
- ![区域示意图](assets/07-designing-specification/find4-overlap3.svg)
  findOneOrMore,AnyIndex 包含 findCanBeMissing，findOneOrMore,FirstIndex 与 findCanBeMissing 重叠但互不包含
- ![区域示意图](assets/07-designing-specification/find4-outside.svg)
  findCanBeMissing 与 findOneOrMore,AnyIndex 不相交

<details>
<summary>答案</summary>

第四项。由上一题，`findCanBeMissing` 强于 `findOneOrMore,AnyIndex`，实现集合更小，所以它的区域落在 `findOneOrMore,AnyIndex` 之内；它与 `findOneOrMore,FirstIndex` 不可比但共享实现（比如「返回最小匹配索引，找不到返回 -1」同时满足两者），两者重叠却互不包含。第一项错在 `findOneOrMore,FirstIndex` 并不包含 `findCanBeMissing`——「返回最大匹配索引，找不到返回 0」满足前者却满足不了后者；第二、三项错在 `findOneOrMore,AnyIndex` 明明包含 `findCanBeMissing`；第五项错在两者明显相交。

</details>

## 设计好的规格说明

什么样的方法算是好方法？设计方法，主要就是写规格说明。

形式上，规格说明显然应当简洁、清晰、结构良好，易于阅读。

但内容层面就难以一概而论了。没有万无一失的规则，只有一些有用的准则。

### 规格说明应当连贯

连贯的规格说明对客户端来说是一个单一、完整的整体。规格说明不该有大量不同的情况。长长的参数列表、启用或关闭行为的布尔标志、复杂的逻辑，都是出问题的信号。考虑这份规格说明：

> `static int sumFind(int[] a, int[] b, int val)`
>
> 作用：返回数组 `a` 和 `b` 中 `val` 出现位置的所有索引之和

这是一个设计良好的函数吗？多半不是：它不连贯，因为它做了几件并不真正相关的事（在两个数组里查找，再对索引求和）。更好的做法是拆成两个独立的函数，一个负责查找索引，另一个负责求和。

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

除了[糟糕地使用全局变量](https://web.mit.edu/6.031/www/sp21/classes/04-code-review/#dont_use_global_variables)、[打印而不是返回](https://web.mit.edu/6.031/www/sp21/classes/04-code-review/#methods_should_return_results_not_print_them)、[提到局部变量（`words`）](https://web.mit.edu/6.031/www/sp21/classes/06-specifications/#what_a_specification_may_talk_about)之外，这份规格说明也不连贯。它做了两件不同的事：统计单词数和找最长单词。把这两个职责拆到两个不同的方法里，各自会更简单（易于理解），在其他场景也更有用（易于变更）。

### 调用的结果应当有信息量

考虑一个向映射中放入值的方法的规格说明，键的类型是 `K`，值的类型是 `V`：

```java
static V put(Map<K,V> map, K key, V val)
```

- 要求：`val` 可以是 `null`，`map` 也可以包含 null 值

- 作用：把 `(key, val)` 插入映射，覆盖 `key` 已有的映射；返回 `key` 原来的值，若没有则返回 `null`

注意，前置条件明确允许 null 值，所以这个 map 可以存储 `null`。但后置条件又把 `null` 用作键不存在时的特殊返回值。这意味着如果返回了 `null`，你分不清是这个键此前没有绑定过值，还是它恰好绑定到了 `null`。这个设计不太好：除非能确定没有插入过 `null`，否则返回值毫无用处。

### 规格说明应当足够强

当然，在一般情况下，规格说明要给客户端足够强的保证——它必须满足客户端的基本需求。描述特殊情况时则要格外小心，别让它们损害一个本会有用的方法。

例如，考虑这份规格说明：

```java
static void addAll(List<T> list1, List<T> list2)
```

- 作用：按顺序把 `list2` 的元素追加到 `list1`，一旦在 `list2` 中遇到 null 元素就抛出 `NullPointerException`

这份规格说明的写法是不合适的操作式风格，但我们先关注另一个问题。它比一份完全不提 null 元素的规格说明更强（因为不提就意味着 null [被隐含地禁止](https://web.mit.edu/6.031/www/sp21/classes/06-specifications/#do_not_allow_null_references)）。但对客户端来说，它还不够强、没什么用处：在抛出 `NullPointerException` 之前，它允许发生任意的修改。如果客户端捕获了这个异常，就没法知道 `list2` 的哪些元素真正进入了 `list1`。

可以进一步把它加强来改进这份规格说明，例如：

```java
static void addAll(List<T> list1, List<T> list2)
```

- 作用：按顺序把 `list2` 的元素追加到 `list1`。如果 `list2` 包含 null 元素，就抛出 `NullPointerException`，且不向 `list1` 追加任何元素。

### 规格说明也应足够弱

考虑这份打开文件的方法的规格说明：

```java
static File open(String filename)
```

- 作用：打开名为 `filename` 的文件

这是一份糟糕的规格说明。它缺少重要细节：文件是以读还是以写的方式打开？文件已经存在还是新创建？而且它太强了：它根本不可能保证打开文件。运行它的进程可能没有打开文件的权限，文件系统也可能出程序无法控制的问题。规格说明应该写得弱得多：它尝试打开文件，如果成功，文件具有某些性质。

### 规格说明应尽可能使用*抽象类型*

在[基础 Java（Basic Java）的 Java 集合一节](https://web.mit.edu/6.031/www/sp21/classes/02-basic-java/#arraylists_and_linkedlists_creating_lists)中我们早已看到，可以区分 `List`、`Set` 这类更抽象的概念和 `ArrayList`、`HashSet` 这类具体实现。

用*抽象类型*来写规格说明，给客户端和实现者都留出更多自由。在 Java 中，这通常意味着用接口类型（如 `Map`、`Reader`），而不用具体实现类型（如 `HashMap`、`FileReader`）。考虑这份规格说明：

```java
static ArrayList<T> reverse(ArrayList<T> list)
```

- 作用：返回一个新列表，元素是 `list` 的逆序，即对所有满足 0 ≤ `i` < `n` 的 `i` 都有 `newList[i]` = `list[n-i-1]`，其中 `n` = `list.size()`

这迫使客户端必须传入 `ArrayList`，也迫使实现者必须返回 `ArrayList`，哪怕双方也许更愿意用别的 `List` 实现。既然这份规格说明的行为不依赖 `ArrayList` 的任何特殊之处，最好用更抽象的 `List` 来写它。

## 前置条件还是后置条件？

另一个设计问题是：要不要用前置条件？如果用了，方法代码是否应该在继续执行前设法确认前置条件已满足？实际上，前置条件最常见的用途，恰恰是要求某个方法自己检查起来困难或代价高昂的性质。

如前所述，非平凡的前置条件给客户端带来不便：他们必须确保不在坏状态下调用方法（即不违反前置条件）；一旦违反，也没有可预期的办法从错误中恢复。所以方法的用户不喜欢前置条件。正因如此，Java API 的类通常把它写成后置条件：当参数不合适时抛出未检查异常。这种做法更容易找出调用方代码中导致传入坏参数的 bug 或错误假设。（注意：Java API 文档有时先像前置条件一样陈述一条要求，接着又保证违反该要求时会发生特定错误——这其实是后置条件，不是前置条件。）

一般而言，最好**快速失败**，尽可能靠近 bug 发生的地方，而不是让坏值传播到程序中远离根源的地方。例如，即使 `atan(y, x)` 的前置条件要求输入不是 (0,0)，它仍然值得检查这个错误并抛出一个带清晰错误信息的异常，而不是返回一个垃圾值或抛出误导性的异常。

有时，检查某个条件会让方法慢得无法接受，这种情况下前置条件往往是必要的。如果想用二分查找实现 `find`，就必须以前置条件要求数组已排序。强迫方法真的去*检查*数组是否有序，会毁掉二分查找的全部意义：以对数而非线性时间得到结果。

是否使用前置条件是一种工程判断。关键因素是检查的代价（编写和执行代码的成本）和方法的适用范围。如果方法只在类内部局部调用，只要仔细检查所有调用点，就能确保前置条件成立。但如果方法是公开的、由其他开发者使用，用前置条件就欠妥。此时应当像 Java API 的类那样，以抛出异常作为后置条件。

## 关于访问控制

阅读：Java 教程（Java Tutorials）中的 **[Packages（包）](http://docs.oracle.com/javase/tutorial/java/package/index.html)**（共 7 个短页面）。

阅读：Java 教程中的 **[Controlling Access（控制访问）](http://docs.oracle.com/javase/tutorial/java/javaOO/accesscontrol.html)**（共 1 页）。

记得在 Java Tutor 中完成这个类别：

![Eclipse 中的 Java Tutor 面板](assets/07-designing-specification/small-eclipse-window.png)

**✓** Access（访问控制）1/1

我们几乎给所有方法都用了 *public*，从没多想。把方法设为 public 还是 private，实际上是对类的合同做出的决定。public 方法可以被程序的其他部分自由访问。把方法设为 public，等于宣告它是类愿意提供的一项服务。如果所有方法都设为 public——包括那些其实只想在类内部使用的辅助方法——程序的其他部分就可能依赖它们，将来再想修改类的内部实现就更难了。代码就不那么**易于变更**了。

把内部辅助方法设为 public，还会让类的可见接口变得杂乱。把内部的东西保持 *private*，类的公共接口就更小、更连贯（也就是说只做一件事，并把它做好）。代码会更**易于理解**。

接下来几节课开始编写带有持久内部状态的类时，我们还会看到使用 *private* 的更有力理由。保护好这些状态，有助于让程序**远离 bug**。

## 关于静态方法与实例方法

阅读：CodeGuru 上的 **[the `static` keyword（`static` 关键字）](http://www.codeguru.com/java/tij/tij0037.shtml#Heading79)**。

我们也几乎给所有方法都用了 *static*，同样没怎么讨论过。*静态方法*不与类的任何特定实例关联，而*实例方法*（声明时不带 `static` 关键字）必须在特定对象上调用。

实例方法的规格说明写法与静态方法完全相同，只是常常会引用调用时所针对实例的性质。

例如，这份规格说明我们已经很熟悉了：

```
static int find(int[] arr, int val)
```

- 要求：`val` 在 `arr` 中出现

- 作用：返回满足 `arr[i]` = `val` 的索引 `i`

如果不使用 `int[]`，而是有一个专门存储整数数组的类 `IntArray` 呢？`IntArray` 类可能提供一个实例方法，规格说明如下：

```
int find(int val)
```

- 要求：`val` 在**该数组**中出现

- 作用：返回索引 `i`，使得**该数组中索引 `i` 处的值**为 `val`

关于实例方法的规格说明，后续课程还有很多要讲！

#### 阅读练习

**给我一个信号（Show me a sign）**

下面哪些是优秀规格说明的特征：（选出所有适用项）

- 1. 规格说明是声明式的
- 2. 规格说明是操作式的
- 3. 规格说明尽可能强
- 4. 规格说明尽可能弱
- 5. 实现可以忽略不合法的参数
- 6. 实现可以根据参数选用不同的算法
- 7. 规格说明利用了读者对实现的了解

<details>
<summary>答案</summary>

第 1、6 项。声明式规格说明不暴露实现细节，是正文反复推荐的形式，第 2 项恰与之相反。第 6 项正是适度欠定的好处：把算法的选择留给实现者，客户端不依赖具体算法，实现者可以按输入的特点更换算法。第 3、4 项都错：过强会承诺做不到的事（如 `open` 的例子），过弱则让返回值没有信息量，好规格说明讲究强度恰当。第 5 项错在应当快速失败，而不是默默忽略不合法的参数。第 7 项错在规格说明应独立于实现——读者不需要了解实现，这正是防火墙的意义。

</details>

---

**这个看法可真怪（That's an odd way of looking at it）**

```java
public static int secondToLastIndexOf(int[] arr, int val)
```

- 要求：`val` 在 `arr` 中出现**奇数次**

- 作用：返回满足 `arr[i]` = `val` 的第二大索引 `i`

下面哪些是对这份规格说明的合理批评？（选出所有适用项）

- 这份规格说明没有良好定义，我们无法实现它
- 这份规格说明不连贯
- 这份规格说明不是确定性的
- 这份规格说明不是操作式的

<details>
<summary>答案</summary>

只有第一项。前置条件允许 `val` 恰好出现一次（一次也是奇数次），可这时「第二大索引」根本不存在，后置条件无法满足——任何实现都无法符合这份规格说明，它没有良好定义。「第二大索引」在存在时是唯一的，所以规格说明是确定性的；它只做一件事（找倒数第二次出现的位置），算不上不连贯；不是操作式更是优点，谈不上批评。

</details>

---

**行为的怪癖（Behavioral oddities）**

仍考虑上面的 `secondToLastIndexOf` 规格说明。对下面每个测试用例，判断它是不是合法的测试用例；若不是，选出能让它合法的规格说明改法。（每题单选）

`[ 1, 3, 4 ], 3` 返回 `1`：

- 合法的测试用例
- 前置条件更弱、后置条件不变时可成为合法
- 前置条件更弱、后置条件更强时可成为合法
- 前置条件不变、后置条件更弱时可成为合法

`[ 1, 3, 3, 4 ], 3` 返回 `1`：

- 合法的测试用例
- 前置条件更弱、后置条件不变时可成为合法
- 前置条件更弱、后置条件更强时可成为合法
- 前置条件不变、后置条件更强时可成为合法

`[ 1, 3, 3, 3, 4 ], 3` 返回 `2`：

（选项同上一题）

`[ 3, 3, 3, 3 ], 3` 抛出异常：

- 合法的测试用例
- 前置条件更弱、后置条件不变时可成为合法
- 前置条件更弱、后置条件不同时可成为合法
- 前置条件不变、后置条件更强时可成为合法

<details>
<summary>答案</summary>

（a）前置条件不变、后置条件更弱。输入合法（3 出现一次，是奇数），但「第二大索引」在只有一个匹配时无定义，这份规格说明在这样的输入上无法满足。把后置条件放宽为「`val` 出现至少两次时返回第二大索引，只出现一次时返回那个唯一的索引」，输出就被唯一确定，测试断言的 1 恰好成为规格说明保证的结果。

（b）前置条件更弱、后置条件不变。3 出现两次（偶数），调用本身违反了前置条件，而测试用例必须遵守合同。把前置条件放宽为「至少出现两次」，调用就合法了，后置条件算出的第二大索引正是 1，与断言一致。

（c）合法的测试用例。3 出现三次（奇数），调用合法；匹配的索引是 {1, 2, 3}，第二大是 2，规格说明恰好保证返回 2。

（d）前置条件更弱、后置条件不同。3 出现四次（偶数），调用违反前置条件——即使实现碰巧抛出异常，测试也不能依赖前置条件被违反时的行为。要让它合法，得同时放宽前置条件（允许偶数次出现），并把后置条件改成承诺在某种条件下抛出异常。

</details>

---

**奇怪的文档（Odd doc）**

仍针对 `secondToLastIndexOf` 的规格说明，从下面的行中选出若干行，拼成这份糟糕规格说明的一份可行的 Javadoc 版本：（选出所有适用项）

- `/*`
- `/**`
- `* Finds the second-to-last occurrence of a value in an array.`
- `* Find j, the largest index such that arr[j] == val.`
- `* Then find i, the largest index such that i < j and arr[i] = val.`
- `* @param arr array to search`
- `* @param arr fixed-size array of integers to search`
- `* @param val value to search for`
- `* @param val value to search for, requires val appears in arr an odd number of times`
- `* @return index i`
- `* @return second-largest index i such that arr[i] = val`
- `*/`

<details>
<summary>答案</summary>

选：`/**`、`* Finds the second-to-last occurrence of a value in an array.`、`* @param arr array to search`、`* @param val value to search for, requires val appears in arr an odd number of times`、`* @return second-largest index i such that arr[i] = val`、`*/`。摘要句声明式地概括了方法做什么；前置条件按惯例写进 `@param`；后置条件写进 `@return`。不选 `/*`——Javadoc 必须以 `/**` 开头；「Find j…」「Then find i…」两行是操作式的步骤描述，规格说明不该这么写；「fixed-size array of integers」只是复述 `int[]` 的类型信息；不带 requires 的 `@param val` 和含糊的 `@return index i` 都漏掉了规格说明的实质内容。

</details>

## 小结

规格说明在实现者与客户端之间充当一道关键的防火墙——既隔开人与人（或同一个人的不同时期），也隔开代码与代码。[如上一篇所见](https://web.mit.edu/6.031/www/sp21/classes/06-specifications/#why_specifications)，它让独立开发成为可能：客户端可以自由编写使用模块的代码而无需看它的源代码，实现者也可以自由编写实现代码而无需知道它将如何被使用。

声明式规格说明在实践中最有用。前置条件会削弱规格说明，让客户端的日子更难过；但运用得当，它是软件设计者工具箱里的重要工具，让实现者能做出必要的假设。

一如既往，我们的目标是设计出让软件：

- **远离 bug**。没有规格说明，程序任何一处哪怕最微小的改动，都可能像倒下的第一张多米诺骨牌，把整个程序带垮。结构良好、连贯的规格说明把误解降到最少，让我们能借助静态检查、仔细推理、测试和代码评审，最大限度地写出正确的代码。

- **易于理解**。一份写得好的声明式规格说明，意味着客户端不必阅读或理解代码。你可能从没读过 [Python `dict.update` 的代码](https://hg.python.org/cpython/file/7ae156f07a90/Objects/dictobject.c#l1990)，而读它对 Python 程序员的作用，远不如[读那份声明式规格说明](https://docs.python.org/3/library/stdtypes.html#dict.update)。

- **易于变更**。恰当的弱规格说明给实现者自由，恰当的强规格说明给客户端自由。我们甚至可以改规格说明本身，而不必重新检查每一处使用——只要只在加强它们：减弱前置条件、加强后置条件。

## 更多练习

如果想对本篇阅读涵盖的概念做更多练习，可以访问[题库](https://qable.mit.edu:8001/practice.html#Designing%20Specs)。题目由往届学生和教师编写，仅供复习之用——做题不会影响你的课程成绩。

协作撰写，贡献者：Saman Amarasinghe、Adam Chlipala、Srini Devadas、Michael Ernst、Max Goldman、John Guttag、Daniel Jackson、Rob Miller、Martin Rinard、Armando Solar-Lezama。本作品依 [CC BY-SA 4.0](http://creativecommons.org/licenses/by-sa/4.0/) 许可发布。

MIT EECS

2021 春季课程网站存档　|　最新网站见 [mit.edu/6.031](http://web.mit.edu/6.031/)　|　[无障碍声明](http://accessibility.mit.edu/)
