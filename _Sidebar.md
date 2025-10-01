### Will Transcation be specific to class or method only?

Transaction behavior in Spring, defined by `@Transactional`, is **specific to the method** that is called. While you can declare the annotation at the class level, this is simply a convenience mechanism that applies the transactional settings to **all public methods** within that class.

The actual transactional boundary (the point where the transaction starts and ends) is **always around the executed method**.

Here is a breakdown:

### **Method-Level Granularity**

The core of Spring's transaction management is method-based. Spring's AOP (Aspect-Oriented Programming) proxy intercepts the method call.

1.  **Before Method Execution:** If a transaction is required, the proxy starts one.
2.  **During Method Execution:** The method executes, interacting with the database.
3.  **After Method Execution:** If the method returns normally, the proxy commits the transaction. If the method throws an unchecked exception (like `RuntimeException`), the proxy rolls back the transaction.

### **Class-Level `@Transactional` is Just Inheritance**

When you place `@Transactional` on a class:

* It acts as a **template** for the configuration.
* The transactional attributes (e.g., `readOnly=true`, `propagation=REQUIRED`) are inherited by **all public methods** in that class.
* **Each public method call** still runs in its own transactional context based on those inherited settings. If you call three different public methods, three different transactions are typically started (depending on propagation rules).

### **The Internal Method Call Pitfall**

This method-specific behavior is the reason for the common Spring pitfall: **internal method calls**.

If a non-transactional method `methodA()` inside the same class calls a transactional method `methodB()`, the transaction for `methodB()` will **not** be applied. This is because the proxy is invoked only when the method is called **externally** on the Spring-managed bean instance. When `methodA()` calls `methodB()`, it bypasses the proxy entirely, executing the original, non-proxied code.