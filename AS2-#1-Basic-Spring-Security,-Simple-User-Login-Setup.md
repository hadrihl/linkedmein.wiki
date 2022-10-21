**_This should serve as development reference only_**. This tutorial was made possible through the credits:

* https://www.codejava.net/frameworks/spring-boot/spring-boot-security-role-based-authorization-tutorial

* https://www.codejava.net/frameworks/spring-boot/user-registration-and-login-tutorial

* https://www.codejava.net/frameworks/spring-boot/email-verification-example

# Introduction to Spring Security

Spring Security is a highly customizable authentication, authorization and access-control framework for enterprise framework. It also protect against common attacks (DOS/DDOS, middle-man, etc)

## Include Spring Security Dependencies in `pom.xml`

Update your `pom.xml` with Spring Security. 

```xml
<dependency>
    		<groupId>org.springframework.boot</groupId>
    		<artifactId>spring-boot-starter-security</artifactId>
		</dependency>
```

## Hash your user password (during Registration)

Go to your controller and add the following code into your process registration method.

```java
	// process signup (register)
	@PostMapping("/process_signup")
	public String register(Model model, @ModelAttribute("user") User user) {
		
		BCryptPasswordEncoder passwordEncoder = new BCryptPasswordEncoder();
		String encodedPassword = passwordEncoder.encode(user.getPassword());
		user.setPassword(encodedPassword);
		
		userService.saveUser(user);
		
		return "signup";
	}
```

This BcryptPasswordEncoder uses string hashing function to hash the string. 

## Allow access to your registration page

Create a package for security (in my case `com.example.linkedmein.security`). Then create a simple `SecurityConfig.java` class. 

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
	
	@Bean
	public SecurityFilterChain configure(HttpSecurity http) throws Exception {
		
		http
			.authorizeHttpRequests()
				.antMatchers(HttpMethod.GET, "/").permitAll()
				.antMatchers(HttpMethod.GET, "/assets/**").permitAll()
				.antMatchers(HttpMethod.GET, "/about").permitAll()
				.antMatchers(HttpMethod.GET, "/contact").permitAll()
				.antMatchers(HttpMethod.GET, "/signup").permitAll()
				.antMatchers(HttpMethod.POST, "/process_signup").permitAll()
				.anyRequest().authenticated();

		
		return http.build();
	}
}

```

## Setup User Sign-in

### Create your login page

Here we build a simple login page.

```html
<!DOCTYPE html>
<%@ taglib prefix="spring" uri="http://www.springframework.org/tags"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Sign in</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.2.0/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-gH2yIJqKdNHPEq0n4Mqa/HGKIhSkIHeL5AyhkYV8i59U5AR6csBvApHHNl/vI1Bx" crossorigin="anonymous">
  </head>
  <body>
  
    <form class="mt-5" action="/login" method="post">
    	<input type="hidden" name="${_csrf.parameterName}"
						value="${_csrf.token}" />
						
        <div class="card" style="width: 20rem; margin: auto;">
            <div class="card-body text-center">
                <h1 class="mb-4">Sign in</h1>
                <div class="form-group mt-2">
                    <label for="email" class="visually-hidden">email</label>
                    <input type="email" name="email" class="form-control" placeholder="Email" required autofocus>
                </div>
                <div class="form-group mt-2">
                    <label for="password" class="visually-hidden">password</label>
                    <input type="password" name="password" class="form-control" placeholder="Password">
                </div>
                <div class="form-group mt-3 mb-4">
                    <label>
                        <input type="checkbox" id="remember-me"> Remember me
                    </lael>
                </div>
                <div class="form-group d-grid gap-2">
                    <button type="submit" class="btn btn-success w-100"> Sign in with Email</button>
                </div>
                
                <c:if test="${error_string != null}">
					<div class="alert alert-danger mt-3">
						${error_string}
					</div>
				</c:if>
				
                <footer class="mt-5 text-muted">&copy; 2022. <a href="/">OneStopGroceries</a> portal.<br/>
                    Made with <i class="fa-solid fa-heart"></i> in Penang.<br/>
                    <i class="fa-brands fa-github"></i>
                    <a href="https://github.com/hadrihl/onestopgroceries"> onestopgroceries</a>
                </footer>
            </div>
        </div>
    </form>

    <script src="https://kit.fontawesome.com/e19fcdf015.js" crossorigin="anonymous"></script>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.2.0/dist/js/bootstrap.bundle.min.js" integrity="sha384-A3rJD856KowSb7dwlZdYEkO39Gagi7vIsF0jrRAoQmDKKtQBHUuLZ9AsSv4jD4Xa" crossorigin="anonymous"></script>
  </body>
</html>
```

### Create your dashboard page

This is where we want user landing once sign-in process returns successful. In this navbar, we have current loggedin user and `logout` button. 

```html
    <nav class="navbar navbar-expand-sm navbar-light bg-light fixed-top">
        <div class="container">
            <span class="navbar-brand mt-1 h1">Linked<span class="text-primary">Me</span>In</span>

            <button type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav" class="navbar-toggler" 
            aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle Navigation"><span class="navbar-toggler-icon"></span></button>
    
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav">
                    <li class="nav-item active">
                        <a href="#" class="nav-link">Home</a>
                    </li>
                    <li class="nav-item active">
                        <a href="/about" class="nav-link">About</a>
                    </li>
                    <li class="nav-item active">
                      <a href="/contact" class="nav-link">Contact</a>
                    </li>
                    <li class="nav-item active">
                      <a href="#" class="nav-link">Find</a>
                    </li>
                </ul>
            </div>

            <button type="button" class="btn btn-outline-dark me-2" style="border: none;">
            	@<c:out value="${pageContext.request.remoteUser}" />
            </button>
            
            <form action="/logout" method="post">
            <input type="hidden" name="${_csrf.parameterName}"
						value="${_csrf.token}" />
            	<button type="submit" class="btn btn-danger">Logout</button>
	    </form>
        </div>

    </nav>
```

Looking at this code below, we can retrieve current loggedin user: 

```html
<button type="button" class="btn btn-outline-dark me-2" style="border: none;">
            	@<c:out value="${pageContext.request.remoteUser}" />
            </button>
```

and we can perform default logout. This will allow current loggedin user to logout from the system. 

```html
<form action="/logout" method="post">
            <input type="hidden" name="${_csrf.parameterName}"
						value="${_csrf.token}" />
            	<button type="submit" class="btn btn-danger">Logout</button>
	    </form>
```

### Create a custom UserDetails class to implement UserDetails

Spring Security requires an implemenation of `UserDetails` interface in order to know about the authenticated user information. So here we created `CustomUserDetails` class in your service package. 

```java
public class CustomUserDetails implements UserDetails {
	
	private User user;
	
	public CustomUserDetails(User user) {
		this.user = user;
	}

	@Override
	public Collection<? extends GrantedAuthority> getAuthorities() {
		return null;
	}

	@Override
	public String getPassword() {
		return user.getPassword();
	}

	@Override
	public String getUsername() {
		return user.getUsername();
	}

	@Override
	public boolean isAccountNonExpired() {
		return true;
	}

	@Override
	public boolean isAccountNonLocked() {
		return true;
	}

	@Override
	public boolean isCredentialsNonExpired() {
		return true;
	}

	@Override
	public boolean isEnabled() {
		return true;
	}
}
```

### Create an implementation of UserDetailsService class

Here we code an implementation of `UserDetailsService` interface defined by Spring Security. This class make use an instance of `UserRepository` interface in the load `loadUserByUsername` method which will be invoked by Spring Security when authenticating the users. 

```java
public class UserDetailsServiceImpl implements UserDetailsService {
	
	@Autowired
	private UserRepository userRepository;

	@Override
	public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
		User user = userRepository.getUserByEmail(username);
		
		if(user == null) {
			throw new UsernameNotFoundException("user not found.");
		}
		
		return new CustomUserDetails(user);
	}
}
```

### Configure Spring Security Authentication & Authorization

Create a package for security configuration (in my case `com.example.linkedmein.security`). Then create a `SecurityConfig.java` class.

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
	
	@Bean
	public UserDetailsService userDetailsService() {
		return new UserDetailsServiceImpl();
	}
	
	@Bean
	public BCryptPasswordEncoder passwordEncoder() {
		return new BCryptPasswordEncoder();
	}
	
	@Bean
	public DaoAuthenticationProvider authenticationProvider() {
		DaoAuthenticationProvider auth = new DaoAuthenticationProvider();
		
		auth.setUserDetailsService(userDetailsService());
		auth.setPasswordEncoder(passwordEncoder());
		
		return auth;
	}
	
	@Bean
	public SecurityFilterChain configure(HttpSecurity http) throws Exception {
		
		http
			.authorizeHttpRequests()
				.antMatchers(HttpMethod.GET, "/").permitAll()
				.antMatchers(HttpMethod.GET, "/assets/**").permitAll()
				.antMatchers(HttpMethod.GET, "/about").permitAll()
				.antMatchers(HttpMethod.GET, "/contact").permitAll()
				.antMatchers(HttpMethod.GET, "/signup").permitAll()
				.antMatchers(HttpMethod.POST, "/process_signup").permitAll()
                                .antMatchers(HttpMethod.POST, "/dashboard").permitAll()
				.anyRequest().authenticated()
				.and()
			.formLogin()
				.loginPage("/signin")
				.loginProcessingUrl("/login")
				.usernameParameter("email")
				.defaultSuccessUrl("/dashboard")
				.permitAll()
				.and()
			.logout()
				.invalidateHttpSession(true)
				.permitAll();
		
		return http.build();
	}

}
```
