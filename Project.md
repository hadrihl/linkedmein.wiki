# Features Requirements and Specifications

* Send Messages to Each Other on the Portal
* Create Threads & Post Replies to a Thread
* Post Job Opportunities in the Portal

Administrator should be able to perform following functions in the portal
1. Administer user data.
2. Send bulk email inviting programmers to register on the community portal

P/S: _Following Functionality is part of Database Design & Will be enhanced as features as_
_required in the Capstone Project, Depending on time availability._

# Job Posting Advertisement Module

![proposed-uat-jobposting](https://i.postimg.cc/5tt3ctgV/Capture.png)

## UML Class Diagram

Project is still in development and it may changes. 

![uml-diagram](https://i.postimg.cc/FsnVQvf5/Job-Posting.jpg)

## Create table

```sql
create table `post` (
	id int(11) not null auto_increment,
    position varchar(255) not null,
    company varchar(255) not null, 
    city varchar(255) not null,
    country varchar(255) not null,
    salary varchar(255) not null,
    content longtext not null,
    created_on datetime,
    updated_on datetime,
    img varchar(255),
    status boolean,
    primary key (id)
);
```

## Post Job Opportunities in the Portal

User should be able to:

### view jobs posting.

![demo](https://i.postimg.cc/ZnSQxdD1/ezgif-com-gif-maker-14.gif)

### create new job posting.

![demo2](https://i.postimg.cc/VsqW266L/ezgif-com-gif-maker-16.gif)

### manage (edit/update/delete) job posting.

todo

## Tips and Tricks (T&T)

### 1. Tick multiple checkboxes to enable submit button

```html
<!-- checkboxes -->
<div class="form-check mt-5">
    <input class="form-check-input" type="checkbox" value="" id="checkbox1">
  	<label class="form-check-label" for="flexCheckDefault">
    	<small class="form-text text-muted">I hereby declare that the information provided is true and correct. I also understand that any 
    				willful dishonesty may render immediate removal of this job post and lawful consideration by LinkedMeIn Company.</small>
  	</label>
</div>
<div class="form-check">
    <input class="form-check-input" type="checkbox" value="" id="checkbox2">
  	<label class="form-check-label" for="flexCheckDefault">
    	<small class="form-text text-muted">I agree to the terms and conditions as set out by the user agreement and our terms of service.</small>
  	</label>
</div>

<!-- js to check checkboxes -->
<script>
    $('#submit').prop("disabled", true);
    	
    $(".form-check-input").on("change", function() {
    	verifyCheckboxes("checkbox1", "checkbox2");
    });
    	
    function verifyCheckboxes(element1, element2) {
    	var submitBtn = document.getElementById("submit");
    	var checkbox1 = document.getElementById("checkbox1");
    	var checkbox2 = document.getElementById("checkbox2");
    		
    	if(checkbox1.checked == true && checkbox2.checked == true) {
    		submitBtn.class = "submit";
    		submitBtn.removeAttribute("disabled");
    	} else {
    		submitBtn.class = "button:disabled";
    		submitBtn.setAttribute("disabled", "disabled");
    	}
    }
</script>
```

### 3. Print time on JSP

```html
<%@ page import="java.time.format.DateTimeFormatter" %>
Updated on: ${job.updatedOn.format( DateTimeFormatter.ofPattern("dd.MM.yyyy HH.mm"))} <-- need to show pretty time :(
```

# Build Spring Boot One-to-One Chat Application using Spring Boot and WebSocket

All inspiration and credit should go to the author [1]. 

[1] [https://medium.com/javarevisited/building-persistable-one-to-one-chat-application-using-spring-boot-and-websockets-303ba5d30bb0](https://medium.com/javarevisited/building-persistable-one-to-one-chat-application-using-spring-boot-and-websockets-303ba5d30bb0)

![proposed-uat-chat](https://i.postimg.cc/qRhxRZWD/Capture2.png)