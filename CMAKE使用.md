# 一、CMAKE的作用
    CMake 是一个跨平台的自动化构建系统,它使用一个名为CMakeLists.txt的文件来描述构建过程,可以产生标准的构建文件。

    直白点解释，首先，在我们进行编程时，需要使用G++/GCC对每个文件进行编译链接形成可执行文件，比如在对helloworld程序进行编译链接时，需要对每个文件进行编译链接，输入g++ main.cpp -o main可以输出main.exe可执行文件，在通过执行对应exe即可完成执行。但是，当我们定义了额外的头文件实现其他功能，在此处我们定义了返回最大最小值的函数，同样需要对包含的文件进行编译链接，首先是将该文件编译成.o的二进制文件，而后再将其链接到主函数当中进行执行，如果没讲自定义库进行编译链接则无法进行正确执行。 

    可以看到，如果自定义文件过多的话，我们需要挨个进行编译，编译完之后在将所有的.o文件链接到可执行文件当中，编程效率大大折扣。这时候就需要一个自动化构建的插件CMAKE，CMAKE可以批量化的对文件进行编译链接，通过CMakeLists.txt来指定需要编译的文件夹路径，需要链接库文件等等，从而实现批量化构建，生成可执行文件。

# 二、构建准备
## 2.1 环境搭建 
    在进行自动化构建之前，我们需要保证有相应的编译器（G++/GCC），需要先获取相应的编译工具与库，同时安装cmake工具。

    MINGW是Minimalist GNUfor Windows的缩写。它是一个可自由使用和自由发布的Windows特定头文件和使用GNU工具集导入库的集合，允许你在GNU/Linux和Windows平台生成本地的Windows程序而不需要第三方C运行时（C Runtime）库，简单来说MINGW提供两样东西，一样是编译器G++/GCC，一样是系统库，比如我们经常使用的iostream，stdio等头文件，在这一步我们相当于是要准备编译器和系统库两个东西。

* Mingw下载
    首先先到官网下载该工具，具体链接[mingw](http://www.mingw.org/)，下载mingw-get-setup.exe，根据默认值安装相应工具。（注意在安装过程中记住安装路径<可自定义>，后续要用）

* 环境变量的设置
    环境变量，可以简单理解为搜索路径，当我们在命令行调用某一条命令是，需要先检索有没有该条指令，而环境变量就是设置检索路径，比如当我们要调用G++时，首先需要在系统中检索有无该指令，当然这里的有无只是在当前检索路径下有没有，有时候我们明明有相应的命令，但是一直不能使用的原因就在于系统并不知道你对应的指令放置在哪里，所以，在这一步，就需要将上述MINGW安装路径添加到系统的环境变量当中，使相应工具生效。

    具体设置方式在win7中为“计算机-属性(右键)-高级系统设置-环境变量-path”，过段时间后在cmd窗口输入g++ -v，观察该工具是否生效（注意：有点路径添加是直接在当前路径的末尾添加，因此需要通过”;”进行区分不同路径，英文字母的分号，否则相应工具也无法检索到）。能够识别出版本号表示环境变量生效同时工具安装成功。

* CMAKE下载与安装
    同样，我们先要在官网[cmake](https://cmake.org/)下载CMAKE工具包进行安装，由于有相应的安装包，因此直接按照默认步骤进行安装，注意，在安装过程中将cmake的安装路径添加到环境变量中，具体原因不再做解释。安装成功之后同样在命令行中输入cmake –version查看是否安装成功。

## 2.2 CMAKE: makefiles编写语法
    需要明确几点，CMAKE是用来进行自动化编译的，在编译之前需要解决几项基础问题
1. CMAKE版本号
2. 工程名
3. 编译所要包含的路径（include和source）
4. 链接库
5. 输出文件名与输出位置

### 2.2.1 CMAKE的基础语法
1. 变量使用${}方式取值，但是在IF控制语句中是直接使用变量名；
2. 指令(参数 1 参数 2...)参数使用括弧括起，参数之间使用空格或分号分开）如下为一些指令的使用语法；
3. 指令是大小写无关的，参数和变量是大小写相关的。但，推荐你全部使用大写指令。

### 2.2.2 基本指令
* CMAKE_MINIMUM_REQUIRED(VERSION <min>[...<max>] [FATAL_ERROR])

    设置项目所需的cmake最低版本。如果运行的cmake版本低于所需的<min>版本，它将停止处理项目并报告错误。如果指定了可选的<max>版本，则该版本必须至少是<min>版本。如果运行的cmake版本早于<min>版本，则额外的…点将被视为版本组件分隔符，导致忽略…<max>部分。

    CMAKE_MINIMUM_REQUIRED()指令应该调用在CMakeLists.txt文件的最上面，如果存在指令PROJECT()，也要调用在此指令之前。在一个cmake项目中，每一个文件夹都应该有一个CMakeLists.txt文件，其中，在项目根目录中的CMakeLists.txt文件可被称为主CMakeLists.txt文件，而在此文件中，如果不加入此行指令，以指定cmake的最低版本需求，则会收到警告信息。
* PROJECT(projectname [CXX] [C] [Java])

    可以用这个指令定义工程名称，并可指定工程支持的语言，支持的语言列表是可以忽略的，默认情况表示支持所有语言。这个指令隐式的定义了两个 cmake 变量:<projectname>_BINARY_DIR以及<projectname>_SOURCE_DIR，如果采用的是内部编译，两个变量指的将是工程所在的路径，如果是外部编译，两者所指代的内容会有所不同。同时 cmake 系统也预定义了PROJECT_BINARY_DIR和 PROJECT_SOURCE_DIR变量，它们的值分别跟<projectname>_BINARY_DIR与 <projectname>_SOURCE_DIR一致。为了统一起见，建议以后直接使用PROJECT_BINARY_DIR，PROJECT_SOURCE_DIR，即使修改了工程名称，也不会影响这两个变量。如果使用了<projectname>_SOURCE_DIR，修改工程名称后，需要同时修改这些变量

* SET(VAR [VALUE] [CACHE TYPE DOCSTRING [FORCE]])

    SET 指令可以用来显式地构建一个自定义变量，其中VAR为变量名，VALUE为变量的值。此外，它还可以用于为已有变量赋予新值。

* ADD_SUBDIRECTORY(source_dir [binary_dir] [EXCLUDE_FROM_ALL])

    这个指令用于向当前工程添加存放源文件的子目录，并可以指定中间二进制和目标二进制存放的位置。EXCLUDE_FROM_ALL 参数的含义是将这个目录从编译过程中排除，比如，工程的 example，可能就需要工程构建完成后，再进入 example 目录单独进行构建(当然，你也可以通过定义依赖来解决此类问题)。

* AUX_SOURCE_DIRECTORY(dir VARIABLE)

    作用是发现一个目录下所有的源代码文件，并将文件路径列表存储在一个变量中，这个指令临时被用来自动构建源文件列表。因为目前 cmake 还不能自动发现新添加的源文件。比如：AUX_SOURCE_DIRECTORY(. SRC_LIST)，ADD_EXECUTABLE(main ${SRC_LIST})

* INCLUDE_DIRECTORIES([AFTER|BEFORE] [SYSTEM] dir1 dir2 ...)

    添加头文件路径。这条指令可以用来向工程添加多个特定的头文件路径，路径之间用空格分割，如果路径中包含了空格，可以使用双引号将它括起来，默认的行为是追加到当前的头文件搜索路径的后面，你可以通过两种方式来进行控制搜索路径添加的方式：

1.  CMAKE_INCLUDE_DIRECTORIES_BEFORE，通过 SET 这个 cmake 变量为 on，可以将添加的头文件搜索路径放在已有路径的前面。
2. 通过 AFTER 或者 BEFORE 参数，也可以控制是追加还是置前。

* TARGET_LINK_LIBRARIES(target library1 <debug | optimized> library2 ...)

    设置目标 target 需要链接的共享库和静态库。

# 三、工程实践

    此处进行一个简单的小程序测试，作用为返回最大最小值，其中main.cpp文件放在helloworld目录下，计算最大最小值的头文件和源文件分别放置之include和source文件夹下。对程序文件进行编译，会产生两类文件，一是可执行文件，二是库文件，其中含有main函数的将被编译成可执行文件，其他的则别编译成库文件。

    编译链接需要所有的源文件进行因此此处需要编写两个Cmakefiles文件，一个在根目录（main.cpp所在），用于将所有当前的文件编译同时将其他文件输出的二进制.o文件链接进可执行文件中，另一个这是在source文件中将所有的.cpp编译为.o文件，并放置在一个公有库当中用于根目录下的可执行文件进行链接。其层级关系如下：

---
>Helloworld

>>main.cpp

>>include

>>>mathCalculate.h

>>source

>>>mathCalculate.cpp

---

如下是代码清单

_代码清单1：main.cpp_

---
>#include <iostream>

>#include "mathCalculate.h"

>int main()

>{

>>>std::cout << "the max number is: " << ReturnMax(1,7) << std::endl;

>>>return 0;

>}
---

_代码清单2：mathCalculate.h_

---
>#ifndef _MATH_CALCULATE_H

>#define _MATH_CALCULATE_H

>

>int ReturnMax(int a, int b);

>int ReturnMin(int a, int b);

>#endif
---

_代码清单3：mathCalculate.cpp_

---
>#include "mathCalculate.h"

>int ReturnMax(int a, int b)

>{

>>>return (a > b) ? a : b;

>}

>
>int ReturnMin(int a, int b)

>{

>>>return (a < b) ? a : b;

>}
---

**用CMake构建C++项目的步骤如下：**

* 在项目根目录helloworld中创建文件 CMakeLists.txt 。文件内容如下：

_代码清单4：根目录helloworld中的CMakeLists.txt_

---
>cmake_minimum_required(VERSION 3.18)

>PROJECT(main)

>INCLUDE_DIRECTORIES(include)

>add_subdirectory(source)

>AUX_SOURCE_DIRECTORY(. DIR_SRCS)

>ADD_EXECUTABLE(test ${DIR_SRCS})

>TARGET_LINK_LIBRARIES(test Math)

>SET(EXECUTABLE_OUTPUT_PATH ${PROJECT_SOURCE_DIR}/build)

---

    其中第一行制定cmake的最低版本号，第二行表示当前工程的名称，第三行表示包含当前目录下的include目录为头文件搜索路径，第四行表示添加源文件子路径，第四行表示将当前目录的路径值存储在DIR_SRCS变量中，第五行这是将该路径的执行文件添加到执行列表当中，第六行这是将Math库链接到test当中，最后一行这是将可执行文件输出到当前目录下的build目录当中，也就是对应的可执行文件test.exe。（PS：ADD_EXECUTABLE和TARGET_LINK_LIBRARIES分别已经指定了输出文件的文件名为test，两者需要统一名称）

* 在子目录source创建文件CMakeLists.txt。文件内容如下：

_代码清单5：子目录source中的 CMakeLists.txt_

---
>AUX_SOURCE_DIRECTORY(. DIR_MAIN_SOURCE)

>ADD_LIBRARY (Math ${DIR_MAIN_SOURCE})
---

    该两行内容将当前目录的所有文件都加到链接库文件Math当中，便于后续可执行文件进行链接执行。

    完成上述文件的编写，接下来就是进行正式的编译链接操作，首先在当前文件夹中输入以下命令cmake -G "MinGW Makefiles"，生成makefiles文件，也就是根据Cmakefiles文件利用mingw32-make来生成makefile文件。

    接下来就是利用mingw32-make指令进行工程的编译与链接，最后运行可执行文件即可实现代码的运行。

    由于上述编译链接命令都是重复操作，可以通过编写脚本的形式实现命令批量化运行，脚本的后缀名为.bat，其具体内容为：


_代码清单6：自动化编译脚本_

---
>mkdir build

>cmake -G "MinGW Makefiles"

>mingw32-make

>cd build

>test.exe
---

    上述脚本实现功能为：首先是创建build目录，然后依次对执行编译链接命令，最后进入build目录运行test程序。

# 参考
1. [CMake：CMakeLists.txt文件的编写语法](https://blog.csdn.net/yiminghd2861/article/details/85413408?utm_medium=distribute.pc_relevant.none-task-blog-BlogCommendFromMachineLearnPai2-1.channel_param&depth_1-utm_source=distribute.pc_relevant.none-task-blog-BlogCommendFromMachineLearnPai2-1.channel_param)

2. [CMake 设置Target输出目录和后缀名](https://www.cnblogs.com/tangxin-blog/p/8283460.html)

3. [CMake 官网教程](https://cmake.org/cmake/help/v3.13/index.html)



