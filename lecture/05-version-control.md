# [Reading 5: 版本控制](https://web.mit.edu/6.031/www/sp21/classes/05-version-control/)

#### Java Tutor 练习

继续在 Java 上取得进展，完成 Java Tutor 中的这些类别：

![Eclipse 窗口](assets/05-version-control/small-eclipse-window.png)

- ✓ More Statements（更多语句）1/1
- ✓ Java Library（Java 库）1/1

**6.031 中的软件**

| 远离 bug | 易于理解 | 易于变更 |
| :--- | :--- | :--- |
| 今天正确，在未知的将来也正确。 | 与未来的程序员（包括未来的你）清晰地沟通。 | 设计上能适应变更，无需重写。 |

**目标**

- 知道版本控制是什么，我们为什么要使用它
- 理解 Git 如何以图的形式存储版本历史
- 练习阅读、创建和使用版本历史

---

## 引言

[版本控制系统](http://en.wikipedia.org/wiki/Revision_control)是软件工程世界不可或缺的工具。几乎每个项目——严肃的也好、业余爱好也罢，开源的也好、专有的也罢——都在使用版本控制。没有版本控制，一群程序员都在编辑同一个项目的代码，协调起来会让人苦恼到想拔头发。

---

### 你已经用过的版本控制系统

- Dropbox
- [撤销/重做缓冲区](http://en.wikipedia.org/wiki/Undo)
- 保留文件的多个带版本号的副本

| 📄 | 📄 | 📄 |
| :---: | :---: | :---: |
| My Report | My Report v2 | My Report v3 |
| My Report final | My Report final-v2 | My Report final-v2-fix-part-5 |

---

## 发明版本控制

假设 [Alice](http://en.wikipedia.org/wiki/Alice_and_Bob) 独自做一个问题集。

起初，她的 pset 里只有一个文件 `Hello.java`，她一连做了好几天。

| 👤 Alice | 版本 1：`Hello.java` |
| :---: | :---: |

就在要提交 pset 评分前的最后一刻，她发现自己做的一个改动毁掉了一切。要是能回到过去、找回过去的版本就好了！

一个简单的做法——坚持保存备份文件——就能解决问题。

Alice 凭自己的判断决定何时到了值得保存代码的里程碑。她把 `Hello.java` 的各版本保存为 `Hello.1.java`、`Hello.2.java` 和 `Hello.java`。按照惯例，最新版本就叫 `Hello.java`，以免让 Eclipse 混淆。我们把最新版本称为 **head**（头）。

| 👤 Alice | 版本 1：`Hello.1.java` | 版本 2：`Hello.2.java` | 版本 3：`Hello.java`（HEAD） |
| :---: | :---: | :---: | :---: |

现在，当 Alice 发现版本 3 有致命缺陷时，只需把版本 2 复制回来、放回当前代码的位置，灾难就躲过去了！但如果版本 3 既有好的改动又有坏的改动呢？Alice 可以手动比较文件找出各处改动，把它们分为好的和坏的，再把好的改动复制进版本 2。

这很费工夫，而且肉眼很容易漏掉改动。好在有比较文本的标准软件工具；在 UNIX 世界里，[`diff`](http://en.wikipedia.org/wiki/Diff) 就是其中之一。更好的版本控制系统会让 diff 易于生成。

Alice 还想防范笔记本被公交车碾过的意外，所以她在云端保存工作备份：每当对工作目录的内容满意时，就上传一次。

就算笔记本真的被压扁了，Alice 也能取回备份，在一台新机器上继续做 pset，并且仍能随意「时间旅行」、回到旧版本。

| ☁ 云端 | 版本 1：`Hello.1.java` | 版本 2：`Hello.2.java` | 版本 3：`Hello.java` |
| :---: | :---: | :---: | :---: |
| ↕ | ↕ | ↕ | ↕ |
| 👤 Alice | 版本 1：`Hello.1.java` | 版本 2：`Hello.2.java` | 版本 3：`Hello.java` |

此外，她可以在多台机器上开发 pset，把云服务商当作公共交换点。Alice 在笔记本上做一些改动并上传到云端；然后在自家台式机上下载下来，再做一些工作，把改进后的代码（连同旧文件版本一起）上传回云端。

不过，这种方式稍不留神就会出问题。假设她在笔记本上开始编辑 `Hello.java`，做出「版本 5」，随后被别的事分了心，忘了这些改动。后来，她又在自家台式机上做一个新的「版本 5」，包含*不同的*改进。这两个版本按「笔记本」（laptop）和「台式机」（desktop）分别记作「5L」和「5D」。

| | ☁ 云端 | |
| :---: | :---: | :---: |
| | ↕　　↕ | |
| 👤 Alice（笔记本）<br>版本 5L：`Hello.java` | | 👤 Alice（台式机）<br>版本 5D：`Hello.java` |

到了把改动上传到云端的时候，事故就有机会发生了！Alice 可能把本地所有文件都复制进云端，导致云端只剩版本 5D。随后 Alice 从云端同步到笔记本，可能覆盖掉版本 5L，丢掉有价值的改动。此时 Alice 真正想要的是*合并*（merge）：以两个版本 5 为基础创建一个新版本。

到此为止，仅考虑单个程序员独自工作的场景，我们已经列出了版本控制方案应当支持的一组操作：

- **回退**（reverting）到过去的版本
- **比较**（comparing）两个不同的版本
- 把完整版本历史*推送*（pushing）到另一个位置
- 从该位置*拉取*（pulling）历史
- **合并**（merging）从同一早期版本分出的各版本

---

### 多个开发者

现在把另一个开发者 Bob 加进画面。情形与我们刚才设想的没有太大不同。

| | ☁ 云端 | |
| :---: | :---: | :---: |
| | ↕　　↕ | |
| 👤 Alice<br>版本 5A：`Hello.java`、`Greet.java` | | 👤 Bob<br>版本 5B：`Hello.java`、`Greet.java` |

这里的 Alice 和 Bob，就像在两台不同电脑上工作的两个 Alice。他们不再共享同一个大脑，因此在向共享云服务器推送和拉取时，遵守严格的纪律就更加重要。两位程序员必须协调出一套版本编号方案。理想情况下，这套方案能为*整组文件*起清晰的名字，而不只是单个文件。（文件相互依赖，孤立地考虑单个文件容易造成不一致。）

只上传新的源文件，并不是向他人传达一组改动的高层想法的好办法。所以再加一个日志（log），用一条简短的、由人撰写的消息，记录每个版本由*谁*编写、*何时*定稿、*改了什么*。

| | ☁ 云端 | |
| :---: | :---: | :---: |
| | ↕　　↕ | |
| ✏ 日志：1: Alice, 7pm, …<br>…<br>4: Bob, 8pm, …<br>5A: Alice, 9pm, …<br>👤 Alice<br>版本 5A：`Hello.java`、`Greet.java` | | 👤 Bob<br>版本 5B：`Hello.java`、`Greet.java`<br>✏ 日志：1: Alice, 7pm, …<br>…<br>4: Bob, 8pm, …<br>5B: Bob, 9pm, … |

现在再推送一个新版本就变得复杂一些，因为还要合并日志。日志结构简单，比合并 Java 文件容易——但如果没有工具支持，Alice 和 Bob 就得手动完成！我们还希望日志与实际可用的文件集保持一致：对每条日志项，都应当能方便地提取出该项产生时项目的完整文件集。

有了日志，各种有用的操作随之而来。我们可以只看某个文件的日志：把日志视图限制在涉及修改该文件的那些改动上。还可以用日志查明每行代码出自哪次改动，更进一步，查明出自哪个人，这样代码出问题时就知道该找谁抱怨了。这类操作手动做起来很繁琐；版本控制系统中的自动化操作称为 annotate（标注），或者不幸地，blame（怪罪）。

---

### 多个分支

有时，让一部分开发者分出去、在一个*分支*（branch）上工作是合理的：分支是一个平行的代码宇宙，比如用来试验新功能。在这个功能完成之前，其他开发者不想把它拉进来，哪怕期间产生了多个相互配合的版本。即使是单个开发者，创建分支也可能有用，理由与 Alice 起初虽独自工作却仍使用云服务器相同。

一般来说，拥有多个共享位置来交换项目状态会很有用。可以同时存在多个分支位置，每个由若干程序员共享。配置得当的话，任何程序员都能从任意位置拉取、向任意位置推送，为协作模式带来极大的灵活性。

---

### 令人震惊的结论

当然，这些其实都不算发明：[Git](http://git-scm.com/) 已经替你做好了这一切，许多其他版本控制系统也是如此。

---

### 分布式与集中式

[CVS](https://www.nongnu.org/cvs/)、[Subversion](http://subversion.apache.org/) 等传统的*集中式*版本控制系统，只实现了我们上面设想的一部分。它们以一台主服务器支撑协作图——谁与谁共享哪些改动——其余副本只与主服务器通信。

在集中式系统中，所有人都必须向主仓库共享工作、从主仓库获取工作。改动只要*在主仓库里*，就安全地存进了版本控制，因为那是唯一的仓库。

| 👤 Dan | | 👤 Carol |
| :---: | :---: | :---: |
| ↕ | | ↕ |
| | ☁ 云端 | |
| ↕ | | ↕ |
| 👤 Alice | | 👤 Bob |

相比之下，[Git](http://git-scm.com/)、[Mercurial](https://www.mercurial-scm.org/) 等*分布式*版本控制系统允许各种各样的协作图：团队或团队的小分组可以轻松试验代码和历史的替代版本，一旦确定某个版本是好想法，就把各版本合并到一起。

在分布式系统中，所有仓库一律平等，由用户为它们分配不同的角色。不同用户可能向不同的仓库共享工作，团队必须决定改动怎样才算*进入版本控制*：某个程序员仓库里的改动，是否要先共享给一个*指定的*合作者或服务器，团队其他成员才承认它为正式改动？

| 👤 Dan | ⇄ | 👤 Carol |
| :---: | :---: | :---: |
| ↕ | | ↕ |
| | ☁ 云端 | |
| ↕ | | ↕ |
| 👤 Alice | ⇄ | 👤 Bob |

#### 阅读练习

##### 更平等（More equal）

在 6.031 中，下列哪个问题集仓库有特殊角色？

- github.mit.edu 上 `6031-sp21` 中的仓库
- Didit 上的仓库
- 你笔记本上的仓库
- 你台式机上的仓库

<details>
<summary>答案</summary>

github.mit.edu 上的仓库有特殊角色：你推送上去的工作可以被打分。

Didit 系统会临时克隆你的 github.mit.edu 仓库来构建并测试代码，随后就把临时克隆丢弃。

笔记本或台式机上的仓库（我们通常称它们为克隆，以强调其创建方式）很好用，但必须记得把提交推送到 github.mit.edu。

</details>

---

### 版本控制术语

- **仓库**（repository）：项目中各版本的本地或远程存储
- **工作副本**（working copy）：项目的一份本地可编辑副本，供我们工作
- **文件**（file）：项目中的单个文件
- **版本**（version）或**修订**（revision）：项目内容在某一时刻的记录
- **更改**（change）或**差异**（diff）：两个版本之间的不同之处
- **头**（head）：当前版本

---

### 版本控制系统的特性

- **可靠**：版本想留多久就留多久；允许备份
- **多文件**：跟踪整个项目的版本，而不是单个文件
- **有意义的版本**：改了什么，为什么改？
- **回退**：恢复旧版本，可以整体恢复，也可以部分恢复
- **比较版本**：看清改动内容
- **回顾历史**：整个项目或单个文件均可
- **不只用于代码**：文章、图片等

它还应当**允许多人协作**：

- **合并**：把从同一先前版本分出的各版本合到一起
- **追踪责任**：那次改动是谁做的，那行代码是谁碰的？
- **并行工作**：允许一个程序员独立工作一段时间（不放弃版本控制）
- **进行中的工作**：允许多个程序员共享未完成的工作（不干扰他人，也不放弃版本控制）

---

## Git

6.031 使用的版本控制系统是 [Git](http://git-scm.com/)。它功能强大，值得学习，但用户界面可能让人极其沮丧。什么是 Git 的用户界面？

- **在 6.031 中，我们将在命令行上使用 Git。**命令行是绕不开的现实，正因为它非常强大，才无处不在。
- 命令行会让你很难看清仓库里正在发生什么。Mac 和 Windows 上可以试试 [SourceTree](http://www.sourcetreeapp.com/)（见右图）。在任何平台上，[gitk](http://git-scm.com/docs/gitk) 都能提供基本的 Git 图形界面。其他选择可以问 Google。

![SourceTree 界面](assets/05-version-control/sourcetree.png)

关于 Git 工具的重要提示：

- Eclipse 内置 Git 支持。按照[问题集说明](https://web.mit.edu/6.031/www/sp21/psets/ps0/)操作，Eclipse 会知道项目在 Git 中，并显示有用的图标。但是，我们**不**推荐使用 Eclipse 的 Git 界面来修改代码、提交等，课程组也可能无法帮你解决相关问题。
- [GitHub](http://github.com/) 为 Mac 和 Windows 提供桌面应用。GitHub 应用会改变某些 Git 操作的工作方式，因此如果你使用 GitHub 应用，课程组将无法提供帮助。

---

### Git 入门

在 [Git](http://git-scm.com/) 网站上，有两个特别有用的资源：

- [*Pro Git*](http://git-scm.com/book) 涵盖了关于 Git 你可能需要知道的一切。
- [Git 命令参考](http://git-scm.com/docs)可以查阅 Git 命令的语法。

> 你已经完成了 **[PS0](https://web.mit.edu/6.031/www/sp21/psets/ps0/#clone)** 和 **[Getting Started 中的 Git 入门](https://web.mit.edu/6.031/www/sp21/getting-started/#git)**。

---

### Git 对象图

阅读：[*Pro Git* 1.3：Git 是什么？](https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F)

> 中文版见[此处](https://git-scm.com/book/zh/v2/%E8%B5%B7%E6%AD%A5-Git-%E6%98%AF%E4%BB%80%E4%B9%88%EF%BC%9F)

那篇阅读介绍了 Git 仓库的三个组成部分：`.git` 目录、工作目录和暂存区。

我们对 Git 做的一切操作——clone、add、commit、push、log、merge 等——都是在一个图数据结构上的操作：它存储着项目文件的所有版本，以及描述这些改动的所有日志项。**Git 对象图**存储在本地仓库的 `.git` 目录中。图的另一份副本——比如 PS0 的——在 github.mit.edu 上，存放在某个 IS&T 数据中心里，以 [`6031-sp21`](https://github.mit.edu/6031-sp21/) 下的 `ps0-«your username»` 对外提供。

---

## 用 `git clone` 复制对象图

怎样把对象图从 github.mit.edu（或任何其他远程存储）拿到本地机器上，开始做问题集？**`git clone`** 复制这个图。

假设你的用户名是 `bitdiddle`：

```bash
git clone ssh://github.mit.edu/.../ps0-bitdiddle.git ps0
```

把鼠标悬停或轻点每一步，下图会随之更新：

1. 创建空的本地目录 `ps0` 以及 `ps0/.git`。

   ![git clone 第 1 步：创建空目录](assets/05-version-control/hello-git-clone-0.png)

2. 连接 github.mit.edu，把对象图从 `ps0-bitdiddle.git` 复制到 `ps0/.git`。

   ![git clone 第 2 步：复制对象图](assets/05-version-control/hello-git-clone-1.png)

3. **检出** **`main` 分支**的当前版本。

   ![git clone 第 3 步：检出 main 分支](assets/05-version-control/hello-git-clone-2.png)

我们还没有解释对象图里有什么。但在那之前，先理解 `git clone` 的第 3 步：检出 `main` 分支的当前版本。

对象图在磁盘上以一种便于高效执行 Git 操作的结构存储，但并不是我们容易直接使用的格式。在 [Alice 发明的版本控制方案](https://web.mit.edu/6.031/www/sp21/classes/05-version-control/#inventing_version_control)中，`Hello.java` 的当前版本就叫 `Hello.java`，因为她需要能正常编辑它。在 Git 中，我们通过从对象图**检出**（checking out）文件来得到普通副本。这些就是我们在 Eclipse 中看到并编辑的文件。

上文还提到，支持版本历史中的[多个*分支*](https://web.mit.edu/6.031/www/sp21/classes/05-version-control/#multiple_branches)也许有用。对做长期项目的大团队来说，多分支必不可少。为保持简单，6.031 不使用分支，也不建议你创建分支。每个 6.031 Git 仓库都有一个名为 `main` 的默认分支，我们所有的工作都在 `main` 分支上进行。（默认分支按旧惯例曾叫 `master`。在网上的 Git 教程或 Stack Overflow 回答里看到 `master` 时，直接把它替换为 `main` 即可。）

于是，`git clone` 的第 2 步为我们带来对象图，第 3 步带来一个装满可编辑文件的**工作目录**，起点是项目的当前版本。

现在终于可以深入这个对象图了！

克隆一个示例仓库：**`https://github.com/6031/ex05-hello-git`**

使用 [Getting Started](https://web.mit.edu/6.031/www/sp21/getting-started/#git) 或 [*Pro Git* 2.3：查看提交历史](http://git-scm.com/book/en/v2/Git-Basics-Viewing-the-Commit-History)中的命令，或者借助 [SourceTree](http://www.sourcetreeapp.com/) 之类的工具，自己把这个小项目的历史讲清楚。

下面是此示例仓库 [`git lol`](https://web.mit.edu/6.031/www/sp21/getting-started/#git-lol) 的输出：

```
* b0b54b3 (HEAD, origin/main, origin/HEAD, main) Greeting in Java
*   3e62e60 Merge
|\  
| * 6400936 Greeting in Scheme
* | 82e049e Greeting in Ruby
|/  
* 1255f4e Change the greeting
* 41c4b8f Initial commit
```

Git 项目的历史是一个[**有向无环图**](http://en.wikipedia.org/wiki/Directed_acyclic_graph)（DAG）。历史图是存储在 `.git` 中的完整对象图的主干，我们先花点时间专注于它。

![示例仓库的历史图](assets/05-version-control/hello-git-history.png)

历史图中的每个节点都是一个**提交**，也叫**版本**或**修订**：项目在那一时刻全部文件的一幅完整快照。你可能还记得[早前的阅读](https://web.mit.edu/6.031/www/sp21/getting-started/#getting_the_history_of_the_repository)里讲过，每个提交都由唯一的 ID 标识，显示为一个十六进制数。

除初始提交外，每个提交都指向一个**父**提交（parent）。例如，提交 `1255f4e` 的父提交是 `41c4b8f`：意思是 `41c4b8f` 先发生，然后才有 `1255f4e`。

有些提交共享同一个父提交。它们是从同一个先前版本分出的不同版本，比如因为两个开发者在独立地工作。

还有的提交可以有两个父提交。这样的提交把分叉的历史重新接在一起，比如那两位开发者随后把各自的工作合并了。

分支——记住，`main` 目前是我们唯一的分支——只是一个指向某个提交的名字。

最后，HEAD 指向我们当前的提交——差不多是这样。我们还得记住自己正在哪个分支上工作。所以 HEAD 指向当前分支，当前分支再指向当前提交。

使用 [Getting Started](https://web.mit.edu/6.031/www/sp21/getting-started/#git) 或 [*Pro Git*](http://git-scm.com/book/en/v2) 中的命令，或者借助 SourceTree 之类的工具，检验一下你对这个示例仓库的理解……

#### 阅读练习

##### HEAD 计数（HEAD count）

在示例仓库中……

这个项目有多少个提交？

> 例如用 `git log` 查看它们。

`hello.txt` 有多少个不同的版本？

> 例如用 `git log hello.txt` 只查看修改过该文件的提交。

项目中新增了多少个文件？

已有文件被修改了多少次？

文件又被删除了多少次？

> 最后三个问题可以用 `git log --name-status` 回答：`A` 表示新增文件，`M` 表示修改，`D` 表示删除。

<details>
<summary>答案</summary>

提交共 **6** 个（`git lol` 里的每一行各是一个提交，包括顶上的合并提交）。

`hello.txt` 有 **2** 个不同的版本：`41c4b8f` 创建它，`1255f4e` 修改过一次，之后所有提交共享同一份内容。

新增文件 **7** 个：`hello.txt`、`hello.rb`、`hello.scm`，以及 `b0b54b3` 一起加进来的 `Hello.java`、`.classpath`、`.gitignore`、`.project`。

已有文件被修改 **1** 次（`1255f4e` 修改 `hello.txt`）。

文件被删除 **0** 次。

</details>

---

##### 第一印象

`hello.txt` 最初的内容是什么？

<details>
<summary>答案</summary>

`Hello, version control!`。这是初始提交 `41c4b8f` 写入的内容；`1255f4e` 把它改成了 `Hello again, version control!`。用 `git show 41c4b8f:hello.txt` 就能看到。

</details>

---

##### 图形化（Graph-ical）

下列哪些是此仓库历史的正确表示？选出所有正确的选项。

**候选 A**

![历史图候选 A](assets/05-version-control/hello-git-a.png)

**候选 B**

![历史图候选 B](assets/05-version-control/hello-git-b.png)

**候选 C**

![历史图候选 C](assets/05-version-control/hello-git-c.png)

**候选 D**

![历史图候选 D](assets/05-version-control/hello-git-d.png)

**候选 E**

![历史图候选 E](assets/05-version-control/hello-git-e.png)

**候选 F**

![历史图候选 F](assets/05-version-control/hello-git-f.png)

<details>
<summary>答案</summary>

B 和 E 是正确的。两幅图都是 6 个提交：HEAD（Greeting in Java）指向合并提交，合并提交的两个父提交分别是 Greeting in Ruby 和 Greeting in Scheme，二者又都以 Change the greeting 为父提交，最后落到 Initial commit。B 与 E 只是两条分叉历史的上下位置互换，历史图本身相同。

其余选项都不对：A 让 Greeting in Scheme 直接以 Greeting in Ruby 为父提交（它本应指向 Change the greeting）；C 有 8 个提交，两条分支各自延续、从未合并；D 让合并提交有了三个父提交，Ruby 和 Scheme 各自成为没有更早历史的死分支；F 把历史画成一条直线，合并提交只剩一个父提交，分叉消失。

</details>

---

##### 循环往复（Around and around）

历史图中出现一个*环*意味着什么？

- 分歧的改动是并行做出的
- 不止两条分歧的历史在同一次合并中被合并
- 某个提交是它自己的祖先
- 某个提交是它自己的后代
- 一对提交包含互逆的改动
- 这不可能

<details>
<summary>答案</summary>

「某个提交是它自己的祖先」和「某个提交是它自己的后代」——两句话说的是同一件事：沿着父边走一圈又回到了起点，这正是环的含义。

其余选项描述的是别的结构：并行做出的分歧改动对应分叉（树形），一次合并多条历史对应多父提交（仍是 DAG），互逆的改动只是内容相反，与图的形状无关。「这不可能」也不对——问题问的是「环*意味着*什么」：假如历史图里出现环，就意味着某个提交既是自己的祖先、又是自己的后代。

事实上 Git 的历史图确实不会出现环。如果提交 A 是提交 B 的父提交，或者一般地，从提交 B 出发沿着有向的*父*边可以到达 A，说明 A 先于 B 存在；如果同时从提交 A 出发沿父边可以到达 B，那么 B 又先于 A 存在——这两个条件不可能同时成立，所以历史图是无环的。

</details>

---

## 对象图里还有什么？

历史图是完整对象图的主干。里面还有什么？

每个提交都是整个项目的一个快照，Git 用**树**（tree）节点表示它。对任何规模像样的项目来说，多数文件在任意一次修订中*不会*变化。冗余存储文件副本太浪费，Git 不这么做。

相反，Git 对象图对单个文件的每个版本只存储*一次*，并允许多个提交*共享*这一份副本。下图是我们的示例更完整的 Git 对象图。

![示例仓库更完整的对象图（含树节点）](assets/05-version-control/hello-git-history-trees.png)

请把这幅图记在心里：它是*不可变数据类型*所实现的共享的绝佳例子，几节课之后我们将讨论这一主题。

每个提交还带有日志数据——作者、时间、简短的日志消息等——图中没有画出来。

---

## 用 `git commit` 向对象图添加内容

怎样向历史图添加新提交？**`git commit`** 创建一个新提交。

在某个平行宇宙里，`git commit` 也许会基于工作目录的当前内容创建新提交。这样，如果你编辑了 `Hello.java` 再执行 `git commit`，快照就会包含你的改动。

但我们不在那个宇宙；在我们的宇宙里，Git 使用仓库的第三个也是最后一个组成部分：**暂存区**（staging area，又称 **index**，索引——知道这个名字只是因为文档中有时会出现它）。

暂存区就像一个预备提交、一个进行中的提交。下面是我们用暂存区和 **`git add`** 构建新快照、再用 **`git commit`** 把它定下来的过程：

修改 `hello.txt`，`git add hello.txt`，`git commit`

把鼠标悬停或轻点每一步，图会随之更新，还能看到每一步 `git status` 的输出：

1. 如果我们还没有做任何改动，那么工作目录、暂存区和 HEAD 提交完全一致。

   ![git commit 第 1 步：没有改动](assets/05-version-control/hello-git-commit-0.png)

2. 修改一个文件。例如编辑 `hello.txt`。
   其他改动可以是新建一个文件，或者删除一个文件。

   ![git commit 第 2 步：修改文件](assets/05-version-control/hello-git-commit-1.png)

3. 用 `git add` **暂存**这些改动。

   ![git commit 第 3 步：暂存改动](assets/05-version-control/hello-git-commit-2.png)

4. 用 `git commit` 把所有已暂存的改动做成一个新提交。

   ![git commit 第 4 步：创建提交](assets/05-version-control/hello-git-commit-3.png)

```
$ git status
On branch main
Your branch is up-to-date with 'origin/main'.

nothing to commit, working directory clean
```

```
$ git status
On branch main
Your branch is up-to-date with 'origin/main'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

  modified:   hello.txt

no changes added to commit (use "git add" and/or "git commit -a")
```

```
$ git add hello.txt
$ git status
On branch main
Your branch is up-to-date with 'origin/main'.

Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

  modified:   hello.txt
```

```
$ git commit
[main 8a8858a] Update the greeting again
 1 file changed, 1 insertion(+), 1 deletion(-)
$ git status
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working directory clean
```

经常使用 **`git status`**，随时掌握自己处于哪种状态：没有改动、有未暂存的改动，还是有已暂存的改动；以及本地仓库里是否有尚未推送的新提交。

#### 阅读练习

##### 讲究的类（Classy）

Java 编译器把 `.java` 文件编译成 `.class` 文件。

应当把 `.class` 文件提交进版本控制吗？

- 应当
- 不应当

<details>
<summary>答案</summary>

不应当。`.class` 文件是源文件编译出来的产物，随时可以重新生成；提交它们只会让仓库变大，还容易和源码脱节（改了 `.java` 忘了重新编译，提交上去的就是旧字节码）。版本控制要保存的是源文件，实际项目通常还会用 `.gitignore` 把生成文件排除在外。

</details>

---

##### 上台（Take the stage）

可以同时存在*已暂存*和*未暂存*的改动吗？

- 可以
- 不可以

<details>
<summary>答案</summary>

可以。`git add` 只把当时选定的文件放进暂存区，其他文件的改动仍留在工作目录里。例如编辑 `Hello.java` 后执行 `git add Hello.java`，再编辑 `hello.txt` 但不 add——两种状态就同时存在，上一题 `git status` 的输出正是这种情形。

</details>

---

##### 被抢戏（Upstaged）

假设某个仓库里有*已暂存等待提交*的改动。

我们运行 `git commit`（不带任何特殊参数）。

提交之后，还可能存在*已暂存*的改动吗？

- 可能
- 不可能

提交之后，还可能存在*未暂存*的改动吗？

- 可能
- 不可能

<details>
<summary>答案</summary>

已暂存的改动：不可能。不带参数的 `git commit` 提交的就是整个暂存区。提交完成后，暂存区与新 HEAD 完全一致，不再有已暂存的改动。

未暂存的改动：可能。提交只消费暂存区；工作目录里那些没有 add 过的改动原样保留，仍处于未暂存状态（未跟踪的新文件也同样保留）。

</details>

---

##### 轻描淡写（Downplayed）

假设我们从项目的版本 A 出发。版本 B 做了一些改动。版本 C 又做了与版本 B 恰好互逆的改动。

下列哪些说法成立？

- 我们的工作副本现在看起来和从版本 A 出发时一样
- 我们的版本历史现在看起来和从版本 A 出发时一样
- 提交版本 C 不会新增提交，而是移除提交 B
- 如果提交 A 整体上是个坏主意，这一串操作就说得通
- 如果提交 B 整体上是个坏主意，这一串操作就说得通
- 如果提交 C 整体上是个坏主意，这一串操作就说得通
- 这串操作毫无道理

<details>
<summary>答案</summary>

「工作副本看起来和版本 A 时一样」与「如果提交 B 是个坏主意，这串操作就说得通」成立。

互逆的改动把文件内容还原回 A 的样子，所以工作副本相同；但版本历史只会不断追加——提交 B 和提交 C 都留在历史里，历史并不相同（提交不可变，提交 C 并不会「移除」提交 B）。也正因为如此，这串操作恰好是撤销一次坏提交的标准做法：内容回到从前，历史保留完整记录，出问题的改动仍可追溯。若坏的是 A 或 C，就不会有人特意去做互逆的改动。

</details>

---

##### 请报告你的状态

养成习惯：每条 git 命令前后都运行 `git status`，弄清自己身处什么状态。假设 `git status` 显示如下输出：

```
$ ls
Hello.java hello.rb hello.scm hello.txt
$ git status
On branch main
Your branch is up-to-date with 'origin/main'.

Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

  modified:   Hello.java

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

  modified:   hello.txt

Untracked files:
  (use "git add <file>..." to include in what will be committed)

  hello.scm
```

这对你的工作目录里的每个文件分别意味着什么？**为每个文件选出所有正确选项。**

`Hello.java`：

- 没有改动
- 自上次提交后有改动
- 从未被提交过
- 有改动在暂存区里

`hello.rb`：

- 没有改动
- 自上次提交后有改动
- 从未被提交过
- 有改动在暂存区里

`hello.scm`：

- 没有改动
- 自上次提交后有改动
- 从未被提交过
- 有改动在暂存区里

`hello.txt`：

- 没有改动
- 自上次提交后有改动
- 从未被提交过
- 有改动在暂存区里

<details>
<summary>答案</summary>

- `Hello.java`：自上次提交后有改动，且有改动在暂存区里（列在「Changes to be committed」之下）。
- `hello.rb`：没有改动。它没有出现在 `git status` 的输出里——已跟踪且无变化的文件保持沉默。
- `hello.scm`：从未被提交过（「Untracked files」里的新文件）。
- `hello.txt`：自上次提交后有改动，但只在工作目录里，尚未进入暂存区（列在「Changes not staged for commit」之下）。

</details>

---

##### 状态全绿

你又运行了一些 `git` 命令，然后再次 `git status`。现在它显示：

```
$ git status
On branch main
Your branch is up-to-date with 'origin/main'.

Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

  modified:   Hello.java
  modified:   hello.scm
  modified:   hello.txt
```

从上一题的状态到这个新状态，必须运行过哪些 git 命令？

- `git add Hello.java`
- `git add hello.rb`
- `git add hello.scm`
- `git add hello.txt`
- `git commit`

<details>
<summary>答案</summary>

必须运行的是 `git add hello.scm` 和 `git add hello.txt`。新状态多出来的两项正是它们：hello.scm 从未跟踪变为已暂存，hello.txt 从未暂存变为已暂存。Hello.java 在上一题就已经暂存，不必重新 add；hello.rb 没有任何改动，无论是否 add 都不会出现在列表里；而一旦运行过 `git commit`，暂存区会被清空，「Changes to be committed」也就不会再出现。

</details>

---

##### 清空面板（Clear the board）

最后你运行 `git commit` 提交暂存区，然后再次 `git status`。假设一切顺利，在新的状态中，你预期会在 `git status` 的输出里看到下列哪些行？

- `On branch main`
- `Your branch is ahead of 'origin/main' by 1 commit.`
- `Changes to be committed:`
- `Changes not staged for commit:`
- `Untracked files:`
- `nothing to commit, working directory clean`

<details>
<summary>答案</summary>

会看到 `On branch main`、`Your branch is ahead of 'origin/main' by 1 commit.` 和 `nothing to commit, working directory clean`。

提交把暂存区变成了新提交：暂存区清空，工作目录与新的 HEAD 一致，于是既没有「Changes to be committed」，也没有其他待处理条目。本地比远程多出这 1 个提交，所以分支领先 1——这正是把提交推送出去之前的状态。

</details>

### 序列、树与图

当你独立工作、只用一台机器时，版本历史的 DAG 通常看起来像一条序列：提交 1 是提交 2 的父提交，提交 2 是提交 3 的父提交……

我们的示例仓库的历史涉及三位程序员。其中两位——Alyssa 和 Ben——「同时」做了改动。这里的「同时」并不是严格意义上的同一时刻，而是指他们基于同一个*先前*版本做出了两个不同的*新*版本，正如 [Alice 在笔记本和台式机上做出版本 5L 和 5D](https://web.mit.edu/6.031/www/sp21/classes/05-version-control/#version_5L_5D)。

当多个提交共享同一个父提交时，我们的历史 DAG 就从序列变成了树：它分叉了。注意，项目历史中出现分支，并不需要任何人创建新的 Git 分支，只需要我们从同一个提交出发、在仓库的不同副本上并行工作：

```
⋮
*   commit 82e049e248c63289b8a935ce71b130a74dc04152
|   Author: Ben Bitdiddle <ben.bitdiddle@example.com>
|   Greeting in Ruby
|     
| * commit 64009369c5ab93492931ad07962ee81bda921ded
|/  Author: Alyssa P. Hacker <alyssa.p.hacker@example.com>
|   Greeting in Scheme
|  
* commit 1255f4e4a5836501c022deb337fda3f8800b02e4
| Author: Max Goldman <maxg@mit.edu>
| Change the greeting
⋮
```

最后，当分叉的改动合并到一起时，历史 DAG 又从树形变成了图：

```
⋮
*   commit 3e62e60a7b4a0c262cd8eb4308ac3e5a1e94d839
|\  Author: Max Goldman <maxg@mit.edu>
| | Merge
| |   
* | commit 82e049e248c63289b8a935ce71b130a74dc04152
| | Author: Ben Bitdiddle <ben.bitdiddle@example.com>
| | Greeting in Ruby
| |   
| * commit 64009369c5ab93492931ad07962ee81bda921ded
|/  Author: Alyssa P. Hacker <alyssa.p.hacker@example.com>
|   Greeting in Scheme
|  
* commit 1255f4e4a5836501c022deb337fda3f8800b02e4
| Author: Max Goldman <maxg@mit.edu>
| Change the greeting
⋮
```

这些改动是如何合并到一起的？我们首先要理解历史如何在不同的用户和仓库之间共享。

## 用 `git push` 与 `git pull` 收发对象图

我们可以用 **`git push`** 把新提交发送到远程仓库：

```
git push origin main
```

把鼠标悬停或轻点每一步，图会随之更新：

1. 克隆仓库时，我们得到历史图的一份副本。
   Git 把克隆来源记作一个名为 **`origin`** 的**远程仓库**。

   ![git push 第 1 步：克隆得到历史图副本](assets/05-version-control/hello-git-push-0.png)

2. 用 `git commit` 在 `main` 分支的本地历史中添加新提交。

   ![git push 第 2 步：本地添加新提交](assets/05-version-control/hello-git-push-1.png)

3. 要把这些改动送回 `origin` 远程仓库，使用 `git push origin main`。

   ![git push 第 3 步：推送到 origin](assets/05-version-control/hello-git-push-2.png)

而接收新提交用的是 **`git pull`**。除了获取对象图的新部分，`git pull` 还会检出最新版本、更新工作副本（正如 `git clone` 一开始就检出了一个工作副本）。如果远程仓库和本地仓库都有改动，`git pull` 会尝试把它们合并到一起。

## 合并

我们来考察改动并行发生时的情况：

并行创建并提交 `hello.scm` 和 `hello.rb`

把鼠标悬停或轻点每一步，图会随之更新：

1. Alyssa 和 Ben 都**克隆**了这个有两个提交（`41c4b8f` 和 `1255f4e`）的仓库。

   ![git merge 第 1 步：两人各自克隆](assets/05-version-control/hello-git-merge-0.png)

2. Alyssa 创建 `hello.scm`，并把她的改动**提交**为 `6400936`。

   ![git merge 第 2 步：Alyssa 提交 hello.scm](assets/05-version-control/hello-git-merge-1.png)

3. 与此同时，Ben 创建 `hello.rb`，并把他的改动**提交**为 `82e049e`。
   此时，两人的改动都只存在于各自的本地仓库中。在每个仓库里，`main` 现在指向不同的提交。

   ![git merge 第 3 步：Ben 提交 hello.rb](assets/05-version-control/hello-git-merge-2.png)

4. 假设 Alyssa 先把她的改动**推送**到了远程。

   ![git merge 第 4 步：Alyssa 先推送](assets/05-version-control/hello-git-merge-3.png)

5. 如果 Ben 这时尝试推送，会发生什么？推送将被拒绝：如果服务器把 `main` 更新为指向 Ben 的提交，Alyssa 的提交就会从项目历史中消失！

   ![git merge 第 5 步：Ben 的推送被拒绝](assets/05-version-control/hello-git-merge-4.png)

6. Ben 必须把他的改动与 Alyssa 的**合并**。
   为了执行合并，他从远程**拉取**她的提交，这一步做两件事：
   (a) 把新提交下载进 Ben 仓库的对象图

   ![git merge 第 6 步：拉取下载新提交](assets/05-version-control/hello-git-merge-5.png)

7. (b) 把 Ben 的历史与 Alyssa 的历史合并，创建一个新提交（`3e62e60`），把两条历史连接起来。这个提交和任何其他提交一样是一个快照：一个同时应用了两人改动的仓库快照。

   ![git merge 第 7 步：合并创建新提交](assets/05-version-control/hello-git-merge-6.png)

8. 现在 Ben 可以 `git push` 了，因为推送不会丢失任何历史。

   ![git merge 第 8 步：Ben 推送](assets/05-version-control/hello-git-merge-7.png)

9. Alyssa 则可以 `git pull` 获取 Ben 的工作。

   ![git merge 第 9 步：Alyssa 拉取](assets/05-version-control/hello-git-merge-8.png)

在这个例子里，Git 能够自动合并 Alyssa 和 Ben 的改动，因为他们各自修改了不同的文件。如果两人都编辑了*相同文件的相同部分*，Git 就会报告**合并冲突**。Ben 将不得不在提交合并之前手动把两人的改动编织在一起。这些内容在 [Getting Started 关于 merges、merging 和 merge conflicts 的一节](https://web.mit.edu/6.031/www/sp21/getting-started/#merges)中有讨论。

#### 阅读练习

##### 合并

Alice 和 Bob 从同一个 Java 文件出发：

```java
public class Hello {
    public static void greet(String name) {
        System.out.println(greeting() + ", " + name);
    }
    public static String greeting() {
        return "Hello";
    }
}
```

Alice 修改了 `greet(..)`：

```java
public static void greet(String name) {
    System.out.println(greeting() +
        ", " + name + "!");
}
```

Bob 修改了 `greeting()`：

```java
public static String greeting() {
    return "Ciao";
}
```

如果 Git 合并 Alice 和 Bob 的改动，`Hello.greet("Eve")` 的结果是什么？

- `Hello, Eve`
- `Hello, Eve!`
- `Ciao, Eve`
- `Ciao, Eve!`
- 可以自动合并，但合并后的代码有问题（静态错误）
- 可以自动合并，但合并后的代码有问题（动态错误）
- 可以自动合并，但合并后的代码有问题（无错误，但结果不对）
- 无法自动合并这些改动

<details>
<summary>答案</summary>

`Ciao, Eve!`。两人改的是不同的方法：合并后 `greet` 采用 Alice 的版本（句尾多个 `!`），`greeting` 采用 Bob 的版本（返回 `Ciao`）。改动互不冲突，Git 可以自动合并，输出 `Ciao, Eve!`。

</details>

---

##### 前方危险合并

还是从同一个程序出发：

```java
public class Hello {
    public static void greet(String name) {
        System.out.println(greeting() + ", " + name);
    }
    public static String greeting() {
        return "Hello";
    }
}
```

Alice 修改了 `greeting()`：

```java
public static String greeting() {
    return "Ciao";
}
```

Bob 修改了逗号出现的位置：

```java
public static void greet(String name) {
    System.out.println(greeting() + name);
}
public static String greeting() {
    return "Hello, ";
}
```

如果 Git 合并 Alice 和 Bob 的改动，`Hello.greet("Eve")` 的结果是什么？

- `Hello, Eve`
- `HelloEve`
- `Ciao, Eve`
- `CiaoEve`
- 可以自动合并，但合并后的代码有问题（静态错误）
- 可以自动合并，但合并后的代码有问题（动态错误）
- 可以自动合并，但合并后的代码有问题（无错误，但结果不对）
- 无法自动合并这些改动

<details>
<summary>答案</summary>

无法自动合并这些改动。Alice 和 Bob 都改了 `greeting()`——而且是从同一个起点改成了不同的内容（`"Ciao"` 对 `"Hello, "`）。三方合并时同一处出现两个不同版本，Git 会报告合并冲突，留下标记让人来决定取哪个。注意这次是*内容*冲突，与上一题「改不同方法可以自动合并」形成对照。

</details>

---

##### 继续合并

还是从同一个程序出发：

```java
public class Hello {
    public static void greet(String name) {
        System.out.println(greeting() + ", " + name);
    }
    public static String greeting() {
        return "Hello";
    }
}
```

Alice 把 `greet(..)` 改成了返回而不打印：

```java
    public static String greet(String name) {
        return greeting() + ", " + name;
    }
```

Bob 新建了一个文件 `Main.java`：

```java
public class Main {
    public static void main(String[] args) {
        // 向 Eve 打印一句问候
        Hello.greet("Eve");
    }
}
```

如果 Git 合并 Alice 和 Bob 的改动，运行 `main` 的结果是什么？

- `Hello, Eve`
- `Hello, Eve!`
- `Ciao, Eve`
- `Ciao, Eve!`
- 可以自动合并，但合并后的代码有问题（静态错误）
- 可以自动合并，但合并后的代码有问题（动态错误）
- 可以自动合并，但合并后的代码有问题（无错误，但结果不对）
- 无法自动合并这些改动

<details>
<summary>答案</summary>

可以自动合并，但合并后的代码有问题（无错误，但结果不对）。Alice 改的是 `Hello.java`，Bob 新增的是 `Main.java`，两个文件互不冲突，Git 合并毫无障碍。可是合并后的 `main` 调用 `Hello.greet("Eve")` 时，这个方法已经只*返回*字符串、不再打印——调用一个有返回值的方法而不使用返回值在 Java 里完全合法，所以既无静态错误也无动态错误，只是屏幕上什么都不会出现。这句问候悄悄消失在返回值里。

</details>

## 为什么提交看起来像 diff？

我们把提交定义为整个项目的一个快照，但如果你去问 Git，它似乎不这么看：

```
$ git show 1255f4e
commit 1255f4e4a5836501c022deb337fda3f8800b02e4
Author: Max Goldman <maxg@mit.edu>
Date:   Mon Sep 14 14:58:40 2015 -0400

    Change the greeting

diff --git a/hello.txt b/hello.txt
index c1106ab..3462165 100644
--- a/hello.txt
+++ b/hello.txt
@@ -1 +1 @@
-Hello, version control!
+Hello again, version control!
```

Git 假定项目的大部分内容在任何一次提交中都不变，所以只显示差异更有用。几乎在所有时候，确实如此。

但我们可以让 Git 展示仓库在某个特定提交时的内容：

```
$ git show 3e62e60:
tree 3e62e60:

hello.rb
hello.scm
hello.txt
```

是的，加上一个 `:` 就完全改变了这条命令的含义。

我们还可以看到那个提交中某个文件的内容：

```
$ git show 3e62e60:hello.scm
(display "Hello, version control!")
```

这是用 Git 从灾难中恢复的最简单办法之一：让它用 `git show` 给你看某个现已损坏的文件、在早先某个完好版本中的内容。

我们将在课上练习一些灾难恢复命令。

## 版本控制与三大特性

版本控制与 6.031 的三大思想有什么关系？

- **远离 bug**
  - 找出什么东西在何时何处坏掉了
  - 寻找其他类似的错误
  - 确信代码没有被意外改动
- **易于理解**
  - 为什么做了这个改动？
  - 当时还同时改了什么？
  - 这段代码可以问谁？
- **易于变更**
  - 全在于管理和组织改动
  - 接受并整合其他开发者的改动
  - 把试探性的工作隔离在分支上

## 更多练习

如果你想就本篇阅读涵盖的概念做更多练习，可以访问[题库](https://qable.mit.edu:8001/practice.html#Version%20Control)。题库中的题目由往届学生和教师编写，仅供复习使用——做题不会影响你的课程成绩。
