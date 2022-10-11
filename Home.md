Welcome to the linkedmein wiki!


# Howto 101

## Pre-requisites

* Development IDE (Eclipse/Spring Tools)

* Frontend/backend tech pack (XAMPP)

* Git

## Setup Spring Boot Web Development Project

### 1. Generate project with Spring Initializr `start.spring.io`

Choose the following dependencies: 

* Spring Web

* Spring Boot DevTools

* MySQL Driver

* Spring Data JPA

### 2. Prepare project for Eclipse development environment

Unzip the project. Import as existing Maven project into Eclipse development environment.

### 3. Add persistance configuration on application.properties

Create your database accordingly. For example, the database schema here is `linkedmein`. Since im using XAMPP, i will create a database scheme named `linkedmein` through phpmyadmin page.  

Ensure that your username and password for database are correct. 

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/linkedmein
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

### 6. Configure Servlet Dispatcher on main program

Make sure your main program is prepared for SpringBootServletInitializer. Have a look into the code below and setup yours.

```java
@SpringBootApplication
public class Asgnmt1Application extends SpringBootServletInitializer {
	
	@Override
	protected SpringApplicationBuilder configure(SpringApplicationBuilder application) {
		return application.sources(Asgnmt1Application.class);
	}

	public static void main(String[] args) {
		SpringApplication.run(Asgnmt1Application.class, args);
	}
}
```

### 7. Create Controller package and a Controller Class for Routing setup

Createa a package for Controller. Then setup a simple controller. 

```java
@Controller
public class CommonController {
	
	// get homepage
	@GetMapping("/")
	public String getHomePage() {
		return "index";
	}
	
	// get about page
	@GetMapping("/about")
	public String getAboutPage() {
		return "about";
	}
	
	// get contact page
	@GetMapping("/contact")
	public String getContactPage() {
		return "contact";
	}
	
	// get signin page
	@GetMapping("/signin")
	public String getSignInPage() {
		return "signin";
	}
	
	// get signup page
	@GetMapping("/signup")
	public String getSignUpPage() {
		return "signup";
	}
	
	// get dashboard page
	@GetMapping("/dashboard")
	public String getDashboardPage() {
		return "dashboard";
	}
}
```

### 7. Update Dependencies on `pom.xml` (Tomcat)

```xml
<dependency>
    		<groupId>org.apache.tomcat.embed</groupId>
    		<artifactId>tomcat-embed-jasper</artifactId>
    		<version>9.0.44</version>
		</dependency>
		<dependency>
    		<groupId>javax.servlet</groupId>
    		<artifactId>jstl</artifactId>
    		<version>1.2</version>
		</dependency>
		<dependency>
    		<groupId>org.springframework.boot</groupId>
    		<artifactId>spring-boot-starter-security</artifactId>
		</dependency>
```


### 8. Run your Application

Simply right-click on your main program, then `Run As` > `2 Java Application`. 

![Run as Java App](https://i.postimg.cc/MTbXP4SK/ezgif-com-gif-maker.gif)

Test your running application through web browser. Now you can start fixing all the anchor links of your website. 


