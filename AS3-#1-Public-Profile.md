**_**This should serve as development reference only. **_**


## Retrieve User Profile Information in List (Bootstrap Table)

### Modify your dashboard page (JSP)

lets modify our dashboard page and work with simple Bootstrap table. Here we have our simple table: 

```html
<table class="table">
  <thead>
    <tr>
      <th scope="col">#</th>
      <th scope="col">Username</th>
      <th scope="col">Email</th>
      <th scope="col">Password</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">1</th>
      <td>Mark</td>
      <td>Otto</td>
      <td>@mdo</td>
    </tr>
  </tbody>
</table>
``` 

which looks like this: 

![simple table](https://i.postimg.cc/nrJBSNVV/Capture.png)

Lets simple handling to retrieve user's information. if user is empty, we will show information not found: 

```html
<c:if test="${empty users}">
        		<div class="container">
        			<h4 class="text-danger text-center"> No user Found. </h4>	
        		</div>
        	</c:if>
```

if information exists, we will retrieve it:

```html
<c:if test="${not empty users}">
<c:forEach var="user" items="${users}">

<!-- your table here --> 

</c:forEach>
</c:if>
```

This is final look on the code: 

```html
      	<table class="table">
  <thead>
    <tr>
      <th scope="col">#</th>
      <th scope="col">Username</th>
      <th scope="col">Email</th>
      <th scope="col">Password</th>
    </tr>
  </thead>
  <tbody>
    <c:if test="${not empty users}">
    <c:forEach var="user" items="${users}">
    <tr>
      <th scope="row">${user.id}</th>
      <td>${user.username}</td>
      <td>${user.email}</td>
      <td>${user.password}</td>
    </tr>
    </c:forEach>
    </c:if>
  </tbody>
</table>
```

Have a clear look at `<c:forEach>` section. This is where you want your loop to be with. For every iteration of user's information, you want to view it in table row. Currently, if you refresh, you should see `No user found` message. This is because we have not config our controller to retrieve user profile information. 

![user not found](https://i.postimg.cc/pTTzwKz4/Capture.png)

### Update your UserService class to Retrieve User Profile Information

Create a new method named `retrieveAllUserProfile()` to return user's information in your `UserService` class.

```java
@Service
@Transactional
public class UserService {

	@Autowired
	private UserRepository userRepository;
	
	public void saveUser(User user) {
		userRepository.save(user);
	}
	
	public void registerNewUser(User user) {
		BCryptPasswordEncoder passwordEncoder = new BCryptPasswordEncoder();
		String encodedPassword = passwordEncoder.encode(user.getPassword());
		user.setPassword(encodedPassword);
		
		userRepository.save(user);
	}
	 
        // return all user's information, but hey, we may want to retrieve all except password right?! think about it!
	public List<User> retrieveAllUserProfile() {
		return userRepository.findAll();
	}
}
```

### Update your Controller to retrieve User Information

Write a method to use `userService` class function (`retrieveAllUserProfile()`) to return user's information. 


```java
@GetMapping("/dashboard")
	public String getDashboardPage(Model model) {
		List<User> users = userService.retrieveAllUserProfile();
		model.addAttribute("users", users);
		
		return "dashboard";
	}
```

### Demo

![demo](https://i.postimg.cc/L6kxtKBs/ezgif-com-gif-maker-6.gif)

This is totally not a good solution where you retrieve all user's information (including salted/hashed password). I keep this task for [💯](https://emojipedia.org/hundred-points/) "atas" marks [😁](https://emojipedia.org/beaming-face-with-smiling-eyes/)

![lol](https://i.postimg.cc/qq35VN3c/ezgif-com-gif-maker-5.gif)

