If any error thrown related to MVC in spring config file, make sure mvc schema is defined in the beans tag. And it should match with version and its name.

`xmlns:mvc="http://www.springframework.org/schema/mvc"
http://www.springframework.org/schema/mvc 
   http://www.springframework.org/schema/mvc/spring-mvc-3.1.xsd`