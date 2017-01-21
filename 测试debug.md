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

This breakpoint stops the test run when a test method posts a failure assertion. This gives you the opportunity to find the location where a problem exists quickly by stopping execution right after the point of failure in the test code. You can see in this view of the testAddition test method that the comparison string has been forced to assert a failure by setting the reference standard for comparison to the wrong string. The test failure breakpoint detected the failure assertion and stopped test execution at this point.

![](https://developer.apple.com/library/content/documentation/DeveloperTools/Conceptual/testing_with_xcode/Art/twx-dbgt-2_2x.png)

When a test run stops like this, you stop execution of the test. Then set a regular breakpoint before the assertion, run the test again (for convenience and time savings, you can use the Run button in the source editor gutter to run just this test), and carry on with debugging operations to fix the problem.

Using Project Menu Commands to Run Tests
Debugging test methods is a good time to remember the menu commands Project > Perform Action > Test Again and Project > Perform Action > Test. They provide a convenient way to rerun the last test method if you are editing code that is being fixed after a failure or to run the current test method you are working on. For details, see Using the Product Menu. Of course, you can always run tests by using the Run button in the test navigator or in the source editor gutter, whichever you find more convenient.

Assistant Editor Categories
Two specialized categories have been added to the assistant editor categories to work specifically with tests.

![](https://developer.apple.com/library/content/documentation/DeveloperTools/Conceptual/testing_with_xcode/Art/twx-dbgt-3_2x.png)

Test Callers category. If you’ve just fixed a method in your app that caused a test failure, you might want to check to see whether the method is called in any other tests and whether they continue to run successfully. With the method in question in the source editor, open the assistant editor and choose the Test Classes category from the menu. A pop-up menu will allow you to navigate to any test methods that call it so you can run them and be sure that no regressions have been created by your fix.
Test Classes category. This assistant editor category is similar to Test Callers but shows a list of classes which have test methods in them that refer to the class you are editing in the primary source editor. It’s a good way to identify opportunities for adding tests, for example, to new methods you haven’t yet incorporated into test methods that call them just yet.
Exception Breakpoints When Testing
Typically, an exception will stop test execution when caught by an exception breakpoint, so tests are normally run with exception breakpoints disabled in order that you locate inappropriately thrown breakpoints when they’re triggered. You enable exception breakpoints when you’re homing in a specific problem and want to stop tests to correct it.