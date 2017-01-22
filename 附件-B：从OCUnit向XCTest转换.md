#附件 B：从OCUnit向XCTest转换

XCTest是Xcode 5提出的测试框架。一些较早的项目可能还在用OCUnit--上一代测试框架。将你的项目升级为使用XCTest的项目让你能够使用XCTest提供的新特征和功能。

##从OCUnit转换为XCTest

要将OCUnit转换为XCTest，需要经历一系列复杂的操作，包括升级包含测试类的源代码文件和修改项目设置。Xcode提供了一个迁移器，帮你实现这些改动。你可以在菜单Edit > Convert > To XCTest中找到。非常推荐你使用该迁移器来升级你的项目。

这个转换迁移器作用于当前计划中的对象。迁移器会检查选中的对象，并提出一系列关于源代码变动自动转换的建议。

>**注意**：建议你在执行迁移时转换项目中所有的测试对象。

要将一个项目从OCUnit升级为XCTest：

1. 在scheme菜单中选中一个构建测试对象的计划。
例如，在这个较早的workspace中有面向OS X和iOS的计算器项目,和基于OCUnit的测试。使用工具栏上的scheme editor菜单：

![](https://developer.apple.com/library/content/documentation/DeveloperTools/Conceptual/testing_with_xcode/Art/twx-OC2XC-1_2x.png)

在出现的菜单中，选中构建_Mac_Calc_ApplicationTests_对象的计划为激活计划。

![](https://developer.apple.com/library/content/documentation/DeveloperTools/Conceptual/testing_with_xcode/Art/twx-OC2XC-2_2x.png)

2. 选择Edit > Convert > To XCTest

![](https://developer.apple.com/library/content/documentation/DeveloperTools/Conceptual/testing_with_xcode/Art/twx-OC2XC-3_2x.png)

3. 点击Next前往下个表单。
4. 在新表单中选择要转换的测试对象。

![](https://developer.apple.com/library/content/documentation/DeveloperTools/Conceptual/testing_with_xcode/Art/twx-OC2XC-4_2x.png)

要看一个特定对象是否会在转换后使用XCTest构建，点击它的名字。

5. 点击Next按钮。
迁移助手会会显示一个文件合并（FileMerge）界面，供你逐文件评估源代码的变动。

![](https://developer.apple.com/library/content/documentation/DeveloperTools/Conceptual/testing_with_xcode/Art/twx-OC2XC-5_2x.png)

升级后的源代码文件显示在右边，原来的文件显示在左边。你可以浏览所有可能的改动，并放弃那些你觉得有问题的。

6. 当你认为所有改动都没有问题，点击Save按钮。
Xcode将把改动保存到文件中。

转换完成后，运行测试对象并检查输出以确保测试行为符合预期。如果出现问题，参阅_测试debug_一章以决定解决措施。

##手动从OCUnit转化为XCTest

OCUnit到XCTest的转换器对于一些项目可能不能成功转换。当它没能转换你的项目时（或你希望手动转换你的测试时），这样做。

1. 向项目中添加一个新的XCTest测试对象。
2. 向新测试对象中为你的测试类和方法添加实现文件。
3. 编辑你的测试类为_#import XCTest/XCTest.h_，在测试方法中使用XCTest断言。

用这种方法确保了项目设置被正确配置以用于XCTest测试对象。 若使用迁移器，当迁移完成后，运行测试对象并检查输出以确保测试行为符合预期。如果出现问题，参阅_测试debug_一章以决定解决措施。