# **关于 用Xcode做程序测试**

Xcode 给你提供了广泛的测试程序的能力。测试你的项目可以提高它的健壮性，减少bug，并让你的程序可以更快地发布或出售。通过良好测试的程序会按照预期运行，因而可以提高用户体验。测试还可以帮你避免做无用功，让你能更快更好地开发应用。测试还有助于多人合作的开发过程保持协调。

![](https://developer.apple.com/library/content/documentation/DeveloperTools/Conceptual/testing_with_xcode/Art/twx-intro-1_2x.png)

##概述

这篇文档中，你会学到如何使用测试功能
In this document you’ll learn how to use the testing features included in Xcode. The XCTest framework is automatically linked by all new test targets.

Quick Start. Beginning with Xcode 5 and the introduction of the XCTest framework, the process of configuring projects for testing has been streamlined and automated with the test navigator to ease bringing tests up and running.
Performance Measurement. Xcode 6 and later includes the ability to create tests that allow you to measure and track performance changes against a baseline.
UI Testing. Xcode 7 adds capabilities for writing tests that exercise an app’s UI. It includes the ability to record UI interactions into source code that you can transform into tests.
Continuous Integration and Xcode Server. Xcode tests can be executed using command-line scripts or configured to be executed by bots on a Mac running Xcode Server automatically.
Modernization. Xcode includes a migrator for converting projects that have OCUnit tests to have XCTest tests.

##阅前准备

你应熟悉应用设计和编程的相关概念

##参阅


See these session videos from WWDC for a good look at Xcode testing capabilities.

WWDC 2013: [Testing in Xcode 5 (409)](https://developer.apple.com/videos/wwdc/2013/?id=409)

WWDC 2014: [Testing in Xcode 6 (414)](https://developer.apple.com/videos/wwdc/2014/?id=414)

WWDC 2015: [UI Testing in Xcode 7 (406)](https://developer.apple.com/videos/wwdc/2015/?id=406)

WWDC 2015: [Continuous Integration and Code Coverage in Xcode 7 (410)](https://developer.apple.com/videos/play/wwdc2015/410/)