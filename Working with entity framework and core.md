# .NET Core Web API – Question Bank
### Chapter: Working with Entity Framework Core | Pages: EF Core · DbContext and DbSet

---

# 1. DESCRIPTIVE TYPE (with Answers)

---

## 🟢 Easy Level

**Q1. What is Entity Framework Core (EF Core)?**
**Answer:** EF Core is an Object-Relational Mapper (ORM) that allows developers to interact with a database using C# classes and LINQ queries instead of writing raw SQL. It automatically maps C# classes to database tables and handles operations like creating, reading, updating, and deleting data.

---

**Q2. What is a `DbContext` in EF Core?**
**Answer:** `DbContext` is the primary class in EF Core that manages the database connection and all database operations. It acts as a bridge between the application and the database, handling change tracking, query execution, and transaction management.

---

**Q3. What is a `DbSet<T>` and what does it represent?**
**Answer:** `DbSet<T>` represents a collection of entities of a specific type in the database, typically corresponding to a single table. It provides methods to query, add, update, and delete records, and supports LINQ queries that are translated to SQL by EF Core.

---

**Q4. What is a Connection String and why is it stored in `appsettings.json`?**
**Answer:** A connection string is a text configuration that specifies how to connect to a database — including the server address, database name, and credentials. Storing it in `appsettings.json` keeps sensitive information out of source code and allows different values per environment (development, staging, production).

---

**Q5. What is a NuGet Package and why is it used in .NET projects?**
**Answer:** A NuGet package is a compiled code library that provides reusable functionality and can be installed into a .NET project. Packages save time by avoiding rewriting common features, and NuGet automatically resolves and installs any dependent packages as well.

---

**Q6. What are EF Core Migrations and what do the two main commands do?**
**Answer:** Migrations are EF Core's way of evolving the database schema when the model changes. `dotnet ef migrations add <Name>` generates a migration file with `Up()` and `Down()` methods describing the schema change. `dotnet ef database update` applies pending migrations to the actual database.

---

## 🟡 Medium Level

**Q7. What is the difference between the Code-First and Database-First approaches in EF Core?**
**Answer:** In the **Code-First** approach, you write C# entity classes first and EF Core generates the database schema from them using migrations — ideal for new projects where the developer controls the design. In the **Database-First** approach, an existing database is reverse-engineered using `dotnet ef dbcontext scaffold` to automatically generate entity classes and a `DbContext` — ideal for working with legacy databases or when a DBA manages the schema. Code-First gives more control over the model; Database-First is faster when the database already exists.

---

**Q8. What is the role of `OnModelCreating` in a `DbContext` class?**
**Answer:** `OnModelCreating` is an overridable method in `DbContext` where you use the Fluent API to configure entity mappings, relationships, constraints, indexes, seed data, and query filters. It runs once when the model is first built. Configuration here overrides data annotation attributes, making it more powerful for complex scenarios like composite keys, custom column types, and delete behaviors. It is also where global query filters (such as soft delete filters) are applied.

---

**Q9. What is the Repository Pattern and why is it used with EF Core?**
**Answer:** The Repository Pattern is an abstraction layer over data access logic — it defines an interface like `IStudentRepository` with methods such as `GetByIdAsync` and `AddAsync`, and provides a concrete implementation that uses `DbContext` internally. It decouples business logic from EF Core, making services easier to unit test by allowing mock repositories. It also centralizes query logic in one place, preventing duplicate queries across controllers and services. The pattern aligns well with the clean architecture and DI patterns used in Web APIs.

---

**Q10. What is the purpose of Navigation Properties in EF Core entity models?**
**Answer:** Navigation properties are reference or collection properties on an entity class that represent relationships to other entities. For example, a `Product` entity has a `Category` navigation property (reference) and a `Category` has a `Products` navigation property (collection). EF Core uses these to model one-to-one, one-to-many, and many-to-many relationships. They enable eager loading with `.Include()`, lazy loading, and explicit loading, allowing related data to be fetched along with the main entity.

---

**Q11. What is the difference between a Foreign Key property and a Navigation Property?**
**Answer:** A **foreign key property** (e.g., `public int CategoryId { get; set; }`) is a primitive value stored in the database column that references the primary key of a related table — it is the actual relationship identifier. A **navigation property** (e.g., `public Category Category { get; set; }`) is an object reference that EF Core populates when the related data is loaded. Both are used together — the foreign key provides the database link while the navigation property provides object-oriented access to the related entity in code.

---

**Q12. What are Global Query Filters in EF Core and when are they used?**
**Answer:** Global query filters are conditions added via `HasQueryFilter()` in `OnModelCreating` that are automatically applied to every LINQ query for that entity type. They are most commonly used for **soft delete** patterns — for example, `builder.HasQueryFilter(s => !s.IsDeleted)` ensures deleted records are never returned in any query unless explicitly ignored with `.IgnoreQueryFilters()`. This prevents accidentally exposing soft-deleted data throughout the application without repeating the filter in every query.

---

## 🔴 Hard Level

**Q13. Explain the full workflow of the Code-First approach from model creation to database update.**
**Answer:** The Code-First workflow begins with writing C# entity classes that represent your domain model, including properties, data annotations, and navigation properties. Next, a `DbContext` class is created with `DbSet<T>` properties for each entity, and relationships are configured using Fluent API in `OnModelCreating`. The `DbContext` is registered in `Program.cs` using `builder.Services.AddDbContext<>()` with the appropriate database provider and connection string. Running `dotnet ef migrations add InitialCreate` compares the current model with the last migration snapshot and generates a migration file containing `Up()` (apply changes) and `Down()` (revert changes) methods. Finally, `dotnet ef database update` executes the migration SQL against the actual database and records the migration in the `__EFMigrationsHistory` table. Each subsequent model change requires a new migration and another update command.

---

**Q14. What is the `IEntityTypeConfiguration<T>` pattern and why is it preferred over configuring everything inside `OnModelCreating`?**
**Answer:** `IEntityTypeConfiguration<T>` is an interface that allows you to move entity configuration into a separate dedicated class — for example, `StudentConfiguration : IEntityTypeConfiguration<Student>`. In `OnModelCreating`, you apply all configuration classes at once using `modelBuilder.ApplyConfigurationsFromAssembly(Assembly.GetExecutingAssembly())`. This is preferred over writing all configuration inline in `OnModelCreating` because it keeps `OnModelCreating` clean and short regardless of how many entities exist. Each configuration class has a single responsibility, making it easy to find, test, and modify settings for a specific entity. It also prevents `OnModelCreating` from becoming hundreds of lines long as the project grows.

---

**Q15. Explain the `BaseAuditableEntity` and `BaseSoftDeleteEntity` patterns and their benefits in a production API.**
**Answer:** `BaseAuditableEntity` is an abstract base class with common tracking properties — `CreatedAt`, `CreatedBy`, `UpdatedAt`, and `UpdatedBy` — that all entities inherit, ensuring every record automatically tracks who created and modified it. `BaseSoftDeleteEntity` extends this further by adding `IsDeleted`, `DeletedAt`, and `DeletedBy` properties along with a `SoftDelete()` method. Instead of permanently deleting records with `_dbSet.Remove()`, the `SoftDelete()` method marks the record as deleted while preserving the data for audit history, regulatory compliance, or recovery. A global query filter `HasQueryFilter(s => !s.IsDeleted)` ensures soft-deleted records are automatically excluded from all queries, preventing accidental data exposure without requiring developers to add the filter manually in every query.

---

**Q16. How does EF Core's change tracking work, and what are the four entity states it manages?**
**Answer:** EF Core's change tracking automatically monitors all entities loaded through a `DbContext` instance. When `SaveChanges()` is called, EF Core examines the tracked entities and generates the appropriate SQL for each based on its state. The four states are: **Added** — the entity is new and will be inserted with `INSERT`; **Modified** — one or more properties have changed and will be updated with `UPDATE`; **Deleted** — the entity has been marked for removal and will be removed with `DELETE`; **Unchanged** — the entity was loaded but not modified, so no SQL is generated for it. When you call `_dbSet.Add(entity)`, EF marks it as Added. When you load an entity and change a property, EF detects the change and marks it Modified. Calling `_dbSet.Remove(entity)` marks it Deleted. This mechanism means developers do not need to write SQL manually — they simply manipulate C# objects and call `SaveChanges()`.

---

---

# 2. MCQ – OPTIONS HORIZONTAL

---

## 🟢 Easy Level

**Q1. What does ORM stand for in the context of EF Core?**

1) Object Reference Mapping &nbsp;&nbsp;&nbsp; 2) Object-Relational Mapper &nbsp;&nbsp;&nbsp; 3) Online Relational Model &nbsp;&nbsp;&nbsp; 4) Output Rendering Manager

✅ **Answer: 2) Object-Relational Mapper**

---

**Q2. Which class is the primary bridge between your application and the database in EF Core?**

1) DbSet &nbsp;&nbsp;&nbsp; 2) DbConnection &nbsp;&nbsp;&nbsp; 3) DbContext &nbsp;&nbsp;&nbsp; 4) DbQuery

✅ **Answer: 3) DbContext**

---

**Q3. What does `DbSet<Product>` represent in EF Core?**

1) A single product record &nbsp;&nbsp;&nbsp; 2) The database connection string &nbsp;&nbsp;&nbsp; 3) A collection of Product entities mapped to a database table &nbsp;&nbsp;&nbsp; 4) A migration file for the Product table

✅ **Answer: 3) A collection of Product entities mapped to a database table**

---

**Q4. Which command applies pending EF Core migrations to the database?**

1) dotnet ef migrations add &nbsp;&nbsp;&nbsp; 2) dotnet ef database create &nbsp;&nbsp;&nbsp; 3) dotnet ef database update &nbsp;&nbsp;&nbsp; 4) dotnet ef migrations apply

✅ **Answer: 3) dotnet ef database update**

---

**Q5. Which NuGet package is required to use EF Core with MySQL databases (Pomelo)?**

1) Microsoft.EntityFrameworkCore.SqlServer &nbsp;&nbsp;&nbsp; 2) Npgsql.EntityFrameworkCore.PostgreSQL &nbsp;&nbsp;&nbsp; 3) Pomelo.EntityFrameworkCore.MySql &nbsp;&nbsp;&nbsp; 4) Microsoft.EntityFrameworkCore.Sqlite

✅ **Answer: 3) Pomelo.EntityFrameworkCore.MySql**

---

**Q6. Where should the database connection string be stored in a .NET Core project?**

1) Hardcoded in `DbContext.cs` &nbsp;&nbsp;&nbsp; 2) In `appsettings.json` &nbsp;&nbsp;&nbsp; 3) In a static class &nbsp;&nbsp;&nbsp; 4) In the controller constructor

✅ **Answer: 2) In `appsettings.json`**

---

**Q7. What attribute marks a property as the primary key in an EF Core entity?**

1) [ForeignKey] &nbsp;&nbsp;&nbsp; 2) [Index] &nbsp;&nbsp;&nbsp; 3) [Required] &nbsp;&nbsp;&nbsp; 4) [Key]

✅ **Answer: 4) [Key]**

---

## 🟡 Medium Level

**Q8. In the Code-First approach, what does `dotnet ef migrations add InitialCreate` do?**

1) Applies changes directly to the database &nbsp;&nbsp;&nbsp; 2) Connects to an existing database and generates entity classes &nbsp;&nbsp;&nbsp; 3) Generates a migration file with `Up()` and `Down()` methods based on model changes &nbsp;&nbsp;&nbsp; 4) Drops and recreates the entire database

✅ **Answer: 3) Generates a migration file with `Up()` and `Down()` methods based on model changes**

---

**Q9. Which EF Core approach starts with an existing database and generates entity classes automatically?**

1) Code-First &nbsp;&nbsp;&nbsp; 2) Model-First &nbsp;&nbsp;&nbsp; 3) Database-First (Data-First) &nbsp;&nbsp;&nbsp; 4) Schema-First

✅ **Answer: 3) Database-First (Data-First)**

---

**Q10. What does the `[NotMapped]` attribute do on a property?**

1) Marks the property as the primary key &nbsp;&nbsp;&nbsp; 2) Tells EF Core to ignore this property and not map it to a database column &nbsp;&nbsp;&nbsp; 3) Marks the property as required &nbsp;&nbsp;&nbsp; 4) Sets the column data type

✅ **Answer: 2) Tells EF Core to ignore this property and not map it to a database column**

---

**Q11. What is the purpose of `OnModelCreating` in a `DbContext`?**

1) It connects to the database when the app starts &nbsp;&nbsp;&nbsp; 2) It defines the HTTP request pipeline &nbsp;&nbsp;&nbsp; 3) It configures entity mappings, relationships, indexes, and seed data using the Fluent API &nbsp;&nbsp;&nbsp; 4) It registers services in the DI container

✅ **Answer: 3) It configures entity mappings, relationships, indexes, and seed data using the Fluent API**

---

**Q12. Which method in `OnModelCreating` seeds initial data into a table?**

1) entity.HasData(...) &nbsp;&nbsp;&nbsp; 2) entity.SeedData(...) &nbsp;&nbsp;&nbsp; 3) entity.InsertData(...) &nbsp;&nbsp;&nbsp; 4) entity.AddInitialData(...)

✅ **Answer: 1) entity.HasData(...)**

---

**Q13. Which method is used to register `DbContext` in the DI container in `Program.cs`?**

1) builder.Services.AddSingleton&lt;DbContext&gt;() &nbsp;&nbsp;&nbsp; 2) builder.Services.AddDbContext&lt;ApplicationDbContext&gt;() &nbsp;&nbsp;&nbsp; 3) builder.Services.AddTransient&lt;ApplicationDbContext&gt;() &nbsp;&nbsp;&nbsp; 4) builder.Services.UseDatabase&lt;ApplicationDbContext&gt;()

✅ **Answer: 2) builder.Services.AddDbContext&lt;ApplicationDbContext&gt;()**

---

**Q14. What does `dotnet ef dbcontext scaffold` do in the Database-First approach?**

1) Creates a new empty DbContext class &nbsp;&nbsp;&nbsp; 2) Connects to an existing database and generates entity classes and a DbContext from the schema &nbsp;&nbsp;&nbsp; 3) Drops and recreates all tables &nbsp;&nbsp;&nbsp; 4) Generates a migration for the current model

✅ **Answer: 2) Connects to an existing database and generates entity classes and a DbContext from the schema**

---

## 🔴 Hard Level

**Q15. What happens when you call `SaveChanges()` on a `DbContext` with a newly added entity?**

1) EF Core connects to the database and executes a SELECT query to verify the entity &nbsp;&nbsp;&nbsp; 2) EF Core detects the entity's Added state and generates an INSERT SQL statement to persist it &nbsp;&nbsp;&nbsp; 3) EF Core generates a new migration file &nbsp;&nbsp;&nbsp; 4) EF Core marks the entity as Unchanged and does nothing

✅ **Answer: 2) EF Core detects the entity's Added state and generates an INSERT SQL statement to persist it**

---

**Q16. What is the purpose of `HasQueryFilter()` in entity configuration?**

1) Applies a validation rule on the property when binding &nbsp;&nbsp;&nbsp; 2) Adds a permanent SQL WHERE condition to every LINQ query for that entity — used for soft delete and multi-tenancy filtering &nbsp;&nbsp;&nbsp; 3) Filters which columns are mapped to the entity &nbsp;&nbsp;&nbsp; 4) Limits the number of rows returned by all queries

✅ **Answer: 2) Adds a permanent SQL WHERE condition to every LINQ query for that entity — used for soft delete and multi-tenancy filtering**

---

**Q17. Which EF Core entity state describes an entity that was loaded but none of its properties were changed?**

1) Added &nbsp;&nbsp;&nbsp; 2) Detached &nbsp;&nbsp;&nbsp; 3) Modified &nbsp;&nbsp;&nbsp; 4) Unchanged

✅ **Answer: 4) Unchanged**

---

**Q18. What is the correct DI lifetime for `DbContext` registered with `AddDbContext<>()` and why?**

1) Singleton — shared across all requests for performance &nbsp;&nbsp;&nbsp; 2) Transient — recreated on every method call &nbsp;&nbsp;&nbsp; 3) Scoped — one instance per HTTP request, ensuring thread safety and proper change tracking &nbsp;&nbsp;&nbsp; 4) Permanent — kept alive for the session duration

✅ **Answer: 3) Scoped — one instance per HTTP request, ensuring thread safety and proper change tracking**

---

---

# 3. MCQ – OPTIONS VERTICAL

---

## 🟢 Easy Level

**Q1. What is the main advantage of using EF Core over writing raw SQL?**

1) EF Core is faster than SQL in all scenarios

2) EF Core allows developers to work with C# objects and LINQ instead of writing SQL manually

3) EF Core eliminates the need for a database entirely

4) EF Core only works with SQL Server

✅ **Answer: 2) EF Core allows developers to work with C# objects and LINQ instead of writing SQL manually**

---

**Q2. Which folder is the conventional location for the `DbContext` class in a Web API project?**

1) Controllers/

2) Models/

3) Data/

4) Services/

✅ **Answer: 3) Data/**

---

**Q3. What does the `[Required]` attribute do on an entity property?**

1) Sets the property as the primary key

2) Makes the column NOT NULL in the database

3) Marks the property as a foreign key

4) Excludes the property from migrations

✅ **Answer: 2) Makes the column NOT NULL in the database**

---

**Q4. What command installs the EF Core CLI tools globally?**

1) dotnet add package dotnet-ef

2) dotnet install ef --global

3) dotnet tool install --global dotnet-ef

4) npm install -g dotnet-ef

✅ **Answer: 3) dotnet tool install --global dotnet-ef**

---

**Q5. Which attribute limits a string property to a maximum number of characters in the database?**

1) [Required]

2) [MaxLength(100)]

3) [Range(1, 100)]

4) [StringConstraint(100)]

✅ **Answer: 2) [MaxLength(100)]**

---

**Q6. What is stored in the `__EFMigrationsHistory` table?**

1) All database connection strings

2) A log of applied migrations so EF Core knows which ones have already run

3) The current entity model snapshot

4) All SQL queries executed by EF Core

✅ **Answer: 2) A log of applied migrations so EF Core knows which ones have already run**

---

## 🟡 Medium Level

**Q7. What is the purpose of a Navigation Property in an EF Core entity?**

1) It defines the primary key of the entity

2) It stores the foreign key value as an integer

3) It represents a related entity or collection, enabling object-oriented access to related data

4) It maps the entity to a specific database schema name

✅ **Answer: 3) It represents a related entity or collection, enabling object-oriented access to related data**

---

**Q8. Which Fluent API method configures a one-to-many relationship between `Category` and `Product`?**

1) builder.HasOne(c => c.Products).WithMany(p => p.Category)

2) builder.HasMany(c => c.Products).WithOne(p => p.Category).HasForeignKey(p => p.CategoryId)

3) builder.HasRelationship(c => c.Products, p => p.Category)

4) builder.OneToMany(c => c.Products, p => p.CategoryId)

✅ **Answer: 2) builder.HasMany(c => c.Products).WithOne(p => p.Category).HasForeignKey(p => p.CategoryId)**

---

**Q9. What does `OnDelete(DeleteBehavior.Cascade)` do in a relationship configuration?**

1) Prevents the parent from being deleted if children exist

2) Sets the child's foreign key to null when the parent is deleted

3) Automatically deletes child records when the parent record is deleted

4) Logs a warning when a delete is attempted

✅ **Answer: 3) Automatically deletes child records when the parent record is deleted**

---

**Q10. What does `HasIndex(s => s.Email).IsUnique()` configure in EF Core?**

1) Makes the Email column the primary key

2) Creates a unique database index on the Email column, preventing duplicate emails

3) Adds a validation attribute to the Email property

4) Makes Email a required field in migrations

✅ **Answer: 2) Creates a unique database index on the Email column, preventing duplicate emails**

---

**Q11. Which EF Core approach is best when a dedicated DBA manages the database schema?**

1) Code-First — because C# classes drive everything

2) Model-First — because a visual designer is used

3) Database-First — because the schema originates from the database

4) Migration-First — because migrations are generated automatically

✅ **Answer: 3) Database-First — because the schema originates from the database**

---

**Q12. What does `entity.Property(e => e.Price).HasColumnType("decimal(18,2)")` configure?**

1) Validates that Price is between 18 and 2

2) Sets the exact SQL column data type for the Price property to decimal with 18 digits and 2 decimal places

3) Maps Price to a string column

4) Sets the default value of Price to 18.2

✅ **Answer: 2) Sets the exact SQL column data type for the Price property to decimal with 18 digits and 2 decimal places**

---

## 🔴 Hard Level

**Q13. A developer registers `DbContext` as a Singleton. What is the critical problem?**

1) Singleton DbContext will not read connection strings from appsettings.json

2) DbContext is not thread-safe — sharing one instance across concurrent requests causes change tracking conflicts, incorrect data, and race conditions

3) Migrations will not run if DbContext is Singleton

4) Swagger will fail to display endpoints when DbContext is Singleton

✅ **Answer: 2) DbContext is not thread-safe — sharing one instance across concurrent requests causes change tracking conflicts, incorrect data, and race conditions**

---

**Q14. What is the benefit of using the `IEntityTypeConfiguration<T>` pattern over configuring all entities in `OnModelCreating`?**

1) It allows configurations to be written in JSON instead of C#

2) Each entity gets its own configuration class, keeping `OnModelCreating` short and each class focused on one entity — improving maintainability as the project grows

3) It makes migrations run faster

4) It replaces data annotations entirely and is required by EF Core 9

✅ **Answer: 2) Each entity gets its own configuration class, keeping `OnModelCreating` short and each class focused on one entity — improving maintainability as the project grows**

---

**Q15. What problem does `BaseSoftDeleteEntity` with a `HasQueryFilter` solve compared to a hard delete?**

1) It speeds up queries by reducing table size immediately after deletion

2) It preserves deleted records in the database for audit, recovery, or compliance while automatically hiding them from all queries — preventing accidental data loss

3) It replaces the need for database backups entirely

4) It enforces foreign key constraints automatically during deletion

✅ **Answer: 2) It preserves deleted records in the database for audit, recovery, or compliance while automatically hiding them from all queries — preventing accidental data loss**

---

**Q16. When using the Database-First approach, what must be done after scaffolding to follow best practices for connection strings?**

1) Delete the generated connection string and hardcode a new one in the controller

2) Remove the hardcoded connection string from the generated `OnConfiguring` method and replace it with configuration-based access via `IConfiguration` in the constructor

3) Copy the connection string into every repository class

4) Store the connection string in a static readonly field in the DbContext

✅ **Answer: 2) Remove the hardcoded connection string from the generated `OnConfiguring` method and replace it with configuration-based access via `IConfiguration` in the constructor**

---

---

# 4. CODE-BASED MCQ (Question in Code, Options in Normal Text)

---

## 🟢 Easy Level

**Q1. What does the following `DbContext` registration in `Program.cs` do?**
```csharp
builder.Services.AddDbContext<ApplicationDbContext>(options =>
    options.UseMySql(
        builder.Configuration.GetConnectionString("DefaultConnection"),
        ServerVersion.AutoDetect(connectionString)));
```

1) Registers `ApplicationDbContext` as a Singleton shared across all requests

2) Registers `ApplicationDbContext` as a Scoped service using the MySQL provider with the connection string from `appsettings.json`

3) Creates the database tables immediately when the app starts

4) Registers the DbContext but does not connect to any database

✅ **Answer: 2) Registers `ApplicationDbContext` as a Scoped service using the MySQL provider with the connection string from `appsettings.json`**

---

**Q2. What does the following entity relationship represent?**
```csharp
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; }
    public int CategoryId { get; set; }         // Foreign key
    public Category Category { get; set; }      // Navigation property
}
```

1) A many-to-many relationship between Product and Category

2) A one-to-one relationship — one product has one category and vice versa

3) A one-to-many relationship where each Product belongs to one Category via a foreign key

4) There is no relationship — `CategoryId` and `Category` are unrelated properties

✅ **Answer: 3) A one-to-many relationship where each Product belongs to one Category via a foreign key**

---

**Q3. What will `dotnet ef migrations add AddProductTable` do?**

1) Immediately creates the `Products` table in the database

2) Deletes all existing migrations and starts fresh

3) Compares the current model with the last snapshot and generates a new migration file describing the schema change

4) Installs the EF Core tools package

✅ **Answer: 3) Compares the current model with the last snapshot and generates a new migration file describing the schema change**

---

**Q4. What is the purpose of `[NotMapped]` in the following entity?**
```csharp
public class Student
{
    public string FirstName { get; set; }
    public string LastName { get; set; }

    [NotMapped]
    public string FullName => $"{FirstName} {LastName}";
}
```

1) It marks `FullName` as the primary key

2) It tells EF Core not to create a database column for `FullName` — it is a computed property in C# only

3) It makes `FullName` required during validation

4) It prevents `FullName` from being serialized to JSON

✅ **Answer: 2) It tells EF Core not to create a database column for `FullName` — it is a computed property in C# only**

---

**Q5. What does the following seed data configuration do?**
```csharp
entity.HasData(
    new Category { Id = 1, Name = "Electronics" },
    new Category { Id = 2, Name = "Books" }
);
```

1) Inserts these records immediately when the application starts

2) Validates that these categories exist before running queries

3) Defines initial data that EF Core will insert when the migration is applied to the database

4) Caches these values in memory for faster queries

✅ **Answer: 3) Defines initial data that EF Core will insert when the migration is applied to the database**

---

## 🟡 Medium Level

**Q6. What is the problem with the following `DbContext` configuration?**
```csharp
protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
{
    optionsBuilder.UseMySql(
        "Server=localhost;Database=SchoolDB;User=root;Password=admin123;",
        ServerVersion.AutoDetect("Server=localhost;..."));
}
```

1) `UseMySql` is not a valid EF Core method

2) The connection string is hardcoded directly in the source code — exposing credentials and making it impossible to change per environment without recompiling

3) `OnConfiguring` should not override base class methods

4) The connection string format is incorrect for MySQL

✅ **Answer: 2) The connection string is hardcoded directly in the source code — exposing credentials and making it impossible to change per environment without recompiling**

---

**Q7. What does the following Fluent API configuration enforce?**
```csharp
builder.HasIndex(s => s.Email)
    .IsUnique()
    .HasDatabaseName("IX_Students_Email");
```

1) Makes `Email` the primary key of the Students table

2) Creates a unique index named `IX_Students_Email` on the Email column — preventing duplicate emails in the database

3) Sets `Email` as a required property

4) Creates a composite index on the Email column combined with another column

✅ **Answer: 2) Creates a unique index named `IX_Students_Email` on the Email column — preventing duplicate emails in the database**

---

**Q8. What does the following generic repository method do?**
```csharp
public virtual async Task<T> AddAsync(T entity)
{
    await _dbSet.AddAsync(entity);
    await _context.SaveChangesAsync();
    return entity;
}
```

1) Updates an existing entity in the database

2) Adds the entity to the `DbSet` (marks it as Added), persists all tracked changes to the database, and returns the saved entity

3) Queries the database for the entity and returns it

4) Marks the entity for deletion on the next `SaveChanges` call

✅ **Answer: 2) Adds the entity to the `DbSet` (marks it as Added), persists all tracked changes to the database, and returns the saved entity**

---

**Q9. What does the following global query filter do?**
```csharp
builder.HasQueryFilter(s => !s.IsDeleted);
```

1) Deletes all records where `IsDeleted` is true when migrations run

2) Prevents inserting records with `IsDeleted = true`

3) Automatically adds `WHERE IsDeleted = 0` to every LINQ query for this entity — implementing the soft delete pattern transparently

4) Converts the `IsDeleted` column to a non-nullable bit type

✅ **Answer: 3) Automatically adds `WHERE IsDeleted = 0` to every LINQ query for this entity — implementing the soft delete pattern transparently**

---

**Q10. What relationship does the following Fluent API configuration define?**
```csharp
builder.HasMany(c => c.Products)
    .WithOne(p => p.Category)
    .HasForeignKey(p => p.CategoryId)
    .OnDelete(DeleteBehavior.Restrict);
```

1) Many-to-many between Category and Product

2) One-to-many — one Category has many Products; deletion of a Category is restricted if Products exist

3) One-to-one — each Category maps to exactly one Product

4) One-to-many with cascade delete — deleting a Category removes all its Products

✅ **Answer: 2) One-to-many — one Category has many Products; deletion of a Category is restricted if Products exist**

---

## 🔴 Hard Level

**Q11. What is the issue with the following repository and how should it be corrected?**
```csharp
public class StudentRepository
{
    private readonly ApplicationDbContext _context;

    public StudentRepository()
    {
        _context = new ApplicationDbContext(); // Direct instantiation
    }
}
```

1) Repositories should not use `DbContext` at all

2) Directly instantiating `ApplicationDbContext` bypasses DI — the repository is tightly coupled to a concrete class, making it untestable and unregistered in the DI container. The `DbContext` should be injected via the constructor.

3) `ApplicationDbContext` cannot be used in repository classes

4) The constructor must be async

✅ **Answer: 2) Directly instantiating `ApplicationDbContext` bypasses DI — the repository is tightly coupled to a concrete class, making it untestable and unregistered in the DI container. The `DbContext` should be injected via the constructor.**

---

**Q12. What does the following `StudentConfiguration` configure and why is it preferred?**
```csharp
public class StudentConfiguration : IEntityTypeConfiguration<Student>
{
    public void Configure(EntityTypeBuilder<Student> builder)
    {
        builder.ToTable("Students");
        builder.HasKey(s => s.Id);
        builder.Property(s => s.Email).IsRequired().HasMaxLength(100);
        builder.HasIndex(s => s.Email).IsUnique();
        builder.HasQueryFilter(s => !s.IsDeleted);
    }
}
```

1) It overrides the EF Core migration system and should not be used

2) It separates entity configuration into a dedicated class — keeping `OnModelCreating` clean, giving each entity its own focused configuration file, making large projects easier to navigate and maintain

3) It replaces the need for data annotations entirely and is mandatory in EF Core 9

4) It configures the entity only for design-time scaffolding, not for runtime queries

✅ **Answer: 2) It separates entity configuration into a dedicated class — keeping `OnModelCreating` clean, giving each entity its own focused configuration file, making large projects easier to navigate and maintain**

---

**Q13. What is the problem with the following code and what is the correct fix?**
```csharp
// Singleton service trying to use DbContext
public class ReportService
{
    private readonly ApplicationDbContext _db;

    public ReportService(ApplicationDbContext db)
    {
        _db = db; // DbContext injected into a Singleton ❌
    }
}
// Registered as:
builder.Services.AddSingleton<ReportService>();
```

1) `ReportService` should be registered as Transient to fix this

2) Injecting a Scoped `DbContext` into a Singleton causes a captive dependency — the DbContext lives for the app lifetime instead of per-request. Fix: inject `IServiceScopeFactory` and create a scope inside methods that need the DbContext.

3) `ApplicationDbContext` must be registered as Singleton to match `ReportService`

4) The constructor should accept `IDbContextFactory<ApplicationDbContext>` instead

✅ **Answer: 2) Injecting a Scoped `DbContext` into a Singleton causes a captive dependency — the DbContext lives for the app lifetime instead of per-request. Fix: inject `IServiceScopeFactory` and create a scope inside methods that need the DbContext.**

---

**Q14. What do the `Up()` and `Down()` methods in a migration file represent?**
```csharp
public partial class AddProductTable : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.CreateTable(name: "Products", ...);
    }

    protected override void Down(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.DropTable(name: "Products");
    }
}
```

1) `Up()` inserts seed data; `Down()` clears the data

2) `Up()` applies the migration (creates the table); `Down()` reverts it (drops the table) — enabling forward migration with `database update` and rollback with `database update <PreviousMigration>`

3) `Up()` runs at application startup; `Down()` runs at shutdown

4) Both methods are optional and have no effect on the database

✅ **Answer: 2) `Up()` applies the migration (creates the table); `Down()` reverts it (drops the table) — enabling forward migration with `database update` and rollback with `database update <PreviousMigration>`**

---

---

# 5. CODE-BASED MCQ – Question in Code + Options in Code

---

## 🟢 Easy Level

**Q1. Which option correctly defines a `DbContext` class with two `DbSet` properties?**

```csharp
// Goal: Create a DbContext for Product and Category entities
```

**1)**
```csharp
public class AppDbContext
{
    public List<Product> Products { get; set; }
    public List<Category> Categories { get; set; }
}
```

**2)**
```csharp
public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options)
        : base(options) { }

    public DbSet<Product> Products { get; set; }
    public DbSet<Category> Categories { get; set; }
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
    public IEnumerable<Product> Products { get; set; }
    public IEnumerable<Category> Categories { get; set; }
}
```

✅ **Answer: 2)**
```csharp
public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options)
        : base(options) { }  // Passes options to the base DbContext ✅

    public DbSet<Product> Products { get; set; }    // Maps to Products table
    public DbSet<Category> Categories { get; set; } // Maps to Categories table
}
// Must inherit DbContext, accept DbContextOptions, and use DbSet<T> (not List<T>)
```

---

**Q2. Which option correctly stores a connection string and registers the DbContext?**

```csharp
// Goal: MySQL connection string in appsettings.json + register in Program.cs
```

**1)**
```csharp
// appsettings.json
{ "ConnectionString": "Server=localhost;Database=SchoolDB;" }

// Program.cs
builder.Services.AddDbContext<AppDbContext>(o => o.UseMySql("hardcoded"));
```

**2)**
```csharp
// appsettings.json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=SchoolDB;User=root;Password=pass;"
  }
}

// Program.cs
var conn = builder.Configuration.GetConnectionString("DefaultConnection");
builder.Services.AddDbContext<AppDbContext>(o =>
    o.UseMySql(conn, ServerVersion.AutoDetect(conn)));
```

**3)**
```csharp
// appsettings.json
{ "DB": "localhost" }

// Program.cs
builder.Services.AddSingleton<AppDbContext>();
```

**4)**
```csharp
// No appsettings.json needed — hardcoded in DbContext
protected override void OnConfiguring(DbContextOptionsBuilder o)
    => o.UseMySql("Server=localhost;Password=admin;");
```

✅ **Answer: 2)**
```csharp
// appsettings.json: "ConnectionStrings" → "DefaultConnection" (standard key)
// GetConnectionString("DefaultConnection") reads it safely at runtime
// AddDbContext<> registers as Scoped automatically ✅
// ServerVersion.AutoDetect() detects MySQL version from the connection string
// No hardcoded credentials in source code ✅
```

---

**Q3. Which option correctly defines a one-to-many relationship between `Category` and `Product`?**

```csharp
// One Category → Many Products
```

**1)**
```csharp
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; }
    // No foreign key or navigation property
}
```

**2)**
```csharp
public class Category
{
    public int Id { get; set; }
    public string Name { get; set; }
    public ICollection<Product> Products { get; set; }  // One-to-many ✅
}

public class Product
{
    public int Id { get; set; }
    public string Name { get; set; }
    public int CategoryId { get; set; }     // Foreign key ✅
    public Category Category { get; set; }  // Navigation property ✅
}
```

**3)**
```csharp
public class Product
{
    public int Id { get; set; }
    public ICollection<Category> Categories { get; set; } // Many-to-many ❌
}
```

**4)**
```csharp
public class Category
{
    public int Id { get; set; }
    public int ProductId { get; set; }   // Foreign key on wrong side ❌
    public Product Product { get; set; }
}
```

✅ **Answer: 2)**
```csharp
// Category has ICollection<Product> → one category holds many products
// Product has int CategoryId (FK) + Category navigation property
// This is the standard one-to-many pattern in EF Core
// EF Core auto-detects the relationship from naming conventions ✅
```

---

**Q4. Which option correctly runs the full Code-First migration workflow?**

```csharp
// Goal: Create model, generate migration, apply to database
```

**1)**
```csharp
dotnet ef database update        // Skip migration generation ❌
dotnet ef migrations apply       // Not a valid command ❌
```

**2)**
```csharp
// Step 1: Install EF tools
dotnet tool install --global dotnet-ef

// Step 2: Create migration
dotnet ef migrations add InitialCreate

// Step 3: Apply to database
dotnet ef database update
```

**3)**
```csharp
dotnet ef scaffold               // This is for Database-First only ❌
dotnet ef database create        // Not standard command ❌
```

**4)**
```csharp
dotnet ef migrations generate    // Not a valid command ❌
dotnet ef push                   // Not a valid command ❌
```

✅ **Answer: 2)**
```csharp
// 1. dotnet tool install --global dotnet-ef  → installs CLI tools (one time)
// 2. dotnet ef migrations add InitialCreate  → generates migration file
// 3. dotnet ef database update               → applies migration to DB
// This is the complete, correct Code-First workflow ✅
```

---

**Q5. Which entity definition correctly uses `[NotMapped]` for a computed property?**

```csharp
// Age should be computed from DateOfBirth — not stored in DB
```

**1)**
```csharp
public class Student
{
    public DateTime DateOfBirth { get; set; }
    public int Age { get; set; }  // Will create an Age column ❌
}
```

**2)**
```csharp
public class Student
{
    public DateTime DateOfBirth { get; set; }

    [NotMapped]
    public int Age => DateTime.Now.Year - DateOfBirth.Year; // Computed ✅
}
```

**3)**
```csharp
public class Student
{
    [Required]
    public int Age { get; set; }  // Required column — not computed ❌
}
```

**4)**
```csharp
public class Student
{
    [Column("Age")]
    public int Age => DateTime.Now.Year; // Maps to DB column but formula is wrong ❌
}
```

✅ **Answer: 2)**
```csharp
[NotMapped]
public int Age => DateTime.Now.Year - DateOfBirth.Year;
// [NotMapped] tells EF Core: do NOT create a DB column for this property
// Age is computed at runtime from DateOfBirth — always up to date
// No storage cost, no sync issues between DB and computed value ✅
```

---

## 🟡 Medium Level

**Q6. Which configuration correctly implements the soft delete pattern with a global query filter?**

```csharp
// Goal: Mark records as deleted instead of removing them
// Auto-hide deleted records from all queries
```

**1) Wrong — hard delete only:**
```csharp
public class StudentConfiguration : IEntityTypeConfiguration<Student>
{
    public void Configure(EntityTypeBuilder<Student> builder)
    {
        builder.ToTable("Students");
        // No soft delete or query filter ❌
    }
}
```

**2) Correct — soft delete with query filter:**
```csharp
public abstract class BaseSoftDeleteEntity
{
    public bool IsDeleted { get; set; }
    public DateTime? DeletedAt { get; set; }
}

public class Student : BaseSoftDeleteEntity
{
    public int Id { get; set; }
    public string Name { get; set; }
}

public class StudentConfiguration : IEntityTypeConfiguration<Student>
{
    public void Configure(EntityTypeBuilder<Student> builder)
    {
        builder.ToTable("Students");
        builder.HasQueryFilter(s => !s.IsDeleted); // Auto-excludes deleted ✅
    }
}
```

**3) Wrong — filter in every query instead:**
```csharp
// In each repository method:
var students = _db.Students.Where(s => !s.IsDeleted).ToList();
// ❌ Repeated everywhere — easy to forget
```

**4) Wrong — deleting the property instead:**
```csharp
public void Delete(Student s)
{
    s.IsDeleted = null; // ❌ IsDeleted should be bool, not null
    _db.SaveChanges();
}
```

✅ **Answer: 2)**
```csharp
builder.HasQueryFilter(s => !s.IsDeleted);
// Applied once in configuration — works for ALL queries automatically
// To bypass: _db.Students.IgnoreQueryFilters().ToList()
// Deleted records stay in DB for audit/recovery but are invisible to normal queries ✅
```

---

**Q7. Which code correctly implements the generic repository pattern with DI?**

```csharp
// Goal: Build a reusable base repository and a specific StudentRepository
```

**1) Wrong — no interface, no DI:**
```csharp
public class StudentRepository
{
    private ApplicationDbContext _db = new ApplicationDbContext(); // ❌ Direct instantiation
    public Student Get(int id) => _db.Students.Find(id);
}
```

**2) Correct — interface + constructor injection:**
```csharp
public interface IStudentRepository
{
    Task<Student?> GetByIdAsync(int id);
    Task<Student> AddAsync(Student student);
}

public class StudentRepository : IStudentRepository
{
    private readonly AppDbContext _db;
    public StudentRepository(AppDbContext db) => _db = db; // ✅ DI

    public async Task<Student?> GetByIdAsync(int id)
        => await _db.Students.FindAsync(id);

    public async Task<Student> AddAsync(Student student)
    {
        _db.Students.Add(student);
        await _db.SaveChangesAsync();
        return student;
    }
}
// Register: builder.Services.AddScoped<IStudentRepository, StudentRepository>();
```

**3) Wrong — DbContext as static:**
```csharp
public class StudentRepository
{
    private static AppDbContext _db = new AppDbContext(); // ❌ Static — not thread safe
}
```

**4) Wrong — logic in DbContext:**
```csharp
public class AppDbContext : DbContext
{
    public Student GetStudent(int id) => Students.Find(id); // ❌ Logic inside DbContext
}
```

✅ **Answer: 2)**
```csharp
// Interface IStudentRepository → decouples callers from EF Core
// Constructor injection of AppDbContext → DI manages the lifetime
// Register as Scoped → one instance per request, same as DbContext
// Controllers/Services depend on the interface → easy to mock in unit tests ✅
```

---

**Q8. Which code correctly configures a many-to-many relationship between `Course` and `Instructor` using a junction table?**

```csharp
// Many Courses ↔ Many Instructors via CourseInstructor
```

**1) Wrong — no junction table:**
```csharp
public class Course
{
    public ICollection<Instructor> Instructors { get; set; } // ❌ Missing junction entity
}
```

**2) Correct — explicit junction table:**
```csharp
public class CourseInstructor
{
    public int CourseId { get; set; }
    public int InstructorId { get; set; }
    public bool IsPrimary { get; set; }

    public Course Course { get; set; }
    public Instructor Instructor { get; set; }
}

// In DbContext OnModelCreating:
modelBuilder.Entity<CourseInstructor>()
    .HasKey(ci => new { ci.CourseId, ci.InstructorId }); // Composite PK ✅

modelBuilder.Entity<CourseInstructor>()
    .HasOne(ci => ci.Course)
    .WithMany(c => c.CourseInstructors)
    .HasForeignKey(ci => ci.CourseId);

modelBuilder.Entity<CourseInstructor>()
    .HasOne(ci => ci.Instructor)
    .WithMany(i => i.CourseInstructors)
    .HasForeignKey(ci => ci.InstructorId);
```

**3) Wrong — FK on both sides:**
```csharp
public class Course { public int InstructorId { get; set; } } // ❌ One FK only allows one instructor
public class Instructor { public int CourseId { get; set; } } // ❌ One FK only
```

**4) Wrong — composite key as string:**
```csharp
modelBuilder.Entity<CourseInstructor>().HasKey("CourseId,InstructorId"); // ❌ String syntax is wrong
```

✅ **Answer: 2)**
```csharp
// Junction table CourseInstructor holds both FKs + extra data (IsPrimary)
// Composite key: HasKey(ci => new { ci.CourseId, ci.InstructorId })
// Two separate HasOne/WithMany configurations define each side ✅
// Extra properties (IsPrimary) are only possible with explicit junction entity
```

---

**Q9. Which code correctly applies migrations automatically on startup in development?**

```csharp
// Goal: Apply pending migrations when the app starts in Development environment
```

**1) Wrong — always applies in all environments:**
```csharp
var context = app.Services.GetRequiredService<AppDbContext>();
await context.Database.MigrateAsync(); // ❌ No environment check — runs in production too
```

**2) Correct — only in Development:**
```csharp
if (app.Environment.IsDevelopment())
{
    using var scope = app.Services.CreateScope();
    var context = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    await context.Database.MigrateAsync(); // ✅ Scoped correctly, dev only
}
```

**3) Wrong — getting DbContext without a scope:**
```csharp
var context = app.Services.GetService<AppDbContext>(); // ❌ Scoped service outside scope
await context.Database.MigrateAsync();
```

**4) Wrong — using EnsureCreated instead of MigrateAsync:**
```csharp
await context.Database.EnsureCreatedAsync(); // ❌ Does not apply migrations — bypasses migration history
```

✅ **Answer: 2)**
```csharp
if (app.Environment.IsDevelopment())            // Safe — only auto-migrates in dev
{
    using var scope = app.Services.CreateScope(); // Create proper scope for Scoped DbContext
    var context = scope.ServiceProvider
        .GetRequiredService<AppDbContext>();       // Resolve from scope
    await context.Database.MigrateAsync();        // Apply all pending migrations ✅
}
// MigrateAsync applies migrations AND records them in __EFMigrationsHistory
// EnsureCreated is different — it creates schema but ignores migration history
```

---

**Q10. Which code correctly demonstrates the `BaseAuditableEntity` pattern with automatic property tracking?**

```csharp
// Goal: Every entity tracks who created/modified it
```

**1) Wrong — manually setting audit fields in every service:**
```csharp
student.CreatedAt = DateTime.UtcNow;
student.CreatedBy = currentUser;
_db.Students.Add(student);
await _db.SaveChangesAsync(); // ❌ Repeated in every service method
```

**2) Correct — base class + override SaveChanges:**
```csharp
public abstract class BaseAuditableEntity
{
    public DateTime CreatedAt { get; set; }
    public string? CreatedBy { get; set; }
    public DateTime? UpdatedAt { get; set; }
    public string? UpdatedBy { get; set; }
}

public class AppDbContext : DbContext
{
    public override int SaveChanges()
    {
        foreach (var entry in ChangeTracker.Entries<BaseAuditableEntity>())
        {
            if (entry.State == EntityState.Added)
                entry.Entity.CreatedAt = DateTime.UtcNow;
            if (entry.State == EntityState.Modified)
                entry.Entity.UpdatedAt = DateTime.UtcNow;
        }
        return base.SaveChanges();
    }
}
```

**3) Wrong — separate audit table with manual inserts:**
```csharp
_db.AuditLogs.Add(new AuditLog { Table = "Students", Action = "INSERT" });
await _db.SaveChangesAsync(); // ❌ Must remember to log manually in every method
```

**4) Wrong — using static fields:**
```csharp
public class Student
{
    public static DateTime CreatedAt = DateTime.UtcNow; // ❌ Static — shared across all instances
}
```

✅ **Answer: 2)**
```csharp
// BaseAuditableEntity defines common audit fields — inherited by all entities
// Override SaveChanges → ChangeTracker detects Added/Modified states automatically
// Runs for EVERY save — no developer action needed in services or repositories
// CreatedAt set on Add, UpdatedAt set on Modify → correct, centralized audit logic ✅
```

---

## 🔴 Hard Level

**Q11. Which code correctly implements a full `IEntityTypeConfiguration<Student>` with all best practices?**

```csharp
// Goal: Table name, primary key, required fields, unique index, soft delete filter
```

**1) Wrong — all config inline in OnModelCreating:**
```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Student>().ToTable("Students");
    modelBuilder.Entity<Student>().HasKey(s => s.Id);
    modelBuilder.Entity<Student>().Property(s => s.Email).IsRequired();
    // ... grows to 200+ lines with multiple entities ❌
}
```

**2) Correct — separate configuration class:**
```csharp
public class StudentConfiguration : IEntityTypeConfiguration<Student>
{
    public void Configure(EntityTypeBuilder<Student> builder)
    {
        builder.ToTable("Students");
        builder.HasKey(s => s.Id);

        builder.Property(s => s.FirstName).IsRequired().HasMaxLength(50);
        builder.Property(s => s.Email).IsRequired().HasMaxLength(100);

        builder.HasIndex(s => s.Email)
            .IsUnique()
            .HasDatabaseName("IX_Students_Email");

        builder.HasQueryFilter(s => !s.IsDeleted); // Soft delete
    }
}

// In OnModelCreating:
modelBuilder.ApplyConfigurationsFromAssembly(Assembly.GetExecutingAssembly()); // ✅
```

**3) Wrong — configuration class not applied:**
```csharp
public class StudentConfiguration : IEntityTypeConfiguration<Student>
{
    public void Configure(EntityTypeBuilder<Student> builder) { ... }
}
// But OnModelCreating never calls ApplyConfigurationsFromAssembly ❌ — config is ignored
```

**4) Wrong — using data annotations only:**
```csharp
[Table("Students")]
[Index(nameof(Email), IsUnique = true)]
public class Student
{
    [Key] public int Id { get; set; }
    [Required][MaxLength(50)] public string FirstName { get; set; }
    // Cannot add HasQueryFilter via annotations ❌
}
```

✅ **Answer: 2)**
```csharp
// IEntityTypeConfiguration<T> separates config into its own file per entity
// ApplyConfigurationsFromAssembly scans the assembly and applies all configs automatically
// HasQueryFilter cannot be set via data annotations — Fluent API is required
// OnModelCreating stays clean: just one line to apply all configurations ✅
```

---

**Q12. Which implementation correctly uses Database-First scaffolding and then fixes the generated code for production use?**

```csharp
// Goal: Scaffold from MySQL, then make connection string safe
```

**1) Wrong — use generated code as-is:**
```csharp
// Generated OnConfiguring (unsafe — hardcoded credentials in source code):
protected override void OnConfiguring(DbContextOptionsBuilder options)
    => options.UseMySql("Server=localhost;Password=admin123;", ...); // ❌ Hardcoded
```

**2) Correct — scaffold then fix:**
```csharp
// Step 1: Scaffold
// dotnet ef dbcontext scaffold "Server=localhost;Database=SchoolDB;User=root;Password=pass;"
//   Pomelo.EntityFrameworkCore.MySql --output-dir Models --context-dir Data

// Step 2: Replace generated OnConfiguring with constructor injection:
public class SchoolDbContext : DbContext
{
    public SchoolDbContext(DbContextOptions<SchoolDbContext> options)
        : base(options) { }  // ✅ Accepts options from DI

    // Remove the generated OnConfiguring entirely

    public DbSet<Student> Students { get; set; }
    public DbSet<Course> Courses { get; set; }
}

// Step 3: Register in Program.cs
var conn = builder.Configuration.GetConnectionString("DefaultConnection");
builder.Services.AddDbContext<SchoolDbContext>(o =>
    o.UseMySql(conn, ServerVersion.AutoDetect(conn)));
```

**3) Wrong — keeping OnConfiguring AND registering in DI:**
```csharp
// Both OnConfiguring (hardcoded) AND AddDbContext (from appsettings) registered
// OnConfiguring overrides AddDbContext options — DI config is silently ignored ❌
```

**4) Wrong — using EnsureCreated after scaffolding:**
```csharp
context.Database.EnsureCreated(); // ❌ Creates tables but ignores migration history
// Use with Database-First only if you never plan to use migrations
```

✅ **Answer: 2)**
```csharp
// Scaffold generates code quickly from existing DB ✅
// Generated OnConfiguring must be removed — it hardcodes credentials ❌
// Replace with constructor accepting DbContextOptions → DI provides it ✅
// Register in Program.cs with GetConnectionString → reads from appsettings.json ✅
// This is the standard Database-First production setup
```

---

**Q13. Which code correctly demonstrates applying retry logic and command timeout when registering DbContext for production resilience?**

```csharp
// Goal: Auto-retry on transient DB failures, 30s command timeout
```

**1) Wrong — no resilience options:**
```csharp
builder.Services.AddDbContext<AppDbContext>(o =>
    o.UseSqlServer(conn)); // ❌ No retry, no timeout — fails on transient errors
```

**2) Correct — with retry and timeout:**
```csharp
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(conn, sqlOptions =>
    {
        sqlOptions.EnableRetryOnFailure(
            maxRetryCount: 3,
            maxRetryDelay: TimeSpan.FromSeconds(10),
            errorNumbersToAdd: null);       // Retry up to 3 times ✅
        sqlOptions.CommandTimeout(30);      // 30 second query timeout ✅
    }));
```

**3) Wrong — retry in the repository instead:**
```csharp
public async Task<Student?> GetByIdAsync(int id)
{
    for (int i = 0; i < 3; i++)
    {
        try { return await _db.Students.FindAsync(id); }
        catch { } // ❌ Retry in repository — not centralized, misses all other calls
    }
    return null;
}
```

**4) Wrong — infinite timeout:**
```csharp
sqlOptions.CommandTimeout(0); // ❌ 0 means no timeout — queries can run forever
```

✅ **Answer: 2)**
```csharp
// EnableRetryOnFailure handles transient errors (network blips, DB restarts)
// maxRetryCount: 3 → tries up to 3 more times before failing
// maxRetryDelay: 10s → waits up to 10 seconds between retries
// CommandTimeout(30) → any query taking >30s is cancelled → prevents hanging requests
// Configured once at registration → applies to all operations automatically ✅
```

---

**Q14. Which code correctly demonstrates overriding `SaveChangesAsync` to auto-set audit fields using Change Tracker?**

```csharp
// Goal: Automatically set CreatedAt on insert, UpdatedAt on update
```

**1) Wrong — sets both on every save:**
```csharp
public override async Task<int> SaveChangesAsync(CancellationToken ct = default)
{
    foreach (var entry in ChangeTracker.Entries<BaseAuditableEntity>())
    {
        entry.Entity.CreatedAt = DateTime.UtcNow;  // ❌ Overwrites CreatedAt on updates too
        entry.Entity.UpdatedAt = DateTime.UtcNow;
    }
    return await base.SaveChangesAsync(ct);
}
```

**2) Correct — checks EntityState:**
```csharp
public override async Task<int> SaveChangesAsync(CancellationToken ct = default)
{
    foreach (var entry in ChangeTracker.Entries<BaseAuditableEntity>())
    {
        if (entry.State == EntityState.Added)
        {
            entry.Entity.CreatedAt = DateTime.UtcNow;  // Only on insert ✅
        }
        if (entry.State == EntityState.Modified)
        {
            entry.Entity.UpdatedAt = DateTime.UtcNow; // Only on update ✅
        }
    }
    return await base.SaveChangesAsync(ct);
}
```

**3) Wrong — sets CreatedAt in every service manually:**
```csharp
student.CreatedAt = DateTime.UtcNow; // ❌ Set manually in each service — duplicated
await _db.SaveChangesAsync();
```

**4) Wrong — missing base call:**
```csharp
public override async Task<int> SaveChangesAsync(CancellationToken ct = default)
{
    foreach (var entry in ChangeTracker.Entries<BaseAuditableEntity>())
        entry.Entity.CreatedAt = DateTime.UtcNow;

    // ❌ Missing: return await base.SaveChangesAsync(ct);
    return 0; // Nothing is actually saved to the database
}
```

✅ **Answer: 2)**
```csharp
// EntityState.Added   → new record: set CreatedAt only
// EntityState.Modified → update: set UpdatedAt only, don't overwrite CreatedAt
// ChangeTracker.Entries<BaseAuditableEntity>() → processes only auditable entities
// base.SaveChangesAsync(ct) → must always be called to actually save ✅
// One override — all entities that inherit BaseAuditableEntity are tracked automatically
```

---

**Q15. Which code correctly demonstrates the complete Database-First scaffolding command for MySQL with separate output folders?**

```csharp
// Goal: Scaffold from MySQL school database
// Entity classes → Models/ folder
// DbContext → Data/ folder
```

**1) Wrong — missing output options:**
```csharp
dotnet ef dbcontext scaffold "Server=localhost;Database=SchoolDB;" Pomelo.EntityFrameworkCore.MySql
// ❌ All files dumped to root — no folder separation
```

**2) Correct — with all options:**
```csharp
dotnet ef dbcontext scaffold \
  "Server=localhost;Database=SchoolDB;User=root;Password=pass;" \
  Pomelo.EntityFrameworkCore.MySql \
  --output-dir Models \
  --context-dir Data \
  --context SchoolDbContext \
  --data-annotations \
  --force
```

**3) Wrong — SqlServer provider for MySQL:**
```csharp
dotnet ef dbcontext scaffold "Server=localhost;Database=SchoolDB;" \
  Microsoft.EntityFrameworkCore.SqlServer \  // ❌ Wrong provider for MySQL
  --output-dir Models
```

**4) Wrong — using migrations add instead:**
```csharp
dotnet ef migrations add ScaffoldSchool  // ❌ This is Code-First command, not Database-First
dotnet ef database update
```

✅ **Answer: 2)**
```csharp
// --output-dir Models    → entity classes go to Models/ ✅
// --context-dir Data     → DbContext goes to Data/ ✅
// --context SchoolDbContext → names the generated context class ✅
// --data-annotations     → uses [Required], [MaxLength] on generated entities ✅
// --force                → overwrites existing generated files if re-scaffolding ✅
// Pomelo.EntityFrameworkCore.MySql → correct provider for MySQL databases ✅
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

*Chapter: Working with Entity Framework Core | Pages: EF Core · DbContext and DbSet*
*Course: .NET Core Web API | Generated: May 2026*
