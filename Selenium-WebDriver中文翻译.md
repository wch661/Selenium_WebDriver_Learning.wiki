#Selenium WebDriver中文翻译

原文来自《开源软件架构》（The Architecture of Open Source Applications）书中的 “[Selenium WebDriver](http://aosabook.org/en/selenium.html)”章节。

  Selenium是一个浏览器自动化工具，通常用于编写端到端的web应用测试脚本。正如字面意思，浏览器自动化工具能够自动化对浏览器的控制，因此可用于自动化重复的测试任务。这看上去好像是个能够轻易解决的问题，但是在后面我们将会发现，实现这个功能的背后，做了很多工作。

  在描述Selenium的架构之前，先理解各种相关的项目是如何组合在一起的是有很有帮助的。从较高的层面上来看，Selenium是一套整合了三个工具的工具集。其一，Selenium IDE，是Firefox的一个扩展，支持用户记录和回放测试脚本。但是记录/回放模式较为局限，对很多用户来说并不适用。所以需要第二个工具，Selenium WebDriver，它提供了多种语言的API，可用于进行更多的操纵和构建标准软件开发实践的应用。其三，Selenium Grid，它支持Selenium API控制分布于不同机器上的浏览器实体，并能够并行的运行测试任务。在这个项目中，三个工具简称“IDE”、“WebDriver”、“Grid”。本章将探讨Selenium WebDriver的架构。

  本章撰写于2010年末，Selenium2.0版本外部测试时期。如果你是在这以后阅读这本书，Selenium的架构会有所演进，你会看到本章所描述的架构的	选择是如何被展开。如果你是在这之前阅读这本书，恭喜你！你成功get了一个时光机。你能给我些彩票的中奖号码吗？

###16.1. 发展历程
  
  Jason Huggins在2004年开启了Selenium项目，当时他正在ThoughtWorks公司为一个内部的Time and Expenses （T&E）系统工作，这个系统的编写大量的运用了Jacascript。虽然IE浏览器在当时是主流浏览器，ThoughtWorks还是用了多种可选择的浏览器（特别是Mozilla系列），并且当T&E软件不能在他们选择的浏览器上工作时会生成Bug报告。那个时期的开源测试工具，要么只能处理单个浏览器（特别是IE），要么只能处理模拟浏览器（比如HttpUnit）。一个商用工具许可证的花费差不多能花光一个内部小规模项目的有限预算，所以当时没有多少可用的测试工具可供选择。
  
  由于自动化的困境，测试工作通常都依赖于手动测试。当一个开发队伍非常小或者软件发布非常的频繁时，这种方法不具有可扩展性。另外，要求人们逐句执行一个本可以自动化运行的脚本是对人力资源的一种浪费。更直白的说，对于一个反复的枯燥的任务，人为处理较机器处理来说效率更低且错误更多。手工测试测试不是一个好的选择。
  
  幸运的是，所有有待进行测试的浏览器都支持Javascript。这解释了为什么Jason和他所在的小组选择了用Javascript来编写一个测试工具，鉴于Javascript是一个能够用于证明应用行为的语言。工具的完成是受到FIT的启发，FIT是一个基于表格的语法被架构在原始的Javascript之上，这种语法能够被编程经验不多的人所使用，它是一种类似于HTML文档的关键字驱动的语法。这个工具一开始叫做“Selenium”,但是后来改称为“Selenium Core”，并且基于Apache 2协议发布于2004年。
  
  Selenium的表格格式的结构类似于FIT中的Action Fixture。表格中每行分为三列。第一列给出了要执行的命令的名字，第二列通常包含一个元素标示符，第三列包含一个可选值。比如，以下就是如何将一个字符串“Selenium WebDriver”表示为以q命名的元素标示符：
  
  `type name=q Selenium WebDriver`
  
  由于Selenium是纯粹用Javascript编写的，为了避免陷入与浏览器安全性策略、Javascript 沙盒（Sandbox）之间的冲突，它的最初设计要求开发者掌握Selenium Core和部署到同一台作为被测试应用的服务器上的测试脚本，这件事对开发人员来说不一定实际且合理。更糟糕的是，即使一个开发者的集成开发环境给他们提供了能够很快操纵代码和浏览一个大型的代码库的能力，对于HTML却没有相关的工具。以上清晰地表明了，维护一个就算只是中型的测试套件都是一件困难又痛苦的事情。
  
  要解决上述困难还有其他一些问题，一个HTTP代理模式出世，这个代理模式使得HTTP请求都能被Selenium截获。使用这个代理模式能够回避“同主机源”策略的诸多限制，例如一个浏览器不允许Javascript去调用除了当前页面所在的服务器以外的任何东西，而此代理模式环节了这个策略的首要弱点。这种设计为编写Selenium这个与多种语言捆绑的工具开辟了新方法：它们其实只需要能够发送HTTP请求到一个特定的URL。这个有线格式很多的效仿了Selenium Core基于表格的语法，并且随着基于表格的语法演变成了被称作“Selenese”的语言。由于这种语言绑定是在远端控制浏览器，所以该工具也被称为“Selenium Remote Control”（Selenium远程控制）或“Selenium RC”。
  
  当在开发Selenium时，ThoughtWorks公司里正酝酿着另一个浏览器自动化框架——WebDriver。WebDriver的初代源代码发布于2007年初。WebDriver是从一个希望从底层测试工具中分离出端到端测试的项目工程中衍生出来的。通常，这种分离手段是通过适配器（Adapter）模式完成的。WebDriver产生于在多个项目中不断运用这种方法的实践应用，在最初只是一个对HtmlUnit的封装。工具发布后迅速的支持了IE和Firefox浏览器。
  
  在WebDriver最初发布时，它和Selenium RC之间存在显著的差异，虽然它们都属于浏览器自动化API的软件领域内的应用。对于用户来说，这两者的显著区别在于Selenium RC提供基于字典的API，它的所有方法在一个类中都是透明的，然而WebDriver的API更加面向对象化。另外，WebDriver只支持Java语言，然而Selenium RC提供共犯的可供选择的语言。还有一个重要的技术上的差异：Selenium Core（RC的基础）在本质上是一个Javascript应用，运行在浏览器安全沙盒内部。WebDriver则试着去把自己绑定到浏览器绑中，以回避浏览器的安全模式，代价是显著增加了框架本身开发工作的成本。
  
  在2009年8月，两个项目宣布合并，Selenium WebDriver就是两者合并后的项目。在我写这篇文章时，Selenium WebDriver已经支持了包括Java、C#、Python、Ruby的语言绑定，提供了Chrome、Firefox、IE、Opera还有Android和iPhone上的各种浏览器的支持。它的关联项目，不保存在同一个源代码仓库中，但是与主项目密切合作，例如提供了Perl的语言绑定，在BlackBerry浏览器上的实现，和用来在持续集成的服务器上运行无法正常显示的测试集的“无头”WebKit。原来的Selenium RC所使用的机理仍然保持者，帮助在原来WebDriver不支持的浏览器上提供支持。
  
###16.2. 关于专业术语的题外话
  
  不幸的是，Selenium项目使用了很多的术语。回顾一下我们已经提到过的术语：
  
  * Selenium Core是原Selenium实现的核心部分，是一个用于控制浏览器的Javascript的脚本集。常简称为“Selenium”或是“Core”。
  
  * Selenium RC 是Selenium Core的语言绑定的名字，一般性的却又令人疑惑的简称为“Selenium”或是“RC”。这部分现在已经被Selenium WebDriver所替代，通过将RC的API改名为“Selenium 1.x API”。
  
  * Selenium WebDriver与RC的功能相似，且包含了原1.x的绑定件。1.x绑定件指的是语言绑定和个别浏览器控制代码的实现。一般把这部分简称为“WebDriver”，有时也称作Selenium 2. Doubtless，以后将简称为“Selenium”。

  精明的读者会注意到“Selenium”这个称号所指广泛。幸运的是，文章一般都会清楚的表明所指的是哪个Selenium。
  
  最后，还有个常用词，我只能用直白的介绍：“driver”是WebDriver的API中的一个特定的实现的名字。例如，Firefox driver，IE driver。
  

###翻译参考文献
[1] [卷1：第16章 Selenium WebDriver](http://www.ituring.com.cn/article/16152) 作者:[NullPointer](http://www.ituring.com.cn/users/56841)
 
[2] [开源应用架构之​Selenium WebDriver（上）](http://www.infoq.com/cn/news/2011/06/selenium-arch) 作者:[崔康](http://www.infoq.com/cn/author/%E5%B4%94%E5%BA%B7)