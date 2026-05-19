# .NET Core Web API – Question Bank
### Chapter: CRUD Operations | Pages: CRUD Operations · Database-First CRUD · Code-First CRUD · Database Migrations

---

# 1. DESCRIPTIVE TYPE (with Answers)

---

## 🟢 Easy Level

**Q1. What does CRUD stand for?**
**Answer:** CRUD stands for **Create, Read, Update, and Delete** — the four fundamental operations for managing data in a database. In ASP.NET Core Web API, each operation maps to an HTTP method: POST (Create), GET (Read), PUT/PATCH (Update), and DELETE (Delete).

---

**Q2. Which HTTP method is used for the Create operation in a CRUD API?**
**Answer:** The **HTTP POST** method is used for the Create operation. It sends data in the request body to the server, which saves it to the database and returns a **201 Created** status code along with the newly created resource.

---

**Q3. What is the purpose of the Read operation in CRUD?**
**Answer:** The Read operation retrieves existing records from the database using the **HTTP GET** method. It returns either a collection of all records (200 OK) or a single record by ID (200 OK if found, 404 Not Found if not).

---

**Q4. What HTTP status code is returned after a successful DELETE operation?**
**Answer:** After a successful DELETE operation with no response body, the server returns **204 No Content**. If the resource to be deleted does not exist, the server should return **404 Not Found**.

---

**Q5. What is a DbSet in Entity Framework Core?**
**Answer:** A `DbSet<T>` represents a **table in the database** within the `DbContext`. It allows CRUD operations on the corresponding entity — for example, `_context.Products` maps to the Products table and supports methods like `Add()`, `FindAsync()`, and `Remove()`.

---

**Q6. What command is used to apply migrations to the database in EF Core?**
**Answer:** The command `dotnet ef database update` applies all pending migration files to the database. It is run after `dotnet ef migrations add` to create or update tables based on the current model definitions.

---

## 🟡 Medium Level

**Q7. Explain the Database-First approach in Entity Framework Core.**
**Answer:** In the Database-First approach, the **database schema already exists** and EF Core generates C# model classes and a `DbContext` from it using the scaffolding command `dotnet ef dbcontext scaffold`. This is ideal when working with a legacy database designed by a DBA. It requires packages like `Microsoft.EntityFrameworkCore.Design` and `Microsoft.EntityFrameworkCore.Tools`. When the database changes, models must be re-scaffolded to stay in sync.

---

**Q8. What is the Code-First approach in Entity Framework Core?**
**Answer:** In the Code-First approach, the developer **defines C# model classes first** and EF Core generates the database schema from them using migrations. You create a `DbContext` with `DbSet<T>` properties, run `dotnet ef migrations add` to generate a migration file, then `dotnet ef database update` to apply it. This approach gives full control over the schema through code using data annotations like `[Required]`, `[Key]`, and `[Range]`. It is preferred for new projects where developers manage the full stack.

---

**Q9. What are database migrations in EF Core and why are they used?**
**Answer:** Database migrations are **version-controlled schema change files** generated when the model changes in a Code-First project. They allow developers to track, apply, and roll back database structure changes consistently across environments. Running `dotnet ef migrations add MigrationName` creates a file with `Up()` (apply changes) and `Down()` (revert changes) methods. Running `dotnet ef database update` executes the pending migrations against the actual database, keeping the schema in sync with the code.

---

**Q10. What is the role of `SaveChangesAsync()` in EF Core CRUD operations?**
**Answer:** `SaveChangesAsync()` **commits all in-memory tracked changes to the database** in a single transaction. When you call `_context.Products.Add(product)` or `_context.Products.Remove(product)`, EF Core only tracks the change in memory. Calling `await _context.SaveChangesAsync()` translates those tracked changes into actual SQL (`INSERT`, `UPDATE`, `DELETE`) and executes them. Without it, no changes are ever persisted to the database.

---

**Q11. What is the difference between `FindAsync(id)` and `FirstOrDefaultAsync()` in EF Core?**
**Answer:** `FindAsync(id)` **checks the in-memory change tracker first** before querying the database, making it faster when the entity may already be loaded. `FirstOrDefaultAsync()` always generates a SQL query regardless of the tracker state. `FindAsync()` only works with primary keys, while `FirstOrDefaultAsync()` accepts any LINQ predicate such as `.FirstOrDefaultAsync(p => p.Name == "Laptop")`. For simple ID lookups, `FindAsync()` is the preferred and more efficient option.

---

**Q12. What is the purpose of `[ApiController]` and `[Route]` attributes in a CRUD controller?**
**Answer:** `[ApiController]` enables API-specific behaviors like **automatic model validation** — it returns 400 Bad Request if `ModelState` is invalid without requiring a manual check. `[Route("api/[controller]")]` defines the base URL for all actions, where `[controller]` is replaced by the controller class name (e.g., `ProductsController` → `/api/products`). Together they ensure clean routing and automatic request validation for all CRUD endpoints in the controller.

---

## 🔴 Hard Level

**Q13. Explain the complete flow of a POST (Create) operation in ASP.NET Core Web API with EF Core.**
**Answer:** When a client sends `POST /api/products` with a JSON body, the framework **deserializes the JSON into a C# model** via model binding. If `[ApiController]` is present, `ModelState` is validated automatically — returning 400 if invalid. The controller action calls `_context.Products.Add(product)` to begin tracking the new entity in memory. `await _context.SaveChangesAsync()` generates and executes an `INSERT` SQL statement, persisting the record and populating the auto-generated ID. Finally, `CreatedAtAction(nameof(GetProduct), new { id = product.Id }, product)` returns **201 Created** with a `Location` header pointing to the new resource URL.

---

**Q14. What is the difference between Database-First and Code-First approaches, and when should each be used?**
**Answer:** In **Database-First**, the database exists first and models are generated from it using `dotnet ef dbcontext scaffold` — best suited for legacy systems or when a DBA manages the schema independently. In **Code-First**, C# model classes are written first and EF Core generates the schema through migrations — best suited for new projects where developers control the full stack. Database-First requires re-scaffolding models when the database changes, which can be disruptive. Code-First provides **version-controlled, incremental schema changes** through migration files that can be reviewed and rolled back. For greenfield projects, Code-First is preferred; for existing databases, Database-First is the practical choice.

---

**Q15. Explain step by step what happens when `dotnet ef migrations add InitialCreate` is executed.**
**Answer:** EF Core first **reads the current model** defined in the `DbContext` and all entity classes. It then compares the current model against the last known state stored in the `ApplicationDbContextModelSnapshot.cs` file. Based on the differences found, it generates a **migration file** (e.g., `20240101_InitialCreate.cs`) with `Up()` containing operations to apply (like `CreateTable`) and `Down()` to revert them (like `DropTable`). It also creates a `.Designer.cs` metadata file and **updates the model snapshot** to reflect the current state. Running `dotnet ef database update` afterward executes the `Up()` method and records the migration name in the `__EFMigrationsHistory` table in the database.

---

**Q16. How should a complete CRUD controller be structured in ASP.NET Core Web API using EF Core with correct status codes?**
**Answer:** A proper CRUD controller inherits from `ControllerBase` with `[ApiController]` and `[Route("api/[controller]")]`. The **GET all** action calls `ToListAsync()` and returns `Ok(list)` — 200. The **GET by ID** uses `FindAsync(id)`, returning `NotFound()` (404) or `Ok(entity)` (200). The **POST create** calls `Add()` and `SaveChangesAsync()`, returning `CreatedAtAction(...)` — 201 with a Location header. The **PUT update** checks ID match (BadRequest if mismatch), updates properties, calls `SaveChangesAsync()`, and returns `NoContent()` — 204. The **DELETE** action fetches the entity (NotFound if null), calls `Remove()` and `SaveChangesAsync()`, and returns `NoContent()` — 204. Each mutating action must also handle 404 before attempting update or delete operations.

---

---

# 2. MCQ – OPTIONS HORIZONTAL

---

## 🟢 Easy Level

**Q1. What does CRUD stand for?**

1) Create, Remove, Update, Deploy &nbsp;&nbsp;&nbsp; 2) Create, Read, Update, Delete &nbsp;&nbsp;&nbsp; 3) Connect, Read, Upload, Delete &nbsp;&nbsp;&nbsp; 4) Copy, Read, Undo, Delete

✅ **Answer: 2) Create, Read, Update, Delete**

---

**Q2. Which HTTP method is used for the Create operation in CRUD?**

1) GET &nbsp;&nbsp;&nbsp; 2) DELETE &nbsp;&nbsp;&nbsp; 3) POST &nbsp;&nbsp;&nbsp; 4) PUT

✅ **Answer: 3) POST**

---

**Q3. What HTTP status code does a successful POST (Create) operation return?**

1) 200 OK &nbsp;&nbsp;&nbsp; 2) 204 No Content &nbsp;&nbsp;&nbsp; 3) 404 Not Found &nbsp;&nbsp;&nbsp; 4) 201 Created

✅ **Answer: 4) 201 Created**

---

**Q4. Which HTTP method retrieves all records in a CRUD API?**

1) POST &nbsp;&nbsp;&nbsp; 2) DELETE &nbsp;&nbsp;&nbsp; 3) PUT &nbsp;&nbsp;&nbsp; 4) GET

✅ **Answer: 4) GET**

---

**Q5. What HTTP status code is returned after a successful DELETE with no response body?**

1) 200 OK &nbsp;&nbsp;&nbsp; 2) 201 Created &nbsp;&nbsp;&nbsp; 3) 204 No Content &nbsp;&nbsp;&nbsp; 4) 400 Bad Request

✅ **Answer: 3) 204 No Content**

---

**Q6. What does `await _context.SaveChangesAsync()` do in EF Core?**

1) Fetches all records from the database &nbsp;&nbsp;&nbsp; 2) Rolls back all pending changes &nbsp;&nbsp;&nbsp; 3) Commits all tracked changes to the database &nbsp;&nbsp;&nbsp; 4) Closes the database connection

✅ **Answer: 3) Commits all tracked changes to the database**

---

**Q7. Which EF Core method is used to add a new entity for insertion?**

1) `_context.Products.Update()` &nbsp;&nbsp;&nbsp; 2) `_context.Products.Add()` &nbsp;&nbsp;&nbsp; 3) `_context.Products.Remove()` &nbsp;&nbsp;&nbsp; 4) `_context.Products.Find()`

✅ **Answer: 2) `_context.Products.Add()`**

---

## 🟡 Medium Level

**Q8. In the Database-First approach, which command scaffolds the DbContext from an existing database?**

1) `dotnet ef migrations add` &nbsp;&nbsp;&nbsp; 2) `dotnet ef database update` &nbsp;&nbsp;&nbsp; 3) `dotnet ef dbcontext scaffold` &nbsp;&nbsp;&nbsp; 4) `dotnet ef migrations list`

✅ **Answer: 3) `dotnet ef dbcontext scaffold`**

---

**Q9. Which command creates a new migration file in a Code-First project?**

1) `dotnet ef database update` &nbsp;&nbsp;&nbsp; 2) `dotnet ef migrations add MigrationName` &nbsp;&nbsp;&nbsp; 3) `dotnet ef dbcontext scaffold` &nbsp;&nbsp;&nbsp; 4) `dotnet build`

✅ **Answer: 2) `dotnet ef migrations add MigrationName`**

---

**Q10. What does the `Up()` method inside a migration file do?**

1) Reverts the database to the previous state &nbsp;&nbsp;&nbsp; 2) Applies the schema changes to the database &nbsp;&nbsp;&nbsp; 3) Seeds data into the database &nbsp;&nbsp;&nbsp; 4) Drops all existing tables

✅ **Answer: 2) Applies the schema changes to the database**

---

**Q11. What information is stored in the `__EFMigrationsHistory` table?**

1) All product records in the database &nbsp;&nbsp;&nbsp; 2) The names of applied migrations and EF Core version &nbsp;&nbsp;&nbsp; 3) Database connection string details &nbsp;&nbsp;&nbsp; 4) User authentication tokens

✅ **Answer: 2) The names of applied migrations and EF Core version**

---

**Q12. Which approach starts with C# model classes and generates the database schema from them?**

1) Database-First &nbsp;&nbsp;&nbsp; 2) Schema-First &nbsp;&nbsp;&nbsp; 3) Code-First &nbsp;&nbsp;&nbsp; 4) Migration-First

✅ **Answer: 3) Code-First**

---

**Q13. What does `CreatedAtAction(nameof(GetProduct), new { id = product.Id }, product)` return?**

1) 200 OK with the product data &nbsp;&nbsp;&nbsp; 2) 204 No Content &nbsp;&nbsp;&nbsp; 3) 201 Created with a Location header pointing to the new resource &nbsp;&nbsp;&nbsp; 4) 400 Bad Request

✅ **Answer: 3) 201 Created with a Location header pointing to the new resource**

---

**Q14. Which attribute enables automatic model validation and returns 400 for invalid input?**

1) `[HttpPost]` &nbsp;&nbsp;&nbsp; 2) `[FromBody]` &nbsp;&nbsp;&nbsp; 3) `[Route]` &nbsp;&nbsp;&nbsp; 4) `[ApiController]`

✅ **Answer: 4) `[ApiController]`**

---

## 🔴 Hard Level

**Q15. What is the key difference between `FindAsync(id)` and `FirstOrDefaultAsync()` in EF Core?**

1) They are identical in behaviour &nbsp;&nbsp;&nbsp; 2) `FindAsync` checks the change tracker first before hitting the database; `FirstOrDefaultAsync` always queries the database &nbsp;&nbsp;&nbsp; 3) `FirstOrDefaultAsync` only works with primary keys &nbsp;&nbsp;&nbsp; 4) `FindAsync` always loads all related entities

✅ **Answer: 2) `FindAsync` checks the change tracker first before hitting the database; `FirstOrDefaultAsync` always queries the database**

---

**Q16. What happens if `SaveChangesAsync()` is NOT called after `_context.Products.Add(product)`?**

1) The product is saved immediately to the database &nbsp;&nbsp;&nbsp; 2) An exception is thrown automatically &nbsp;&nbsp;&nbsp; 3) The product is only tracked in memory and never persisted to the database &nbsp;&nbsp;&nbsp; 4) EF Core auto-saves when the request ends

✅ **Answer: 3) The product is only tracked in memory and never persisted to the database**

---

**Q17. What is the purpose of the model snapshot file (`ApplicationDbContextModelSnapshot.cs`) in Code-First?**

1) It stores the database connection string &nbsp;&nbsp;&nbsp; 2) It records the current state of the model so EF Core can detect changes when generating new migrations &nbsp;&nbsp;&nbsp; 3) It contains seed data for the database &nbsp;&nbsp;&nbsp; 4) It maps HTTP routes to controller actions

✅ **Answer: 2) It records the current state of the model so EF Core can detect changes when generating new migrations**

---

**Q18. Which status code should a PUT (update) action return when the route ID does not match the body ID?**

1) 404 Not Found &nbsp;&nbsp;&nbsp; 2) 201 Created &nbsp;&nbsp;&nbsp; 3) 400 Bad Request &nbsp;&nbsp;&nbsp; 4) 500 Internal Server Error

✅ **Answer: 3) 400 Bad Request**

---

---

# 3. MCQ – OPTIONS VERTICAL

---

## 🟢 Easy Level

**Q1. Which HTTP method maps to the Update operation in CRUD?**

1) GET

2) POST

3) PUT

4) DELETE

✅ **Answer: 3) PUT**

---

**Q2. What does the Read operation in CRUD use to fetch a single record?**

1) POST with an ID in the body

2) GET with an ID in the URL

3) DELETE with an ID in the URL

4) PATCH with no parameters

✅ **Answer: 2) GET with an ID in the URL**

---

**Q3. Which class does a Web API CRUD controller inherit from?**

1) Controller

2) DbContext

3) ControllerBase

4) ApiBase

✅ **Answer: 3) ControllerBase**

---

**Q4. Which EF Core method removes an entity from the database?**

1) `_context.Products.Add(product)`

2) `_context.Products.Update(product)`

3) `_context.Products.Remove(product)`

4) `_context.Products.Find(id)`

✅ **Answer: 3) `_context.Products.Remove(product)`**

---

**Q5. What is returned when a GET by ID request finds no matching record?**

1) 200 OK with null

2) 201 Created

3) 500 Internal Server Error

4) 404 Not Found

✅ **Answer: 4) 404 Not Found**

---

**Q6. Which file holds the database connection string in an ASP.NET Core project?**

1) Program.cs

2) appsettings.json

3) Startup.cs

4) DbContext.cs

✅ **Answer: 2) appsettings.json**

---

## 🟡 Medium Level

**Q7. In Database-First, which package is required to scaffold models from an existing database?**

1) `Microsoft.AspNetCore.Mvc`

2) `Microsoft.EntityFrameworkCore.Design`

3) `System.Data.SqlClient`

4) `Newtonsoft.Json`

✅ **Answer: 2) `Microsoft.EntityFrameworkCore.Design`**

---

**Q8. What does the `Down()` method in a migration file do?**

1) Drops the entire database permanently

2) Creates all tables from scratch

3) Reverts the changes made by the `Up()` method

4) Seeds initial data into the database

✅ **Answer: 3) Reverts the changes made by the `Up()` method**

---

**Q9. Which data annotation marks a property as the primary key in Code-First?**

1) `[Required]`

2) `[ForeignKey]`

3) `[Key]`

4) `[Index]`

✅ **Answer: 3) `[Key]`**

---

**Q10. Which method registers the DbContext with dependency injection in `Program.cs`?**

1) `app.UseDbContext()`

2) `builder.Services.AddDbContext<AppDbContext>()`

3) `builder.Services.AddControllers()`

4) `app.MapControllers()`

✅ **Answer: 2) `builder.Services.AddDbContext<AppDbContext>()`**

---

**Q11. After adding a new property to a Code-First model, what must you do to update the database?**

1) Restart the application

2) Delete and recreate the database manually

3) Run `dotnet ef migrations add` then `dotnet ef database update`

4) Modify the database table directly in SQL Server

✅ **Answer: 3) Run `dotnet ef migrations add` then `dotnet ef database update`**

---

**Q12. Which HTTP status code indicates a conflict, such as inserting a duplicate unique record?**

1) 400 Bad Request

2) 404 Not Found

3) 409 Conflict

4) 500 Internal Server Error

✅ **Answer: 3) 409 Conflict**

---

## 🔴 Hard Level

**Q13. What is the correct sequence of steps in the Code-First workflow?**

1) Scaffold DB → Add DbSet → Run Migration → Update DB

2) Create Model → Add DbSet to DbContext → Add Migration → Update Database

3) Update Database → Add Migration → Create Model → Register DbContext

4) Register DbContext → Scaffold DB → Create Model → Add Migration

✅ **Answer: 2) Create Model → Add DbSet to DbContext → Add Migration → Update Database**

---

**Q14. What is the purpose of `EntityState.Modified` in a PUT update action?**

1) It marks the entity as new and triggers an INSERT

2) It marks the entity as deleted and triggers a DELETE

3) It tells EF Core all properties have changed and triggers an UPDATE for all fields

4) It reloads the entity fresh from the database

✅ **Answer: 3) It tells EF Core all properties have changed and triggers an UPDATE for all fields**

---

**Q15. Which command removes the last unapplied migration in EF Core?**

1) `dotnet ef database update 0`

2) `dotnet ef migrations delete`

3) `dotnet ef migrations remove`

4) `dotnet ef migrations rollback`

✅ **Answer: 3) `dotnet ef migrations remove`**

---

**Q16. Why should a PUT action check `if (id != product.Id)` before updating?**

1) To verify the product exists in the database

2) To prevent updating the wrong resource when the route ID and body ID do not match, returning 400 Bad Request

3) To check if the database connection is active

4) To validate that the product price is positive

✅ **Answer: 2) To prevent updating the wrong resource when the route ID and body ID do not match, returning 400 Bad Request**

---

---

# 4. CODE-BASED MCQ (Question in Code, Options in Normal Text)

---

## 🟢 Easy Level

**Q1. What operation does the following controller action perform?**
```csharp
[HttpPost]
public async Task<IActionResult> CreateProduct([FromBody] Product product)
{
    _context.Products.Add(product);
    await _context.SaveChangesAsync();
    return CreatedAtAction(nameof(GetProduct), new { id = product.Id }, product);
}
```

1) Reads all products and returns 200 OK

2) Creates a new product, saves it, and returns 201 Created

3) Updates an existing product and returns 204 No Content

4) Deletes a product and returns 204 No Content

✅ **Answer: 2) Creates a new product, saves it, and returns 201 Created**

---

**Q2. What does the following action return when the product is not found?**
```csharp
[HttpGet("{id}")]
public async Task<IActionResult> GetProduct(int id)
{
    var product = await _context.Products.FindAsync(id);
    if (product == null)
        return NotFound();
    return Ok(product);
}
```

1) 200 OK with a null value

2) 201 Created

3) 404 Not Found

4) 500 Internal Server Error

✅ **Answer: 3) 404 Not Found**

---

**Q3. What does the following EF Core command generate?**
```bash
dotnet ef migrations add InitialCreate
```

1) Applies all pending migrations to the database

2) Deletes all existing migrations

3) Generates a migration file based on the current model changes

4) Removes the last migration from the project

✅ **Answer: 3) Generates a migration file based on the current model changes**

---

**Q4. What HTTP status code does the following DELETE action return on success?**
```csharp
[HttpDelete("{id}")]
public async Task<IActionResult> DeleteProduct(int id)
{
    var product = await _context.Products.FindAsync(id);
    if (product == null) return NotFound();
    _context.Products.Remove(product);
    await _context.SaveChangesAsync();
    return NoContent();
}
```

1) 200 OK

2) 201 Created

3) 204 No Content

4) 400 Bad Request

✅ **Answer: 3) 204 No Content**

---

**Q5. What do the following data annotations do on the Product model?**
```csharp
public class Product
{
    [Key]
    public int Id { get; set; }

    [Required]
    public string Name { get; set; }
}
```

1) `[Key]` makes `Id` a foreign key; `[Required]` marks `Name` as optional

2) `[Key]` marks `Id` as the primary key; `[Required]` ensures `Name` cannot be null

3) Both annotations are for UI display purposes only

4) `[Required]` makes `Id` auto-increment; `[Key]` validates the name length

✅ **Answer: 2) `[Key]` marks `Id` as the primary key; `[Required]` ensures `Name` cannot be null**

---

## 🟡 Medium Level

**Q6. What is wrong with the following PUT action?**
```csharp
[HttpPut("{id}")]
public async Task<IActionResult> UpdateProduct(int id, Product product)
{
    _context.Entry(product).State = EntityState.Modified;
    await _context.SaveChangesAsync();
    return NoContent();
}
```

1) It should use `[HttpPost]` instead of `[HttpPut]`

2) It is missing an ID match check and an existence check — it can update the wrong or a nonexistent resource

3) `EntityState.Modified` is not valid in EF Core

4) `NoContent()` is the wrong return type for updates

✅ **Answer: 2) It is missing an ID match check and an existence check — it can update the wrong or a nonexistent resource**

---

**Q7. What does the following scaffolding command do in Database-First?**
```bash
dotnet ef dbcontext scaffold "Server=localhost;Database=SchoolDB;Trusted_Connection=True;"
  Microsoft.EntityFrameworkCore.SqlServer -o Models -c SchoolDbContext
```

1) Creates a new empty database called SchoolDB

2) Generates C# entity classes and a DbContext by reading the existing SchoolDB database schema

3) Applies all pending migrations to SchoolDB

4) Removes all model files from the Models folder

✅ **Answer: 2) Generates C# entity classes and a DbContext by reading the existing SchoolDB database schema**

---

**Q8. What does the following seed configuration achieve in Code-First?**
```csharp
modelBuilder.Entity<Product>().HasData(
    new Product { Id = 1, Name = "Laptop", Price = 999.99M }
);
```

1) It creates the Products table immediately at runtime

2) It inserts default data into the Products table when migrations are applied

3) It validates product data at runtime on every request

4) It creates a backup of the Products table

✅ **Answer: 2) It inserts default data into the Products table when migrations are applied**

---

**Q9. What is the purpose of the following line in `Program.cs`?**
```csharp
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));
```

1) It creates the database tables automatically on startup

2) It registers the DbContext with the DI container so it can be injected into controllers

3) It defines HTTP routes for the API endpoints

4) It configures authentication middleware for the application

✅ **Answer: 2) It registers the DbContext with the DI container so it can be injected into controllers**

---

**Q10. What does the following migration command achieve?**
```bash
dotnet ef database update InitialCreate
```

1) Creates a new migration called InitialCreate

2) Removes all migrations after InitialCreate

3) Rolls back the database to the state after the InitialCreate migration was applied

4) Lists all migrations up to InitialCreate

✅ **Answer: 3) Rolls back the database to the state after the InitialCreate migration was applied**

---

## 🔴 Hard Level

**Q11. What is the performance problem in the following Read action?**
```csharp
[HttpGet]
public IActionResult GetExpensiveProducts()
{
    var all = _context.Products.ToList();
    var result = all.Where(p => p.Price > 500);
    return Ok(result);
}
```

1) `ToList()` should be replaced with `ToArray()`

2) All rows are loaded into memory first before filtering — the `Where` should be applied before `ToList()` so the filter runs on the database server

3) The `Where` clause uses the wrong comparison operator

4) `Ok()` is not valid for returning a collection

✅ **Answer: 2) All rows are loaded into memory first before filtering — the `Where` should be applied before `ToList()` so the filter runs on the database server**

---

**Q12. What is the status code problem in the following Create action?**
```csharp
[HttpPost]
public async Task<IActionResult> CreateProduct(Product product)
{
    _context.Products.Add(product);
    await _context.SaveChangesAsync();
    return Ok(product);
}
```

1) `Add()` is the wrong method for inserting records

2) The action should use `[HttpGet]` instead of `[HttpPost]`

3) It returns 200 OK instead of 201 Created — a POST that creates a resource must return 201 with a Location header

4) `SaveChangesAsync()` should not be awaited

✅ **Answer: 3) It returns 200 OK instead of 201 Created — a POST that creates a resource must return 201 with a Location header**

---

**Q13. What does the following migration `Up()` method do to the database?**
```csharp
protected override void Up(MigrationBuilder migrationBuilder)
{
    migrationBuilder.AddColumn<string>(
        name: "Email",
        table: "Students",
        nullable: true);
}
```

1) Creates a new Students table with an Email column

2) Deletes the Email column from the Students table

3) Adds a new nullable Email column to the existing Students table

4) Renames an existing column to Email in the Students table

✅ **Answer: 3) Adds a new nullable Email column to the existing Students table**

---

**Q14. What is the purpose of the following concurrency exception handling in a PUT action?**
```csharp
catch (DbUpdateConcurrencyException)
{
    if (!ProductExists(id))
        return NotFound();
    throw;
}
```

1) Concurrency exceptions should always return 500 — this code is wrong

2) This correctly distinguishes between a missing record (404) and a real concurrency conflict (re-throws for the server to handle)

3) The exception should be silently ignored to avoid user-facing errors

4) `ProductExists()` is not a valid EF Core method call

✅ **Answer: 2) This correctly distinguishes between a missing record (404) and a real concurrency conflict (re-throws for the server to handle)**

---

---

# 5. CODE-BASED MCQ – Question in Code + Options in Code

---

## 🟢 Easy Level

**Q1. Which option correctly implements a GET all action for products?**

```csharp
[Route("api/[controller]")]
[ApiController]
public class ProductsController : ControllerBase
{
    private readonly AppDbContext _context;
    // Which action correctly retrieves all products?
}
```

**1)**
```csharp
[HttpPost]
public async Task<IActionResult> GetProducts()
{
    var products = await _context.Products.ToListAsync();
    return Created("", products);
}
```

**2)**
```csharp
[HttpGet]
public async Task<IActionResult> GetProducts()
{
    var products = await _context.Products.ToListAsync();
    return Ok(products);
}
```

**3)**
```csharp
[HttpDelete]
public async Task<IActionResult> GetProducts()
{
    var products = await _context.Products.ToListAsync();
    return Ok(products);
}
```

**4)**
```csharp
[HttpGet]
public async Task<IActionResult> GetProducts()
{
    return NoContent();
}
```

✅ **Answer: 2)**
```csharp
[HttpGet]
public async Task<IActionResult> GetProducts()
{
    var products = await _context.Products.ToListAsync();
    return Ok(products);  // HTTP 200 — returns all products as JSON
}
```

---

**Q2. Which option correctly returns the right status code for a Create action?**

```csharp
[HttpPost]
public async Task<IActionResult> CreateProduct([FromBody] Product product)
{
    _context.Products.Add(product);
    await _context.SaveChangesAsync();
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
return CreatedAtAction(nameof(GetProduct), new { id = product.Id }, product);
```

**4)**
```csharp
return NotFound();
```

✅ **Answer: 3)**
```csharp
return CreatedAtAction(nameof(GetProduct), new { id = product.Id }, product);
// HTTP 201 Created + Location header pointing to the new resource URL
```

---

**Q3. Which model definition is correct for Code-First with validation annotations?**

```csharp
// Goal: Product with required name (max 100 chars), price range 0.01–9999.99
```

**1)**
```csharp
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; }
    public decimal Price { get; set; }
}
```

**2)**
```csharp
public class Product
{
    [Key]
    public int Id { get; set; }
    [Required, StringLength(100)]
    public string Name { get; set; }
    [Required, Range(0.01, 9999.99)]
    public decimal Price { get; set; }
}
```

**3)**
```csharp
public class Product
{
    [ForeignKey("Name")]
    public int Id { get; set; }
    public string Name { get; set; }
    public decimal Price { get; set; }
}
```

**4)**
```csharp
public class Product
{
    public string Id { get; set; }
    [Key]
    public decimal Price { get; set; }
}
```

✅ **Answer: 2)**
```csharp
public class Product
{
    [Key]                          // Primary key
    public int Id { get; set; }
    [Required, StringLength(100)]  // Cannot be null, max 100 chars
    public string Name { get; set; }
    [Required, Range(0.01, 9999.99)] // Cannot be null, must be in range
    public decimal Price { get; set; }
}
```

---

**Q4. Which code correctly handles the 404 case in a GET by ID action?**

```csharp
[HttpGet("{id}")]
public async Task<IActionResult> GetProduct(int id)
{
    var product = await _context.Products.FindAsync(id);
    // What should go here?
}
```

**1)**
```csharp
return Ok(product);
```

**2)**
```csharp
if (product == null) return Ok(null);
return Ok(product);
```

**3)**
```csharp
if (product == null) return NotFound();
return Ok(product);
```

**4)**
```csharp
return Created("", product);
```

✅ **Answer: 3)**
```csharp
if (product == null) return NotFound();  // HTTP 404
return Ok(product);                       // HTTP 200
```

---

**Q5. Which option correctly registers the DbContext in Program.cs?**

```csharp
// Goal: Register AppDbContext with SQL Server using connection string
```

**1)**
```csharp
app.UseDbContext<AppDbContext>();
```

**2)**
```csharp
builder.Services.AddControllers<AppDbContext>();
```

**3)**
```csharp
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("DefaultConnection")));
```

**4)**
```csharp
AppDbContext.Register(builder.Configuration);
```

✅ **Answer: 3)**
```csharp
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("DefaultConnection")));
// Registers AppDbContext in the DI container — enables constructor injection in controllers
```

---

## 🟡 Medium Level

**Q6. Which DELETE action correctly handles both 404 (not found) and 204 (success)?**

```csharp
// Goal: Delete a product — return 404 if not found, 204 on success
```

**1)**
```csharp
[HttpDelete("{id}")]
public async Task<IActionResult> DeleteProduct(int id)
{
    _context.Products.Remove(new Product { Id = id });
    await _context.SaveChangesAsync();
    return Ok();
}
```

**2)**
```csharp
[HttpDelete("{id}")]
public async Task<IActionResult> DeleteProduct(int id)
{
    var product = await _context.Products.FindAsync(id);
    if (product == null) return NotFound();
    _context.Products.Remove(product);
    await _context.SaveChangesAsync();
    return NoContent();
}
```

**3)**
```csharp
[HttpGet("{id}")]
public async Task<IActionResult> DeleteProduct(int id)
{
    _context.Products.Remove(new Product { Id = id });
    return NoContent();
}
```

**4)**
```csharp
[HttpDelete("{id}")]
public async Task<IActionResult> DeleteProduct(int id)
{
    await _context.SaveChangesAsync();
    return NoContent();
}
```

✅ **Answer: 2)**
```csharp
[HttpDelete("{id}")]
public async Task<IActionResult> DeleteProduct(int id)
{
    var product = await _context.Products.FindAsync(id);
    if (product == null) return NotFound();    // HTTP 404
    _context.Products.Remove(product);
    await _context.SaveChangesAsync();
    return NoContent();                         // HTTP 204
}
```

---

**Q7. Which PUT action correctly performs a full update with ID mismatch validation?**

```csharp
// Goal: Full update — return 400 if IDs mismatch, 204 on success
```

**1)**
```csharp
[HttpPut("{id}")]
public async Task<IActionResult> UpdateProduct(int id, Product product)
{
    _context.Entry(product).State = EntityState.Modified;
    await _context.SaveChangesAsync();
    return Ok();
}
```

**2)**
```csharp
[HttpPut("{id}")]
public async Task<IActionResult> UpdateProduct(int id, Product product)
{
    if (id != product.Id) return BadRequest();
    _context.Entry(product).State = EntityState.Modified;
    await _context.SaveChangesAsync();
    return NoContent();
}
```

**3)**
```csharp
[HttpPost("{id}")]
public async Task<IActionResult> UpdateProduct(int id, Product product)
{
    _context.Products.Add(product);
    await _context.SaveChangesAsync();
    return CreatedAtAction(nameof(GetProduct), new { id = product.Id }, product);
}
```

**4)**
```csharp
[HttpPut("{id}")]
public IActionResult UpdateProduct(int id, Product product)
{
    return Ok(_context.Products.Find(id));
}
```

✅ **Answer: 2)**
```csharp
[HttpPut("{id}")]
public async Task<IActionResult> UpdateProduct(int id, Product product)
{
    if (id != product.Id) return BadRequest();           // HTTP 400
    _context.Entry(product).State = EntityState.Modified;
    await _context.SaveChangesAsync();
    return NoContent();                                   // HTTP 204
}
```

---

**Q8. Which DbContext is correctly set up for Code-First with a Products table?**

```csharp
// Goal: Create a valid AppDbContext for Code-First EF Core
```

**1)**
```csharp
public class AppDbContext
{
    public List<Product> Products { get; set; }
}
```

**2)**
```csharp
public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options)
        : base(options) { }

    public DbSet<Product> Products { get; set; }
}
```

**3)**
```csharp
public class AppDbContext : ControllerBase
{
    public DbSet<Product> Products { get; set; }
}
```

**4)**
```csharp
public class AppDbContext : DbContext
{
    public List<Product> Products { get; set; }
}
```

✅ **Answer: 2)**
```csharp
public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options)
        : base(options) { }            // Must pass options to base

    public DbSet<Product> Products { get; set; }
    // DbSet<T> maps to a DB table — List<T> does NOT ❌
}
```

---

**Q9. Which workflow correctly applies a new `Email` property added to the Student model?**

```csharp
// New property added to the Student model:
public string Email { get; set; }
```

**1)**
```csharp
// Just restart the app — EF Core will auto-detect the new property
dotnet run
```

**2)**
```csharp
// Correct Code-First workflow:
dotnet ef migrations add AddEmailToStudent
dotnet ef database update
```

**3)**
```csharp
// Skip migrations — alter the table directly in SQL
// ALTER TABLE Students ADD Email NVARCHAR(100)
```

**4)**
```csharp
// Drop and recreate the database
dotnet ef database drop
dotnet ef database update
```

✅ **Answer: 2)**
```csharp
dotnet ef migrations add AddEmailToStudent  // Generates migration with AddColumn
dotnet ef database update                   // Applies migration — adds Email column to DB
// This is the safe, version-controlled Code-First workflow ✅
// Options 3 and 4 bypass migrations and can cause data loss ❌
```

---

**Q10. Which code correctly filters products by price using server-side IQueryable filtering?**

```csharp
// Goal: Return only products where Price > 100 — filter must run on the DB server
```

**1)**
```csharp
var all = _context.Products.ToList();            // Loads ALL rows into memory ❌
var result = all.Where(p => p.Price > 100);
return Ok(result);
```

**2)**
```csharp
IEnumerable<Product> products = _context.Products; // IEnumerable pulls all rows ❌
var result = products.Where(p => p.Price > 100);
return Ok(result);
```

**3)**
```csharp
var result = await _context.Products
                .Where(p => p.Price > 100)   // Adds WHERE to SQL — runs on DB ✅
                .ToListAsync();
return Ok(result);
```

**4)**
```csharp
var result = _context.Products;              // No filter applied at all ❌
return Ok(result);
```

✅ **Answer: 3)**
```csharp
var result = await _context.Products
                .Where(p => p.Price > 100)  // WHERE Price > 100 — server-side
                .ToListAsync();              // Executes the SQL query
return Ok(result);
// SQL: SELECT * FROM Products WHERE Price > 100
// Options 1 and 2 load ALL rows first, then filter in C# memory — very inefficient ❌
```

---

## 🔴 Hard Level

**Q11. Which controller correctly implements full CRUD with proper HTTP methods and status codes?**

```csharp
// Goal: Full CRUD for Products — GET all, GET by ID, POST, PUT, DELETE
```

**1) Incorrect — wrong verbs and status codes:**
```csharp
[HttpGet]    public async Task<IActionResult> Create(Product p)
             { _context.Products.Add(p); await _context.SaveChangesAsync(); return Ok(p); }

[HttpPost]   public async Task<IActionResult> GetAll()
             => Created("", await _context.Products.ToListAsync());
```

**2) Correct — proper verbs and status codes:**
```csharp
[HttpGet]
public async Task<IActionResult> GetAll()
    => Ok(await _context.Products.ToListAsync());                          // 200

[HttpGet("{id}")]
public async Task<IActionResult> Get(int id) {
    var p = await _context.Products.FindAsync(id);
    return p == null ? NotFound() : Ok(p);                                 // 404 or 200
}

[HttpPost]
public async Task<IActionResult> Create(Product p) {
    _context.Products.Add(p);
    await _context.SaveChangesAsync();
    return CreatedAtAction(nameof(Get), new { id = p.Id }, p);             // 201
}

[HttpDelete("{id}")]
public async Task<IActionResult> Delete(int id) {
    var p = await _context.Products.FindAsync(id);
    if (p == null) return NotFound();
    _context.Products.Remove(p);
    await _context.SaveChangesAsync();
    return NoContent();                                                     // 204
}
```

**3) Wrong — all actions return 200:**
```csharp
[HttpPost]   public async Task<IActionResult> Create(Product p) => Ok(p);
[HttpDelete("{id}")] public async Task<IActionResult> Delete(int id) => Ok();
```

**4) Wrong — all operations use POST:**
```csharp
[HttpPost("getAll")]  public async Task<IActionResult> GetAll() => Ok(_context.Products.ToList());
[HttpPost("delete/{id}")] public async Task<IActionResult> Delete(int id) => Ok();
```

✅ **Answer: 2)**
```csharp
// Correct CRUD status code mapping:
// GET all     → 200 OK
// GET by ID   → 200 OK (found) or 404 Not Found
// POST create → 201 Created with Location header
// DELETE      → 204 No Content (deleted) or 404 Not Found
```

---

**Q12. Which Code-First model correctly applies all validation annotations?**

```csharp
// Goal: Product with required name (max 100), price range 0.01–9999.99, optional description
```

**1)**
```csharp
public class Product {
    public int Id { get; set; }
    public string Name { get; set; }
    public decimal Price { get; set; }
    public string Description { get; set; }
}
```

**2)**
```csharp
public class Product {
    [Key]
    public int Id { get; set; }
    [Required, StringLength(100)]
    public string Name { get; set; }
    [Required, Range(0.01, 9999.99)]
    public decimal Price { get; set; }
    [StringLength(500)]
    public string? Description { get; set; }
}
```

**3)**
```csharp
public class Product {
    [ForeignKey("Name")]
    public int Id { get; set; }
    [Key]
    public string Name { get; set; }
    public decimal Price { get; set; }
}
```

**4)**
```csharp
public class Product {
    [Required]
    public int Id { get; set; }
    public string Name { get; set; }
    [Key]
    public decimal Price { get; set; }
}
```

✅ **Answer: 2)**
```csharp
[Key]              → Primary key (auto-increment)
[Required]         → Cannot be null — enforced at DB and API level
[StringLength(100)]→ Max 100 characters
[Range(0.01,...)]  → Value must be within the specified range
string?            → Nullable — optional field, no [Required] needed
```

---

**Q13. Which migration `Up()` method correctly renames a column without data loss?**

```csharp
// Goal: Rename "EnrollmentDate" to "RegistrationDate" in Students table
```

**1)**
```csharp
protected override void Up(MigrationBuilder mb)
{
    mb.DropColumn(name: "EnrollmentDate", table: "Students");
    mb.AddColumn<DateTime>(name: "RegistrationDate", table: "Students");
}
```

**2)**
```csharp
protected override void Up(MigrationBuilder mb)
{
    mb.RenameColumn(
        name: "EnrollmentDate",
        table: "Students",
        newName: "RegistrationDate");
}
```

**3)**
```csharp
protected override void Up(MigrationBuilder mb)
{
    mb.CreateTable(name: "Students_New",
        columns: t => new { Id = t.Column<int>() });
}
```

**4)**
```csharp
protected override void Up(MigrationBuilder mb)
{
    mb.AlterColumn<string>(
        name: "EnrollmentDate", table: "Students", nullable: true);
}
```

✅ **Answer: 2)**
```csharp
mb.RenameColumn(
    name: "EnrollmentDate",
    table: "Students",
    newName: "RegistrationDate");
// RenameColumn preserves ALL existing data — zero data loss ✅
// Option 1 drops and recreates the column — ALL existing dates are LOST ❌
```

---

**Q14. Which implementation correctly applies migrations programmatically on application startup?**

```csharp
// Goal: Auto-apply pending migrations when the app starts
```

**1)**
```csharp
var app = builder.Build();
app.Run();
// No migration applied — app runs without auto-migration ❌
```

**2)**
```csharp
var app = builder.Build();
using (var scope = app.Services.CreateScope())
{
    var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    db.Database.Migrate();
}
app.Run();
```

**3)**
```csharp
var app = builder.Build();
AppDbContext.Migrate();   // ❌ Not a valid static method call
app.Run();
```

**4)**
```csharp
builder.Services.AddDbContext<AppDbContext>();
// Just registering context does NOT apply migrations ❌
app.Run();
```

✅ **Answer: 2)**
```csharp
using (var scope = app.Services.CreateScope())
{
    var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    db.Database.Migrate();  // Applies all pending migrations on startup ✅
}
// Useful for development/staging — ensures DB is always up-to-date with code
// Requires careful planning before using in production environments
```

---

**Q15. Which complete controller action correctly handles all edge cases for a PUT (full update) operation?**

```csharp
// Goal: PUT update — handle ID mismatch, not found, concurrency, and return correct status
```

**1)**
```csharp
[HttpPut("{id}")]
public async Task<IActionResult> Update(int id, Product product)
{
    _context.Entry(product).State = EntityState.Modified;
    await _context.SaveChangesAsync();
    return Ok(product);
}
```

**2)**
```csharp
[HttpPut("{id}")]
public async Task<IActionResult> Update(int id, Product product)
{
    if (id != product.Id) return BadRequest();
    _context.Entry(product).State = EntityState.Modified;
    try
    {
        await _context.SaveChangesAsync();
    }
    catch (DbUpdateConcurrencyException)
    {
        if (!_context.Products.Any(p => p.Id == id)) return NotFound();
        throw;
    }
    return NoContent();
}
```

**3)**
```csharp
[HttpPost("{id}")]
public async Task<IActionResult> Update(int id, Product product)
{
    _context.Products.Add(product);
    await _context.SaveChangesAsync();
    return Created("", product);
}
```

**4)**
```csharp
[HttpPut("{id}")]
public IActionResult Update(int id, Product product)
{
    return Ok(product);
}
```

✅ **Answer: 2)**
```csharp
if (id != product.Id) return BadRequest();          // HTTP 400 — ID mismatch
_context.Entry(product).State = EntityState.Modified;
try { await _context.SaveChangesAsync(); }
catch (DbUpdateConcurrencyException)
{
    if (!_context.Products.Any(p => p.Id == id))
        return NotFound();                           // HTTP 404 — record was deleted
    throw;                                           // Real concurrency conflict
}
return NoContent();                                  // HTTP 204 — update successful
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

*Chapter: CRUD Operations | Pages: CRUD Operations · Database-First CRUD · Code-First CRUD · Database Migrations*
*Course: .NET Core Web API | Generated: May 2026*
