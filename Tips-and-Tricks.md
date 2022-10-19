update your pom.xml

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