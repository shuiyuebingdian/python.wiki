从官方文档中提取主要内容做笔记!
参照版本3.8

## 2. Using the Python Interpreter
### 2.1. Invoking the Interpreter
`The Python interpreter is usually installed as /usr/local/bin/python3.8 on those machines where it is available; putting /usr/local/bin in your Unix shell’s search path makes it possible to start it by typing the command:`  

`> python3.8`  

`to the shell.`  
`Since the choice of the directory where the interpreter lives is an installation option, other places are possible; check with your local Python guru or system administrator. (E.g., /usr/local/python is a popular alternative location.)`

安装好的python可执行文件就是python intercepter(解释器)，将python添加到环境变量中就可以在命令行直接输入python。  
官方版本下的解释器是**CPython**,执行python命令就是运行CPython解释器。  
还有其他版本的解释器，以下引用自廖雪峰的官方网站  
**IPython**  
IPython是基于CPython之上的一个交互式解释器，也就是说，IPython只是在交互方式上有所增强，但是执行Python代码的功能和CPython是完全一样的。好比很多国产浏览器虽然外观不同，但内核其实都是调用了IE。  
CPython用`>>>`作为提示符，而IPython用`In [序号]:`作为提示符。  
**PyPy**  
PyPy是另一个Python解释器，它的目标是执行速度。PyPy采用JIT技术，对Python代码进行动态编译（注意不是解释），所以可以显著提高Python代码的执行速度。  
绝大部分Python代码都可以在PyPy下运行，但是PyPy和CPython有一些是不同的，这就导致相同的Python代码在两种解释器下执行可能会有不同的结果。如果你的代码要放到PyPy下执行，就需要了解PyPy和CPython的不同点。  
**Jython**  
Jython是运行在Java平台上的Python解释器，可以直接把Python代码编译成Java字节码执行。  
**IronPython**  
IronPython和Jython类似，只不过IronPython是运行在微软.Net平台上的Python解释器，可以直接把Python代码编译成.Net的字节码。  

`On Windows machines where you have installed Python from the Microsoft Store, the python3.8 command will be available. If you have the py.exe launcher installed, you can use the py command. See Excursus: Setting environment variables for other ways to launch Python.`  
windows上如果安装了py.exe启动器，可以`py`代替`python`命令  

`Typing an end-of-file character (Control-D on Unix, Control-Z on Windows) at the primary prompt causes the interpreter to exit with a zero exit status. If that doesn’t work, you can exit the interpreter by typing the following command: quit().`  
退出可以用Control-Z，或者quit()，或者exit()

### 2.1.2. Interactive Mode 
`When commands are read from a tty, the interpreter is said to be in interactive mode. In this mode it prompts for the next command with the primary prompt, usually three greater-than signs (>>>); for continuation lines it prompts with the secondary prompt, by default three dots (...). The interpreter prints a welcome message stating its version number and a copyright notice before printing the first prompt:`  

`$ python3.8`  
`Python 3.8 (default, Sep 16 2015, 09:25:04)`  
`[GCC 4.8.2] on linux`  
`Type "help", "copyright", "credits" or "license" for more information.`  
`>>>`
Continuation lines are needed when entering a multi-line construct. As an example, take a look at this if statement:  
 
`>>> the_world_is_flat = True`  
`>>> if the_world_is_flat:`  
`...     print("Be careful not to fall off!")`  
`...`  
`Be careful not to fall off!`  
交互模式  
执行python命令后，python解释器就处于交互模式。  
这种模式下有两种提示符，一种是primary prompt主要的提示符(三个大于号`>>>`),它用来提示输入下一行命令。这样的一行输入完成之后就会被认为是一条语句，回车之后就会执行该语句  
如果要输入的是多行的命令，像if语句这种，输入回车之后会出现一种secondary prompt辅助提示符(三个点`...`)，用户可以继续输入语句，整个语句完成之后以空行结束回车

## 3.2. First Steps Towards Programming  
`The while loop executes as long as the condition (here: a < 10) remains true.`  
`In Python, like in C, any non-zero integer value is true; zero is false. `  
`The condition may also be a string or list value, in fact any sequence;`   
`anything with a non-zero length is true, empty sequences are false.`   
`The test used in the example is a simple comparison. `  
`The standard comparison operators are written the same as in C: `  
`< (less than), > (greater than), == (equal to), <= (less than or equal to), `  
`>= (greater than or equal to) and != (not equal to).`  
while后面的条件可以是比较表达式，也可以是整数，字符串和集合  
0为false， 非0为true。长度为0的空集合或字符串为false，长度非0为true  

