Welcome to the SpringMVC wiki!

@RequestParam - Which is used to read parameters comes with the request.

@ModelAttribute - Which is used to bind the datatype to model object. It will bind all kind of datatypes. That's the main advantage of Spring. We can also use this in method level.

BindingResult Interface -- provides error handling in default data binding provided by spring.

@InitBinder - It is used to customize the spring default data binding concept.

@Pattern(Uses regular expression), @Size(Max and Min size for fields), @Past(Used in date parameter) - All are used for form validation purpose.

**Steps to perform before handling request**
* Include Java class which extends HandlerIntercepterAdapter class and override its method called preHandle
* Write code to handle the request in preHandle method.
* Put an entry of this class in spring configuration file.
* preHandle override method returns boolean value. If it returns true, the application will process further. If it returns false then application will stop the request.
* postHandle method will be executed after completing request.
* afterCompilation method will be executed after handler return the view.
* We can also customize the intercepter for the specific url comes in the request.
`<mvc:interceptors>
	<mvc:interceptor>
		<mvc:mapping path="/admissionForm.html"/>
		<bean class="com.intercepter.DayOfWeekBasedIntercepter"></bean>
	</mvc:interceptor>
	</mvc:interceptors>`