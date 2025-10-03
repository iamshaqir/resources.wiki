# Difference between `@ControllerAdvice` and `@RestControllerAdvice` when to use them?

A key difference between **`@ControllerAdvice`** and **`@RestControllerAdvice`** in Spring is that `@RestControllerAdvice` implicitly includes `@ResponseBody` on its methods, making it suitable for REST APIs that return JSON or XML, whereas `@ControllerAdvice` does not and is better suited for controllers that return views.

**@ControllerAdvice**

The `@ControllerAdvice` annotation is a specialization of the `@Component` annotation, and its primary purpose is to provide a centralized exception-handling mechanism for controllers that return views. It allows you to consolidate shared exception handling, model attributes, and data binding methods across multiple controllers. When a method in a class annotated with `@ControllerAdvice` handles an exception, it returns a **`ModelAndView`** or a view name, which is then resolved by a view resolver. This is ideal for traditional Spring MVC applications where the server renders HTML pages.

**@RestControllerAdvice**

The `@RestControllerAdvice` annotation is a specialization of `@ControllerAdvice` and `@ResponseBody`. Its methods are implicitly annotated with `@ResponseBody`, which means that any value returned by these methods is automatically serialized into the response body, typically as **JSON** or **XML**. This makes `@RestControllerAdvice` perfectly suited for Spring **REST APIs** that don't return views but rather data. It centralizes exception handling for `@RestController` classes, ensuring a consistent error response format across the entire API.

**When to Use Them**

* **Use `@ControllerAdvice`** when you are developing a traditional web application that uses Spring MVC to serve **HTML pages**. For example, a web application where different controllers handle different parts of a website (e.g., a user profile page, a blog page) and an exception needs to redirect the user to a custom error page.

* **Use `@RestControllerAdvice`** when you are building a **RESTful API** that serves data. For example, an API that provides data for a mobile app or a single-page application (SPA). Here, when an exception occurs, you need to return a consistent JSON error message (e.g., containing an error code and a message) rather than an HTML page.
---
# Difference between declaring `@Transactional` on classlevel and Method level

The difference between declaring `@Transactional` on the class level and the method level in Spring primarily relates to **scope, precedence, and configuration inheritance**.

**1. Class Level `@Transactional`**

Declaring `@Transactional` on a class means the transactional behavior is applied to **all public methods** of that class.

* **Scope:** The transaction management logic (like starting, committing, or rolling back a transaction) wraps every public method call within the class.
* **Inheritance:** Any configuration properties set on the class-level annotation (e.g., `propagation`, `readOnly`, `timeout`) are **inherited by all public methods** unless overridden.
* **Limitation:** It does **not** apply to `private` or `protected` methods, as Spring's AOP proxy mechanism relies on method overriding (with CGLIB) or interface implementation (with JDK Dynamic Proxies), neither of which can intercept non-public methods.

**2. Method Level `@Transactional`**

Declaring `@Transactional` on a specific method applies the transactional behavior only to that method.

* **Precedence (Override):** If a class has a class-level `@Transactional` annotation, and a method within that class also has the annotation, the **method-level annotation takes precedence** and overrides the class-level settings for that specific method. This is the mechanism used for fine-tuning transactional behavior.
* **Granularity:** It allows you to selectively apply transactional behavior to critical methods while leaving utility methods non-transactional, which can improve performance.
* **Configuration:** You can set unique transaction attributes (e.g., `propagation = REQUIRES_NEW`) on a single method, entirely independent of the rest of the class.

**Summary of Differences**

| Feature | Class-Level `@Transactional` | Method-Level `@Transactional` |
| :--- | :--- | :--- |
| **Scope** | Applies to **all public methods** in the class. | Applies **only to the specific method**. |
| **Precedence** | Lower; is overridden by method-level annotation. | **Higher; overrides** class-level settings. |
| **Inheritance** | All public methods inherit its configuration. | Can be used to **override** inherited configuration. |
| **Use Case** | Ideal for classes where **all** business logic requires a transaction (e.g., a Repository layer). | Ideal for **fine-tuning** specific methods or when only a few methods require a transaction. |

---

# What happens if we add @Transcation at class level, how it propogates and how it behaves when we add it on a methods level?

Adding `@Transactional` at the class level applies the transactional behavior to **all public methods** of that class. This means every public method will execute within its own separate transaction. When a method is also annotated with `@Transactional`, its annotation **overrides** the class-level annotation for that specific method, allowing for more granular control.

**Class-Level `@Transactional`**

When you put `@Transactional` on a class, Spring creates a proxy for that class. Any public method invoked on this proxy will trigger a new transaction. The transaction will commit if the method completes without a runtime exception and will roll back if a runtime exception is thrown. Private methods, however, are not proxied, so they won't have transactional behavior.

```java
@Transactional
public class ServiceClass {

    public void methodA() {
        // This method will run in a transaction
    }

    public void methodB() {
        // This method will also run in its own transaction
    }
}
```

**Method-Level `@Transactional`**

Adding `@Transactional` to a specific method provides fine-grained control. It can be used to apply transactional behavior to only certain methods or to override the class-level configuration.

**Case 1: Method is in a Non-Transactional Class**

If the class isn't annotated with `@Transactional`, only the method with the annotation will run in a transaction.

```java
public class ServiceClass {

    public void methodA() {
        // No transaction
    }

    @Transactional
    public void methodB() {
        // This method will run in a transaction
    }
}
```

If both the class and a method are annotated, the method-level annotation takes precedence. This allows you to specify a different propagation, isolation level, or read-only status for that particular method.

```java
@Transactional
public class ServiceClass {

    public void methodA() {
        // This will run in a transaction (inherits from class)
    }

    @Transactional(readOnly = true)
    public void methodB() {
        // This will also run in a transaction, but with read-only properties
        // The method-level annotation overrides the class-level one
    }
}
```

**Transaction Propagation**

When a transactional method is called from within another transactional method, the `Propagation` attribute determines how the transaction context is managed.

  * **`REQUIRED` (Default)**: If there's an existing transaction, the method joins it. If not, a new one is created.
  * **`REQUIRES_NEW`**: A new, separate transaction is always created, and any existing transaction is suspended. This is a common way to ensure that a nested operation commits or rolls back independently.
  * **`NESTED`**: This creates a nested transaction. A rollback in the nested transaction can be isolated without affecting the outer transaction's rollback, but a rollback in the outer transaction will also roll back the nested one.

When `@Transactional` is on a method, it defines the propagation behavior for that specific method call. If a class-level transaction is already in progress, the method's propagation rules are followed. This gives developers the flexibility to control how transactions are propagated throughout their service layer.

---

# What exception @Transactional throws when it does not have a parent transaction ?

The specific exception that `@Transactional` throws when it doesn't have a parent transaction depends on the **propagation level** you've configured.

**The Default: `Propagation.REQUIRED`**

By default, `@Transactional` uses **`Propagation.REQUIRED`**. If a method with this propagation level is called and no transaction is currently active, Spring will simply **create a new transaction**. It will not throw an exception. This is the most common and forgiving propagation setting.

**Throwing an Exception: `Propagation.MANDATORY`**

If a method is annotated with `@Transactional(propagation = Propagation.MANDATORY)`, it **requires** an existing transaction to be active. If the method is called without an ongoing transaction, Spring will throw an **`IllegalTransactionStateException`**. This is used when you want to enforce that a certain piece of code must always run within a transactional context, often to ensure data consistency or integrity.

**Other Propagation Levels**

* **`Propagation.REQUIRES_NEW`**: This always creates a **new, independent transaction**. If a parent transaction exists, it is suspended for the duration of the new transaction. No exception is thrown if there is no parent transaction; a new one is simply created.
* **`Propagation.NESTED`**: This creates a **nested transaction** within the parent transaction using a savepoint. If there is no parent transaction, it behaves just like `Propagation.REQUIRED` and creates a new transaction. It does not throw an exception in this case.

---

# Will Transcation be specific to class or method only?

Transaction behavior in Spring, defined by `@Transactional`, is **specific to the method** that is called. While you can declare the annotation at the class level, this is simply a convenience mechanism that applies the transactional settings to **all public methods** within that class.

The actual transactional boundary (the point where the transaction starts and ends) is **always around the executed method**.

Here is a breakdown:

**Method-Level Granularity**

The core of Spring's transaction management is method-based. Spring's AOP (Aspect-Oriented Programming) proxy intercepts the method call.

1.  **Before Method Execution:** If a transaction is required, the proxy starts one.
2.  **During Method Execution:** The method executes, interacting with the database.
3.  **After Method Execution:** If the method returns normally, the proxy commits the transaction. If the method throws an unchecked exception (like `RuntimeException`), the proxy rolls back the transaction.

**Class-Level `@Transactional` is Just Inheritance**

When you place `@Transactional` on a class:

* It acts as a **template** for the configuration.
* The transactional attributes (e.g., `readOnly=true`, `propagation=REQUIRED`) are inherited by **all public methods** in that class.
* **Each public method call** still runs in its own transactional context based on those inherited settings. If you call three different public methods, three different transactions are typically started (depending on propagation rules).

**The Internal Method Call Pitfall**

This method-specific behavior is the reason for the common Spring pitfall: **internal method calls**.

If a non-transactional method `methodA()` inside the same class calls a transactional method `methodB()`, the transaction for `methodB()` will **not** be applied. This is because the proxy is invoked only when the method is called **externally** on the Spring-managed bean instance. When `methodA()` calls `methodB()`, it bypasses the proxy entirely, executing the original, non-proxied code.

# What happens If we have a singleton bean within a prototype bean, how this works in backend	?

When a **singleton bean** is injected into a **prototype bean** in Spring Boot, the singleton bean remains a singleton. Even though a new instance of the prototype bean is created for every request, they all receive a reference to the **same single instance** of the singleton bean.

**How It Works in the Backend**

1.  **Singleton Bean Creation:** During application startup, Spring's IoC container initializes all singleton beans. A **single instance** of the singleton bean is created and stored in the container's cache.

2.  **Prototype Bean Creation (and Injection):** The prototype bean, by definition, is not created at startup. Instead, a new instance is created every time it's requested from the container. When the first prototype bean is requested, Spring creates it and injects its dependencies. This is when the singleton bean's single instance is injected into the new prototype bean instance. 

3.  **Subsequent Prototype Bean Requests:** For every subsequent request for the prototype bean, a new instance is created. However, because the singleton bean's life is tied to the application context, Spring will inject the **same cached instance** of the singleton bean into each new prototype bean.

This behavior is expected and is often what's desired. It allows multiple, stateful prototype objects to share a single, stateless resource, such as a database connection object or a configuration service.

**Key Takeaway**

The injection happens **once** for each prototype bean instance upon its creation. The singleton bean's lifecycle is not affected by the prototype bean's lifecycle. All new prototype bean instances will share the same singleton dependency, ensuring resource efficiency. This is a crucial distinction to remember when designing your application's bean scopes.

---

# How to accept dynamic parameters while writing api request using springboot ?

To handle a variable number of parameters in a Spring Boot API request, you can use a few different approaches depending on where the parameters are located: query string, request body, or path.

**Query Parameters (key-value pairs)**

If your parameters are in the URL as a query string (e.g., `.../api?param1=value1&param2=value2`), the best way to handle a variable number is to use a `Map`. Spring will automatically bind all the query parameters to a `Map<String, String>`, where the keys are the parameter names and the values are their corresponding values.

Here's an example:

```java
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
import java.util.Map;

@RestController
public class DynamicParamController {

    @GetMapping("/search")
    public String searchWithDynamicParams(@RequestParam Map<String, String> allParams) {
        // You can now iterate through the map to access all the parameters.
        StringBuilder response = new StringBuilder("Received parameters: ");
        allParams.forEach((key, value) -> response.append(key).append("=").append(value).append(" "));
        return response.toString();
    }
}
```

A request like `/search?category=books&author=john+doe&year=2023` would be handled, and the `allParams` map would contain these three key-value pairs.

**Request Body (JSON or XML)**

For POST or PUT requests where the parameters are in the request body, you can create a flexible data structure like a `Map` or a custom class with fields that can be `null` or `Optional`. This is very common when dealing with semi-structured data.

```java
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RestController;
import java.util.Map;

@RestController
public class DynamicBodyController {

    @PostMapping("/processData")
    public String processDynamicData(@RequestBody Map<String, Object> data) {
        // The data map will contain all the key-value pairs from the JSON body.
        StringBuilder response = new StringBuilder("Received JSON data: ");
        data.forEach((key, value) -> response.append(key).append("=").append(value).append(" "));
        return response.toString();
    }
}
```

A client can send a JSON payload with any number of key-value pairs, and Spring will automatically parse it into the `data` map. For example, `{ "name": "Alice", "age": 30 }` or `{ "product": "laptop", "price": 1200, "inStock": true }`.

**Path Variables (URL segments)**

If the parameters are part of the URL path itself, and the number is not fixed, it becomes more complex and is generally not the recommended approach. Spring doesn't have a built-in mechanism to handle an arbitrary number of path variables. For this scenario, it is best to reconsider the API design and use query parameters instead. If you must use path segments, you could try to capture the remaining path as a single variable using a wildcard `*`, then manually parse it. However, this is more of a workaround.

Example (not recommended for API design):

```java
@GetMapping("/items/{**params}")
public String getItems(@PathVariable Map<String, String> params) {
    // This is not a standard approach and can be tricky.
    // The 'params' map will contain the key 'params' with the full path segment.
    return "Received path segments: " + params.get("params");
}
```

A request to `/items/electronics/laptops/macbook` would bind `electronics/laptops/macbook` as the value for the `params` key. You would then need to manually split this string to get the individual components.

---

# What happens if we create prototype bean within a bean which in singleton with respect to spring context ?

When you inject a **prototype** bean into a **singleton** bean, the prototype bean is only instantiated **once** during the creation of the singleton bean. This happens because Spring's dependency injection container resolves all dependencies for a singleton bean at the time of its creation, and since the singleton bean is created only once, its prototype dependency is also created only once. This goes against the core concept of a prototype bean, which should provide a new instance every time it's requested.

**How it Happens**

1.  **Singleton Creation**: The Spring container starts up and creates the singleton bean.
2.  **Dependency Injection**: The container finds the dependency on the prototype bean.
3.  **Prototype Instantiation**: It creates **one** instance of the prototype bean to inject into the singleton bean's field or constructor.
4.  **No More New Instances**: Since the singleton bean is now fully wired and will be used for all subsequent requests, its reference to the prototype bean is fixed. Every time the singleton bean's method is called, it will use the **same single instance** of the prototype bean.

**The Problem**

This behavior can lead to unexpected and incorrect application state. If the prototype bean holds state (e.g., a counter, a user-specific value), that state will be shared across all requests or uses of the singleton bean. This effectively makes the "prototype" bean behave like a singleton, which is a common source of bugs and thread-safety issues.

For example, if you have a `RequestScopedData` prototype bean and a `SessionManager` singleton bean, and you inject the `RequestScopedData` into the `SessionManager`, you won't get a new `RequestScopedData` for each web request. Instead, every request handled by that `SessionManager` will be using the same `RequestScopedData` instance, leading to data corruption and incorrect behavior.

**The Solution: The "Look-up Method" Pattern**

To get a new prototype bean instance every time, you can use a **look-up method**. This pattern allows the singleton bean to dynamically request a new instance of the prototype bean from the Spring container each time it's needed, rather than holding on to a single injected instance.

**1. Method Injection with `@Lookup`**

The most straightforward way to implement this is with the `@Lookup` annotation. You create an abstract or concrete method in your singleton bean that returns the prototype bean. Spring then overrides this method at runtime to provide a new instance every time it's called.

```java
@Component
@Scope("singleton")
public abstract class SingletonBean {

    @Lookup
    public abstract PrototypeBean createPrototypeBean();
    
    public void someMethod() {
        // A new instance is created and returned every time this method is called
        PrototypeBean newBean = createPrototypeBean();
        // Use the newBean instance
    }
}

@Component
@Scope("prototype")
public class PrototypeBean {
    // ...
}
```

**2. Programmatic Lookup**

Alternatively, you can manually look up the bean from the `ApplicationContext`. This is a more verbose approach but gives you full control. You would need to inject the `ApplicationContext` into your singleton bean and then call `getBean()` to get a new instance.

```java
@Component
@Scope("singleton")
public class SingletonBean implements ApplicationContextAware {

    private ApplicationContext applicationContext;

    @Override
    public void setApplicationContext(ApplicationContext applicationContext) throws BeansException {
        this.applicationContext = applicationContext;
    }
    
    public void someMethod() {
        // A new instance is created on each call
        PrototypeBean newBean = applicationContext.getBean(PrototypeBean.class);
        // Use the newBean instance
    }
}

@Component
@Scope("prototype")
public class PrototypeBean {
    // ...
}
```

Using one of these patterns ensures that the prototype bean's lifecycle is respected, providing a new instance on demand and preventing unexpected side effects in your application.