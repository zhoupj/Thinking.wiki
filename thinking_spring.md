### Spring主要的价值    
    
* 解决企业级应用开发的复杂性，简化java开发    
    
### Spring 核心        
* AOP -把分散各处的功能剥离出来形成可重用组件       
* DI(IOC) -让相互协作的软件组件保持松散耦合       

### spring 框架图    

![spring](https://www.ibm.com/developerworks/cn/java/wa-spring1/spring_framework.gif)    

### Spring 学习总结    

#### bean装配    
* bean 注入，构造器注入，工厂方法创建（factory－method＝‘方法’）    
* 使用表达式装配 SpEL－－Spring Expression Language    
* p方式简化注入    
* 自动装配（autowiring）    
* 自动检测（autodiscovery）     
* 面向注解     
   （srping 默认禁用注解，需要开启。即在xml中增加配置：``<context:annotation-config/>``）   
* 基于java配置bean    
从xml到注解到java，spring一直在努力。    

#### 面向切面    

> 分布于应用中多处的功能称为横切关注点（cross-cutting concerns),将这些点（如日志、安全和事务管理）与业务逻辑分离是aop要做的事情    

* 继承和委托时代码重用的一种技能，切面也是一种代码重用的技能。
* 继承可能导致脆弱的对象体系，委托需要到处处理复杂的调用，而切面通过定义声明的方式来达到代码重用效果。    