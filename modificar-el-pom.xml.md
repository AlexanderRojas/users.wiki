Ya se hizo algo en el pom.xml 

fue agregar la versión del compilador---

<properties>
    <maven.compiler.source>1.6</maven.compiler.source>
    <maven.compiler.target>1.6</maven.compiler.target>
  </properties>


agregar las dependencias.

selenium  --->  http://www.seleniumhq.org/download/maven.jsp

testNG -------->  http://testng.org/doc/maven.html

drivers web Boni García --> https://libraries.io/github/bonigarcia/webdrivermanager
 
<dependency>
        <groupId>org.seleniumhq.selenium</groupId>
        <artifactId>selenium-java</artifactId>
        <version>3.9.0</version>
</dependency> 
<dependency>
  <groupId>org.testng</groupId>
  <artifactId>testng</artifactId>
  <version>6.8</version>
  <scope>test</scope>
</dependency>
<dependency>
    <groupId>io.github.bonigarcia</groupId>
    <artifactId>webdrivermanager</artifactId>
    <version>1.4.0</version>
</dependency>