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

The difference between declaring `@Transactional` on the class level and the method level in Spring primarily relates to **scope, precedence, and configuration inheritance**.

---

#### **1. Class Level `@Transactional`**

Declaring `@Transactional` on a class means the transactional behavior is applied to **all public methods** of that class.

* **Scope:** The transaction management logic (like starting, committing, or rolling back a transaction) wraps every public method call within the class.
* **Inheritance:** Any configuration properties set on the class-level annotation (e.g., `propagation`, `readOnly`, `timeout`) are **inherited by all public methods** unless overridden.
* **Limitation:** It does **not** apply to `private` or `protected` methods, as Spring's AOP proxy mechanism relies on method overriding (with CGLIB) or interface implementation (with JDK Dynamic Proxies), neither of which can intercept non-public methods.

#### **2. Method Level `@Transactional`**

Declaring `@Transactional` on a specific method applies the transactional behavior only to that method.

* **Precedence (Override):** If a class has a class-level `@Transactional` annotation, and a method within that class also has the annotation, the **method-level annotation takes precedence** and overrides the class-level settings for that specific method. This is the mechanism used for fine-tuning transactional behavior.
* **Granularity:** It allows you to selectively apply transactional behavior to critical methods while leaving utility methods non-transactional, which can improve performance.
* **Configuration:** You can set unique transaction attributes (e.g., `propagation = REQUIRES_NEW`) on a single method, entirely independent of the rest of the class.

---

#### **Summary of Differences**

| Feature | Class-Level `@Transactional` | Method-Level `@Transactional` |
| :--- | :--- | :--- |
| **Scope** | Applies to **all public methods** in the class. | Applies **only to the specific method**. |
| **Precedence** | Lower; is overridden by method-level annotation. | **Higher; overrides** class-level settings. |
| **Inheritance** | All public methods inherit its configuration. | Can be used to **override** inherited configuration. |
| **Use Case** | Ideal for classes where **all** business logic requires a transaction (e.g., a Repository layer). | Ideal for **fine-tuning** specific methods or when only a few methods require a transaction. |

### Will Transcation be specific to class or method only?

Transaction behavior in Spring, defined by `@Transactional`, is **specific to the method** that is called. While you can declare the annotation at the class level, this is simply a convenience mechanism that applies the transactional settings to **all public methods** within that class.

The actual transactional boundary (the point where the transaction starts and ends) is **always around the executed method**.

Here is a breakdown:

#### **Method-Level Granularity**

The core of Spring's transaction management is method-based. Spring's AOP (Aspect-Oriented Programming) proxy intercepts the method call.

1.  **Before Method Execution:** If a transaction is required, the proxy starts one.
2.  **During Method Execution:** The method executes, interacting with the database.
3.  **After Method Execution:** If the method returns normally, the proxy commits the transaction. If the method throws an unchecked exception (like `RuntimeException`), the proxy rolls back the transaction.

#### **Class-Level `@Transactional` is Just Inheritance**

When you place `@Transactional` on a class:

* It acts as a **template** for the configuration.
* The transactional attributes (e.g., `readOnly=true`, `propagation=REQUIRED`) are inherited by **all public methods** in that class.
* **Each public method call** still runs in its own transactional context based on those inherited settings. If you call three different public methods, three different transactions are typically started (depending on propagation rules).

#### **The Internal Method Call Pitfall**

This method-specific behavior is the reason for the common Spring pitfall: **internal method calls**.

If a non-transactional method `methodA()` inside the same class calls a transactional method `methodB()`, the transaction for `methodB()` will **not** be applied. This is because the proxy is invoked only when the method is called **externally** on the Spring-managed bean instance. When `methodA()` calls `methodB()`, it bypasses the proxy entirely, executing the original, non-proxied code.
