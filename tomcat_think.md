### tomcat 处理框架结构     

![img](http://p.blog.csdn.net/images/p_blog_csdn_net/cutesource/EntryImages/20091214/coreClass.jpg)      


Catalina：与开始/关闭shell脚本交互的主类，因此如果要研究启动和关闭的过程，就从这个类开始看起。       
Server：是整个Tomcat组件的容器，包含一个或多个Service。       
Service：Service是包含Connector和Container的集合，Service用适当的Connector接收用户的请求，再发给相应的Container来处理。       
Connector：实现某一协议的连接器，如默认的有实现HTTP、HTTPS、AJP协议的。       
Container：可以理解为处理某类型请求的容器，处理的方式一般为把处理请求的处理器包装为Valve对象，并按一定顺序放入类型为Pipeline的管道里。Container有多种子类型：Engine、Host、Context和Wrapper，这几种子类型Container依次包含，处理不同粒度的请求。另外Container里包含一些基础服务，如Loader、Manager和Realm。       
Engine：Engine包含Host和Context，接到请求后仍给相应的Host在相应的Context里处理。       
Host：就是我们所理解的虚拟主机。       
Context：就是我们所部属的具体Web应用的上下文，每个请求都在是相应的上下文里处理的。              
Wrapper：Wrapper是针对每个Servlet的Container，每个Servlet都有相应的Wrapper来管理。       
可以看出Server、Service、Connector、Container、Engine、Host、Context和Wrapper这些核心组件的作用范围是逐层递减，并逐层包含。       

* 下面就是些被Container所用的基础组件：       
Loader：是被Container用来载入各种所需的Class。        
Manager：是被Container用来管理Session池。
Realm：是用来处理安全里授权与认证。

### detail       

* 1.1 - Server       

A Server element representsthe entire Catalina servlet container. (Singleton)       
* 1.2 - Service           

A Service element representsthe combination of o­ne or more Connector components that share a single Engine       
Service是这样一个集合：它由一个或者多个Connector组成，以及一个Engine，负责处理所有Connector所获得的客户请求       
* 1.3 - Connector           

一个Connector将在某个指定端口上侦听客户请求，并将获得的请求交给Engine来处理，从Engine处获得回应并返回客户
TOMCAT有两个典型的Connector，一个直接侦听来自browser的http请求，一个侦听来自其它WebServer的请求
Coyote Http/1.1 Connector 在端口8080处侦听来自客户browser的http请求
Coyote JK2 Connector 在端口8009处侦听来自其它WebServer(Apache)的servlet/jsp代理请求     

* 1.4 - Engine       
         
The Engine element representsthe entire request processing machinery associated with a particular Service
It receives and processes all requests from o­ne or more Connectors
and returns the completed response to the Connector for ultimate transmissionback to the client
Engine下可以配置多个虚拟主机VirtualHost，每个虚拟主机都有一个域名
当Engine获得一个请求时，它把该请求匹配到某个Host上，然后把该请求交给该Host来处理
Engine有一个默认虚拟主机，当请求无法匹配到任何一个Host上的时候，将交给该默认Host来处理       
* 1.5 - Host      
      
代表一个Virtual Host，虚拟主机，每个虚拟主机和某个网络域名Domain Name相匹配
每个虚拟主机下都可以部署(deploy)一个或者多个Web App，每个Web App对应于一个Context，有一个Contextpath
当Host获得一个请求时，将把该请求匹配到某个Context上，然后把该请求交给该Context来处理
匹配的方法是“最长匹配”，所以一个path==""的Context将成为该Host的默认Context
所有无法和其它Context的路径名匹配的请求都将最终和该默认Context匹配       
* 1.6 - Context    
        
一个Context对应于一个Web Application，一个Web Application由一个或者多个Servlet组成
Context在创建的时候将根据配置文件$CATALINA_HOME/conf/web.xml和$WEBAPP_HOME/WEB-INF/web.xml载入Servlet类
当Context获得请求时，将在自己的映射表(mappingtable)中寻找相匹配的Servlet类
如果找到，则执行该类，获得请求的回应，并返回

##### Tomcat Server处理一个http请求的过程         
假设来自客户的请求为：         
http://localhost:8080/wsota/wsota_index.jsp          
1) 请求被发送到本机端口8080，被在那里侦听的CoyoteHTTP/1.1 Connector获得         
2) Connector把该请求交给它所在的Service的Engine来处理，并等待来自Engine的回应         
3) Engine获得请求localhost/wsota/wsota_index.jsp，匹配它所拥有的所有虚拟主机Host         
4) Engine匹配到名为localhost的Host（即使匹配不到也把请求交给该Host处理，因为该Host被定义为该Engine的默认主机）         
5) localhost Host获得请求/wsota/wsota_index.jsp，匹配它所拥有的所有Context         
6) Host匹配到路径为/wsota的Context（如果匹配不到就把该请求交给路径名为""的Context去处理）         
7) path="/wsota"的Context获得请求/wsota_index.jsp，在它的mapping table中寻找对应的servlet         
8) Context匹配到URLPATTERN为*.jsp的servlet，对应于JspServlet类         
9) 构造HttpServletRequest对象和HttpServletResponse对象，作为参数调用JspServlet的doGet或doPost方法         
10)Context把执行完了之后的HttpServletResponse对象返回给Host         
11)Host把HttpServletResponse对象返回给Engine         
12)Engine把HttpServletResponse对象返回给Connector         
13)Connector把HttpServletResponse对象返回给客户browser         