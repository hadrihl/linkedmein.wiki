**_This should serve as development reference only_**.

## Create an Entity class named `User.java`

Create an entity class named `User.java` and put in under new package named `com.example.linkedmein.entity`. This is just a simple user object for now, but later we will further expand. 

```java
@Entity
@Table(name = "user")
public class User {
	
	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	private Integer id;
	
	private String username;
	private String email;
	private String password;
	private String firstname;
	private String lastname;
	private String company;
	private String city;
	private String country;
	
	// ... generate Getters and Setters
}
```

## Create a table for user

```sql
create table `user` (
    id int not null auto_increment,
    username varchar(255) not null,
    email varchar(255) not null,
    password varchar(64) not null,
    firstname varchar(255),
    lastname varchar(255),
    company varchar(255),
    city varchar(100),
    country varchar(100),
    primary key (id)
);
```

## Create a Repository named `UserRepository.java`

Here I added a custom method to find user object by email. 

```java
@Repository
public interface UserRepository extends JpaRepository<User, Integer> {

	@Query("SELECT u FROM User u where u.email = :email")
	public User findUserByEmail(String email);
}
```

## Create a Service class named `UserService`

```java
@Service
@Transactional
public class UserService {

	@Autowired
	private UserRepository userRepository;
	
	// save, update user object
	public void saveUser(User user) {
		userRepository.save(user);
	}
}
```

## Create your registration page (`signup.jsp`)

Here i will just show form element which accept input to process the registration on web. The post method triggered is `/process_signup`. 

```html
<form class="mb-4" action="/process_signup" method="post" modelattribute="user">
<input type="hidden" name="${_csrf.parameterName}" value="${_csrf.token}" />
                <span class="navbar-brand mt-1 h1">Linked<span class="text-primary">Me</span>In</span>
                <h1 class="mb-4">Sign up</h1>
                <div class="form-group mt-2">
                    <label for="username" class="visually-hidden">username</label>
                    <input type="text" name="username" id="username" class="form-control" placeholder="Username" required autofocus>
                </div>
                <div class="form-group mt-2">
                    <label for="email" class="visually-hidden">email</label>
                    <input type="email" name="email" id="email" class="form-control" placeholder="Email" required>
                </div>
                <div class="form-group mt-2 mb-5">
                    <label for="password" class="visually-hidden">password</label>
                    <input type="password" name="password" id="password" class="form-control" placeholder="Password">
                </div>
                <div class="form-group d-grid gap-2">
                    <button class="btn btn-success w-100">Sign up with email</button>
                </div>
                <footer class="mt-5 text-muted">&copy; 2022. <a href="/">linkedMeIn</a> portal.<br/>
                    Made with <i class="fa-solid fa-heart"></i> in Penang.<br/>
                    <i class="fa-brands fa-github"></i>
                    <a href="https://github.com/hadrihl/linkedmein"> linkedmein</a>
                </footer>
            </form>
```

## Create/update your Controller class

```java
@Controller
public class CommonController {
	
	@Autowired
	private UserService userService;
        
        ...
        ... 

        // post method to process registration
	@PostMapping("/process_signup")
	public String registerUser(Model model, @ModelAttribute("user") User user) {
		userService.saveUser(user); // we dont have any checking if user exist for now, but later
		return "thank-you";
	}
```

## Run your App

Run your application. Try to perform signup (register) for a new user to create an account. If successful, you should be able to see new user created, and reflected on your database. 

![demo](https://i.postimg.cc/0Ng6LPdZ/ezgif-com-gif-maker-1.gif)


# Registration Confirmation/Verification with Email

//ToDo

Demo

![Demo](https://i.postimg.cc/C5KP7brc/ezgif-com-gif-maker-2.gif)