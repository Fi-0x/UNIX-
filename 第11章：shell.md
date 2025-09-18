# # 第11章：shell

## 11.1 什么是shell

- shell是一个程序，充当**用户界面和脚本解释器**
  - **命令处理器**“：键入命令，读取命令
  - **脚本解释器**：
    - shell还支持一些类型的编程语言，可以使用这些语言编写一些shell可以解释的程序，这些称为**shell脚本**
    - 这些脚本可以包含一些常规的Unix命令，以及特殊的shell编程命令，每个类型的shell都有自己特定的编程语言和规则。

## 11.2 Bourne Shell家族：sh、ksh、bash

- Bourne Shell家族

  - Ken Thompson发明**sh**

  - Mashey Shell也被命名为**sh**，同时**向后兼容**旧版本的sh

  -  Bourne Shell也被命名为**sh**
  - Bouene Shell 获得了广泛的应用

  - Korn Shell（ksh）（FreeBSD shell (Free BSD的默认shell)

  - zsh
  - Bash（历史上最流行的shell）

## 11.3 C-Shell家族：csh、tcsh

- **csh**：BIll Joy开发的全新shell
- **tcsh**：增强版的csh
- 在一些系统上，csh和tcsh是两个单独的程序，而在许多Unix系统上，tcsh已经完全取代了csh

## 11.4 应该使用哪种shell

- 常见的Unix shell：![image-20250907192149478](C:\Users\Mo Chen\AppData\Roaming\Typora\typora-user-images\image-20250907192149478.png)

​	但是在有些系统上，比较新的shell已经替代了比较古老的shell，如键入csh，实际得到的是tcsh

- 作为初学者，使用哪种shell无关紧要，因为shell都具有基本相同的特性
- 如果要尝试新的shell，可以查看后面的方法
- 不同shell的复杂度完全不同：![image-20250907192509945](C:\Users\Mo Chen\AppData\Roaming\Typora\typora-user-images\image-20250907192509945.png)

一般而言，所有现代的shell都向后兼容于较古老的shell。

##  11.5 临时改变shell

**登录shell**：在登录系统时，系统会自动启动一个shell，这个shell就是登录shell。具体的登录shell因系统而定。

**临时改变shell的方法**：直接输入shell的名称即可。(shell的本质是程序)  e.g.

```shell
tcsh #开始使用tcsh作为新shell
...
<Ctrl-D> # 发送EOF信号，结束tcsh，返回默认的shell
```

**查看系统上安装了哪些shell**：

``` shell
less /etc/shells
```

**查看当前使用的shell**：

```shell
echo $SHELL
```

## 11.6 口令文件，改变登录shell：chsh

**Unix用来描述系统中所有用户标识的两个文件**：

- `etc/passwd`：口令文件，包含用户名、UID、GID、全名、家目录、登录Shell。对全体用户可读。
- `etc/shadow`：影子文件,包含**加密后的密码**、最后一次修改时间、密码最小/最大年龄、警告期、失效期等

**在改变shell时，需要路径名以指定shell的名称**：通常shell路径名储存在**/etc/shells**的文件中。

**改变登录shell的命令**：

```shell
chsh [-s shell] userid
```

- 参数解释：
  - `-s`是`chsh`的一种选项，如果直接使用chsh命令，则是进入交互式程序。
  - `shell`是新登录shell的路径名
  - `userid`是希望改变其shell的用户标识，如果不是root用户，则只能修改自己的shell。若是root用户，可以修改他人的登录shell。*在不输入userid的情况下，默认修改的是自己用户标识的shell。*
  - 部分系统只允许添加位于`/etc/shells`的shell，因此最好将下载的shell添加到`/etc/shells`

- 如果键入

  ```
  chsh
  ```

  则会进入交互式修改shell的界面。

- 如果键入

  ```shell
  chsh -l
  ```

  则会列举当前全部可用的shell。

- 一些系统没有chsh命令，需要使用passwd命令。
