# 第13章：使用shell：命令和定制

## 13.1 元字符

**字母数字字符**：所见即所得的字符

**元字符**：在使用shell中，许多字符拥有特殊的意义

如：在分割命令时使用的分号/ 在引用变量时使用的$符号

**常见元字符及其作用**：![image-20250911204029799](C:\Users\Mo Chen\AppData\Roaming\Typora\typora-user-images\image-20250911204029799.png)

## 13.2 引用和转义

**引用**：如果希望shell按照字面意思解释字符，可以称其为引用字符。

**字符引用的3种方法**：

- **使用反斜杠**：在元字符前加上`\`

  ```shell
  echo It is warm and sunny \; come over and visit
  ```

  我们称`\` 为**转义字符**

- **使用一对单引号**：全部引用

  ```shell
  echo ‘It is warm and (sunny); come and visit'
  ```

  单引号之间的内容全部引用

- **使用一对双引号**：引用大多数，不会引用`$`字符

  ```shell
  echo "My user id is $UESR;my terminal is $TERM"
  ```

## 13.3 强引用和弱引用

众所周知，单引号的引用功能比双引号更强。使用很多时候称单引号为**强引用**，双引号为**弱引用**。

*PS：反斜杠是所有引用中最强的字符，甚至可以引用新行字符*：

```shell
echo This is a very very long \
line that goes on and for a very \
very long time.
```

## 13.4 shell内置命令：type

**shell解释命令**：shell把命令分成不同部分，以进行分析的过程

**内置命令**：shell可以之间解释的命令

**外部命令**：必须独自运行的独立程序

**type命令可以查看一个命令是否是内置命令**：

```shell
type date time set
date is /bin/date
time is a shell keyword
set is a shell builtin
```

## 13.5 学习内部命令

- ```shell
  man bash
  man ksh
  man tcsh
  man csh
  ```

  shell的说明书页很长，需要搜索

- ```shell
  apropos builtin
  ```

  可以快速查看所有内置命令列表

- ```shell
  man builtin
  ```

  也可以查看内置命令

- ```shell
  help -s command
  ```

  -s 可以查看命令的概要

## 13.6 外部命令及搜索路径

大多数命令不是内置的，而shell需要找出合适的程序，这就涉及到shell在哪查找程序。

**搜索路径**：**PATH**变量包含一串字符，这串字符就是一系列目录名称，称为搜索路径。

搜索路径比如包含所有外部程序的目录列表，如果想查看可以使用`echo $PATH`命令。

## 13.7 修改搜索路径

修改搜索路径的基本思想就是把修改PATH变量的命令放到登陆时自动执行的初始化文件。

**修改PATH变量的命令**：

- Bourne shell家族

  ```shell
  export PATH=" /bin:usr/bin:usr/local/bin"
  ```

- C-shell 家族

  ```shell
  set path=(bin /usr/bin usr/local/bin)
  ```

  path会和PATH同步刷新

-  Bourne Shell家族的命令是一串长字符串，而C-shell语法是一列名称包含一个或者多个元素，用空格隔开。

**在初始目录上加上新的搜索路径**：

- 把$HOME/bin添加到**已有搜索路径的结尾**

```shell
export PATH="$PATH:$HOME/bin"  #Bourne shell
set path=($path $HOME/bin)  ##C-shell
```

- 把$HOME/bin添加到**已有搜索路径的开头**

```shell
export PATH=""$HOME/bin:$PATH"  #Bourne shell
set path=($HOME/bin path)		#C-shell
```

## 13.8 黑客如何使用搜索路径

利用搜索路径的优先级，把伪造的ls程序放在搜索路径下，当root用户使用ls程序时，这个伪造的ls程序会创建一个拥有特殊权限的秘密文件（后门）。

## 13.9 shell提示

![image-20250914141735430](C:\Users\Mo Chen\AppData\Roaming\Typora\typora-user-images\image-20250914141735430.png)

## 13.10 修改shell提示

- Bourne Shell家族：修改PS1环境变量

  ```shell
  export PS1="$"  ##等号左右无空格
  ```

- C-shell家族：

  ```shell
  set prompt = "%" ##等号左右有空格
  ```

- 用户只能修改自己的shell，如果需要修改其他人的shell，则需要root权限。

## 13.11 使用变量的值

可以在设置shell提示时，加入变量的值：

```shell
export PS1="$USER"
set prompt = "$USER"
```

不过大多数变量不适合在shell提示符处使用，以下是常见的：

![image-20250914153252638](C:\Users\Mo Chen\AppData\Roaming\Typora\typora-user-images\image-20250914153252638.png)

## 13.12 引用变量时使用哪类引号

- **单引号**：强引用，引用所有内容，没有字符有特殊含义
- **双引号**：弱引用，除了**$（美元符号） `（反引号） \（反斜杠） **保留原义。

## 13.13 使用转义字符的特殊码

可以用**特殊码**把颜色、下划线、粗体字等集成到shell提示符中

![image-20250917234853766](C:\Users\Mo Chen\AppData\Roaming\Typora\typora-user-images\image-20250917234853766.png)

使用特殊码和使用环境变量的效果是一样的。

## 13.14 命令行替换

**命令替换**：允许在一个命令中嵌入另一个命令，bash和csh的用法是使用反引号` ` `

```bash
echo "The time and date are `date`" ##bash
```

会输出对应的时间

```shell
export PS1='`basename $SHELL`$' ##bash
set prompt = "`basename` $SHEll %" ##csh
set prompt = "`basename` $SHell >" ##tcsh
```

## 13.15 键入命令并修改

shell提供了一些特性使得命令输入得到简化：历史列表、命令行编辑、自动补全和别名

e.g. 可以通过<Left>\< Right>键在命令行中移动，<Up>/<Down>键进行调取前后的命令

## 13.16 历史列表：fc、history

- <Up>/<Down>键是在历史列表中向前/后移动，每次只能查看一个命令

- 在Bourne Shell家族中，可以使用fc命令显示历史列表：

  ```shell
  fc -l
  ```

  在C-Shell家族中，可以使用history和！命令

- 显示历史列表时，会把历史每个命令行当作事件和
