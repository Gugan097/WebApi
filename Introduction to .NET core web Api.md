# .NET Core Web API – Question Bank
### Chapter: Introduction to .NET Core Web API | Pages: Overview & Concepts · RESTful Principles · Web API vs MVC

---

# 1. DESCRIPTIVE TYPE (with Answers)

---

## 🟢 Easy Level

**Q1. What is .NET Core Web API?**
**Answer:** .NET Core Web API is a framework used to build RESTful services that allow applications to communicate over HTTP. It is cross-platform, high-performance, and ideal for building backend services for web apps, mobile apps, desktop applications, and IoT devices. It handles formats like JSON and XML and supports HTTP methods such as GET, POST, PUT, and DELETE.

---

**Q2. What does REST stand for, and what is its core idea?**
**Answer:** REST stands for **Representational State Transfer**. It is an architectural style that defines a set of constraints for building distributed systems using existing protocols like HTTP. Its core idea is that each request from a client to a server must contain all the information needed to process it — the server does not store any client context between requests (statelessness).

---

**Q3. What are the main HTTP methods used in RESTful APIs and their purposes?**
**Answer:** The four main HTTP methods are:
- **GET** – Retrieve/read a resource.
- **POST** – Create a new resource.
- **PUT / PATCH** – Update an existing resource (PUT = full replacement, PATCH = partial update).
- **DELETE** – Remove a resource.

---

**Q4. What is the difference between a Web API and an MVC application in ASP.NET Core?**
**Answer:** A Web API returns data (typically JSON or XML) and is used for machine-to-machine communication such as serving mobile apps, front-end SPAs, or third-party services. An MVC application returns HTML views rendered for browser-based user interfaces. In short, **MVC delivers UI, Web API delivers data**.

---

**Q5. What is a Resource in the context of REST?**
**Answer:** In REST, a Resource is any piece of data or object that can be identified and accessed over the web. Each resource is identified by a unique URI (Uniform Resource Identifier). For example, `/api/products` represents a collection of products, and `/api/products/1` represents a specific product with ID 1.

---

**Q6. What are three key benefits of using .NET Core Web API?**
**Answer:** Three key benefits are:
1. **Cross-Platform Compatibility** – Runs on Windows, Linux, and macOS.
2. **High Performance** – Asynchronous processing improves throughput and responsiveness.
3. **Scalability** – Built to handle growing workloads efficiently and integrates easily with microservice architectures.

---

## 🟡 Medium Level

**Q7. Explain the concept of Statelessness in REST and why it matters.**
**Answer:** Statelessness means the server does not store any client context or session data between requests. Every HTTP request must contain all the information required to understand and process it independently. This matters because it makes APIs easier to scale (any server instance can handle any request), improves reliability, and simplifies server design. Each request is self-contained.

---

**Q8. What is HATEOAS and how does it apply to RESTful APIs?**
**Answer:** HATEOAS stands for **Hypermedia as the Engine of Application State**. It is a REST constraint where API responses include hyperlinks (URLs) that guide clients toward available next actions. For example, a response for `/api/orders/16` might include a link to cancel the order or view the associated customer. This makes the API self-descriptive and allows clients to discover actions dynamically without hardcoding URLs.

---

**Q9. What are the standard HTTP status codes used in RESTful APIs and what do they mean?**
**Answer:** RESTful APIs use standard HTTP status codes to communicate the result of each request. **200 OK** is returned when a request succeeds and data is sent back. **201 Created** is returned when a new resource has been successfully created. **204 No Content** means the request succeeded but there is no response body to return, which is commonly used after a deletion. **400 Bad Request** indicates the client sent invalid or missing data. **404 Not Found** means the requested resource does not exist. **500 Internal Server Error** signals an unexpected failure on the server side.

---

**Q10. What are the four main layers of LINQ architecture relevant to Web API development?**
**Answer:** When building Web APIs with Entity Framework, the relevant data access layers are:
1. **Language Layer** – C# providing LINQ query and method syntax.
2. **Standard Query Operators** – Core operators in `System.Linq` like `Where()`, `Select()`, `OrderBy()`.
3. **LINQ Providers** – Translates queries for specific sources (e.g., LINQ to Entities for databases).
4. **Data Source** – The actual database (SQL Server, PostgreSQL, MySQL, etc.).

---

**Q11. How does REST apply to URL structure in Web APIs? Provide examples.**
**Answer:** In RESTful Web APIs, resources are exposed through clean, logical, and hierarchical URLs:
- `/api/products` – Collection of all products.
- `/api/products/1` – Specific product with ID = 1.
- `/api/users/5/orders` – All orders belonging to user 5.

The URL represents the **noun** (resource), and the HTTP method represents the **verb** (action). For example, `GET /api/users/5` fetches user 5, while `DELETE /api/users/5` deletes user 5.

---

**Q12. What are the use cases of .NET Core Web API?**
**Answer:** Common use cases include:
1. **Web Applications** – Serve as a backend for dynamic websites and single-page applications (SPAs).
2. **Mobile Applications** – Provide APIs for mobile devices to fetch or send data.
3. **Microservices** – Serve as individual services within a larger distributed architecture.
4. **IoT** – Manage communication between IoT devices and centralized systems.
5. **Third-Party Integrations** – Build APIs that other services can consume.

---

## 🔴 Hard Level

**Q13. What is the difference between PUT and PATCH in REST, and when should each be used?**
**Answer:** Both PUT and PATCH are used to update resources, but they differ in scope:
- **PUT** performs a full replacement. It replaces the entire resource with the new representation provided. If a field is omitted, it may be set to null or default.
- **PATCH** performs a partial update. Only the fields specified in the request body are updated; other fields remain unchanged.

Use **PUT** when you are replacing a complete resource (e.g., updating all fields of a user profile). Use **PATCH** when only modifying specific fields (e.g., updating just a user's email address without touching other data).

---

**Q14. Explain the key similarities and differences between ASP.NET Core MVC and ASP.NET Core Web API controllers.**
**Answer:**
**Similarities:** Both use the controller pattern and derive from `ControllerBase` or `Controller`. Both support attribute routing and dependency injection. Both share the same infrastructure including middleware, filters, model binding, and validation.

**Differences:** The primary difference lies in their output and purpose. An MVC controller inherits from `Controller` (which extends `ControllerBase`) and returns HTML Views rendered by the Razor engine, making it suited for browser-based user interfaces. A Web API controller inherits directly from `ControllerBase` and returns data — typically JSON or XML — using result types like `ObjectResult` or `IActionResult`. MVC serves web browsers while Web API serves HTTP clients like mobile apps, SPAs, and other services. MVC is UI-oriented whereas Web API is data-oriented.

---

**Q15. What are the prerequisites required before learning ASP.NET Core Web API, and why is each important?**
**Answer:** The key prerequisites are:
1. **C# (Mandatory)** – The framework is built entirely in C#. Controllers, services, and models are all written in C#. Strong knowledge of OOP, LINQ, async/await, and exception handling is essential.
2. **.NET Core Basics (Mandatory)** – Understanding application structure (Program.cs, appsettings.json), CLI tooling, Dependency Injection, and NuGet package management is fundamental for configuring and extending APIs.
3. **Entity Framework Core (Highly Beneficial)** – The de-facto ORM for data access. Understanding DbContext, DbSet, migrations, and LINQ to Entities is essential for most real-world APIs.
4. **Basic Database Knowledge (Mandatory)** – Understanding schema design, primary/foreign keys, relationships, and basic SQL (SELECT, INSERT, UPDATE, DELETE, JOINs) is critical for data modeling and troubleshooting.

---

**Q16. What is the complete request-response flow of a RESTful Web API call?**
**Answer:** The flow of a RESTful Web API call is:
1. **Client Sends Request** – A client (browser, mobile app, or service) sends an HTTP request with a method (GET/POST/etc.), a URL identifying the resource, headers, and optionally a JSON body.
2. **Routing** – The Web API framework matches the URL and HTTP method to the appropriate controller action.
3. **Controller Action Executes** – The action processes the request — validates input, calls services or the database, and performs business logic.
4. **Data Access** – If needed, the controller uses EF Core or another data layer to query or modify the database.
5. **Response Returned** – The action returns an HTTP response with a status code (200, 201, 404, etc.) and a data payload in JSON/XML format.
6. **Client Receives Response** – The client parses the response and acts accordingly.

---

---

# 2. MCQ – OPTIONS HORIZONTAL

---

## 🟢 Easy Level

**Q1. What does REST stand for?**

1) Remote Execution State Transfer &nbsp;&nbsp;&nbsp; 2) Representational State Transfer &nbsp;&nbsp;&nbsp; 3) Resource Exchange State Transport &nbsp;&nbsp;&nbsp; 4) Reliable State Transfer

✅ **Answer: 2) Representational State Transfer**

---

**Q2. Which HTTP method is used to retrieve a resource in a RESTful API?**

1) POST &nbsp;&nbsp;&nbsp; 2) PUT &nbsp;&nbsp;&nbsp; 3) GET &nbsp;&nbsp;&nbsp; 4) DELETE

✅ **Answer: 3) GET**

---

**Q3. Which data format is most commonly used in .NET Core Web API responses?**

1) XML &nbsp;&nbsp;&nbsp; 2) HTML &nbsp;&nbsp;&nbsp; 3) CSV &nbsp;&nbsp;&nbsp; 4) JSON

✅ **Answer: 4) JSON**

---

**Q4. Which HTTP method is used to create a new resource in a RESTful API?**

1) GET &nbsp;&nbsp;&nbsp; 2) POST &nbsp;&nbsp;&nbsp; 3) DELETE &nbsp;&nbsp;&nbsp; 4) PATCH

✅ **Answer: 2) POST**

---

**Q5. What HTTP status code indicates a resource was successfully created?**

1) 200 OK &nbsp;&nbsp;&nbsp; 2) 204 No Content &nbsp;&nbsp;&nbsp; 3) 201 Created &nbsp;&nbsp;&nbsp; 4) 404 Not Found

✅ **Answer: 3) 201 Created**

---

**Q6. What does the URL `/api/products/5` represent in REST?**

1) A collection of all products &nbsp;&nbsp;&nbsp; 2) The product with ID = 5 &nbsp;&nbsp;&nbsp; 3) The fifth page of products &nbsp;&nbsp;&nbsp; 4) A query for products priced at 5

✅ **Answer: 2) The product with ID = 5**

---

**Q7. Which of the following is NOT a benefit of .NET Core Web API?**

1) Cross-platform compatibility &nbsp;&nbsp;&nbsp; 2) High performance &nbsp;&nbsp;&nbsp; 3) Requires Windows Server to run &nbsp;&nbsp;&nbsp; 4) Scalability

✅ **Answer: 3) Requires Windows Server to run**

---

## 🟡 Medium Level

**Q8. What does statelessness mean in REST?**

1) The server caches all client data permanently &nbsp;&nbsp;&nbsp; 2) Each request contains all information needed; the server stores no client state between requests &nbsp;&nbsp;&nbsp; 3) The client never sends headers &nbsp;&nbsp;&nbsp; 4) The API works without an internet connection

✅ **Answer: 2) Each request contains all information needed; the server stores no client state between requests**

---

**Q9. What HTTP status code is returned when a requested resource is not found?**

1) 400 Bad Request &nbsp;&nbsp;&nbsp; 2) 500 Internal Server Error &nbsp;&nbsp;&nbsp; 3) 204 No Content &nbsp;&nbsp;&nbsp; 4) 404 Not Found

✅ **Answer: 4) 404 Not Found**

---

**Q10. What is the key difference between PUT and PATCH in REST?**

1) PUT is for reading, PATCH is for writing &nbsp;&nbsp;&nbsp; 2) PUT replaces the entire resource; PATCH updates only specified fields &nbsp;&nbsp;&nbsp; 3) They are identical in behaviour &nbsp;&nbsp;&nbsp; 4) PATCH is used for deletion

✅ **Answer: 2) PUT replaces the entire resource; PATCH updates only specified fields**

---

**Q11. What does HATEOAS stand for in REST?**

1) Hypertext and Text Environment of Application States &nbsp;&nbsp;&nbsp; 2) Hypermedia as the Engine of Application State &nbsp;&nbsp;&nbsp; 3) HTTP Automated Transfer Engine of Application Services &nbsp;&nbsp;&nbsp; 4) Hyperlink and Transfer Engine of API State

✅ **Answer: 2) Hypermedia as the Engine of Application State**

---

**Q12. Which component identifies a resource in REST?**

1) HTTP Header &nbsp;&nbsp;&nbsp; 2) JSON Body &nbsp;&nbsp;&nbsp; 3) URI (Uniform Resource Identifier) &nbsp;&nbsp;&nbsp; 4) Query String only

✅ **Answer: 3) URI (Uniform Resource Identifier)**

---

**Q13. What does ASP.NET Core MVC primarily return to the client?**

1) JSON data &nbsp;&nbsp;&nbsp; 2) XML data &nbsp;&nbsp;&nbsp; 3) HTML views &nbsp;&nbsp;&nbsp; 4) Binary streams

✅ **Answer: 3) HTML views**

---

**Q14. Which of the following is a valid use case of .NET Core Web API?**

1) Rendering server-side HTML pages &nbsp;&nbsp;&nbsp; 2) Providing data APIs for mobile and web applications &nbsp;&nbsp;&nbsp; 3) Managing OS file permissions &nbsp;&nbsp;&nbsp; 4) Compiling C# source code

✅ **Answer: 2) Providing data APIs for mobile and web applications**

---

## 🔴 Hard Level

**Q15. What is the main architectural advantage of statelessness in a RESTful API?**

1) The server retains session data for faster responses &nbsp;&nbsp;&nbsp; 2) Any server instance can handle any request, making horizontal scaling straightforward &nbsp;&nbsp;&nbsp; 3) Clients do not need to send headers &nbsp;&nbsp;&nbsp; 4) It eliminates the need for authentication

✅ **Answer: 2) Any server instance can handle any request, making horizontal scaling straightforward**

---

**Q16. In ASP.NET Core, what is the primary distinction between Controller (from MVC) and ControllerBase (from Web API)?**

1) ControllerBase supports more HTTP methods than Controller &nbsp;&nbsp;&nbsp; 2) Controller inherits from ControllerBase and adds View-related support; ControllerBase has no View support &nbsp;&nbsp;&nbsp; 3) They are completely separate and share no code &nbsp;&nbsp;&nbsp; 4) ControllerBase only works with XML responses

✅ **Answer: 2) Controller inherits from ControllerBase and adds View-related support; ControllerBase has no View support**

---

**Q17. Which of the following correctly describes a RESTful resource URL structure?**

1) /getProductById?id=5 &nbsp;&nbsp;&nbsp; 2) /api/products/5 &nbsp;&nbsp;&nbsp; 3) /fetchProduct/id/5/data &nbsp;&nbsp;&nbsp; 4) /products-list-item-id-5

✅ **Answer: 2) /api/products/5**

---

**Q18. Which HTTP status code should be returned after a successful DELETE operation with no response body?**

1) 200 OK &nbsp;&nbsp;&nbsp; 2) 201 Created &nbsp;&nbsp;&nbsp; 3) 204 No Content &nbsp;&nbsp;&nbsp; 4) 404 Not Found

✅ **Answer: 3) 204 No Content**

---

---

# 3. MCQ – OPTIONS VERTICAL

---

## 🟢 Easy Level

**Q1. Which HTTP method is used to delete a resource in a RESTful API?**

1) GET

2) POST

3) PUT

4) DELETE

✅ **Answer: 4) DELETE**

---

**Q2. What type of data does a Web API primarily return?**

1) HTML pages

2) Compiled executables

3) JSON or XML data

4) Image files only

✅ **Answer: 3) JSON or XML data**

---

**Q3. Which of the following platforms can .NET Core Web API run on?**

1) Windows only

2) Linux only

3) Windows and macOS only

4) Windows, Linux, and macOS

✅ **Answer: 4) Windows, Linux, and macOS**

---

**Q4. What is the purpose of a URI in REST?**

1) To encrypt the request body

2) To uniquely identify a resource

3) To define the data format

4) To specify the HTTP version

✅ **Answer: 2) To uniquely identify a resource**

---

**Q5. Which HTTP status code means the server encountered an unexpected error?**

1) 200 OK

2) 404 Not Found

3) 500 Internal Server Error

4) 201 Created

✅ **Answer: 3) 500 Internal Server Error**

---

**Q6. What does the HTTP GET method do in a RESTful API?**

1) Creates a new resource

2) Deletes a resource

3) Retrieves/reads a resource

4) Fully updates a resource

✅ **Answer: 3) Retrieves/reads a resource**

---

## 🟡 Medium Level

**Q7. What is the main difference between Web API and MVC in terms of output?**

1) Web API returns HTML; MVC returns JSON

2) Web API returns JSON/XML data; MVC returns HTML views

3) Both always return JSON

4) Both always return HTML

✅ **Answer: 2) Web API returns JSON/XML data; MVC returns HTML views**

---

**Q8. Which REST principle states that responses can include links to guide clients on available next actions?**

1) Statelessness

2) Resource Identification

3) HATEOAS

4) Uniform Interface

✅ **Answer: 3) HATEOAS**

---

**Q9. Which prerequisite is considered mandatory for learning ASP.NET Core Web API?**

1) Knowledge of Angular

2) C# programming language

3) JavaScript frameworks

4) CSS design skills

✅ **Answer: 2) C# programming language**

---

**Q10. What HTTP status code is returned for a bad client request with invalid or missing data?**

1) 500 Internal Server Error

2) 404 Not Found

3) 204 No Content

4) 400 Bad Request

✅ **Answer: 4) 400 Bad Request**

---

**Q11. Which of the following is a use case for .NET Core Web API in a distributed system?**

1) Rendering HTML templates for browsers

2) Acting as an individual microservice in a larger architecture

3) Managing CSS stylesheets

4) Compiling source code at runtime

✅ **Answer: 2) Acting as an individual microservice in a larger architecture**

---

**Q12. In REST, what does the URL `/api/users/3/orders` represent?**

1) All users in the system

2) The third page of orders

3) Orders belonging to user with ID = 3

4) A request to delete user 3

✅ **Answer: 3) Orders belonging to user with ID = 3**

---

## 🔴 Hard Level

**Q13. In REST architecture, which of the following correctly describes the "uniform interface" constraint?**

1) All endpoints must use the same URL pattern

2) The API must use only JSON format

3) Clients and servers interact through standardized methods (HTTP verbs) and URIs, decoupling implementation from the interface

4) All responses must return 200 OK

✅ **Answer: 3) Clients and servers interact through standardized methods (HTTP verbs) and URIs, decoupling implementation from the interface**

---

**Q14. What would happen if a RESTful API stored session state on the server between requests?**

1) It would improve performance significantly

2) It would violate the statelessness constraint, reducing scalability and complicating load balancing

3) It would make the API fully RESTful

4) It would eliminate the need for authentication tokens

✅ **Answer: 2) It would violate the statelessness constraint, reducing scalability and complicating load balancing**

---

**Q15. When building an API that both serves HTML pages and provides JSON data endpoints, which ASP.NET Core approach is correct?**

1) Use only MVC controllers for everything

2) Use only Web API controllers for everything

3) Use MVC controllers (deriving from Controller) for pages and Web API controllers (deriving from ControllerBase) for data endpoints

4) Mix HTML and JSON responses within the same action methods

✅ **Answer: 3) Use MVC controllers (deriving from Controller) for pages and Web API controllers (deriving from ControllerBase) for data endpoints**

---

**Q16. Which of the following best describes the role of HTTP methods in the REST "uniform interface" constraint?**

1) HTTP methods are optional hints that servers may ignore

2) HTTP methods define the action to be performed on the resource identified by the URI, replacing the need for action names in URLs

3) HTTP methods are only used for security purposes

4) HTTP methods are replaced by custom headers in modern REST

✅ **Answer: 2) HTTP methods define the action to be performed on the resource identified by the URI, replacing the need for action names in URLs**

---

---

# 4. CODE-BASED MCQ (Question in Code, Options in Normal Text)

---

## 🟢 Easy Level

**Q1. What HTTP method does the following Web API action handle?**
```csharp
[HttpGet]
public IActionResult GetAllProducts()
{
    var products = _productService.GetAll();
    return Ok(products);
}
```

1) POST — creates a new product

2) DELETE — removes all products

3) GET — retrieves all products

4) PUT — updates all products

✅ **Answer: 3) GET — retrieves all products**

---

**Q2. What HTTP status code does `return Ok(products)` send in an ASP.NET Core Web API?**
```csharp
return Ok(products);
```

1) 201 Created

2) 204 No Content

3) 200 OK

4) 400 Bad Request

✅ **Answer: 3) 200 OK**

---

**Q3. What does the following Web API route represent in REST terms?**
```csharp
[HttpGet("{id}")]
public IActionResult GetProduct(int id)
{
    // ...
}
```

1) Retrieves a collection of all products

2) Creates a new product with the given ID

3) Retrieves a specific product identified by its ID

4) Deletes the product with the given ID

✅ **Answer: 3) Retrieves a specific product identified by its ID**

---

**Q4. What is returned when a resource is not found in the following code?**
```csharp
[HttpGet("{id}")]
public IActionResult GetProduct(int id)
{
    var product = _repo.FindById(id);
    if (product == null)
        return NotFound();
    return Ok(product);
}
```

1) 200 OK with a null body

2) 500 Internal Server Error

3) 201 Created

4) 404 Not Found

✅ **Answer: 4) 404 Not Found**

---

**Q5. Which HTTP method does the following action handle, and what does it do?**
```csharp
[HttpDelete("{id}")]
public IActionResult DeleteProduct(int id)
{
    _repo.Delete(id);
    return NoContent();
}
```

1) POST — creates and then removes a product

2) DELETE — removes the product and returns 204 No Content

3) PUT — replaces the product with empty data

4) GET — retrieves and discards a product

✅ **Answer: 2) DELETE — removes the product and returns 204 No Content**

---

## 🟡 Medium Level

**Q6. What is wrong with the following URL design from a RESTful perspective?**
```
GET /api/getProductById?id=5
GET /api/deleteProduct?id=5
POST /api/createNewProduct
```

1) The URLs are too short

2) The HTTP methods are wrong

3) The URLs embed actions (verbs) in them instead of using HTTP methods on resource-based nouns

4) Query strings are not allowed in REST

✅ **Answer: 3) The URLs embed actions (verbs) in them instead of using HTTP methods on resource-based nouns**

---

**Q7. What HTTP status code should be returned in the following creation scenario?**
```csharp
[HttpPost]
public IActionResult CreateProduct(ProductDto dto)
{
    var product = _repo.Create(dto);
    return ????; // What should go here?
}
```

1) `return Ok(product);` — 200 OK

2) `return CreatedAtAction(nameof(GetProduct), new { id = product.Id }, product);` — 201 Created

3) `return NoContent();` — 204 No Content

4) `return BadRequest();` — 400 Bad Request

✅ **Answer: 2) `return CreatedAtAction(nameof(GetProduct), new { id = product.Id }, product);` — 201 Created**

---

**Q8. What does the following code demonstrate about REST and ASP.NET Core Web API?**
```csharp
// MVC Controller
public class ProductsController : Controller
{
    public IActionResult Index()
    {
        return View(); // Returns HTML page
    }
}

// Web API Controller
public class ProductsApiController : ControllerBase
{
    [HttpGet]
    public IActionResult GetAll()
    {
        return Ok(_products); // Returns JSON data
    }
}
```

1) Both controllers return the same type of response

2) MVC returns HTML views for browser UIs; Web API returns data (JSON) for programmatic clients

3) Web API controllers must always inherit from Controller, not ControllerBase

4) MVC and Web API cannot coexist in the same project

✅ **Answer: 2) MVC returns HTML views for browser UIs; Web API returns data (JSON) for programmatic clients**

---

**Q9. Which approach correctly demonstrates a stateless REST request?**
```csharp
// Approach A — Client sends auth token in each request
[HttpGet("orders")]
public IActionResult GetOrders([FromHeader] string authToken)
{
    var userId = _auth.ValidateToken(authToken);
    return Ok(_repo.GetOrdersForUser(userId));
}

// Approach B — Server remembers who is logged in via session
[HttpGet("orders")]
public IActionResult GetOrders()
{
    var userId = HttpContext.Session.GetInt32("UserId"); // Server-side session
    return Ok(_repo.GetOrdersForUser(userId));
}
```

1) Approach B is RESTful because it is simpler

2) Approach A is RESTful — the client sends all needed information (token) with each request; no server-side session state

3) Both approaches are equally RESTful

4) Neither approach is RESTful

✅ **Answer: 2) Approach A is RESTful — the client sends all needed information (token) with each request; no server-side session state**

---

**Q10. What is the correct RESTful URL structure for the following scenarios?**
```
Scenario 1: Get all orders for user with ID = 7
Scenario 2: Get a specific order with ID = 42
Scenario 3: Delete a product with ID = 3
```

1) /getOrdersForUser/7, /fetchOrder/42, /removeProduct/3

2) /api/users/7/orders, /api/orders/42, /api/products/3 (with DELETE method)

3) /api/orders?userId=7, /api/orders?orderId=42, /api/products?delete=3

4) /api/orderList/user7, /api/orderDetail/42, /api/productRemove/3

✅ **Answer: 2) /api/users/7/orders, /api/orders/42, /api/products/3 (with DELETE method)**

---

## 🔴 Hard Level

**Q11. What is the issue with the following Web API design?**
```csharp
// Current Implementation
[HttpPost]
public IActionResult ManageProduct(string action, ProductDto dto)
{
    if (action == "create") return Ok(_repo.Create(dto));
    if (action == "update") return Ok(_repo.Update(dto));
    if (action == "delete") { _repo.Delete(dto.Id); return Ok(); }
    return BadRequest("Unknown action");
}
```

1) The method is too long

2) This violates REST principles — a single endpoint handles multiple actions instead of using appropriate HTTP methods (POST, PUT, DELETE) on resource URLs

3) The return types are incorrect

4) The method should use GET instead of POST

✅ **Answer: 2) This violates REST principles — a single endpoint handles multiple actions instead of using appropriate HTTP methods (POST, PUT, DELETE) on resource URLs**

---

**Q12. What is the correct implementation of a partial update using REST principles?**
```csharp
public class UserUpdateDto
{
    public string Email { get; set; }  // Only updating email
}
```

1) Use `[HttpPut]` with the full user object including all fields

2) Use `[HttpPatch]` with only the fields being changed (partial update)

3) Use `[HttpPost]` to create a new user with the updated email

4) Use `[HttpGet]` to retrieve and then overwrite the user

✅ **Answer: 2) Use `[HttpPatch]` with only the fields being changed (partial update)**

---

**Q13. What does the following HATEOAS-style response demonstrate?**
```json
{
  "id": 16,
  "status": "Pending",
  "total": 250.00,
  "links": [
    { "rel": "self",   "href": "/api/orders/16", "method": "GET" },
    { "rel": "cancel", "href": "/api/orders/16/cancel", "method": "POST" },
    { "rel": "customer","href": "/api/customers/7", "method": "GET" }
  ]
}
```

1) The API is returning invalid JSON with extra unnecessary fields

2) The API embeds hypermedia links that guide the client on available next actions — implementing HATEOAS

3) The links array is a security vulnerability

4) This is a standard error response format

✅ **Answer: 2) The API embeds hypermedia links that guide the client on available next actions — implementing HATEOAS**

---

**Q14. Which of the following correctly implements proper HTTP status code usage across all REST operations?**
```csharp
// Option A
[HttpPost]   public IActionResult Create(Dto dto) => Ok(_repo.Create(dto));         // 200
[HttpGet("{id}")] public IActionResult Get(int id) => Created("", _repo.Get(id));   // 201
[HttpDelete("{id}")] public IActionResult Delete(int id) { _repo.Delete(id); return Ok(); } // 200

// Option B
[HttpPost]   public IActionResult Create(Dto dto) => CreatedAtAction(nameof(Get), new { id = _repo.Create(dto).Id }, dto);  // 201
[HttpGet("{id}")] public IActionResult Get(int id) => Ok(_repo.Get(id));             // 200
[HttpDelete("{id}")] public IActionResult Delete(int id) { _repo.Delete(id); return NoContent(); } // 204
```

1) Option A uses correct status codes

2) Option B uses correct status codes — 201 for creation, 200 for retrieval, 204 for deletion

3) Both options are equally correct

4) Neither option follows REST conventions

✅ **Answer: 2) Option B uses correct status codes — 201 for creation, 200 for retrieval, 204 for deletion**

---

---

# 5. CODE-BASED MCQ – Question in Code + Options in Code

---

## 🟢 Easy Level

---

**Q1. Which option correctly decorates a Web API action to handle a GET request for a specific product by ID?**

```csharp
public class ProductsController : ControllerBase
{
    // Add the correct attribute and parameter to retrieve product by ID
    public IActionResult GetProduct(int id)
    {
        var product = _repo.FindById(id);
        return Ok(product);
    }
}
```

**1)**
```csharp
[HttpPost("{id}")]
public IActionResult GetProduct(int id)
```

**2)**
```csharp
[HttpGet("{id}")]
public IActionResult GetProduct(int id)
```

**3)**
```csharp
[HttpDelete("{id}")]
public IActionResult GetProduct(int id)
```

**4)**
```csharp
[HttpPut]
public IActionResult GetProduct(int id)
```

✅ **Answer: 2)**
```csharp
[HttpGet("{id}")]
public IActionResult GetProduct(int id)
// Handles: GET /api/products/5 → returns product with ID 5
```

---

**Q2. Which option correctly returns the right status codes for creating a resource?**

```csharp
[HttpPost]
public IActionResult CreateProduct(ProductDto dto)
{
    var product = _repo.Create(dto);
    return ????;
}
```

**1)**
```csharp
return NoContent();
```

**2)**
```csharp
return BadRequest();
```

**3)**
```csharp
return CreatedAtAction(nameof(GetProduct), new { id = product.Id }, product);
```

**4)**
```csharp
return NotFound();
```

✅ **Answer: 3)**
```csharp
return CreatedAtAction(nameof(GetProduct), new { id = product.Id }, product);
// Returns HTTP 201 Created with Location header pointing to the new resource
```

---

**Q3. Which URL structure correctly follows RESTful resource naming conventions?**

```csharp
// Goal: Define routes to manage orders for a specific user
```

**1)**
```csharp
[Route("api/getAllOrdersForUser")]
[Route("api/getSpecificOrder")]
[Route("api/deleteAnOrder")]
```

**2)**
```csharp
[Route("api/users/{userId}/orders")]
[Route("api/orders/{orderId}")]
// DELETE /api/orders/{orderId}
```

**3)**
```csharp
[Route("api/fetchUserOrderList/{userId}")]
[Route("api/retrieveOrder/{orderId}")]
[Route("api/removeOrder/{orderId}")]
```

**4)**
```csharp
[Route("api/orders?userId={userId}")]
[Route("api/order?id={orderId}")]
```

✅ **Answer: 2)**
```csharp
[Route("api/users/{userId}/orders")]   // GET → All orders for a user
[Route("api/orders/{orderId}")]         // GET/DELETE → Specific order
// Nouns in URLs + HTTP methods as verbs = RESTful design
```

---

**Q4. Which code correctly returns 404 Not Found when a product does not exist?**

```csharp
[HttpGet("{id}")]
public IActionResult GetProduct(int id)
{
    var product = _repo.FindById(id);
    // What should go here?
}
```

**1)**
```csharp
if (product == null) return Ok(null);
return Ok(product);
```

**2)**
```csharp
if (product == null) return BadRequest("Not found");
return Ok(product);
```

**3)**
```csharp
if (product == null) return NotFound();
return Ok(product);
```

**4)**
```csharp
return Ok(product ?? new Product());
```

✅ **Answer: 3)**
```csharp
if (product == null) return NotFound();   // HTTP 404
return Ok(product);                        // HTTP 200
```

---

**Q5. Which option correctly implements a DELETE action following REST conventions?**

```csharp
// Goal: Delete a product and return appropriate status code
```

**1)**
```csharp
[HttpDelete("{id}")]
public IActionResult DeleteProduct(int id)
{
    _repo.Delete(id);
    return Ok("Deleted successfully");  // Returns 200 with body
}
```

**2)**
```csharp
[HttpGet("{id}")]
public IActionResult DeleteProduct(int id)
{
    _repo.Delete(id);
    return NoContent();
}
```

**3)**
```csharp
[HttpDelete("{id}")]
public IActionResult DeleteProduct(int id)
{
    _repo.Delete(id);
    return NoContent();  // HTTP 204 - success, no body
}
```

**4)**
```csharp
[HttpPost]
public IActionResult DeleteProduct(int id)
{
    _repo.Delete(id);
    return Created("", null);
}
```

✅ **Answer: 3)**
```csharp
[HttpDelete("{id}")]
public IActionResult DeleteProduct(int id)
{
    _repo.Delete(id);
    return NoContent();  // HTTP 204 — correct REST convention for deletion
}
```

---

## 🟡 Medium Level

---

**Q6. Which code correctly demonstrates the difference between a full update (PUT) and partial update (PATCH)?**

```csharp
public class Product { public int Id; public string Name; public decimal Price; public string Category; }
// Scenario: Client only wants to update the Price field
```

**1) Using PUT (full replacement):**
```csharp
[HttpPut("{id}")]
public IActionResult Update(int id, Product fullProduct)
{
    // Requires ALL fields — Name, Price, Category, etc.
    _repo.Replace(id, fullProduct);
    return Ok();
}
```

**2) Using PATCH (partial update):**
```csharp
[HttpPatch("{id}")]
public IActionResult UpdatePrice(int id, [FromBody] decimal newPrice)
{
    // Only the Price field is updated; Name, Category unchanged
    _repo.UpdatePrice(id, newPrice);
    return NoContent();
}
```

**3) Wrong approach — using GET to update:**
```csharp
[HttpGet("update/{id}/{price}")]
public IActionResult UpdateViaGet(int id, decimal price)
{
    _repo.UpdatePrice(id, price);
    return Ok();
}
```

**4) Wrong approach — using POST for updates:**
```csharp
[HttpPost("updateProduct")]
public IActionResult UpdateProduct(Product p)
{
    _repo.Update(p);
    return Ok();
}
```

✅ **Answer: 2)**
```csharp
[HttpPatch("{id}")]
public IActionResult UpdatePrice(int id, [FromBody] decimal newPrice)
{
    // Only the Price field is updated; Name, Category unchanged
    _repo.UpdatePrice(id, newPrice);
    return NoContent();
}
// PATCH is correct here — the scenario asks to update ONLY the Price field
// PUT would require sending ALL fields (Name, Price, Category) in the request body
// Options 3 and 4 are incorrect — GET must never modify data; POST is for creation only
```

---

**Q7. Which controller correctly follows REST conventions for a Products API?**

```csharp
// Build a proper RESTful Products controller
```

**1)**
```csharp
public class ProductsController : ControllerBase
{
    [HttpGet("getAllProducts")]
    public IActionResult GetAll() => Ok(_repo.GetAll());

    [HttpGet("getOneProduct/{id}")]
    public IActionResult GetOne(int id) => Ok(_repo.Get(id));

    [HttpPost("addProduct")]
    public IActionResult Add(ProductDto dto) => Ok(_repo.Create(dto));
}
```

**2)**
```csharp
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    [HttpGet]
    public IActionResult GetAll() => Ok(_repo.GetAll());

    [HttpGet("{id}")]
    public IActionResult Get(int id) => Ok(_repo.Get(id));

    [HttpPost]
    public IActionResult Create(ProductDto dto)
        => CreatedAtAction(nameof(Get), new { id = _repo.Create(dto).Id }, dto);
}
```

**3)**
```csharp
public class ProductsController : Controller
{
    public IActionResult Index() => View();
    public IActionResult Details(int id) => View(_repo.Get(id));
}
```

**4)**
```csharp
public class ProductsController : ControllerBase
{
    [HttpPost("doEverything")]
    public IActionResult DoAll(string action, ProductDto dto)
    {
        if (action == "get") return Ok(_repo.Get(dto.Id));
        if (action == "create") return Ok(_repo.Create(dto));
        return BadRequest();
    }
}
```

✅ **Answer: 2)**
```csharp
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    [HttpGet]           // GET /api/products      → All products
    [HttpGet("{id}")]   // GET /api/products/5    → Product by ID
    [HttpPost]          // POST /api/products     → Create, returns 201
}
// Clean resource URLs + correct HTTP verbs + correct status codes = RESTful ✅
```

---

**Q8. What SQL-equivalent does the following LINQ query produce when used in a Web API with Entity Framework?**

```csharp
[HttpGet]
public IActionResult GetActiveUsers()
{
    var users = _dbContext.Users
                    .Where(u => u.IsActive && u.Age >= 18)
                    .OrderBy(u => u.Name)
                    .ToList();
    return Ok(users);
}
```

**1)**
```sql
SELECT * FROM Users
```

**2)**
```sql
SELECT * FROM Users WHERE IsActive = 1 AND Age >= 18 ORDER BY Name ASC
```

**3)**
```sql
SELECT * FROM Users WHERE IsActive = 0 OR Age < 18
```

**4)**
```sql
SELECT Name FROM Users ORDER BY Name DESC
```

✅ **Answer: 2)**
```sql
SELECT * FROM Users WHERE IsActive = 1 AND Age >= 18 ORDER BY Name ASC
-- EF Core translates the LINQ Where/OrderBy into this SQL server-side
```

---

**Q9. Which option demonstrates a stateless API design (RESTful) vs a stateful one (non-RESTful)?**

```csharp
// Scenario: User authentication for accessing orders
```

**1) Stateful (non-RESTful) — server stores session:**
```csharp
[HttpGet("orders")]
public IActionResult GetOrders()
{
    var userId = HttpContext.Session.GetInt32("UserId"); // Server remembers state ❌
    return Ok(_repo.GetOrders(userId.Value));
}
```

**2) Stateless (RESTful) — client sends token every request:**
```csharp
[HttpGet("orders")]
[Authorize]  // Validates JWT token from Authorization header ✅
public IActionResult GetOrders()
{
    var userId = User.FindFirst(ClaimTypes.NameIdentifier).Value;
    return Ok(_repo.GetOrders(userId));
}
```

**3) Stateful (non-RESTful) — server stores user in memory:**
```csharp
private static Dictionary<string, int> _sessions = new();

[HttpGet("orders")]
public IActionResult GetOrders(string sessionId)
{
    var userId = _sessions[sessionId]; // Server-side memory store ❌
    return Ok(_repo.GetOrders(userId));
}
```

**4) Stateless (RESTful) — API key in header:**
```csharp
[HttpGet("orders")]
public IActionResult GetOrders([FromHeader(Name = "X-Api-Key")] string apiKey)
{
    var userId = _auth.GetUserIdFromApiKey(apiKey); // All info in request ✅
    return Ok(_repo.GetOrders(userId));
}
```

✅ **Answer: 2)**
```csharp
[HttpGet("orders")]
[Authorize]  // Validates JWT token from Authorization header ✅
public IActionResult GetOrders()
{
    var userId = User.FindFirst(ClaimTypes.NameIdentifier).Value;
    return Ok(_repo.GetOrders(userId));
}
// RESTful = client provides all context (JWT token) in EACH request header
// The server validates the token but stores NO session state between requests
// Options 1 and 3 are non-RESTful — they rely on server-side session/memory storage
```

---

**Q10. Which code structure correctly compares the response types of MVC vs Web API?**

```csharp
// Both controllers handle the same "Products" resource
```

**1) MVC Controller:**
```csharp
public class ProductsController : Controller
{
    public IActionResult Index()
    {
        var products = _repo.GetAll();
        return View(products);   // Returns HTML page rendered with Razor view
    }
}
```

**2) Web API Controller:**
```csharp
[Route("api/[controller]")]
public class ProductsApiController : ControllerBase
{
    [HttpGet]
    public IActionResult GetAll()
    {
        var products = _repo.GetAll();
        return Ok(products);    // Returns JSON: [{"id":1,"name":"Book","price":12.99}, ...]
    }
}
```

**3) Wrong — MVC returning JSON directly (not typical):**
```csharp
public class ProductsController : Controller
{
    public IActionResult GetJson()
    {
        return Json(_repo.GetAll());  // Technically possible but defeats MVC purpose
    }
}
```

**4) Wrong — Web API returning a View:**
```csharp
public class ProductsApiController : ControllerBase
{
    [HttpGet]
    public IActionResult GetAll()
    {
        return View();  // ❌ ControllerBase has no View() method — compile error
    }
}
```

✅ **Answer: 2)**
```csharp
[Route("api/[controller]")]
public class ProductsApiController : ControllerBase
{
    [HttpGet]
    public IActionResult GetAll()
    {
        var products = _repo.GetAll();
        return Ok(products);    // Returns JSON: [{"id":1,"name":"Book","price":12.99}, ...]
    }
}
// Web API controllers inherit from ControllerBase and return JSON data — NOT HTML
// Option 1 (MVC) returns HTML views using return View(model) — for browser UIs only
// Option 4 would cause a compile error — ControllerBase has no View() method
```

---

## 🔴 Hard Level

---

**Q11. Which implementation correctly handles all CRUD operations following REST conventions with proper status codes?**

```csharp
// Implement full CRUD for Orders resource
```

**1) Incorrect — wrong HTTP methods and status codes:**
```csharp
[HttpGet]   public IActionResult Create(OrderDto dto) => Ok(_repo.Create(dto));   // ❌ GET should not create
[HttpPost]  public IActionResult Get(int id) => Created("", _repo.Get(id));        // ❌ POST for retrieval + wrong status
[HttpPut]   public IActionResult Delete(int id) { _repo.Delete(id); return Ok(); } // ❌ PUT for deletion
```

**2) Correct — proper HTTP verbs and status codes:**
```csharp
[HttpGet]
public IActionResult GetAll() => Ok(_repo.GetAll());                            // 200

[HttpGet("{id}")]
public IActionResult Get(int id)
{
    var order = _repo.Get(id);
    return order == null ? NotFound() : Ok(order);                              // 404 or 200
}

[HttpPost]
public IActionResult Create(OrderDto dto)
{
    var order = _repo.Create(dto);
    return CreatedAtAction(nameof(Get), new { id = order.Id }, order);          // 201
}

[HttpPut("{id}")]
public IActionResult Update(int id, OrderDto dto)
{
    if (!_repo.Exists(id)) return NotFound();                                   // 404
    _repo.Update(id, dto);
    return Ok();                                                                 // 200
}

[HttpDelete("{id}")]
public IActionResult Delete(int id)
{
    if (!_repo.Exists(id)) return NotFound();                                   // 404
    _repo.Delete(id);
    return NoContent();                                                          // 204
}
```

**3) Partially correct — wrong status for creation:**
```csharp
[HttpPost]
public IActionResult Create(OrderDto dto)
{
    var order = _repo.Create(dto);
    return Ok(order);  // ❌ Should be 201 Created, not 200 OK
}
```

**4) Incorrect — all actions use POST:**
```csharp
[HttpPost("get/{id}")]    public IActionResult Get(int id) => Ok(_repo.Get(id));
[HttpPost("create")]      public IActionResult Create(OrderDto dto) => Ok(_repo.Create(dto));
[HttpPost("delete/{id}")] public IActionResult Delete(int id) { _repo.Delete(id); return Ok(); }
```

✅ **Answer: 2)**
```csharp
// Correct status code mapping for full CRUD:
// GET all      → 200 OK
// GET by ID    → 200 OK (found) or 404 Not Found (missing)
// POST create  → 201 Created (with Location header pointing to new resource)
// PUT update   → 200 OK (updated) or 404 Not Found (missing)
// DELETE       → 204 No Content (deleted) or 404 Not Found (missing)
```

---

**Q12. Which code correctly demonstrates how HATEOAS links would be added to a Web API response?**

```csharp
// Enhance the order response with navigable links
public class Order { public int Id; public string Status; public decimal Total; }
```

**1) No HATEOAS — basic response:**
```csharp
[HttpGet("{id}")]
public IActionResult GetOrder(int id)
{
    var order = _repo.Get(id);
    return Ok(order);  // Only data, no navigation links
}
```

**2) With HATEOAS — response includes links:**
```csharp
[HttpGet("{id}")]
public IActionResult GetOrder(int id)
{
    var order = _repo.Get(id);
    var response = new
    {
        order.Id,
        order.Status,
        order.Total,
        links = new[]
        {
            new { rel = "self",     href = $"/api/orders/{id}",         method = "GET"    },
            new { rel = "cancel",   href = $"/api/orders/{id}/cancel",  method = "POST"   },
            new { rel = "customer", href = $"/api/customers/{order.CustomerId}", method = "GET" }
        }
    };
    return Ok(response);  // Self-descriptive response with navigation
}
```

**3) Incorrect HATEOAS — links inside a nested data field:**
```csharp
var response = new { data = order, metadata = new { links = "see docs" } };
```

**4) Not HATEOAS — just adding extra ID fields:**
```csharp
var response = new { order.Id, order.Status, customerId = 7, productId = 3 };
```

✅ **Answer: 2) correctly implements HATEOAS.**
```csharp
// HATEOAS = each response includes hypermedia links guiding the client
// rel → relationship/action name
// href → URL to call
// method → HTTP method to use
// Client can discover what to do next without hardcoding URLs
```

---

**Q13. Which code pattern correctly addresses the RESTful design anti-pattern of "God endpoint"?**

```csharp
// BEFORE: Single endpoint doing everything (anti-pattern)
[HttpPost("manage")]
public IActionResult ManageUser(string action, UserDto dto)
{
    if (action == "create") return Ok(_repo.Create(dto));
    if (action == "update") return Ok(_repo.Update(dto));
    if (action == "delete") { _repo.Delete(dto.Id); return Ok(); }
    if (action == "get")    return Ok(_repo.Get(dto.Id));
    return BadRequest("Unknown action");
}
```

**1) Still wrong — just renamed:**
```csharp
[HttpPost("handleUser")]
public IActionResult HandleUser(string type, UserDto dto) { ... }
```

**2) Correct — separate RESTful endpoints:**
```csharp
[HttpGet("{id}")]
public IActionResult Get(int id) => Ok(_repo.Get(id));

[HttpPost]
public IActionResult Create(UserDto dto)
    => CreatedAtAction(nameof(Get), new { id = _repo.Create(dto).Id }, dto);

[HttpPut("{id}")]
public IActionResult Update(int id, UserDto dto)
{
    _repo.Update(id, dto);
    return Ok();
}

[HttpDelete("{id}")]
public IActionResult Delete(int id)
{
    _repo.Delete(id);
    return NoContent();
}
```

**3) Wrong — using query strings for action selection:**
```csharp
[HttpPost]
public IActionResult UserAction([FromQuery] string action, UserDto dto) { ... }
```

**4) Wrong — using GET for all operations:**
```csharp
[HttpGet("create/{name}")]  public IActionResult Create(string name) => Ok(_repo.Create(name));
[HttpGet("delete/{id}")]    public IActionResult Delete(int id) { _repo.Delete(id); return Ok(); }
```

✅ **Answer: 2) Correct RESTful design with separate endpoints.**
```csharp
// Each HTTP method maps to one action on the same resource URL
// GET /api/users/5    → Read user 5
// POST /api/users     → Create user (returns 201)
// PUT /api/users/5    → Replace user 5
// DELETE /api/users/5 → Delete user 5 (returns 204)
// No action parameter — the HTTP method IS the action
```

---

**Q14. Which code demonstrates the correct way to handle validation errors with the appropriate REST status code?**

```csharp
public class CreateProductDto
{
    [Required] public string Name { get; set; }
    [Range(0.01, double.MaxValue)] public decimal Price { get; set; }
}
```

**1) Incorrect — returns 200 even for invalid input:**
```csharp
[HttpPost]
public IActionResult Create(CreateProductDto dto)
{
    var product = _repo.Create(dto);
    return Ok(product);  // ❌ No validation check — invalid data accepted
}
```

**2) Correct — validates and returns 400 for bad input:**
```csharp
[HttpPost]
public IActionResult Create(CreateProductDto dto)
{
    if (!ModelState.IsValid)
        return BadRequest(ModelState);  // HTTP 400 — client error with details ✅

    var product = _repo.Create(dto);
    return CreatedAtAction(nameof(Get), new { id = product.Id }, product); // 201
}
```

**3) Incorrect — returns 500 for validation failure:**
```csharp
[HttpPost]
public IActionResult Create(CreateProductDto dto)
{
    if (!ModelState.IsValid)
        return StatusCode(500, "Validation failed");  // ❌ 500 means server error
}
```

**4) Incorrect — throws exception for invalid data:**
```csharp
[HttpPost]
public IActionResult Create(CreateProductDto dto)
{
    if (!ModelState.IsValid)
        throw new Exception("Invalid");  // ❌ Unhandled exception = 500 Internal Server Error
}
```

✅ **Answer: 2) Correct validation handling.**
```csharp
if (!ModelState.IsValid)
    return BadRequest(ModelState);   // HTTP 400 = client sent invalid data
                                     // Response body describes the validation errors

// HTTP 400 = client's fault (bad request)
// HTTP 500 = server's fault (unexpected error)
// Validation failures are ALWAYS 400, never 500
```

---

**Q15. Which implementation correctly demonstrates the difference between IEnumerable (client-side) and IQueryable (server-side) filtering in a Web API context?**

```csharp
public class ProductsController : ControllerBase
{
    private readonly AppDbContext _db;
}
```

**1) Performance issue — loads ALL products into memory first:**
```csharp
[HttpGet]
public IActionResult GetExpensive()
{
    IEnumerable<Product> products = _db.Products; // ⚠️ Implicit ToList()
    var result = products.Where(p => p.Price > 100); // C# memory filter
    return Ok(result);
    // SQL generated: SELECT * FROM Products  (ALL rows loaded first!)
}
```

**2) Efficient — filters on the database server:**
```csharp
[HttpGet]
public IActionResult GetExpensive()
{
    IQueryable<Product> query = _db.Products; // No data loaded yet
    query = query.Where(p => p.Price > 100);  // Adds to SQL WHERE clause
    var result = query.ToList();              // Executes: WHERE Price > 100
    return Ok(result);
    // SQL generated: SELECT * FROM Products WHERE Price > 100 ✅
}
```

**3) Worst case — ToList() before filtering:**
```csharp
[HttpGet]
public IActionResult GetExpensive()
{
    var all = _db.Products.ToList();          // ALL rows in memory ❌
    var result = all.Where(p => p.Price > 100);
    return Ok(result);
}
```

**4) Efficient — full pipeline before execution:**
```csharp
[HttpGet]
public IActionResult GetExpensiveSorted()
{
    var result = _db.Products
                    .Where(p => p.Price > 100)    // Server-side filter
                    .OrderBy(p => p.Name)          // Server-side sort
                    .Select(p => new { p.Id, p.Name, p.Price }) // Server-side projection
                    .ToList();                     // Single efficient SQL query ✅
    return Ok(result);
    // SQL: SELECT Id, Name, Price FROM Products WHERE Price > 100 ORDER BY Name
}
```

✅ **Answer: 2)**
```csharp
[HttpGet]
public IActionResult GetExpensive()
{
    IQueryable<Product> query = _db.Products; // No data loaded yet
    query = query.Where(p => p.Price > 100);  // Adds WHERE clause to SQL
    var result = query.ToList();              // Executes: WHERE Price > 100
    return Ok(result);
    // SQL: SELECT * FROM Products WHERE Price > 100
}
// IQueryable builds an expression tree — the database does the filtering
// IEnumerable (Options 1 and 3) pulls ALL rows into C# memory BEFORE filtering
// Always apply Where/OrderBy/Select on IQueryable BEFORE calling ToList()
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

*Chapter: Introduction to .NET Core Web API | Pages: Overview & Concepts · RESTful Principles · Web API vs MVC*
*Course: .NET Core Web API | Generated: May 2026*
