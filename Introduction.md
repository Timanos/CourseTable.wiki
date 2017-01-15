# **关于 用Xcode做程序测试**

Xcode 给你提供了广泛的测试程序的能力。测试你的项目可以提高它的健壮性，减少bug，并让你的程序可以更快地发布或出售。通过良好测试的程序会按照预期运行，因而可以提高用户体验。测试还可以帮你避免做无用功，让你能更快更好地开发应用。测试还有助于多人合作的开发过程保持协调。

![](https://developer.apple.com/library/content/documentation/DeveloperTools/Conceptual/testing_with_xcode/Art/twx-intro-1_2x.png)

##概述

这篇文档中，你会学到如何使用Xcode包含的测试功能。XCTest框架自动被所有新测试对象关联。

+ **快速开始** 从Xcode 5和XCTest框架被提出开始，项目为了测试的配置工作就在不断地通过测试导航被简化和自动化，以此减轻创建测试的麻烦。
+ **性能度量** Xcode 6和后续版本包含了允许你创建可以度量和追踪运行效率关于基准线变化的测试的能力。
+ **UI测试** Xcode 7添加了编写应用UI测试程序的功能，包括把UI的交互记录为可以用作测试的源代码的功能。
+ **持续的Xcode服务器** Xcode测试可以使用命令行脚本执行，也可以通过配置，在运行有Xcode服务器的Mac上由机器自动运行。
+ **更新** Xcode包含一个用来把使用OCUnit框架的项目变为使用为XCTest框架的迁移器。

##阅前准备

你应熟悉应用设计和编程的相关概念

##参阅

观看以下来自WWDC视频教程以更好地学习Xcode的测试功能

WWDC 2013: [Testing in Xcode 5 (409)](https://developer.apple.com/videos/wwdc/2013/?id=409)

WWDC 2014: [Testing in Xcode 6 (414)](https://developer.apple.com/videos/wwdc/2014/?id=414)

WWDC 2015: [UI Testing in Xcode 7 (406)](https://developer.apple.com/videos/wwdc/2015/?id=406)

WWDC 2015: [Continuous Integration and Code Coverage in Xcode 7 (410)](https://developer.apple.com/videos/play/wwdc2015/410/)