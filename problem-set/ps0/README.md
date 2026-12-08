# [Problem Set 0: Turtle Graphics](https://ocw.mit.edu/ans7870/6/6.005/s16/psets/ps0/)

**欢迎来到 6.005**！

本课程关注软件的三项本质属性：

| 远离 bug | 易于理解 | 易于变更 |
| --- | --- | --- |
| 今天正确，在未知的未来同样正确。 | 与未来的程序员清晰地沟通，包括未来的你。 | 设计成无需重写即可适应变化。 |

本问题集的目的是：

- 介绍我们在 6.005 中将使用的工具，包括 Java、Eclipse、JUnit 和 Git；
- 介绍 6.005 问题集的流程；
- 以及练习 Java 基础，开始使用 Java 标准库中的工具。

在本问题集中，你应当专注于运用课上讨论的技术，编写**远离 bug**、**易于理解**的代码。

---

# 第一部分

## 问题 0：安装与设置

> 阅读并完成[**《快速开始》指南**](https://ocw.mit.edu/ans7870/6/6.005/s16/getting-started/)。该指南将带你逐步完成：
>
> - 安装 JDK、Eclipse 和 Git
> - 配置 Eclipse
> - 配置 Git
> - 学习并练习 Git 的基础用法

在开始本问题集之前，你需要先完成指南中的全部步骤。

## 问题 1：初始化 Git 仓库

这一流程对每个问题集都完全相同。

1. **初始化你的仓库**。

   在[这里](https://ocw.mit.edu/ans7870/6/6.005/s16/psets/ps0/ps0.zip)下载项目代码。在终端中，进入包含项目代码的文件夹并运行：

   ```
   git init
   ```

2. 克隆仓库之后，**把项目添加到 Eclipse**，以便你开展工作。

   注意：[《快速开始》第 2 步](https://ocw.mit.edu/ans7870/6/6.005/s16/getting-started/#config-eclipse)中有一些设置，你必须先完成，才能在 6.005 中使用 Eclipse。

   **导入项目**：

   - 在 Eclipse 中，依次进入 *File → Import… → Git → Projects from Git*
   - 在「Select Repository Source」页面，选择「Existing local repository」
   - 在「Select a Git Repository」中，点击 Add…，再点击 Browse… 定位到你的克隆所在的目录
   - 「Search results」列表中应当显示出你的克隆，名称末尾带「.git」；点击「Finish」
   - 在导入的「Select a wizard」一步，选择「Import existing projects」
   - 最后，在「Import projects」一步，确认已勾选 ps0，点击「Finish」

## 问题 2：用 `mayUseCodeInAssignment` 热身

- a. 查看 `rules` 包中 `RulesOf6005.java` 的源代码。你的热身任务是实现：

  ```java
  mayUseCodeInAssignment(
         boolean writtenByYourself, boolean availableToOthers,
         boolean writtenAsCourseWork, boolean citingYourSource,
         boolean implementationRequired)
  ```

  你可以在[课程主页](https://ocw.mit.edu/ans7870/6/6.005/s16/)的 [General Information](https://ocw.mit.edu/ans7870/6/6.005/s16/general/) 部分找到该政策。

- b. 实现这个方法后，运行 `RulesOf6005.java` 中的 `main` 方法。

  `public static void main(String[] args)` 是 Java 程序的入口点。在本例中，`main` 方法用输入参数调用 `mayUseCodeInAssignment` 方法。要在 `RulesOf6005` 中运行 `main`，请在 Package Explorer、Project View 或 Navigator View 中右键点击 `RulesOf6005.java` 文件，打开 *Run As* 选项，点击 *Java Application*。

## 单元测试

现在，我们可以用 `main` 方法加上一些肉眼检查来验证我们的实现是否正确。更一般地，程序往往有几十个方法需要测试；逐个用肉眼检查输出，既脆弱又耗时，本质上也无法扩展。

我们将改用*自动化单元测试*，它会运行一套测试，自动检验实现是否正确。在本问题集中，我们为不在屏幕上绘制图形的方法编写单元测试；为图形用户界面编写单元测试是更复杂的问题。

### 基于 JUnit 的自动化单元测试

[JUnit](https://www.junit.org/) 是一个被广泛采用的 Java 单元测试库，我们在 6.005 中会大量使用它。6.005 设计思想的重要组成部分，是把问题分解为最小且相互正交的单元，再把这些单元组装成更大的模块，构成最终的完整程序。这种做法的一个好处是，每个单元都能独立于其他单元得到充分测试，因此在重写代码、配置模块的过程中，就能很快隔离并修正故障。单元测试是为最小可测试的功能片段编写测试的技术，让复杂而正确的系统得以灵活、有机地演进。

只要用心编写单元测试，就能验证代码的正确性，并确信写出的程序行为符合预期。在 6.005 中，我们将使用 JUnit 第 4 版。

### JUnit 剖析

JUnit 单元测试是逐个方法编写的。一个类要被 JUnit 使用，并不需要做什么特殊的事，只要包含 JUnit 知道要调用的方法即可，我们把这些方法称为*测试方法*。测试方法用*注解*来指定。注解可以看作关键字（更准确地说，它是一类元数据），能附加到单个方法和类上。虽然注解本身不会改变 Java 程序的含义，但在编译期或运行期，其他代码可以检测到注解，并据此做出决策。在 6.005 中我们不会深入探讨注解，但你会见到注解的几个重要用法。

仔细查看 `RulesOf6005Test.java`，注意方法定义前面的 `@Test`。这就是注解的一个例子。JUnit 库用这个注解来确定运行单元测试时要调用哪些方法。`@Test` 注解标示一个测试方法；单个类里可以有任意多个测试方法。即使某个测试方法失败，其余的仍会运行。

单元测试方法可以调用 `assertEquals`、`assertTrue` 和 `assertFalse`：`assertEquals` 是一个断言，把两个对象相互比较，不相等就失败；`assertTrue` 检查条件是否为真；`assertFalse` 检查条件是否为假。[这里是 JUnit 支持的所有断言列表](https://junit.org/javadoc/latest/index.html?org/junit/Assert.html)。如果测试方法中的某个断言失败，该测试方法会立即返回，JUnit 会为该测试记录一次失败。

- c. 运行单元测试。

  要运行 `RulesOf6005Test` 中的测试，请在 Package Explorer、Project View 或 Navigator View 中右键点击 `RulesOf6005Test.java` 文件，打开 *Run As* 选项，点击 *JUnit Test*，你应当会看到 JUnit 视图出现。

  如果你的 `mayUseCodeInAssignment` 实现正确，你应当会看到绿色条，表明所有测试（只有 1 个测试，包含 2 个断言）都通过了。

- d. 试着把你的实现*改坏*，再运行一次 `RulesOf6005Test`。

  这次你应当会在 JUnit 视图中看到红色条。点击 `testMayUseCodeInAssignment`，下方的框中会出现一个*堆栈跟踪*，简要说明哪里出了问题。双击失败堆栈跟踪中的某一行，会调出跟踪中该栈帧对应的代码。这对你自己代码对应的行最有用；堆栈跟踪中也会包含属于 Java 库或 JUnit 本身的行。

- e. 改坏到此为止：把你的实现修好，恢复正确。确保测试通过。

  通过我们提供的 JUnit 测试**并不**一定意味着你的代码完美无缺。你需要仔细审读函数的规格说明，并**始终自己编写 JUnit 测试**来验证你的代码。

## 问题 3：提交并推送 `RulesOf6005`

实现完函数并验证其正确性之后，我们来做第一次提交。

1. 首先，在终端中切换目录（`cd`）到你的克隆，然后运行下面的命令，了解一下周围的情况：

   ```
   git status
   ```

   这条命令会显示项目目录中已创建、已删除和已修改的文件。你应当看到 `RulesOf6005.java` 列在「Changes not staged for commit」之下。这表示 Git 看到了这个改动，但你（还）没有要求 Git 把这个改动纳入下一次提交。

2. 你可以运行命令

   ```
   git diff
   ```

   来查看你的改动。（**注意**：当 diff 超过一页长时，使用方向键。按 `q` 退出 diff。）

3. 提交之前，文件必须先*暂存*。暂存一个文件很简单：

   ```
   git add <filename>
   ```

   所以，使用

   ```
   git add src/rules/RulesOf6005.java
   ```

   来暂存这个文件。如果你添加了更多测试，也应当暂存测试文件。

4. 另外，在真正提交之前先审查一遍提交内容，总是一个好主意。再运行一次

   ```
   git status
   ```

   可以看到你的改动现在列在「Changes to be committed」之下。此时运行

   ```
   git diff
   ```

   这些改动不再显示！要用

   ```
   git diff --staged
   ```

   才能确切看到如果现在提交，Git 会记录什么。

5. 准备好了吗？执行提交：

   ```
   git commit
   ```

   它会先打开你的默认编辑器，让你写一条提交消息，然后把改动真正提交到本地。提交消息应当按照 [Git 规范](https://git-scm.com/book/ch5-2.html#Commit-Guidelines)书写：一行以内的简短摘要，随后空一行，必要时再写更长的说明。

   **如果 Git 警告你要配置默认身份，或者你无法编辑提交消息**，说明你没有按照《快速开始》指南的说明操作。[《快速开始》第 5 步](https://ocw.mit.edu/ans7870/6/6.005/s16/getting-started/#config-git)中有一些设置，你必须在使用 Git 之前完成。

   现在再运行一次

   ```
   git status
   ```

   可以看到你的改动已经不再列出来了。

6. 你可以用命令

   ```
   git log
   ```

   查看项目的提交历史。现在你应当看到两个提交：用起始代码创建问题集仓库的初始提交，和你刚刚做的提交。

   **重要**：此刻新提交只存在于本地历史中，尚未存入你的远程仓库。这是 Git 有别于 Subversion、CVS 等集中式系统的一个重要方面。

---

# 第二部分

## 海龟绘图与 Logo 语言

[Logo](https://en.wikipedia.org/wiki/Logo_%28programming_language%29) 是 MIT 创造的一门编程语言，最初用来在空间中移动一个机器人。海龟绘图是后来加入 Logo 语言的功能，让程序员能向屏幕上的「海龟」发出一连串命令；海龟移动时会画出一条线。许多不同的编程语言也加入了海龟绘图，[包括 Python](https://docs.python.org/2/library/turtle.html)；在那里它是标准库的一部分。

在问题集 0 的剩余部分，我们将使用一个简单的 Java 版海龟绘图，它包含 Logo 语言的一个受限子集：

- `forward(units)`

  沿当前方向把海龟移动 *units* 像素，units 是一个整数。按照 Logo 的原始惯例，海龟初始朝上。

- `turn(degrees)`

  把海龟向右（顺时针）旋转 *degrees* 角度，degrees 是一个双精度浮点数。

你可以在 `Turtle.java` 中看到这些命令的定义。

**在下列方法的代码中，不得使用 `forward` 和 `turn` 以外的任何海龟命令**。

## 问题 4：`drawSquare`

查看 `turtle` 包中 `TurtleSoup.java` 的源代码。

你的任务是实现 `drawSquare(Turtle turtle, int sideLength)`，使用上面介绍的两个方法：`forward` 和 `turn`。

实现方法之后，运行 `TurtleSoup.java` 中的 `main` 方法。这里的 `main` 方法只是创建一只新海龟，调用你的 `drawSquare` 方法，然后指示海龟开始绘图。通过 *Run → Run As… → Java Application* 运行该方法。会弹出一个窗口；点击「Run!」按钮后，你应当看到画布上画出一个正方形。

## 问题 5—10：多边形与朝向

**详细要求请阅读 `TurtleSoup.java` 中每个待实现函数声明上方的规格说明。处理整数与浮点数混合的计算时要小心**。

下面的任何*方法声明*（[什么是声明？](https://docs.oracle.com/javase/tutorial/java/javaOO/methods.html)）都不应当改动。如果这样做，你可能会在这个问题集上得**零分**。

### 绘制多边形

- 实现 `calculateRegularPolygonAngle`

  正多边形的内角有一个简单的公式；先试着自己推导，再去 Google、Bing 或 DuckDuckGo 搜索。

- 运行 `TurtleSoupTest` 中的 JUnit 测试

  测试 `calculateRegularPolygonAngle` 的那个方法现在应当通过，显示绿色而不是红色。

  如果 `testAssertionsEnabled` 失败，说明你没有按照《快速开始》指南的说明操作。[《快速开始》第 2 步](https://ocw.mit.edu/ans7870/6/6.005/s16/getting-started/#config-eclipse)中有一些设置，你必须在使用 Eclipse 之前完成。

- 实现 `calculatePolygonSidesFromAngle`

  这个函数做的是上一个函数的逆运算；同样用那个简单公式即可。不过，**务必正确地四舍五入**到最接近的整数。与其自己实现舍入，不如查看 Java 的 [`java.lang.Math`](https://docs.oracle.com/javase/8/docs/api/?java/lang/Math.html) 类，找到合适的函数来用。

- 实现 `drawRegularPolygon`

  使用你实现的 `calculateRegularPolygonAngle`。要测试这个方法，把 `main` 方法改为调用 `drawRegularPolygon`，确认你看到的是预期的结果。

### 计算朝向

- 实现 `calculateHeadingToPoint`

  这个函数计算从当前点到达目标点所需的 `turn` 参数，当前朝向作为一个附加参数。例如，海龟位于 (0,1)、朝向 30 度，必须到达 (0,0)，那么它必须再转 150 度，因此 `calculateHeadingToPoint(30, 0, 1, 0, 0)` 会返回 `150.0`。

- 实现 `calculateHeadings`

  务必在这里使用你实现的 `calculateHeadingToPoint`。关于如何使用 Java 的 `List` 接口和实现它的类，请查阅 Java 库文档中的 [`java.util.List`](https://docs.oracle.com/javase/8/docs/api/?java/util/List.html)。注意，对一个包含 *n* 个点的列表，你要返回 *n-1* 个朝向调整；这些调整构成的列表可用来引导海龟前往列表中的每个点。例如，如果输入列表是 `xCoords=[0,0,1,1]` 和 `yCoords=[1,0,0,1]`（表示点 (0,1)、(0,0)、(1,0) 和 (1,1)），返回的列表将是 `[180.0, 270.0, 270.0]`。

## 问题 11：个人艺术作品

- 实现 `drawPersonalArt`

  在这个函数中，你可以自由绘制任何你想要的作品。你的作品会同时从美观程度和绘制它的代码两方面来评判。作品不需要复杂，但应当不止几条线。请使用辅助方法、循环等手段，而不是简单罗列 forward 和 turn 命令。

  **仅对 `drawPersonalArt`，你还可以使用 `Turtle` 的 `color` 方法来改变画笔颜色**。你只能使用提供的颜色。

  [这里](https://www.google.com/search?q=python+turtle+example+images)有一些例子，展示了海龟绘图能以程序化的方式生成哪些图像；不过要注意，其中许多使用的命令比我们这里提供的更多。修改 `main` 方法，查看你的函数的结果。
