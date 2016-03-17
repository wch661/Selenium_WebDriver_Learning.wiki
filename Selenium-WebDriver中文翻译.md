#Selenium WebDriver中文翻译

原文来自《开源软件架构》（The Architecture of Open Source Applications）书中的 “[Selenium WebDriver](http://aosabook.org/en/selenium.html)”章节

    Selenium是一个浏览器自动化工具，通常用于写端到端的web应用测试。正如字面意思，浏览器自动化工具能够把对浏览器的操作自动化，因此可用于自动化重复的测试任务。这看上去好像是个能够轻易解决的问题，但是在后面我们将会发现，要让它成功的自动化，后台还做了很多工作。

    在描述Selenium的架构之前，先理解各种相关的项目是如何组合在一起的是有利的。从较高的层面上来看，Selenium是一套整合了三个工具的工具集。其一，Selenium IDE，是Firefox的一个扩展，支持用户记录和回放测试。记录/回放模式较为局限，对很多用户来说并不适用，所以需要工具集中的第二个工具，Selenium WebDriver，它提供了多种语言的API，可用于进行更多的操纵和标准软件开发实践的应用。其三，Selenium Grid，它支持Selenium API分布式的控制网状结构设备上的浏览器实体，并能够并行的运行测试任务。在项目中，三个工具简称“IDE”、“WebDriver”、“Grid”。本章将探讨Selenium WebDriver的架构。

    本章撰写于2010年末，Selenium 2.0版本还处于外部测试（Beta）时期。如果你是在这以后阅读了这本书，事情会有所进展，你会看到这里所描述的架构选择是如何展开的。如果你是在这之前阅读了这本书，恭喜你！你成功get了一个时光机，能给我些中奖的彩票号吗？