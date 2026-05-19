# .NET Core Web API – Question Bank
### Chapter: Middleware and Request Pipeline | Pages: Middleware Fundamentals · Built-in and Custom Middleware

---

# 1. DESCRIPTIVE TYPE (with Answers)

---

## 🟢 Easy Level

**Q1. What is Middleware in ASP.NET Core?**
**Answer:** Middleware is software assembled into a pipeline to handle HTTP requests and responses. Each middleware component can perform work before and after the next component, and can optionally pass the request to the next component or short-circuit the pipeline.

---

**Q2. What does it mean for middleware to "short-circuit" the pipeline?**
**Answer:** Short-circuiting means a middleware component stops the request from being passed to the next middleware by not calling `next()`. This is used when a request should be terminated early, such as returning a 403 Forbidden response without processing further.

---

**Q3. What are the two main methods used to add inline middleware in ASP.NET Core?**
**Answer:** `app.Use()` adds middleware that can call the next component in the pipeline, while `app.Run()` adds terminal middleware that ends the pipeline and does not call the next component. `app.Use()` is used for intermediate steps and `app.Run()` for the final response.

---

**Q4. What is the role of `RequestDelegate` in custom middleware?**
**Answer:** `RequestDelegate` is a function that represents the next middleware component in the pipeline. Custom middleware stores it as `_next` and calls `await _next(context)` to pass the request along. Without calling it, the pipeline is short-circuited.

---

**Q5. What is the correct order of `UseAuthentication` and `UseAuthorization`, and why?**
**Answer:** `UseAuthentication` must always come before `UseAuthorization`. Authentication identifies who the user is, and authorization checks what they are allowed to do. Reversing the order means the user is never authenticated before permissions are checked, causing all authorization to fail.

---

**Q6. What built-in middleware is used to serve static files like images and CSS in ASP.NET Core?**
**Answer:** `app.UseStaticFiles()` serves static files from the `wwwroot` folder by default. It short-circuits the pipeline when a matching static file is found, so the request never reaches the controllers.

---

## 🟡 Medium Level

**Q7. Explain the request and response flow through a middleware pipeline with three components.**
**Answer:** When a request arrives, it enters Middleware 1 first, which executes its pre-processing logic, then calls `await next()` to pass the request to Middleware 2. Middleware 2 does the same and passes to Middleware 3, which processes the request and sends a response. As the response travels back, Middleware 2's post-processing code runs, then Middleware 1's post-processing runs. This creates a symmetric in-out flow, often described as a pipeline or "Russian doll" model where each component wraps the next.

---

**Q8. Why does the order of middleware registration matter in ASP.NET Core?**
**Answer:** Middleware executes in the exact order it is registered in `Program.cs`. If exception handling is not placed first, errors in earlier middleware will go unhandled. If CORS is placed after routing, cross-origin requests will be rejected. If `UseAuthentication` comes after `UseAuthorization`, all authorization checks will fail because the user identity is not established yet. The pipeline order directly controls request processing, security enforcement, and response generation behaviour.

---

**Q9. What is the recommended structure for creating a custom middleware class in ASP.NET Core?**
**Answer:** A custom middleware class requires three elements. First, a constructor that accepts `RequestDelegate next` and any services needed via DI. Second, a public `async Task InvokeAsync(HttpContext context)` method that contains the before and after logic with `await _next(context)` in the middle. Third, an optional extension method on `IApplicationBuilder` to register it cleanly using `app.UseMiddleware<T>()`. This structure is the recommended class-based approach over inline `app.Use()` for reusability.

---

**Q10. What is the difference between `app.Use()` and `app.Run()` in the middleware pipeline?**
**Answer:** `app.Use()` registers middleware that calls `await next()` to pass the request to the next component, making it non-terminal. It can perform logic both before and after the next middleware runs. `app.Run()` registers terminal middleware that does not accept a `next` parameter and always ends the pipeline. Using `app.Run()` in the middle of a pipeline means all subsequent middleware registrations are ignored, which is a common mistake to avoid.

---

**Q11. How does the Global Exception Handling Middleware improve a Web API compared to try-catch in controllers?**
**Answer:** Global Exception Handling Middleware wraps the entire request pipeline in a try-catch, catching any unhandled exception thrown anywhere in the application — including other middleware and controllers. Unlike per-controller try-catch blocks, it centralises error handling in one place, ensuring consistent error response formatting (status codes and JSON body) across all endpoints. It also logs exceptions globally and prevents sensitive stack trace information from leaking to clients in production.

---

**Q12. What are the key use cases for creating custom middleware in a Web API?**
**Answer:** Custom middleware is appropriate for cross-cutting concerns that apply to every request rather than specific controllers. Common use cases include API key validation (checking headers before any controller logic), request and response body logging, performance monitoring (timing requests using `Stopwatch`), global exception handling with structured JSON error responses, and adding custom response headers. These tasks do not belong in individual controllers and are better handled once at the pipeline level.

---

## 🔴 Hard Level

**Q13. Explain how Performance Monitoring Middleware works and what makes `try-finally` essential in its implementation.**
**Answer:** Performance Monitoring Middleware starts a `Stopwatch` before calling `await _next(context)`, then stops it after the next middleware completes. The elapsed time is then logged along with the HTTP method, path, and response status code. The `try-finally` block is critical because it guarantees the stopwatch is stopped and the log entry is written regardless of whether the downstream middleware throws an exception or completes normally. Without `finally`, an exception in downstream middleware would prevent the timing log from being written, leaving incomplete observability data. The middleware also adds a warning log when requests exceed a threshold (e.g., 1000ms), enabling detection of slow endpoints in production.

---

**Q14. Explain the complete standard middleware pipeline order in ASP.NET Core and the reason each component occupies its position.**
**Answer:** The standard order is: Exception Handling first because it must wrap all other middleware to catch any errors they throw. HTTPS Redirection comes second to enforce secure transport before processing continues. Static Files comes next because serving static assets is fast and should short-circuit before routing activates. Routing comes before CORS, Authentication, and Authorization because route matching must occur before access decisions are made. CORS must come after Routing but before Authentication so that preflight OPTIONS requests are handled without requiring authentication. Authentication comes before Authorization because identity must be established before permissions are checked. Custom middleware follows Authorization so it runs on authenticated, authorised requests. Endpoints and `MapControllers` come last as the terminal handler that produces the API response.

---

**Q15. What is the difference between `app.Use()` inline middleware and a middleware class, and when should each be used?**
**Answer:** Inline middleware using `app.Use()` is written directly in `Program.cs` as a lambda and is suitable only for simple, one-off tasks such as adding a response header or logging a single value. It cannot be independently unit tested, lacks reusability across projects, and becomes difficult to read when logic grows. A middleware class encapsulates logic in a dedicated file with a proper `InvokeAsync` method, supports constructor injection of services like `ILogger` and `IConfiguration`, can be unit tested using `DefaultHttpContext` and mocks, and can be packaged as a shared component. The class approach is always preferred for production middleware, while inline `app.Use()` is acceptable only for quick prototyping or trivial pipeline modifications.

---

**Q16. How does API Key Authentication Middleware work, and what is the significance of short-circuiting in its design?**
**Answer:** API Key Authentication Middleware intercepts every incoming request before it reaches a controller. It first checks if the request path is a public endpoint; if so, it calls `await _next(context)` immediately to skip authentication. For protected endpoints, it reads the `X-API-Key` header using `TryGetValue`. If the header is missing, it sets `context.Response.StatusCode = 401` and writes an error message, then returns without calling `next()` — this is short-circuiting. If the key is present but does not match the expected value from configuration, it short-circuits again with 401. Only if the key is valid does it call `await _next(context)` to continue the pipeline. Short-circuiting is essential because it prevents unauthorised requests from ever reaching controllers, saving processing resources and enforcing security at the earliest possible point in the pipeline.

---

---

# 2. MCQ – OPTIONS HORIZONTAL

---

## 🟢 Easy Level

**Q1. What is the primary role of middleware in ASP.NET Core?**

1) To define database models &nbsp;&nbsp;&nbsp; 2) To handle HTTP requests and responses in a pipeline &nbsp;&nbsp;&nbsp; 3) To generate HTML views &nbsp;&nbsp;&nbsp; 4) To manage NuGet packages

✅ **Answer: 2) To handle HTTP requests and responses in a pipeline**

---

**Q2. Which method registers terminal middleware that ends the pipeline?**

1) `app.Use()` &nbsp;&nbsp;&nbsp; 2) `app.Map()` &nbsp;&nbsp;&nbsp; 3) `app.Run()` &nbsp;&nbsp;&nbsp; 4) `app.Stop()`

✅ **Answer: 3) `app.Run()`**

---

**Q3. What does calling `await next()` inside middleware do?**

1) Terminates the pipeline &nbsp;&nbsp;&nbsp; 2) Passes the request to the next middleware component &nbsp;&nbsp;&nbsp; 3) Sends the response to the client &nbsp;&nbsp;&nbsp; 4) Restarts the middleware pipeline

✅ **Answer: 2) Passes the request to the next middleware component**

---

**Q4. Which built-in middleware redirects HTTP requests to HTTPS?**

1) `app.UseRouting()` &nbsp;&nbsp;&nbsp; 2) `app.UseStaticFiles()` &nbsp;&nbsp;&nbsp; 3) `app.UseAuthorization()` &nbsp;&nbsp;&nbsp; 4) `app.UseHttpsRedirection()`

✅ **Answer: 4) `app.UseHttpsRedirection()`**

---

**Q5. Which middleware must come before `UseAuthorization()`?**

1) `UseRouting()` &nbsp;&nbsp;&nbsp; 2) `UseStaticFiles()` &nbsp;&nbsp;&nbsp; 3) `UseAuthentication()` &nbsp;&nbsp;&nbsp; 4) `UseCors()`

✅ **Answer: 3) `UseAuthentication()`**

---

**Q6. What folder does `app.UseStaticFiles()` serve files from by default?**

1) `/public` &nbsp;&nbsp;&nbsp; 2) `/assets` &nbsp;&nbsp;&nbsp; 3) `/static` &nbsp;&nbsp;&nbsp; 4) `/wwwroot`

✅ **Answer: 4) `/wwwroot`**

---

**Q7. What does short-circuiting the middleware pipeline mean?**

1) An error crashes the application &nbsp;&nbsp;&nbsp; 2) Middleware skips its own logic &nbsp;&nbsp;&nbsp; 3) A middleware component stops the request from reaching further components &nbsp;&nbsp;&nbsp; 4) The pipeline restarts from the beginning

✅ **Answer: 3) A middleware component stops the request from reaching further components**

---

## 🟡 Medium Level

**Q8. What is the correct method signature for the `InvokeAsync` method in a custom middleware class?**

1) `public void Invoke(HttpContext context)` &nbsp;&nbsp;&nbsp; 2) `public async Task InvokeAsync(HttpContext context)` &nbsp;&nbsp;&nbsp; 3) `public IActionResult InvokeAsync()` &nbsp;&nbsp;&nbsp; 4) `public Task Handle(HttpRequest request)`

✅ **Answer: 2) `public async Task InvokeAsync(HttpContext context)`**

---

**Q9. Where should Exception Handling Middleware be placed in the pipeline?**

1) After routing &nbsp;&nbsp;&nbsp; 2) After authorization &nbsp;&nbsp;&nbsp; 3) At the very end of the pipeline &nbsp;&nbsp;&nbsp; 4) At the very beginning of the pipeline

✅ **Answer: 4) At the very beginning of the pipeline**

---

**Q10. Which of the following is NOT a valid use case for custom middleware?**

1) API key validation &nbsp;&nbsp;&nbsp; 2) Request performance monitoring &nbsp;&nbsp;&nbsp; 3) Defining database entity relationships &nbsp;&nbsp;&nbsp; 4) Global exception handling

✅ **Answer: 3) Defining database entity relationships**

---

**Q11. What is the purpose of creating an extension method for custom middleware?**

1) It makes the middleware run faster &nbsp;&nbsp;&nbsp; 2) It enables the middleware to skip authentication &nbsp;&nbsp;&nbsp; 3) It provides a cleaner, readable way to register middleware in Program.cs &nbsp;&nbsp;&nbsp; 4) It converts the middleware to a Singleton service

✅ **Answer: 3) It provides a cleaner, readable way to register middleware in Program.cs**

---

**Q12. Which middleware should be registered first in a production ASP.NET Core Web API?**

1) `UseAuthorization()` &nbsp;&nbsp;&nbsp; 2) `UseStaticFiles()` &nbsp;&nbsp;&nbsp; 3) `UseExceptionHandler()` or global exception middleware &nbsp;&nbsp;&nbsp; 4) `MapControllers()`

✅ **Answer: 3) `UseExceptionHandler()` or global exception middleware**

---

**Q13. What HTTP status code should API Key Middleware return when the key is missing?**

1) 400 Bad Request &nbsp;&nbsp;&nbsp; 2) 403 Forbidden &nbsp;&nbsp;&nbsp; 3) 404 Not Found &nbsp;&nbsp;&nbsp; 4) 401 Unauthorized

✅ **Answer: 4) 401 Unauthorized**

---

**Q14. What does `app.UseResponseCompression()` do in the middleware pipeline?**

1) Encrypts the response body &nbsp;&nbsp;&nbsp; 2) Compresses response data (e.g., Gzip) to reduce payload size &nbsp;&nbsp;&nbsp; 3) Caches the response on the client &nbsp;&nbsp;&nbsp; 4) Validates response headers for CORS

✅ **Answer: 2) Compresses response data (e.g., Gzip) to reduce payload size**

---

## 🔴 Hard Level

**Q15. Why must `app.UseCors()` be placed after `app.UseRouting()` but before `app.UseAuthentication()`?**

1) CORS requires authentication tokens to function &nbsp;&nbsp;&nbsp; 2) Routing must match the endpoint so CORS policy can be applied; CORS must run before authentication to handle preflight OPTIONS requests without requiring a token &nbsp;&nbsp;&nbsp; 3) CORS modifies the routing table at runtime &nbsp;&nbsp;&nbsp; 4) Authentication depends on CORS headers to validate identity

✅ **Answer: 2) Routing must match the endpoint so CORS policy can be applied; CORS must run before authentication to handle preflight OPTIONS requests without requiring a token**

---

**Q16. What is a "captive middleware" issue caused by incorrect pipeline order?**

1) Middleware that runs twice per request &nbsp;&nbsp;&nbsp; 2) A middleware that is registered but never executes because a previous middleware short-circuits before it &nbsp;&nbsp;&nbsp; 3) Middleware that causes infinite loops &nbsp;&nbsp;&nbsp; 4) A middleware that consumes all available memory

✅ **Answer: 2) A middleware that is registered but never executes because a previous middleware short-circuits before it**

---

**Q17. In Global Exception Middleware, why is a `switch` expression on exception type better than a single catch returning 500?**

1) It improves performance by reducing allocations &nbsp;&nbsp;&nbsp; 2) It enables middleware to map specific exception types to meaningful HTTP status codes (400, 404, 401), giving clients actionable error information &nbsp;&nbsp;&nbsp; 3) It prevents the middleware from catching exceptions at all &nbsp;&nbsp;&nbsp; 4) It allows exceptions to propagate to the controller

✅ **Answer: 2) It enables middleware to map specific exception types to meaningful HTTP status codes (400, 404, 401), giving clients actionable error information**

---

**Q18. What is the risk of placing `app.UseStaticFiles()` after `app.UseAuthentication()`?**

1) Static files will be compressed incorrectly &nbsp;&nbsp;&nbsp; 2) Static files will be served with wrong MIME types &nbsp;&nbsp;&nbsp; 3) Static file requests will pass through authentication unnecessarily, adding overhead and potentially blocking access to public assets &nbsp;&nbsp;&nbsp; 4) The routing system will conflict with static file paths

✅ **Answer: 3) Static file requests will pass through authentication unnecessarily, adding overhead and potentially blocking access to public assets**

---

---

# 3. MCQ – OPTIONS VERTICAL

---

## 🟢 Easy Level

**Q1. What does each middleware component in ASP.NET Core have the ability to do?**

1) Modify only the HTTP response, not the request

2) Perform work before and after the next component in the pipeline

3) Replace the routing system with custom logic

4) Directly access the database without a DbContext

✅ **Answer: 2) Perform work before and after the next component in the pipeline**

---

**Q2. Which of the following correctly enables routing in the middleware pipeline?**

1) `app.UseAuthentication()`

2) `app.UseStaticFiles()`

3) `app.UseRouting()`

4) `app.UseHsts()`

✅ **Answer: 3) `app.UseRouting()`**

---

**Q3. What type does `RequestDelegate` represent in middleware?**

1) A JSON serialiser for responses

2) A function representing the next middleware in the pipeline

3) A reference to the current HTTP request object

4) A factory for creating new middleware classes

✅ **Answer: 2) A function representing the next middleware in the pipeline**

---

**Q4. Which built-in middleware adds HTTP Strict Transport Security headers?**

1) `app.UseHttpsRedirection()`

2) `app.UseRouting()`

3) `app.UseAuthorization()`

4) `app.UseHsts()`

✅ **Answer: 4) `app.UseHsts()`**

---

**Q5. What happens if `await next()` is never called inside a middleware component?**

1) The application crashes with an unhandled exception

2) The pipeline restarts from the first middleware

3) The request is short-circuited and does not reach subsequent middleware

4) The response is automatically sent with status 200

✅ **Answer: 3) The request is short-circuited and does not reach subsequent middleware**

---

**Q6. What method is used to map controller routes as the terminal endpoint in the pipeline?**

1) `app.UseRouting()`

2) `app.UseAuthorization()`

3) `app.UseStaticFiles()`

4) `app.MapControllers()`

✅ **Answer: 4) `app.MapControllers()`**

---

## 🟡 Medium Level

**Q7. In which environment should `app.UseDeveloperExceptionPage()` be used?**

1) Production only, to show detailed errors to users

2) Development only, to show detailed stack traces to developers

3) All environments, since it improves error visibility

4) Staging only, to test error handling before production

✅ **Answer: 2) Development only, to show detailed stack traces to developers**

---

**Q8. Which of the following is the correct way to register a custom middleware class?**

1) `app.AddMiddleware<MyMiddleware>()`

2) `app.Use<MyMiddleware>()`

3) `app.UseMiddleware<MyMiddleware>()`

4) `app.Register<MyMiddleware>()`

✅ **Answer: 3) `app.UseMiddleware<MyMiddleware>()`**

---

**Q9. What is the purpose of `context.Request.EnableBuffering()` in Request/Response Logging Middleware?**

1) It compresses the request body for faster reading

2) It allows the request body stream to be read multiple times without being consumed

3) It encrypts the request body before logging

4) It converts the request body from binary to text automatically

✅ **Answer: 2) It allows the request body stream to be read multiple times without being consumed**

---

**Q10. What is the key advantage of using a `try-finally` block in Performance Monitoring Middleware?**

1) It improves request throughput by parallel processing

2) It prevents the middleware from calling the next component

3) It ensures the stopwatch is stopped and the log is written even if downstream middleware throws an exception

4) It allows the middleware to retry failed requests automatically

✅ **Answer: 3) It ensures the stopwatch is stopped and the log is written even if downstream middleware throws an exception**

---

**Q11. Which of the following is a correct best practice for middleware design?**

1) Each middleware should handle as many responsibilities as possible to reduce pipeline length

2) Each middleware should have a single, focused responsibility

3) Middleware should always call the next component regardless of validation outcomes

4) Middleware should store request-specific data in static fields for efficiency

✅ **Answer: 2) Each middleware should have a single, focused responsibility**

---

**Q12. What is the purpose of the `MemoryStream` swap in Request/Response Logging Middleware?**

1) It compresses the response before sending it to the client

2) It intercepts the response body stream so its content can be read and logged before being sent

3) It encrypts the response body for security

4) It converts the response from JSON to XML format

✅ **Answer: 2) It intercepts the response body stream so its content can be read and logged before being sent**

---

## 🔴 Hard Level

**Q13. What would happen if Exception Handling Middleware is placed after `UseAuthentication()` in the pipeline?**

1) Authentication would work correctly and exceptions would still be caught globally

2) Exceptions thrown by the authentication middleware would not be caught, causing unhandled errors to propagate to the client

3) The exception middleware would automatically move to the front of the pipeline at runtime

4) The pipeline would refuse to start and throw a configuration error

✅ **Answer: 2) Exceptions thrown by the authentication middleware would not be caught, causing unhandled errors to propagate to the client**

---

**Q14. When building a Custom Middleware class, why is constructor injection used for `ILogger` but `HttpContext` is passed via `InvokeAsync`?**

1) `ILogger` is a Scoped service, so it must be passed per request

2) `ILogger` is a Singleton and safe to store in a field; `HttpContext` is request-specific and changes per request, so it must be passed per invocation to maintain thread safety

3) `HttpContext` is a Singleton and can be stored as a field

4) There is no difference — both can be stored as constructor-injected fields

✅ **Answer: 2) `ILogger` is a Singleton and safe to store in a field; `HttpContext` is request-specific and changes per request, so it must be passed per invocation to maintain thread safety**

---

**Q15. What is the consequence of registering `app.Run()` in the middle of the middleware pipeline?**

1) All subsequent middleware will run after `Run()` completes

2) `Run()` will be skipped and the pipeline continues normally

3) All middleware registered after `Run()` will never execute because `Run()` is terminal and never calls `next()`

4) The application throws an exception at startup warning about incorrect pipeline order

✅ **Answer: 3) All middleware registered after `Run()` will never execute because `Run()` is terminal and never calls `next()`**

---

**Q16. In API Key Middleware, why is it important to check for public paths before validating the API key?**

1) Public paths have a different key format that requires separate validation logic

2) Without the public path check, health checks, Swagger, and public endpoints would require an API key, breaking their accessibility

3) The API key header is not available on public path requests

4) Routing is not active yet when the middleware runs, so path checking is unreliable

✅ **Answer: 2) Without the public path check, health checks, Swagger, and public endpoints would require an API key, breaking their accessibility**

---

---

# 4. CODE-BASED MCQ (Question in Code, Options in Normal Text)

---

## 🟢 Easy Level

**Q1. What does the following inline middleware do?**
```csharp
app.Use(async (context, next) =>
{
    Console.WriteLine("Before");
    await next();
    Console.WriteLine("After");
});
```

1) It terminates the pipeline and sends "Before" as the response body

2) It prints "Before" before the next middleware runs and "After" after it completes, then passes the request along

3) It only runs after all other middleware has completed

4) It creates a new HTTP request and restarts the pipeline

✅ **Answer: 2) It prints "Before" before the next middleware runs and "After" after it completes, then passes the request along**

---

**Q2. What is wrong with the following pipeline configuration?**
```csharp
app.UseAuthorization();
app.UseAuthentication();
```

1) Both methods are identical and only one is needed

2) `UseAuthorization` is placed before `UseAuthentication`, meaning users are never authenticated before authorization is checked — all requests will fail authorization

3) `UseAuthentication` cannot be used in the same pipeline as `UseAuthorization`

4) The methods need to be inside a `try-catch` block to work correctly

✅ **Answer: 2) `UseAuthorization` is placed before `UseAuthentication`, meaning users are never authenticated before authorization is checked — all requests will fail authorization**

---

**Q3. What does `app.Run()` do differently from `app.Use()` in the following code?**
```csharp
app.Use(async (context, next) =>
{
    await next(); // passes to next
});

app.Run(async context =>
{
    await context.Response.WriteAsync("Done");
});
```

1) `app.Run()` executes before `app.Use()` regardless of order

2) `app.Run()` is terminal — it ends the pipeline and never calls the next middleware; `app.Use()` passes the request forward

3) Both methods behave identically and are interchangeable

4) `app.Run()` only runs on POST requests, `app.Use()` on GET requests

✅ **Answer: 2) `app.Run()` is terminal — it ends the pipeline and never calls the request forward; `app.Use()` passes the request forward**

---

**Q4. What HTTP status code does the following middleware return when a request hits `/forbidden`?**
```csharp
app.Use(async (context, next) =>
{
    if (context.Request.Path == "/forbidden")
    {
        context.Response.StatusCode = 403;
        await context.Response.WriteAsync("Forbidden");
        return;
    }
    await next();
});
```

1) 401 Unauthorized

2) 404 Not Found

3) 500 Internal Server Error

4) 403 Forbidden

✅ **Answer: 4) 403 Forbidden**

---

**Q5. What is the purpose of `_next` in the following middleware constructor?**
```csharp
public class LoggingMiddleware
{
    private readonly RequestDelegate _next;

    public LoggingMiddleware(RequestDelegate next)
    {
        _next = next;
    }
}
```

1) `_next` holds a reference to the previous middleware that was executed

2) `_next` is the function representing the next middleware in the pipeline — calling it passes the request forward

3) `_next` stores the HTTP response that will be sent to the client

4) `_next` is used to restart the middleware pipeline from the beginning

✅ **Answer: 2) `_next` is the function representing the next middleware in the pipeline — calling it passes the request forward**

---

## 🟡 Medium Level

**Q6. What is the correct middleware pipeline order for the following requirements?**
```
Requirements:
- Handle exceptions globally
- Serve static assets
- Require HTTPS
- Authenticate and authorize users
- Map controller routes
```

1) `MapControllers → UseAuthentication → UseAuthorization → UseStaticFiles → UseHttpsRedirection → UseExceptionHandler`

2) `UseExceptionHandler → UseHttpsRedirection → UseStaticFiles → UseRouting → UseAuthentication → UseAuthorization → MapControllers`

3) `UseStaticFiles → UseExceptionHandler → UseAuthentication → UseRouting → MapControllers`

4) `UseAuthentication → UseExceptionHandler → UseHttpsRedirection → MapControllers`

✅ **Answer: 2) `UseExceptionHandler → UseHttpsRedirection → UseStaticFiles → UseRouting → UseAuthentication → UseAuthorization → MapControllers`**

---

**Q7. What does the following middleware class log and at what points?**
```csharp
public async Task InvokeAsync(HttpContext context)
{
    _logger.LogInformation("Request: {Method} {Path}",
        context.Request.Method, context.Request.Path);

    await _next(context);

    _logger.LogInformation("Response: {StatusCode}",
        context.Response.StatusCode);
}
```

1) It only logs after the response is sent to the client

2) It logs the HTTP method and path before the next middleware runs, and logs the response status code after the next middleware completes

3) It logs the full request and response body content

4) It logs only when an exception occurs during request processing

✅ **Answer: 2) It logs the HTTP method and path before the next middleware runs, and logs the response status code after the next middleware completes**

---

**Q8. What does the following exception middleware return when a `KeyNotFoundException` is thrown?**
```csharp
var response = exception switch
{
    ArgumentNullException _ => new { StatusCode = 400, Message = "Bad Request" },
    KeyNotFoundException _  => new { StatusCode = 404, Message = "Not Found" },
    _                       => new { StatusCode = 500, Message = "Internal Server Error" }
};
context.Response.StatusCode = response.StatusCode;
await context.Response.WriteAsJsonAsync(response);
```

1) 400 Bad Request with the message "Bad Request"

2) 500 Internal Server Error with the message "Internal Server Error"

3) 401 Unauthorized with the message "Unauthorized"

4) 404 Not Found with the message "Not Found"

✅ **Answer: 4) 404 Not Found with the message "Not Found"**

---

**Q9. What is the purpose of the `Stopwatch` in the following middleware?**
```csharp
public async Task InvokeAsync(HttpContext context)
{
    var sw = Stopwatch.StartNew();
    try
    {
        await _next(context);
    }
    finally
    {
        sw.Stop();
        _logger.LogInformation("Request took {Ms}ms", sw.ElapsedMilliseconds);
    }
}
```

1) It delays the request by a fixed number of milliseconds for rate limiting

2) It measures how long the entire downstream middleware and controller execution takes, then logs the elapsed time

3) It sets a maximum timeout for requests and cancels them if exceeded

4) It synchronises concurrent requests to prevent race conditions

✅ **Answer: 2) It measures how long the entire downstream middleware and controller execution takes, then logs the elapsed time**

---

**Q10. What does the following CORS configuration allow?**
```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowAll", policy =>
    {
        policy.AllowAnyOrigin()
              .AllowAnyMethod()
              .AllowAnyHeader();
    });
});
app.UseCors("AllowAll");
```

1) Only requests from `localhost` are allowed

2) Only GET requests from any origin are allowed

3) Requests from any origin, using any HTTP method and any header are allowed — fully open CORS policy

4) CORS is disabled and all cross-origin requests are blocked

✅ **Answer: 3) Requests from any origin, using any HTTP method and any header are allowed — fully open CORS policy**

---

## 🔴 Hard Level

**Q11. What is the issue in the following middleware registration, and what is the effect at runtime?**
```csharp
app.UseExceptionHandler("/error");
app.UseAuthentication();
app.UseAuthorization();
app.Run(async context =>
{
    await context.Response.WriteAsync("Terminal");
});
app.MapControllers(); // Registered after Run()
```

1) `UseAuthentication` is incorrectly placed — it should come before `UseExceptionHandler`

2) `app.Run()` is terminal and never calls `next()`, so `app.MapControllers()` is registered but will never execute — all requests return "Terminal"

3) `MapControllers` overrides `app.Run()` and processes controller routes correctly

4) There is no issue — middleware registered after `app.Run()` executes in parallel

✅ **Answer: 2) `app.Run()` is terminal and never calls `next()`, so `app.MapControllers()` is registered but will never execute — all requests return "Terminal"**

---

**Q12. In the following API Key Middleware, what happens when a request is made to `/api/public/health`?**
```csharp
public async Task InvokeAsync(HttpContext context)
{
    if (context.Request.Path.StartsWithSegments("/api/public"))
    {
        await _next(context);
        return;
    }

    if (!context.Request.Headers.TryGetValue("X-API-Key", out var key))
    {
        context.Response.StatusCode = 401;
        await context.Response.WriteAsync("API Key missing");
        return;
    }

    var valid = _config["ApiKey"];
    if (!valid.Equals(key))
    {
        context.Response.StatusCode = 401;
        await context.Response.WriteAsync("Invalid API Key");
        return;
    }

    await _next(context);
}
```

1) The middleware returns 401 because no API key header is present

2) The middleware validates the API key and only proceeds if it matches the configuration

3) The request is immediately passed to the next middleware without any API key validation — the public path is whitelisted

4) The middleware throws a `NullReferenceException` because headers are not checked for public paths

✅ **Answer: 3) The request is immediately passed to the next middleware without any API key validation — the public path is whitelisted**

---

**Q13. What would happen if the following middleware does NOT reset `context.Request.Body.Position = 0` after reading?**
```csharp
context.Request.EnableBuffering();
var body = await new StreamReader(context.Request.Body).ReadToEndAsync();
_logger.LogInformation("Body: {Body}", body);
// context.Request.Body.Position = 0;  <-- commented out
await _next(context);
```

1) The request body would be logged twice — once by middleware and once by the controller

2) The body stream would be at the end position when the controller tries to read it, resulting in an empty body and model binding failure

3) The application would throw a `StreamNotReadableException` immediately

4) The middleware would automatically reset the stream position before calling `_next`

✅ **Answer: 2) The body stream would be at the end position when the controller tries to read it, resulting in an empty body and model binding failure**

---

**Q14. What does the following test verify about the middleware?**
```csharp
[Fact]
public async Task InvokeAsync_Returns200_WhenNextSucceeds()
{
    var context = new DefaultHttpContext();
    context.Request.Method = "GET";
    context.Request.Path = "/api/products";

    RequestDelegate next = ctx =>
    {
        ctx.Response.StatusCode = 200;
        return Task.CompletedTask;
    };

    var middleware = new RequestLoggingMiddleware(next, loggerMock.Object);
    await middleware.InvokeAsync(context);

    Assert.Equal(200, context.Response.StatusCode);
}
```

1) It verifies that the middleware throws an exception for GET requests

2) It verifies that the middleware correctly passes the request to `next`, allowing the downstream delegate to set the 200 status code which is then confirmed

3) It verifies that the middleware returns 200 without calling `next`

4) It verifies that the logger is called exactly once with the path `/api/products`

✅ **Answer: 2) It verifies that the middleware correctly passes the request to `next`, allowing the downstream delegate to set the 200 status code which is then confirmed**

---

---

# 5. CODE-BASED MCQ – Question in Code + Options in Code

---

## 🟢 Easy Level

---

**Q1. Which option correctly implements a simple inline middleware that logs the request path?**

```csharp
// Add inline middleware to log every request path to the console
```

**1)**
```csharp
app.Run(async context =>
{
    Console.WriteLine(context.Request.Path); // ❌ Terminal — pipeline stops here
});
```

**2)**
```csharp
app.Use(async (context, next) =>
{
    Console.WriteLine($"Path: {context.Request.Path}"); // ✅ Logs path
    await next(); // ✅ Passes to next middleware
});
```

**3)**
```csharp
app.Use(async (context, next) =>
{
    await next(); // ❌ Logs nothing — no Console.WriteLine
    Console.WriteLine($"Path: {context.Request.Path}");
});
```

**4)**
```csharp
app.UseRouting();
Console.WriteLine("Path logged"); // ❌ Runs once at startup, not per request
```

✅ **Answer: 2)**
```csharp
app.Use(async (context, next) =>
{
    Console.WriteLine($"Path: {context.Request.Path}"); // Logs before next runs ✅
    await next(); // Continues pipeline ✅
});
```

---

**Q2. Which middleware pipeline order is correct for a basic Web API?**

```csharp
// Order the following: UseAuthorization, UseAuthentication,
// UseHttpsRedirection, MapControllers, UseExceptionHandler
```

**1)**
```csharp
app.MapControllers();
app.UseAuthentication();
app.UseAuthorization();
app.UseHttpsRedirection();
app.UseExceptionHandler("/error"); // ❌ Endpoints first — wrong order
```

**2)**
```csharp
app.UseExceptionHandler("/error");   // ✅ First — catches all errors
app.UseHttpsRedirection();           // ✅ Second — enforce HTTPS
app.UseAuthentication();             // ✅ Before authorization
app.UseAuthorization();              // ✅ After authentication
app.MapControllers();                // ✅ Last — terminal endpoint
```

**3)**
```csharp
app.UseAuthentication();
app.UseExceptionHandler("/error"); // ❌ Exception handler must be first
app.UseAuthorization();
app.MapControllers();
```

**4)**
```csharp
app.UseHttpsRedirection();
app.UseAuthorization();           // ❌ Authorization before authentication
app.UseAuthentication();
app.MapControllers();
```

✅ **Answer: 2)**
```csharp
app.UseExceptionHandler("/error"); // Wraps all — catches errors anywhere ✅
app.UseHttpsRedirection();         // Enforce HTTPS before any processing ✅
app.UseAuthentication();           // Identify the user ✅
app.UseAuthorization();            // Check permissions ✅
app.MapControllers();              // Handle the request ✅
```

---

**Q3. Which option correctly creates a custom middleware class with the required structure?**

```csharp
// Create middleware that adds a custom response header "X-App: MyAPI"
```

**1)**
```csharp
public class HeaderMiddleware
{
    public void Handle(HttpContext context)  // ❌ Wrong method name and signature
    {
        context.Response.Headers.Add("X-App", "MyAPI");
    }
}
```

**2)**
```csharp
public class HeaderMiddleware
{
    private readonly RequestDelegate _next;

    public HeaderMiddleware(RequestDelegate next)
    {
        _next = next;
    }

    public async Task InvokeAsync(HttpContext context) // ✅ Correct signature
    {
        context.Response.Headers.Add("X-App", "MyAPI");
        await _next(context); // ✅ Passes to next
    }
}
```

**3)**
```csharp
public static class HeaderMiddleware
{
    public static void AddHeader(HttpContext context) // ❌ Static — cannot be injected
    {
        context.Response.Headers.Add("X-App", "MyAPI");
    }
}
```

**4)**
```csharp
public class HeaderMiddleware : ControllerBase // ❌ Wrong base class
{
    public IActionResult AddHeader() => Ok();
}
```

✅ **Answer: 2)**
```csharp
public HeaderMiddleware(RequestDelegate next) { _next = next; }

public async Task InvokeAsync(HttpContext context)
{
    context.Response.Headers.Add("X-App", "MyAPI"); // Adds header ✅
    await _next(context);                            // Continues pipeline ✅
}
```

---

**Q4. Which option correctly short-circuits the pipeline for unauthenticated requests?**

```csharp
// Return 401 if the "X-Token" header is missing; otherwise continue
```

**1)**
```csharp
public async Task InvokeAsync(HttpContext context)
{
    await _next(context); // ❌ Always continues — no check
    if (!context.Request.Headers.ContainsKey("X-Token"))
        context.Response.StatusCode = 401;
}
```

**2)**
```csharp
public async Task InvokeAsync(HttpContext context)
{
    if (!context.Request.Headers.ContainsKey("X-Token"))
    {
        context.Response.StatusCode = 401; // ✅ Set status
        await context.Response.WriteAsync("Unauthorized"); // ✅ Write response
        return; // ✅ Short-circuit — don't call next
    }
    await _next(context); // ✅ Continue if valid
}
```

**3)**
```csharp
public async Task InvokeAsync(HttpContext context)
{
    if (!context.Request.Headers.ContainsKey("X-Token"))
        throw new UnauthorizedAccessException(); // ❌ Throws exception instead of returning 401
    await _next(context);
}
```

**4)**
```csharp
public async Task InvokeAsync(HttpContext context)
{
    context.Response.StatusCode = 401; // ❌ Always returns 401 — no condition
    await _next(context);
}
```

✅ **Answer: 2)**
```csharp
if (!context.Request.Headers.ContainsKey("X-Token"))
{
    context.Response.StatusCode = 401;
    await context.Response.WriteAsync("Unauthorized");
    return; // Short-circuits — next() is never called ✅
}
await _next(context);
```

---

**Q5. Which option correctly creates an extension method to register custom middleware?**

```csharp
// Create an extension method to register LoggingMiddleware cleanly
```

**1)**
```csharp
public class LoggingMiddlewareExtension
{
    public void Register(IApplicationBuilder app) // ❌ Not an extension method
    {
        app.UseMiddleware<LoggingMiddleware>();
    }
}
```

**2)**
```csharp
public static class MiddlewareExtensions
{
    public static IApplicationBuilder UseRequestLogging( // ✅ Extension method
        this IApplicationBuilder builder)
    {
        return builder.UseMiddleware<LoggingMiddleware>(); // ✅ Correct registration
    }
}
// Usage: app.UseRequestLogging();
```

**3)**
```csharp
public static void UseLogging(IApplicationBuilder app) // ❌ Missing 'this' keyword
{
    app.UseMiddleware<LoggingMiddleware>();
}
```

**4)**
```csharp
builder.Services.AddTransient<LoggingMiddleware>(); // ❌ Services != middleware pipeline
```

✅ **Answer: 2)**
```csharp
public static IApplicationBuilder UseRequestLogging(this IApplicationBuilder builder)
{
    return builder.UseMiddleware<LoggingMiddleware>();
}
// Enables: app.UseRequestLogging(); — clean and readable ✅
```

---

## 🟡 Medium Level

---

**Q6. Which code correctly implements Global Exception Handling Middleware that maps exception types to HTTP status codes?**

```csharp
// Handle ArgumentNullException → 400, KeyNotFoundException → 404, others → 500
```

**1)**
```csharp
public async Task InvokeAsync(HttpContext context)
{
    try { await _next(context); }
    catch (Exception)
    {
        context.Response.StatusCode = 500; // ❌ Always 500 — no type mapping
        await context.Response.WriteAsync("Error");
    }
}
```

**2)**
```csharp
public async Task InvokeAsync(HttpContext context)
{
    try { await _next(context); }
    catch (Exception ex)
    {
        var statusCode = ex switch
        {
            ArgumentNullException => 400,  // ✅
            KeyNotFoundException  => 404,  // ✅
            _                     => 500   // ✅ Default
        };
        context.Response.StatusCode = statusCode;
        await context.Response.WriteAsJsonAsync(new { Message = ex.Message });
    }
}
```

**3)**
```csharp
public async Task InvokeAsync(HttpContext context)
{
    await _next(context);
    // ❌ No try-catch — exceptions propagate unhandled
}
```

**4)**
```csharp
public async Task InvokeAsync(HttpContext context)
{
    catch (Exception ex) // ❌ Syntax error — catch without try
    {
        context.Response.StatusCode = 400;
    }
}
```

✅ **Answer: 2)**
```csharp
var statusCode = ex switch
{
    ArgumentNullException => 400,  // Client error ✅
    KeyNotFoundException  => 404,  // Not found ✅
    _                     => 500   // Unexpected server error ✅
};
// Switch expression maps exception types to meaningful HTTP codes
```

---

**Q7. Which middleware correctly measures request performance and warns on slow requests?**

```csharp
// Log all request durations; warn if duration exceeds 1000ms
```

**1)**
```csharp
public async Task InvokeAsync(HttpContext context)
{
    await _next(context);
    var sw = Stopwatch.StartNew(); // ❌ Started after next() — measures nothing
    _logger.LogInformation("Took {Ms}ms", sw.ElapsedMilliseconds);
}
```

**2)**
```csharp
public async Task InvokeAsync(HttpContext context)
{
    var sw = Stopwatch.StartNew(); // ✅ Started before next()
    try { await _next(context); }
    finally
    {
        sw.Stop();
        _logger.LogInformation("Took {Ms}ms", sw.ElapsedMilliseconds);
        if (sw.ElapsedMilliseconds > 1000)
            _logger.LogWarning("Slow request: {Ms}ms", sw.ElapsedMilliseconds); // ✅
    }
}
```

**3)**
```csharp
public async Task InvokeAsync(HttpContext context)
{
    var sw = Stopwatch.StartNew();
    await _next(context);
    sw.Stop();
    _logger.LogInformation("Took {Ms}ms", sw.ElapsedMilliseconds);
    // ❌ No warning for slow requests; no finally — log skipped on exception
}
```

**4)**
```csharp
public async Task InvokeAsync(HttpContext context)
{
    Thread.Sleep(1000); // ❌ Hard-coded delay — not measurement
    await _next(context);
}
```

✅ **Answer: 2)**
```csharp
var sw = Stopwatch.StartNew();   // Before next() — starts timing ✅
try { await _next(context); }
finally
{
    sw.Stop();
    _logger.LogInformation("Took {Ms}ms", sw.ElapsedMilliseconds); // Always logs ✅
    if (sw.ElapsedMilliseconds > 1000)
        _logger.LogWarning("Slow: {Ms}ms", sw.ElapsedMilliseconds); // Warns on slow ✅
}
```

---

**Q8. Which code correctly registers multiple custom middleware components in the right order?**

```csharp
// Register: ExceptionMiddleware, PerformanceMiddleware,
//           LoggingMiddleware, ApiKeyMiddleware
// Exception handling must be outermost; ApiKey last before controllers
```

**1)**
```csharp
app.UseMiddleware<ApiKeyMiddleware>();           // ❌ API key before exception handling
app.UseMiddleware<LoggingMiddleware>();
app.UseMiddleware<PerformanceMiddleware>();
app.UseMiddleware<ExceptionMiddleware>();
app.MapControllers();
```

**2)**
```csharp
app.UseMiddleware<ExceptionMiddleware>();        // ✅ Outermost — catches all errors
app.UseMiddleware<PerformanceMiddleware>();      // ✅ Times full request
app.UseMiddleware<LoggingMiddleware>();          // ✅ Logs request/response
app.UseMiddleware<ApiKeyMiddleware>();           // ✅ Auth check before controllers
app.MapControllers();                           // ✅ Terminal handler
```

**3)**
```csharp
app.MapControllers();                           // ❌ Endpoints registered first
app.UseMiddleware<ExceptionMiddleware>();
app.UseMiddleware<ApiKeyMiddleware>();
```

**4)**
```csharp
app.UseMiddleware<LoggingMiddleware>();
app.UseMiddleware<ApiKeyMiddleware>();
app.UseMiddleware<ExceptionMiddleware>();        // ❌ Exception handler not first
app.UseMiddleware<PerformanceMiddleware>();
app.MapControllers();
```

✅ **Answer: 2)**
```csharp
app.UseMiddleware<ExceptionMiddleware>();   // 1 — wraps everything ✅
app.UseMiddleware<PerformanceMiddleware>(); // 2 — times all downstream ✅
app.UseMiddleware<LoggingMiddleware>();     // 3 — logs request details ✅
app.UseMiddleware<ApiKeyMiddleware>();      // 4 — validates API key ✅
app.MapControllers();                      // 5 — terminal handler ✅
```

---

**Q9. Which code correctly implements a CORS policy that only allows a specific origin?**

```csharp
// Allow only "https://myfrontend.com" — any method, any header
```

**1)**
```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("Strict", policy =>
        policy.AllowAnyOrigin()); // ❌ AllowAnyOrigin — not restricted to one domain
});
app.UseCors("Strict");
```

**2)**
```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("Strict", policy =>
        policy.WithOrigins("https://myfrontend.com") // ✅ Specific origin
              .AllowAnyMethod()
              .AllowAnyHeader());
});
app.UseCors("Strict"); // ✅
```

**3)**
```csharp
app.UseCors(); // ❌ No policy defined — uses default which blocks all origins
```

**4)**
```csharp
builder.Services.AddCors();
app.UseCors(policy => policy.AllowAnyOrigin().AllowCredentials()); 
// ❌ AllowAnyOrigin + AllowCredentials is not allowed by browsers
```

✅ **Answer: 2)**
```csharp
policy.WithOrigins("https://myfrontend.com") // Restricts to one origin ✅
      .AllowAnyMethod()                        // Any HTTP method ✅
      .AllowAnyHeader();                       // Any headers ✅
app.UseCors("Strict");                         // Apply named policy ✅
```

---

**Q10. Which test correctly verifies that the middleware short-circuits with 401 when the API key header is missing?**

```csharp
// Test: ApiKeyMiddleware should return 401 when X-API-Key header is absent
```

**1)**
```csharp
[Fact]
public async Task MissingKey_Returns200()  // ❌ Wrong expectation
{
    var context = new DefaultHttpContext();
    RequestDelegate next = ctx => Task.CompletedTask;
    var middleware = new ApiKeyMiddleware(next, _config);
    await middleware.InvokeAsync(context);
    Assert.Equal(200, context.Response.StatusCode); // ❌ Should be 401
}
```

**2)**
```csharp
[Fact]
public async Task MissingKey_Returns401()  // ✅ Correct test name
{
    var context = new DefaultHttpContext();
    // No X-API-Key header added ✅
    bool nextCalled = false;
    RequestDelegate next = ctx => { nextCalled = true; return Task.CompletedTask; };
    var middleware = new ApiKeyMiddleware(next, _config);

    await middleware.InvokeAsync(context);

    Assert.Equal(401, context.Response.StatusCode); // ✅
    Assert.False(nextCalled); // ✅ Pipeline short-circuited
}
```

**3)**
```csharp
[Fact]
public async Task MissingKey_Returns401()
{
    var context = new DefaultHttpContext();
    context.Request.Headers["X-API-Key"] = "valid-key"; // ❌ Header IS present — wrong test setup
    var middleware = new ApiKeyMiddleware(next, _config);
    await middleware.InvokeAsync(context);
    Assert.Equal(401, context.Response.StatusCode);
}
```

**4)**
```csharp
[Fact]
public async Task MissingKey_Throws()
{
    var context = new DefaultHttpContext();
    var middleware = new ApiKeyMiddleware(next, _config);
    await Assert.ThrowsAsync<Exception>( // ❌ Middleware returns 401, not throws
        () => middleware.InvokeAsync(context));
}
```

✅ **Answer: 2)**
```csharp
Assert.Equal(401, context.Response.StatusCode); // Correct status ✅
Assert.False(nextCalled);                        // Pipeline was short-circuited ✅
// Both assertions together confirm middleware behaved correctly
```

---

## 🔴 Hard Level

---

**Q11. Which code correctly implements Request/Response Body Logging Middleware with proper stream handling?**

```csharp
// Log request body before processing; log response body after processing
```

**1)**
```csharp
public async Task InvokeAsync(HttpContext context)
{
    var reqBody = await new StreamReader(context.Request.Body).ReadToEndAsync();
    _logger.LogInformation("Request: {Body}", reqBody);
    // ❌ Stream not reset — controller gets empty body
    await _next(context);
}
```

**2)**
```csharp
public async Task InvokeAsync(HttpContext context)
{
    context.Request.EnableBuffering();                          // ✅ Allow re-read
    var reqBody = await new StreamReader(context.Request.Body).ReadToEndAsync();
    _logger.LogInformation("Request: {Body}", reqBody);
    context.Request.Body.Position = 0;                         // ✅ Reset for controller

    var originalStream = context.Response.Body;
    using var buffer = new MemoryStream();
    context.Response.Body = buffer;                            // ✅ Intercept response

    await _next(context);

    buffer.Seek(0, SeekOrigin.Begin);
    var resBody = await new StreamReader(buffer).ReadToEndAsync();
    _logger.LogInformation("Response: {Body}", resBody);
    buffer.Seek(0, SeekOrigin.Begin);
    await buffer.CopyToAsync(originalStream);                  // ✅ Send to client
}
```

**3)**
```csharp
public async Task InvokeAsync(HttpContext context)
{
    _logger.LogInformation("Request received");
    await _next(context);
    _logger.LogInformation("Response sent");
    // ❌ Logs nothing about body content — just timing markers
}
```

**4)**
```csharp
public async Task InvokeAsync(HttpContext context)
{
    var reqBody = context.Request.Body.ToString(); // ❌ Stream.ToString() returns type name, not content
    _logger.LogInformation("Request: {Body}", reqBody);
    await _next(context);
}
```

✅ **Answer: 2)**
```csharp
context.Request.EnableBuffering();     // Makes body re-readable ✅
context.Request.Body.Position = 0;     // Resets for controller binding ✅
context.Response.Body = buffer;        // Intercepts response stream ✅
await buffer.CopyToAsync(originalStream); // Sends captured response to client ✅
```

---

**Q12. Which implementation correctly handles both Development and Production environments with appropriate middleware?**

```csharp
// Development: Show detailed exceptions + Swagger
// Production: Generic error page + HSTS + HTTPS redirect
```

**1)**
```csharp
app.UseDeveloperExceptionPage(); // ❌ Always shows detailed errors — security risk in prod
app.UseSwagger();
app.UseHttpsRedirection();
app.MapControllers();
```

**2)**
```csharp
if (app.Environment.IsDevelopment())
{
    app.UseDeveloperExceptionPage(); // ✅ Detailed errors in dev only
    app.UseSwagger();
    app.UseSwaggerUI();
}
else
{
    app.UseExceptionHandler("/error"); // ✅ Generic handler in prod
    app.UseHsts();                     // ✅ HSTS in prod only
    app.UseHttpsRedirection();         // ✅ Enforce HTTPS in prod
}
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
```

**3)**
```csharp
app.UseExceptionHandler("/error");
app.UseHsts();
if (app.Environment.IsDevelopment())
    app.UseSwagger(); // ❌ Exception handler missing from dev — unhandled errors in dev
app.MapControllers();
```

**4)**
```csharp
app.UseSwagger();                     // ❌ Swagger exposed in production
app.UseDeveloperExceptionPage();      // ❌ Detailed errors in production — security risk
app.UseExceptionHandler("/error");
app.MapControllers();
```

✅ **Answer: 2)**
```csharp
if (IsDevelopment)
{
    app.UseDeveloperExceptionPage(); // Full stack traces for devs ✅
    app.UseSwagger() / UseSwaggerUI(); // API explorer in dev ✅
}
else
{
    app.UseExceptionHandler("/error"); // Generic error response ✅
    app.UseHsts();                     // Force HTTPS in prod ✅
}
```

---

**Q13. Which code correctly demonstrates how middleware can add Scoped services via `InvokeAsync` parameter injection?**

```csharp
// Middleware needs IProductRepository (Scoped) — cannot store it as a field
```

**1)**
```csharp
public class AuditMiddleware
{
    private readonly IProductRepository _repo; // ❌ Scoped stored in middleware field

    public AuditMiddleware(RequestDelegate next, IProductRepository repo)
    {
        _repo = repo; // ❌ Middleware is effectively Singleton — captive dependency
    }

    public async Task InvokeAsync(HttpContext context)
    {
        await _next(context);
    }
}
```

**2)**
```csharp
public class AuditMiddleware
{
    private readonly RequestDelegate _next;

    public AuditMiddleware(RequestDelegate next) // ✅ Only Singleton services in constructor
    {
        _next = next;
    }

    public async Task InvokeAsync(HttpContext context, IProductRepository repo) // ✅ Scoped injected per request
    {
        await repo.LogAccessAsync(context.Request.Path);
        await _next(context);
    }
}
```

**3)**
```csharp
public class AuditMiddleware
{
    public async Task InvokeAsync(HttpContext context)
    {
        var repo = new ProductRepository(); // ❌ Bypasses DI entirely
        await repo.LogAccessAsync(context.Request.Path);
        await _next(context);
    }
}
```

**4)**
```csharp
public class AuditMiddleware
{
    public async Task InvokeAsync(HttpContext context)
    {
        var repo = context.RequestServices.GetService<IProductRepository>(); // ⚠️ Service locator — works but not preferred
        await _next(context);
    }
}
```

✅ **Answer: 2)**
```csharp
public AuditMiddleware(RequestDelegate next) // Singleton-safe constructor ✅
{
    _next = next;
}

public async Task InvokeAsync(HttpContext context, IProductRepository repo) // Scoped per-request ✅
{
    await repo.LogAccessAsync(context.Request.Path); // ✅ Fresh repo per request
    await _next(context);
}
// ASP.NET Core DI resolves Scoped services via InvokeAsync parameters automatically
```

---

**Q14. Which code correctly identifies all middleware anti-patterns and shows the fixed version?**

```csharp
// BEFORE — Multiple anti-patterns present
app.UseAuthorization();                          // Anti-pattern A
app.UseAuthentication();
app.Run(async ctx => await ctx.Response.WriteAsync("Terminal")); // Anti-pattern B
app.UseMiddleware<LoggingMiddleware>();           // Anti-pattern C
app.MapControllers();                            // Anti-pattern D
```

**1)**
```csharp
// "Fix" — just reordered authentication and authorization
app.UseAuthentication();
app.UseAuthorization();
app.Run(async ctx => await ctx.Response.WriteAsync("Terminal")); // ❌ Still terminal before controllers
app.UseMiddleware<LoggingMiddleware>();
app.MapControllers();
```

**2)**
```csharp
// ✅ Fully corrected pipeline
app.UseMiddleware<LoggingMiddleware>();  // A-fix: Logging first (or after exception handler)
app.UseAuthentication();                // B-fix: Authentication before Authorization
app.UseAuthorization();                 // C-fix: Authorization after Authentication
// D-fix: app.Run() removed — was blocking MapControllers
app.MapControllers();                   // Terminal endpoint — correctly last ✅
```

**3)**
```csharp
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
app.Run(async ctx => await ctx.Response.WriteAsync("Terminal")); // ❌ Run after MapControllers — unreachable
app.UseMiddleware<LoggingMiddleware>();
```

**4)**
```csharp
app.UseMiddleware<LoggingMiddleware>();
app.UseAuthorization();    // ❌ Still before Authentication
app.UseAuthentication();
app.MapControllers();
```

✅ **Answer: 2)**
```csharp
// Anti-pattern A fixed: UseAuthentication before UseAuthorization ✅
// Anti-pattern B fixed: app.Run() removed — it was short-circuiting MapControllers ✅
// Anti-pattern C fixed: LoggingMiddleware now executes (was after Run()) ✅
// Anti-pattern D fixed: MapControllers is now the true terminal handler ✅
```

---

**Q15. Which code correctly demonstrates a complete, production-ready custom middleware with proper DI, logging, exception safety, and extension method?**

```csharp
// Build a complete RequestTimingMiddleware that is production-ready
```

**1)**
```csharp
public class RequestTimingMiddleware
{
    public async Task InvokeAsync(HttpContext context) // ❌ No _next — always short-circuits
    {
        var sw = Stopwatch.StartNew();
        sw.Stop();
        Console.WriteLine(sw.ElapsedMilliseconds); // ❌ Console instead of ILogger
    }
}
```

**2)**
```csharp
public class RequestTimingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<RequestTimingMiddleware> _logger; // ✅ ILogger injected

    public RequestTimingMiddleware(RequestDelegate next, ILogger<RequestTimingMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        var sw = Stopwatch.StartNew();       // ✅ Start before next()
        try
        {
            await _next(context);            // ✅ Calls next middleware
        }
        finally
        {
            sw.Stop();
            _logger.LogInformation(          // ✅ Structured logging
                "{Method} {Path} → {Status} in {Ms}ms",
                context.Request.Method,
                context.Request.Path,
                context.Response.StatusCode,
                sw.ElapsedMilliseconds);
        }
    }
}

public static class RequestTimingExtensions
{
    public static IApplicationBuilder UseRequestTiming(this IApplicationBuilder app) // ✅ Extension method
        => app.UseMiddleware<RequestTimingMiddleware>();
}
// Usage: app.UseRequestTiming();
```

**3)**
```csharp
public class RequestTimingMiddleware
{
    private static readonly Stopwatch _sw = new(); // ❌ Static Stopwatch — shared across requests, not thread-safe

    public async Task InvokeAsync(HttpContext context)
    {
        _sw.Restart();
        await _next(context);
        _sw.Stop();
        Console.WriteLine(_sw.ElapsedMilliseconds); // ❌ Not structured logging
    }
}
```

**4)**
```csharp
public class RequestTimingMiddleware
{
    public async Task InvokeAsync(HttpContext context)
    {
        await _next(context);
        var sw = Stopwatch.StartNew(); // ❌ Started after next() — only measures post-processing time
        _logger.LogInformation("Took {Ms}ms", sw.ElapsedMilliseconds);
    }
}
```

✅ **Answer: 2)**
```csharp
private readonly ILogger _logger;                      // Singleton-safe DI ✅
var sw = Stopwatch.StartNew();                          // Before next() ✅
try { await _next(context); }
finally { sw.Stop(); _logger.LogInformation(...); }    // Always logs ✅
public static IApplicationBuilder UseRequestTiming(...)// Clean extension method ✅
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

*Chapter: Middleware and Request Pipeline | Pages: Middleware Fundamentals · Built-in and Custom Middleware*
*Course: .NET Core Web API | Generated: May 2026*
