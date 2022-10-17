### Create Unit Test - Create Roles

We can develop simple test class for persisting `role` objects:

```java
@DataJpaTest
@AutoConfigureTestDatabase(replace = Replace.NONE)
@Rollback(false)
public class UserRepositoryTest {
	
	@Autowired private RoleRepository repo;
	
	@Test
	public void testCreateRoles() {
		Role viewStore = new Role("VIEW_STORE");
		Role addStore = new Role("ADD_STORE");
		
		repo.saveAll(List.of(viewStore, addStore));
		
		List<Role> list = repo.findAll();
		assertThat(list.size()).isEqualTo(2);
	}
}
```

Run the `CreateRolesTest` method, now 2 new rows inserted to the roles table, named 'VIEW_STORE` and `ADD_STORE`. 

### Create Unit Test - Create User, Add Roles

To test add roles to users, create a simple class named `UserRepositoryTest` to test adding roles to user. This test below create a new `user`:

```java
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

This test add `role` to new user.

```java
        @Test
	public void testAddRoleToNewUser() {
		User user = new User();
		user.setEmail("hadrihl@example.com");
		user.setUsername("hadrihl");
		user.setPassword("password");
		
		// add a role "VIEW_STORE" to a new user
		Role role = roleRepo.getRoleById(1);
		user.setRoles(role);
		
		User savedUser = userRepo.save(user);
		
		assertThat(savedUser.getRoles().size()).isEqualTo(1);
	}
```

The test below add `roles` to existing user:

```java
        @Test
	public void testAddRoleToExistingUser() {
		// get 
		User user = userRepo.findById(1).get();
		
		// get roles (VIEW_STORE, ADD_STORE)
		Role view = roleRepo.getRoleById(1);
		Role add = roleRepo.getRoleById(2);
		
		// set roles
		user.setRoles(view);
		user.setRoles(add);
		
		User savedUser = userRepo.save(user);
		assertThat(savedUser.getRoles().size()).isEqualTo(2);
	}
```
