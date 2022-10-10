Welcome to the linkedmein wiki!


# Howto 101

## Setup Spring Boot Web Development Project

### 1. Generate project with Spring Initializr

Choose the following dependencies: 

* Spring Web

* Spring Boot DevTools

* Thymeleaf

* MySQL Driver

* Spring Data JPA

### 2. Prepare project for Eclipse development environment

Unzip the project. Import as existing Maven project into Eclipse development environment.

### 3. Add persistance configuration on application.properties

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/springboot_login
spring.datasource.username=root
spring.datasource.password=mynewpass
spring.datasource.driver=com.mysql.cj.jdbc.Driver
spring.jpa.properties.hibernate.dialect = org.hibernate.dialect.MySQLInnoDBDialect

spring.jpa.hibernate.ddl-auto=update
spring.jpa.properties.hibernate.format_sql=true

spring.mvc.view.prefix: /WEB-INF/jsp/
spring.mvc.view.suffix: .jsp
```

### 4. Create homepage, store page, and add new store page

First of all, create a directories (`webapp`, `WEB-INF`, `jsp`) in main directory by following this project directory structure.

```
src > main > webapp > WEB-INF > jsp
```

Then copy all your frontend into the `jsp` (`webapp` > `WEB-INF` > `jsp`) directory. Rename your `.html` pages to `.jsp` pages. 

### 5. Add JSTL and Custom Tag Library

JSP pages work with JSTL tag library. Add the following lines after `<!doctype html>` but before opening of `<html>` each of `.jsp` page:

```html
<%@ taglib prefix="spring" uri="http://www.springframework.org/tags"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
``` 


