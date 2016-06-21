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


**Internationalization and Localization:**
- In order to that, we have to make all the hard coded string values in jsp files to <spring:message code="label.Student Name"/>. And put this label value in properties files which has specific language name in its file like <StudentMessages_en> for english and <StudentMessages_fr> for french. Include this properties configuration in spring-servlet.xml file. 

* Include two links - English and French at the top the jsp page.
* Register the intercepter with the name localChangeIntercepter in the spring's configuration file.
* Include an entry of cookieLocaleResolver bean in the spring configuration file.

-- When we include localChangeIntercepter in spring's configuration file it is mandatory to include cookieLocaleResolver bean in the spring configuration file.

**Handling Exception in Spring:**

1. We have to identify list of exception that might occurred.
2. @ExceptionHandler - in method level will handle the exception in controller class.
3. If we include specific jsp for each exception then the method which uses @ExceptionHandler annotation should return the jsp name.

`@ExceptionHandler(value=Exception.class)`

`	public String nullPointerExceptionHandler () {`

`		System.out.println("Null pointer exception occurred");`

`		return "NullPointerException";`

`	}`

4. @ExceptionHandler annotation only applicable in controller class. If we have more than one controller class which throw same exception, then we have to handle same exception in each controller class. To over come from that spring introduce annotation named @ControllerAdvice which can be given at class level. All the method which uses @ExceptionHandler can be put in to this class which will be applicable as global one. 
 
     - If same exception thrown from different controller class, this class (which has @ControllerAdvise at class level) will response with respective methods.

