# Difference in feature as comparted to java7 and java 8 and latest java version ?

Java 8 introduced the most significant changes since Java 5, fundamentally shifting the language toward a more **functional programming** paradigm. Subsequent versions, particularly the latest LTS versions like **Java 17** and **Java 21**, have built upon this foundation with features that improve developer productivity, simplify complex tasks, and enhance performance.

**Java 7 vs. Java 8**

Java 7 was a solid but relatively minor update focused on incremental improvements. Java 8, however, was a major leap forward.

* **Lambda Expressions**: This is the most crucial change. Java 8 introduced lambda expressions (`->`) to enable functional programming, allowing you to treat a function as an argument and write more concise code for anonymous inner classes.
* **Stream API**: A powerful new API for processing collections of objects. The Stream API, which uses lambda expressions, allows for declarative and parallel data processing, making code for filtering, mapping, and reducing data much cleaner and more efficient.
* **New Date and Time API**: Replaced the problematic `java.util.Date` and `java.util.Calendar` classes with a modern, thread-safe, and immutable `java.time` package.
* **Default and Static Methods in Interfaces**: This feature allows you to add new methods to an interface without breaking existing implementations.
* **`Optional` Class**: A new container class designed to handle optional values, helping to prevent `NullPointerException`s.
* **Miscellaneous**: Other updates included the Nashorn JavaScript engine, parallel array sorting, and improvements to the Collections API.

**Java 8 vs. Latest Java Versions (e.g., Java 17 and Java 21)**

While Java 8 introduced the paradigm shift, later versions have focused on refining the language and introducing powerful new features in a more structured release cadence.

**Key Features of Java 17 (LTS)**

* **Sealed Classes**: Restricts which classes can extend or implement a sealed class or interface, providing more control over the class hierarchy.
* **Records**: A compact and transparent way to declare immutable data classes. Records automatically generate boilerplate code like `equals()`, `hashCode()`, and `toString()`. 
* **Pattern Matching for `instanceof`**: Simplifies casting by allowing you to combine a type check and a cast into a single expression.
* **Text Blocks**: A new way to declare multiline strings, making it easier to work with JSON, SQL, or HTML.

**Key Features of Java 21 (LTS)**

* **Virtual Threads**: A game-changer for concurrency, virtual threads are lightweight and cheap to create, allowing developers to write high-throughput concurrent applications using a simple thread-per-request style without the overhead of traditional platform threads. 
* **Record Patterns**: Enhances pattern matching by allowing you to "deconstruct" a record's components directly in a pattern, which can be combined with pattern matching for `switch` to simplify complex data processing.
* **Sequenced Collections**: Introduces new interfaces (`SequencedCollection`, `SequencedSet`, and `SequencedMap`) that provide a well-defined encounter order and uniform APIs for accessing the first and last elements.
* **Scoped Values**: Provides a safer and more performant alternative to `ThreadLocal` for sharing immutable data within a thread's scope.


# Why Hashtable does not accept null as key and value, but HashMap does?

* Hashtable is the older class and to successfully store and retrieve objects from a Hashtable, the objects used as `keys` must implement the `hashCode` method and the `equals` method. Since `null` isn't an object, you can't call `.equals()` or `.hashCode()` on it, so the Hashtable can't compute a hash to use it as a key.
* The main reason why `Hashtable` and `ConcurrentHashMap` do not allow null keys or values is because of the expectation that they are going to be used in a multi-threaded environment. For a minute, let's assume that null values are allowed. In this case the hashtable's "get" method has ambiguous behavior. It can return null if the key is not found in the map or it can return null if the key is found and its value is null. When a code expects null values, it usually checks if the key is present in the map so that it can know whether the key is not present or the key is present but value is null. Now this code breaks in a multi-threaded environment. Let's take a look at below code:

```java
if (map.contains(key)) {
    return map.get(key);
} else {
    throw new KeyNotFoundException;
}
```
In the above code, let's say thread t1 calls the contains method and finds the key and it assumes that key is present and is ready for returning the value whether it is null or not. Now before it calls map.get, another thread t2 removes that key from the map. Now t1 resumes and returns null. However as per the code, the correct answer for t1 is KeyNotFoundException because the key has been removed. But still it returns the null and thus the expected behavior is broken.

Now, for a regular HashMap, it is assumed, that it is going to get called by a single thread, hence there is no possibility of key getting removed in the middle of "contains" check and "get". So HashMap can tolerate null values. However for Hashtable and ConcurrentHashMap, the expectations are clear that multiple threads are going to act on the data. Hence they cannot afford to allow null values and give out incorrect answer. Same logic goes for keys. Now the counter argument can be - the contains and get steps could fail for non null values for Hashtables and ConcurrentHashMaps, because another thread can modify the map/table before the second step gets executed. That is correct, it can happen. But since Hashtables and ConcurrentHashMaps do not allow null keys and values, it is not necessary for them to implement contains and get check in the first place. They can directly get the value because they know that if the get method returns null, the only reason for that is the key is not present and not because the value could be null. The contains and get check is necessary only for HashMaps because they allow the null values and thus need to resolve the ambiguity about whether the key is not found or the value is null.

Perhaps they saw the need for a null key, and more importantly - null values, and added it in the HashMap implementation.