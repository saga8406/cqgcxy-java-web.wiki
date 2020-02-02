### jsp中的import属性等价于java类中的import关键字的作用
1. 导入单个java类
```
<%@ page import="java.util.Date" %>
```
2. 导入多个java类，用英文逗号分隔
```
<%@ page import="java.util.Date, java.io.File" %>
```
3. 导入同一个包下的多个类，用通配符代替
```
<%@ page import="java.util.*" %>
```
4. 同java类的语法规则一样，java.lang包下的类不需要单独导入即可使用