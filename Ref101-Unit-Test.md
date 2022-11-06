### Pre-requisites

* Setup Maven on your machine. Make sure it works. 

* Type command `$ mvn surefire-report:report` on your terminal. This will generate report on your project `target > site > surefire-report.html`. 

* View and/or add your report.

### Add Reporting plugins in `pom.xml`

Make sure you put this section after `</build>` section. 

```xml
<reporting>
    	<plugins>
      		<plugin>
        		<groupId>org.apache.maven.plugins</groupId>
        		<artifactId>maven-surefire-report-plugin</artifactId>
        		<version>3.0.0-M7</version>
      		</plugin>
      		
      		<plugin>
      			<groupId>org.apache.maven.plugins</groupId>
    			<artifactId>maven-site-plugin</artifactId>
    			<version>4.0.0-M3</version>
      		</plugin>
      		<plugin>
            	<groupId>org.apache.maven.plugins</groupId>
            	<artifactId>maven-jxr-plugin</artifactId>
            	<version>3.3.0</version>
        	</plugin>
    	</plugins>
  	</reporting>
```

### Create Unit Test - Create User

Create a new unit test class named `UserRepositoryTest` in `src\test\java` project directory. 


Write this simple unit test. This test below create a new `user`:

```java
@DataJpaTest
@AutoConfigureTestDatabase(replace = Replace.NONE)
@Rollback(false)
public class UserRepositoryTest {
	
	@Autowired
	private UserRepository userRepo;
	
	@Autowired
	private TestEntityManager entityManager;
        @Test
	public void testCreateNewUser() {
		User admin = new User();
		admin.setEmail("adm@example.com");
		admin.setUsername("admin");
		admin.setPassword("password");
		
		User savedUser = userRepo.save(admin);
		User existUser = entityManager.find(User.class, savedUser.getId());
		
		assertThat(existUser.getEmail()).isEqualTo(savedUser.getEmail());
	}
```

This is another way to write unit test for repository. 

```java
@DataJpaTest
@AutoConfigureTestDatabase(replace = Replace.NONE)
@Rollback(false)
public class UserRepositoryTest {
	
	@Autowired
	private UserRepository repo;
	
	@Autowired
	private TestEntityManager entityManager;
	
	@Test
	public void testCreateNewUser() {
		User user = new User();
		user.setUsername("test-admin");
		user.setEmail("admin@example.com");
		user.setPassword("password");
		
		user = entityManager.persistAndFlush(user);
		
		assertThat(repo.findById(user.getId()).get()).isEqualTo(user);
	}
}
```

##@ Unit Test with Mockito

```xml
<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-core</artifactId>
    <version>4.6.1</version>
    <scope>test</scope>
</dependency>
```

