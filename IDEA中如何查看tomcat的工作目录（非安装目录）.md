# 首先要搞清楚tomcat两个环境变量的区别：CATALINA_BASE和CATALINA_HOME
### CATALINA_HOME指向安装目录，就是启动脚本bin所在的目录
### CATALINA_BASE则指向工作目录，就是程序部署所在的目录
在IDEA中默认是将程序部署在安装目录之外的临时目录的，并非在CATALINA_HOME的webapps目录下！
因此，需要通过启动日志找到工作目录，类似下面的日志：
```
信息 [main] org.apache.catalina.startup.VersionLoggerListener.log CATALINA_BASE:         /home/saga/.IntelliJIdea2019.3/system/tomcat/Tomcat_8_5_37_javaweb
```
进入CATALINA_BASE则可以看到当前程序编译后的部署结构。通常webapps文件夹是目标文件部署目录，work文件夹则是jsp编译目录。
如果找不到webapps目录，则可以进入CATALINA_BASE/conf/Catalina/localhost/xxx.xml配置文件中查看docBase属性所指向的就是webpapps目录。