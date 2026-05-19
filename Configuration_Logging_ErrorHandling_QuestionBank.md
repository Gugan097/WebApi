# Configuration, AppSettings, Logging, and Error Handling – Question Bank
### Chapter: Configuration, AppSettings, Logging, and Error Handling | Pages: Configurations · Logging · Error Handling & Validation

---

# 1. DESCRIPTIVE TYPE (with Answers)

---

## 🟢 Easy Level

**Q1. What is the purpose of `appsettings.json` in ASP.NET Core?**
**Answer:** `appsettings.json` is the default base configuration file in ASP.NET Core that stores application settings such as connection strings, JWT keys, logging levels, and feature toggles. It acts as the foundation configuration source and can be overridden by environment-specific files like `appsettings.Development.json` or `appsettings.Production.json`.

---

**Q2. What are the log levels available in ASP.NET Core and what do they represent?**
**Answer:** ASP.NET Core provides six log levels in order of increasing severity: Trace, Debug, Information, Warning, Error, and Critical. Trace and Debug are used for detailed diagnostics in development, Information tracks normal operations, Warning signals potential issues, Error captures failures affecting functionality, and Critical indicates severe crashes that may halt the application.

---

**Q3. What is Global Exception Handling in ASP.NET Core?**
**Answer:** Global Exception Handling is a centralized mechanism that catches and processes all unhandled exceptions across the entire application in a single place, instead of wrapping every method in try-catch blocks. It ensures consistent error response formats, hides sensitive information from clients in production, and enables centralized logging for all errors.

---

**Q4. What is the Options Pattern in ASP.NET Core?**
**Answer:** The Options Pattern is the recommended way to access configuration settings in ASP.NET Core by binding a configuration section to a strongly-typed C# class and injecting it via `IOptions<T>`. It provides compile-time type checking, built-in validation support, and makes configuration easy to mock and test.

---

**Q5. What are User Secrets in ASP.NET Core and when are they used?**
**Answer:** User Secrets is a development-only feature that stores sensitive configuration values such as passwords and API keys outside the project folder and away from source control. They are managed using `dotnet user-secrets` CLI commands and are automatically loaded in the Development environment, keeping credentials off Git repositories.

---

**Q6. What is `ILogger<T>` and what is it used for?**
**Answer:** `ILogger<T>` is the built-in logging interface in ASP.NET Core injected via dependency injection to write diagnostic messages from controllers and services. It supports multiple log levels and structured logging with named placeholders, making log entries queryable and consistent across the application.

---

## 🟡 Medium Level

**Q7. Explain the difference between `IOptions<T>`, `IOptionsSnapshot<T>`, and `IOptionsMonitor<T>`.**
**Answer:** `IOptions<T>` reads configuration values once at application startup and never reloads them, making it suitable for singleton services where settings remain constant. `IOptionsSnapshot<T>` reloads the configuration on every HTTP request, which is useful for scoped or transient services that need fresh settings per request. `IOptionsMonitor<T>` supports real-time change detection and is safe to use in singleton services; it also exposes an `OnChange` callback that fires immediately whenever the configuration file is modified at runtime.

---

**Q8. How do environment variables override configuration settings in ASP.NET Core?**
**Answer:** Environment variables override configuration by following a naming convention where the colon (`:`) separator used in JSON keys is replaced with a double underscore (`__`). For example, `Jwt:Key` in `appsettings.json` becomes `Jwt__Key` as an environment variable. Environment variables have a higher priority than both `appsettings.json` and environment-specific JSON files, so any value set as an environment variable will override the corresponding JSON value. This approach is the standard method used in Docker containers and cloud deployments to inject secrets and environment-specific settings.

---

**Q9. What is Serilog and how is it configured in an ASP.NET Core application?**
**Answer:** Serilog is a popular structured logging library for .NET that enriches logging with property-based message templates, multiple sink destinations (console, file, database), and rich contextual metadata. It is configured in `Program.cs` using a fluent `LoggerConfiguration` API where the developer sets minimum log levels, adds enrichers like `Enrich.WithMachineName()`, and adds sinks via `WriteTo.Console()` or `WriteTo.File()`. After configuration, the default logging provider is replaced by calling `UseSerilog()` on the host builder, and logs are written by using the same `ILogger<T>` interface as before, so existing code does not need to change.

---

**Q10. What is the difference between Data Annotations and FluentValidation?**
**Answer:** Data Annotations are built-in validation attributes (like `[Required]`, `[Range]`, `[StringLength]`) applied directly on model properties; they are simple and require no extra packages but are limited to single-property rules. FluentValidation uses a separate validator class with a fluent rule-building API (`RuleFor(p => p.Name).NotEmpty().Length(3, 100)`) that keeps validation logic outside the model, supports complex cross-property rules, conditional validation using `When()`, and async validation for database checks. FluentValidation is generally preferred for complex business rules because it is easier to test, extend, and maintain independently of the model.

---

**Q11. What is `ExceptionHandlingMiddleware` and how does it work in the request pipeline?**
**Answer:** `ExceptionHandlingMiddleware` is a custom middleware placed at the very beginning of the ASP.NET Core request pipeline that wraps all downstream middleware calls in a try-catch block. When an unhandled exception bubbles up from any controller or service, the middleware catches it, logs the error using `ILogger`, determines the correct HTTP status code based on the exception type using a switch expression (e.g., `NotFoundException` → 404, `BadRequestException` → 400), and writes a structured JSON error response back to the client. It is registered using `app.UseGlobalExceptionHandler()` as the very first middleware in `Program.cs` to ensure no exception escapes unhandled.

---

**Q12. What is the configuration loading order and priority in ASP.NET Core?**
**Answer:** ASP.NET Core loads configuration from multiple providers in a defined order where later sources override earlier ones. The order from lowest to highest priority is: (1) `appsettings.json` as the base, (2) `appsettings.{Environment}.json` for environment overrides, (3) User Secrets for development only, (4) Environment Variables, and (5) Command-line arguments as the highest priority. This layered system allows a single base configuration file to be progressively overridden per environment or deployment without changing source code, making the application flexible and environment-agnostic.

---

## 🔴 Hard Level

**Q13. Explain the complete configuration pipeline in ASP.NET Core from file definition to usage in code.**
**Answer:** The pipeline starts when `WebApplication.CreateBuilder(args)` is called, which automatically registers multiple configuration providers in priority order: `appsettings.json`, `appsettings.{Environment}.json`, User Secrets (in Development), environment variables, and command-line arguments. Each provider populates a flat key-value dictionary inside `IConfiguration`, where later sources override matching keys from earlier ones. Developers can access values directly via `_configuration["Section:Key"]` for simple lookups, or use `GetSection("Section").Bind(obj)` to map an entire section to a POCO. The recommended Options Pattern goes further: a settings class is registered with `builder.Services.Configure<T>()` or `builder.Services.AddOptions<T>().Bind().ValidateDataAnnotations()`, and ASP.NET Core's DI system injects the strongly-typed class via `IOptions<T>`. Adding `.ValidateOnStart()` forces validation at application startup so configuration errors are caught immediately rather than at runtime when a specific endpoint is first called.

---

**Q14. Describe the three global exception handling approaches in ASP.NET Core and when to use each.**
**Answer:** The first approach is a **Custom Middleware** class (`ExceptionHandlingMiddleware`) that wraps the pipeline in try-catch, maps exception types to HTTP status codes, and returns a custom JSON error body — it offers full control over response format and is the most flexible, making it the recommended approach for most APIs. The second approach is the **Built-in Exception Handler** (`app.UseExceptionHandler()`), which requires less boilerplate and integrates with the built-in pipeline but provides less control over error response structure, making it suitable for simple applications. The third approach is **Problem Details (RFC 7807)** using `builder.Services.AddProblemDetails()`, which returns a machine-readable standardized format with fields like `type`, `title`, `status`, `detail`, and `instance`; this is ideal for public APIs or microservices that must follow API standards for interoperability with external consumers or tooling.

---

**Q15. Explain how Serilog structured logging improves observability compared to plain text logging.**
**Answer:** Plain text logging serializes all context into an unstructured string (e.g., `"Getting product 5"`), making it impossible to programmatically filter by specific values in log aggregation tools. Serilog uses message templates with named placeholders (e.g., `"Getting product {ProductId}"`) so the `ProductId` is stored as a first-class property in the log event alongside the message, enabling tools like Seq, Elasticsearch, or Application Insights to query logs precisely by field value. Serilog enrichers automatically attach metadata such as machine name, environment name, and correlation IDs to every log event without the developer needing to add them manually in each log call. The sink system allows routing different log levels to different destinations simultaneously — for example, sending all Warning-and-above logs to a file while sending Critical logs to an alert system — providing granular control over storage and monitoring. This combination of structured events, automatic enrichment, and multi-sink routing transforms logs from passive text dumps into queryable, actionable diagnostic data.

---

**Q16. Explain the complete flow of request validation in ASP.NET Core using FluentValidation from registration to error response.**
**Answer:** The flow begins by creating a validator class inheriting `AbstractValidator<T>`, where rules are defined using the fluent API (e.g., `RuleFor(p => p.Price).GreaterThan(0).LessThanOrEqualTo(10000)`); complex rules like async database uniqueness checks are supported via `MustAsync()`. In `Program.cs`, `AddFluentValidationAutoValidation()` and `AddValidatorsFromAssemblyContaining<T>()` are called so ASP.NET Core automatically discovers and registers all validator classes in the assembly. When an HTTP request reaches a controller action decorated with `[ApiController]`, the framework automatically invokes the registered validator for the incoming model before the action method body executes. If any rule fails, ASP.NET Core short-circuits the request and returns a `400 Bad Request` response containing all validation error messages grouped by field name, without the action ever running. For cases requiring manual control, `IValidator<T>` can be injected and called explicitly with `await _validator.ValidateAsync(model)`, and the developer can customize the error response by configuring `ApiBehaviorOptions.InvalidModelStateResponseFactory` in `Program.cs`.

---

---

# 2. MCQ – OPTIONS HORIZONTAL

---

## 🟢 Easy Level

**Q1. Which file serves as the base configuration in ASP.NET Core?**

1) appsettings.Development.json &nbsp;&nbsp;&nbsp; 2) web.config &nbsp;&nbsp;&nbsp; 3) appsettings.json &nbsp;&nbsp;&nbsp; 4) config.json

✅ **Answer: 3) appsettings.json**

---

**Q2. Which method retrieves a named connection string from `IConfiguration`?**

1) _configuration.GetValue() &nbsp;&nbsp;&nbsp; 2) _configuration.GetSection() &nbsp;&nbsp;&nbsp; 3) _configuration.GetKey() &nbsp;&nbsp;&nbsp; 4) _configuration.GetConnectionString()

✅ **Answer: 4) _configuration.GetConnectionString()**

---

**Q3. Which configuration source has the highest priority in ASP.NET Core?**

1) Command-line arguments &nbsp;&nbsp;&nbsp; 2) appsettings.json &nbsp;&nbsp;&nbsp; 3) Environment Variables &nbsp;&nbsp;&nbsp; 4) User Secrets

✅ **Answer: 1) Command-line arguments**

---

**Q4. Which interface is injected to access configuration values in ASP.NET Core controllers?**

1) IAppConfig &nbsp;&nbsp;&nbsp; 2) IConfiguration &nbsp;&nbsp;&nbsp; 3) ISettings &nbsp;&nbsp;&nbsp; 4) IConfigurationProvider

✅ **Answer: 2) IConfiguration**

---

**Q5. Which file overrides `appsettings.json` settings when the app runs in Development?**

1) appsettings.Local.json &nbsp;&nbsp;&nbsp; 2) appsettings.Debug.json &nbsp;&nbsp;&nbsp; 3) appsettings.Development.json &nbsp;&nbsp;&nbsp; 4) appsettings.Override.json

✅ **Answer: 3) appsettings.Development.json**

---

**Q6. On Windows, where are User Secrets stored?**

1) Inside the project directory &nbsp;&nbsp;&nbsp; 2) In appsettings.json &nbsp;&nbsp;&nbsp; 3) In a system environment variable &nbsp;&nbsp;&nbsp; 4) %APPDATA%\Microsoft\UserSecrets\

✅ **Answer: 4) %APPDATA%\Microsoft\UserSecrets\**

---

**Q7. Which log level should be used to record general operational messages like "application started"?**

1) Trace &nbsp;&nbsp;&nbsp; 2) Information &nbsp;&nbsp;&nbsp; 3) Debug &nbsp;&nbsp;&nbsp; 4) Warning

✅ **Answer: 2) Information**

---

## 🟡 Medium Level

**Q8. Which `IOptions` interface reloads configuration values on every HTTP request?**

1) IOptionsSnapshot\<T\> &nbsp;&nbsp;&nbsp; 2) IOptions\<T\> &nbsp;&nbsp;&nbsp; 3) IOptionsReloadable\<T\> &nbsp;&nbsp;&nbsp; 4) IOptionsMonitor\<T\>

✅ **Answer: 1) IOptionsSnapshot\<T\>**

---

**Q9. In environment variables, what character replaces the colon (`:`) used in JSON configuration keys?**

1) A single underscore `_` &nbsp;&nbsp;&nbsp; 2) A hyphen `-` &nbsp;&nbsp;&nbsp; 3) A double underscore `__` &nbsp;&nbsp;&nbsp; 4) A period `.`

✅ **Answer: 3) A double underscore `__`**

---

**Q10. Which FluentValidation method checks that a numeric value is greater than zero?**

1) IsPositive() &nbsp;&nbsp;&nbsp; 2) GreaterThan(0) &nbsp;&nbsp;&nbsp; 3) NotZero() &nbsp;&nbsp;&nbsp; 4) MinValue(1)

✅ **Answer: 2) GreaterThan(0)**

---

**Q11. Which Serilog method routes log output to a text file?**

1) Serilog.AddFile() &nbsp;&nbsp;&nbsp; 2) Log.AddSink() &nbsp;&nbsp;&nbsp; 3) WriteTo.Console() &nbsp;&nbsp;&nbsp; 4) WriteTo.File()

✅ **Answer: 4) WriteTo.File()**

---

**Q12. Which HTTP status code does a `NotFoundException` map to in global exception handling?**

1) 404 &nbsp;&nbsp;&nbsp; 2) 400 &nbsp;&nbsp;&nbsp; 3) 500 &nbsp;&nbsp;&nbsp; 4) 401

✅ **Answer: 1) 404**

---

**Q13. Which method in `Program.cs` registers a custom middleware component?**

1) app.AddComponent\<T\>() &nbsp;&nbsp;&nbsp; 2) app.Configure\<T\>() &nbsp;&nbsp;&nbsp; 3) app.UseMiddleware\<T\>() &nbsp;&nbsp;&nbsp; 4) app.RegisterMiddleware\<T\>()

✅ **Answer: 3) app.UseMiddleware\<T\>()**

---

**Q14. Which FluentValidation method applies a rule only when a condition is true?**

1) Unless() &nbsp;&nbsp;&nbsp; 2) When() &nbsp;&nbsp;&nbsp; 3) If() &nbsp;&nbsp;&nbsp; 4) Conditional()

✅ **Answer: 2) When()**

---

## 🔴 Hard Level

**Q15. Which `IOptions` interface supports `OnChange` callbacks for real-time configuration updates in singleton services?**

1) IOptions\<T\> &nbsp;&nbsp;&nbsp; 2) IOptionsSnapshot\<T\> &nbsp;&nbsp;&nbsp; 3) IOptionsReloader\<T\> &nbsp;&nbsp;&nbsp; 4) IOptionsMonitor\<T\>

✅ **Answer: 4) IOptionsMonitor\<T\>**

---

**Q16. Which method in the Options Pattern registration chain validates settings at application startup to fail fast?**

1) ValidateEagerly() &nbsp;&nbsp;&nbsp; 2) ValidateOnStart() &nbsp;&nbsp;&nbsp; 3) EnsureValid() &nbsp;&nbsp;&nbsp; 4) ValidateOnBuild()

✅ **Answer: 2) ValidateOnStart()**

---

**Q17. Which global exception handling approach follows the RFC 7807 standard for machine-readable error responses?**

1) Problem Details &nbsp;&nbsp;&nbsp; 2) Custom Middleware &nbsp;&nbsp;&nbsp; 3) Exception Filter &nbsp;&nbsp;&nbsp; 4) Built-in UseExceptionHandler

✅ **Answer: 1) Problem Details**

---

**Q18. Which Serilog component automatically attaches contextual metadata like machine name to every log event?**

1) Sink &nbsp;&nbsp;&nbsp; 2) Formatter &nbsp;&nbsp;&nbsp; 3) Enricher &nbsp;&nbsp;&nbsp; 4) Provider

✅ **Answer: 3) Enricher**

---

---

# 3. MCQ – OPTIONS VERTICAL

---

## 🟢 Easy Level

**Q1. What does the `[Required]` data annotation do when applied to a model property?**

1) Sets a default value

2) Ensures the field cannot be null or empty when submitted

3) Makes the field read-only

4) Encrypts the field value

✅ **Answer: 2) Ensures the field cannot be null or empty when submitted**

---

**Q2. Where is the Options Pattern typically registered in an ASP.NET Core application?**

1) Inside a controller constructor

2) In appsettings.json

3) In the model class file

4) In `Program.cs` using `builder.Services.Configure<T>()`

✅ **Answer: 4) In `Program.cs` using `builder.Services.Configure<T>()`**

---

**Q3. Which log level is appropriate for recording that a scheduled task completed successfully?**

1) Information

2) Warning

3) Debug

4) Error

✅ **Answer: 1) Information**

---

**Q4. What is the primary role of `app.UseGlobalExceptionHandler()` in the middleware pipeline?**

1) It adds authentication middleware

2) It registers Swagger documentation

3) It registers exception handling middleware to catch unhandled exceptions

4) It configures CORS headers

✅ **Answer: 3) It registers exception handling middleware to catch unhandled exceptions**

---

**Q5. Which CLI command initializes User Secrets for a project?**

1) dotnet secrets-init

2) dotnet user-secrets init

3) dotnet add secret

4) dotnet init-secrets

✅ **Answer: 2) dotnet user-secrets init**

---

**Q6. Which data annotation validates that a numeric value falls within a specified minimum and maximum?**

1) [MinValue]

2) [Between]

3) [StringLength]

4) [Range]

✅ **Answer: 4) [Range]**

---

## 🟡 Medium Level

**Q7. Which `IOptions` interface is the correct choice for a singleton service that needs to react immediately to config file changes?**

1) IOptions\<T\>

2) IOptionsReload\<T\>

3) IOptionsMonitor\<T\>

4) IOptionsSnapshot\<T\>

✅ **Answer: 3) IOptionsMonitor\<T\>**

---

**Q8. What is the purpose of calling `.ValidateDataAnnotations()` during options registration?**

1) Ensures data annotation attributes on the settings class are enforced during validation

2) Automatically generates API documentation

3) Enables hot-reload of configuration files

4) Disables manual model validation in controllers

✅ **Answer: 1) Ensures data annotation attributes on the settings class are enforced during validation**

---

**Q9. Which Serilog sink outputs structured log events to the terminal or command prompt?**

1) WriteTo.File()

2) WriteTo.Seq()

3) WriteTo.Database()

4) WriteTo.Console()

✅ **Answer: 4) WriteTo.Console()**

---

**Q10. Which FluentValidation method applies a validation rule to every element inside a collection property?**

1) RuleFor()

2) RuleForEach()

3) RuleSet()

4) ForEach()

✅ **Answer: 2) RuleForEach()**

---

**Q11. Which exception class should be thrown when a database record with the requested ID does not exist?**

1) ArgumentNullException

2) InvalidOperationException

3) NotFoundException

4) KeyNotFoundException

✅ **Answer: 3) NotFoundException**

---

**Q12. What does `PostConfigure<T>()` allow a developer to do after the options are bound from configuration?**

1) Modify or apply defaults to options values after they have been bound from configuration

2) Delete an options registration from the DI container

3) Validate options before startup

4) Replace IOptions with IOptionsMonitor

✅ **Answer: 1) Modify or apply defaults to options values after they have been bound from configuration**

---

## 🔴 Hard Level

**Q13. Which registration method ensures the application throws an exception at startup when configuration is invalid, rather than at first use?**

1) .ValidateOnRequest()

2) .ValidateAtRuntime()

3) .ValidateEagerly()

4) .ValidateOnStart()

✅ **Answer: 4) .ValidateOnStart()**

---

**Q14. What is the purpose of the `IValidateOptions<T>` interface in the Options Pattern?**

1) It provides live reload for options at runtime

2) It implements custom validation logic for options that goes beyond data annotation attributes

3) It registers options automatically from configuration

4) It replaces IOptions\<T\> for singleton services

✅ **Answer: 2) It implements custom validation logic for options that goes beyond data annotation attributes**

---

**Q15. What does the `[ApiController]` attribute automatically do when model validation fails?**

1) Logs the validation error to the console

2) Forwards the request to a fallback action

3) Returns a `400 Bad Request` with error details without entering the action method body

4) Throws a ValidationException internally

✅ **Answer: 3) Returns a `400 Bad Request` with error details without entering the action method body**

---

**Q16. Which Serilog method overrides the minimum log level for a specific namespace such as `Microsoft.AspNetCore`?**

1) MinimumLevel.Override()

2) SetLevel()

3) FilterBy()

4) SuppressNamespace()

✅ **Answer: 1) MinimumLevel.Override()**

---

---

# 4. CODE-BASED MCQ (Question in Code, Options in Normal Text)

---

## 🟢 Easy Level

**Q1. What does the following line of code return?**
```csharp
var appName = _configuration["AppSettings:ApplicationName"];
```

1) The entire AppSettings JSON section as an object

2) The string value of `ApplicationName` from the `AppSettings` section

3) A null reference exception always

4) The raw JSON string of AppSettings

✅ **Answer: 2) The string value of `ApplicationName` from the `AppSettings` section**

---

**Q2. What does the following CLI command do?**
```bash
dotnet user-secrets set "Jwt:Key" "my-super-secret-key"
```

1) Adds the key directly into `appsettings.json`

2) Creates a new environment variable on the operating system

3) Adds the key to a Docker environment file

4) Stores the secret in a local file outside the project directory, away from source control

✅ **Answer: 4) Stores the secret in a local file outside the project directory, away from source control**

---

**Q3. What type of log message does the following code write?**
```csharp
_logger.LogWarning("Product not found: {ProductId}", id);
```

1) A Warning-level structured log with `ProductId` as a named property

2) An Error-level message that halts execution

3) A Debug-level message visible only in Development

4) An Information-level confirmation message

✅ **Answer: 1) A Warning-level structured log with `ProductId` as a named property**

---

**Q4. What HTTP response will the client receive when this exception is thrown and caught by global exception middleware?**
```csharp
throw new NotFoundException($"Product with ID {id} was not found");
```

1) HTTP 400 Bad Request with an error body

2) HTTP 200 OK with a null value

3) HTTP 404 Not Found with a structured error response

4) HTTP 500 Internal Server Error

✅ **Answer: 3) HTTP 404 Not Found with a structured error response**

---

**Q5. What does this data annotation enforce on the `Price` property?**
```csharp
[Range(0.01, 10000)]
public decimal Price { get; set; }
```

1) Price must be exactly 0.01 or exactly 10000

2) Price must be between 0.01 and 10000 inclusive

3) Price must be a string representation of a decimal

4) Price is optional and can be null

✅ **Answer: 2) Price must be between 0.01 and 10000 inclusive**

---

## 🟡 Medium Level

**Q6. What does this Options Pattern registration achieve?**
```csharp
builder.Services.AddOptions<JwtSettings>()
    .Bind(builder.Configuration.GetSection("Jwt"))
    .ValidateDataAnnotations()
    .ValidateOnStart();
```

1) Registers JwtSettings but skips all validation checks

2) Validates JwtSettings only the first time it is injected into a service

3) Registers JwtSettings and logs warnings if validation fails at runtime

4) Binds `Jwt` config to `JwtSettings`, validates data annotation rules, and throws at startup if invalid

✅ **Answer: 4) Binds `Jwt` config to `JwtSettings`, validates data annotation rules, and throws at startup if invalid**

---

**Q7. What interface and behavior does the following injection demonstrate?**
```csharp
public MyService(IOptionsMonitor<AppSettings> options)
{
    options.OnChange(s => Console.WriteLine($"Config changed: {s.ApplicationName}"));
}
```

1) `IOptionsMonitor<T>` — supports real-time change callbacks when the configuration file is updated

2) `IOptions<T>` — reads settings once and never reloads them

3) `IOptionsSnapshot<T>` — reloads settings per HTTP request

4) `IConfiguration` — the base interface for all configuration access

✅ **Answer: 1) `IOptionsMonitor<T>` — supports real-time change callbacks when the configuration file is updated**

---

**Q8. What does the following Serilog setup configure for the application?**
```csharp
Log.Logger = new LoggerConfiguration()
    .MinimumLevel.Information()
    .WriteTo.Console()
    .WriteTo.File("logs/app-.log", rollingInterval: RollingInterval.Day)
    .CreateLogger();
```

1) Logs only Critical errors to the console and ignores all other levels

2) Writes logs to a file only, skipping console output

3) Logs Information-level and above to both the console and a daily-rolling log file

4) Disables all default ASP.NET Core logging providers

✅ **Answer: 3) Logs Information-level and above to both the console and a daily-rolling log file**

---

**Q9. What HTTP response does this FluentValidation rule trigger when `Name` is submitted empty?**
```csharp
RuleFor(p => p.Name)
    .NotEmpty().WithMessage("Product name is required");
```

1) HTTP 500 Internal Server Error

2) HTTP 400 Bad Request with `"Product name is required"` in the errors body

3) HTTP 204 No Content

4) No error — `NotEmpty` allows whitespace strings to pass

✅ **Answer: 2) HTTP 400 Bad Request with `"Product name is required"` in the errors body**

---

**Q10. What does the following switch expression inside exception middleware accomplish?**
```csharp
var statusCode = exception switch
{
    NotFoundException    => 404,
    BadRequestException => 400,
    UnauthorizedException => 401,
    _                   => 500
};
```

1) Rethrows each exception with a new message

2) Logs the exception type to the console

3) Returns HTTP 200 for all known exceptions and 500 for others

4) Maps each exception type to the appropriate HTTP status code for the response

✅ **Answer: 4) Maps each exception type to the appropriate HTTP status code for the response**

---

## 🔴 Hard Level

**Q11. What is the main problem with the following configuration access pattern?**
```csharp
[HttpGet]
public IActionResult Get()
{
    var config = new ConfigurationBuilder()
        .AddJsonFile("appsettings.json")
        .Build();
    return Ok(config["AppSettings:ApplicationName"]);
}
```

1) A new `ConfigurationBuilder` is constructed on every request instead of using the injected `IConfiguration` singleton

2) `AddJsonFile` is not a valid method for loading `appsettings.json`

3) The key separator `:` is not valid in ASP.NET Core

4) This is the correct and recommended approach for reading configuration

✅ **Answer: 1) A new `ConfigurationBuilder` is constructed on every request instead of using the injected `IConfiguration` singleton**

---

**Q12. What does this custom options validator class enforce?**
```csharp
public class DbSettingsValidator : IValidateOptions<DatabaseSettings>
{
    public ValidateOptionsResult Validate(string? name, DatabaseSettings options)
    {
        if (string.IsNullOrWhiteSpace(options.ConnectionString))
            return ValidateOptionsResult.Fail("Connection string is required");
        return ValidateOptionsResult.Success;
    }
}
```

1) Validates that the database is reachable at startup by opening a test connection

2) Reads the connection string from environment variables automatically

3) Applies custom validation logic that `[Required]` alone cannot express, failing startup if the connection string is missing

4) Automatically generates the connection string from individual config fields

✅ **Answer: 3) Applies custom validation logic that `[Required]` alone cannot express, failing startup if the connection string is missing**

---

**Q13. What is the benefit of configuring a custom `InvalidModelStateResponseFactory`?**
```csharp
builder.Services.Configure<ApiBehaviorOptions>(options =>
{
    options.InvalidModelStateResponseFactory = context =>
    {
        var errors = context.ModelState
            .Where(e => e.Value?.Errors.Count > 0)
            .ToDictionary(k => k.Key, v => v.Value.Errors.Select(e => e.ErrorMessage).ToArray());
        return new BadRequestObjectResult(new { StatusCode = 400, Errors = errors });
    };
});
```

1) It disables automatic model validation in all controllers

2) It changes the validation HTTP status code from 400 to 422

3) It replaces the default ASP.NET Core validation response format with a custom structured error body

4) It adds structured logging to every validation failure automatically

✅ **Answer: 3) It replaces the default ASP.NET Core validation response format with a custom structured error body**

---

**Q14. What does the following Docker environment variable configuration achieve?**
```yaml
environment:
  - Jwt__Key=production-secret-key
  - ConnectionStrings__DefaultConnection=Server=prod-db;Database=AppDb;
```

1) Modifies the `appsettings.json` file inside the container at runtime

2) These variables only work in Windows containers, not Linux

3) Sets values at the lowest configuration priority, below `appsettings.json`

4) Overrides the matching `appsettings.json` keys at runtime using double underscores as section separators

✅ **Answer: 4) Overrides the matching `appsettings.json` keys at runtime using double underscores as section separators**

---

---

# 5. CODE-BASED MCQ – Question in Code + Options in Code

---

## 🟢 Easy Level

**Q1. Which option correctly injects `IConfiguration` into a controller?**

```csharp
public class ProductsController : ControllerBase
{
    private readonly IConfiguration _configuration;
    // Choose the correct constructor
}
```

**1)**
```csharp
public ProductsController(string configuration)
{
    _configuration = configuration;
}
```

**2)**
```csharp
public ProductsController()
{
    _configuration = new ConfigurationBuilder().Build();
}
```

**3)**
```csharp
public ProductsController(IConfiguration configuration)
{
    _configuration = configuration;
}
```

**4)**
```csharp
public ProductsController(Configuration configuration)
{
    _configuration = configuration;
}
```

✅ **Answer: 3)**
```csharp
public ProductsController(IConfiguration configuration)
{
    _configuration = configuration;
}
```

---

**Q2. Which option correctly registers the Options Pattern for `AppSettings`?**

```csharp
public class AppSettings
{
    public string ApplicationName { get; set; } = string.Empty;
    public int MaxItemsPerPage { get; set; } = 50;
}
// Register in Program.cs
```

**1)**
```csharp
builder.Services.Configure<AppSettings>(
    builder.Configuration.GetSection("AppSettings"));
```

**2)**
```csharp
builder.Services.Add<AppSettings>(
    builder.Configuration["AppSettings"]);
```

**3)**
```csharp
services.Bind<AppSettings>("AppSettings");
```

**4)**
```csharp
builder.Services.AddSingleton<AppSettings>();
```

✅ **Answer: 1)**
```csharp
builder.Services.Configure<AppSettings>(
    builder.Configuration.GetSection("AppSettings"));
```

---

**Q3. Which option correctly stores a user secret via the CLI?**

```csharp
// Store the JWT key as a user secret
// Key: "Jwt:Key"   Value: "my-dev-secret-key"
```

**1)**
```csharp
appsettings.Development.json:
{ "Jwt": { "Key": "my-dev-secret-key" } }
```

**2)**
```bash
export Jwt__Key="my-dev-secret-key"
```

**3)**
```csharp
_configuration["Jwt:Key"] = "my-dev-secret-key";
```

**4)**
```bash
dotnet user-secrets set "Jwt:Key" "my-dev-secret-key"
```

✅ **Answer: 4)**
```bash
dotnet user-secrets set "Jwt:Key" "my-dev-secret-key"
```

---

**Q4. Which code correctly logs a warning with a structured property using `ILogger`?**

```csharp
// Log: "Order not found" with OrderId as a structured property
int orderId = 42;
```

**1)**
```csharp
_logger.Log("Warning: Order not found " + orderId);
```

**2)**
```csharp
_logger.LogWarning("Order not found: {OrderId}", orderId);
```

**3)**
```csharp
Logger.Warn($"Order {orderId} not found");
```

**4)**
```csharp
_logger.Write(LogLevel.Warn, "Order not found");
```

✅ **Answer: 2)**
```csharp
_logger.LogWarning("Order not found: {OrderId}", orderId);
```

---

**Q5. Which code correctly registers the custom exception middleware in `Program.cs`?**

```csharp
var app = builder.Build();
// Register ExceptionHandlingMiddleware here
```

**1)**
```csharp
builder.Services.AddMiddleware<ExceptionHandlingMiddleware>();
```

**2)**
```csharp
app.AddMiddleware(new ExceptionHandlingMiddleware());
```

**3)**
```csharp
app.UseMiddleware<ExceptionHandlingMiddleware>();
```

**4)**
```csharp
app.Register<ExceptionHandlingMiddleware>();
```

✅ **Answer: 3)**
```csharp
app.UseMiddleware<ExceptionHandlingMiddleware>();
```

---

## 🟡 Medium Level

**Q6. Which code correctly uses `IOptionsMonitor<T>` with a change callback?**

```csharp
public class ReportService
{
    // Subscribe to AppSettings changes at runtime
}
```

**1)**
```csharp
public ReportService(IOptions<AppSettings> options)
{
    var settings = options.Value;
}
```

**2)**
```csharp
public ReportService(IOptionsMonitor<AppSettings> monitor)
{
    monitor.OnChange(s =>
        Console.WriteLine($"Config changed: {s.ApplicationName}"));
}
```

**3)**
```csharp
public ReportService(IOptionsSnapshot<AppSettings> options)
{
    var settings = options.Value;
}
```

**4)**
```csharp
public ReportService(IConfiguration config)
{
    config.Reload();
}
```

✅ **Answer: 2)**
```csharp
public ReportService(IOptionsMonitor<AppSettings> monitor)
{
    monitor.OnChange(s =>
        Console.WriteLine($"Config changed: {s.ApplicationName}"));
}
```

---

**Q7. Which code correctly creates a FluentValidation validator for a `Product` model?**

```csharp
public class Product
{
    public string Name { get; set; }
    public decimal Price { get; set; }
}
```

**1)**
```csharp
[Required]
public string Name { get; set; }
[Range(0.01, 10000)]
public decimal Price { get; set; }
```

**2)**
```csharp
public class ProductValidator
{
    public bool Validate(Product p) =>
        !string.IsNullOrEmpty(p.Name) && p.Price > 0;
}
```

**3)**
```csharp
public class ProductValidator : Validator<Product>
{
    public ProductValidator() { Add(p => p.Name, "required"); }
}
```

**4)**
```csharp
public class ProductValidator : AbstractValidator<Product>
{
    public ProductValidator()
    {
        RuleFor(p => p.Name).NotEmpty().Length(3, 100);
        RuleFor(p => p.Price).GreaterThan(0);
    }
}
```

✅ **Answer: 4)**
```csharp
public class ProductValidator : AbstractValidator<Product>
{
    public ProductValidator()
    {
        RuleFor(p => p.Name).NotEmpty().Length(3, 100);
        RuleFor(p => p.Price).GreaterThan(0);
    }
}
```

---

**Q8. Which code correctly maps a `NotFoundException` to HTTP 404 inside exception middleware?**

```csharp
private async Task HandleExceptionAsync(HttpContext context, Exception exception)
{
    // Map NotFoundException to 404
}
```

**1)**
```csharp
if (exception is NotFoundException)
{
    context.Response.StatusCode = 404;
    await context.Response.WriteAsJsonAsync(
        new { Message = "Resource not found" });
}
```

**2)**
```csharp
context.Response.StatusCode = exception.HResult;
```

**3)**
```csharp
throw new HttpException(404, exception.Message);
```

**4)**
```csharp
return NotFound(exception.Message);
```

✅ **Answer: 1)**
```csharp
if (exception is NotFoundException)
{
    context.Response.StatusCode = 404;
    await context.Response.WriteAsJsonAsync(
        new { Message = "Resource not found" });
}
```

---

**Q9. Which code correctly configures Serilog with a daily rolling file sink?**

```csharp
// Configure Serilog to write to a daily rolling file
```

**1)**
```csharp
Log.Logger = new LoggerConfiguration()
    .WriteTo.Database("logs/app")
    .CreateLogger();
```

**2)**
```csharp
services.AddLogging(l => l.AddFile("logs/app.log"));
```

**3)**
```csharp
Log.Logger = new LoggerConfiguration()
    .WriteTo.File("logs/app-.log",
        rollingInterval: RollingInterval.Day)
    .CreateLogger();
```

**4)**
```csharp
Log.Write("logs/app.log", RollingInterval.Day);
```

✅ **Answer: 3)**
```csharp
Log.Logger = new LoggerConfiguration()
    .WriteTo.File("logs/app-.log",
        rollingInterval: RollingInterval.Day)
    .CreateLogger();
```

---

**Q10. Which code correctly validates options at application startup and fails fast if configuration is missing?**

```csharp
// Register JwtSettings with startup validation
```

**1)**
```csharp
builder.Services.Configure<JwtSettings>(
    builder.Configuration.GetSection("Jwt"));
```

**2)**
```csharp
builder.Services.AddOptions<JwtSettings>()
    .Bind(builder.Configuration.GetSection("Jwt"))
    .ValidateDataAnnotations()
    .ValidateOnStart();
```

**3)**
```csharp
builder.Services.AddSingleton<JwtSettings>(
    sp => new JwtSettings());
```

**4)**
```csharp
builder.Services.AddOptions<JwtSettings>()
    .Bind(builder.Configuration.GetSection("Jwt"));
```

✅ **Answer: 2)**
```csharp
builder.Services.AddOptions<JwtSettings>()
    .Bind(builder.Configuration.GetSection("Jwt"))
    .ValidateDataAnnotations()
    .ValidateOnStart();
```

---

## 🔴 Hard Level

**Q11. Which code correctly implements a custom `IValidateOptions<T>` validator with a business rule?**

```csharp
public class DatabaseSettings
{
    public string ConnectionString { get; set; } = string.Empty;
    public int MaxRetryCount { get; set; }
}
```

**1)**
```csharp
public class DbValidator
{
    public bool IsValid(DatabaseSettings s) =>
        s.MaxRetryCount >= 0;
}
```

**2)**
```csharp
public class DbValidator : IValidate<DatabaseSettings>
{
    public bool Validate(DatabaseSettings options) =>
        options.MaxRetryCount >= 0;
}
```

**3)**
```csharp
[Range(0, 10)]
public int MaxRetryCount { get; set; }
```

**4)**
```csharp
public class DbValidator : IValidateOptions<DatabaseSettings>
{
    public ValidateOptionsResult Validate(string? name, DatabaseSettings options)
    {
        if (options.MaxRetryCount < 0 || options.MaxRetryCount > 10)
            return ValidateOptionsResult.Fail("MaxRetryCount must be 0–10");
        return ValidateOptionsResult.Success;
    }
}
```

✅ **Answer: 4)**
```csharp
public class DbValidator : IValidateOptions<DatabaseSettings>
{
    public ValidateOptionsResult Validate(string? name, DatabaseSettings options)
    {
        if (options.MaxRetryCount < 0 || options.MaxRetryCount > 10)
            return ValidateOptionsResult.Fail("MaxRetryCount must be 0–10");
        return ValidateOptionsResult.Success;
    }
}
```

---

**Q12. Which code correctly configures Named Options for two different API clients?**

```csharp
public class ApiClientSettings
{
    public string BaseUrl { get; set; } = string.Empty;
    public string ApiKey  { get; set; } = string.Empty;
}
// Register "Payment" and "Shipping" named options
```

**1)**
```csharp
builder.Services.Configure<ApiClientSettings>(
    builder.Configuration.GetSection("ApiClients"));
```

**2)**
```csharp
builder.Services.Configure<ApiClientSettings>("Payment",
    builder.Configuration.GetSection("ApiClients:Payment"));
builder.Services.Configure<ApiClientSettings>("Shipping",
    builder.Configuration.GetSection("ApiClients:Shipping"));
```

**3)**
```csharp
builder.Services.AddSingleton<ApiClientSettings>(
    _ => new ApiClientSettings { BaseUrl = "https://pay.api.com" });
```

**4)**
```csharp
builder.Services.AddTransient<ApiClientSettings>();
builder.Services.AddTransient<ApiClientSettings>();
```

✅ **Answer: 2)**
```csharp
builder.Services.Configure<ApiClientSettings>("Payment",
    builder.Configuration.GetSection("ApiClients:Payment"));
builder.Services.Configure<ApiClientSettings>("Shipping",
    builder.Configuration.GetSection("ApiClients:Shipping"));
```

---

**Q13. Which code correctly applies `PostConfigure` to enforce a default value after binding?**

```csharp
// If MaxItemsPerPage is 0 or less after binding, set it to 50
```

**1)**
```csharp
builder.Services.Configure<AppSettings>(s =>
{
    s.MaxItemsPerPage = 50;
});
```

**2)**
```csharp
builder.Services.PreConfigure<AppSettings>(s =>
{
    if (s.MaxItemsPerPage <= 0) s.MaxItemsPerPage = 50;
});
```

**3)**
```csharp
builder.Services.PostConfigure<AppSettings>(s =>
{
    if (s.MaxItemsPerPage <= 0) s.MaxItemsPerPage = 50;
});
```

**4)**
```csharp
builder.Services.AddOptions<AppSettings>()
    .Bind(builder.Configuration.GetSection("AppSettings"))
    .Validate(s => s.MaxItemsPerPage > 0);
```

✅ **Answer: 3)**
```csharp
builder.Services.PostConfigure<AppSettings>(s =>
{
    if (s.MaxItemsPerPage <= 0) s.MaxItemsPerPage = 50;
});
```

---

**Q14. Which code correctly performs an async database uniqueness check inside a FluentValidation rule?**

```csharp
public class ProductValidator : AbstractValidator<Product>
{
    // Add an async rule: product name must not already exist in DB
}
```

**1)**
```csharp
RuleFor(p => p.Name)
    .Must(name => CheckDb(name))
    .WithMessage("Name already taken");
```

**2)**
```csharp
RuleFor(p => p.Name)
    .NotEmpty()
    .When(p => p.Name != null);
```

**3)**
```csharp
RuleFor(p => p.Name)
    .MinimumLength(3)
    .WithMessage("Name too short");
```

**4)**
```csharp
RuleFor(p => p.Name)
    .MustAsync(async (name, ct) =>
        !await _repo.ExistsAsync(name))
    .WithMessage("Product name already exists");
```

✅ **Answer: 4)**
```csharp
RuleFor(p => p.Name)
    .MustAsync(async (name, ct) =>
        !await _repo.ExistsAsync(name))
    .WithMessage("Product name already exists");
```

---

**Q15. Which code produces a valid Problem Details (RFC 7807) error response in a controller action?**

```csharp
[HttpGet("{id}")]
public async Task<ActionResult<Product>> GetProduct(int id)
{
    var product = await _repo.GetByIdAsync(id);
    // Return Problem Details if not found
}
```

**1)**
```csharp
if (product == null)
    return StatusCode(404, "Not found");
```

**2)**
```csharp
if (product == null)
    throw new Exception("Product not found");
```

**3)**
```csharp
if (product == null)
    return BadRequest("Product not found");
```

**4)**
```csharp
if (product == null)
    return NotFound(new ProblemDetails
    {
        Status   = 404,
        Title    = "Product not found",
        Detail   = $"Product with ID {id} does not exist",
        Instance = HttpContext.Request.Path
    });
```

✅ **Answer: 4)**
```csharp
if (product == null)
    return NotFound(new ProblemDetails
    {
        Status   = 404,
        Title    = "Product not found",
        Detail   = $"Product with ID {id} does not exist",
        Instance = HttpContext.Request.Path
    });
```

---

---

# 📊 Total Questions Summary

| # | Question Type | Easy | Medium | Hard | Total |
|---|--------------|------|--------|------|-------|
| 1 | Descriptive (with Answer) | 6 | 6 | 4 | **16** |
| 2 | MCQ – Options Horizontal | 7 | 7 | 4 | **18** |
| 3 | MCQ – Options Vertical | 6 | 6 | 4 | **16** |
| 4 | Code-Based MCQ (Code question, Text options) | 5 | 5 | 4 | **14** |
| 5 | Code-Based MCQ (Code question, Code options) | 5 | 5 | 5 | **15** |
| | **Grand Total** | **29** | **29** | **21** | **79** |

---

*Chapter: Configuration, AppSettings, Logging, and Error Handling | Pages: Configurations · Logging · Error Handling & Validation*
*Course: ORM (.NET) | Generated: May 2026*
