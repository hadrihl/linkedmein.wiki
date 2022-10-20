## Issue with Maven surefire plugin

If you received error about `maven-surefire-plugin`, update your `pom.xml` with the following dependencies:

```xml
<dependency>
        	<groupId>org.junit.jupiter</groupId>
        	<artifactId>junit-jupiter-engine</artifactId>
        	<version>5.5.2</version>
</dependency>

<plugins>
<plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-surefire-plugin</artifactId>
            <version>2.22.2</version>
            <dependencies>
                	<dependency>
                    	<groupId>org.junit.jupiter</groupId>
                    	<artifactId>junit-jupiter-engine</artifactId>
                    	<version>5.5.2</version>
                	</dependency>
            </dependencies>
</plugin>
</plugins>
```

## How can we know if user still logged in or logged out?

Use the following code in your JSP page:

```html
<c:if test="${not empty pageContext.request.remoteUser}">
    					<p>You're still logged in.</p>
					</c:if>
					
					<c:if test="${empty pageContext.request.remoteUser}">
    					<p>You're not logged in!</p>
					</c:if>
```

If user is not logged in, show your login button. If user is still logged in, show user's `@username` and logout button. 