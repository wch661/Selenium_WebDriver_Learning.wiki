#Selenium WebDriver中文翻译

原文来自《开源软件架构》（The Architecture of Open Source Applications）书中的 “[Selenium WebDriver](http://aosabook.org/en/selenium.html)”章节。

  Selenium是一个浏览器自动化工具，通常用于编写端到端的web应用测试脚本。正如字面意思，浏览器自动化工具能够自动化对浏览器的控制，因此可用于自动化重复的测试任务。这看上去好像是个能够轻易解决的问题，但是在后面我们将会发现，实现这个功能的背后，做了很多工作。

  在描述Selenium的架构之前，先理解各种相关的项目是如何组合在一起的是有很有帮助的。从较高的层面上来看，Selenium是一套整合了三个工具的工具集。其一，Selenium IDE，是Firefox的一个扩展，支持用户记录和回放测试脚本。但是记录/回放模式较为局限，对很多用户来说并不适用。所以需要第二个工具，Selenium WebDriver，它提供了多种语言的API，可用于进行更多的操纵和构建标准软件开发实践的应用。其三，Selenium Grid，它支持Selenium API控制分布于不同机器上的浏览器实体，并能够并行的运行测试任务。在这个项目中，三个工具简称“IDE”、“WebDriver”、“Grid”。本章将探讨Selenium WebDriver的架构。

  本章撰写于2010年末，Selenium2.0版本外部测试时期。如果你是在这以后阅读这本书，Selenium的架构会有所演进，你会看到本章所描述的架构的	选择是如何被展开。如果你是在这之前阅读这本书，恭喜你！你成功get了一个时光机。你能给我些彩票的中奖号码吗？


###翻译参考文献
[1]卷1：第16章 Selenium WebDriver [http://www.ituring.com.cn/article/16152](http://www.ituring.com.cn/article/16152) 作者:NullPointer 