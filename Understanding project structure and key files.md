# .NET Core Web API – Question Bank
### Chapter: Understanding Project Structure and Key Files | Pages: Key Files · Folder Structure

---

# 1. DESCRIPTIVE TYPE (with Answers)

---

## 🟢 Easy Level

**Q1. What is the purpose of `Program.cs` in a .NET Core Web API project?**
**Answer:** `Program.cs` is the entry point of a .NET Core Web API application. It is responsible for configuring services (like controllers and Swagger) and setting up the HTTP request middleware pipeline before starting the web server.

---

**Q2. What is `appsettings.json` used for?**
**Answer:** `appsettings.json` is a configuration file that stores application-level settings such as connection strings, logging levels, and custom settings like JWT options. It is read at runtime to configure the application's behavior.

---

**Q3. What is the role of the `Controllers/` folder?**
**Answer:** The `Controllers/` folder contains API controller classes that handle incoming HTTP requests. Each controller defines action methods mapped to specific HTTP methods and routes that process requests and return responses.

---

**Q4. What is the purpose of the `Models/` folder?**
**Answer:** The `Models/` folder holds the domain entity classes that represent the business objects and database tables. These are plain C# classes (POCOs) with properties that map to data fields.

---

**Q5. What does `launchSettings.json` do and where is it located?**
**Answer:** `launchSettings.json` is located inside the `Properties/` folder and defines how the application is launched during development. It specifies URLs, environment variables, and browser launch settings for different run profiles.

---

**Q6. What is the `.csproj` file and what does it contain?**
**Answer:** The `.csproj` file is the project file that defines the project's build configuration. It specifies the target .NET framework version, NuGet package dependencies, and compiler options like nullable reference types.

---

## 🟡 Medium Level

**Q7. What is the difference between `appsettings.json` and `appsettings.Development.json`?**
**Answer:** `appsettings.json` contains the base configuration that applies to all environments. `appsettings.Development.json` contains overrides that are applied only when the application runs in the Development environment. The environment is determined by the `ASPNETCORE_ENVIRONMENT` variable, and environment-specific values take priority over the base file. This separation allows different settings for development, staging, and production without changing code.

---

**Q8. What is the difference between the `Services/` and `Repositories/` folders?**
**Answer:** The `Services/` folder contains business logic — it orchestrates operations, applies rules, and coordinates between different parts of the application. The `Repositories/` folder contains data access logic — it abstracts the database operations using patterns like the Repository and Unit of Work. Services call repositories to fetch or persist data, keeping business logic and data access cleanly separated. This separation makes the code easier to test and maintain.

---

**Q9. What is the purpose of the `DTOs/` folder and why is it important?**
**Answer:** `DTOs/` (Data Transfer Objects) holds classes used to carry data between layers — such as request models received from clients and response models sent back. DTOs prevent exposing internal domain entities directly over the API, allowing the API contract to evolve independently from the database model. They also help with input validation and data shaping. Separating DTOs from entities is a key clean architecture practice.

---

**Q10. What is the purpose of the `Middleware/` folder in a Web API project?**
**Answer:** The `Middleware/` folder contains custom middleware components that plug into the HTTP request pipeline. Each middleware can inspect, modify, or short-circuit a request or response — for example, handling global exceptions, logging requests, enforcing security headers, or implementing rate limiting. Middleware runs in a defined order for every request, making it ideal for cross-cutting concerns that apply across all endpoints.

---

**Q11. Explain what the `Data/` folder contains and its role in the project.**
**Answer:** The `Data/` folder contains the Entity Framework Core `DbContext` class, entity configurations (using Fluent API), database seed data, and migration-related components. The `DbContext` is the main class used to query and save data to the database. Entity configurations define table mappings, relationships, and constraints. Seed classes provide initial data when the database is first created, and the folder may also include interceptors for audit trails or soft deletes.

---

**Q12. What is the role of the `Filters/` folder and how does it differ from `Middleware/`?**
**Answer:** The `Filters/` folder contains action filters, result filters, and exception filters that execute code before or after specific controller actions. Unlike middleware (which applies globally to all requests at the pipeline level), filters are more granular and can be applied to individual controllers or actions using attributes. Filters have access to action context, making them suitable for model validation, authorization checks, response transformation, and exception handling within the MVC/Web API layer.

---

## 🔴 Hard Level

**Q13. Explain the full flow of an HTTP request through the layers of a well-structured Web API project.**
**Answer:** When a client sends an HTTP request, it first passes through the middleware pipeline in `Program.cs` — hitting components like authentication, logging, and exception handling middleware in order. The routing middleware then matches the URL and HTTP method to a controller action in the `Controllers/` folder. Before the action executes, filters (from `Filters/`) may run for validation or authorization. The controller calls a service in `Services/` to process business logic, which in turn calls a repository in `Repositories/` to read or write data via the `DbContext` in `Data/`. The result is mapped to a DTO from `DTOs/` and returned as an HTTP response with the appropriate status code.

---

**Q14. Why is separating the project into folders like `Services/`, `Repositories/`, `DTOs/`, and `Models/` considered a best practice?**
**Answer:** This separation implements the **Separation of Concerns** principle — each folder has one clear responsibility. `Models/` owns the domain schema, `Repositories/` owns data access, `Services/` owns business logic, and `DTOs/` owns the API contract. This makes each layer independently testable using unit tests with mocks. It also means changes in one layer — such as switching databases or changing the API response shape — do not ripple through the entire codebase. This structure aligns with clean architecture and makes large team collaboration easier by clearly defining ownership boundaries.

---

**Q15. What is the significance of the middleware order in `Program.cs`, and what could go wrong if it is incorrect?**
**Answer:** In ASP.NET Core, middleware executes in the exact order it is registered in `Program.cs`. Each middleware calls `next()` to pass the request to the next component. If the order is wrong, the application can behave incorrectly or insecurely — for example, if `UseAuthorization()` is placed before `UseAuthentication()`, the authorization check runs before the user's identity is established, causing all authenticated requests to fail. If global exception middleware is registered after routing, unhandled errors in earlier middleware won't be caught. Placing `UseHttpsRedirection()` after `MapControllers()` means controllers could respond over plain HTTP. Correct ordering ensures security, functionality, and reliability of every request.

---

**Q16. What are the responsibilities of `Program.cs` in a modern .NET 6+ minimal hosting model, and how does it differ from the older `Startup.cs` approach?**
**Answer:** In the modern minimal hosting model, `Program.cs` serves as the single file that handles both service registration (previously in `Startup.ConfigureServices`) and middleware pipeline configuration (previously in `Startup.Configure`). The `WebApplicationBuilder` is used to register services into the DI container, and `WebApplication` is used to configure the middleware pipeline. This consolidation reduces boilerplate and makes the startup code more readable. In the older approach, `Startup.cs` was a separate class with two distinct methods (`ConfigureServices` and `Configure`), and `Program.cs` only created the host. The modern approach is simpler but functionally equivalent, and both styles can still coexist in .NET 6+.

---

---

# 2. MCQ – OPTIONS HORIZONTAL

---

## 🟢 Easy Level

**Q1. What is the entry point of a .NET Core Web API application?**

1) appsettings.json &nbsp;&nbsp;&nbsp; 2) Program.cs &nbsp;&nbsp;&nbsp; 3) WeatherForecast.cs &nbsp;&nbsp;&nbsp; 4) launchSettings.json

✅ **Answer: 2) Program.cs**

---

**Q2. Where are connection strings typically stored in a .NET Core project?**

1) Program.cs &nbsp;&nbsp;&nbsp; 2) Controllers/ &nbsp;&nbsp;&nbsp; 3) appsettings.json &nbsp;&nbsp;&nbsp; 4) launchSettings.json

✅ **Answer: 3) appsettings.json**

---

**Q3. Which folder contains the classes that handle HTTP requests and return responses?**

1) Models/ &nbsp;&nbsp;&nbsp; 2) Data/ &nbsp;&nbsp;&nbsp; 3) Services/ &nbsp;&nbsp;&nbsp; 4) Controllers/

✅ **Answer: 4) Controllers/**

---

**Q4. What base class does a Web API controller typically inherit from?**

1) Controller &nbsp;&nbsp;&nbsp; 2) ControllerBase &nbsp;&nbsp;&nbsp; 3) ApiBase &nbsp;&nbsp;&nbsp; 4) HttpController

✅ **Answer: 2) ControllerBase**

---

**Q5. Which file defines the NuGet packages used in a .NET Core project?**

1) appsettings.json &nbsp;&nbsp;&nbsp; 2) launchSettings.json &nbsp;&nbsp;&nbsp; 3) Program.cs &nbsp;&nbsp;&nbsp; 4) .csproj

✅ **Answer: 4) .csproj**

---

**Q6. Where is `launchSettings.json` located in a Web API project?**

1) Controllers/ &nbsp;&nbsp;&nbsp; 2) Root directory &nbsp;&nbsp;&nbsp; 3) Properties/ &nbsp;&nbsp;&nbsp; 4) wwwroot/

✅ **Answer: 3) Properties/**

---

**Q7. What does `builder.Services.AddControllers()` do in `Program.cs`?**

1) Adds database support &nbsp;&nbsp;&nbsp; 2) Registers controller services in the DI container &nbsp;&nbsp;&nbsp; 3) Configures Swagger &nbsp;&nbsp;&nbsp; 4) Starts the web server

✅ **Answer: 2) Registers controller services in the DI container**

---

## 🟡 Medium Level

**Q8. Which folder is responsible for abstracting database operations using patterns like Repository and Unit of Work?**

1) Services/ &nbsp;&nbsp;&nbsp; 2) Controllers/ &nbsp;&nbsp;&nbsp; 3) Repositories/ &nbsp;&nbsp;&nbsp; 4) Middleware/

✅ **Answer: 3) Repositories/**

---

**Q9. What environment variable controls which `appsettings.{Environment}.json` file is loaded?**

1) DOTNET_ENV &nbsp;&nbsp;&nbsp; 2) APP_ENV &nbsp;&nbsp;&nbsp; 3) ASPNETCORE_ENVIRONMENT &nbsp;&nbsp;&nbsp; 4) RUNTIME_ENV

✅ **Answer: 3) ASPNETCORE_ENVIRONMENT**

---

**Q10. Which folder contains classes used to transfer data between layers — such as request and response models?**

1) Models/ &nbsp;&nbsp;&nbsp; 2) DTOs/ &nbsp;&nbsp;&nbsp; 3) Helpers/ &nbsp;&nbsp;&nbsp; 4) Configuration/

✅ **Answer: 2) DTOs/**

---

**Q11. Which folder is the correct place to put the Entity Framework Core `DbContext` class?**

1) Models/ &nbsp;&nbsp;&nbsp; 2) Services/ &nbsp;&nbsp;&nbsp; 3) Data/ &nbsp;&nbsp;&nbsp; 4) Infrastructure/

✅ **Answer: 3) Data/**

---

**Q12. What is the difference between the `Models/` folder and the `DTOs/` folder?**

1) Both serve the same purpose and can be used interchangeably &nbsp;&nbsp;&nbsp; 2) Models/ holds domain entities (database-mapped); DTOs/ holds objects used for API input/output transfer &nbsp;&nbsp;&nbsp; 3) DTOs/ holds database tables; Models/ holds API responses &nbsp;&nbsp;&nbsp; 4) Models/ is only for MVC, not Web API

✅ **Answer: 2) Models/ holds domain entities (database-mapped); DTOs/ holds objects used for API input/output transfer**

---

**Q13. Which folder contains components that apply cross-cutting logic (like logging or exception handling) globally across all HTTP requests?**

1) Filters/ &nbsp;&nbsp;&nbsp; 2) Services/ &nbsp;&nbsp;&nbsp; 3) Middleware/ &nbsp;&nbsp;&nbsp; 4) Helpers/

✅ **Answer: 3) Middleware/**

---

**Q14. What is the purpose of `app.MapControllers()` in `Program.cs`?**

1) Registers controllers in the DI container &nbsp;&nbsp;&nbsp; 2) Adds Swagger UI &nbsp;&nbsp;&nbsp; 3) Maps controller route attributes to the routing system &nbsp;&nbsp;&nbsp; 4) Builds the application

✅ **Answer: 3) Maps controller route attributes to the routing system**

---

## 🔴 Hard Level

**Q15. In the modern .NET 6+ minimal hosting model, which object is used to register services before the app is built?**

1) WebApplication &nbsp;&nbsp;&nbsp; 2) WebApplicationBuilder &nbsp;&nbsp;&nbsp; 3) IServiceCollection &nbsp;&nbsp;&nbsp; 4) IApplicationBuilder

✅ **Answer: 2) WebApplicationBuilder**

---

**Q16. What would happen if `app.UseAuthentication()` is placed after `app.UseAuthorization()` in `Program.cs`?**

1) No effect — the order of these two does not matter &nbsp;&nbsp;&nbsp; 2) Swagger would stop working &nbsp;&nbsp;&nbsp; 3) Authorization would run before the user identity is established, causing authenticated requests to fail &nbsp;&nbsp;&nbsp; 4) The application would fail to compile

✅ **Answer: 3) Authorization would run before the user identity is established, causing authenticated requests to fail**

---

**Q17. Which of the following best describes the `Filters/` folder compared to `Middleware/`?**

1) Filters apply globally to all requests; Middleware applies only to controller actions &nbsp;&nbsp;&nbsp; 2) Filters execute at the MVC layer and can target specific controllers or actions; Middleware runs in the HTTP pipeline for all requests &nbsp;&nbsp;&nbsp; 3) Both are identical in purpose and functionality &nbsp;&nbsp;&nbsp; 4) Middleware is only for authentication; Filters are only for logging

✅ **Answer: 2) Filters execute at the MVC layer and can target specific controllers or actions; Middleware runs in the HTTP pipeline for all requests**

---

**Q18. Which combination of files is loaded in order when the application starts in a Development environment?**

1) launchSettings.json → Program.cs → appsettings.json &nbsp;&nbsp;&nbsp; 2) appsettings.json → appsettings.Development.json (overrides base) → Program.cs builds the app &nbsp;&nbsp;&nbsp; 3) appsettings.Development.json only — the base file is ignored &nbsp;&nbsp;&nbsp; 4) Program.cs → launchSettings.json → appsettings.Production.json

✅ **Answer: 2) appsettings.json → appsettings.Development.json (overrides base) → Program.cs builds the app**

---

---

# 3. MCQ – OPTIONS VERTICAL

---

## 🟢 Easy Level

**Q1. Which file is used to configure services and the middleware pipeline in modern .NET 6+?**

1) appsettings.json

2) WeatherForecast.cs

3) Program.cs

4) launchSettings.json

✅ **Answer: 3) Program.cs**

---

**Q2. Which folder contains domain entity classes that map to database tables?**

1) Controllers/

2) DTOs/

3) Middleware/

4) Models/

✅ **Answer: 4) Models/**

---

**Q3. What does `app.UseHttpsRedirection()` do in `Program.cs`?**

1) Enables Swagger documentation

2) Redirects all HTTP requests to HTTPS

3) Starts the web server

4) Maps controller routes

✅ **Answer: 2) Redirects all HTTP requests to HTTPS**

---

**Q4. Which attribute marks a class as an API controller in ASP.NET Core?**

1) [Controller]

2) [Route]

3) [ApiController]

4) [HttpGet]

✅ **Answer: 3) [ApiController]**

---

**Q5. Which folder stores static files and assets such as HTML, CSS, and images?**

1) Properties/

2) wwwroot/

3) Scripts/

4) Logs/

✅ **Answer: 2) wwwroot/**

---

**Q6. What is the purpose of `app.Run()` at the end of `Program.cs`?**

1) Registers all services

2) Applies database migrations

3) Starts the web server and begins listening for requests

4) Loads appsettings.json

✅ **Answer: 3) Starts the web server and begins listening for requests**

---

## 🟡 Medium Level

**Q7. Where should business logic such as calculating totals, sending emails, and applying rules be placed?**

1) Controllers/

2) Models/

3) Services/

4) Repositories/

✅ **Answer: 3) Services/**

---

**Q8. Which folder holds strongly-typed classes that represent sections in `appsettings.json`?**

1) Helpers/

2) Configuration/

3) Extensions/

4) Validators/

✅ **Answer: 2) Configuration/**

---

**Q9. What is the purpose of the `Extensions/` folder in a Web API project?**

1) To hold NuGet package downloads

2) To store database migration scripts

3) To contain extension methods that simplify service registration and pipeline setup

4) To define custom HTTP attributes

✅ **Answer: 3) To contain extension methods that simplify service registration and pipeline setup**

---

**Q10. Where should a custom global exception handler that catches all unhandled errors be placed?**

1) Controllers/

2) Services/

3) Filters/ or Middleware/

4) Configuration/

✅ **Answer: 3) Filters/ or Middleware/**

---

**Q11. Which folder is the correct location for Entity Framework Core migration files?**

1) Data/

2) Scripts/

3) Migrations/

4) Infrastructure/

✅ **Answer: 3) Migrations/**

---

**Q12. In `Program.cs`, which line makes Swagger available only during development?**

1) `app.UseSwagger();`

2) `builder.Services.AddSwaggerGen();`

3) `if (app.Environment.IsDevelopment()) { app.UseSwagger(); app.UseSwaggerUI(); }`

4) `app.MapControllers();`

✅ **Answer: 3) `if (app.Environment.IsDevelopment()) { app.UseSwagger(); app.UseSwaggerUI(); }`**

---

## 🔴 Hard Level

**Q13. A developer places all business logic directly inside controller actions instead of using a `Services/` layer. What is the main problem with this approach?**

1) Controllers cannot call the database without a service layer

2) It violates separation of concerns — business logic becomes tightly coupled to the HTTP layer, making it hard to test and reuse

3) The application will not compile without a Services folder

4) HTTP status codes cannot be returned from controllers with embedded logic

✅ **Answer: 2) It violates separation of concerns — business logic becomes tightly coupled to the HTTP layer, making it hard to test and reuse**

---

**Q14. Why should domain `Models/` (entities) not be returned directly from API endpoints instead of `DTOs/`?**

1) Models cannot be serialized to JSON

2) Returning entities exposes the database schema, can cause circular reference errors, and tightly couples the API contract to the database structure

3) Entity Framework requires entities to remain in the Data layer

4) DTOs are faster to serialize than models

✅ **Answer: 2) Returning entities exposes the database schema, can cause circular reference errors, and tightly couples the API contract to the database structure**

---

**Q15. Which of the following correctly describes Dependency Injection (DI) registration in `Program.cs`?**

1) Services are instantiated manually inside each controller constructor

2) `builder.Services.AddScoped<IStudentService, StudentService>()` registers `StudentService` so it is automatically injected wherever `IStudentService` is required

3) DI is only used for database contexts, not for custom services

4) Services registered in `Program.cs` are only available inside `Middleware/`

✅ **Answer: 2) `builder.Services.AddScoped<IStudentService, StudentService>()` registers `StudentService` so it is automatically injected wherever `IStudentService` is required**

---

**Q16. A team stores all code (data access, business logic, API handling) inside a single `Controllers/` folder. Which principle does this violate?**

1) Open/Closed Principle

2) Interface Segregation Principle

3) Separation of Concerns — each layer should have one responsibility; mixing all logic in controllers makes code untestable and unmaintainable

4) Liskov Substitution Principle

✅ **Answer: 3) Separation of Concerns — each layer should have one responsibility; mixing all logic in controllers makes code untestable and unmaintainable**

---

---

# 4. CODE-BASED MCQ (Question in Code, Options in Normal Text)

---

## 🟢 Easy Level

**Q1. What does the following code in `Program.cs` register?**
```csharp
builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();
```

1) Registers database context, authentication, and logging

2) Registers controllers for routing, API endpoint discovery, and Swagger documentation generation

3) Registers middleware for HTTPS, CORS, and authorization

4) Registers background services and hosted workers

✅ **Answer: 2) Registers controllers for routing, API endpoint discovery, and Swagger documentation generation**

---

**Q2. What does the `[Route("[controller]")]` attribute do in the following controller?**
```csharp
[ApiController]
[Route("[controller]")]
public class StudentsController : ControllerBase
{
    [HttpGet]
    public IActionResult GetAll() => Ok(_service.GetAll());
}
```

1) It sets the route to a fixed path `/controller`

2) It sets the route to `/api`

3) It dynamically sets the route to `/students` based on the controller class name (minus "Controller")

4) It disables automatic routing for the controller

✅ **Answer: 3) It dynamically sets the route to `/students` based on the controller class name (minus "Controller")**

---

**Q3. What type of value does this `appsettings.json` section store, and how is it accessed?**
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=SchoolDB;"
  }
}
```

1) A Swagger UI URL accessed via `app.UseSwagger()`

2) A database connection string accessed in code via `builder.Configuration.GetConnectionString("DefaultConnection")`

3) An API key accessed via `HttpContext.Request.Headers`

4) A logging configuration read automatically by the logger

✅ **Answer: 2) A database connection string accessed in code via `builder.Configuration.GetConnectionString("DefaultConnection")`**

---

**Q4. What is the correct folder to place the following class in?**
```csharp
public class Student
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string Email { get; set; }
}
```

1) Controllers/ — because it handles student data

2) DTOs/ — because it is used for request/response transfer

3) Models/ — because it represents a domain entity

4) Services/ — because it contains business properties

✅ **Answer: 3) Models/ — because it represents a domain entity**

---

**Q5. What does the following middleware line do when a request comes in?**
```csharp
app.UseHttpsRedirection();
```

1) Generates an HTTPS certificate automatically

2) Redirects any plain HTTP request to the equivalent HTTPS URL

3) Blocks all requests that do not have an API key

4) Enables cross-origin requests from any domain

✅ **Answer: 2) Redirects any plain HTTP request to the equivalent HTTPS URL**

---

## 🟡 Medium Level

**Q6. Which folder should the following class belong to, and why?**
```csharp
public class CreateStudentRequest
{
    [Required]
    public string Name { get; set; }

    [EmailAddress]
    public string Email { get; set; }
}
```

1) Models/ — because it represents a domain entity

2) DTOs/Request/ — because it is used to receive and validate client input, not as a database entity

3) Validators/ — because it has validation attributes

4) Controllers/ — because it is used by controller actions

✅ **Answer: 2) DTOs/Request/ — because it is used to receive and validate client input, not as a database entity**

---

**Q7. What is the issue with the following `Program.cs` middleware order?**
```csharp
app.UseAuthorization();
app.UseAuthentication();
app.MapControllers();
```

1) `MapControllers()` must come before both authentication and authorization

2) `UseAuthorization()` is placed before `UseAuthentication()` — authorization runs before the user identity is set, causing all secured endpoints to fail

3) Swagger middleware is missing

4) There is no issue — the order of these two lines does not matter

✅ **Answer: 2) `UseAuthorization()` is placed before `UseAuthentication()` — authorization runs before the user identity is set, causing all secured endpoints to fail**

---

**Q8. What layer does the following class belong to and what folder should it be placed in?**
```csharp
public class StudentService : IStudentService
{
    private readonly IStudentRepository _repo;

    public StudentService(IStudentRepository repo) => _repo = repo;

    public Student GetById(int id) => _repo.GetById(id);
}
```

1) Data access layer — place in Repositories/

2) Business logic layer — place in Services/

3) Presentation layer — place in Controllers/

4) Configuration layer — place in Configuration/

✅ **Answer: 2) Business logic layer — place in Services/**

---

**Q9. What does the following code in `Program.cs` achieve?**
```csharp
builder.Services.AddScoped<IStudentService, StudentService>();
builder.Services.AddScoped<IStudentRepository, StudentRepository>();
```

1) Creates instances of StudentService and StudentRepository at application startup permanently

2) Registers the service and repository with the DI container so they are automatically injected per request scope

3) Imports the StudentService and StudentRepository namespaces

4) Registers them as singleton instances shared across all requests

✅ **Answer: 2) Registers the service and repository with the DI container so they are automatically injected per request scope**

---

**Q10. What does the following `appsettings.Development.json` override achieve?**
```json
// appsettings.json
{ "Logging": { "LogLevel": { "Default": "Information" } } }

// appsettings.Development.json
{ "Logging": { "LogLevel": { "Default": "Debug" } } }
```

1) Both files are loaded and both log levels apply simultaneously

2) The Development file overrides the base file, so log level becomes "Debug" when running in Development environment

3) The base file overrides the Development file

4) The application throws an error because the same key is defined twice

✅ **Answer: 2) The Development file overrides the base file, so log level becomes "Debug" when running in Development environment**

---

## 🔴 Hard Level

**Q11. A developer writes the following code. What clean architecture principle is violated?**
```csharp
[HttpGet("{id}")]
public IActionResult GetStudent(int id)
{
    var student = _dbContext.Students.FirstOrDefault(s => s.Id == id);
    if (student == null) return NotFound();
    student.LastAccessed = DateTime.Now;
    _dbContext.SaveChanges();
    return Ok(student);
}
```

1) The action uses the wrong HTTP method

2) The controller directly accesses `DbContext` and modifies data — violating separation of concerns by mixing data access and business logic into the presentation layer

3) `FirstOrDefault` should not be used in API controllers

4) The status codes are incorrect

✅ **Answer: 2) The controller directly accesses `DbContext` and modifies data — violating separation of concerns by mixing data access and business logic into the presentation layer**

---

**Q12. The following code is placed in `Program.cs`. What pattern does it demonstrate and what benefit does it provide?**
```csharp
builder.Services.Configure<JwtSettings>(
    builder.Configuration.GetSection("JwtSettings"));
```

1) It hardcodes JWT settings directly in code to avoid reading from files

2) It implements the Options pattern — binding a configuration section to a strongly-typed class, enabling safe and IntelliSense-friendly access to settings

3) It disables JWT authentication and uses API keys instead

4) It registers JwtSettings as a singleton service in the DI container

✅ **Answer: 2) It implements the Options pattern — binding a configuration section to a strongly-typed class, enabling safe and IntelliSense-friendly access to settings**

---

**Q13. What is wrong with the following approach for returning a student from a controller?**
```csharp
[HttpGet("{id}")]
public IActionResult GetStudent(int id)
{
    Student student = _repo.GetById(id);
    return Ok(student); // Returning the domain entity directly
}
```

1) The return type should be `void`

2) Returning the domain entity directly exposes the database schema, can include navigation properties causing circular references, and tightly couples the API contract to the data model — a DTO should be returned instead

3) `Ok()` cannot accept a model class as a parameter

4) The method should use `[HttpPost]` for retrieving by ID

✅ **Answer: 2) Returning the domain entity directly exposes the database schema, can include navigation properties causing circular references, and tightly couples the API contract to the data model — a DTO should be returned instead**

---

**Q14. What does the following custom middleware do, and which folder should it be placed in?**
```csharp
public class RequestLoggingMiddleware
{
    private readonly RequestDelegate _next;

    public RequestLoggingMiddleware(RequestDelegate next) => _next = next;

    public async Task InvokeAsync(HttpContext context)
    {
        Console.WriteLine($"Request: {context.Request.Method} {context.Request.Path}");
        await _next(context);
        Console.WriteLine($"Response: {context.Response.StatusCode}");
    }
}
```

1) It is a filter that runs only before controller actions — place in Filters/

2) It is custom middleware that logs every HTTP request method, path, and response status code for all requests — place in Middleware/

3) It is a service that should be registered in Services/

4) It is a controller helper that should be placed in Helpers/

✅ **Answer: 2) It is custom middleware that logs every HTTP request method, path, response status code for all requests — place in Middleware/**

---

---

# 5. CODE-BASED MCQ – Question in Code + Options in Code

---

## 🟢 Easy Level

**Q1. Which option correctly defines a `Program.cs` that registers controllers and starts the app?**

```csharp
// Complete the minimal Program.cs setup
```

**1)**
```csharp
var app = WebApplication.Create(args);
app.Run();
```

**2)**
```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
var app = builder.Build();
app.MapControllers();
app.Run();
```

**3)**
```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();
app.Run();
```

**4)**
```csharp
WebApplication.CreateBuilder(args).Build().Run();
```

✅ **Answer: 2)**
```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();  // Register controller services
var app = builder.Build();
app.MapControllers();               // Map attribute routes
app.Run();                          // Start the server
```

---

**Q2. Which option correctly defines a Web API controller for managing students?**

```csharp
// Create a basic students controller
```

**1)**
```csharp
public class StudentsController : Controller
{
    public IActionResult Index() => View();
}
```

**2)**
```csharp
[ApiController]
[Route("api/[controller]")]
public class StudentsController : ControllerBase
{
    [HttpGet]
    public IActionResult GetAll() => Ok("Students list");
}
```

**3)**
```csharp
public class StudentsController
{
    public string GetAll() => "Students list";
}
```

**4)**
```csharp
[Route("students")]
public class StudentsController : Controller
{
    [HttpGet] public IActionResult GetAll() => View();
}
```

✅ **Answer: 2)**
```csharp
[ApiController]                    // Enables API-specific behaviors
[Route("api/[controller]")]        // Route: /api/students
public class StudentsController : ControllerBase  // No View support needed
{
    [HttpGet]
    public IActionResult GetAll() => Ok("Students list");
}
```

---

**Q3. Which option correctly reads a value from `appsettings.json` inside a controller?**

```csharp
// appsettings.json has: { "AppName": "SchoolAPI" }
// Read this value in a controller
```

**1)**
```csharp
public IActionResult GetName()
{
    var name = Environment.GetEnvironmentVariable("AppName");
    return Ok(name);
}
```

**2)**
```csharp
public class InfoController : ControllerBase
{
    private readonly IConfiguration _config;
    public InfoController(IConfiguration config) => _config = config;

    [HttpGet("name")]
    public IActionResult GetName() => Ok(_config["AppName"]);
}
```

**3)**
```csharp
public IActionResult GetName()
{
    var name = File.ReadAllText("appsettings.json");
    return Ok(name);
}
```

**4)**
```csharp
public IActionResult GetName()
{
    return Ok(AppSettings.AppName);
}
```

✅ **Answer: 2)**
```csharp
private readonly IConfiguration _config;
public InfoController(IConfiguration config) => _config = config;
// IConfiguration is injected via DI — no manual file reading needed
// Access with: _config["AppName"] or _config.GetSection("...")
```

---

**Q4. Which option correctly places the class in the right folder based on its purpose?**

```csharp
// This class transfers student data from the API to the client
public class StudentResponse
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string Email { get; set; }
}
```

**1)**
```csharp
// Place in: Models/Student.cs
```

**2)**
```csharp
// Place in: Controllers/StudentResponse.cs
```

**3)**
```csharp
// Place in: DTOs/Response/StudentResponse.cs
```

**4)**
```csharp
// Place in: Data/StudentResponse.cs
```

✅ **Answer: 3)**
```csharp
// Place in: DTOs/Response/StudentResponse.cs
// This is a response DTO — it carries data to the client
// It is NOT a domain entity (Models/) or database class (Data/)
// DTOs/Response/ is the correct location for outbound API response shapes
```

---

**Q5. Which option correctly defines the middleware pipeline order in `Program.cs`?**

```csharp
// Arrange: HTTPS redirect, Authentication, Authorization, Map controllers
```

**1)**
```csharp
app.UseAuthorization();
app.UseAuthentication();
app.UseHttpsRedirection();
app.MapControllers();
```

**2)**
```csharp
app.MapControllers();
app.UseHttpsRedirection();
app.UseAuthentication();
app.UseAuthorization();
```

**3)**
```csharp
app.UseHttpsRedirection();
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
```

**4)**
```csharp
app.UseAuthentication();
app.MapControllers();
app.UseAuthorization();
app.UseHttpsRedirection();
```

✅ **Answer: 3)**
```csharp
app.UseHttpsRedirection();   // 1. Redirect HTTP → HTTPS
app.UseAuthentication();     // 2. Identify WHO the user is
app.UseAuthorization();      // 3. Check what they are ALLOWED to do
app.MapControllers();        // 4. Route to the correct controller action
// Order matters — auth must be established before authorization checks run
```

---

## 🟡 Medium Level

**Q6. Which option correctly demonstrates constructor injection of a service in a controller?**

```csharp
// Inject IStudentService into StudentsController
```

**1)**
```csharp
public class StudentsController : ControllerBase
{
    [HttpGet("{id}")]
    public IActionResult Get(int id)
    {
        var svc = new StudentService(); // ❌ Manual instantiation
        return Ok(svc.GetById(id));
    }
}
```

**2)**
```csharp
[ApiController]
[Route("api/[controller]")]
public class StudentsController : ControllerBase
{
    private readonly IStudentService _service;

    public StudentsController(IStudentService service) => _service = service;

    [HttpGet("{id}")]
    public IActionResult Get(int id) => Ok(_service.GetById(id));
}
```

**3)**
```csharp
public class StudentsController : ControllerBase
{
    public IActionResult Get(int id)
    {
        var service = HttpContext.RequestServices.GetService<IStudentService>();
        return Ok(service.GetById(id));
    }
}
```

**4)**
```csharp
public class StudentsController : ControllerBase
{
    public static IStudentService Service = new StudentService();

    [HttpGet("{id}")]
    public IActionResult Get(int id) => Ok(Service.GetById(id));
}
```

✅ **Answer: 2)**
```csharp
public StudentsController(IStudentService service) => _service = service;
// DI container automatically provides IStudentService
// Requires registration: builder.Services.AddScoped<IStudentService, StudentService>()
// Constructor injection is the recommended pattern — not manual instantiation
```

---

**Q7. Which option correctly separates responsibilities across the right folders?**

```csharp
// Task: Get a student by ID with proper layering
```

**1) Everything in the controller:**
```csharp
[HttpGet("{id}")]
public IActionResult Get(int id)
{
    var student = _dbContext.Students.Find(id); // DB access in controller ❌
    return Ok(student);
}
```

**2) Correctly layered:**
```csharp
// Controllers/StudentsController.cs
[HttpGet("{id}")]
public IActionResult Get(int id) => Ok(_service.GetById(id));

// Services/StudentService.cs
public StudentResponse GetById(int id)
{
    var student = _repo.GetById(id);
    return new StudentResponse { Id = student.Id, Name = student.Name };
}

// Repositories/StudentRepository.cs
public Student GetById(int id) => _db.Students.Find(id);
```

**3) Service calling controller:**
```csharp
// Services/StudentService.cs
public IActionResult GetById(int id) // ❌ Services should not return IActionResult
{
    return new OkObjectResult(_repo.GetById(id));
}
```

**4) Repository with business logic:**
```csharp
// Repositories/StudentRepository.cs
public Student GetById(int id)
{
    var student = _db.Students.Find(id);
    student.LastViewed = DateTime.Now; // ❌ Business logic in repository
    _db.SaveChanges();
    return student;
}
```

✅ **Answer: 2)**
```csharp
// Controller  → calls Service (returns DTO)
// Service     → applies logic, calls Repository, maps to DTO
// Repository  → only data access, no business logic
// Each layer has ONE responsibility — this is the correct separation
```

---

**Q8. Which option correctly reads a strongly-typed configuration section from `appsettings.json`?**

```csharp
// appsettings.json:
// { "JwtSettings": { "SecretKey": "abc123", "ExpiryMinutes": 60 } }

public class JwtSettings
{
    public string SecretKey { get; set; }
    public int ExpiryMinutes { get; set; }
}
```

**1)**
```csharp
var secret = builder.Configuration["JwtSettings:SecretKey"];
// Access individual keys as strings — not strongly typed
```

**2)**
```csharp
builder.Services.Configure<JwtSettings>(
    builder.Configuration.GetSection("JwtSettings"));
// Strongly-typed binding via Options pattern ✅
```

**3)**
```csharp
var settings = JsonSerializer.Deserialize<JwtSettings>(
    File.ReadAllText("appsettings.json"));
// Manually reading the file — bypasses the configuration system ❌
```

**4)**
```csharp
var settings = new JwtSettings { SecretKey = "abc123", ExpiryMinutes = 60 };
// Hardcoded values — ignores appsettings.json entirely ❌
```

✅ **Answer: 2)**
```csharp
builder.Services.Configure<JwtSettings>(
    builder.Configuration.GetSection("JwtSettings"));
// Binds the "JwtSettings" JSON section to the JwtSettings class
// Inject with IOptions<JwtSettings> in constructors
// Strongly typed — IntelliSense, compile-time safety, no magic strings
```

---

**Q9. Which implementation correctly uses the `Middleware/` folder to handle global exceptions?**

```csharp
// Goal: Catch all unhandled exceptions and return a 500 JSON response
```

**1)**
```csharp
// In every controller action:
try { ... }
catch (Exception ex) { return StatusCode(500, ex.Message); }
// ❌ Repeated try-catch in every action — not centralized
```

**2)**
```csharp
// Middleware/GlobalExceptionMiddleware.cs
public async Task InvokeAsync(HttpContext context)
{
    try { await _next(context); }
    catch (Exception ex)
    {
        context.Response.StatusCode = 500;
        await context.Response.WriteAsJsonAsync(new { error = ex.Message });
    }
}
// Register in Program.cs: app.UseMiddleware<GlobalExceptionMiddleware>();
```

**3)**
```csharp
// In Program.cs only:
app.Use(async (ctx, next) => { await next(); });
// ❌ Empty middleware — no exception handling
```

**4)**
```csharp
// Services/ExceptionService.cs
public void Handle(Exception ex) => Console.WriteLine(ex.Message);
// ❌ A service cannot intercept HTTP pipeline exceptions
```

✅ **Answer: 2)**
```csharp
// Middleware/GlobalExceptionMiddleware.cs — wraps _next() in try-catch
// Catches ALL unhandled exceptions from the entire pipeline
// Returns a consistent JSON error response with HTTP 500
// Register once in Program.cs — applies to every request automatically
```

---

**Q10. Which code correctly demonstrates the difference between `Models/` (entity) and `DTOs/` (transfer object)?**

```csharp
// Scenario: Student entity in DB has a PasswordHash field
// API should return Id and Name only — not PasswordHash
```

**1) Wrong — returning entity directly:**
```csharp
// Models/Student.cs
public class Student { public int Id; public string Name; public string PasswordHash; }

[HttpGet("{id}")]
public IActionResult Get(int id) => Ok(_repo.GetById(id)); // Exposes PasswordHash ❌
```

**2) Correct — entity + separate DTO:**
```csharp
// Models/Student.cs (entity — maps to DB)
public class Student { public int Id; public string Name; public string PasswordHash; }

// DTOs/Response/StudentResponse.cs (DTO — safe for API output)
public class StudentResponse { public int Id; public string Name; }

[HttpGet("{id}")]
public IActionResult Get(int id)
{
    var s = _repo.GetById(id);
    return Ok(new StudentResponse { Id = s.Id, Name = s.Name }); // Safe ✅
}
```

**3) Wrong — DTO used as database entity:**
```csharp
// Using StudentResponse as the EF entity
_dbContext.Set<StudentResponse>().Add(dto); // ❌ DTOs are not DB entities
```

**4) Wrong — combining entity and DTO:**
```csharp
public class Student
{
    public int Id; public string Name; public string PasswordHash;
    public string ToSafeJson() => $"{{id:{Id},name:{Name}}}"; // ❌ Not a proper DTO pattern
}
```

✅ **Answer: 2)**
```csharp
// Models/Student.cs       → full entity with all DB fields (including sensitive ones)
// DTOs/Response/StudentResponse.cs → only safe fields exposed to the client
// Controller maps entity → DTO before returning
// This prevents accidental data leaks and decouples API contract from DB schema
```

---

## 🔴 Hard Level

**Q11. Which implementation correctly demonstrates full layered architecture for creating a student?**

```csharp
// Implement: POST /api/students with proper Controller → Service → Repository layering
```

**1) Incorrect — all logic in controller:**
```csharp
[HttpPost]
public IActionResult Create(CreateStudentRequest req)
{
    var student = new Student { Name = req.Name, Email = req.Email };
    _dbContext.Students.Add(student);
    _dbContext.SaveChanges();
    return CreatedAtAction(nameof(Get), new { id = student.Id }, student);
}
```

**2) Correct — properly layered:**
```csharp
// Controllers/StudentsController.cs
[HttpPost]
public IActionResult Create(CreateStudentRequest req)
{
    var result = _service.Create(req);
    return CreatedAtAction(nameof(Get), new { id = result.Id }, result);
}

// Services/StudentService.cs
public StudentResponse Create(CreateStudentRequest req)
{
    var student = new Student { Name = req.Name, Email = req.Email };
    var saved = _repo.Add(student);
    return new StudentResponse { Id = saved.Id, Name = saved.Name };
}

// Repositories/StudentRepository.cs
public Student Add(Student student)
{
    _db.Students.Add(student);
    _db.SaveChanges();
    return student;
}
```

**3) Incorrect — service returns IActionResult:**
```csharp
// Services/StudentService.cs
public IActionResult Create(CreateStudentRequest req) // ❌ Services should not depend on HTTP
{
    var student = _repo.Add(new Student { Name = req.Name });
    return new CreatedResult("", student);
}
```

**4) Incorrect — repository contains business logic:**
```csharp
// Repositories/StudentRepository.cs
public StudentResponse Add(CreateStudentRequest req) // ❌ Repo should not handle DTOs or logic
{
    if (string.IsNullOrEmpty(req.Name)) throw new Exception("Invalid");
    var student = new Student { Name = req.Name };
    _db.Students.Add(student);
    _db.SaveChanges();
    return new StudentResponse { Id = student.Id, Name = student.Name };
}
```

✅ **Answer: 2)**
```csharp
// Controller  → receives DTO request, calls service, returns 201 with DTO response
// Service     → maps request DTO → entity, applies logic, calls repo, returns response DTO
// Repository  → only adds entity to DB and saves — no DTOs, no business rules
// Each layer has one job — testable, maintainable, and correctly separated
```

---

**Q12. Which code correctly demonstrates registering and using the Options pattern for `appsettings.json` configuration?**

```csharp
// appsettings.json: { "EmailSettings": { "Host": "smtp.mail.com", "Port": 587 } }
public class EmailSettings { public string Host { get; set; } public int Port { get; set; } }
```

**1) Incorrect — magic strings:**
```csharp
public class EmailService
{
    private readonly IConfiguration _config;
    public EmailService(IConfiguration config) => _config = config;
    public void Send() => Console.WriteLine(_config["EmailSettings:Host"]); // ❌ Magic string
}
```

**2) Correct — Options pattern:**
```csharp
// Program.cs
builder.Services.Configure<EmailSettings>(
    builder.Configuration.GetSection("EmailSettings"));

// Services/EmailService.cs
public class EmailService
{
    private readonly EmailSettings _settings;
    public EmailService(IOptions<EmailSettings> options) => _settings = options.Value;
    public void Send() => Console.WriteLine(_settings.Host); // ✅ Strongly typed
}
```

**3) Incorrect — manual file read:**
```csharp
public class EmailService
{
    public void Send()
    {
        var json = File.ReadAllText("appsettings.json"); // ❌ Manual file reading
        var settings = JsonSerializer.Deserialize<EmailSettings>(json);
    }
}
```

**4) Incorrect — hardcoded values:**
```csharp
public class EmailService
{
    private string _host = "smtp.mail.com"; // ❌ Hardcoded — ignores config
    private int _port = 587;
}
```

✅ **Answer: 2)**
```csharp
// Program.cs: Configure<EmailSettings> binds the JSON section to the class
// Service: IOptions<EmailSettings> is injected → options.Value gives the settings
// Strongly typed — no magic strings, IntelliSense supported, easy to test/mock
// Changes to appsettings.json are reflected without code changes
```

---

**Q13. Which implementation correctly adds and uses custom middleware for logging requests?**

```csharp
// Goal: Log method + path for every request; register it in Program.cs
```

**1) Incorrect — middleware not registered:**
```csharp
// Middleware/LoggingMiddleware.cs (defined but never registered)
public class LoggingMiddleware
{
    public async Task InvokeAsync(HttpContext ctx, RequestDelegate next)
    {
        Console.WriteLine(ctx.Request.Path);
        await next(ctx);
    }
}
// Program.cs — missing: app.UseMiddleware<LoggingMiddleware>() ❌
```

**2) Correct — defined and registered:**
```csharp
// Middleware/LoggingMiddleware.cs
public class LoggingMiddleware
{
    private readonly RequestDelegate _next;
    public LoggingMiddleware(RequestDelegate next) => _next = next;

    public async Task InvokeAsync(HttpContext ctx)
    {
        Console.WriteLine($"{ctx.Request.Method} {ctx.Request.Path}");
        await _next(ctx);
    }
}

// Program.cs
app.UseMiddleware<LoggingMiddleware>(); // ✅ Registered in pipeline
app.MapControllers();
```

**3) Incorrect — inline lambda only:**
```csharp
app.Use(async (ctx, next) =>
{
    // No logging implemented
    await next();
});
```

**4) Incorrect — middleware in Services folder:**
```csharp
// Services/LoggingMiddleware.cs ❌ Wrong folder
// Middleware belongs in Middleware/, not Services/
```

✅ **Answer: 2)**
```csharp
// Middleware class: takes RequestDelegate _next in constructor
// InvokeAsync: logs the request, then calls _next(ctx) to continue pipeline
// Program.cs: app.UseMiddleware<LoggingMiddleware>() — must be registered
// Place in Middleware/ folder — correct responsibility and location
```

---

**Q14. Which code correctly demonstrates `IQueryable` (server-side) filtering vs `IEnumerable` (client-side) in a repository?**

```csharp
// Goal: Get all active students from the database efficiently
public class StudentRepository
{
    private readonly AppDbContext _db;
    public StudentRepository(AppDbContext db) => _db = db;
}
```

**1) Inefficient — loads all rows first:**
```csharp
public List<Student> GetActive()
{
    List<Student> all = _db.Students.ToList(); // All rows in memory ❌
    return all.Where(s => s.IsActive).ToList();
}
```

**2) Efficient — filters on database:**
```csharp
public List<Student> GetActive()
{
    return _db.Students
              .Where(s => s.IsActive)  // SQL: WHERE IsActive = 1
              .ToList();               // Execute query ✅
}
```

**3) Worst case — AsEnumerable before filter:**
```csharp
public List<Student> GetActive()
{
    return _db.Students
              .AsEnumerable()          // Forces all rows into memory ❌
              .Where(s => s.IsActive)
              .ToList();
}
```

**4) Correct — full IQueryable pipeline:**
```csharp
public List<Student> GetActiveSorted()
{
    return _db.Students
              .Where(s => s.IsActive)
              .OrderBy(s => s.Name)
              .Select(s => new Student { Id = s.Id, Name = s.Name })
              .ToList(); // Single SQL query ✅
}
```

✅ **Answer: 2)**
```csharp
return _db.Students.Where(s => s.IsActive).ToList();
// IQueryable builds expression tree — WHERE clause sent to SQL server
// SQL: SELECT * FROM Students WHERE IsActive = 1
// Only matching rows are returned — efficient for large tables
// Options 1 and 3 load ALL rows into C# memory before filtering
```

---

**Q15. Which implementation correctly structures `Program.cs` using extension methods from the `Extensions/` folder for clean organization?**

```csharp
// Goal: Move service registration and middleware setup out of Program.cs into extension methods
```

**1) All inline in Program.cs (works but messy for large apps):**
```csharp
builder.Services.AddControllers();
builder.Services.AddSwaggerGen();
builder.Services.AddDbContext<AppDbContext>(...);
builder.Services.AddScoped<IStudentService, StudentService>();
builder.Services.AddScoped<IStudentRepository, StudentRepository>();
// ... grows indefinitely ❌
```

**2) Correct — using extension methods:**
```csharp
// Extensions/ServiceExtensions.cs
public static class ServiceExtensions
{
    public static void AddApplicationServices(this IServiceCollection services)
    {
        services.AddScoped<IStudentService, StudentService>();
        services.AddScoped<IStudentRepository, StudentRepository>();
    }
}

// Program.cs — clean and readable ✅
builder.Services.AddControllers();
builder.Services.AddApplicationServices();
var app = builder.Build();
app.MapControllers();
app.Run();
```

**3) Incorrect — extension method in Controllers folder:**
```csharp
// Controllers/ServiceExtensions.cs ❌
// Extension methods for DI setup belong in Extensions/, not Controllers/
```

**4) Incorrect — registering services inside a controller:**
```csharp
public class StudentsController : ControllerBase
{
    public StudentsController()
    {
        // Manually newing up services ❌
        _service = new StudentService(new StudentRepository(new AppDbContext()));
    }
}
```

✅ **Answer: 2)**
```csharp
// Extensions/ServiceExtensions.cs encapsulates related service registrations
// Program.cs calls builder.Services.AddApplicationServices() — one clean line
// Follows Open/Closed Principle — add new services in extension method, not in Program.cs
// Keeps Program.cs short, readable, and focused on pipeline setup only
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

*Chapter: Understanding Project Structure and Key Files | Pages: Key Files · Folder Structure*
*Course: .NET Core Web API | Generated: May 2026*
