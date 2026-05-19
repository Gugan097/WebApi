# .NET Core Web API – Question Bank
### Chapter: Dependency Injection in Web API | Pages: Principles of Dependency Injection · Service Lifetimes

---

# 1. DESCRIPTIVE TYPE (with Answers)

---

## 🟢 Easy Level

**Q1. What is Dependency Injection (DI)?**
**Answer:** Dependency Injection is a design pattern where a class receives its required dependencies from an external source rather than creating them itself. It promotes loose coupling, making code more flexible, maintainable, and testable.

---

**Q2. What is Constructor Injection?**
**Answer:** Constructor Injection is the most common form of DI where dependencies are passed to a class through its constructor parameters. It ensures a class has all its required dependencies from the moment it is created.

---

**Q3. What are the three service lifetimes supported by ASP.NET Core DI?**
**Answer:** ASP.NET Core supports Transient (created each time requested), Scoped (created once per HTTP request), and Singleton (created once for the entire application lifetime). Each lifetime is used for different types of services based on their state and resource usage.

---

**Q4. What is the purpose of the DI container in ASP.NET Core?**
**Answer:** The DI container (also called the IoC container) is responsible for creating, managing, and injecting service instances into classes that request them. Services are registered in the container in `Program.cs`, and the container automatically resolves dependencies when controllers or services are instantiated.

---

**Q5. Where are services registered in an ASP.NET Core Web API application?**
**Answer:** Services are registered in the `Program.cs` file using the `builder.Services` collection. Methods like `AddTransient`, `AddScoped`, and `AddSingleton` are used to register services with the appropriate lifetime.

---

**Q6. What is the difference between a service interface and its implementation in DI?**
**Answer:** The interface defines the contract (what a service can do), while the implementation contains the actual code logic. Registering by interface allows the DI container to swap implementations without changing the consuming class, improving flexibility and testability.

---

## 🟡 Medium Level

**Q7. Explain when to use Transient lifetime and give an example.**
**Answer:** Transient services are created every time they are requested from the DI container. They are best suited for lightweight, stateless services that are cheap to create and do not hold any data between operations. Common examples include email services, SMS services, and logging utilities. They are registered using `builder.Services.AddTransient<IEmailService, EmailService>()`. Since a new instance is created for each request, there is no risk of shared state issues.

---

**Q8. When should you use Scoped lifetime, and why is it ideal for Entity Framework DbContext?**
**Answer:** Scoped services are created once per HTTP request and shared across all components within that request. This makes them ideal for Entity Framework `DbContext` because each request needs a consistent database context to track changes and manage transactions. Using Scoped ensures the same `DbContext` instance is used throughout one request lifecycle. Repositories and Unit of Work patterns also benefit from Scoped lifetime. It is registered using `builder.Services.AddScoped<IProductRepository, ProductRepository>()`.

---

**Q9. What is Singleton lifetime and what types of services should use it?**
**Answer:** Singleton services are created only once when first requested and the same instance is reused for the entire lifetime of the application. They are best suited for services that are thread-safe, expensive to create, and do not hold request-specific state. Typical examples include caching services, configuration services, and in-memory lookup tables. It is registered using `builder.Services.AddSingleton<ICacheService, MemoryCacheService>()`. Since one instance is shared across all requests, thread safety must be ensured.

---

**Q10. Why is injecting a Scoped service into a Singleton service considered a mistake?**
**Answer:** A Singleton service lives for the entire application lifetime, while a Scoped service is designed to live only for the duration of a single HTTP request. When a Scoped service is injected into a Singleton, the Singleton captures the Scoped instance and holds it for the full application lifetime, which prevents it from being properly disposed after each request. This causes stale data, memory leaks, and unexpected behavior. ASP.NET Core detects this misconfiguration and throws a runtime exception to prevent it.

---

**Q11. What is the role of interfaces in Dependency Injection?**
**Answer:** Interfaces act as contracts that define what a service must do without specifying how it does it. By depending on interfaces rather than concrete classes, the consuming code remains loosely coupled and can work with any implementation that satisfies the contract. This enables easy swapping of implementations (e.g., `FakeEmailService` in development vs `SmtpEmailService` in production), greatly improves unit testability through mocking, and makes the application more modular and maintainable.

---

**Q12. What are the benefits of using Dependency Injection in a Web API application?**
**Answer:** Dependency Injection provides several key benefits in Web API development. It promotes loose coupling by ensuring classes do not create their own dependencies, making the codebase easier to change and maintain. It significantly improves testability by allowing mock implementations to be injected during unit testing. DI also centralises service configuration in one place (`Program.cs`), making lifetime management straightforward. It supports the Single Responsibility Principle by separating object creation from business logic, resulting in cleaner and more modular code.

---

## 🔴 Hard Level

**Q13. Explain the complete flow of how Constructor Injection works in ASP.NET Core from registration to usage.**
**Answer:** The flow begins at application startup in `Program.cs`, where services are registered with the DI container using `AddTransient`, `AddScoped`, or `AddSingleton`. When an HTTP request arrives, ASP.NET Core's routing selects the appropriate controller. Before the controller action executes, the DI container inspects the controller's constructor, identifies all required parameters (dependencies), resolves each dependency by looking up registered services, and creates the appropriate instances based on lifetime rules. These instances are injected into the constructor, making them available as private fields throughout the controller's lifetime. The controller then uses these dependencies in its action methods to perform business logic or data access. After the request completes, Scoped and Transient services are disposed, while Singleton services remain alive.

---

**Q14. Compare all three service lifetimes with real-world Web API scenarios, and describe what happens when the wrong lifetime is chosen.**
**Answer:** Transient is best for stateless, lightweight services like an `EmailService` — a new instance per request means no risk of state pollution, but overusing it for heavy services wastes memory. Scoped is ideal for `DbContext` and repositories — one instance per request ensures database change tracking works correctly within a transaction boundary; if registered as Singleton, the `DbContext` becomes thread-unsafe and stale across multiple requests. Singleton is appropriate for caching and configuration — a single shared instance is efficient; however, if a Singleton accidentally depends on a Scoped service, ASP.NET Core throws a `InvalidOperationException` at runtime because the container detects the lifetime mismatch. Choosing the wrong lifetime leads to bugs that are difficult to diagnose, including memory leaks, stale data, concurrency issues, and application crashes. Understanding lifetimes is therefore critical for building stable and performant APIs.

---

**Q15. What is the `IServiceScopeFactory` and when is it necessary in a Web API?**
**Answer:** `IServiceScopeFactory` is a factory interface used to manually create a dependency injection scope within long-lived services that would otherwise not have access to Scoped services. In ASP.NET Core, Singleton services cannot directly consume Scoped services because their lifetimes are incompatible — the Singleton outlives the scope. By injecting `IServiceScopeFactory` into a Singleton or a background service (like a hosted service), you can manually create a scope using `_scopeFactory.CreateScope()`, resolve Scoped services such as `DbContext` or repositories within that scope, use them, and then dispose the scope when done. This pattern is essential in background workers, message consumers, and scheduled tasks that run outside the HTTP request lifecycle. Without this approach, accessing a `DbContext` from a Singleton results in a runtime exception or unreliable data access.

---

**Q16. Explain the Factory Pattern registration in DI and when it should be preferred over standard registration.**
**Answer:** Factory Pattern registration allows you to provide a delegate function to the DI container that controls exactly how a service is constructed, instead of simply mapping an interface to a concrete type. It is registered using `services.AddScoped<IService>(provider => { ... return new ServiceImpl(...); })`. This approach is preferred in four key scenarios. First, when the service constructor requires runtime values (such as configuration keys or API credentials) that are not themselves registered services. Second, when service creation involves conditional logic — for example, choosing between two implementations based on environment or feature flags. Third, when multiple registered dependencies must be combined or transformed before being passed to a service. Fourth, when a service requires parameters from both the DI container and application configuration simultaneously. It gives the developer full control over object creation while still benefiting from lifetime management provided by the DI container.

---

---

# 2. MCQ – OPTIONS HORIZONTAL

---

## 🟢 Easy Level

**Q1. What does DI stand for in the context of ASP.NET Core?**

1) Direct Instantiation &nbsp;&nbsp;&nbsp; 2) Dependency Injection &nbsp;&nbsp;&nbsp; 3) Dynamic Interface &nbsp;&nbsp;&nbsp; 4) Data Integration

✅ **Answer: 2) Dependency Injection**

---

**Q2. Which method registers a Transient service in ASP.NET Core?**

1) `AddSingleton` &nbsp;&nbsp;&nbsp; 2) `AddScoped` &nbsp;&nbsp;&nbsp; 3) `AddTransient` &nbsp;&nbsp;&nbsp; 4) `AddService`

✅ **Answer: 3) `AddTransient`**

---

**Q3. How many times is a Singleton service created during the application's lifetime?**

1) Once per request &nbsp;&nbsp;&nbsp; 2) Every time it is requested &nbsp;&nbsp;&nbsp; 3) Once for the entire application &nbsp;&nbsp;&nbsp; 4) Once per controller

✅ **Answer: 3) Once for the entire application**

---

**Q4. Which file is used to register services in a modern ASP.NET Core Web API?**

1) `appsettings.json` &nbsp;&nbsp;&nbsp; 2) `Startup.cs` &nbsp;&nbsp;&nbsp; 3) `Program.cs` &nbsp;&nbsp;&nbsp; 4) `launchSettings.json`

✅ **Answer: 3) `Program.cs`**

---

**Q5. What is the most common type of Dependency Injection used in ASP.NET Core Web API?**

1) Property Injection &nbsp;&nbsp;&nbsp; 2) Method Injection &nbsp;&nbsp;&nbsp; 3) Constructor Injection &nbsp;&nbsp;&nbsp; 4) Field Injection

✅ **Answer: 3) Constructor Injection**

---

**Q6. A Scoped service is created once per:**

1) Application startup &nbsp;&nbsp;&nbsp; 2) HTTP request &nbsp;&nbsp;&nbsp; 3) Method call &nbsp;&nbsp;&nbsp; 4) Controller instantiation

✅ **Answer: 2) HTTP request**

---

**Q7. Which of the following is a benefit of Dependency Injection?**

1) Increases tight coupling &nbsp;&nbsp;&nbsp; 2) Makes testing harder &nbsp;&nbsp;&nbsp; 3) Promotes loose coupling and testability &nbsp;&nbsp;&nbsp; 4) Requires more service creation code

✅ **Answer: 3) Promotes loose coupling and testability**

---

## 🟡 Medium Level

**Q8. Which service lifetime is most appropriate for an Entity Framework `DbContext`?**

1) Transient &nbsp;&nbsp;&nbsp; 2) Scoped &nbsp;&nbsp;&nbsp; 3) Singleton &nbsp;&nbsp;&nbsp; 4) Any lifetime works equally

✅ **Answer: 2) Scoped**

---

**Q9. What happens when you inject a Scoped service into a Singleton service?**

1) It works fine with no issues &nbsp;&nbsp;&nbsp; 2) The Scoped service becomes a Singleton, causing potential bugs &nbsp;&nbsp;&nbsp; 3) The Singleton becomes Scoped &nbsp;&nbsp;&nbsp; 4) The service is created per method call

✅ **Answer: 2) The Scoped service becomes a Singleton, causing potential bugs**

---

**Q10. Which service lifetime creates a new instance every time it is requested?**

1) Singleton &nbsp;&nbsp;&nbsp; 2) Scoped &nbsp;&nbsp;&nbsp; 3) Transient &nbsp;&nbsp;&nbsp; 4) Static

✅ **Answer: 3) Transient**

---

**Q11. Which of the following services is best suited as a Singleton?**

1) Entity Framework DbContext &nbsp;&nbsp;&nbsp; 2) Product Repository &nbsp;&nbsp;&nbsp; 3) In-memory Cache Service &nbsp;&nbsp;&nbsp; 4) Email Service

✅ **Answer: 3) In-memory Cache Service**

---

**Q12. What is the purpose of registering a service by interface in DI?**

1) It forces the use of a single concrete class &nbsp;&nbsp;&nbsp; 2) It allows swapping implementations without changing consuming code &nbsp;&nbsp;&nbsp; 3) It prevents the service from being injected into controllers &nbsp;&nbsp;&nbsp; 4) It makes the service a Singleton automatically

✅ **Answer: 2) It allows swapping implementations without changing consuming code**

---

**Q13. What does `IServiceScopeFactory` allow you to do?**

1) Register services at runtime &nbsp;&nbsp;&nbsp; 2) Manually create a DI scope to resolve Scoped services inside long-lived services &nbsp;&nbsp;&nbsp; 3) Convert Singleton services to Scoped &nbsp;&nbsp;&nbsp; 4) List all registered services in the container

✅ **Answer: 2) Manually create a DI scope to resolve Scoped services inside long-lived services**

---

**Q14. Which registration method allows multiple implementations of the same interface?**

1) Only one implementation can be registered per interface &nbsp;&nbsp;&nbsp; 2) `AddSingleton` only supports one &nbsp;&nbsp;&nbsp; 3) Multiple calls to `AddTransient` or `AddScoped` with the same interface &nbsp;&nbsp;&nbsp; 4) Using `AddMultiple` method

✅ **Answer: 3) Multiple calls to `AddTransient` or `AddScoped` with the same interface**

---

## 🔴 Hard Level

**Q15. In ASP.NET Core DI, what exception is thrown when a Scoped service is consumed by a Singleton?**

1) `NullReferenceException` &nbsp;&nbsp;&nbsp; 2) `InvalidOperationException` indicating a captive dependency &nbsp;&nbsp;&nbsp; 3) `NotSupportedException` &nbsp;&nbsp;&nbsp; 4) `ArgumentException`

✅ **Answer: 2) `InvalidOperationException` indicating a captive dependency**

---

**Q16. When multiple implementations of the same interface are registered, how should you consume all of them?**

1) Inject `IList<INotificationService>` &nbsp;&nbsp;&nbsp; 2) Inject `IEnumerable<INotificationService>` &nbsp;&nbsp;&nbsp; 3) Inject each implementation separately by concrete type &nbsp;&nbsp;&nbsp; 4) Multiple implementations cannot be consumed simultaneously

✅ **Answer: 2) Inject `IEnumerable<INotificationService>`**

---

**Q17. Why is `DbContext` not thread-safe and therefore unsuitable as a Singleton?**

1) It is too lightweight for Singleton use &nbsp;&nbsp;&nbsp; 2) It tracks entity state internally per request and concurrent access causes data corruption &nbsp;&nbsp;&nbsp; 3) It cannot be injected via constructor &nbsp;&nbsp;&nbsp; 4) ASP.NET Core does not support registering DbContext as a service

✅ **Answer: 2) It tracks entity state internally per request and concurrent access causes data corruption**

---

**Q18. Which approach is correct when a background (hosted) service needs to use a Scoped service like `DbContext`?**

1) Register DbContext as Singleton &nbsp;&nbsp;&nbsp; 2) Inject DbContext directly into the hosted service constructor &nbsp;&nbsp;&nbsp; 3) Inject `IServiceScopeFactory` and create a scope manually for each operation &nbsp;&nbsp;&nbsp; 4) Use static methods on DbContext to bypass DI

✅ **Answer: 3) Inject `IServiceScopeFactory` and create a scope manually for each operation**

---

---

# 3. MCQ – OPTIONS VERTICAL

---

## 🟢 Easy Level

**Q1. What is the core idea of Dependency Injection?**

1) A class creates all its own dependencies internally

2) A class receives its dependencies from an external source

3) Dependencies are stored in a static class

4) Dependencies are created using the `new` keyword inside constructors

✅ **Answer: 2) A class receives its dependencies from an external source**

---

**Q2. Which method registers a Singleton service?**

1) `AddTransient`

2) `AddScoped`

3) `AddSingleton`

4) `AddInstance`

✅ **Answer: 3) `AddSingleton`**

---

**Q3. Where are dependencies injected in Constructor Injection?**

1) Inside the action method body

2) Through a public property

3) Through the class constructor parameters

4) Via a static initializer

✅ **Answer: 3) Through the class constructor parameters**

---

**Q4. Which lifetime creates a new service instance for every injection request?**

1) Singleton

2) Scoped

3) Transient

4) Cached

✅ **Answer: 3) Transient**

---

**Q5. What type of services are best suited for Transient lifetime?**

1) Database contexts

2) Configuration services

3) Caching services

4) Stateless, lightweight services

✅ **Answer: 4) Stateless, lightweight services**

---

**Q6. What does the DI container use to resolve dependencies automatically?**

1) Reflection on private fields

2) Registered service mappings and constructor parameters

3) JSON configuration files

4) Static factory classes

✅ **Answer: 2) Registered service mappings and constructor parameters**

---

## 🟡 Medium Level

**Q7. Which lifetime shares the same service instance across all components within a single HTTP request?**

1) Transient

2) Singleton

3) Scoped

4) Cached

✅ **Answer: 3) Scoped**

---

**Q8. Which of the following is a correct best practice for DI in ASP.NET Core?**

1) Use Singleton for DbContext to improve performance

2) Use Transient for services that maintain state between calls

3) Use Scoped for repositories and DbContext

4) Inject concrete classes instead of interfaces for simplicity

✅ **Answer: 3) Use Scoped for repositories and DbContext**

---

**Q9. What is injected into a controller when you use `IEnumerable<INotificationService>`?**

1) Only the first registered implementation

2) Only the last registered implementation

3) All registered implementations of `INotificationService`

4) An empty collection unless explicitly configured

✅ **Answer: 3) All registered implementations of `INotificationService`**

---

**Q10. What is the "captive dependency" problem in DI?**

1) A service that cannot be resolved by the container

2) A longer-lived service holding a reference to a shorter-lived service, extending its lifetime incorrectly

3) A service that is registered but never used

4) A Transient service depending on a Singleton

✅ **Answer: 2) A longer-lived service holding a reference to a shorter-lived service, extending its lifetime incorrectly**

---

**Q11. Factory Pattern registration in DI is used when:**

1) A service has no constructor parameters

2) Service creation requires runtime values or complex logic not handled by standard registration

3) You want a service to always be a Singleton

4) Multiple controllers need the same service

✅ **Answer: 2) Service creation requires runtime values or complex logic not handled by standard registration**

---

**Q12. Why is Constructor Injection preferred over Property Injection in ASP.NET Core?**

1) It is the only type supported by ASP.NET Core

2) It ensures dependencies are available from object creation and makes them required and explicit

3) It allows dependencies to be changed after construction

4) It requires less code to implement

✅ **Answer: 2) It ensures dependencies are available from object creation and makes them required and explicit**

---

## 🔴 Hard Level

**Q13. When should `IServiceScopeFactory` be used instead of directly injecting a Scoped service?**

1) When a Transient service needs another Transient service

2) When a Singleton or background service needs to access a Scoped service like DbContext

3) When you want to convert a Scoped service to Singleton at runtime

4) When registering services conditionally based on environment

✅ **Answer: 2) When a Singleton or background service needs to access a Scoped service like DbContext**

---

**Q14. What is the correct sequence for DI resolution when an HTTP request arrives at a controller?**

1) Request → Action executes → Controller created → Dependencies resolved

2) Request → Routing → DI resolves controller dependencies → Controller created → Action executes

3) Request → Singleton resolved → Controller created → Scoped resolved → Action executes

4) Request → `Program.cs` re-runs → Services re-registered → Controller created

✅ **Answer: 2) Request → Routing → DI resolves controller dependencies → Controller created → Action executes**

---

**Q15. In Conditional Registration, what is the correct purpose of registering `FakeEmailService` in Development?**

1) To test if the DI container can handle multiple registrations

2) To avoid sending real emails during development while keeping the same interface contract

3) To register a Singleton version of the email service

4) To bypass the DI container entirely in development environments

✅ **Answer: 2) To avoid sending real emails during development while keeping the same interface contract**

---

**Q16. What is the impact of registering `DbContext` as Singleton in a multi-request Web API scenario?**

1) Each request gets a fresh DbContext with clean change tracking

2) Performance improves because the context is reused

3) Concurrent requests share the same DbContext causing thread-safety issues, data corruption, and incorrect change tracking

4) The API automatically creates a new DbContext per action method

✅ **Answer: 3) Concurrent requests share the same DbContext causing thread-safety issues, data corruption, and incorrect change tracking**

---

---

# 4. CODE-BASED MCQ (Question in Code, Options in Normal Text)

---

## 🟢 Easy Level

**Q1. What does the following service registration mean?**
```csharp
builder.Services.AddTransient<IEmailService, EmailService>();
```

1) A single EmailService instance is shared across all requests

2) One EmailService is created per HTTP request

3) A new EmailService is created every time it is requested from the container

4) EmailService is registered but never instantiated

✅ **Answer: 3) A new EmailService is created every time it is requested from the container**

---

**Q2. What is the service lifetime used in the following registration?**
```csharp
builder.Services.AddScoped<IProductRepository, ProductRepository>();
```

1) A new instance is created for every injection

2) One instance per HTTP request, shared across all components in that request

3) One instance shared across the entire application

4) The instance is created only when the application first starts

✅ **Answer: 2) One instance per HTTP request, shared across all components in that request**

---

**Q3. What is the purpose of the constructor in the following class?**
```csharp
public class OrderService
{
    private readonly IRepository _repository;

    public OrderService(IRepository repository)
    {
        _repository = repository;
    }
}
```

1) It creates a new instance of `IRepository` manually

2) It receives the `IRepository` dependency injected by the DI container

3) It registers the service with the DI container

4) It defines the service lifetime

✅ **Answer: 2) It receives the `IRepository` dependency injected by the DI container**

---

**Q4. What service lifetime is used here, and is it a good choice?**
```csharp
builder.Services.AddSingleton<AppDbContext>();
```

1) Transient — a good choice for DbContext

2) Scoped — the correct choice for DbContext

3) Singleton — a bad choice because DbContext is not thread-safe and causes issues under concurrent requests

4) Singleton — a good choice because it reuses the database connection efficiently

✅ **Answer: 3) Singleton — a bad choice because DbContext is not thread-safe and causes issues under concurrent requests**

---

**Q5. What does `return Ok(_weatherService.GetForecasts())` demonstrate in this controller?**
```csharp
public class WeatherController : ControllerBase
{
    private readonly IWeatherService _weatherService;

    public WeatherController(IWeatherService weatherService)
    {
        _weatherService = weatherService;
    }

    [HttpGet]
    public IActionResult Get()
    {
        return Ok(_weatherService.GetForecasts());
    }
}
```

1) The controller creates a new `WeatherService` itself using `new`

2) The controller uses the injected `IWeatherService` dependency to handle the request

3) The controller registers `IWeatherService` with the DI container

4) The controller returns an HTML view

✅ **Answer: 2) The controller uses the injected `IWeatherService` dependency to handle the request**

---

## 🟡 Medium Level

**Q6. What problem does the following registration cause?**
```csharp
builder.Services.AddSingleton<MyService>();
// MyService constructor:
// public MyService(AppDbContext db) { ... }
// AppDbContext is registered as Scoped
```

1) `MyService` will be created once per request instead of once per application

2) The Singleton `MyService` captures the Scoped `DbContext`, preventing it from being properly disposed — a captive dependency problem

3) `AppDbContext` will be converted to a Singleton automatically

4) No problem — ASP.NET Core handles lifetime mismatches automatically

✅ **Answer: 2) The Singleton `MyService` captures the Scoped `DbContext`, preventing it from being properly disposed — a captive dependency problem**

---

**Q7. What does the following conditional registration achieve?**
```csharp
if (builder.Environment.IsDevelopment())
    builder.Services.AddScoped<IEmailService, FakeEmailService>();
else
    builder.Services.AddScoped<IEmailService, SmtpEmailService>();
```

1) It registers two email services that both run simultaneously

2) It replaces the interface with a concrete class in all environments

3) It uses a fake email service in development to avoid sending real emails, and the real SMTP service in production

4) It prevents email functionality from working in production

✅ **Answer: 3) It uses a fake email service in development to avoid sending real emails, and the real SMTP service in production**

---

**Q8. How are all registered implementations consumed in the following class?**
```csharp
builder.Services.AddTransient<INotificationService, EmailNotificationService>();
builder.Services.AddTransient<INotificationService, SmsNotificationService>();

public class NotificationManager
{
    private readonly IEnumerable<INotificationService> _services;

    public NotificationManager(IEnumerable<INotificationService> services)
    {
        _services = services;
    }

    public void NotifyAll(string message)
    {
        foreach (var s in _services) s.Send(message);
    }
}
```

1) Only the last registered service (`SmsNotificationService`) is used

2) Only the first registered service (`EmailNotificationService`) is used

3) Both `EmailNotificationService` and `SmsNotificationService` are injected and iterated over

4) The class must manually resolve each service from the container

✅ **Answer: 3) Both `EmailNotificationService` and `SmsNotificationService` are injected and iterated over**

---

**Q9. What is the correct service lifetime registration for the following service?**
```csharp
public class MemoryCacheService : ICacheService
{
    // Thread-safe, application-wide cache
    // Expensive to initialise
    // No request-specific state
}
```

1) `AddTransient` — a new cache instance per injection

2) `AddScoped` — a new cache per request

3) `AddSingleton` — one shared instance for the entire application lifetime

4) Register it without an interface as a concrete class only

✅ **Answer: 3) `AddSingleton` — one shared instance for the entire application lifetime**

---

**Q10. What does the following factory registration allow that standard registration does not?**
```csharp
builder.Services.AddScoped<IMyService>(sp =>
{
    var logger = sp.GetRequiredService<ILogger<MyService>>();
    var apiKey = builder.Configuration["ApiKey"];
    return new MyService(logger, apiKey);
});
```

1) It registers `MyService` as a Singleton instead of Scoped

2) It allows passing a non-service runtime value (`apiKey` from config) alongside injected dependencies

3) It prevents `MyService` from being resolved by the container

4) It creates the service on application startup rather than on request

✅ **Answer: 2) It allows passing a non-service runtime value (`apiKey` from config) alongside injected dependencies**

---

## 🔴 Hard Level

**Q11. What is wrong with the following approach, and what is the correct fix?**
```csharp
// Background Hosted Service
public class ReportWorker : BackgroundService
{
    private readonly AppDbContext _db;

    public ReportWorker(AppDbContext db)
    {
        _db = db;
    }

    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        // Uses _db for database operations
    }
}
```

1) `BackgroundService` cannot use dependency injection at all

2) `AppDbContext` is Scoped but is being injected into a Singleton-lifetime hosted service — use `IServiceScopeFactory` instead to create a scope per operation

3) The `ExecuteAsync` method should return `void` instead of `Task`

4) There is nothing wrong — this is the correct pattern for background services

✅ **Answer: 2) `AppDbContext` is Scoped but is being injected into a Singleton-lifetime hosted service — use `IServiceScopeFactory` instead to create a scope per operation**

---

**Q12. Which test correctly verifies the Transient service lifetime?**
```csharp
var services = new ServiceCollection();
services.AddTransient<IEmailService, EmailService>();
var provider = services.BuildServiceProvider();

var s1 = provider.GetService<IEmailService>();
var s2 = provider.GetService<IEmailService>();
```

1) `Assert.Same(s1, s2)` — Transient always returns the same instance

2) `Assert.NotSame(s1, s2)` — Transient creates a new instance each time, so s1 and s2 are different objects

3) `Assert.Equal(s1, s2)` — Transient instances are equal by value

4) `Assert.Null(s1)` — Transient services are not instantiated until an HTTP request arrives

✅ **Answer: 2) `Assert.NotSame(s1, s2)` — Transient creates a new instance each time, so s1 and s2 are different objects**

---

**Q13. What does the following code pattern solve in DI, and when is it needed?**
```csharp
public class ReportService
{
    private readonly IServiceScopeFactory _scopeFactory;

    public ReportService(IServiceScopeFactory scopeFactory)
    {
        _scopeFactory = scopeFactory;
    }

    public void Generate()
    {
        using var scope = _scopeFactory.CreateScope();
        var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
        // Use db safely here
    }
}
```

1) It converts `AppDbContext` from Scoped to Singleton

2) It allows a long-lived service (Singleton) to safely create and dispose a Scoped service (`DbContext`) for each operation without lifetime conflicts

3) It prevents `AppDbContext` from being registered in the DI container

4) It caches the `AppDbContext` instance for the entire application lifetime

✅ **Answer: 2) It allows a long-lived service (Singleton) to safely create and dispose a Scoped service (`DbContext`) for each operation without lifetime conflicts**

---

**Q14. Which registration in the following block is incorrect, and why?**
```csharp
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseInMemoryDatabase("TestDb"));                 // Line A

builder.Services.AddScoped<IProductRepository, ProductRepository>(); // Line B

builder.Services.AddSingleton<ICacheService, MemoryCacheService>();   // Line C

builder.Services.AddSingleton<IOrderService, OrderService>();          // Line D
// OrderService constructor: public OrderService(IProductRepository repo) { ... }
```

1) Line A is incorrect — DbContext should be Transient

2) Line B is incorrect — repositories should be Singleton

3) Line D is incorrect — `OrderService` is Singleton but depends on Scoped `IProductRepository`, causing a captive dependency

4) Line C is incorrect — cache services must be Scoped

✅ **Answer: 3) Line D is incorrect — `OrderService` is Singleton but depends on Scoped `IProductRepository`, causing a captive dependency**

---

---

# 5. CODE-BASED MCQ – Question in Code + Options in Code

---

## 🟢 Easy Level

---

**Q1. Which option correctly registers `ProductRepository` as a Scoped service?**

```csharp
// Register IProductRepository with ProductRepository in Program.cs
```

**1)**
```csharp
builder.Services.AddSingleton<IProductRepository, ProductRepository>();
```

**2)**
```csharp
builder.Services.AddTransient<ProductRepository>();
```

**3)**
```csharp
builder.Services.AddScoped<IProductRepository, ProductRepository>();
```

**4)**
```csharp
builder.Services.AddSingleton<ProductRepository, IProductRepository>();
```

✅ **Answer: 3)**
```csharp
builder.Services.AddScoped<IProductRepository, ProductRepository>();
// Scoped = one instance per HTTP request — ideal for repositories
```

---

**Q2. Which constructor correctly applies Constructor Injection for a controller?**

```csharp
public class OrdersController : ControllerBase
{
    // Inject IOrderService using constructor injection
}
```

**1)**
```csharp
public OrdersController()
{
    _orderService = new OrderService(); // Creates dependency itself ❌
}
```

**2)**
```csharp
public IOrderService _orderService; // Public field injection ❌
```

**3)**
```csharp
private readonly IOrderService _orderService;

public OrdersController(IOrderService orderService)
{
    _orderService = orderService; // ✅ Injected by DI container
}
```

**4)**
```csharp
private IOrderService _orderService = null;
// No constructor — dependency never assigned ❌
```

✅ **Answer: 3)**
```csharp
private readonly IOrderService _orderService;

public OrdersController(IOrderService orderService)
{
    _orderService = orderService;
}
// DI container resolves IOrderService and passes it through the constructor
```

---

**Q3. Which code correctly registers three services with appropriate lifetimes?**

```csharp
// Register: DbContext (Scoped), EmailService (Transient), CacheService (Singleton)
```

**1)**
```csharp
builder.Services.AddSingleton<AppDbContext>();
builder.Services.AddSingleton<IEmailService, EmailService>();
builder.Services.AddSingleton<ICacheService, MemoryCacheService>();
```

**2)**
```csharp
builder.Services.AddTransient<AppDbContext>();
builder.Services.AddTransient<IEmailService, EmailService>();
builder.Services.AddTransient<ICacheService, MemoryCacheService>();
```

**3)**
```csharp
builder.Services.AddDbContext<AppDbContext>(...);        // Scoped ✅
builder.Services.AddTransient<IEmailService, EmailService>();  // Transient ✅
builder.Services.AddSingleton<ICacheService, MemoryCacheService>(); // Singleton ✅
```

**4)**
```csharp
builder.Services.AddScoped<AppDbContext>();
builder.Services.AddSingleton<IEmailService, EmailService>();
builder.Services.AddTransient<ICacheService, MemoryCacheService>();
```

✅ **Answer: 3)**
```csharp
builder.Services.AddDbContext<AppDbContext>(...);              // Scoped — correct for DbContext
builder.Services.AddTransient<IEmailService, EmailService>();  // Transient — correct for stateless email
builder.Services.AddSingleton<ICacheService, MemoryCacheService>(); // Singleton — correct for cache
```

---

**Q4. Which option correctly returns 404 when a product is not found using an injected repository?**

```csharp
[HttpGet("{id}")]
public IActionResult GetProduct(int id)
{
    var product = _repository.FindById(id);
    // What should go here?
}
```

**1)**
```csharp
return Ok(product);
```

**2)**
```csharp
return Ok(product ?? new Product());
```

**3)**
```csharp
if (product == null) return NotFound();
return Ok(product);
```

**4)**
```csharp
if (product == null) return BadRequest("Not found");
return Ok(product);
```

✅ **Answer: 3)**
```csharp
if (product == null) return NotFound();  // HTTP 404 ✅
return Ok(product);                       // HTTP 200 ✅
```

---

**Q5. Which interface and implementation pair is correctly defined for DI?**

```csharp
// Define a service for sending emails that can be registered with DI
```

**1)**
```csharp
public class EmailService
{
    public void Send(string to, string body) { }
    // No interface — cannot be swapped or mocked ❌
}
```

**2)**
```csharp
public interface IEmailService
{
    void Send(string to, string body);
}

public class EmailService : IEmailService
{
    public void Send(string to, string body)
    {
        // Send email logic
    }
}
```

**3)**
```csharp
public static class EmailService
{
    public static void Send(string to, string body) { }
    // Static class cannot be injected ❌
}
```

**4)**
```csharp
public abstract class EmailService
{
    public abstract void Send(string to, string body);
    // Abstract class without interface — limited DI flexibility ❌
}
```

✅ **Answer: 2)**
```csharp
public interface IEmailService { void Send(string to, string body); }
public class EmailService : IEmailService { ... }
// Interface + Implementation = correct DI pattern — allows swapping and mocking ✅
```

---

## 🟡 Medium Level

---

**Q6. Which code correctly uses `IServiceScopeFactory` to safely access a Scoped service from a Singleton?**

```csharp
// Singleton service that needs to use AppDbContext (Scoped)
```

**1)**
```csharp
public class ReportService
{
    private readonly AppDbContext _db;

    public ReportService(AppDbContext db)
    {
        _db = db; // ❌ Captures Scoped service in Singleton
    }
}
```

**2)**
```csharp
public class ReportService
{
    private readonly IServiceScopeFactory _scopeFactory;

    public ReportService(IServiceScopeFactory scopeFactory)
    {
        _scopeFactory = scopeFactory;
    }

    public void Generate()
    {
        using var scope = _scopeFactory.CreateScope();
        var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
        // Use db safely ✅
    }
}
```

**3)**
```csharp
public class ReportService
{
    public void Generate()
    {
        var db = new AppDbContext(); // ❌ Bypasses DI entirely
    }
}
```

**4)**
```csharp
public class ReportService
{
    private static AppDbContext _db = new AppDbContext(); // ❌ Static context — thread-unsafe
}
```

✅ **Answer: 2)**
```csharp
using var scope = _scopeFactory.CreateScope();
var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
// Creates a fresh scope per operation — DbContext is properly created and disposed ✅
```

---

**Q7. Which code correctly demonstrates all three DI lifetimes in use within a single controller?**

```csharp
// Controller that uses Transient, Scoped, and Singleton services
```

**1)**
```csharp
public class ProductsController : ControllerBase
{
    private readonly IEmailService _email;       // Should be Transient
    private readonly IProductRepository _repo;   // Should be Scoped
    private readonly ICacheService _cache;       // Should be Singleton

    public ProductsController(
        IEmailService email,
        IProductRepository repo,
        ICacheService cache)
    {
        _email = email;
        _repo = repo;
        _cache = cache;
    }
}
```

**2)**
```csharp
public class ProductsController : ControllerBase
{
    public ProductsController()
    {
        _email = new EmailService();      // ❌ Creates own dependencies
        _repo = new ProductRepository();
        _cache = new MemoryCacheService();
    }
}
```

**3)**
```csharp
public class ProductsController : Controller // ❌ Wrong base class for API
{
    public ProductsController(IEmailService email) { }
}
```

**4)**
```csharp
public class ProductsController : ControllerBase
{
    private static IEmailService _email = new EmailService(); // ❌ Static field bypasses DI
}
```

✅ **Answer: 1)**
```csharp
public ProductsController(
    IEmailService email,          // Transient — new instance per injection
    IProductRepository repo,      // Scoped — shared within request
    ICacheService cache)          // Singleton — shared application-wide
// All three lifetimes correctly injected via constructor ✅
```

---

**Q8. Which registration correctly uses the Factory Pattern to pass a config value alongside an injected dependency?**

```csharp
// PaymentService needs ILogger (from DI) and ApiKey (from config)
```

**1)**
```csharp
builder.Services.AddScoped<IPaymentService, PaymentService>();
// PaymentService would have no way to receive ApiKey ❌
```

**2)**
```csharp
builder.Services.AddScoped<IPaymentService>(sp =>
{
    var logger = sp.GetRequiredService<ILogger<PaymentService>>();
    var apiKey = builder.Configuration["PaymentApiKey"];
    return new PaymentService(logger, apiKey); // ✅
});
```

**3)**
```csharp
builder.Services.AddSingleton<IPaymentService>(new PaymentService());
// Hard-coded instance — no DI benefits ❌
```

**4)**
```csharp
builder.Services.AddTransient<IPaymentService>();
// Missing implementation type ❌
```

✅ **Answer: 2)**
```csharp
builder.Services.AddScoped<IPaymentService>(sp =>
{
    var logger = sp.GetRequiredService<ILogger<PaymentService>>();
    var apiKey = builder.Configuration["PaymentApiKey"];
    return new PaymentService(logger, apiKey);
});
// Factory pattern: combines injected service (logger) + config value (apiKey) ✅
```

---

**Q9. Which code correctly implements multiple notification services and sends to all?**

```csharp
// Register and use both Email and SMS notification services
```

**1)**
```csharp
builder.Services.AddScoped<INotificationService, EmailNotificationService>();
// Only Email registered — SMS never used ❌
```

**2)**
```csharp
builder.Services.AddScoped<INotificationService, EmailNotificationService>();
builder.Services.AddScoped<INotificationService, SmsNotificationService>();

public class NotificationManager
{
    private readonly IEnumerable<INotificationService> _services;

    public NotificationManager(IEnumerable<INotificationService> services)
    {
        _services = services;
    }

    public void NotifyAll(string msg)
    {
        foreach (var s in _services) s.Send(msg); // ✅ Sends via all services
    }
}
```

**3)**
```csharp
public class NotificationManager
{
    private readonly EmailNotificationService _email; // ❌ Concrete dependency
    private readonly SmsNotificationService _sms;     // ❌ Concrete dependency
}
```

**4)**
```csharp
builder.Services.AddScoped<INotificationService, EmailNotificationService>();
builder.Services.AddScoped<INotificationService, SmsNotificationService>();

public class NotificationManager
{
    private readonly INotificationService _service; // ❌ Only resolves last registered
}
```

✅ **Answer: 2)**
```csharp
IEnumerable<INotificationService> _services
// Injecting IEnumerable<T> resolves ALL registered implementations of T ✅
// foreach loop ensures all services (Email + SMS) are called
```

---

**Q10. Which code correctly shows the difference between `AddTransient` and `AddSingleton` in a test scenario?**

```csharp
var services = new ServiceCollection();
// Register and verify the lifetime behaviour
```

**1)**
```csharp
services.AddTransient<IEmailService, EmailService>();
var s1 = provider.GetService<IEmailService>();
var s2 = provider.GetService<IEmailService>();
Assert.Same(s1, s2); // ❌ Transient should NOT be same instance
```

**2)**
```csharp
services.AddTransient<IEmailService, EmailService>();
var s1 = provider.GetService<IEmailService>();
var s2 = provider.GetService<IEmailService>();
Assert.NotSame(s1, s2); // ✅ Different instances each time

services.AddSingleton<ICacheService, MemoryCacheService>();
var c1 = provider.GetService<ICacheService>();
var c2 = provider.GetService<ICacheService>();
Assert.Same(c1, c2); // ✅ Same instance always
```

**3)**
```csharp
services.AddSingleton<IEmailService, EmailService>();
Assert.NotSame(s1, s2); // ❌ Singleton returns same instance — assertion would fail
```

**4)**
```csharp
// No registration
var s1 = provider.GetService<IEmailService>();
Assert.NotNull(s1); // ❌ Not registered — returns null
```

✅ **Answer: 2)**
```csharp
Assert.NotSame(s1, s2); // Transient — new instance every time ✅
Assert.Same(c1, c2);     // Singleton — same instance always ✅
// These assertions confirm the lifetime behaviour correctly
```

---

## 🔴 Hard Level

---

**Q11. Which implementation correctly resolves a captive dependency issue using `IServiceScopeFactory`?**

```csharp
// CleanupService is registered as Singleton
// It needs to use IProductRepository which is Scoped
```

**1)**
```csharp
public class CleanupService
{
    private readonly IProductRepository _repo; // ❌ Scoped injected into Singleton

    public CleanupService(IProductRepository repo)
    {
        _repo = repo;
    }

    public void Cleanup() => _repo.DeleteExpired();
}
```

**2)**
```csharp
public class CleanupService
{
    private readonly IServiceScopeFactory _factory;

    public CleanupService(IServiceScopeFactory factory)
    {
        _factory = factory;
    }

    public void Cleanup()
    {
        using var scope = _factory.CreateScope();
        var repo = scope.ServiceProvider.GetRequiredService<IProductRepository>();
        repo.DeleteExpired(); // ✅ Scoped service used within its own scope
    }
}
```

**3)**
```csharp
public class CleanupService
{
    public void Cleanup()
    {
        var repo = new ProductRepository(); // ❌ Bypasses DI — no managed lifetime
        repo.DeleteExpired();
    }
}
```

**4)**
```csharp
builder.Services.AddSingleton<IProductRepository, ProductRepository>();
// ❌ Changed lifetime to Singleton — DbContext dependency in repo is still Scoped
```

✅ **Answer: 2)**
```csharp
using var scope = _factory.CreateScope();
var repo = scope.ServiceProvider.GetRequiredService<IProductRepository>();
repo.DeleteExpired();
// Scope is created and disposed per operation — no captive dependency ✅
// IProductRepository (Scoped) lives correctly within its own manually managed scope
```

---

**Q12. Which code correctly implements a full CRUD controller with constructor injection following DI best practices?**

```csharp
// ProductsController using IProductRepository, IEmailService, ICacheService
```

**1)**
```csharp
public class ProductsController : ControllerBase
{
    [HttpPost]
    public IActionResult Create(Product p)
    {
        var repo = new ProductRepository();     // ❌ Hard-coded dependency
        var email = new EmailService();         // ❌ Hard-coded dependency
        repo.Add(p);
        email.Send("admin@test.com", "Created");
        return CreatedAtAction(nameof(Get), new { id = p.Id }, p);
    }
}
```

**2)**
```csharp
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly IProductRepository _repo;
    private readonly IEmailService _email;

    public ProductsController(IProductRepository repo, IEmailService email)
    {
        _repo = repo;
        _email = email;
    }

    [HttpGet("{id}")]
    public IActionResult Get(int id)
    {
        var p = _repo.FindById(id);
        return p == null ? NotFound() : Ok(p);  // ✅
    }

    [HttpPost]
    public IActionResult Create(Product p)
    {
        _repo.Add(p);
        _email.Send("admin@test.com", "Product created");
        return CreatedAtAction(nameof(Get), new { id = p.Id }, p); // ✅
    }
}
```

**3)**
```csharp
public class ProductsController : Controller // ❌ Wrong base class — adds View support overhead
{
    public IActionResult Create(Product p) => Ok();
}
```

**4)**
```csharp
public class ProductsController : ControllerBase
{
    public static IProductRepository Repo = new ProductRepository(); // ❌ Static field
}
```

✅ **Answer: 2)**
```csharp
public ProductsController(IProductRepository repo, IEmailService email)
{
    _repo = repo;
    _email = email;
}
// Constructor Injection ✅ — both dependencies provided by DI container
// Get returns 200 or 404 correctly ✅
// Create returns 201 Created correctly ✅
```

---

**Q13. Which code correctly demonstrates Conditional Registration and its benefit?**

```csharp
// Use FakeEmailService in Development, SmtpEmailService in Production
// Both must implement IEmailService
```

**1)**
```csharp
builder.Services.AddScoped<SmtpEmailService>(); // ❌ Only concrete — not swappable
builder.Services.AddScoped<FakeEmailService>(); // ❌ Both registered, no condition
```

**2)**
```csharp
if (builder.Environment.IsDevelopment())
    builder.Services.AddScoped<IEmailService, FakeEmailService>();
else
    builder.Services.AddScoped<IEmailService, SmtpEmailService>();

// Controller unchanged — depends only on IEmailService:
public class NotifyController : ControllerBase
{
    private readonly IEmailService _email;

    public NotifyController(IEmailService email) { _email = email; }

    [HttpPost]
    public IActionResult Notify(string msg)
    {
        _email.Send("user@test.com", msg); // ✅ Works in both environments
        return Ok();
    }
}
```

**3)**
```csharp
builder.Services.AddScoped<IEmailService, SmtpEmailService>();
builder.Services.AddScoped<IEmailService, FakeEmailService>(); // ❌ No condition — always uses last
```

**4)**
```csharp
public class NotifyController : ControllerBase
{
    [HttpPost]
    public IActionResult Notify(string msg)
    {
        if (Environment.GetEnvironmentVariable("ASPNETCORE_ENVIRONMENT") == "Development")
            new FakeEmailService().Send("user@test.com", msg); // ❌ Bypasses DI
        else
            new SmtpEmailService().Send("user@test.com", msg); // ❌ Bypasses DI
        return Ok();
    }
}
```

✅ **Answer: 2)**
```csharp
if (builder.Environment.IsDevelopment())
    builder.Services.AddScoped<IEmailService, FakeEmailService>();   // Dev ✅
else
    builder.Services.AddScoped<IEmailService, SmtpEmailService>();   // Prod ✅
// Controller depends only on IEmailService — no changes needed between environments
```

---

**Q14. Which code correctly demonstrates the Generic Repository registration pattern?**

```csharp
// Register a generic IRepository<T> with a generic Repository<T> implementation
```

**1)**
```csharp
builder.Services.AddScoped<IRepository<Product>, Repository<Product>>();
builder.Services.AddScoped<IRepository<Order>, Repository<Order>>();
// ❌ Must register separately for each type — does not scale
```

**2)**
```csharp
builder.Services.AddScoped(typeof(IRepository<>), typeof(Repository<>));
// ✅ Single registration handles all types automatically

public class ProductsController : ControllerBase
{
    private readonly IRepository<Product> _repo;

    public ProductsController(IRepository<Product> repo)
    {
        _repo = repo; // ✅ DI resolves Repository<Product> automatically
    }
}
```

**3)**
```csharp
builder.Services.AddSingleton(typeof(IRepository<>), typeof(Repository<>));
// ❌ Repository likely depends on Scoped DbContext — wrong lifetime
```

**4)**
```csharp
builder.Services.AddScoped<IRepository, Repository>();
// ❌ Non-generic registration — loses type safety
```

✅ **Answer: 2)**
```csharp
builder.Services.AddScoped(typeof(IRepository<>), typeof(Repository<>));
// Open generic registration — works for IRepository<Product>, IRepository<Order>, etc. ✅
// DI resolves the correct closed generic type at runtime automatically
```

---

**Q15. Which code correctly identifies and fixes all DI anti-patterns in a controller?**

```csharp
// BEFORE — Multiple DI anti-patterns present
public class ReportsController : ControllerBase
{
    private readonly ReportService _service = new ReportService(); // Anti-pattern A
    private static ICacheService _cache;                            // Anti-pattern B

    [HttpGet]
    public IActionResult GetReport()
    {
        var db = new AppDbContext();                               // Anti-pattern C
        return Ok(db.Reports.ToList());
    }
}
```

**1)**
```csharp
public class ReportsController : ControllerBase
{
    private readonly ReportService _service = new ReportService(); // Still anti-pattern ❌
    public IActionResult GetReport() => Ok();
}
```

**2)**
```csharp
[Route("api/[controller]")]
public class ReportsController : ControllerBase
{
    private readonly IReportService _service;
    private readonly ICacheService _cache;
    private readonly AppDbContext _db;

    public ReportsController(
        IReportService service,    // ✅ Injected — not hard-coded
        ICacheService cache,       // ✅ Injected — not static
        AppDbContext db)           // ✅ Injected — not manually created
    {
        _service = service;
        _cache = cache;
        _db = db;
    }

    [HttpGet]
    public IActionResult GetReport()
    {
        return Ok(_db.Reports.ToList()); // ✅ Uses injected DbContext
    }
}
```

**3)**
```csharp
public class ReportsController : ControllerBase
{
    public IActionResult GetReport()
    {
        var service = HttpContext.RequestServices.GetService<IReportService>(); // ❌ Service locator anti-pattern
        return Ok();
    }
}
```

**4)**
```csharp
public static class ReportsController // ❌ Static class cannot use DI
{
    public static IActionResult GetReport() => new OkResult();
}
```

✅ **Answer: 2)**
```csharp
public ReportsController(IReportService service, ICacheService cache, AppDbContext db)
// Anti-pattern A fixed: no `new ReportService()` — injected via constructor ✅
// Anti-pattern B fixed: no static field — ICacheService injected properly ✅
// Anti-pattern C fixed: no `new AppDbContext()` — Scoped DbContext injected ✅
```

---

---

# 📊 Total Questions Summary

| # | Question Type | Easy | Medium | Hard | Total |
|---|---|---|---|---|---|
| 1 | Descriptive (with Answer) | 6 | 6 | 4 | **16** |
| 2 | MCQ – Options Horizontal | 7 | 7 | 4 | **18** |
| 3 | MCQ – Options Vertical | 6 | 6 | 4 | **16** |
| 4 | Code-Based MCQ (Code question, Text options) | 5 | 5 | 4 | **14** |
| 5 | Code-Based MCQ (Code question, Code options) | 5 | 5 | 5 | **15** |
| | **Grand Total** | **29** | **29** | **21** | **79** |

---

*Chapter: Dependency Injection in Web API | Pages: Principles of Dependency Injection · Service Lifetimes*
*Course: .NET Core Web API | Generated: May 2026*
