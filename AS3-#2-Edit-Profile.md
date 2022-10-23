**_**This should serve as development reference only. **_**

### Update Dashboard page

Lets update our dashboard page. Here we want to have a simple dropdown menu to edit profile. Here we have our `modelattribute` named `loggedinuser`: 

```html
<ul class="navbar-nav me-2 my-2 my-lg-0 navbar-nav-scroll" modelattribute="loggedinuser" style="--bs-scroll-height: 100px;">
                            <li class="nav-item dropdown">
                              <a class="nav-link dropdown-toggle" href="#" role="button" data-bs-toggle="dropdown" aria-expanded="false">
                                @<c:out value="${pageContext.request.remoteUser}" />
                              </a>
                              <ul class="dropdown-menu dropdown-menu-lg-end" >
                                <li><a class="dropdown-item" href="/profile?id=${loggedinuser.id}">Profile</a></li>
                                <li><hr class="dropdown-divider"></li>
                                <li><a class="dropdown-item" href="/settings">Settings</a></li>
                                <li><a class="dropdown-item" href="/dashboard">Dashboard</a></li>
                              </ul>
                            </li>
                    </ul>
```

Have a look into dropdown item. Eventually we will later pass the `loggedinuser` `id` into profile page (`profile.jsp`). Here our simple Bootstrap dropdown. 

![demo](https://i.postimg.cc/ry1Dkx6K/ezgif-com-gif-maker-7.gif)

### Update your Repository to add new method to retrieve user by username

Now we should have a new method named `findUserByUsername()` to return user's information (ID). 

```java
@Query("SELECT u FROM User u WHERE u.username :username")
	public User findUserByUsername(String username);
```

### Update your `UserService` class

Create a simple function to get user by username:

```java
public User getUserByUsername(String username) {
		return userRepository.findUserByUsername(username);
	}
```

### Update your controller ("/dashboard")

Have a look into our updated controller class.

```java
@GetMapping("/dashboard")
	public String getDashboardPage(Model model, @CurrentSecurityContext(expression = "authentication?.name") String username) {
		List<User> users = userService.retrieveAllUserProfile();
		model.addAttribute("users", users);
		
		//retrieve loggedinuser id
		User loggedInUser = userService.getUserByUsername(username);
		model.addAttribute("loggedinuser", loggedInUser);
		
		
		return "dashboard";
	}
```

Here we add a simple method to get loggedin user by its username. Here we use `@CurrentSecurityContext(expression = "authentication?.name")` to get current loggedin user. We then later pass the object to jsp dashboard page. Whenever user click `profile`, it shall go into profile page (`profile.jsp`) with specific id to edit profile. 

### Update Spring Security to allow profile page

```java
.antMatchers(HttpMethod.GET, "/profile").permitAll()
```

### Create your profile page 

Create a simple edit page: 

```html
<form class="form-group" action="/update-profile" method="post" modelAttribute="user">
      	<input type="hidden" name="${_csrf.parameterName}"
						value="${_csrf.token}" />
						
          <div class="mb-3">
            <label class="form-label">ID: </label>
            <input class="form-control" name="id" value="${user.id}" aria-label="Store ID" readonly="true" />
          </div>

          <div class="mb-3">
            <label class="form-label">*Username: </label>
            <input type="email" class="form-control" name="username" id="username" value="${user.username}" aria-label="username" required />
          </div>
  
          <div class="mb-3">
            <label class="form-label">*Email: </label>
            <input type="email" class="form-control" name="email" id="email" value="${user.email}" aria-label="email" required />
          </div>
  
          <div class="mb-3">
            <label class="form-label">*First Name: </label>
            <input class="form-control" name="firstname" id="firstname" value="${user.firstname}" aria-label="first name" required />
          </div>
  
          <div class="mb-3">
            <label class="form-label">*Last Name: </label>
            <input class="form-control" name="lastname" id="lastname" value="${user.lastname}" aria-label="last name" required />
          </div>
  
          <div class="mb-3">
            <label class="form-label">*Company: </label>
            <input class="form-control" name="company" id="company" value="${user.company}" aria-label="company" required />
          </div>

          <div class="mb-3">
            <label class="form-label">*City: </label>
            <input class="form-control" name="city" id="city" value="${user.city}" aria-label="country" required />
          </div>

          <div class="mb-3">
            <label class="form-label">*Country: </label>
            <input class="form-control" name="country" id="country" value="${user.country}" aria-label="country" required />
          </div>
          
          <div class="mb-3">
            <label class="form-label" for="customFile">Profile photo</label>
            <input type="file" name="img" class="form-control" id="customFile" value="" />
          </div>
          
          <div class="py-5">
            <a href="#" class="btn btn-danger">Cancel</a>
            <button type="submit" class="btn btn-success">Update</button>
          </div>
        </form>
```

### Update your Service Class to add new method to return user by id

```java
public User getUserById(Integer id) {
		return userRepository.findById(id).get();
	}
```

### Update your Controller class

```java
@Autowired
private UserRepository userRepository;

@PostMapping("/update-profile")
	public String profilePage(Model model, @ModelAttribute("user") User tmp) {
		User user = userService.getUserById(tmp.getId());

		// set all information (from jsp) to user object. 
		user.setFirstname(tmp.getFirstname());
		user.setLastname(tmp.getLastname());
		user.setCompany(tmp.getCompany());
		user.setCity(tmp.getCity());
		user.setCountry(tmp.getCountry());

                userRepository.saveUser(user);
		return "profile";
	}
```
