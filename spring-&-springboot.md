### Difference between `@ControllerAdvice` and `@RestControllerAdvice` when to use them?

A key difference between **`@ControllerAdvice`** and **`@RestControllerAdvice`** in Spring is that `@RestControllerAdvice` implicitly includes `@ResponseBody` on its methods, making it suitable for REST APIs that return JSON or XML, whereas `@ControllerAdvice` does not and is better suited for controllers that return views.

***

### **@ControllerAdvice**

The `@ControllerAdvice` annotation is a specialization of the `@Component` annotation, and its primary purpose is to provide a centralized exception-handling mechanism for controllers that return views. It allows you to consolidate shared exception handling, model attributes, and data binding methods across multiple controllers. When a method in a class annotated with `@ControllerAdvice` handles an exception, it returns a **`ModelAndView`** or a view name, which is then resolved by a view resolver. This is ideal for traditional Spring MVC applications where the server renders HTML pages.

### **@RestControllerAdvice**

The `@RestControllerAdvice` annotation is a specialization of `@ControllerAdvice` and `@ResponseBody`. Its methods are implicitly annotated with `@ResponseBody`, which means that any value returned by these methods is automatically serialized into the response body, typically as **JSON** or **XML**. This makes `@RestControllerAdvice` perfectly suited for Spring **REST APIs** that don't return views but rather data. It centralizes exception handling for `@RestController` classes, ensuring a consistent error response format across the entire API.

***

### **When to Use Them**

* **Use `@ControllerAdvice`** when you are developing a traditional web application that uses Spring MVC to serve **HTML pages**. For example, a web application where different controllers handle different parts of a website (e.g., a user profile page, a blog page) and an exception needs to redirect the user to a custom error page.

* **Use `@RestControllerAdvice`** when you are building a **RESTful API** that serves data. For example, an API that provides data for a mobile app or a single-page application (SPA). Here, when an exception occurs, you need to return a consistent JSON error message (e.g., containing an error code and a message) rather than an HTML page.

### Difference between declaring `@Transactional` on classlevel and Method level
