# 第7章 Unix键盘使用

## 7.1 最初的Unix终端

在Unix刚发明出来时，Teletype ASR33 是最流行的终端。它拥有26个字母、数字0-9和最常见的标点符号，以及一些特殊键<Esc>,<Ctrl>,<Tab>和<Return>。

- <Ctrl>键是和其他键组成组合键，发出诸如<Ctrl-A>,<Ctrl-B>的信号。
- 映射：当两件事情之间存在等价关系时，称一件事情映射到另一个事情。
- <Ctrl-C>字符映射到**intr**信号

## 7.2 Teletype和Unix文化

- Teletype 简称tty，如今**tty**作为Unix终端的符号
- 在Unix系统中，每个终端都有其名称，显示自己终端的命令是tty

```bash
tty
```

- 命令**stty（set tty）**可以显示或者改变终端的设置

```bash
stty
```

- 命令getty（get tty）可以打开一个和终端的通信，并启动登录进程

```bash
getty
```

## 7.3 Termcap，Terminfo与curses

为了适配不同终端，Unix需要**不同终端的描述收集到一个数据库里**，然后把数据库里的信息以一种标准化的方式把程序的信息输出到终端

所有有人开发了这样一个管理各个终端的系统，命名为Termcap，后续又有人开发了curses，再进化成Terminfo。

如果想要查看指定终端的Terminfo数据，需要使用**infocmp**程序来进行读取并翻译，可以使用如下命令行：

```bash
infocmp 终端名称 | less
```

如果不提供终端名称，则显示当前使用的终端Terminfo数据：

```bash
infocmp | less
```

## 7.4 Unix如何知道所使用的终端类型

为了记录正在使用的终端类型，Unix使用了**环境变量**。另外Unix还有一个全局环境变量**TERM**，其值设置为所使用的终端类型

若要查看TERM的值

```bash
echo $TERM
```

如果要显示shell中所有环境变量的值，可以使用如下命令：

```bash
printenv
```

## 7.5 修饰键：<Ctrl>键

<Ctrl>作为修饰键，为了简写，如<Crtl-A>简写为**^A**

下面给出stty的一些输出

<img src="C:\Users\Mo Chen\AppData\Roaming\Typora\typora-user-images\image-20250820225320167.png" alt="image-20250820225320167" style="zoom:80%;" />

  给出了信号与终端输入的对应关系

## 7.6 Unix键盘信号

为了控制程序运行时的操作，Unix使用了一组键盘信号。尽管信号标准，但是映射到信号的键是可以改的。

## 7.7 键入过程中使用的信号：erase、werase、kill

- **erase**删除最后一个键入的字符
- **werase**删除最后一个键入的单词
- **kill**删除整行

## 7.8 <Backspace>和<Delete>

<Backspace> = **^H**=**erase信号**

<Delete>=erase2信号，并在Unix文档中用**^?**表示

## 7.9 神秘字符^H

有时候在远程主机工作时，按<Backspace>，无法删除最后键入的字符，而是在屏幕上显示^H，这是为什么呢？难道是<Backspace>没有映射到erase信号上吗？

答案是在远程主机上，^?映射到erase。在终端发送的^H在远程主机上没有意义

解决方法：

- 用其他键修复键入错误，如^W,^X
- 使用<Ctrl-Bakcspace>向远程主机发送^?
- 修改连接远程主机的配置程序，使<Backspace>键向远程主机发送^?
-  修改远程主机的映射

```bash
stty erase ^H
```

## 7.10 停止程序：intr

在大多数系统上，**intr**是^C，但是在另一些系统上，使用的是<Delete>键

**intr**信号的用处：

- 可以停止程序的运行，返回shell提示
- 一些程序被编程为**忽略intr信号**，改用其他一些结束程序的方法。这时我们称：程序**封闭**了intr信号
- 在shell提示处键入命令时，intr可以起到取消命令的作用。效果和kill命令相同。

## 7.11 另一种停止程序的方法：quit

除了intr（^C)之外，还有一种quit信号可以停止程序，通常用 **^\ **表示

- intr和quit的区别：早期quit会停止程序，并把Unix系统中的内容 

## 7.12 暂停显示：stop、start

有时候程序输出滚动过快，要怎么解决？

- 使用less程序，一页一页输出结果

```bash
less /etc/termcap
```

```bash
demsg | less
```

- 使用**^S**发送stop信号，可以使Unix临时停止屏幕显示。（stop）
- 使用**^Q**发送start信号，可以重新启动屏幕显示

## 7.13 文件结束信号：eof

有些程序希望你输入数据，当你输入完数据时，可以按下**^D**发送eof信号（文件结束信号）来停止输入。

## 7.14 shell和eof信号

shell是一个读取Unix命令并解释命令的程序，因此在shell里同样可以使用**^D**

## 7.15 Bash：封闭eof信号

- 为了封闭eof信号，需要使用一个**INGNOREEOF**的环境变量

**IGNOREEOF**是一个特定的数字，表示注销前会忽略eof信号多少次

例如：

```bash
INGNOREEOF=5
```

表示注销前忽略eof信号5次，可以通过logout登出

- 为了显示当前IGNOREEOF的当前值，可以使用当前命令：

```bash
echo $INGONREEOF
```

- 每次登录时自动设置ignoreeof选项，需要在**.prefile**文件中放置一条合适的命令

## 7.16 Korn Shell：封闭eof信号

Korn Shell 是多种J商业Unix系统的默认shell。如，FreeBSD的默认shell就是Korn Shell。

- 忽略^D，需要设置一个叫ignoreeof的shell选项（一旦设置就会忽略ignoreeof信号）：

```shell
set -o ignoreeof
```

- 如果想要关闭ignoreeof选项，可以这样：

```shell
set +o ignoreeof
```

- 显示ignoreeof的当前值“

```shell
set -o 
```

每次登录时自动设置ignoreeof选项，需要在**.prefile**文件中放置一条合适的命令

## 7.17 C Shell：封闭eof信号

- 要C Shell 忽略 ^D ,需要设置一个ignoreeof的shell变量：

```shell
set ignoreeof
```

- 希望关闭ignoreeof特征，可以使用如下命令

```shell
unset ignoreeof
```

- 希望显示ignoreeof的当前值：

```shell
echo $ignoreeof
```

- 自动设置ignoreeof变量：在**.cshre**文件里放置一条set命令

## 7.18 显示键映射：stty -a

- 最常见的映射：![image-20250823170624804](C:\Users\Mo Chen\AppData\Roaming\Typora\typora-user-images\image-20250823170624804.png)

^Z 是susp信号的映射，可以暂停程序。

但这些映射不是固定的

- 可以使用如下命令显示键盘映射：

```bash
stty -a
```

stty是设置终端的意思（set tty），-a是显示所有的意思（all）。

## 7.19 修改键映射：stty

- stty可以修改键映射

```bash
stty 信号 键
```

- 在键入带有<Ctrl>键时，不需要键入大写字母
- 单纯输入stty可以显示那些默认值已经改变的映射

## 7.20 命令行编辑

**命令行编辑**：在键入错误时可以通过<Left>键修改命令行

然后直接按下<Return>键，就可以运行命令行。（按下Return键时不一定要在末尾）

同时，<Up>键和<Down>键可以在设立了的历史列表里面选择命令行。

## 7.21 返回和换行

在Unix早期，按下**<Return>键/^M**可以发送一个CR码，使得托架返回最左边的位置。按下**<Linefeed>键/*^J**可以发送LF码，使打印纸向上移动一行。

因此在开发终端时，**CR**码变成了**返回信号**。**LF**码变成了换行信号。

## 7.22 新行字符的重要性

- **^M**发送返回信号，**^J**发送换行信号。这样就把信号转化成了字符。
- **新行字符**：文件中如果包含文本数据，通常会把数据分成行，用**^J**标记每行的结束，称其为**新行字符**
- **返回字符**按下<Return>键可以发送**返回字符^M**
- 因此，当数据在终端显示时，实际上**每行都是以^M ^J结束**。
- Unix的特性**标准输出**：程序的输入既可以从文件读取，也可以从终端读取。
- 矛盾：
  - 数据写到文件时，每行要以^J结尾
  - 数据写到终端时，每行要以^M^J结尾
- 解决方法：
  - Unix将^M改为^J
  - 把数据写到终端时，Unix自动把^J改为^M^J

- PS: Windows的文档使用^M^J作为每行的结尾

## 7.23 ^J的一个重要用途：stty sane、reset

一个罕见的情况：按下Return时，返回字符无法向新行字符转化

解决方法：

- 按下^M取代Return键
- 按下^J以使用新行字符
- 恢复终端要输入以下命令：(确保在命令前后都键入^J)

```shell
<Ctrl-J> stty sane <Ctrl-J>
<Ctrl-J> reset <Ctrl-J>
```

