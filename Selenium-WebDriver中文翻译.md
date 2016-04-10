#Selenium WebDriver中文翻译

原文来自《开源软件架构》（The Architecture of Open Source Applications）书中的 “[Selenium WebDriver](http://aosabook.org/en/selenium.html)”章节。

  Selenium是一个浏览器自动化工具，通常用于编写端到端的web应用测试脚本。正如字面意思，浏览器自动化工具能够自动化对浏览器的控制，因此可用于自动化重复的测试任务。这看上去好像是个能够轻易解决的问题，但是在后面我们将会发现，实现这个功能的背后，做了很多工作。

  在描述Selenium的架构之前，先理解各种相关的项目是如何组合在一起的是有很有帮助的。从较高的层面上来看，Selenium是一套整合了三个工具的工具集。其一，Selenium IDE，是Firefox的一个扩展，支持用户记录和回放测试脚本。但是记录/回放模式较为局限，对很多用户来说并不适用。所以需要第二个工具，Selenium WebDriver，它提供了多种语言的API，可用于进行更多的操纵和构建标准软件开发实践的应用。其三，Selenium Grid，它支持Selenium API控制分布于不同机器上的浏览器实体，并能够并行的运行测试任务。在这个项目中，三个工具简称“IDE”、“WebDriver”、“Grid”。本章将探讨Selenium WebDriver的架构。

  本章撰写于2010年末，Selenium2.0版本外部测试时期。如果你是在这以后阅读这本书，Selenium的架构会有所演进，你会看到本章所描述的架构的	选择是如何被展开。如果你是在这之前阅读这本书，恭喜你！你成功get了一个时光机。你能给我些彩票的中奖号码吗？

###发展历程
  Jason Huggins在2004年开启了Selenium项目，当时他正在ThoughtWorks公司为一个内部的Time and Expenses （T&E）系统工作，这个系统的编写大量的运用了Jacascript。虽然IE浏览器在当时是主流浏览器，ThoughtWorks还是用了多种可选择的浏览器（特别是Mozilla系列），并且当T&E软件不能在他们选择的浏览器上工作时会生成Bug报告。那个时期的开源测试工具，要么只能处理单个浏览器（特别是IE），要么只能处理模拟浏览器（比如HttpUnit）。一个商用工具许可证的花费差不多能花光一个内部小规模项目的有限预算，所以当时没有多少可用的测试工具可供选择。
  
  由于自动化的困境，测试工作通常都依赖于手动测试。当一个开发队伍非常小或者软件发布非常的频繁时，这种方法不具有可扩展性。另外，要求人们逐句执行一个本可以自动化运行的脚本是对人力资源的一种浪费。更直白的说，对于一个反复的枯燥的任务，人为处理较机器处理来说效率更低且错误更多。手工测试测试不是一个好的选择。
  
  幸运的是，所有有待进行测试的浏览器都支持Javascript。这解释了为什么Jason和他所在的小组选择了用Javascript来编写一个测试工具，鉴于Javascript是一个能够用于证明应用行为的语言。工具的完成是受到FIT的启发，FIT是一个基于表格的语法被架构在原始的Javascript之上，这种语法能够被编程经验不多的人所使用，它是一种类似于HTML文档的关键字驱动的语法。这个工具一开始叫做“Selenium”,但是后来改称为“Selenium Core”，并且基于Apache 2协议发布于2004年。
  
  Selenium的表格格式的结构类似于FIT中的Action Fixture。表格中每行分为三列。第一列给出了要执行的命令的名字，第二列通常包含一个元素标示符，第三列包含一个可选值。比如，以下就是如何将一个字符串“Selenium WebDriver”表示为以q命名的元素标示符：
  
  `type name=q Selenium WebDriver`
  
  由于Selenium是纯粹用Javascript写出来的，为了避免陷入与浏览器安全性策略、Javascript 沙盒（Sandbox）之间的冲突，它的初步设计需要开发者掌握内核和在同一台服务器上作为被测试应用的他们的测试任务，这件事对开发者来说不一定实际且合理。更糟糕的是，即使一个开发者的集成开发环境给他们提供了能够很快操纵代码和导航一个大型的代码库的能力，HTML也没有这样的工具。以上清晰地表明了，维护一个就算只是中型的测试套件都是一件困难又痛苦的事情。
  
  要解决上述困难还有其他未提到的一些问题，一个HTTP代理模式出世，这个代理模式让HTTP请求都能被Selenium截获。这种代理模式能够回避很多的“同主机源”策略的限制，这个策略使得一个浏览器不允许Javascript去调用除了当前页面已经被服务的服务器，而此代理模式减弱了这个策略的第一个缺陷。这种设计为编写Selenium这个与多种语言捆绑的工具开辟了新方法，他们其实只是需要能够向一个特定的URL发送HTTP请求。这个有线格式很多的效仿了Selenium Core的基于表格的语法，并且随着基于表格的语法演变成了被称作“Selenese”的语言。由于这种语言的绑定是在远端控制浏览器，所以这个工具也被称为“Selenium Remote Control”（Selenium远程控制）、或“Selenium RC”。
  
  当在开发Selenium时，ThoughtWorks公司里正酝酿着另一个浏览器自动化框架——Web Driver。WebDriver的源代码发布于2007年初。WebDriver是从一个希望从基本的测试工具中分割出端到端测试的项目工程中衍生出来的。通常，分割的实现是通过适配器模式的方法完成的。WebDriver产生于一贯在多个项目中运用这种方法训练出的洞察力，它最初只是HtmlUnit的包装纸。IE和Firefox浏览器在它发布之后迅速的支持了。
  
  在WebDriver发布时，它和Selenium RC之间有显著的差异，虽然它们都是在提供浏览器自动化API的软件领域内的应用。对于用户来说，这两者的显著区别在于Selenium RC的API是基于字典的，它的所有方法都暴露在一个单类中，然而WebDriver的API更加面向对象化。另外，WebDriver只支持Java语言，然而Selenium RC提供大范围可供选择的语言。还有一个重要的技术上的不同，Selenium Core（RC的基础）在本质上是一个Javascript应用，运行在浏览器安全沙盒内部。WebDriver试着去把自己和浏览器绑定在一起，回避浏览器的安全模式，此举显著地增加了框架本身开发工作的成本。
  
  在2009年8月，宣布了这两个项目合并的消息，Selenium WebDriver就是两者合并后的项目。在我写这篇文章时，Selenium WebDriver已经支持了Java、C#、Python、Ruby这些语言的绑定。它提供了Chrome、Firefox、IE、Opera还有Android和iPhone上的各种浏览器的支持。它的姐妹项目（与它不保存在同一个源代码仓库中，但是与主项目密切合作）提供了Perl语言的绑定，一个在BlackBerry浏览器上的实现，和用来在持续集合服务器上运行的无合适的显示的“无头”WebKit。原来Selenium RC所使用的机理仍然保持者，并且在原来WebDriver能够支持的浏览器范围上又增加了更多可支持浏览器。
  

###翻译参考文献
[1]卷1：第16章 Selenium WebDriver [http://www.ituring.com.cn/article/16152](http://www.ituring.com.cn/article/16152) 作者:NullPointer 