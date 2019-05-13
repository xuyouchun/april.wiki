**功能演示**

----

　　从一个Hello World开始：

{{/xuyouchun/myself/raw/master/img/april/0001.jpg}}

　　打印出Hello World的那一刻，实际上已经走过了很长的路，词法分析器，通用语法分析器，已经开发完成，语义分析器，中间代码生成器，解析执行器已见雏形，然后的就是逐渐扩充其语法。

----

　　通用分析器的模式匹配文法：

{{/xuyouchun/myself/raw/master/img/april/0002.jpg}}

　　这是一个C#表达式的文法表示，使用这种文法定义一种语言，通用语法分析器根据该文法匹配出代码的各个部分。

　　这种文法由几个简单的语法，?表示前面的内容可有可无，*表示可以重复0次或多次，+表示可以重复1次或多次，例如 name+ 表示name至少出现一次，整个C#的由近百条文法定义组成，文法之间可以相互嵌套。

　　通用语法分析器首先读入文法，先进行文法的优化，去掉冗余部分，在进行代码匹配的过程中动态生成自动机，这是一种图的结构，在匹配过程中需要处理的情况极多，防止分支蔓延，选择最佳匹配路径，处理死循环，还需要尽量是保证性能。

　　在Mac Air上进行单核性能测试，每秒能够达到匹配6万行代码的性能。实际上还可以进行多核并行处理，这个步骤的资源争抢甚微，几乎可以达到N倍的性能提升（N为核数）。

　　C#的完整代码定义：

　　https://github.com/xuyouchun/april/blob/master/modules/lang_cs/text.src

　　通用语法分析器源码地址：(代码量上万行)

　　https://github.com/xuyouchun/april/blob/master/modules/compile/__analyze_tree.h

　　https://github.com/xuyouchun/april/blob/master/modules/compile/analyze_tree.cpp

