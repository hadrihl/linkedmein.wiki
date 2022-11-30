### Create an entity named 'Role'

```java
@Entity
@Table(name = "Role")
public class Role {

	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	private Integer id;
	
	private String name;

	@ManyToMany(mappedBy = "roles")
	private Set<User> users = new HashSet<>();

	public Integer getId() {
		return id;
	}
}
```

### Modify `User` entity by adding the following line

```java
@ManyToMany(cascade = CascadeType.ALL, fetch = FetchType.EAGER)
	@JoinTable(
			name = "users_roles",
			joinColumns = @JoinColumn(name = "user_id"),
			inverseJoinColumns = @JoinColumn(name = "role_id")
			)
	private Set<Role> roles = new HashSet<>();
```

### Create tables

```sql
create table `role` (
    id int not null auto_increment,
    name varchar(45) not null,
    primary key (id)
);

CREATE TABLE `users_roles` (
  `user_id` int(11) NOT NULL,
  `role_id` int(11) NOT NULL,
  KEY `user_fk_idx` (`user_id`),
  KEY `role_fk_idx` (`role_id`),
  CONSTRAINT `role_fk` FOREIGN KEY (`role_id`) REFERENCES `role` (`id`),
  CONSTRAINT `user_fk` FOREIGN KEY (`user_id`) REFERENCES `user` (`id`)
);
```

### Create a repository named `RoleRepository`

```
@Repository
public interface RoleRepository extends JpaRepository<Role, Integer> {
	
	@Query("SELECT r FROM Role r WHERE r.name = :name")
	public Role findRolebyName(String name);
}
```

### Create a simple unit tests to create and assign roles

```
	@Test
	public void test_create_user_roles() {
		Role role_admin = new Role("ADMIN");
		Role role_user = new Role("USER");
		
		roleRepository.saveAll(List.of(role_user, role_admin));
	}
	
	@Test
	public void test_add_roles_to_user() {
		User user_admin = userRepository.findUserByEmail("hadrihilmi@gmail.com");
		
		if(user_admin != null) {
			Role USER = roleRepository.getReferenceById(9);
			Role ADMIN = roleRepository.getReferenceById(10);
			
			user_admin.addRoles(ADMIN);
			user_admin.addRoles(USER);
			userRepository.save(user_admin);
		}
		
		Set<Role> roles = user_admin.getRoles();
		
		assertThat(roles.size()).isEqualTo(roleRepository.findAll().size());
	}
```

### Update `CustomUserDetails`

```java
	@Override
	public Collection<? extends GrantedAuthority> getAuthorities() {
		Set<Role> roles = user.getRoles();
		List<SimpleGrantedAuthority> authorities = new ArrayList<>();
		
		for(Role role : roles) {
			authorities.add(new SimpleGrantedAuthority(role.getName()));
		}
		
		return authorities;
	}
```

### Add simple link to allow only `ADMIN` account-type to see it

Add Security taglib dependency:

```xml
	@Override
	public Collection<? extends GrantedAuthority> getAuthorities() {
		Set<Role> roles = user.getRoles();
		List<SimpleGrantedAuthority> authorities = new ArrayList<>();
		
		for(Role role : roles) {
			authorities.add(new SimpleGrantedAuthority(role.getName()));
		}
		
		return authorities;
	}
```

Modify navbar component, by adding `Manage Users` link, and this link can be seen by account-type `ADMIN` only. So far the page is not exist yet (TBD). 

```html
<%@ taglib prefix="sec" uri="http://www.springframework.org/security/tags" %>
                                <sec:authorize access="hasAuthority('ADMIN')">
                                <li><a class="dropdown-item" href="/users">
                                	<i class="fa-solid fa-table-columns"></i>
                                	Manage Users</a>
                                </li>
                                </sec:authorize>
```

