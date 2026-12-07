**GitHub Repo:** https://github.com/mahi-555/OpenBookLongCT-01

# Spring Boot Cognitive Skills Assessment

**Name:** Monira Akter Mahin | **ID:** IT-24017
**Department:** ICT, Mawlana Bhashani Science and Technology University

---

## Q1. Framework Basics (Main Class)

**Errors**
1. The class is missing `@SpringBootApplication`. Without it there is no auto-configuration and no component scanning, so Spring Boot does not know this is a Boot app. In a web project the context fails with `ApplicationContextException: Unable to start web server; missing ServletWebServerFactory bean`.
2. `SpringApplication` is not imported (`org.springframework.boot.SpringApplication`), and the annotation import is missing too, which is a compile error.
3. (Minor) `args` is not passed to `run`, so command-line arguments are ignored.

**Fix**
```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

---

## Q2. Annotation: Stereotypes

**Errors**
1. `OrderService` is annotated with `@Repository`. It is a business-logic class, so it should be `@Service`. (`@Repository` is for the persistence layer.)
2. `OrderRepository` has **no stereotype annotation**, so component scanning never registers it as a bean. Injecting it fails with `UnsatisfiedDependencyException` / `NoSuchBeanDefinitionException: No qualifying bean of type OrderRepository`.
3. (Better practice) Field injection with `@Autowired` is discouraged; use constructor injection.

**Fix**
```java
@Service
public class OrderService {
    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public List<Order> findAll() {
        return orderRepository.findAll();
    }
}

@Repository
public class OrderRepository {
    public List<Order> findAll() { return new ArrayList<>(); }
}
```

---

## Q3. Dependency Injection

**Runtime error:** `NullPointerException` (wrapped in `BeanCreationException` at startup).

**Why:** Spring first creates the object by calling the constructor and only **afterwards** injects `@Autowired` fields. When the constructor calls `gateway.init()`, `gateway` is still `null`.

**Fix 1: Constructor injection**
```java
@Service
public class PaymentService {
    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
        this.gateway.init();
    }
}
```

**Fix 2: Lifecycle callback**
```java
@Service
public class PaymentService {
    @Autowired
    private PaymentGateway gateway;

    @PostConstruct   // jakarta.annotation.PostConstruct
    public void init() {
        gateway.init();   // runs after injection is complete
    }
}
```

---

## Q4. Dependency Injection: Ambiguity

**Exception:** `NoUniqueBeanDefinitionException: No qualifying bean of type 'Notifier' available: expected single matching bean but found 2: emailNotifier, smsNotifier` (surfaces as `UnsatisfiedDependencyException` at startup).

**Cause:** Two beans implement `Notifier`, and the constructor asks for one `Notifier`, so Spring cannot decide which to inject.

**Fix 1: `@Primary`** on the default implementation
```java
@Component
@Primary
public class EmailNotifier implements Notifier { ... }
```

**Fix 2: `@Qualifier`** at the injection point
```java
@Service
public class AlertService {
    private final Notifier notifier;

    public AlertService(@Qualifier("smsNotifier") Notifier notifier) {
        this.notifier = notifier;
    }
}
```
(Alternative: inject `List<Notifier>` to use all of them.)

---

## Q5. IoC: Bean Configuration

**What violates IoC:** `ReportService` creates `new AppConfig().dataSource()` itself instead of letting the container supply the dependency.

**Problems**
- It **bypasses the container**: the object returned is not the Spring-managed singleton, so it gets no lifecycle management (init/destroy, connection pool shutdown), no proxying, and no post-processing.
- `@Configuration` classes are proxied by CGLIB so that `@Bean` methods return the same singleton. Calling `new AppConfig()` yourself gives an **un-proxied** instance, so every call creates a **new** `HikariDataSource` (multiple connection pools, resource leaks).
- It hard-codes the dependency, which makes testing and swapping implementations hard.

**Fix:** declare the bean once and inject it.
```java
@Configuration
public class AppConfig {
    @Bean
    public DataSource dataSource() {
        HikariDataSource ds = new HikariDataSource();
        ds.setJdbcUrl("jdbc:mysql://localhost:3306/mydb");
        ds.setUsername("user");
        ds.setPassword("pass");
        return ds;
    }
}

@Service
public class ReportService {
    private final DataSource ds;

    public ReportService(DataSource ds) {   // container injects the singleton
        this.ds = ds;
    }

    public void run() {
        // use ds
    }
}
```

---

## Q6. JPA: Entity Mapping

**Errors**
1. **Missing `@Id`** on `id`. JPA requires a primary key, otherwise: `No identifier specified for entity: Student`.
2. **Syntax error:** missing semicolon after `private String email`.
3. Missing `@GeneratedValue` for an auto-generated key (needed if the DB generates the ID).
4. Missing getters and setters (needed for access and for frameworks such as Jackson); also missing imports (`jakarta.persistence.*`; `javax.persistence.*` on older Spring Boot 2).
5. (Optional) `@Table(name = "students")` to control the table name.

**Fix**
```java
import jakarta.persistence.*;

@Entity
@Table(name = "students")
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Column(name = "email")
    private String email;

    public Student() {}

    // getters and setters
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

---

## Q7. JPA: Repository

**Errors**
1. `StudentRepository` is declared as a **class** and uses `extends`. Spring Data repositories must be **interfaces**.
2. `JpaRepository<Student>` is missing the second generic parameter (ID type): it needs `JpaRepository<Student, Long>`.
3. `findByNameAndAge(String name)` has one parameter, but the method name references **two** properties (`name` and `age`). Spring Data fails with `IllegalStateException: Method ... expects at least 2 arguments`. (`Student` also needs an `age` property.)
4. `@Repository` is unnecessary on a Spring Data interface (it is detected automatically).

**Fix**
```java
public interface StudentRepository extends JpaRepository<Student, Long> {
    List<Student> findByNameAndAge(String name, Integer age);
}
```

---

## Q8. JDBC

**Problems**
1. **Security: SQL injection.** The city is concatenated into the SQL string. Input like `' OR '1'='1` returns all rows (or worse). Use a `PreparedStatement` with a `?` parameter.
2. **Resource leak.** `Connection`, `Statement` and `ResultSet` are never closed, which exhausts connections. Use try-with-resources.

**Fix (plain JDBC)**
```java
public List<String> getNames(String city) throws SQLException {
    String sql = "SELECT name FROM users WHERE city = ?";
    List<String> names = new ArrayList<>();

    try (Connection conn = DriverManager.getConnection(url, user, pass);
         PreparedStatement ps = conn.prepareStatement(sql)) {

        ps.setString(1, city);
        try (ResultSet rs = ps.executeQuery()) {
            while (rs.next()) {
                names.add(rs.getString("name"));
            }
        }
    }
    return names;
}
```

**Fix (Spring `JdbcTemplate`)**: handles connections and cleanup automatically.
```java
public List<String> getNames(String city) {
    return jdbcTemplate.queryForList(
        "SELECT name FROM users WHERE city = ?", String.class, city);
}
```

---

## Q9. REST API: Controller

**Errors**
1. `@Controller` instead of `@RestController`. Return values are treated as **view names** (and Spring tries to resolve a template called e.g. `user`), not serialized to JSON. This causes a 404 / `TemplateInputException`. Use `@RestController` (or add `@ResponseBody`).
2. `getUser(Long id)` is missing `@PathVariable`. Without it, `id` is bound as a **query parameter** (`?id=5`), not from `/api/users/5`, so it is `null` and `findById(null)` throws `IllegalArgumentException`.
3. `create(User user)` is missing `@RequestBody`. Without it, Spring binds from form/query parameters, **ignores the JSON body**, and creates an empty `User`.
4. (Good practice) `POST` should return `201 Created`; use constructor injection.

**Fix**
```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public User create(@RequestBody User user) {
        return userService.save(user);
    }
}
```

---

## Q10. REST API: HTTP Semantics and Error Handling

**Problems**
1. **Optional handling:** `repo.findById(id).get()` throws `NoSuchElementException` when the product does not exist, giving a `500 Internal Server Error`. It should return `404 Not Found`.
2. **HTTP method / URI convention:** deleting with `POST /delete/{id}` puts the verb in the URI and uses the wrong method. Use `DELETE /api/products/{id}`.
3. **Response status codes / body:** `delete` always returns `200` with the plain string `"deleted"`, even if the id does not exist. It should return `204 No Content` on success and `404` if the product is missing.
4. (Good practice) Use constructor injection instead of field injection.

**Fix**
```java
@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductRepository repo;

    public ProductController(ProductRepository repo) {
        this.repo = repo;
    }

    @GetMapping("/{id}")
    public Product get(@PathVariable Long id) {
        return repo.findById(id)
                .orElseThrow(() -> new ResponseStatusException(
                        HttpStatus.NOT_FOUND, "Product not found: " + id));
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void delete(@PathVariable Long id) {
        if (!repo.existsById(id)) {
            throw new ResponseStatusException(
                    HttpStatus.NOT_FOUND, "Product not found: " + id);
        }
        repo.deleteById(id);
    }
}
```

For app-wide handling, a custom `ProductNotFoundException` plus a `@RestControllerAdvice` with `@ExceptionHandler` can return a consistent JSON error body.
