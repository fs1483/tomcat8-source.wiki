Welcome to the tomcat8-source wiki!
本项目是基于tomcat8.0.11版本构建的源码，引入了maven构建工具；可以运行，方便阅读源码和手写注释

在ContextConfig.java类中configureStart()方法中添加

webConfig();        
若运行main方法之后，访问页面，出现如下图所以错误，是由于启动org.apache.catalina.startup.Bootstrap的时候没有加载org.apache.jasper.servlet.JasperInitializer，从而无法编译JSP

添加如下初始化即可

context.addServletContainerInitializer(new JasperInitializer(), null);

IDEA 配置：
Main class:org.apache.catalina.startup.Bootstrap

VM options:
-Dcatalina.home=D:\project\source\apache-tomcat-8.0.11-src
-Dcatalina.base=D:\project\source\apache-tomcat-8.0.11-src
-Djava.endorsed.dirs=D:\project\source\apache-tomcat-8.0.11-src/endorsed
-Djava.io.tmpdir=D:\project\source\apache-tomcat-8.0.11-src/temp
-Djava.util.logging.manager=org.apache.juli.ClassLoaderLogManager
-Djava.util.logging.config.file=D:\project\source\apache-tomcat-8.0.11-src/conf/logging.properties

