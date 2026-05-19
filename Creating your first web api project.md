# .NET Core Web API – Question Bank
### Chapter: Creating Your First Web API Project | Pages: Project Setup · Run API

---

## 📊 Total Questions Summary

| # | Question Type | Easy | Medium | Hard | Total |
|---|---|:---:|:---:|:---:|:---:|
| 1 | Descriptive (with Answer) | 6 | 6 | 4 | **16** |
| 2 | MCQ – Options Horizontal | 7 | 7 | 4 | **18** |
| 3 | MCQ – Options Vertical | 6 | 6 | 4 | **16** |
| 4 | Code-Based MCQ (Code Question, Text Options) | 5 | 5 | 4 | **14** |
| 5 | Code-Based MCQ (Code Question, Code Options) | 5 | 5 | 5 | **15** |
| | **Grand Total** | **29** | **29** | **21** | **79** |

---

# 1. Descriptive Type Questions (with Answers)

---

## 🟢 Easy Level

**Q1. What is Swagger and why is it useful in Web API development?**

**Answer:** Swagger auto-generates interactive documentation for a Web API and lets you test endpoints directly from the browser at `/swagger`. It reads controllers, routes, and models to produce a visual UI — eliminating the need for manual documentation or Postman for quick testing.

---

**Q2. What is the purpose of the `dotnet build` command?**

**Answer:** `dotnet build` compiles C# source code, resolves NuGet packages, and outputs compiled DLL files. It validates the code for errors without running the application — useful for catching issues early before executing.

---

**Q3. What is the difference between the Controller-Based and Minimal API templates in ASP.NET Core?**

**Answer:** Controller-Based uses the MVC pattern with separate controller classes — ideal for large enterprise apps. Minimal API defines all endpoints directly in `Program.cs` using `app.MapGet()` / `app.MapPost()` — better for microservices and small APIs with less boilerplate.

---

**Q4. What is `Program.cs` and what role does it play in a .NET Web API project?**

**Answer:** `Program.cs` is the entry point of a .NET Web API app. It has two sections: (1) service registration — adding controllers, Swagger, etc. via `builder.Services`, and (2) middleware pipeline — configuring request processing using `app.Use...()` methods and `app.MapControllers()`.

---

**Q5. What command is used to create a new Controller-Based Web API project using the .NET CLI?**

**Answer:** `dotnet new webapi --use-controllers` creates a Controller-Based Web API project. It generates the `Controllers` folder, `Program.cs`, `appsettings.json`, `launchSettings.json`, and a sample `WeatherForecastController.cs`.

---

**Q6. What is the default folder structure generated when you create a Controller-Based Web API project?**

**Answer:** The default structure includes: `Controllers/` (WeatherForecastController.cs), `Properties/` (launchSettings.json), `appsettings.json`, `appsettings.Development.json`, `Program.cs`, `WeatherForecast.cs` (sample model), and the `.csproj` project file.

---

## 🟡 Medium Level

**Q7. What are the three steps required to set up Swagger in a .NET 9 Web API project?**

**Answer:**
1. Install the package: `dotnet add package Swashbuckle.AspNetCore --version 6.6.2`
2. Register services in `Program.cs`: `builder.Services.AddEndpointsApiExplorer()` and `builder.Services.AddSwaggerGen()` — before `builder.Build()`.
3. Add middleware: `app.UseSwagger()` and `app.UseSwaggerUI()` inside the `if (app.Environment.IsDevelopment())` block. Swagger UI loads at `/swagger`.

---

**Q8. What are the advantages and disadvantages of the Controller-Based Web API template?**

**Answer:**
- **Advantages:** Clean separation of concerns, easy unit testing, scales well for large apps, familiar MVC pattern, full support for filters and validation attributes.
- **Disadvantages:** More boilerplate code, steeper learning curve for beginners, slightly higher memory usage compared to Minimal APIs.

---

**Q9. How does the middleware pipeline work in `Program.cs`, and why does order matter?**

**Answer:** HTTP requests flow through middleware components top-to-bottom in the order added; responses flow back in reverse. Order matters because each middleware depends on the previous — e.g., `UseHttpsRedirection()` must come before `UseAuthorization()`, which must come before `MapControllers()`. Wrong order can allow unauthenticated requests to reach controllers.

---

**Q10. What is the difference between `dotnet build` and `dotnet run`, and when would you use each?**

**Answer:**
- `dotnet build`: Compiles code and produces binaries without running the app. Use it in CI/CD pipelines or to verify code compiles before publishing.
- `dotnet run`: Compiles (if changed) and immediately starts the app. Use it during local development for quick testing.

---

**Q11. What are the advantages of Minimal APIs over Controller-Based APIs?**

**Answer:**
- **Advantages:** Less boilerplate, faster startup, lower memory usage — ideal for microservices. More modern, functional-style approach.
- **Disadvantages:** Hard to unit test (needs integration tests), and code becomes disorganized in large apps when all routes live in one file.

---

**Q12. What is `launchSettings.json` and what is it used for?**

**Answer:** `launchSettings.json` lives in the `Properties/` folder and defines local launch profiles — including `applicationUrl` (e.g., `https://localhost:5053`), `ASPNETCORE_ENVIRONMENT=Development`, and whether to launch a browser. It is only used during local development and is never deployed to production.

---

## 🔴 Hard Level

**Q13. Why is the Controller-Based template recommended for large enterprise projects over Minimal APIs?**

**Answer:**
- Controllers enforce separation of concerns — one file per resource, separate services and models — making large codebases easier to navigate.
- Each controller action can be individually unit tested with mocked dependencies. Controllers also support rich attribute-based features (filters, model validation, route constraints) that need manual wiring in Minimal APIs.
- Most enterprise teams already know the MVC pattern, reducing onboarding time.

---

**Q14. Explain how the evolution of `Program.cs` from early .NET Core to .NET 6 improved developer productivity.**

**Answer:**
- Early .NET Core required two files — `Program.cs` (Main method + host builder) and `Startup.cs` (ConfigureServices + Configure). Every change required jumping between files.
- .NET 5 introduced top-level statements, removing the explicit `Main` method wrapper. .NET 6 merged both files into a single `Program.cs` using `WebApplication.CreateBuilder()` with implicit usings — reducing ceremony while keeping full functionality.

---

**Q15. What is the significance of the `[ApiController]` and `[Route("api/[controller]")]` attributes on a controller class?**

**Answer:**
- `[ApiController]` enables: (1) automatic 400 Bad Request when ModelState is invalid, and (2) automatic parameter binding inference (`[FromBody]`, `[FromQuery]`, `[FromRoute]`).
- `[Route("api/[controller]")]` sets the base route — the `[controller]` token resolves to the class name minus "Controller" (e.g., `ProductsController` → `/api/products`).

---

**Q16. What is the purpose of the `builder` and `app` objects in `Program.cs`, and how do they differ?**

**Answer:**
- `builder` (`WebApplication.CreateBuilder`): Used before build to register services into the DI container via `builder.Services`. Once done, `builder.Build()` creates the app.
- `app`: Represents the running application — used to configure the HTTP pipeline (`app.Use...()`) and map routes (`app.MapControllers()`).
- In short: **builder = what services exist; app = how requests are handled.**

---

# 2. MCQ – Options Horizontal

---

## 🟢 Easy Level

**Q1. Which command creates a new Controller-Based Web API project?**

1) `dotnet new mvc` &nbsp;&nbsp;&nbsp; 2) `dotnet new console` &nbsp;&nbsp;&nbsp; 3) `dotnet new webapi --use-controllers` &nbsp;&nbsp;&nbsp; 4) `dotnet new web`

✅ **Answer: 3) `dotnet new webapi --use-controllers`**

---

**Q2. What URL is used to access the Swagger UI after running a Web API project?**

1) `https://localhost:port/api` &nbsp;&nbsp;&nbsp; 2) `https://localhost:port/swagger` &nbsp;&nbsp;&nbsp; 3) `https://localhost:port/docs` &nbsp;&nbsp;&nbsp; 4) `https://localhost:port/openapi`

✅ **Answer: 2) `https://localhost:port/swagger`**

---

**Q3. Which file is the entry point of a .NET Web API application?**

1) `appsettings.json` &nbsp;&nbsp;&nbsp; 2) `Startup.cs` &nbsp;&nbsp;&nbsp; 3) `WeatherForecast.cs` &nbsp;&nbsp;&nbsp; 4) `Program.cs`

✅ **Answer: 4) `Program.cs`**

---

**Q4. What does the `dotnet run` command do?**

1) Only compiles the project &nbsp;&nbsp;&nbsp; 2) Only restores NuGet packages &nbsp;&nbsp;&nbsp; 3) Builds and runs the application in one step &nbsp;&nbsp;&nbsp; 4) Publishes the project to a server

✅ **Answer: 3) Builds and runs the application in one step**

---

**Q5. Which template is recommended for large enterprise Web API applications?**

1) Minimal API &nbsp;&nbsp;&nbsp; 2) Console Application &nbsp;&nbsp;&nbsp; 3) Controller-Based Web API &nbsp;&nbsp;&nbsp; 4) Razor Pages

✅ **Answer: 3) Controller-Based Web API**

---

**Q6. Which NuGet package is used to add Swagger to a .NET 9 Web API project?**

1) `Microsoft.OpenApi` &nbsp;&nbsp;&nbsp; 2) `Swashbuckle.AspNetCore` &nbsp;&nbsp;&nbsp; 3) `NSwag.AspNetCore` &nbsp;&nbsp;&nbsp; 4) `Swagger.Net`

✅ **Answer: 2) `Swashbuckle.AspNetCore`**

---

**Q7. What sample controller is generated by default in a new Web API project?**

1) `ProductsController` &nbsp;&nbsp;&nbsp; 2) `HomeController` &nbsp;&nbsp;&nbsp; 3) `WeatherForecastController` &nbsp;&nbsp;&nbsp; 4) `DefaultController`

✅ **Answer: 3) `WeatherForecastController`**

---

## 🟡 Medium Level

**Q8. In `Program.cs`, what is the purpose of `builder.Services.AddControllers()`?**

1) It starts the HTTP server &nbsp;&nbsp;&nbsp; 2) It registers MVC controller services into the DI container &nbsp;&nbsp;&nbsp; 3) It maps all controller routes automatically &nbsp;&nbsp;&nbsp; 4) It enables Swagger documentation

✅ **Answer: 2) It registers MVC controller services into the DI container**

---

**Q9. Which method in `Program.cs` maps all controller routes so the API can receive requests?**

1) `app.UseControllers()` &nbsp;&nbsp;&nbsp; 2) `app.AddControllers()` &nbsp;&nbsp;&nbsp; 3) `app.MapControllers()` &nbsp;&nbsp;&nbsp; 4) `app.RegisterControllers()`

✅ **Answer: 3) `app.MapControllers()`**

---

**Q10. What does the `[Route("api/[controller]")]` attribute do on a controller class?**

1) Enables authentication on the controller &nbsp;&nbsp;&nbsp; 2) Defines the base URL using the class name minus "Controller" &nbsp;&nbsp;&nbsp; 3) Registers the controller as a service &nbsp;&nbsp;&nbsp; 4) Disables Swagger for the controller

✅ **Answer: 2) Defines the base URL using the class name minus "Controller"**

---

**Q11. Which .NET version introduced the minimal hosting model that merged `Program.cs` and `Startup.cs` into one file?**

1) `.NET Core 3.1` &nbsp;&nbsp;&nbsp; 2) `.NET 5` &nbsp;&nbsp;&nbsp; 3) `.NET 6` &nbsp;&nbsp;&nbsp; 4) `.NET 8`

✅ **Answer: 3) `.NET 6`**

---

**Q12. What is the purpose of `launchSettings.json` in a .NET Web API project?**

1) Stores database connection strings &nbsp;&nbsp;&nbsp; 2) Defines launch profiles with URLs and environment variables for local dev &nbsp;&nbsp;&nbsp; 3) Configures production deployment settings &nbsp;&nbsp;&nbsp; 4) Lists all registered NuGet packages

✅ **Answer: 2) Defines launch profiles with URLs and environment variables for local dev**

---

**Q13. Which Minimal API method handles an HTTP GET request?**

1) `app.AddGet()` &nbsp;&nbsp;&nbsp; 2) `app.HandleGet()` &nbsp;&nbsp;&nbsp; 3) `app.RouteGet()` &nbsp;&nbsp;&nbsp; 4) `app.MapGet()`

✅ **Answer: 4) `app.MapGet()`**

---

**Q14. Where should `app.UseSwagger()` and `app.UseSwaggerUI()` be placed in `Program.cs`?**

1) Before `builder.Build()` &nbsp;&nbsp;&nbsp; 2) Inside `builder.Services` registration &nbsp;&nbsp;&nbsp; 3) Inside the `if (app.Environment.IsDevelopment())` block &nbsp;&nbsp;&nbsp; 4) After `app.Run()`

✅ **Answer: 3) Inside the `if (app.Environment.IsDevelopment())` block**

---

## 🔴 Hard Level

**Q15. What behavior does the `[ApiController]` attribute automatically enable on a controller?**

1) Makes the controller generate Swagger docs only &nbsp;&nbsp;&nbsp; 2) Enables automatic 400 responses for invalid models and automatic parameter binding inference &nbsp;&nbsp;&nbsp; 3) Registers the controller into the DI container &nbsp;&nbsp;&nbsp; 4) Adds authentication to every action method

✅ **Answer: 2) Enables automatic 400 responses for invalid models and automatic parameter binding inference**

---

**Q16. Why is the order of middleware in `Program.cs` important?**

1) Middleware order only affects performance, not functionality &nbsp;&nbsp;&nbsp; 2) Middleware executes in order added; incorrect order can bypass security checks or break requests &nbsp;&nbsp;&nbsp; 3) .NET reorders middleware automatically &nbsp;&nbsp;&nbsp; 4) Only the first and last middleware affect the request

✅ **Answer: 2) Middleware executes in order added; incorrect order can bypass security checks or break requests**

---

**Q17. What is the key difference between the `builder` and `app` objects in `Program.cs`?**

1) `builder` runs the app; `app` configures it &nbsp;&nbsp;&nbsp; 2) `builder` registers services into DI before startup; `app` configures the HTTP pipeline after build &nbsp;&nbsp;&nbsp; 3) They are identical objects with different names &nbsp;&nbsp;&nbsp; 4) `app` is only used in Minimal APIs

✅ **Answer: 2) `builder` registers services into DI before startup; `app` configures the HTTP pipeline after build**

---

**Q18. Which scenario is best suited for the Minimal API template rather than Controller-Based?**

1) A large banking app with 50+ endpoints and 10 developers &nbsp;&nbsp;&nbsp; 2) A microservice with 3 lightweight endpoints and minimal business logic &nbsp;&nbsp;&nbsp; 3) An enterprise ERP with complex validation and filters &nbsp;&nbsp;&nbsp; 4) A multi-tenant SaaS app with role-based authorization

✅ **Answer: 2) A microservice with 3 lightweight endpoints and minimal business logic**

---

# 3. MCQ – Options Vertical

---

## 🟢 Easy Level

**Q1. Which folder in a Controller-Based Web API project contains the action method classes?**

1. Models
2. Properties
3. Services
4. Controllers

✅ **Answer: 4) Controllers**

---

**Q2. What is the default output when you run the generated WeatherForecast Web API for the first time?**

1. "Hello, World!"
2. Swagger UI with the WeatherForecast endpoint
3. A blank browser page
4. A 404 Not Found error

✅ **Answer: 2) Swagger UI with the WeatherForecast endpoint**

---

**Q3. Which file stores environment-specific configuration like connection strings?**

1. Program.cs
2. launchSettings.json
3. appsettings.json
4. WeatherForecast.cs

✅ **Answer: 3) appsettings.json**

---

**Q4. What does Swagger use to generate its API documentation automatically?**

1. The database schema
2. The appsettings.json file
3. The NuGet package list
4. The controllers, routes, and models defined in the project

✅ **Answer: 4) The controllers, routes, and models defined in the project**

---

**Q5. Which of the following is a disadvantage of the Minimal API template?**

1. It requires more boilerplate code than Controller-Based APIs
2. It is slower than Controller-Based APIs
3. It can become disorganized in large apps and is harder to unit test
4. It does not support Swagger

✅ **Answer: 3) It can become disorganized in large apps and is harder to unit test**

---

**Q6. What is the correct command to add the Swashbuckle NuGet package to a project?**

1. `dotnet install Swashbuckle.AspNetCore`
2. `dotnet add package Swashbuckle.AspNetCore --version 6.6.2`
3. `dotnet restore Swashbuckle.AspNetCore`
4. `dotnet get Swashbuckle.AspNetCore`

✅ **Answer: 2) `dotnet add package Swashbuckle.AspNetCore --version 6.6.2`**

---

## 🟡 Medium Level

**Q7. In a Controller-Based API, what route does `ProductsController` with `[Route("api/[controller]")]` resolve to?**

1. /api/ProductsController
2. /api/Controller
3. /api/products
4. /products/api

✅ **Answer: 3) /api/products**

---

**Q8. What is the role of `builder.Services.AddEndpointsApiExplorer()` in `Program.cs`?**

1. Registers the database context
2. Enables Swagger to discover and document all API endpoints
3. Starts the HTTP pipeline
4. Maps all controller routes

✅ **Answer: 2) Enables Swagger to discover and document all API endpoints**

---

**Q9. In which .NET version were top-level statements introduced, removing the need for an explicit `Main` method?**

1. .NET Core 3.1
2. .NET 5
3. .NET 6
4. .NET 8

✅ **Answer: 2) .NET 5**

---

**Q10. What does `app.UseHttpsRedirection()` do in the middleware pipeline?**

1. Adds HTTPS certificates to the project
2. Redirects all incoming HTTP requests to HTTPS automatically
3. Enables SSL in the database connection
4. Forces Swagger to use HTTPS URLs only

✅ **Answer: 2) Redirects all incoming HTTP requests to HTTPS automatically**

---

**Q11. Which `Program.cs` method starts the Web API and begins listening for HTTP requests?**

1. app.Build()
2. app.Start()
3. app.Launch()
4. app.Run()

✅ **Answer: 4) app.Run()**

---

**Q12. What type of testing is recommended for Minimal APIs due to difficulty unit testing individual handlers?**

1. Manual testing only
2. Load testing
3. Integration testing
4. Static code analysis

✅ **Answer: 3) Integration testing**

---

## 🔴 Hard Level

**Q13. Why should `app.UseAuthorization()` always be placed after `app.UseAuthentication()` in the middleware pipeline?**

1. Authorization has higher priority than authentication in .NET
2. Authentication must establish the user's identity first before authorization can check permissions
3. The order does not matter — .NET handles this automatically
4. `UseAuthentication()` only works when called after `UseAuthorization()`

✅ **Answer: 2) Authentication must establish the user's identity first before authorization can check permissions**

---

**Q14. What is the main reason `launchSettings.json` is never deployed to a production server?**

1. It contains outdated configuration formats
2. It is a development-only file with local debug settings, port numbers, and env variable overrides irrelevant in production
3. Production servers do not support JSON config files
4. It conflicts with `appsettings.json` in non-development environments

✅ **Answer: 2) It is a development-only file with local debug settings, port numbers, and env variable overrides irrelevant in production**

---

**Q15. Which characteristic makes the Controller-Based template more suitable for team-based development than Minimal APIs?**

1. Controller-Based APIs use less memory
2. Controller-Based APIs have faster startup time
3. Controllers organize code into separate files per resource — easier for multiple devs to work without conflicts
4. Controller-Based APIs do not require Dependency Injection

✅ **Answer: 3) Controllers organize code into separate files per resource — easier for multiple devs to work without conflicts**

---

**Q16. What happens at runtime when `builder.Build()` is called in `Program.cs`?**

1. The application immediately starts listening for HTTP requests
2. All registered services are compiled into a service provider and the host is built — transitioning from config phase to pipeline phase
3. The database migrations are automatically applied
4. Swagger documentation is generated and saved to disk

✅ **Answer: 2) All registered services are compiled into a service provider and the host is built — transitioning from config phase to pipeline phase**

---

# 4. Code-Based MCQ (Code Question, Text Options)

---

## 🟢 Easy Level

**Q1. What does the following command create?**
```bash
dotnet new webapi --use-controllers
```

1. A new Minimal API project with no controllers
2. A new MVC web application with Razor views
3. A new Controller-Based ASP.NET Core Web API project
4. A new console application with HTTP support

✅ **Answer: 3) A new Controller-Based ASP.NET Core Web API project**

---

**Q2. What does the following command do?**
```bash
dotnet build
```

1. Creates a new project from a template
2. Compiles the source code and produces binaries without running the application
3. Runs the application and opens Swagger
4. Publishes the project to a web server

✅ **Answer: 2) Compiles the source code and produces binaries without running the application**

---

**Q3. What is the role of the following line in `Program.cs`?**
```csharp
app.MapControllers();
```

1. Registers controllers into the DI container
2. Enables Swagger for all controllers
3. Maps all controller-defined routes so the API can receive requests
4. Starts the application server

✅ **Answer: 3) Maps all controller-defined routes so the API can receive requests**

---

**Q4. What does the following line add to the application?**
```csharp
builder.Services.AddSwaggerGen();
```

1. Enables the Swagger UI in the browser
2. Installs the Swashbuckle NuGet package
3. Registers the Swagger document generator service into the DI container
4. Automatically documents all database tables

✅ **Answer: 3) Registers the Swagger document generator service into the DI container**

---

**Q5. What will happen when the following code runs and a user visits `/swagger`?**
```csharp
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}
```

1. Swagger is always available regardless of environment
2. Swagger UI is only available when the app runs in the Development environment
3. Swagger will throw an error in production
4. The code has no effect on the Swagger URL

✅ **Answer: 2) Swagger UI is only available when the app runs in the Development environment**

---

## 🟡 Medium Level

**Q6. What does the following attribute combination on a controller class mean?**
```csharp
[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
```

1. The controller handles only POST requests at `/api/orders`
2. The controller is accessible at `/api/orders` with automatic model validation and binding inference enabled
3. The controller is registered as a Singleton in the DI container
4. The controller is only accessible in the Development environment

✅ **Answer: 2) The controller is accessible at `/api/orders` with automatic model validation and binding inference enabled**

---

**Q7. What is wrong with the following `Program.cs` middleware order?**
```csharp
app.MapControllers();
app.UseAuthorization();
app.UseHttpsRedirection();
```

1. `MapControllers()` should be removed entirely
2. `UseHttpsRedirection()` and `UseAuthorization()` must come before `MapControllers()` — requests must be redirected and authorized before reaching controllers
3. `UseAuthorization()` is not a valid middleware method
4. Nothing is wrong — middleware order does not matter

✅ **Answer: 2) `UseHttpsRedirection()` and `UseAuthorization()` must come before `MapControllers()`**

---

**Q8. What does the following Minimal API code define?**
```csharp
app.MapGet("/api/products", async (AppDbContext db) =>
    await db.Products.ToListAsync());
```

1. A POST endpoint that creates a new product
2. A GET endpoint at `/api/products` that retrieves all products asynchronously
3. A DELETE endpoint that removes all products
4. A middleware component that logs all product requests

✅ **Answer: 2) A GET endpoint at `/api/products` that retrieves all products asynchronously**

---

**Q9. What is the combined purpose of the following two lines in `Program.cs`?**
```csharp
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();
```

1. They start the HTTP server and generate API keys
2. They enable Swagger endpoint discovery and register the Swagger document generator into the DI container
3. They configure the database connection and model validation
4. They map all controller routes before the app is built

✅ **Answer: 2) They enable Swagger endpoint discovery and register the Swagger document generator into the DI container**

---

**Q10. What does the following Postman configuration test?**
```
Method: GET
URL: https://localhost:5053/weatherforecast
Headers: none  |  Body: none
```

1. It creates a new weather forecast record
2. It sends a GET request to retrieve weather forecast data from the default sample endpoint
3. It deletes all weather forecast records
4. It tests the Swagger UI configuration

✅ **Answer: 2) It sends a GET request to retrieve weather forecast data from the default sample endpoint**

---

## 🔴 Hard Level

**Q11. What problem does the following incorrect `Program.cs` structure cause?**
```csharp
var app = builder.Build();
builder.Services.AddControllers(); // Added AFTER Build()
app.MapControllers();
app.Run();
```

1. The application will run but controllers will respond slowly
2. Services cannot be registered after `builder.Build()` — the DI container is already built, so controllers will not be available and requests will fail
3. `MapControllers()` will register the services automatically, so there is no problem
4. The application will crash only on the first request

✅ **Answer: 2) Services cannot be registered after `builder.Build()` — the DI container is already built**

---

**Q12. A developer sees the following error when running their project. What is the most likely cause?**
```
InvalidOperationException:
  No service for type 'IProductService' has been registered.
```

1. The `ProductsController` file has a syntax error
2. `IProductService` has not been registered in `builder.Services` in `Program.cs` before `builder.Build()` was called
3. The Swagger configuration is missing
4. The database connection string is invalid

✅ **Answer: 2) `IProductService` has not been registered in `builder.Services` before `builder.Build()` was called**

---

**Q13. What does the `[controller]` token in the following route resolve to at runtime?**
```csharp
[Route("api/[controller]")]
public class CustomerOrdersController : ControllerBase
```

1. /api/CustomerOrdersController
2. /api/Controller
3. /api/customerorders
4. /api/customer

✅ **Answer: 3) /api/customerorders**

---

**Q14. A developer wants Swagger always visible regardless of environment. What is the single fix for the following code?**
```csharp
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}
```

1. Change `IsDevelopment()` to `IsProduction()`
2. Move `app.UseSwagger()` and `app.UseSwaggerUI()` outside the `if` block so they always execute
3. Add `app.UseSwaggerGen()` after the `if` block
4. Add `builder.Services.AddSwaggerAlways()` before `builder.Build()`

✅ **Answer: 2) Move `app.UseSwagger()` and `app.UseSwaggerUI()` outside the `if` block**

---

# 5. Code-Based MCQ (Code Question + Code Options)

---

## 🟢 Easy Level

**Q1. Which command correctly creates a Controller-Based Web API project named `BookStore.Api`?**
```bash
# Goal: Create a controller-based Web API with a specific name
```

**1)**
```bash
dotnet new console -n BookStore.Api
```
**2)** ✅
```bash
dotnet new webapi --use-controllers -n BookStore.Api
```
**3)**
```bash
dotnet new mvc -n BookStore.Api
```
**4)**
```bash
dotnet new minimal -n BookStore.Api
```

✅ **Answer: 2)**

---

**Q2. Which `Program.cs` code correctly enables Swagger only in Development?**
```csharp
// Goal: Enable Swagger UI only when running locally
```

**1)**
```csharp
app.UseSwagger();
app.UseSwaggerUI();
app.Run();
```
**2)**
```csharp
if (app.Environment.IsProduction())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}
```
**3)** ✅
```csharp
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}
```
**4)**
```csharp
builder.Services.UseSwagger();
builder.Services.UseSwaggerUI();
```

✅ **Answer: 3)**

---

**Q3. Which code correctly registers controllers and maps their routes in `Program.cs`?**
```csharp
// Goal: Enable Controller-Based routing in Program.cs
```

**1)**
```csharp
builder.Services.AddControllers();
app.UseControllers();
```
**2)**
```csharp
builder.AddControllers();
app.MapControllers();
```
**3)** ✅
```csharp
builder.Services.AddControllers();
app.MapControllers();
```
**4)**
```csharp
app.AddControllers();
app.MapRoutes();
```

✅ **Answer: 3)**

---

**Q4. Which Minimal API code correctly handles a GET request to retrieve a product by ID?**
```csharp
// Goal: Return a product by ID or 404 if not found
```

**1)**
```csharp
app.MapPost("/api/products/{id}", async (int id, AppDbContext db) =>
    await db.Products.FindAsync(id));
```
**2)** ✅
```csharp
app.MapGet("/api/products/{id}", async (int id, AppDbContext db) =>
    await db.Products.FindAsync(id) is Product p
        ? Results.Ok(p)
        : Results.NotFound());
```
**3)**
```csharp
app.MapGet("/api/products", async (int id, AppDbContext db) =>
    await db.Products.FindAsync(id));
```
**4)**
```csharp
app.MapDelete("/api/products/{id}", async (int id, AppDbContext db) =>
    Results.Ok(await db.Products.FindAsync(id)));
```

✅ **Answer: 2)**

---

**Q5. Which `Program.cs` structure represents the correct middleware order for a basic Web API?**
```csharp
// Goal: Correct middleware pipeline order
```

**1)**
```csharp
app.MapControllers();
app.UseHttpsRedirection();
app.UseAuthorization();
app.Run();
```
**2)** ✅
```csharp
app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();
app.Run();
```
**3)**
```csharp
app.Run();
app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();
```
**4)**
```csharp
app.UseAuthorization();
app.MapControllers();
app.UseHttpsRedirection();
app.Run();
```

✅ **Answer: 2)**

---

## 🟡 Medium Level

**Q6. Which `Program.cs` correctly sets up a full basic Web API with Swagger?**
```csharp
// Goal: Complete minimal working Program.cs with Swagger
```

**1)**
```csharp
var app = builder.Build();
builder.Services.AddControllers();
builder.Services.AddSwaggerGen();
app.UseSwagger();
app.Run();
```
**2)** ✅
```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();
app.Run();
```
**3)**
```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();
builder.Services.AddControllers();
app.MapControllers();
app.Run();
```
**4)**
```csharp
var builder = WebApplication.CreateBuilder(args);
app.UseSwagger();
app.MapControllers();
app.Run();
```

✅ **Answer: 2)**

---

**Q7. A developer tests the default endpoint. Which Postman setup is correct?**
```
# Goal: Test the default WeatherForecast GET endpoint at https://localhost:5053
```

**1)**
```
Method: POST
URL: https://localhost:5053/weatherforecast
Body: { "city": "London" }
```
**2)** ✅
```
Method: GET
URL: https://localhost:5053/weatherforecast
Headers: none  |  Body: none
```
**3)**
```
Method: DELETE
URL: https://localhost:5053/api/weatherforecast/1
```
**4)**
```
Method: GET
URL: https://localhost:5053/swagger/weatherforecast
```

✅ **Answer: 2)**

---

**Q8. Which controller class structure correctly follows Controller-Based Web API conventions?**
```csharp
// Goal: Correct minimal controller structure for a Products API
```

**1)**
```csharp
public class ProductsController
{
    [HttpGet]
    public IActionResult GetAll() => Ok();
}
```
**2)** ✅
```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    [HttpGet]
    public IActionResult GetAll() => Ok();
}
```
**3)**
```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : Controller
{
    public IActionResult Index() => View();
}
```
**4)**
```csharp
public class ProductsController : ControllerBase
{
    public IActionResult GetAll() => Ok();
}
```

✅ **Answer: 2)**

---

**Q9. Which code correctly configures a Postman request for creating a new product?**
```
# Endpoint: POST /api/products at https://localhost:5053
# Product: name="Laptop", price=999.99
```

**1)**
```
Method: GET
URL: https://localhost:5053/api/products
Body: none
```
**2)** ✅
```
Method: POST
URL: https://localhost:5053/api/products
Headers: Content-Type: application/json
Body: { "name": "Laptop", "price": 999.99 }
```
**3)**
```
Method: PUT
URL: https://localhost:5053/api/products
Body (form-data): name=Laptop, price=999.99
```
**4)**
```
Method: POST
URL: https://localhost:5053/api/products/create
Body: none
```

✅ **Answer: 2)**

---

**Q10. Which code shows the correct Minimal API setup for a full CRUD endpoint group?**
```csharp
// Goal: Group all product endpoints under /api/products
```

**1)**
```csharp
app.MapGet("/api/products", () => "all");
app.MapPost("/api/products/create", () => "created");
app.MapDelete("/api/products/remove/{id}", () => "deleted");
```
**2)** ✅
```csharp
var products = app.MapGroup("/api/products");
products.MapGet("/", async (AppDbContext db) => await db.Products.ToListAsync());
products.MapGet("/{id}", async (int id, AppDbContext db) =>
    await db.Products.FindAsync(id) is Product p ? Results.Ok(p) : Results.NotFound());
products.MapPost("/", async (Product p, AppDbContext db) => {
    db.Products.Add(p); await db.SaveChangesAsync();
    return Results.Created($"/api/products/{p.Id}", p);
});
products.MapDelete("/{id}", async (int id, AppDbContext db) => {
    var p = await db.Products.FindAsync(id);
    if (p is null) return Results.NotFound();
    db.Products.Remove(p); await db.SaveChangesAsync();
    return Results.NoContent();
});
```
**3)**
```csharp
app.MapGet("/products", () => { });
app.MapPost("/products", () => { });
app.MapDelete("/products", () => { });
```
**4)**
```csharp
app.MapControllers();
app.MapGroup("/api/products");
```

✅ **Answer: 2)**

---

## 🔴 Hard Level

**Q11. A developer's API returns 404 for every request. Which fix resolves the cause?**
```csharp
// Bug: app.MapControllers() is commented out
app.UseHttpsRedirection();
app.UseAuthorization();
// app.MapControllers();  ← commented out
app.Run();
```

**1)**
```csharp
// Fix: Move AddControllers() after builder.Build()
var app = builder.Build();
builder.Services.AddControllers();
```
**2)** ✅
```csharp
// Fix: Uncomment app.MapControllers()
app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();
app.Run();
```
**3)**
```csharp
// Fix: Replace with app.UseControllers()
app.UseControllers();
```
**4)**
```csharp
// Fix: Add MapControllers() inside IsDevelopment block
if (app.Environment.IsDevelopment())
{
    app.MapControllers();
}
```

✅ **Answer: 2)**

---

**Q12. Which `Program.cs` correctly registers a custom service for constructor injection into controllers?**
```csharp
// IProductService interface and ProductService class are defined
// Goal: Make IProductService injectable in controllers
```

**1)**
```csharp
var app = builder.Build();
app.Services.AddScoped<IProductService, ProductService>();
app.MapControllers();
```
**2)** ✅
```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddScoped<IProductService, ProductService>();
var app = builder.Build();
app.MapControllers();
app.Run();
```
**3)**
```csharp
var builder = WebApplication.CreateBuilder(args);
app.Services.Register<IProductService, ProductService>();
var app = builder.Build();
app.Run();
```
**4)**
```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSingleton(new ProductService());
var app = builder.Build();
app.Run();
```

✅ **Answer: 2)**

---

**Q13. A developer wants the API to return a structured 404 when a product is not found. Which controller action is correct?**

**1)**
```csharp
[HttpGet("{id}")]
public IActionResult Get(int id)
{
    var p = _repo.Get(id);
    return Ok(p); // Returns null if not found
}
```
**2)** ✅
```csharp
[HttpGet("{id}")]
public IActionResult Get(int id)
{
    var p = _repo.Get(id);
    if (p == null)
        return NotFound(new { message = $"Product {id} not found" });
    return Ok(p);
}
```
**3)**
```csharp
[HttpGet("{id}")]
public IActionResult Get(int id)
{
    var p = _repo.Get(id);
    if (p == null) return StatusCode(500, "Product missing");
    return Ok(p);
}
```
**4)**
```csharp
[HttpGet("{id}")]
public IActionResult Get(int id)
{
    return Ok(_repo.Get(id) ?? throw new Exception("Not found"));
}
```

✅ **Answer: 2)**

---

**Q14. Which Postman collection correctly tests all four CRUD operations for a Products API at `https://localhost:5053`?**

**1)**
```
POST /api/products/getAll
POST /api/products/createNew
POST /api/products/updateById
POST /api/products/deleteById
```
**2)** ✅
```
GET    /api/products      → Get all
POST   /api/products      → Create (JSON body)
PUT    /api/products/1    → Update (JSON body)
DELETE /api/products/1    → Delete
```
**3)**
```
GET /products/all
GET /products/create
GET /products/update/1
GET /products/delete/1
```
**4)**
```
GET    /api/products/list
CREATE /api/products/new
EDIT   /api/products/1
REMOVE /api/products/1
```

✅ **Answer: 2)**

---

**Q15. Which `Program.cs` correctly configures a Minimal API with route groups and proper HTTP status codes?**
```csharp
// Goal: Grouped Minimal API routes with correct HTTP responses
```

**1)**
```csharp
app.MapGet("/api/products", () => "products");
app.MapPost("/api/products", () => "created");
app.MapDelete("/api/products/{id}", () => "deleted");
```
**2)** ✅
```csharp
var products = app.MapGroup("/api/products");

products.MapGet("/", async (AppDbContext db) =>
    Results.Ok(await db.Products.ToListAsync()));

products.MapPost("/", async (Product p, AppDbContext db) => {
    db.Products.Add(p);
    await db.SaveChangesAsync();
    return Results.Created($"/api/products/{p.Id}", p);
});

products.MapDelete("/{id}", async (int id, AppDbContext db) => {
    var p = await db.Products.FindAsync(id);
    if (p is null) return Results.NotFound();
    db.Products.Remove(p);
    await db.SaveChangesAsync();
    return Results.NoContent();
});
```
**3)**
```csharp
app.MapGroup("/api/products");
app.MapGet("/", () => { });
app.MapPost("/", () => { });
```
**4)**
```csharp
var products = app.MapGroup("products");
products.MapGet("getAll", () => { });
products.MapPost("createNew", () => { });
```

✅ **Answer: 2)**

---

*Chapter: Creating Your First Web API Project | Pages: Project Setup · Run API*
*Course: .NET Core Web API | Generated: May 2026*
