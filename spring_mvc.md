##spring mvc        

* 处理流程：   
![img0](http://image71.360doc.com/DownloadImg/2014/03/3109/40383600_1.JPG)    
![img](http://image71.360doc.com/DownloadImg/2014/03/3109/40383600_2.JPG)    

* 说明      

* 源码解读  [see](http://blog.csdn.net/luqin1988/article/details/9015477)   


## 思考       
 Servlet 是最原始的处理类，适用于和用户交互并返回web页面的场景，是java 服务器web性能的拓展应用。 servlet 可以支持各种协议但一般主要用于http（S）协议的处理。  Spring mvc 封装了Servlet，升级为框架，抽象出Model、View and Controller 层，基于开闭原则设计了大量的可扩展的实现方式。    