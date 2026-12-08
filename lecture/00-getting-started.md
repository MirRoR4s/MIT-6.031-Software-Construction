# Getting Started

> 原文：<https://web.mit.edu/6.031/www/sp21/getting-started/>

> 6.031 要求你快速上手。你需要：
>
> - **搭建你的软件开发环境**；
> - **学习 Java 编程基础**；
> - **学习用 Git 进行版本控制的基础**。
>
> 学习 Java 时，你将从 [Reading 2](https://web.mit.edu/6.031/www/sp21/classes/02-basic-java/) 开始，并完成该页上的阅读练习。接下来几周，你会通过 Java Tutor 练习来训练编写代码。
>
> 如果你有任何疑问，或按下面的说明操作时遇到麻烦，请在实验答疑时间（lab hours）前来提问，向助教（TA）和学习助理（LA）寻求帮助。

### 第 1 周的实验答疑时间与截止期限

| 星期三 2 月 17 日 | 星期四 2 月 18 日 | 星期五 2 月 19 日 | 星期六 2 月 20 日 | 星期日 2 月 21 日 |
| --- | --- | --- | --- | --- |
| 首次上课：[上午 11:00](https://www.timeanddate.com/worldclock/fixedtime.html?iso=20210217T11&p1=43)<br><br>实验答疑时间<br>晚上 7-10 点<br>加入实验答疑的链接见[课程主页](http://web.mit.edu/6.031/www/sp21/) | 实验答疑时间<br>下午 2-4 点<br>晚上 7-10 点<br><br>[晚上 10:00](https://www.timeanddate.com/worldclock/fixedtime.html?iso=20210218T22&p1=43)：[Reading 1](https://web.mit.edu/6.031/www/sp21/classes/01-static-checking/) 和 [Reading 2](https://web.mit.edu/6.031/www/sp21/classes/02-basic-java/) 的阅读练习以及 Java Tutor 练习截止 | **[上午 11:00](https://www.timeanddate.com/worldclock/fixedtime.html?iso=20210219T11&p1=43)（上课前）**：[问题集 0 第一部分](https://web.mit.edu/6.031/www/sp21/psets/ps0/) 截止，包括本页的全部步骤和 GitStream 练习。你必须已经在自己的笔记本电脑上装好 Java、Eclipse、Constellation 和 Git，并让它们正常工作。 | 实验答疑时间<br>下午 1-5 点 | 实验答疑时间<br>下午 1 点至晚上 10 点 |

完整的教师答疑时间（office hours）与实验答疑时间的安排见[课程日历](https://web.mit.edu/6.031/www/sp21/calendar)。**实验答疑时间可能随截止期限而变动**，请务必查看日历，确认实验答疑时间安排在何时。

## 第 1 步：安装 Java

在 [Java Development Kit 15 Downloads](https://www.oracle.com/java/technologies/javase-jdk15-downloads.html) 页面下载 *Java SE Development Kit 15.0.2* 并运行安装程序。在 **macOS 上使用 Safari** 时，你可能需要右键点击[该链接](https://www.oracle.com/java/technologies/javase-jdk15-downloads.html)，在新标签页中打开；不要按 Safari 的提示在网页中使用 Java。

课程要求使用 Java 15。

你也可以用 [OpenJDK 15](http://jdk.java.net/15/) 代替 Oracle JDK，但 OpenJDK 下载后需要手动安装。

## 第 2 步：安装 Git

我们会通过命令行界面来使用 Git。

你的机器上可能已经装好了 Git。如果已经装好，就不需要再装最新版。**Windows** 用户应找到 Git Bash。**macOS** 和 **Linux** 用户应打开一个终端，试着运行：`git`

安装 Git：进入 [Git 项目主页](https://www.git-scm.com/)，点击页面右侧的链接，下载适合你平台的安装程序，然后按照下载得到的 `.zip` 或 `.dmg` 中 README 文件的说明操作。

**Windows** 用户在安装过程中应选择：

- use Git from the Windows command prompt（在 Windows 命令提示符中使用 Git）；
- checkout Windows-style, commit UNIX-style line endings（检出时使用 Windows 风格行结束符，提交时使用 UNIX 风格行结束符）；
- add a shortcut to the Desktop（在桌面添加快捷方式）。

**macOS**：如果收到「身份不明的开发者」警告，请右键点击 `.pkg` 文件，选择 *Open*，然后再点击 *Open*。

## 第 3 步：安装 Eclipse

Eclipse 集成开发环境（integrated development environment, IDE）是一套功能强大、灵活、复杂、偶尔又令人沮丧的工具，用于开发和调试程序，尤其是 Java 程序。

6.031 提供了一个 Eclipse 设置脚本，它会安装：

- Eclipse IDE for Java Developers
- Java Tutor，我们用来学习 Java 语法和语义的插件
- Constellation，我们用来完成课上编程练习的插件

它还会按照 6.031 的要求设置 Java 代码格式和编译器警告，安装本课程会用到的另外几个插件，并设置其他有用的偏好选项。

1. 在 [Eclipse Downloads](https://www.eclipse.org/downloads/) 页面下载 Eclipse IDE 2020-12 安装程序（橙色按钮）。

   必须使用最新版本的 Eclipse（2020-12）。

2. ![](assets/00-getting-started/simple.png)![](assets/00-getting-started/simple-hamburger.png)

   运行安装程序。
   点击右上角的汉堡菜单（hamburger menu）。
   点击 ADVANCED MODE。

   （如果被询问是否「将安装程序保留在一个永久位置」，点击 No。）

3. ![](assets/00-getting-started/select-product.png)

   **Product**：点击工具栏上的绿色加号。

4. ![](assets/00-getting-started/add-product.png)

   粘贴到 Resource URIs：

   `https://raw.githubusercontent.com/6031/eclipse031/main/setup/eclipse-for-6031.setup`

   然后点击 OK。

5. ![](assets/00-getting-started/product-selected-template.png)

   *Eclipse for 6.031 — 2020-12 · 2020-12 · Java 15+ VM:*

   *Eclipse for 6.031* 产品应当已被选中。

   如果安装程序没有找到你在第 1 步安装的 Java 15 JDK，请手动选择它。

   点击 Next。

6. ![](assets/00-getting-started/select-projects.png)

   **Projects**：什么都不要选，直接点击 Next。

7. ![](assets/00-getting-started/variables-all-template.png)

   *eclipse031-2020-12*

   **Variables**：如果愿意，你可以修改*安装文件夹名称*（installation folder name）。

   该文件夹会位于*根安装目录*（root install folder）之内——默认是你的 home 目录，但你也可以点击 Browse 选择其他位置。

   （如果修改这两项中的任何一项，就必须使用名称中不含空格的路径。例如，在 Windows 上使用「Program Files」就行不通。）

   点击 Next。

8. ![](assets/00-getting-started/confirmation.png)

   **Confirmation**：点击 Finish。

9. ![](assets/00-getting-started/unsigned-content.png)

   **Unsigned Content**：安装过程中，会要求你确认安装 6.031 的未签名插件。点击 Accept。

   如果提示你信任 Eclipse Foundation 的证书，点击 Select All，再点击 Accept Selected。

10. ![](assets/00-getting-started/progress-finished.png)

    安装程序完成后，点击 Finish 将其关闭。

11. ![](assets/00-getting-started/select-workspace.png)

    **选择一个目录作为工作区（workspace）**：安装程序会自动启动 Eclipse，并提示你选择工作区的位置。

    Eclipse 会把配置数据存放在这个文件夹中。

12. ![](assets/00-getting-started/perform-setup-tasks.png)

    **Confirmation**：Eclipse 启动后，会提示你通过设置 6.031 的默认项来完成安装，包括：

    - **No tabs**：使用空格而非制表符 tab，这样无论编辑器如何显示 tab 字符，你的代码在所有编辑器中的样子都一致。
    - **Compiler warnings**：针对你在这门课上必须避免的错误，启用额外的警告。
    - **Checkstyle** 等插件的设置。

    点击 Finish，然后等待 Eclipse 窗口底部的 ![](assets/00-getting-started/icon-p2-update.png) 进度旋转图标停止转动：![](assets/00-getting-started/icon-p2-update.png)![](assets/00-getting-started/icon-ui-task-complete.gif)

13. ![](assets/00-getting-started/workbench-welcome.png)

    取消勾选「Always show Welcome at start up」（启动时总是显示欢迎页），然后点击 Welcome 标签页左上角的 ![](assets/00-getting-started/icon-swt-close.png)![](assets/00-getting-started/icon-swt-close-hover.png) 将其关闭。

## 第 4 步：设置 Eclipse

### 4.0：退出并重新启动

1. 当旋转的进度指示器停止转动后，*退出 Eclipse*。

2. ![](assets/00-getting-started/splash.png)

   在你安装它的位置找到 Eclipse（见上面的 *Variables* 屏幕），并重新启动它。

   运行 Eclipse 时，会再次提示你选择「工作区」目录，Eclipse 会把配置数据存放在这里。你不应在同一时间用同一个工作区运行多份 Eclipse。

   你不应把代码存放在工作区目录里。代码应放到其他地方（在 6.031 中，你会用 Git 在终端里完成这件事），然后按照作业说明把代码导入 Eclipse。

   Eclipse 窗口的左侧是 Package Explorer（包资源管理器），它显示工作区中的所有项目。**Package Explorer 看上去像文件浏览器，但它并不是。**它会重新排布文件和文件夹，包含一些既不是文件也不是文件夹的内容，还会收录存储在硬盘任意位置、但已加入工作区的项目。

> [6.031 技术常见问题解答](https://web.mit.edu/6.031/www/sp21/general/technical-faq/) 提供了一些提示和技巧，帮助你充分利用 Eclipse。

### 4.1：设置首选项

1. 打开 Eclipse 的首选项设置。
   **Windows** 和 **Linux**：进入 *Window → Preferences*。
   **macOS**：进入 *Eclipse → Preferences*。

2. 确认 Eclipse 已配置为使用 **Java 15**。

    1. 在首选项中进入 *Java → Installed JREs*。确保只有「Java SE 15」或「15.0.2」处于勾选状态。如果它没有出现在列表中，点击 Search。
    2. 进入 *Java → Compiler*，把「Compiler compliance level」设为 15。

3. 确保**断言始终处于开启状态**。断言（assertion）是让代码远离 bug 的有力工具，但 Java 默认关闭断言。

   在首选项中进入 *Java → Installed JREs*。选中 Java 15，点击「Edit…」，在「Default VM arguments」框中输入：`-ea`（表示 enable assertions，启用断言）。点击 Finish。

   点击 Apply and Close，然后在之后弹出的任何提示中点击 OK 和 Yes。

> 如果你更换了工作区目录，或重新安装了 Eclipse，就必须重新执行这些步骤（选择 Java 15 并启用断言）。如果 Eclipse 弹出你在安装结束时见过的 Eclipse Updater *Confirmation* 对话框，说明你没有运行在 6.031 的配置下，同样必须重新执行这些步骤。

### 4.2：登录 Java Tutor

1. 点击 Package Explorer 旁边的 Java Tutor 标签页。

   如果没有看到它：进入 *Window → Show View → Other…*，选择 *Java Tutor → Java Tutor* 并按下 Open。然后把 Java Tutor 视图拖到 Package Explorer 旁边与之堆叠，填满窗口左侧。

2. ![](assets/00-getting-started/personal-start-url.png)

   [点击这里获取你的个人启动 URL](https://javatutor.mit.edu/register/openid)。

3. ![](assets/00-getting-started/eclipse-setup-java-tutor-initial.png)

   把你的个人启动 URL 复制并粘贴到它的地址栏，完成 Java Tutor 的设置，然后按回车：

   ![](assets/00-getting-started/eclipse-setup-java-tutor-ready.png)

   你应当看到辅导系统的网页界面出现：

4. ![](assets/00-getting-started/eclipse-setup-window-arrangement.png)

   使用 Tutor 时，务必把 Problems 标签页调到最前面，这样你能更容易看到 Java 编译器错误。你的 Eclipse 窗口应与右图所示的窗口类似。

### 4.3：设置 Constellation

1. ![](assets/00-getting-started/find-actions.png)

   点击 Eclipse 窗口右上角的 *Find Actions* 放大镜图标 ![](assets/00-getting-started/icon-ui-search.png)，输入「set up constellation」，然后选择 *Set up Constellation*。

2. ![](assets/00-getting-started/setup-browser.png)

   你的浏览器应当打开一个需要 MIT Touchstone 登录的 Constellation 页面。点击红色按钮。

   如果出现了「Waiting for pair…」对话框，但你的浏览器没有打开，或者打开的浏览器不对而你想修正：先把另一个浏览器设为默认（例如，你想用 Chrome 时，就先把 Safari 设为默认浏览器），然后再回过来把想用的浏览器设为默认。取消「Waiting for pair…」，重新执行「Set up Constellation」，确保打开的是正确的浏览器。

3. ![](assets/00-getting-started/setup-eclipse.png)

   按照提示完成操作后，你应当在 Eclipse 中看到一条「Success」消息，确认 Constellation 已可使用。

## 第 5 步：打开命令行

让许多学生觉得学习 Git 更难的一个原因是：Git 是一个命令行程序。如果你不熟悉命令行，可能会感到困惑。

命令行是你与计算机交互的一种界面，类似于 Mac 的 Finder 或 Windows 的资源管理器（Windows Explorer），区别在于它以文本为基础。顾名思义，你通过「命令」与它交互——每行输入以一个命令开头，后跟零个或多个参数，彼此以空格分隔。命令行会跟踪你当前所在的目录（文件夹），而这对许多你可能要运行的命令来说都很重要。

在 **macOS 和 Linux** 上，打开**终端**（Terminal）应用程序。

在 **Windows** 上，[Git for Windows](http://git-scm.com/) 自带 **Git Bash**。运行 Git Bash 即可打开一个终端，除 Git 命令之外，你还能在其中运行下面的所有命令。

### 常用命令

- **`cd`**（代表 change directory，切换目录）

  改变当前目录。如果你所在的目录下有一个名为 `hello` 的子目录，那么 `cd hello` 就会进入该子目录。

  用 `cd ..` 可以移动到当前目录的父目录。

- **`pwd`**（print working directory，打印工作目录）

  在你不确定自己身在何处时，打印出当前目录。

  在配置良好的系统上，当前目录会作为提示符（prompt）的一部分显示——系统就绪、可以接收命令时会显示提示符。如果你的系统并非如此，请在 Piazza 上发帖，寻求配置提示符的帮助。

- **`ls`**（list，列出）

  列出当前目录中的文件。

  用 `ls -l` 可以查看文件的额外信息（「长格式」列表）。用 `ls -a`（代表 all，全部）可以显示隐藏文件，即名字以句点开头的文件和子目录。

- **`mkdir`**（make directory，创建目录）

  在当前目录中创建一个新目录。要创建一个名为 `goodbye` 的目录，使用 `mkdir goodbye`。

- ***上方向键**与*下方向键***

  用*上方向键*把你刚运行过的命令重新放回命令行。接下来你可以编辑这条命令来改正笔误，或直接按*回车*再运行一次。

  用上下方向键可以在命令历史中前后移动，这样你永远不必重新输入一条很长的命令行。

## 第 6 步：设置 Git 和 github.mit.edu

### 6.1：设置首选项

在使用 Git 之前，我们先完成一些必需的设置，并让它用起来更顺手。

1. **你是谁？**

   每个 Git 提交都会包含作者的姓名和电子邮件。运行下面两条命令，确保 Git 知道你的姓名和邮箱：

   ```
   git config --global user.name "Your Name"
   git config --global user.email username@mit.edu
   ```

2. **编辑提交消息。**

   每个 Git 提交都有一条描述性的消息，称为提交消息（commit message）。从下面两个选项中任选其一，配置你的提交消息编辑器。

   | 选项 1：设置一个易用的编辑器 | 选项 2：使用 Vim |
   | --- | --- |
   | **macOS 和 Linux：使用 nano**<br><br>[nano](http://www.nano-editor.org) 是一个简单的文本编辑器。Windows 版 Git 不附带 nano，所以 Windows 用户应选择另一个选项。<br><br>要确认你是否装有 nano，可在终端里试着运行 `nano`。结果应当是一个简单的编辑器，屏幕底部带有使用说明；用 `ctrl-X` 退出。如果可行：<br><br>`git config --global core.editor nano`<br><br>会把 Git 配置为使用 nano 编辑器。使用这个文本编辑器的命令（如复制、粘贴、退出等）会显示在屏幕底部。`^` 符号代表 `ctrl` 键。例如，你可以按 `ctrl-O` 保存（nano 称之为「write out」），再按 `ctrl-X` 退出。<br><br>**Windows：使用 Notepad**<br><br>你可以用下面的命令把默认编辑器改为 Notepad：<br><br>`git config --global core.editor notepad`<br><br>如果你更愿意在终端里编辑提交消息，请改选选项 2。 | 在 macOS 和 Windows 上，你的默认编辑器会是 [Vim](http://www.vim.org)。<br><br>在 Linux 上，默认编辑器取决于你所用的发行版。<br><br>Vim 是一个流行的文本编辑器，但它用起来并不简单。<br><br>要确认你是否装有 Vim，可在终端里试着运行 `vim`。<br><br>你最初处于一个叫「普通模式」（normal mode）的模式。此时你还不能直接向文件输入内容！<br><br>要开始输入，按 `i`（代表 insert，插入）。这会带你进入「插入模式」（insert mode）——之所以叫这个名字，是因为在这个模式下你可以向文件输入文本。<br><br>输入完成后，按 `esc`。这会带你回到「普通模式」。<br><br>回到普通模式后，你就可以输入以 `:` 开头的命令。<br><br>要保存你的工作成果，输入 `:w`（代表 write，写入）并按回车。<br><br>要退出（quit）Vim，输入 `:q` 并按回车。<br><br>要用一条命令同时保存并退出，把两者合并：输入 `:wq` 并按回车。 |

3. **LOL.**

   我们将在本指南的第 7 步看到，`git log` 是一个用于查看仓库历史的命令。

   为了创建一个能概括仓库历史的特殊版 `git log`，我们来创建一个 `git lol` *别名*（alias），使用下面这条命令（**必须写成一行**）：

   ```
   git config --global alias.lol "log --graph --oneline --decorate --color --all"
   ```

   现在，在任何仓库中你都可以使用：

   ```
   git lol
   ```

   来查看提交历史的 ASCII 字符图。

4. 要确认你的 Git 设置正确，运行

   ```
   git config --list
   ```

   并在输出中找到你刚才设置的项：

   ```
   user.name=...
   user.email=...
   ...
   core.editor=...
   ...
   alias.lol=log --graph --oneline --decorate --color --all
   ...
   ```

### 6.2：连接 github.mit.edu

1. 访问 [github.mit.edu](https://github.mit.edu/) 并登录。

   [GitHub（位于 github.com）](https://github.com/) 是一个流行的托管远程 Git 仓库的网站。[MIT 的 GitHub Enterprise 站点（位于 github.mit.edu）](https://github.mit.edu/) 运行同样的软件，但你用 MIT 账号登录。

   你在 6.031 的问题集和项目仓库都将存放在 github.mit.edu 上。

2. 从页面右上角的菜单进入 *Settings*，再选择 [*SSH and GPG keys*](https://github.mit.edu/settings/keys)。

3. 按照 [GitHub Enterprise 的 SSH 设置说明](https://docs.github.com/en/enterprise/2.19/user/github/authenticating-to-github/connecting-to-github-with-ssh)操作：

   1. [检查你是否已有 SSH 密钥](https://docs.github.com/en/enterprise/2.19/user/github/authenticating-to-github/checking-for-existing-ssh-keys)
   2. 如果没有，就[生成一个 SSH 密钥](https://docs.github.com/en/enterprise/2.19/user/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
   3. [把 SSH 密钥添加到你的账号](https://docs.github.com/en/enterprise/2.19/user/github/authenticating-to-github/adding-a-new-ssh-key-to-your-github-account)——务必确认你操作的是 github.mit.edu，而不是 `github.com`
   4. [测试 SSH 连接](https://docs.github.com/en/enterprise/2.19/user/github/authenticating-to-github/testing-your-ssh-connection)——*hostname* 是 github.mit.edu，[正确的 host key 指纹见 IS&T 知识库](http://kb.mit.edu/confluence/pages/viewpage.action?pageId=156205622)

## 第 7 步：学习 Git 工作流程

本节包含指向一个名为 **GitStream** 的 Git 辅导教程的链接。GitStream 让你在自己的机器上练习 Git：每个练习都先克隆一个 GitStream 仓库，然后按照网页上的说明操作。当你完成每个练习时，GitStream 会在终端和网页两端给你反馈。

> 阅读时：完成 GitStream 练习，来训练对 Git 的使用。
>
> **_GitStream 不能在同时打开多个练习页面的情况下工作_**。
>
> 不要在多个标签页中打开练习。如果某个练习不工作，请关闭所有已打开的 GitStream 页面，然后再试一次。
>
> 如果遇到问题，请在 Piazza 上发帖。

### 什么是 Git？

Git 是一个版本控制系统（version control system, VCS）。[《Pro Git》一书](http://git-scm.com/book)这样描述 Git 的用途：

> 版本控制是一种记录文件或一组文件随时间变化的系统，让你日后可以调出特定的版本。[……] 它让你能把选定的文件回退到之前的状态，把整个项目回退到之前的状态，比较不同时期的改动，查看谁最后修改了某个可能正在引发问题的地方、谁在何时引入了某个问题，等等。使用 VCS 通常还意味着：即使你把事情搞砸了或者弄丢了文件，也能轻松恢复。

一些最重要的 Git 概念：

- **仓库（repository）**：一个文件夹，包含与某个项目（例如一个 6.031 问题集或团队项目）相关的全部文件，以及这些文件的全部*提交*历史。
- **提交（commit，或称 revision）**：仓库中的文件在某一时刻的快照。
- **add（或称「stage」，暂存）**：对文件的改动要*提交*进仓库之前，必须先把这些文件 *add* 或*暂存*（每次提交之前都要如此）。这让你可以每次只提交你选定的某几个文件的改动；但如果你不小心在提交前忘记 add 想提交的全部文件，也会有点麻烦。
- **克隆（clone）**：Git 是一个「分布式」版本控制系统，不存在一台保存代码最新官方版本的集中式 Git「服务器」。开发者转而「克隆」包含他们想要访问的文件的远程仓库，然后在自己的本地克隆中提交。只有当他们把这些本地提交*推送*回最初的远程仓库之后，其他开发者才能看到这些改动。
- **推送（push）**：把你的本地提交发送到远程仓库的动作。再说一次：在你 add、commit *并且* push 你的改动之前，其他任何人都看不到它们。
- **拉取（pull）**：从远程仓库取回提交并写进你本地仓库的动作。完成初始克隆之后，你就是靠它才看得到别人此后做出的提交。

### 克隆

在 6.031 中，你开始使用 Git 仓库的方式，是把一个远程仓库克隆成你计算机上的本地仓库。

为此，打开终端（Windows 上使用 Git Bash），用 `cd` 命令进入你想存放代码的目录，然后运行：

```
git clone URI-of-remote-repo
```

或

```
git clone URI-of-remote-repo project-name
```

把 `URI-of-remote-repo` 替换为远程仓库的位置，把 `project-name` 替换为合适的项目名，比如 `ps0`。命令的结果是一个名为 `project-name` 的新目录，里面是仓库的内容。这就是你的本地仓库。

克隆仓库之后，你应当在命令行上用 `cd` 进入该仓库。这样你才能对这个仓库运行 `git` 命令。

*GitStream* → [练习 `git clone`](https://gitstream.mit.edu/?theGitGo)

> 注意，GitStream 不会记录你是否已完成这个练习。要查看你已完成哪些 GitStream 练习，请查看 [Omnivore](https://omni.mit.edu/6.031/sp21/user/classes/02-basic-java/gitstream-exercises-grade)。

**克隆问题集**：在 6.031 中，每个问题集都在 github.mit.edu 上有一个对应的仓库。

起初，这个远程仓库只包含一些模板代码。

开始做题时，你会把该仓库*克隆*到你的机器上。

随着你完成问题集的每个部分，你会把改动*提交*到本地仓库，再把它们*推送*到远程仓库。

到了给作业评分的时候，我们会克隆远程仓库，查看你在截止期限之前做出的、并且*推送到那里*的最后一次提交。

### 创建提交

Git 中数据的基本构件叫做「提交」。一个提交表示对一个或多个文件的某种改动（或一个或多个文件的创建、删除）。

当你修改一个文件或创建一个新文件时，这个改动还不属于仓库。要把它加进去需要两步。首先，运行：

`git add file.txt`（其中 `file.txt` 是你想添加的文件）

你需要在文件所在的同一目录下运行这条命令，或者在文件路径中写上目录名。

这一步会*暂存*该文件。其次，暂存好所有改动之后，运行：

`git commit`

这会弹出编辑器，让你填写*提交消息*。保存并关闭编辑器后，提交就创建完成了。

### 查看仓库状态

Git 提供了一些好用的命令来查看仓库状态。

其中最重要的是 `git status`。任何时候运行它，都可以看到哪些文件已被修改但尚未暂存，哪些文件已被修改且已暂存（这样你执行 `git commit` 时，这些改动就会进入提交）。注意，同一个文件可能同时存在已暂存和未暂存的改动——如果你在运行 `git add` 之后又修改了该文件，就会出现这种情况。

存在未暂存的改动时，你可以运行 `git diff` 查看这些改动是什么（相对于上一次提交）。注意，它*不会*包含已暂存（但尚未提交）的改动。查看那些改动要用 `git diff --staged`。

### 推送

做出一些提交之后，你会想把它们推送到远程仓库。在 6.031 中，你应当只有一个可推送的远程仓库，名为 `origin`。要推送到它，运行命令：

```
git push origin main
```

命令中的 `origin` 指明你要推送到 `origin` 这个远程仓库。按照惯例，它就是你克隆时用的那个远程仓库。

`main` 指的是 `main` 分支，即我们 Git 仓库中的默认分支。在 6.031 中，我们不会使用 `main` 以外的分支。我们所有的提交都在 `main` 上，它就是我们想推送的分支。

运行这条命令后，系统会提示你输入密码，一切顺利的话，所有内容都会推送上去。你会得到类似这样的一行输出：

```
a67cc45..b4db9b0  main -> main
```

*GitStream* → [练习 add-commit-push 工作流程](https://gitstream.mit.edu/?basicWorkflow)
*GitStream* → [练习添加新文件](https://gitstream.mit.edu/?createPushNewFile)
*GitStream* → [练习删除文件](https://gitstream.mit.edu/?helloGoodbye)

### 合并

有时，你尝试推送时会出问题，可能得到这样的输出：

```
! [rejected]      main -> main (non-fast-forward)
```

这里的情况是：只有当你的所有提交都排在远程仓库中已有提交之后时，Git 才允许你推送。如果你收到这样的错误消息，说明远程仓库里有一个你本地没有的提交（在团队项目里，很可能是队友比你先推送了）。遇到这种情况，你必须先拉取，再推送。

### 拉取

要执行一次拉取，应运行 `git pull`。运行它时，Git 实际上做两件事：

1. 它下载这些改动，并保存到自己的内部状态中。此时仓库看起来没有任何变化，但 Git 已经知道远程仓库的状态和本地仓库的状态各是什么。
2. 它通过*合并*（见下文）把远程仓库的改动并入本地仓库。

### 执行合并

如果你在自己的仓库里做了一些改动，又想把另一个仓库的改动并进来，就需要以某种方式把两者合并。从提交的角度看，实际要做的是创建一个特殊的*合并提交（merge commit）*，把两边的改动组合起来。这个过程具体如何进行，取决于改动本身。

如果运气好，你做的改动和从远程仓库下载的改动互不冲突。例如，你改了一个文件，而项目搭档改了另一个文件；这种情况下，直接把两个改动都收下是安全的。类似地，你们也可能改的是同一个文件的不同部分。这些情况下，Git 可以自动完成合并。运行 `git pull` 时会弹出一个编辑器，就像你正在做一次提交一样：这是 Git 自动生成的合并提交的提交消息。保存并关闭这个编辑器后，合并提交就创建完成，两边的改动就都并入了。此时，你可以再次尝试 `git push`。

### 合并冲突

有时你的运气没那么好。如果你做的改动和拉取下来的改动编辑的是同一个文件的同一部分，Git 将不知道如何解决。这就叫*合并冲突*。这时你会看到用大字写着 `CONFLICT` 的输出。运行 `git status`，它会用 `Both modified` 标签标出冲突的文件。现在你必须编辑这些文件，手工解决冲突。

首先，在 Eclipse 中打开这些文件。冲突的部分会用非常显眼的 `<<<<<<<<<<<<<<<<<<`、`==================` 和 `>>>>>>>>>>>>>>>>>>` 行标出来。`<<<<` 行和 `====` 行之间是你自己做的改动；`====` 行和 `>>>>` 行之间是你拉取下来的改动。如何把两者结合起来，由你来决定。答案当然取决于具体情况：也许一个改动在逻辑上覆盖了另一个，也许两者能以某种方式融合。你应把文件改到满意为止，并在完成时删掉 `<<<<`/`====`/`>>>>` 标记。

解决所有冲突之后（注意可能有多个冲突文件，每个文件里也可能有多处冲突），对所有受影响的文件执行 `git add`，然后执行 `git commit`。你会有一次填写合并提交消息的机会（应在这里描述你是如何合并的）。现在你应该可以推送了。

*GitStream* → [练习解决合并冲突](https://gitstream.mit.edu/?mergeConflict)

**避免合并和合并冲突：**

### 开始工作之前先 pull

开始工作之前，**总是先 `git pull`**。这样你会基于最新版本的代码工作，之后需要执行合并的可能性也会更小。

### 查看仓库历史

你可以用 `git log` 查看仓库中全部提交的列表（连同它们的提交消息）。用 `git show` 可以查看仓库的最后一次提交，它会显示提交消息以及全部改动。

**长输出**：如果 `git log` 或 `git show` 的输出超出一页，屏幕底部会出现一个冒号（`:`）符号。此时你没法输入别的命令！用方向键上下滚动，按 `q` 退出输出查看器。（你也可以按 `h` 查看该查看器的其他命令，但滚动和退出是最需要掌握的。）

**提交 ID**：每个 Git 提交都有唯一的 ID，就是你在 `git log` 或 `git show` 里看到的那些十六进制数字。提交 ID 是该提交内容的唯一加密哈希。每一个提交——不只在你这个仓库里，而是在所有 Git 仓库构成的「整个宇宙」里——都有一个唯一的 ID（以极高的概率如此）。

你可以用 ID 引用一个提交（通常只取开头几个字符）。配合 `git show` 这样的命令，你就可以查看某个特定提交，而不只是最近的那一个。

在 [github.mit.edu](https://github.mit.edu/6031-sp21/) 和 [Didit](https://didit.mit.edu/6.031/sp21/) 等工具里，你也会看到以 ID 标识的提交。

### 回退到之前的版本

如果你想练习用版本历史撤销一次改动：

*GitStream* →（可选练习）[练习 `git log` 和 `git revert`](https://gitstream.mit.edu/?logRolling)

---

在之后的课程里，我们会重新回到 Git，学习更多版本控制的内容。如果你已经安装好软件、设置好 Eclipse，并完成了上面的 GitStream 练习，就可以进入[问题集 0](https://web.mit.edu/6.031/www/sp21/psets/ps0/) 了。

### 祝你在 6.031 玩得开心！
