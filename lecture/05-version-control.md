# [Reading 5: 版本控制](https://web.mit.edu/6.031/www/sp21/classes/05-version-control/)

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

![image-20231221170148695](images/image-20231221170148695.png)

---

## 发明版本控制

假设 [Alice](http://en.wikipedia.org/wiki/Alice_and_Bob) 独自做一个问题集。

起初，她的 pset 里只有一个文件 `Hello.java`，她一连做了好几天。

![image-20231221170555856](images/image-20231221170555856.png)

就在要提交 pset 评分前的最后一刻，她发现自己做的一个改动毁掉了一切。要是能回到过去、找回过去的版本就好了！

一个简单的做法——坚持保存备份文件——就能解决问题。

Alice 凭自己的判断决定何时到了值得保存代码的里程碑。她把 `Hello.java` 的各版本保存为 `Hello.1.java`、`Hello.2.java` 和 `Hello.java`。按照惯例，最新版本就叫 `Hello.java`，以免让 Eclipse 混淆。我们把最新版本称为 **head**（头）。

![image-20231221170545467](images/image-20231221170545467.png)

现在，当 Alice 发现版本 3 有致命缺陷时，只需把版本 2 复制回来、放回当前代码的位置，灾难就躲过去了！但如果版本 3 既有好的改动又有坏的改动呢？Alice 可以手动比较文件找出各处改动，把它们分为好的和坏的，再把好的改动复制进版本 2。

这很费工夫，而且肉眼很容易漏掉改动。好在有比较文本的标准软件工具；在 UNIX 世界里，[`diff`](http://en.wikipedia.org/wiki/Diff) 就是其中之一。更好的版本控制系统会让 diff 易于生成。

Alice 还想防范笔记本被公交车碾过的意外，所以她在云端保存工作备份：每当对工作目录的内容满意时，就上传一次。

就算笔记本真的被压扁了，Alice 也能取回备份，在一台新机器上继续做 pset，并且仍能随意「时间旅行」、回到旧版本。

![image-20231201090513167](images/image-20231201090513167.png)

此外，她可以在多台机器上开发 pset，把云服务商当作公共交换点。Alice 在笔记本上做一些改动并上传到云端；然后在自家台式机上下载下来，再做一些工作，把改进后的代码（连同旧文件版本一起）上传回云端。

不过，这种方式稍不留神就会出问题。假设她在笔记本上开始编辑 `Hello.java`，做出「版本 5」，随后被别的事分了心，忘了这些改动。后来，她又在自家台式机上做一个新的「版本 5」，包含*不同的*改进。这两个版本按「笔记本」（laptop）和「台式机」（desktop）分别记作「5L」和「5D」。

![image-20231201091148596](images/image-20231201091148596.png)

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

![image-20231201092232404](images/image-20231201092232404.png)

这里的 Alice 和 Bob，就像在两台不同电脑上工作的两个 Alice。他们不再共享同一个大脑，因此在向共享云服务器推送和拉取时，遵守严格的纪律就更加重要。两位程序员必须协调出一套版本编号方案。理想情况下，这套方案能为*整组文件*起清晰的名字，而不只是单个文件。（文件相互依赖，孤立地考虑单个文件容易造成不一致。）

只上传新的源文件，并不是向他人传达一组改动的高层想法的好办法。所以再加一个日志（log），用一条简短的、由人撰写的消息，记录每个版本由*谁*编写、*何时*定稿、*改了什么*。

![image-20231201093041905](images/image-20231201093041905.png)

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

![image-20231201094018338](images/image-20231201094018338.png)

相比之下，[Git](http://git-scm.com/)、[Mercurial](https://www.mercurial-scm.org/) 等*分布式*版本控制系统允许各种各样的协作图：团队或团队的小分组可以轻松试验代码和历史的替代版本，一旦确定某个版本是好想法，就把各版本合并到一起。

在分布式系统中，所有仓库一律平等，由用户为它们分配不同的角色。不同用户可能向不同的仓库共享工作，团队必须决定改动怎样才算*进入版本控制*：某个程序员仓库里的改动，是否要先共享给一个*指定的*合作者或服务器，团队其他成员才承认它为正式改动？

![image-20231201094042026](images/image-20231201094042026.png)

### 阅读练习

#### 更平等（More equal）

在 6.031 中，下列哪个问题集仓库有特殊角色？

- [ ] github.mit.edu 上 `6031-sp21` 中的仓库
- [ ] Didit 上的仓库
- [ ] 你笔记本上的仓库
- [ ] 你台式机上的仓库

> github.mit.edu 上的仓库有特殊角色：你推送上去的工作可以被打分。
> Didit 系统会临时克隆你的 github.mit.edu 仓库来构建并测试代码，随后就把临时克隆丢弃。
> 笔记本或台式机上的仓库（我们通常称它们为克隆，以强调其创建方式）很好用，但必须记得把提交推送到 github.mit.edu。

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

![image-20231222170510915](images/image-20231222170510915.png)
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

   ![image-20231222093750408](images/image-20231222093750408.png)

2. 连接 github.mit.edu，把对象图从 `ps0-bitdiddle.git` 复制到 `ps0/.git`。

   ![image-20231222093819383](images/image-20231222093819383.png)

3. **检出** **`main` 分支**的当前版本。

![image-20231222093841306](images/image-20231222093841306.png)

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

---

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

---

##### 第一印象



##### 图形化（Graph-ical）



##### 循环往复（Around and around）


历史图中出现一个*环*意味着什么？



分歧的改动是并行做出的

不止两条分歧的历史在同一次合并中被合并

某个提交是它自己的祖先

某个提交是它自己的后代

一对提交包含互逆的改动

这不可能

历史图是无环的。如果提交 A 是提交 B 的父提交，或者一般地，从提交 B 出发沿着有向的*父*边可以到达 A，说明 A 先于 B 存在。如果同时从提交 A 出发沿父边可以到达 B，那么 B 又先于 A 存在。这两个条件不可能同时成立。

---

## 对象图里还有什么？

历史图是完整对象图的主干。里面还有什么？

每个提交都是整个项目的一个快照，Git 用**树**（tree）节点表示它。对任何规模像样的项目来说，多数文件在任意一次修订中*不会*变化。冗余存储文件副本太浪费，Git 不这么做。

相反，Git 对象图对单个文件的每个版本只存储*一次*，并允许多个提交*共享*这一份副本。下图是我们的示例更完整的 Git 对象图。

![image-20231222165516836](images/image-20231222165516836.png)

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
2. 修改一个文件。例如编辑 `hello.txt`。
   其他改动可以是新建一个文件，或者删除一个文件。
3. 用 `git add` **暂存**这些改动。
4. 用 `git commit` 把所有已暂存的改动做成一个新提交。

![img](https://web.mit.edu/6.031/www/sp21/classes/05-version-control/figures/hello-git-commit-0.png)

```
$ git status
On branch main
Your branch is up-to-date with 'origin/main'.

nothing to commit, working directory clean
```

经常使用 **`git status`**，随时掌握自己处于哪种状态：没有改动、有未暂存的改动，还是有已暂存的改动；以及本地仓库里是否有尚未推送的新提交。

#### 阅读练习

讲究的类（Classy）

上台（Take the stage）

被抢戏（Upstaged）

轻描淡写（Downplayed）

请报告你的状态

状态全绿

清空面板（Clear the board）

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
2. 用 `git commit` 在 `main` 分支的本地历史中添加新提交。
3. 要把这些改动送回 `origin` 远程仓库，使用 `git push origin main`。

![img](https://web.mit.edu/6.031/www/sp21/classes/05-version-control/figures/hello-git-push-0.png)

而接收新提交用的是 **`git pull`**。除了获取对象图的新部分，`git pull` 还会检出最新版本、更新工作副本（正如 `git clone` 一开始就检出了一个工作副本）。如果远程仓库和本地仓库都有改动，`git pull` 会尝试把它们合并到一起。

## 合并

我们来考察改动并行发生时的情况：

并行创建并提交 `hello.scm` 和 `hello.rb`

把鼠标悬停或轻点每一步，图会随之更新：

1. Alyssa 和 Ben 都**克隆**了这个有两个提交（`41c4b8f` 和 `1255f4e`）的仓库。
2. Alyssa 创建 `hello.scm`，并把她的改动**提交**为 `6400936`。
3. 与此同时，Ben 创建 `hello.rb`，并把他的改动**提交**为 `82e049e`。
   此时，两人的改动都只存在于各自的本地仓库中。在每个仓库里，`main` 现在指向不同的提交。
4. 假设 Alyssa 先把她的改动**推送**到了远程。
5. 如果 Ben 这时尝试推送，会发生什么？推送将被拒绝：如果服务器把 `main` 更新为指向 Ben 的提交，Alyssa 的提交就会从项目历史中消失！
6. Ben 必须把他的改动与 Alyssa 的**合并**。
   为了执行合并，他从远程**拉取**她的提交，这一步做两件事：
   (a) 把新提交下载进 Ben 仓库的对象图
7. (b) 把 Ben 的历史与 Alyssa 的历史合并，创建一个新提交（`3e62e60`），把两条历史连接起来。这个提交和任何其他提交一样是一个快照：一个同时应用了两人改动的仓库快照。
8. 现在 Ben 可以 `git push` 了，因为推送不会丢失任何历史。
9. Alyssa 则可以 `git pull` 获取 Ben 的工作。

![img](https://web.mit.edu/6.031/www/sp21/classes/05-version-control/figures/hello-git-merge-0.png)

在这个例子里，Git 能够自动合并 Alyssa 和 Ben 的改动，因为他们各自修改了不同的文件。如果两人都编辑了*相同文件的相同部分*，Git 就会报告**合并冲突**。Ben 将不得不在提交合并之前手动把两人的改动编织在一起。这些内容在 [Getting Started 关于 merges、merging 和 merge conflicts 的一节](https://web.mit.edu/6.031/www/sp21/getting-started/#merges)中有讨论。

#### 阅读练习

合并

前方危险合并

继续合并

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

- 远离 bug

  找出什么东西在何时何处坏掉了 寻找其他类似的错误 确信代码没有被意外改动

- 易于理解

  为什么做了这个改动？当时还同时改了什么？这段代码可以问谁？

- 易于变更

  全在于管理和组织改动 接受并整合其他开发者的改动 把试探性的工作隔离在分支上
