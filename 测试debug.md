#测试debug

所有标准debug工具在执行测试时都可以使用。

##测试debug工作流

首先要确认的事情是：引起失败的问题是你测试代码里的bug还是正在执行的测试方法里的bug。测试失败可能意味着几种不同的问题--你的假设，对测试代码的要求，或是测试代码自身。--所以测试debug可以衍生出几种不同的工作流。但是你的测试方法通常相对较小，也较直白，所以可能最好先检查测试旨在达成什么目的，以及它是如何实现的。

这几个常见问题需要牢记：

+测试逻辑正确吗？实现正确吗？
最好检查误录入，和（你可能用作（测试方法用作比较的基础的）参考标准的）错误常量值。

+假设是什么？
比如，你可能在测试方法中使用了错误的数据类型，引发了你测试代码的范围错误。

+你是否使用了正确的断言来报告成功/失败状态？
比如，可能测试的条件需要_XTCAssertTrue_而不是_XCTAssertFalse_。这个错误有时很容易犯。

假定你的测试假设都是正确的，测试方法也正确实现了，那么问题就一定出在测试代码中。是时候定位并修复它了。

##测试专用debug工具

Xcode有一些专门为帮助你测试时定位和debug代码涉及的特殊工具。

###测试失败断点
breakpoint navigator中，点击添加按钮(+)并选择Add Test Failure Breakpoint，在开始测试运行之前设置一个特殊断点。

![](https://developer.apple.com/library/content/documentation/DeveloperTools/Conceptual/testing_with_xcode/Art/twx-dbgt-1_2x.png)

该断点在测试方法发布失败断言时终止测试继续运行。你可以借此机会在测试代码失败点后立刻停止执行，快速找到问题所在的位置。你可以在图中_testAddition_这个测试方法中看见，比较字符串被迫通过将比较的参考标准改为错误字符串来断言错误。测试失败断点检查到失败断言并在此处停止测试执行。
![](https://developer.apple.com/library/content/documentation/DeveloperTools/Conceptual/testing_with_xcode/Art/twx-dbgt-2_2x.png)
当一次测试像这样终止，你会停止测试的执行。在断言前设置一个普通的断点，再次运行测试（出于节省时间考虑，你可以使用源代码编辑器中的运行按钮来运行这个单个测试），然后继续debug操作。

###使用Project菜单命令运行测试
测试方法debug过程中你可以加深对菜单命令Project > Perform Action > Test Again 和Project > Perform Action > Test的记忆。它们提供了一个便捷途径，如果你在编辑错误后修复的代码，或是准备运行当前正在编写的测试方法，你可以用这个来重新运行上一个测试方法。具体用法请查阅[使用Product菜单](https://developer.apple.com/library/content/documentation/DeveloperTools/Conceptual/testing_with_xcode/chapters/05-running_tests.html#//apple_ref/doc/uid/TP40014132-CH5-SW8).当然，你随时可以使用test navigator中的运行按钮或源代码编辑器来运行测试。

###Assistant Editor Categories
为了测试需要，assistant editor categories添加了两个特殊的分类

![](https://developer.apple.com/library/content/documentation/DeveloperTools/Conceptual/testing_with_xcode/Art/twx-dbgt-3_2x.png)

+**Test Callers category** 如果你刚刚修复了应用中导致测试失败的方法，也许你会想确认其他测试是否调用了这个方法，以及这些测试是否可以成功运行。在源代码编辑器中显示有问题的方法，然后打开assistant editor并从菜单中选择Test Classes category。会有一个弹出菜单提供通往任何调用该方法测试方法的导航，这样你就可以运行它们并确保你的修改不会造成回归。

+**Test Classes category** 该分类与Test Callers category类似，但显示的是一列包含测试方法的类，指向你正在主源代码编辑器中编辑的类。	
这是一个很好的方法让你可以识别添加测试的机会，例如，向尚未被纳入测试方法的新方法中添加。

##测试中的异常断点
通常，一个异常被异常断点捕捉到时就会停止测试运行，所以测试运行时一般都会禁用异常断点，以便你在断点触发时可以定位被不恰当地抛出的异常。当你想定位一个特定问题并停止测试以纠正它时可以将异常断点启用。