Welcome to the apiCheck wiki!
**what is api-check ?**

  if you add api-check in your project , then ,you can access to any method of any bean that was managed by spring. So you can check your method logic is correct or not before it work online.

**how to use api-check**

*  (struts2)

    add these code to file pom.xml

   ```
    <dependency>
      <groupId>cn.fireface.check</groupId>
      <artifactId>core</artifactId>
      <version>1.0-SNAPSHOT</version>
    </dependency>
```
*  is it okey? so easy?  yes ! it is so easy!!! then you can visit it。
*  
*  springboot
*  add these code to file pom.xml

   ```
    <dependency>
      <groupId>cn.fireface.check</groupId>
      <artifactId>core-springboot</artifactId>
      <version>1.0-SNAPSHOT</version>
    </dependency>
```
*  and everything is ok!!!

***if you want to limit the ip online , then you can create a property file "WEB-INF/api/check/config.properties" , and set property with name "api.check.pass.ip" and value is what the ip you want be access , if there is a lot of ip be accessed , you can set the value with ip list contact by "," .***

***if you don't set any ip in the propery file , apiCheck can be accessd by any ip.***

***how to  visit apiCheck?***
web_url_domain/check/index.html
eg:crm.shop.jd.com/check/index.html
