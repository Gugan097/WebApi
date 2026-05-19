# .NET Core Web API – Question Bank
### Chapter: Controllers, Actions, and Routing | Pages: Controllers and Actions · Routing · Response Handling · Model Binding

---

# 1. DESCRIPTIVE TYPE (with Answers)

---

## 🟢 Easy Level

**Q1. What is a Controller in .NET Core Web API?**
**Answer:** A Controller is a class that handles incoming HTTP requests (GET, POST, PUT, DELETE) and returns appropriate HTTP responses (like 200 OK, 404 Not Found). It acts as the main entry point for clients to interact with the API.

---

**Q2. What is the purpose of the `[ApiController]` attribute?**
**Answer:** The `[ApiController]` attribute enables API-specific behaviors such as automatic model validation (returning 400 Bad Request when input is invalid), binding source inference, and problem details for error responses. It simplifies controller development by removing repetitive validation checks.

---

**Q3. What does the `[Route("api/[controller]")]` attribute do?**
**Answer:** It sets the base URL route for a controller by replacing `[controller]` with the controller's class name (minus "Controller"). For example, `ProductsController` becomes accessible at `/api/products`.

---

**Q4. What is the difference between `IActionResult` and `ActionResult<T>`?**
**Answer:** `IActionResult` is flexible and allows returning any HTTP response (200, 404, 400, etc.) without a specific type. `ActionResult<T>` adds compile-time type safety — it documents the return type in Swagger and allows implicit conversion from `T` to a 200 OK response.

---

**Q5. What is Model Binding in ASP.NET Core Web API?**
**Answer:** Model binding is the process of automatically mapping HTTP request data (from route, query string, body, headers, or form) to action method parameters. It handles type conversion so developers can work with strongly typed C# objects instead of raw strings.

---

**Q6. What are the two main types of routing in ASP.NET Core?**
**Answer:** The two main types are **Conventional Routing** (routes defined centrally in `Program.cs`) and **Attribute Routing** (routes defined directly on controllers and action methods using attributes like `[HttpGet]`, `[Route]`). Web APIs primarily use attribute routing.

---

## 🟡 Medium Level

**Q7. Explain the standard HTTP status codes used in RESTful controller actions and when to use each.**
**Answer:** `200 OK` is returned when a request succeeds and data is sent back. `201 Created` is returned after successfully creating a resource, usually with a Location header. `204 No Content` signals success with no response body, used for updates and deletes. `400 Bad Request` is returned when the client sends invalid data. `404 Not Found` is returned when the requested resource doesn't exist. `401 Unauthorized` and `403 Forbidden` handle authentication and authorization failures respectively.

---

**Q8. What is the difference between `[FromRoute]`, `[FromQuery]`, and `[FromBody]`?**
**Answer:** `[FromRoute]` extracts parameter values from the URL path (e.g., `/api/products/5`). `[FromQuery]` extracts values from the query string (e.g., `?page=1`). `[FromBody]` reads the value from the HTTP request body, typically as JSON. Each attribute makes the binding source explicit and unambiguous. Without these attributes, ASP.NET Core infers the source — simple types come from route/query, complex types come from the body.

---

**Q9. What are Route Constraints and why are they useful?**
**Answer:** Route constraints restrict what values a route parameter will match before binding occurs. For example, `{id:int}` ensures the route only matches when `id` is an integer, and `{id:int:min(1)}` further ensures it is at least 1. If a request doesn't satisfy the constraint, a 404 Not Found is returned instead of invalid data reaching the action. Constraints improve both API robustness and security by filtering invalid inputs at the routing level.

---

**Q10. What is Dependency Injection (DI) and how is constructor injection used in a Web API controller?**
**Answer:** Dependency Injection is a design pattern where a class receives its dependencies from an external source (the DI container) instead of creating them itself. In ASP.NET Core, services are registered in `Program.cs` using `builder.Services.AddScoped<IService, Service>()`. The controller declares the dependency as a constructor parameter, and the DI container automatically provides the correct implementation when the controller is instantiated. This makes controllers testable and loosely coupled.

---

**Q11. What is the purpose of DTOs (Data Transfer Objects) and how do they differ from domain models?**
**Answer:** DTOs are simple objects used to carry data between the client and the API — they define exactly what data is sent in requests and returned in responses. Domain models (entities) represent the internal business structure and map to database tables. By using DTOs, you prevent exposing sensitive fields (like passwords or internal IDs), decouple the API contract from the database schema, and apply input-specific validation. DTOs sit in the `DTOs/` folder while entities live in `Models/`.

---

**Q12. What are the three DI service lifetimes in ASP.NET Core and when should each be used?**
**Answer:** **Transient** creates a new instance every time the service is requested — suitable for lightweight, stateless services. **Scoped** creates one instance per HTTP request — suitable for services like `DbContext` that should be shared within a single request but not across requests. **Singleton** creates one instance for the entire application lifetime — suitable for services that are stateless and thread-safe, like configuration readers or caching services.

---

## 🔴 Hard Level

**Q13. Explain the full model binding flow from HTTP request to action method parameter.**
**Answer:** When an HTTP request arrives, the routing middleware matches the URL and HTTP method to a controller action. The model binder then examines the action's parameters and searches for matching values across multiple sources in a defined order: route data, query string, form data, and finally the request body. For each parameter, the binder reads the raw string value from the appropriate source and converts it to the target .NET type using type converters. If the parameter has validation attributes (like `[Required]` or `[Range]`), validation runs after binding. If validation fails and `[ApiController]` is applied, a 400 Bad Request is automatically returned with error details. Only after successful binding and validation does the action method execute.

---

**Q14. What are the key differences between `PUT` and `PATCH` in terms of controller implementation, and when should each be used?**
**Answer:** `PUT` is used for full resource replacement — the client sends the entire resource in the request body, and the server replaces all fields. If a field is omitted, it may be set to null or default. The action should accept a complete DTO with all fields. `PATCH` is used for partial updates — only the fields specified in the request body are changed, and other fields remain untouched. In ASP.NET Core, PATCH is typically implemented using `JsonPatchDocument<T>` which describes a set of changes to apply. Use `PUT` when the client always has the full resource data, and use `PATCH` when efficiency matters or only a subset of fields needs updating (e.g., changing just a user's email).

---

**Q15. How does the `[ApiController]` attribute change default controller behavior compared to a plain `ControllerBase` controller?**
**Answer:** Without `[ApiController]`, you must manually check `ModelState.IsValid` in every action and return `BadRequest(ModelState)` if validation fails. You also need to explicitly specify `[FromBody]` on complex type parameters. With `[ApiController]`, model validation is automatic — if the model is invalid, a structured 400 response is returned before the action executes. Binding source inference is enabled so complex types automatically bind from the body. The attribute also enables multipart/form-data inference for `IFormFile` parameters and returns standardized ProblemDetails-formatted error responses. These behaviors significantly reduce boilerplate and enforce API best practices consistently.

---

**Q16. Explain advanced route constraints with examples of integer, string, GUID, and regex constraints and how they affect request matching.**
**Answer:** Route constraints run before model binding and filter requests that don't match the expected format. Integer constraints like `{id:int}` accept only valid integers, and `{id:int:min(1)}` further requires the value to be at least 1 — negative or zero IDs return 404. String constraints like `{name:alpha}` accept only alphabetic characters, while `{code:length(5)}` requires exactly 5 characters. GUID constraints like `{id:guid}` ensure the segment is a valid globally unique identifier, commonly used for resource IDs. Regex constraints like `{ssn:regex(^\\d{3}-\\d{2}-\\d{4}$)}` validate against a custom pattern. Multiple constraints can be chained: `{id:int:range(1,100)}` enforces both type and range. When no constraint matches, the route simply doesn't match — the framework tries other routes before returning 404, making constraints a clean way to overload routes for different data types.

---

---

# 2. MCQ – OPTIONS HORIZONTAL

---

## 🟢 Easy Level

**Q1. Which base class should a Web API controller inherit from?**

1) Controller &nbsp;&nbsp;&nbsp; 2) ControllerBase &nbsp;&nbsp;&nbsp; 3) ApiController &nbsp;&nbsp;&nbsp; 4) BaseController

✅ **Answer: 2) ControllerBase**

---

**Q2. Which HTTP method attribute is used to handle a GET request in a controller?**

1) [HttpPost] &nbsp;&nbsp;&nbsp; 2) [HttpPut] &nbsp;&nbsp;&nbsp; 3) [HttpGet] &nbsp;&nbsp;&nbsp; 4) [HttpDelete]

✅ **Answer: 3) [HttpGet]**

---

**Q3. What does `return Ok(data)` send as the HTTP status code?**

1) 201 Created &nbsp;&nbsp;&nbsp; 2) 204 No Content &nbsp;&nbsp;&nbsp; 3) 400 Bad Request &nbsp;&nbsp;&nbsp; 4) 200 OK

✅ **Answer: 4) 200 OK**

---

**Q4. Which attribute extracts data from the HTTP request body?**

1) [FromRoute] &nbsp;&nbsp;&nbsp; 2) [FromQuery] &nbsp;&nbsp;&nbsp; 3) [FromHeader] &nbsp;&nbsp;&nbsp; 4) [FromBody]

✅ **Answer: 4) [FromBody]**

---

**Q5. What does `return NoContent()` return?**

1) 200 OK with empty body &nbsp;&nbsp;&nbsp; 2) 204 No Content &nbsp;&nbsp;&nbsp; 3) 404 Not Found &nbsp;&nbsp;&nbsp; 4) 400 Bad Request

✅ **Answer: 2) 204 No Content**

---

**Q6. Which attribute extracts a value from the URL path segment?**

1) [FromBody] &nbsp;&nbsp;&nbsp; 2) [FromHeader] &nbsp;&nbsp;&nbsp; 3) [FromRoute] &nbsp;&nbsp;&nbsp; 4) [FromForm]

✅ **Answer: 3) [FromRoute]**

---

**Q7. Which return type provides both flexibility and compile-time type safety in Web API actions?**

1) IActionResult &nbsp;&nbsp;&nbsp; 2) void &nbsp;&nbsp;&nbsp; 3) ActionResult&lt;T&gt; &nbsp;&nbsp;&nbsp; 4) string

✅ **Answer: 3) ActionResult&lt;T&gt;**

---

## 🟡 Medium Level

**Q8. What HTTP status code does `return CreatedAtAction(...)` return?**

1) 200 OK &nbsp;&nbsp;&nbsp; 2) 204 No Content &nbsp;&nbsp;&nbsp; 3) 201 Created &nbsp;&nbsp;&nbsp; 4) 400 Bad Request

✅ **Answer: 3) 201 Created**

---

**Q9. What does `{id:int:min(1)}` as a route constraint ensure?**

1) id must be a string with minimum length 1 &nbsp;&nbsp;&nbsp; 2) id must be an integer greater than or equal to 1 &nbsp;&nbsp;&nbsp; 3) id must be a GUID &nbsp;&nbsp;&nbsp; 4) id is optional and defaults to 1

✅ **Answer: 2) id must be an integer greater than or equal to 1**

---

**Q10. Which DI service lifetime creates a new instance per HTTP request?**

1) Transient &nbsp;&nbsp;&nbsp; 2) Singleton &nbsp;&nbsp;&nbsp; 3) Scoped &nbsp;&nbsp;&nbsp; 4) Temporary

✅ **Answer: 3) Scoped**

---

**Q11. What does `[FromQuery]` bind data from?**

1) The URL path segment &nbsp;&nbsp;&nbsp; 2) The HTTP request body &nbsp;&nbsp;&nbsp; 3) The query string (e.g., ?page=1) &nbsp;&nbsp;&nbsp; 4) HTTP request headers

✅ **Answer: 3) The query string (e.g., ?page=1)**

---

**Q12. What happens automatically when `[ApiController]` is applied and model validation fails?**

1) The action still executes and the developer must check ModelState &nbsp;&nbsp;&nbsp; 2) A 500 Internal Server Error is returned &nbsp;&nbsp;&nbsp; 3) A structured 400 Bad Request response is returned automatically &nbsp;&nbsp;&nbsp; 4) The request is silently ignored

✅ **Answer: 3) A structured 400 Bad Request response is returned automatically**

---

**Q13. Which HTTP method is used for a partial update of a resource?**

1) PUT &nbsp;&nbsp;&nbsp; 2) POST &nbsp;&nbsp;&nbsp; 3) GET &nbsp;&nbsp;&nbsp; 4) PATCH

✅ **Answer: 4) PATCH**

---

**Q14. Which validation attribute ensures a property value falls within a number range?**

1) [Required] &nbsp;&nbsp;&nbsp; 2) [StringLength] &nbsp;&nbsp;&nbsp; 3) [Range] &nbsp;&nbsp;&nbsp; 4) [RegularExpression]

✅ **Answer: 3) [Range]**

---

## 🔴 Hard Level

**Q15. What is the correct order of the model binding flow in ASP.NET Core?**

1) Validation → Routing → Binding → Action Method &nbsp;&nbsp;&nbsp; 2) Routing → Binding → Validation → Action Method &nbsp;&nbsp;&nbsp; 3) Binding → Routing → Action Method → Validation &nbsp;&nbsp;&nbsp; 4) Action Method → Routing → Binding → Validation

✅ **Answer: 2) Routing → Binding → Validation → Action Method**

---

**Q16. Which approach correctly demonstrates a stateless RESTful API when a client needs to authenticate?**

1) Server stores the user session and looks it up on each request &nbsp;&nbsp;&nbsp; 2) Client sends a JWT token in the Authorization header with every request — the server validates it without storing state &nbsp;&nbsp;&nbsp; 3) The server saves the user ID in memory after first login &nbsp;&nbsp;&nbsp; 4) The controller stores the current user in a static field

✅ **Answer: 2) Client sends a JWT token in the Authorization header with every request — the server validates it without storing state**

---

**Q17. What is the key benefit of using `CreatedAtAction` instead of just `Ok()` after creating a resource?**

1) It returns 200 instead of 201 which is more compatible &nbsp;&nbsp;&nbsp; 2) It returns 201 Created and includes a Location header pointing to the newly created resource's URL &nbsp;&nbsp;&nbsp; 3) It automatically saves the resource to the database &nbsp;&nbsp;&nbsp; 4) It prevents duplicate creation by checking the database

✅ **Answer: 2) It returns 201 Created and includes a Location header pointing to the newly created resource's URL**

---

**Q18. A developer registers `DbContext` as Singleton. What is the main problem?**

1) Singleton services are not supported in ASP.NET Core &nbsp;&nbsp;&nbsp; 2) DbContext is not thread-safe — sharing one instance across requests causes data corruption and concurrency issues &nbsp;&nbsp;&nbsp; 3) Singleton services cannot be injected into controllers &nbsp;&nbsp;&nbsp; 4) Swagger will not display the endpoints correctly

✅ **Answer: 2) DbContext is not thread-safe — sharing one instance across requests causes data corruption and concurrency issues**

---

---

# 3. MCQ – OPTIONS VERTICAL

---

## 🟢 Easy Level

**Q1. Which attribute defines the base route for all actions in a controller?**

1) [HttpGet]

2) [ApiController]

3) [Route("api/[controller]")]

4) [FromBody]

✅ **Answer: 3) [Route("api/[controller]")]**

---

**Q2. What does `return NotFound()` return?**

1) 200 OK

2) 201 Created

3) 400 Bad Request

4) 404 Not Found

✅ **Answer: 4) 404 Not Found**

---

**Q3. Which HTTP method is used to create a new resource?**

1) GET

2) DELETE

3) POST

4) PUT

✅ **Answer: 3) POST**

---

**Q4. Which attribute extracts data from the query string in a URL?**

1) [FromBody]

2) [FromRoute]

3) [FromForm]

4) [FromQuery]

✅ **Answer: 4) [FromQuery]**

---

**Q5. What does `return BadRequest(error)` return?**

1) 500 Internal Server Error

2) 404 Not Found

3) 400 Bad Request

4) 204 No Content

✅ **Answer: 3) 400 Bad Request**

---

**Q6. Which validation attribute ensures a string property is not null or empty?**

1) [StringLength]

2) [Range]

3) [Required]

4) [Compare]

✅ **Answer: 3) [Required]**

---

## 🟡 Medium Level

**Q7. What is the purpose of `[ProducesResponseType]` on an action method?**

1) It changes the HTTP method the action handles

2) It documents the possible response types and status codes for Swagger/OpenAPI

3) It validates the request body automatically

4) It sets the content type of the response to XML

✅ **Answer: 2) It documents the possible response types and status codes for Swagger/OpenAPI**

---

**Q8. What DI lifetime creates one instance for the entire application?**

1) Transient

2) Scoped

3) Temporary

4) Singleton

✅ **Answer: 4) Singleton**

---

**Q9. Which binding source attribute reads data from an HTML form submission?**

1) [FromBody]

2) [FromRoute]

3) [FromForm]

4) [FromHeader]

✅ **Answer: 3) [FromForm]**

---

**Q10. What is the correct route constraint to ensure a parameter is a valid GUID?**

1) {id:int}

2) {id:string}

3) {id:guid}

4) {id:alpha}

✅ **Answer: 3) {id:guid}**

---

**Q11. Which validation attribute checks that two properties (like Password and ConfirmPassword) have the same value?**

1) [Required]

2) [EmailAddress]

3) [Compare]

4) [Range]

✅ **Answer: 3) [Compare]**

---

**Q12. What does `[FromHeader(Name = "X-API-Key")]` do?**

1) Sets a response header named X-API-Key

2) Reads the value of the X-API-Key header from the incoming request and binds it to the parameter

3) Validates that the API key exists in the database

4) Adds the X-API-Key header to the Swagger documentation only

✅ **Answer: 2) Reads the value of the X-API-Key header from the incoming request and binds it to the parameter**

---

## 🔴 Hard Level

**Q13. A singleton service injects a scoped service directly in its constructor. What happens?**

1) The scoped service is recreated on every use automatically

2) It throws a runtime error — "Cannot consume scoped service from singleton" — because the scoped service's lifetime is shorter than the singleton's

3) The singleton is downgraded to scoped automatically

4) Everything works normally because DI handles lifetime differences

✅ **Answer: 2) It throws a runtime error — "Cannot consume scoped service from singleton" — because the scoped service's lifetime is shorter than the singleton's**

---

**Q14. Why can you NOT have two `[FromBody]` parameters in the same action method?**

1) The compiler does not allow more than one attribute on parameters

2) ASP.NET Core can only read and deserialize the request body once — binding two separate parameters from it is not supported

3) [FromBody] is only allowed on POST actions, not others

4) Two [FromBody] parameters would require XML format which is not default

✅ **Answer: 2) ASP.NET Core can only read and deserialize the request body once — binding two separate parameters from it is not supported**

---

**Q15. Which of the following correctly describes how `IValidatableObject` differs from data annotation attributes?**

1) IValidatableObject is only for validating single properties; annotations validate the whole object

2) Data annotation attributes validate individual properties independently; IValidatableObject allows cross-property validation logic — such as checking that ShipDate is not before OrderDate

3) Both approaches are identical in capability

4) IValidatableObject only works with FluentValidation, not with model binding

✅ **Answer: 2) Data annotation attributes validate individual properties independently; IValidatableObject allows cross-property validation logic — such as checking that ShipDate is not before OrderDate**

---

**Q16. When would you use `[FromServices]` on a method parameter instead of constructor injection?**

1) [FromServices] should always replace constructor injection for performance

2) Use [FromServices] when the service is only needed in a single action method — it avoids injecting it for the whole controller; use constructor injection when the service is needed across multiple actions

3) [FromServices] only works with Singleton services

4) Constructor injection and [FromServices] are not supported in the same controller

✅ **Answer: 2) Use [FromServices] when the service is only needed in a single action method — it avoids injecting it for the whole controller; use constructor injection when the service is needed across multiple actions**

---

---

# 4. CODE-BASED MCQ (Question in Code, Options in Normal Text)

---

## 🟢 Easy Level

**Q1. What HTTP method and route does the following action handle?**
```csharp
[HttpGet("{id}")]
public IActionResult GetProduct(int id)
{
    return Ok($"Product {id}");
}
```

1) POST request to `/api/products`

2) GET request to `/api/products/{id}` — retrieves a specific product by ID

3) DELETE request to `/api/products/{id}`

4) PUT request to `/api/products`

✅ **Answer: 2) GET request to `/api/products/{id}` — retrieves a specific product by ID**

---

**Q2. What status code does the following action return when the product is not found?**
```csharp
[HttpGet("{id}")]
public IActionResult Get(int id)
{
    var product = _repo.Find(id);
    if (product == null) return NotFound();
    return Ok(product);
}
```

1) 200 OK with a null body

2) 500 Internal Server Error

3) 400 Bad Request

4) 404 Not Found

✅ **Answer: 4) 404 Not Found**

---

**Q3. What does the following route constraint enforce?**
```csharp
[HttpGet("{id:int:min(1)}")]
public IActionResult GetById(int id)
{
    return Ok(id);
}
```

1) id must be a GUID

2) id must be an alphabetic string

3) id must be an integer with a minimum value of 1

4) id is optional and defaults to 1

✅ **Answer: 3) id must be an integer with a minimum value of 1**

---

**Q4. What does the following code in `Program.cs` register?**
```csharp
builder.Services.AddScoped<IProductService, ProductService>();
```

1) Registers ProductService as a singleton shared across all requests

2) Registers ProductService as a new instance on every method call

3) Registers ProductService as a scoped service — one instance per HTTP request

4) Registers ProductService as a transient background service

✅ **Answer: 3) Registers ProductService as a scoped service — one instance per HTTP request**

---

**Q5. What is wrong with the following DTO definition?**
```csharp
public class CreateProductDto
{
    public string Name { get; set; }
    public decimal Price { get; set; }
}
```

1) DTOs cannot have decimal properties

2) The class is missing validation attributes like `[Required]` and `[Range]` — invalid data could be accepted without them

3) The class name must end with "Request" not "Dto"

4) DTOs should inherit from a base class

✅ **Answer: 2) The class is missing validation attributes like `[Required]` and `[Range]` — invalid data could be accepted without them**

---

## 🟡 Medium Level

**Q6. What is the binding source for each parameter in the following action?**
```csharp
[HttpPut("{id}")]
public IActionResult Update(
    [FromRoute] int id,
    [FromBody] UpdateProductDto dto,
    [FromQuery] bool notify = false)
{
    return Ok();
}
```

1) All three parameters come from the request body

2) `id` from URL path, `dto` from request body, `notify` from query string — each has an explicit binding source

3) `id` from query string, `dto` from route, `notify` from body

4) All three are automatically inferred from the body by [ApiController]

✅ **Answer: 2) `id` from URL path, `dto` from request body, `notify` from query string — each has an explicit binding source**

---

**Q7. What is the issue with the following validation approach?**
```csharp
[HttpPost]
public IActionResult Create([FromBody] CreateProductDto dto)
{
    // Skip validation — just save it
    var product = _repo.Create(dto);
    return Ok(product);
}
```

1) The action uses the wrong HTTP method for creation

2) Validation is skipped entirely — invalid or missing data will be accepted and saved without any error being returned to the client

3) `Ok()` should be replaced with `Created()`

4) The return type should be `ActionResult<Product>` not `IActionResult`

✅ **Answer: 2) Validation is skipped entirely — invalid or missing data will be accepted and saved without any error being returned to the client**

---

**Q8. What does the following constructor injection pattern demonstrate?**
```csharp
public class ProductsController : ControllerBase
{
    private readonly IProductService _service;
    private readonly ILogger<ProductsController> _logger;

    public ProductsController(IProductService service, ILogger<ProductsController> logger)
    {
        _service = service;
        _logger = logger;
    }
}
```

1) Manual service instantiation inside the controller

2) Dependency injection via constructor — the DI container automatically provides `IProductService` and `ILogger` when the controller is created

3) Static field injection — services are shared across all requests

4) A factory pattern for creating services on demand

✅ **Answer: 2) Dependency injection via constructor — the DI container automatically provides `IProductService` and `ILogger` when the controller is created**

---

**Q9. What does the following custom route pattern allow?**
```csharp
[HttpGet("category/{categoryName}")]
public IActionResult GetByCategory(string categoryName) => Ok();

[HttpGet("{id}/reviews")]
public IActionResult GetReviews(int id) => Ok();
```

1) Both routes conflict and the application will throw an error

2) The first handles `GET /api/products/category/electronics` and the second handles `GET /api/products/5/reviews` — different sub-resource paths within the same controller

3) Both routes point to the same URL pattern

4) The second route replaces the first route entirely

✅ **Answer: 2) The first handles `GET /api/products/category/electronics` and the second handles `GET /api/products/5/reviews` — different sub-resource paths within the same controller**

---

**Q10. What does the following code demonstrate about multiple services registered for the same interface?**
```csharp
services.AddTransient<INotificationService, EmailNotificationService>();
services.AddTransient<INotificationService, SmsNotificationService>();

public class NotificationManager
{
    private readonly IEnumerable<INotificationService> _services;
    public NotificationManager(IEnumerable<INotificationService> services)
        => _services = services;

    public void NotifyAll(string msg)
    {
        foreach (var svc in _services) svc.Send(msg);
    }
}
```

1) Only the last registered service (SmsNotificationService) will be used

2) Both Email and SMS services are registered and injected as a collection — `NotifyAll` sends to all registered implementations

3) This will throw an ambiguity exception at runtime

4) Only the first registered service (EmailNotificationService) will be used

✅ **Answer: 2) Both Email and SMS services are registered and injected as a collection — `NotifyAll` sends to all registered implementations**

---

## 🔴 Hard Level

**Q11. What is the problem with the following action and how should it be fixed?**
```csharp
[HttpPost]
public IActionResult Create([FromBody] CreateProductDto dto)
{
    if (!ModelState.IsValid)
        return StatusCode(500, "Validation failed");

    var product = _repo.Create(dto);
    return Ok(product);
}
```

1) The action should not check ModelState at all

2) Validation failure is a client error (400), not a server error (500) — `StatusCode(500)` is wrong. It should return `BadRequest(ModelState)`, and the creation should return `CreatedAtAction` (201), not `Ok` (200)

3) `[FromBody]` should be replaced with `[FromForm]`

4) `ModelState.IsValid` does not work with `[ApiController]`

✅ **Answer: 2) Validation failure is a client error (400), not a server error (500) — `StatusCode(500)` is wrong. It should return `BadRequest(ModelState)`, and the creation should return `CreatedAtAction` (201), not `Ok` (200)**

---

**Q12. What does the following catch-all route parameter do?**
```csharp
[HttpGet("search/{*searchTerms}")]
public IActionResult Search(string searchTerms) => Ok(searchTerms);
```

1) It limits the route to a single segment after `/search/`

2) It captures everything after `/search/` including slashes — e.g., `/search/electronics/laptops/gaming` binds `searchTerms` as `"electronics/laptops/gaming"`

3) It makes `searchTerms` optional — the route works with or without it

4) The `*` makes the parameter an array of strings

✅ **Answer: 2) It captures everything after `/search/` including slashes — e.g., `/search/electronics/laptops/gaming` binds `searchTerms` as `"electronics/laptops/gaming"`**

---

**Q13. What is wrong with the following approach, and what is the correct fix?**
```csharp
[HttpPost]
public IActionResult Create([FromBody] User user, [FromBody] Address address)
{
    // Save user and address
    return Ok();
}
```

1) The action needs `[ApiController]` to allow multiple `[FromBody]` parameters

2) ASP.NET Core cannot bind two separate `[FromBody]` parameters — the request body is read only once. A wrapper DTO combining both objects should be used instead

3) `User` and `Address` must be in the same class file

4) Only one of them should use `[FromBody]`; the other should use `[FromQuery]`

✅ **Answer: 2) ASP.NET Core cannot bind two separate `[FromBody]` parameters — the request body is read only once. A wrapper DTO combining both objects should be used instead**

---

**Q14. The following DTO uses `IValidatableObject`. What cross-property rule does it enforce?**
```csharp
public class CreateOrderDto : IValidatableObject
{
    public DateTime OrderDate { get; set; }
    public DateTime ShipDate { get; set; }

    public IEnumerable<ValidationResult> Validate(ValidationContext ctx)
    {
        if (ShipDate < OrderDate)
            yield return new ValidationResult(
                "ShipDate cannot be before OrderDate",
                new[] { nameof(ShipDate) });
    }
}
```

1) It ensures OrderDate and ShipDate are in the future

2) It enforces that ShipDate must not be earlier than OrderDate — a relationship between two properties that data annotations alone cannot validate

3) It ensures ShipDate and OrderDate are in the same month

4) It replaces the `[Required]` attribute for both date fields

✅ **Answer: 2) It enforces that ShipDate must not be earlier than OrderDate — a relationship between two properties that data annotations alone cannot validate**

---

---

# 5. CODE-BASED MCQ – Question in Code + Options in Code

---

## 🟢 Easy Level

**Q1. Which option correctly defines a complete GET action that retrieves a product by ID and returns 404 if not found?**

```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    // Add the correct action
}
```

**1)**
```csharp
[HttpPost("{id}")]
public IActionResult Get(int id)
{
    return Ok(_repo.Find(id));
}
```

**2)**
```csharp
[HttpGet("{id}")]
public IActionResult GetById(int id)
{
    var product = _repo.Find(id);
    if (product == null) return NotFound();
    return Ok(product);
}
```

**3)**
```csharp
[HttpGet]
public IActionResult GetById(int id)
{
    return Ok(_repo.Find(id));
}
```

**4)**
```csharp
[HttpGet("{id}")]
public IActionResult GetById(int id)
{
    return Ok(null);
}
```

✅ **Answer: 2)**
```csharp
[HttpGet("{id}")]          // Handles: GET /api/products/5
public IActionResult GetById(int id)
{
    var product = _repo.Find(id);
    if (product == null) return NotFound();  // 404 when missing
    return Ok(product);                       // 200 with data
}
```

---

**Q2. Which option correctly creates a resource and returns 201 Created?**

```csharp
[HttpPost]
public IActionResult Create([FromBody] CreateProductDto dto)
{
    var product = _repo.Create(dto);
    return ????;
}
```

**1)**
```csharp
return Ok(product);
```

**2)**
```csharp
return NoContent();
```

**3)**
```csharp
return CreatedAtAction(nameof(GetById), new { id = product.Id }, product);
```

**4)**
```csharp
return BadRequest(product);
```

✅ **Answer: 3)**
```csharp
return CreatedAtAction(nameof(GetById), new { id = product.Id }, product);
// Returns HTTP 201 Created
// Includes Location header: /api/products/{id}
// Returns the created resource in the response body
```

---

**Q3. Which DTO definition correctly applies validation to ensure Name and Price are valid?**

```csharp
// Goal: Name required (3–100 chars), Price must be > 0
```

**1)**
```csharp
public class CreateProductDto
{
    public string Name { get; set; }
    public decimal Price { get; set; }
}
```

**2)**
```csharp
public class CreateProductDto
{
    [Required]
    [StringLength(100, MinimumLength = 3)]
    public string Name { get; set; }

    [Required]
    [Range(0.01, 999999.99)]
    public decimal Price { get; set; }
}
```

**3)**
```csharp
public class CreateProductDto
{
    [MaxLength(100)]
    public string Name { get; set; }

    public decimal Price { get; set; }
}
```

**4)**
```csharp
public class CreateProductDto
{
    [StringLength(3)]
    public string Name { get; set; }

    [Range(-999, 0)]
    public decimal Price { get; set; }
}
```

✅ **Answer: 2)**
```csharp
[Required]                            // Name cannot be null or empty
[StringLength(100, MinimumLength = 3)] // Between 3 and 100 chars
public string Name { get; set; }

[Required]
[Range(0.01, 999999.99)]              // Price must be a positive value
public decimal Price { get; set; }
```

---

**Q4. Which option correctly registers services with the right lifetimes?**

```csharp
// IProductService → Scoped (per-request)
// ICacheService   → Singleton (app lifetime)
// IEmailHelper    → Transient (new each time)
```

**1)**
```csharp
builder.Services.AddSingleton<IProductService, ProductService>();
builder.Services.AddTransient<ICacheService, CacheService>();
builder.Services.AddScoped<IEmailHelper, EmailHelper>();
```

**2)**
```csharp
builder.Services.AddScoped<IProductService, ProductService>();
builder.Services.AddSingleton<ICacheService, CacheService>();
builder.Services.AddTransient<IEmailHelper, EmailHelper>();
```

**3)**
```csharp
builder.Services.AddTransient<IProductService, ProductService>();
builder.Services.AddTransient<ICacheService, CacheService>();
builder.Services.AddTransient<IEmailHelper, EmailHelper>();
```

**4)**
```csharp
builder.Services.AddScoped<IProductService, ProductService>();
builder.Services.AddScoped<ICacheService, CacheService>();
builder.Services.AddScoped<IEmailHelper, EmailHelper>();
```

✅ **Answer: 2)**
```csharp
builder.Services.AddScoped<IProductService, ProductService>();   // Per HTTP request ✅
builder.Services.AddSingleton<ICacheService, CacheService>();    // App lifetime ✅
builder.Services.AddTransient<IEmailHelper, EmailHelper>();      // New each time ✅
```

---

**Q5. Which option correctly handles a DELETE action following REST conventions?**

```csharp
// Goal: Delete product by id, return 404 if not found, 204 on success
```

**1)**
```csharp
[HttpDelete("{id}")]
public IActionResult Delete(int id)
{
    _repo.Delete(id);
    return Ok("Deleted");
}
```

**2)**
```csharp
[HttpGet("{id}")]
public IActionResult Delete(int id)
{
    _repo.Delete(id);
    return NoContent();
}
```

**3)**
```csharp
[HttpDelete("{id}")]
public IActionResult Delete(int id)
{
    var product = _repo.Find(id);
    if (product == null) return NotFound();
    _repo.Delete(id);
    return NoContent();
}
```

**4)**
```csharp
[HttpPost("delete/{id}")]
public IActionResult Delete(int id)
{
    _repo.Delete(id);
    return Ok();
}
```

✅ **Answer: 3)**
```csharp
[HttpDelete("{id}")]
public IActionResult Delete(int id)
{
    var product = _repo.Find(id);
    if (product == null) return NotFound(); // 404 if resource missing
    _repo.Delete(id);
    return NoContent();                      // 204 — deleted, no body
}
```

---

## 🟡 Medium Level

**Q6. Which code correctly demonstrates binding from multiple sources in a single action?**

```csharp
// PUT /api/products/5?notify=true
// Body: { "name": "Laptop", "price": 999 }
```

**1)**
```csharp
[HttpPut]
public IActionResult Update([FromBody] UpdateProductDto dto)
{
    return Ok();
}
```

**2)**
```csharp
[HttpPut("{id}")]
public IActionResult Update(
    [FromRoute] int id,
    [FromBody] UpdateProductDto dto,
    [FromQuery] bool notify = false)
{
    return Ok(new { id, dto, notify });
}
```

**3)**
```csharp
[HttpPut("{id}")]
public IActionResult Update([FromBody] int id, [FromBody] UpdateProductDto dto)
{
    return Ok();
}
```

**4)**
```csharp
[HttpPut("{id}")]
public IActionResult Update([FromQuery] int id, [FromQuery] UpdateProductDto dto)
{
    return Ok();
}
```

✅ **Answer: 2)**
```csharp
[HttpPut("{id}")]
public IActionResult Update(
    [FromRoute] int id,           // From URL: /api/products/5
    [FromBody] UpdateProductDto dto, // From JSON body
    [FromQuery] bool notify = false) // From ?notify=true
{
    return Ok(new { id, dto, notify });
}
// Explicit binding sources avoid ambiguity and make intent clear
```

---

**Q7. Which controller correctly demonstrates full CRUD with proper HTTP methods and status codes?**

```csharp
// Build a RESTful Products controller with correct verbs and responses
```

**1) Incorrect — wrong verbs and status codes:**
```csharp
[HttpGet]   public IActionResult Create(ProductDto dto) => Ok(_repo.Create(dto));
[HttpPost]  public IActionResult GetById(int id) => Created("", _repo.Get(id));
[HttpPut]   public IActionResult Delete(int id) { _repo.Delete(id); return Ok(); }
```

**2) Correct — proper verbs and status codes:**
```csharp
[HttpGet("{id}")]
public IActionResult Get(int id)
{
    var p = _repo.Get(id);
    return p == null ? NotFound() : Ok(p);
}

[HttpPost]
public IActionResult Create(ProductDto dto)
{
    var p = _repo.Create(dto);
    return CreatedAtAction(nameof(Get), new { id = p.Id }, p);
}

[HttpPut("{id}")]
public IActionResult Update(int id, ProductDto dto)
{
    if (!_repo.Exists(id)) return NotFound();
    _repo.Update(id, dto);
    return Ok();
}

[HttpDelete("{id}")]
public IActionResult Delete(int id)
{
    if (!_repo.Exists(id)) return NotFound();
    _repo.Delete(id);
    return NoContent();
}
```

**3) Partially correct — wrong creation status:**
```csharp
[HttpPost]
public IActionResult Create(ProductDto dto)
{
    var p = _repo.Create(dto);
    return Ok(p); // ❌ Should be 201, not 200
}
```

**4) Incorrect — all use POST:**
```csharp
[HttpPost("get/{id}")]    public IActionResult Get(int id) => Ok(_repo.Get(id));
[HttpPost("delete/{id}")] public IActionResult Delete(int id) { _repo.Delete(id); return Ok(); }
```

✅ **Answer: 2)**
```csharp
// GET    → 200 OK (found) or 404 Not Found
// POST   → 201 Created with Location header
// PUT    → 200 OK (updated) or 404 Not Found
// DELETE → 204 No Content (deleted) or 404 Not Found
```

---

**Q8. Which code correctly demonstrates a route with multiple optional parameters?**

```csharp
// Goal: Search courses — category and level are both optional
// GET /api/courses/search
// GET /api/courses/search/tech
// GET /api/courses/search/tech/beginner
```

**1)**
```csharp
[HttpGet("search/{category}/{level}")]
public IActionResult Search(string category, string level) => Ok();
// Both are required — will not match requests without both segments ❌
```

**2)**
```csharp
[HttpGet("search")]
[HttpGet("search/{category?}")]
[HttpGet("search/{category?}/{level?}")]
public IActionResult Search(string? category = null, string? level = null)
    => Ok(new { category, level });
```

**3)**
```csharp
[HttpGet("search/{category}/{level?}")]
public IActionResult Search(string category, string? level = null)
    => Ok();
// category is required — first variant (/search) won't match ❌
```

**4)**
```csharp
[HttpGet]
public IActionResult Search([FromBody] string category, [FromBody] string level)
    => Ok();
// Using [FromBody] for search parameters is incorrect ❌
```

✅ **Answer: 2)**
```csharp
[HttpGet("search")]                          // /api/courses/search
[HttpGet("search/{category?}")]              // /api/courses/search/tech
[HttpGet("search/{category?}/{level?}")]     // /api/courses/search/tech/beginner
public IActionResult Search(string? category = null, string? level = null)
    => Ok(new { category, level });
// Multiple route attributes allow all three URL patterns to reach the same action
```

---

**Q9. Which code correctly demonstrates a custom validation attribute?**

```csharp
// Goal: Validate that a DateTime property is in the future
```

**1)**
```csharp
public class FutureDateAttribute : Attribute
{
    public bool IsValid(object value) => true; // No actual validation ❌
}
```

**2)**
```csharp
public class FutureDateAttribute : ValidationAttribute
{
    protected override ValidationResult IsValid(object value, ValidationContext ctx)
    {
        if (value is DateTime date && date > DateTime.Now)
            return ValidationResult.Success;
        return new ValidationResult("Date must be in the future");
    }
}

public class EventDto
{
    [Required] public string Name { get; set; }
    [FutureDate] public DateTime EventDate { get; set; }
}
```

**3)**
```csharp
public class FutureDateAttribute : ValidationAttribute
{
    public override bool IsValid(object value) => true; // Always passes ❌
}
```

**4)**
```csharp
[Required]
[Range(typeof(DateTime), "2020-01-01", "9999-12-31")]
public DateTime EventDate { get; set; }
// [Range] on DateTime requires format strings — not a custom attribute ❌
```

✅ **Answer: 2)**
```csharp
public class FutureDateAttribute : ValidationAttribute
{
    protected override ValidationResult IsValid(object value, ValidationContext ctx)
    {
        if (value is DateTime date && date > DateTime.Now)
            return ValidationResult.Success;            // Valid ✅
        return new ValidationResult("Date must be in the future"); // Invalid ❌
    }
}
// Inherits ValidationAttribute — works with model binding and [ApiController]
// Applied to a property with [FutureDate] — clean and reusable
```

---

**Q10. Which code correctly demonstrates the difference between `IActionResult` and `ActionResult<T>`?**

```csharp
// Scenario: Get product by ID — return product or 404
```

**1) Using IActionResult:**
```csharp
[HttpGet("{id}")]
public IActionResult GetById(int id)
{
    var product = _repo.Get(id);
    if (product == null) return NotFound();
    return Ok(product); // Return type not declared — Swagger can't infer it
}
```

**2) Using ActionResult<T>:**
```csharp
[HttpGet("{id}")]
public ActionResult<Product> GetById(int id)
{
    var product = _repo.Get(id);
    if (product == null) return NotFound();
    return product; // Implicit conversion to Ok(product) ✅
}
```

**3) Using specific type (no status code control):**
```csharp
[HttpGet("{id}")]
public Product GetById(int id)
{
    return _repo.Get(id); // Always 200 — can't return 404 ❌
}
```

**4) Incorrect — mixing return types:**
```csharp
[HttpGet("{id}")]
public string GetById(int id)
{
    return _repo.Get(id).ToString(); // ❌ Returns string, loses type info
}
```

✅ **Answer: 2)**
```csharp
public ActionResult<Product> GetById(int id)
// Combines IActionResult flexibility (can return NotFound, BadRequest etc.)
// WITH type safety — Swagger documents the return type as Product automatically
// return product; implicitly wraps as Ok(product) — cleaner syntax
```

---

## 🔴 Hard Level

**Q11. Which implementation correctly addresses the "God Endpoint" anti-pattern using proper HTTP methods?**

```csharp
// BEFORE: Single endpoint doing everything (anti-pattern)
[HttpPost("manage")]
public IActionResult Manage(string action, ProductDto dto)
{
    if (action == "get")    return Ok(_repo.Get(dto.Id));
    if (action == "create") return Ok(_repo.Create(dto));
    if (action == "delete") { _repo.Delete(dto.Id); return Ok(); }
    return BadRequest("Unknown action");
}
```

**1) Still wrong — renamed only:**
```csharp
[HttpPost("handle")]
public IActionResult Handle(string type, ProductDto dto) { ... }
```

**2) Correct — proper RESTful endpoints:**
```csharp
[HttpGet("{id}")]
public IActionResult Get(int id) => Ok(_repo.Get(id));

[HttpPost]
public IActionResult Create(ProductDto dto)
{
    var p = _repo.Create(dto);
    return CreatedAtAction(nameof(Get), new { id = p.Id }, p);
}

[HttpDelete("{id}")]
public IActionResult Delete(int id)
{
    _repo.Delete(id);
    return NoContent();
}
```

**3) Wrong — verbs in URL:**
```csharp
[HttpGet("getProduct/{id}")]   public IActionResult Get(int id) => Ok(_repo.Get(id));
[HttpPost("createProduct")]    public IActionResult Create(ProductDto dto) => Ok(_repo.Create(dto));
[HttpPost("deleteProduct/{id}")] public IActionResult Delete(int id) { _repo.Delete(id); return Ok(); }
```

**4) Wrong — GET for all operations:**
```csharp
[HttpGet("create/{name}")]  public IActionResult Create(string name) => Ok(_repo.Create(name));
[HttpGet("delete/{id}")]    public IActionResult Delete(int id) { _repo.Delete(id); return Ok(); }
```

✅ **Answer: 2)**
```csharp
// GET    /api/products/{id}  → Read
// POST   /api/products       → Create → 201
// DELETE /api/products/{id}  → Delete → 204
// HTTP method IS the action — no "action" parameter needed
// Each endpoint has one responsibility — clean, testable, RESTful ✅
```

---

**Q12. Which code correctly demonstrates the fix for a singleton consuming a scoped service?**

```csharp
// Problem: Worker is Singleton but needs IScopedService (Scoped)
public class Worker
{
    // Singleton cannot directly inject Scoped service
}
```

**1) Wrong — direct injection (causes runtime error):**
```csharp
public class Worker
{
    private readonly IScopedService _scoped;
    public Worker(IScopedService scoped) => _scoped = scoped; // ❌ Runtime error
}
```

**2) Correct — using IServiceScopeFactory:**
```csharp
public class Worker
{
    private readonly IServiceScopeFactory _scopeFactory;
    public Worker(IServiceScopeFactory scopeFactory) => _scopeFactory = scopeFactory;

    public void DoWork()
    {
        using var scope = _scopeFactory.CreateScope();
        var svc = scope.ServiceProvider.GetRequiredService<IScopedService>();
        svc.Execute(); // Properly scoped — disposed when using block ends ✅
    }
}
```

**3) Wrong — changing Worker to Scoped:**
```csharp
builder.Services.AddScoped<Worker>(); // ❌ Worker should be Singleton for background work
```

**4) Wrong — making IScopedService a Singleton:**
```csharp
builder.Services.AddSingleton<IScopedService, ScopedService>();
// ❌ Changes the intended lifetime — may cause data corruption with DbContext
```

✅ **Answer: 2)**
```csharp
// IServiceScopeFactory lets a singleton create a new scope on demand
// using var scope = _scopeFactory.CreateScope() → creates a request-like scope
// scope.ServiceProvider.GetRequiredService<IScopedService>() → properly scoped instance
// Scope is disposed at end of using block → no memory leaks
// This is the standard pattern for singleton → scoped service access
```

---

**Q13. Which code correctly implements the `IValidatableObject` pattern for cross-property validation?**

```csharp
// Rule 1: ShipDate cannot be before OrderDate
// Rule 2: Items list cannot be empty
```

**1) Wrong — using only data annotations (cannot do cross-property):**
```csharp
public class CreateOrderDto
{
    [Required] public DateTime OrderDate { get; set; }
    [Required] public DateTime ShipDate { get; set; }
    [Required] public List<OrderItemDto> Items { get; set; }
    // No cross-property rule possible with annotations alone ❌
}
```

**2) Correct — IValidatableObject with cross-property rules:**
```csharp
public class CreateOrderDto : IValidatableObject
{
    public DateTime OrderDate { get; set; }
    public DateTime ShipDate { get; set; }
    public List<OrderItemDto> Items { get; set; }

    public IEnumerable<ValidationResult> Validate(ValidationContext ctx)
    {
        if (ShipDate < OrderDate)
            yield return new ValidationResult(
                "ShipDate cannot be before OrderDate",
                new[] { nameof(ShipDate) });

        if (Items == null || !Items.Any())
            yield return new ValidationResult(
                "Order must have at least one item",
                new[] { nameof(Items) });
    }
}
```

**3) Wrong — validation in the controller:**
```csharp
[HttpPost]
public IActionResult Create(CreateOrderDto dto)
{
    if (dto.ShipDate < dto.OrderDate) return BadRequest("Invalid dates"); // ❌ Logic in controller
    return Ok();
}
```

**4) Wrong — empty Validate method:**
```csharp
public IEnumerable<ValidationResult> Validate(ValidationContext ctx)
{
    yield break; // ❌ No validation logic — implements interface but does nothing
}
```

✅ **Answer: 2)**
```csharp
// IValidatableObject.Validate() runs AFTER individual property annotations
// yield return = lazy evaluation — returns errors as they're found
// Each ValidationResult includes the property name for client-side field mapping
// Cross-property rules (ShipDate vs OrderDate) are impossible with annotations alone
```

---

**Q14. Which implementation correctly customizes the automatic 400 validation response from `[ApiController]`?**

```csharp
// Goal: Return { "message": "Validation failed", "errors": [...] }
// instead of default ModelState format
```

**1) Wrong — overrides nothing:**
```csharp
builder.Services.AddControllers();
// Default [ApiController] 400 response format is used ❌
```

**2) Correct — custom factory:**
```csharp
builder.Services.AddControllers()
    .ConfigureApiBehaviorOptions(options =>
    {
        options.InvalidModelStateResponseFactory = context =>
        {
            var errors = context.ModelState
                .Where(e => e.Value.Errors.Count > 0)
                .Select(e => new
                {
                    Field = e.Key,
                    Messages = e.Value.Errors.Select(x => x.ErrorMessage)
                });

            return new BadRequestObjectResult(new
            {
                Message = "Validation failed",
                Errors = errors
            });
        };
    });
```

**3) Wrong — disables automatic validation:**
```csharp
builder.Services.AddControllers()
    .ConfigureApiBehaviorOptions(options =>
    {
        options.SuppressModelStateInvalidFilter = true; // ❌ Disables auto-400 entirely
    });
```

**4) Wrong — overrides in each controller:**
```csharp
[HttpPost]
public IActionResult Create(CreateProductDto dto)
{
    if (!ModelState.IsValid)
        return BadRequest(new { Message = "Validation failed" }); // ❌ Repeated in every action
    return Ok();
}
```

✅ **Answer: 2)**
```csharp
// ConfigureApiBehaviorOptions → InvalidModelStateResponseFactory
// Runs automatically when [ApiController] would return 400
// Returns a consistent, structured JSON error response for all endpoints
// No need to add custom logic in every controller action
// Centralized — change once, applies everywhere ✅
```

---

**Q15. Which code correctly demonstrates model binding for a query string with collection and optional complex type?**

```csharp
// Request: GET /api/products?ids=1&ids=2&ids=3&category=electronics&minPrice=100
```

**1) Wrong — ids from body:**
```csharp
[HttpGet]
public IActionResult Get([FromBody] int[] ids, [FromQuery] string category)
    => Ok(); // ❌ [FromBody] on GET is incorrect
```

**2) Correct — collection and complex object from query:**
```csharp
public class ProductFilter
{
    public string? Category { get; set; }
    public decimal? MinPrice { get; set; }
}

[HttpGet]
public IActionResult Get(
    [FromQuery] int[] ids,
    [FromQuery] ProductFilter filter)
{
    return Ok(new { ids, filter });
}
// GET /api/products?ids=1&ids=2&ids=3&category=electronics&minPrice=100
// ids   → [1, 2, 3]
// filter → { Category = "electronics", MinPrice = 100 }
```

**3) Wrong — everything from body:**
```csharp
[HttpGet]
public IActionResult Get(
    [FromBody] int[] ids,
    [FromBody] ProductFilter filter)
    => Ok(); // ❌ Two [FromBody] params, and GET shouldn't have a body
```

**4) Wrong — route for collection:**
```csharp
[HttpGet("{ids}")]
public IActionResult Get(int[] ids) => Ok(ids);
// ❌ Route parameters cannot bind arrays directly
```

✅ **Answer: 2)**
```csharp
[FromQuery] int[] ids          // Repeated: ?ids=1&ids=2&ids=3 → [1,2,3]
[FromQuery] ProductFilter filter // Properties map to query params automatically
// ASP.NET Core binds each ?ids= repetition into the array
// Complex [FromQuery] objects have their properties matched by name from the query string
// GET requests should NEVER use [FromBody] for data retrieval ✅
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

*Chapter: Controllers, Actions, and Routing | Pages: Controllers and Actions · Routing · Response Handling · Model Binding*
*Course: .NET Core Web API | Generated: May 2026*
