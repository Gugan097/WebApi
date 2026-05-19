# LINQ Overview – Question Bank
### Chapter: LINQ Overview | Pages: LINQ Basics · LINQ Architecture · LINQ Interfaces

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

**Q1. What is LINQ?**

**Answer:** LINQ (Language Integrated Query) is a feature in .NET that lets you query and manipulate data directly within C# or VB code. It provides a consistent, readable way to work with different types of data — like in-memory collections, databases, XML, or JSON — using the same syntax and logic.

---

**Q2. What does the acronym LINQ stand for?**

**Answer:** LINQ stands for **Language Integrated Query**. It is a feature introduced in .NET that integrates query capabilities directly into C# and VB.NET programming languages.

---

**Q3. What namespace must be included to use LINQ in C#?**

**Answer:** You must include `using System.Linq;` to access LINQ extension methods such as `Where`, `Select`, `OrderBy`, `GroupBy`, `Distinct`, `ToList`, and others.

---

**Q4. What is LINQ to Objects?**

**Answer:** LINQ to Objects is used for querying in-memory collections like lists, arrays, and any `IEnumerable<T>` collections. It works directly on data already loaded in memory without the need for a database connection or file I/O.

---

**Q5. What is the difference between Query Syntax and Method Syntax in LINQ?**

**Answer:** Query Syntax looks similar to SQL and is more readable for beginners (e.g., `from n in numbers where n > 5 select n`). Method Syntax uses lambda expressions and method chaining (e.g., `numbers.Where(n => n > 5)`). Both produce identical results.

---

**Q6. What is `IEnumerable<T>` in LINQ?**

**Answer:** `IEnumerable<T>` is an interface in `System.Collections.Generic` that represents a forward-only cursor of a collection. It is used for in-memory collections like lists and arrays. LINQ queries using `IEnumerable<T>` use deferred execution and run in C# memory.

---

## 🟡 Medium Level

**Q7. Explain Deferred Execution in LINQ with an example.**

**Answer:** Deferred Execution means a LINQ query is not executed when it is defined — it runs only when results are accessed or enumerated. Methods like `Where()`, `Select()`, and `OrderBy()` use deferred execution.

```csharp
var result = numbers.Where(n => n > 5); // Defined — NOT executed yet
foreach (var n in result)               // Executes HERE
    Console.WriteLine(n);
```

---

**Q8. Explain Immediate Execution in LINQ and when to use it.**

**Answer:** Immediate Execution runs the LINQ query right away and stores results in memory when a terminal method is called. Use it when you need a stable snapshot of data or plan to reuse results multiple times.

```csharp
var result = numbers.Where(n => n > 5).ToList(); // Executes immediately
```
Common immediate methods: `ToList()`, `ToArray()`, `Count()`, `First()`, `FirstOrDefault()`.

---

**Q9. What is LINQ to Entities and how does it differ from LINQ to Objects?**

**Answer:**
- **LINQ to Entities** (Entity Framework) translates LINQ queries into SQL and runs them on a relational database — server-side filtering.
- **LINQ to Objects** works on in-memory collections — client-side execution in C# memory.
- The key difference: LINQ to Entities filters at the database; LINQ to Objects filters after data is in memory.

---

**Q10. What are the four main layers of LINQ architecture?**

**Answer:**
1. **Language Layer** – C# or VB.NET providing query and method syntax.
2. **Standard Query Operators** – Core operators in `System.Linq` like `Where()`, `Select()`, `OrderBy()`.
3. **LINQ Providers** – Translate queries for specific data sources (LINQ to Objects, SQL, XML, etc.).
4. **Data Source** – The actual data: collections, databases, XML files, or custom sources.

---

**Q11. What is the difference between `IEnumerable<T>` and `IQueryable<T>`?**

**Answer:**
- `IEnumerable<T>` — in `System.Collections.Generic`, works with in-memory data, executes queries on the client side (C# memory).
- `IQueryable<T>` — in `System.Linq`, inherits from `IEnumerable<T>`, works with remote data sources, translates queries into SQL for server-side execution.
- `IQueryable<T>` gives better performance for large datasets because filtering happens at the database level.

---

**Q12. What problems existed before LINQ was introduced?**

**Answer:**
1. **Multiple query languages** — SQL for databases, XPath for XML, and foreach loops for collections — each requiring different syntax and skills.
2. **Verbose code** — Filtering and sorting required manual loops, temporary lists, and boilerplate code.
3. **No type safety** — SQL written as strings was not compiler-checked, causing runtime errors and SQL injection risks.

---

## 🔴 Hard Level

**Q13. What are Expression Trees in LINQ and why are they important?**

**Answer:**
- An Expression Tree stores code as a tree data structure — each node represents an operation — instead of compiling it to IL immediately.
- LINQ providers like EF use Expression Trees to convert C# LINQ queries into SQL by walking the tree and generating corresponding SQL statements.
- They also enable dynamic query building at runtime.

When you write `dbContext.Products.Where(p => p.Price > 100)`, the lambda is stored as an Expression Tree. EF finds the `>` operator, identifies `Price`, extracts `100`, and generates `WHERE Price > 100` in SQL.

---

**Q14. Explain the difference between `Func<T>` (Delegate) and `Expression<Func<T>>` (Expression Tree) in LINQ.**

**Answer:**
- `Func<T>` is a compiled delegate that executes immediately in C# memory — used in LINQ to Objects.
- `Expression<Func<T>>` stores the lambda as a tree structure (not compiled IL) so it can be analyzed and translated to SQL — used in LINQ to Entities.

```csharp
Func<int, bool> func = x => x > 5;                    // Executes in memory
Expression<Func<int, bool>> expr = x => x > 5;         // Stored as tree → SQL

var r1 = numbers.Where(x => x > 3);                    // LINQ to Objects (Func)
var r2 = dbContext.Orders.Where(x => x.Total > 100);   // LINQ to Entities (Expression)
```

---

**Q15. Describe the execution flow of a LINQ query from writing to results.**

**Answer:**
1. **Write Query** — Developer writes LINQ using query syntax or method syntax in C#.
2. **Translate Query** — Standard Query Operators interpret the query; lambdas become Expression Trees for database queries.
3. **Provider Execution** — For LINQ to Objects: delegates run in C# memory. For LINQ to Entities: EF translates the Expression Tree to SQL and sends it to the database.
4. **Get Results** — Deferred: results returned when enumerated. Immediate: results returned right away via `ToList()`, `Count()`, etc.

---

**Q16. What is `IAsyncEnumerable<T>` and when would you use it?**

**Answer:** `IAsyncEnumerable<T>` supports asynchronous streaming of data — yielding results one at a time without loading everything into memory. Use it for large file reads, streaming API responses, or any I/O-bound scenario where memory efficiency matters.

```csharp
public async IAsyncEnumerable<string> GetLinesAsync(string filePath)
{
    using var reader = new StreamReader(filePath);
    string line;
    while ((line = await reader.ReadLineAsync()) != null)
        yield return line;
}

await foreach (var line in GetLinesAsync("large-file.txt"))
    Console.WriteLine(line);
```

---

# 2. MCQ – Options Horizontal

---

## 🟢 Easy Level

**Q1. What does LINQ stand for?**

1) Language Integrated Query &nbsp;&nbsp;&nbsp; 2) Linear Integrated Query &nbsp;&nbsp;&nbsp; 3) Language Internal Query &nbsp;&nbsp;&nbsp; 4) Linked Integrated Query

✅ **Answer: 1) Language Integrated Query**

---

**Q2. Which namespace provides LINQ extension methods in C#?**

1) System.Collections &nbsp;&nbsp;&nbsp; 2) System.Linq &nbsp;&nbsp;&nbsp; 3) System.Data &nbsp;&nbsp;&nbsp; 4) System.Query

✅ **Answer: 2) System.Linq**

---

**Q3. Which LINQ type is used for querying in-memory collections?**

1) LINQ to SQL &nbsp;&nbsp;&nbsp; 2) LINQ to XML &nbsp;&nbsp;&nbsp; 3) LINQ to Objects &nbsp;&nbsp;&nbsp; 4) LINQ to Entities

✅ **Answer: 3) LINQ to Objects**

---

**Q4. Which method immediately executes a LINQ query and stores results in a list?**

1) Where() &nbsp;&nbsp;&nbsp; 2) Select() &nbsp;&nbsp;&nbsp; 3) ToList() &nbsp;&nbsp;&nbsp; 4) OrderBy()

✅ **Answer: 3) ToList()**

---

**Q5. Which interface is the foundation for all LINQ operations on in-memory collections?**

1) IQueryable\<T\> &nbsp;&nbsp;&nbsp; 2) ICollection\<T\> &nbsp;&nbsp;&nbsp; 3) IEnumerable\<T\> &nbsp;&nbsp;&nbsp; 4) IList\<T\>

✅ **Answer: 3) IEnumerable\<T\>**

---

**Q6. What is the LINQ query syntax similar to?**

1) Python &nbsp;&nbsp;&nbsp; 2) HTML &nbsp;&nbsp;&nbsp; 3) SQL &nbsp;&nbsp;&nbsp; 4) XML

✅ **Answer: 3) SQL**

---

**Q7. Which LINQ type is most commonly used with Entity Framework for database queries?**

1) LINQ to Objects &nbsp;&nbsp;&nbsp; 2) LINQ to XML &nbsp;&nbsp;&nbsp; 3) LINQ to Entities &nbsp;&nbsp;&nbsp; 4) LINQ to JSON

✅ **Answer: 3) LINQ to Entities**

---

## 🟡 Medium Level

**Q8. What type of execution does the `Where()` method use?**

1) Immediate Execution &nbsp;&nbsp;&nbsp; 2) Deferred Execution &nbsp;&nbsp;&nbsp; 3) Lazy Loading &nbsp;&nbsp;&nbsp; 4) Eager Loading

✅ **Answer: 2) Deferred Execution**

---

**Q9. Which interface inherits from `IEnumerable<T>` and is used for database queries?**

1) ICollection\<T\> &nbsp;&nbsp;&nbsp; 2) IList\<T\> &nbsp;&nbsp;&nbsp; 3) IQueryable\<T\> &nbsp;&nbsp;&nbsp; 4) IOrderedEnumerable\<T\>

✅ **Answer: 3) IQueryable\<T\>**

---

**Q10. Which LINQ layer translates LINQ queries into SQL or XML operations?**

1) Language Layer &nbsp;&nbsp;&nbsp; 2) Standard Query Operators &nbsp;&nbsp;&nbsp; 3) LINQ Providers &nbsp;&nbsp;&nbsp; 4) Data Source Layer

✅ **Answer: 3) LINQ Providers**

---

**Q11. What does an Expression Tree represent?**

1) A compiled delegate &nbsp;&nbsp;&nbsp; 2) A database schema &nbsp;&nbsp;&nbsp; 3) Code stored as a data structure &nbsp;&nbsp;&nbsp; 4) An XML document

✅ **Answer: 3) Code stored as a data structure**

---

**Q12. Which method returns `IOrderedEnumerable<T>` and enables `ThenBy()` chaining?**

1) Where() &nbsp;&nbsp;&nbsp; 2) GroupBy() &nbsp;&nbsp;&nbsp; 3) OrderBy() &nbsp;&nbsp;&nbsp; 4) Select()

✅ **Answer: 3) OrderBy()**

---

**Q13. Where does `IQueryable<T>` execute its filtering for database queries?**

1) In C# memory &nbsp;&nbsp;&nbsp; 2) On the database server &nbsp;&nbsp;&nbsp; 3) In the browser &nbsp;&nbsp;&nbsp; 4) In an XML file

✅ **Answer: 2) On the database server**

---

**Q14. Which LINQ provider allows querying of XML documents?**

1) LINQ to SQL &nbsp;&nbsp;&nbsp; 2) LINQ to JSON &nbsp;&nbsp;&nbsp; 3) LINQ to Objects &nbsp;&nbsp;&nbsp; 4) LINQ to XML

✅ **Answer: 4) LINQ to XML**

---

## 🔴 Hard Level

**Q15. What is the key difference between `Func<T>` and `Expression<Func<T>>` in LINQ?**

1) Func\<T\> is slower &nbsp;&nbsp;&nbsp; 2) Expression\<Func\<T\>\> stores code as data for translation; Func\<T\> executes immediately &nbsp;&nbsp;&nbsp; 3) They are identical &nbsp;&nbsp;&nbsp; 4) Expression\<Func\<T\>\> only works with XML

✅ **Answer: 2) Expression\<Func\<T\>\> stores code as data for translation; Func\<T\> executes immediately**

---

**Q16. Which of the following pulls all records into memory before filtering — causing a performance issue?**

1) `dbContext.Products.Where(p => p.Price > 100).ToList()` &nbsp;&nbsp;&nbsp; 2) `dbContext.Products.ToList().Where(p => p.Price > 100)` &nbsp;&nbsp;&nbsp; 3) `dbContext.Products.Select(p => p.Price)` &nbsp;&nbsp;&nbsp; 4) `dbContext.Products.OrderBy(p => p.Name)`

✅ **Answer: 2) `dbContext.Products.ToList().Where(p => p.Price > 100)`**

---

**Q17. Which interface is returned by `OrderBy()` on an `IQueryable<T>` source that allows `ThenBy()` chaining for database queries?**

1) IEnumerable\<T\> &nbsp;&nbsp;&nbsp; 2) IOrderedEnumerable\<T\> &nbsp;&nbsp;&nbsp; 3) IOrderedQueryable\<T\> &nbsp;&nbsp;&nbsp; 4) IQueryable\<T\>

✅ **Answer: 3) IOrderedQueryable\<T\>**

---

**Q18. Which LINQ execution model reflects the most recent state of data at the time of enumeration?**

1) Immediate Execution &nbsp;&nbsp;&nbsp; 2) Deferred Execution &nbsp;&nbsp;&nbsp; 3) Snapshot Execution &nbsp;&nbsp;&nbsp; 4) Eager Execution

✅ **Answer: 2) Deferred Execution**

---

# 3. MCQ – Options Vertical

---

## 🟢 Easy Level

**Q1. Which keyword is used to filter data in LINQ query syntax?**

1. select
2. from
3. where
4. orderby

✅ **Answer: 3) where**

---

**Q2. What is the purpose of the `Select` operator in LINQ?**

1. To delete records
2. To project/transform data from a collection
3. To sort data in ascending order
4. To count the number of elements

✅ **Answer: 2) To project/transform data from a collection**

---

**Q3. Which of the following is a valid LINQ query syntax in C#?**

1. `query(x in numbers).where(x > 5)`
2. `select x from numbers where x > 5`
3. `from x in numbers where x > 5 select x`
4. `numbers.query(x => x > 5)`

✅ **Answer: 3) `from x in numbers where x > 5 select x`**

---

**Q4. Which LINQ method is used to sort a collection in ascending order?**

1. SortBy()
2. Ascending()
3. OrderBy()
4. Arrange()

✅ **Answer: 3) OrderBy()**

---

**Q5. What data structure does LINQ to XML use to load XML files?**

1. XmlDocument
2. XDocument
3. XmlReader
4. DataSet

✅ **Answer: 2) XDocument**

---

**Q6. Which of the following is a deferred execution method in LINQ?**

1. Count()
2. ToArray()
3. First()
4. Where()

✅ **Answer: 4) Where()**

---

## 🟡 Medium Level

**Q7. Which interface is defined in `System.Linq` and enables database query translation?**

1. IEnumerable\<T\>
2. ICollection\<T\>
3. IQueryable\<T\>
4. IList\<T\>

✅ **Answer: 3) IQueryable\<T\>**

---

**Q8. What is the result type of calling `OrderBy()` on an `IEnumerable<T>` source?**

1. IEnumerable\<T\>
2. IOrderedEnumerable\<T\>
3. IQueryable\<T\>
4. IList\<T\>

✅ **Answer: 2) IOrderedEnumerable\<T\>**

---

**Q9. What makes LINQ strongly typed compared to raw SQL strings?**

1. LINQ uses XML internally
2. LINQ queries are checked by the compiler at compile time
3. LINQ runs only on .NET 5+
4. LINQ uses reflection at runtime

✅ **Answer: 2) LINQ queries are checked by the compiler at compile time**

---

**Q10. Which of the following LINQ providers is now considered legacy and largely replaced by Entity Framework?**

1. LINQ to Objects
2. LINQ to XML
3. LINQ to SQL
4. LINQ to JSON

✅ **Answer: 3) LINQ to SQL**

---

**Q11. Which LINQ interface supports non-blocking asynchronous iteration over data?**

1. IEnumerable\<T\>
2. IQueryable\<T\>
3. IAsyncEnumerable\<T\>
4. IOrderedEnumerable\<T\>

✅ **Answer: 3) IAsyncEnumerable\<T\>**

---

**Q12. What advantage does `IQueryable<T>` provide over `IEnumerable<T>` for large datasets?**

1. It uses less RAM because it stores data in XML
2. It filters data on the server before sending to the application
3. It supports Unicode characters automatically
4. It automatically caches results in memory

✅ **Answer: 2) It filters data on the server before sending to the application**

---

## 🔴 Hard Level

**Q13. When Entity Framework translates a LINQ `Where()` clause to SQL, what internal mechanism does it use?**

1. Reflection
2. Delegates (Func\<T\>)
3. Expression Trees (Expression\<Func\<T\>\>)
4. Dynamic proxy

✅ **Answer: 3) Expression Trees (Expression\<Func\<T\>\>)**

---

**Q14. What happens when you call a custom C# method inside a LINQ to Entities `Where()` clause?**

1. It works perfectly and executes on the server
2. It gets converted to a stored procedure automatically
3. Entity Framework may throw a runtime exception because it cannot translate the custom method to SQL
4. It executes in-memory before sending the query to the server

✅ **Answer: 3) Entity Framework may throw a runtime exception because it cannot translate the custom method to SQL**

---

**Q15. Which of the following correctly describes the `IQueryable<T>` interface definition?**

1. It inherits only from ICollection\<T\>
2. It is completely independent of IEnumerable\<T\>
3. It inherits from IEnumerable\<T\> and adds expression tree capabilities
4. It inherits from IList\<T\> only

✅ **Answer: 3) It inherits from IEnumerable\<T\> and adds expression tree capabilities**

---

**Q16. In the LINQ architecture, which component converts a LINQ query expression into SQL statements for a relational database?**

1. Language Layer (C#)
2. Standard Query Operators (System.Linq)
3. LINQ Provider (e.g., Entity Framework)
4. Data Source (Database)

✅ **Answer: 3) LINQ Provider (e.g., Entity Framework)**

---

# 4. Code-Based MCQ (Code Question, Text Options)

---

## 🟢 Easy Level

**Q1. What will the following LINQ query return?**
```csharp
List<int> numbers = new List<int> { 1, 2, 3, 4, 5, 6 };
var result = numbers.Where(n => n % 2 == 0);
```

1. All numbers in the list
2. Only odd numbers: 1, 3, 5
3. Only even numbers: 2, 4, 6
4. Nothing — the query has a syntax error

✅ **Answer: 3) Only even numbers: 2, 4, 6**

---

**Q2. What does the following code demonstrate?**
```csharp
var result = numbers.Where(n => n > 5); // Line A
foreach (var n in result)               // Line B
    Console.WriteLine(n);
```

1. Immediate Execution — the query runs at Line A
2. Deferred Execution — the query runs at Line B
3. The query never executes
4. The query runs twice — once at Line A and once at Line B

✅ **Answer: 2) Deferred Execution — the query runs at Line B**

---

**Q3. What does this LINQ query syntax produce?**
```csharp
var result = from s in students
             where s.Marks > 80
             select s;
```

1. Students with marks less than 80
2. All students sorted by marks
3. Students with marks greater than 80
4. Count of students with marks above 80

✅ **Answer: 3) Students with marks greater than 80**

---

**Q4. Which execution type does the following code use?**
```csharp
var result = numbers.Where(n => n > 5).ToList();
```

1. Deferred Execution
2. Lazy Loading
3. Immediate Execution
4. Asynchronous Execution

✅ **Answer: 3) Immediate Execution**

---

**Q5. What is the output type of the following LINQ expression?**
```csharp
IEnumerable<int> numbers = new[] { 1, 2, 3, 4, 5 };
var evenNumbers = numbers.Where(n => n % 2 == 0);
```

1. List\<int\>
2. int[]
3. IEnumerable\<int\>
4. IQueryable\<int\>

✅ **Answer: 3) IEnumerable\<int\>**

---

## 🟡 Medium Level

**Q6. What is wrong with the following approach when working with a large database table?**
```csharp
var result = dbContext.Products.ToList().Where(p => p.Price > 100);
```

1. `ToList()` is not a valid method in Entity Framework
2. `Where()` cannot be used after `ToList()`
3. `ToList()` brings all records into memory before filtering — causing performance issues for large tables
4. The query will return no results

✅ **Answer: 3) `ToList()` brings all records into memory before filtering — causing performance issues for large tables**

---

**Q7. What SQL does Entity Framework generate from the following LINQ query?**
```csharp
IQueryable<Product> products = dbContext.Products.Where(p => p.Price > 100);
```

1. `SELECT * FROM Products`
2. `SELECT * FROM Products WHERE Price > 100`
3. `DELETE FROM Products WHERE Price > 100`
4. `UPDATE Products SET Price = 100`

✅ **Answer: 2) `SELECT * FROM Products WHERE Price > 100`**

---

**Q8. What does the following code demonstrate?**
```csharp
var sorted = employees
    .OrderBy(e => e.Department)
    .ThenBy(e => e.LastName)
    .ThenByDescending(e => e.Salary);
```

1. Filtering employees by department
2. Multi-level sorting — primary by Department, then by LastName, then by Salary descending
3. Grouping employees by department
4. Selecting only Department, LastName, and Salary fields

✅ **Answer: 2) Multi-level sorting — primary by Department, then by LastName, then by Salary descending**

---

**Q9. What interface does the following query return, and what additional method does it enable?**
```csharp
var sorted = employees.OrderBy(e => e.Department);
```

1. `IEnumerable<T>` — enables `Where()`
2. `IOrderedEnumerable<T>` — enables `ThenBy()` and `ThenByDescending()`
3. `IQueryable<T>` — enables SQL translation
4. `IList<T>` — enables index access

✅ **Answer: 2) `IOrderedEnumerable<T>` — enables `ThenBy()` and `ThenByDescending()`**

---

**Q10. What is the difference between the two approaches below?**
```csharp
// Approach A
Func<int, bool> func = x => x > 5;

// Approach B
Expression<Func<int, bool>> expr = x => x > 5;
```

1. Approach A stores the expression as a tree; Approach B executes immediately
2. Both are identical in behaviour
3. Approach A executes immediately in memory; Approach B stores the code as a tree for analysis and SQL translation
4. Approach B only works with integers

✅ **Answer: 3) Approach A executes immediately in memory; Approach B stores the code as a tree for analysis and SQL translation**

---

## 🔴 Hard Level

**Q11. Which of the following queries will execute efficiently on the database server and which will not?**
```csharp
// Query 1
var q1 = dbContext.Users.Where(u => u.Age > 18);

// Query 2
var q2 = dbContext.Users.Where(u => MyCustomMethod(u.Name));
```

1. Both execute efficiently on the server
2. Query 1 executes on the server; Query 2 may fail because EF cannot translate `MyCustomMethod` to SQL
3. Query 2 executes efficiently; Query 1 will fail
4. Both will fail at runtime

✅ **Answer: 2) Query 1 executes on the server; Query 2 may fail because EF cannot translate `MyCustomMethod` to SQL**

---

**Q12. What SQL does Entity Framework generate from the following LINQ query?**
```csharp
var activeUsers = dbContext.Users
    .Where(u => u.IsActive == true && u.LoginCount > 5)
    .ToList();
```

1. `SELECT * FROM Users WHERE IsActive = 1 OR LoginCount > 5`
2. `SELECT * FROM Users WHERE LoginCount > 5`
3. `SELECT * FROM Users WHERE IsActive = 1 AND LoginCount > 5`
4. `SELECT IsActive, LoginCount FROM Users`

✅ **Answer: 3) `SELECT * FROM Users WHERE IsActive = 1 AND LoginCount > 5`**

---

**Q13. What does the following comment-annotated code demonstrate about LINQ architecture?**
```csharp
var expensive = dbContext.Products
    .Where(p => p.Price > 100)
    .OrderBy(p => p.Name);

// Internally:
// p => p.Price > 100 becomes an Expression Tree
// EF walks the tree: finds ">", identifies "Price", extracts 100
// Generates SQL: WHERE Price > 100 ORDER BY Name
```

1. Immediate Execution with Func delegates
2. LINQ to Objects processing in C# memory
3. Expression Trees enabling LINQ providers to translate C# code into SQL
4. LINQ to XML document processing

✅ **Answer: 3) Expression Trees enabling LINQ providers to translate C# code into SQL**

---

**Q14. In the following async code, what is the benefit of using `IAsyncEnumerable<T>`?**
```csharp
public async IAsyncEnumerable<string> GetLinesAsync(string filePath)
{
    using var reader = new StreamReader(filePath);
    string line;
    while ((line = await reader.ReadLineAsync()) != null)
        yield return line;
}

await foreach (var line in GetLinesAsync("large-file.txt"))
    Console.WriteLine(line);
```

1. It loads the entire file into memory before processing
2. It processes each line synchronously one by one
3. It streams data non-blocking — each line is yielded and processed as it's read without loading the whole file into memory
4. It converts the file to XML before reading

✅ **Answer: 3) It streams data non-blocking — each line is yielded and processed as it's read without loading the whole file into memory**

---

# 5. Code-Based MCQ (Code Question + Code Options)

---

## 🟢 Easy Level

**Q1. What will `result` contain after this code runs?**
```csharp
List<int> numbers = new List<int> { 1, 2, 3, 4, 5, 6 };
var result = numbers.Where(n => n % 2 == 0).ToList();
```

**1)**
```csharp
result = { 1, 3, 5 }
```

**2)** ✅
```csharp
result = { 2, 4, 6 }
```

**3)**
```csharp
result = { 1, 2, 3, 4, 5, 6 }
```

**4)**
```csharp
result = { }  // empty list
```

✅ **Answer: 2)**
```csharp
// n % 2 == 0 keeps only even numbers
result = { 2, 4, 6 }
```

---

**Q2. Which option correctly selects only names from a list of students?**
```csharp
List<Student> students = new List<Student>
{
    new Student { Name = "Alice", Marks = 90 },
    new Student { Name = "Bob",   Marks = 60 }
};
// Goal: Select only the Name property
```

**1)**
```csharp
var names = students.Where(s => s.Name);
```

**2)**
```csharp
var names = students.Filter(s => s.Name);
```

**3)** ✅
```csharp
var names = students.Select(s => s.Name);
```

**4)**
```csharp
var names = students.Pick(s => s.Name);
```

✅ **Answer: 3)**
```csharp
var names = students.Select(s => s.Name);
// Select() projects/transforms — returns: { "Alice", "Bob" }
```

---

**Q3. Which is the correct LINQ query syntax to get numbers greater than 5?**
```csharp
List<int> numbers = new List<int> { 1, 3, 5, 7, 9, 11 };
// Goal: Filter numbers greater than 5 using query syntax
```

**1)**
```csharp
var result = select n from numbers where n > 5;
```

**2)** ✅
```csharp
var result = from n in numbers
             where n > 5
             select n;
```

**3)**
```csharp
var result = numbers.query(n > 5);
```

**4)**
```csharp
var result = from numbers select n where n > 5;
```

✅ **Answer: 2)**
```csharp
var result = from n in numbers
             where n > 5
             select n;
// Returns: { 7, 9, 11 }
```

---

**Q4. Which code correctly uses immediate execution to store LINQ results?**
```csharp
List<int> numbers = new List<int> { 10, 20, 30, 40, 50 };
// Goal: Execute the query immediately and store results
```

**1)**
```csharp
var result = numbers.Where(n => n > 20);
```

**2)**
```csharp
var result = numbers.Where(n => n > 20).Select(n => n);
```

**3)** ✅
```csharp
var result = numbers.Where(n => n > 20).ToList();
```

**4)**
```csharp
var result = numbers.OrderBy(n => n);
```

✅ **Answer: 3)**
```csharp
var result = numbers.Where(n => n > 20).ToList();
// ToList() triggers immediate execution — result stored in memory: { 30, 40, 50 }
```

---

**Q5. Which option correctly declares a deferred LINQ query that is NOT yet executed?**
```csharp
List<int> data = new List<int> { 5, 10, 15, 20, 25 };
// Goal: Define the query without executing it
```

**1)**
```csharp
var result = data.Where(n => n > 10).ToList();
```

**2)**
```csharp
var result = data.Where(n => n > 10).ToArray();
```

**3)**
```csharp
int result = data.Count(n => n > 10);
```

**4)** ✅
```csharp
IEnumerable<int> result = data.Where(n => n > 10);
```

✅ **Answer: 4)**
```csharp
IEnumerable<int> result = data.Where(n => n > 10);
// Deferred — query is defined but NOT executed yet
// Executes only when enumerated (e.g., in a foreach loop)
```

---

## 🟡 Medium Level

**Q6. Which code correctly filters and sorts employees from a database using server-side execution?**
```csharp
// Goal: Filter employees with Salary > 50000
// Sort by Salary ascending
// Execute filtering on DATABASE SERVER (not in memory)
```

**1)**
```csharp
var result = dbContext.Employees
                .ToList()
                .Where(e => e.Salary > 50000)
                .OrderBy(e => e.Salary);
```

**2)** ✅
```csharp
var result = dbContext.Employees
                .Where(e => e.Salary > 50000)
                .OrderBy(e => e.Salary);
```

**3)**
```csharp
var result = dbContext.Employees
                .OrderBy(e => e.Salary)
                .ToList()
                .Where(e => e.Salary > 50000);
```

**4)**
```csharp
var result = dbContext.Employees
                .Select(e => e.Salary > 50000);
```

✅ **Answer: 2)**
```csharp
var result = dbContext.Employees
                .Where(e => e.Salary > 50000)
                .OrderBy(e => e.Salary);
// Generated SQL: SELECT * FROM Employees WHERE Salary > 50000 ORDER BY Salary ASC
// Filtering happens on DB server — no unnecessary data loaded into memory
```

---

**Q7. Which code correctly uses `IQueryable<T>` for server-side database filtering?**
```csharp
// Goal: Query products with Price > 100 — filtering on the database server
```

**1)**
```csharp
IEnumerable<Product> result = dbContext.Products
                                  .ToList()
                                  .Where(p => p.Price > 100);
```

**2)**
```csharp
List<Product> result = dbContext.Products
                           .Where(p => p.Price > 100)
                           .ToList();
```

**3)** ✅
```csharp
IQueryable<Product> result = dbContext.Products
                                 .Where(p => p.Price > 100);
```

**4)**
```csharp
var result = from p in dbContext.Products.ToList()
             where p.Price > 100
             select p;
```

✅ **Answer: 3)**
```csharp
IQueryable<Product> result = dbContext.Products
                                 .Where(p => p.Price > 100);
// IQueryable — query is NOT executed yet
// When enumerated: SQL generated as WHERE Price > 100 on the server
```

---

**Q8. What SQL will Entity Framework generate from this LINQ query?**
```csharp
var activeUsers = dbContext.Users
                      .Where(u => u.IsActive == true && u.Age > 18)
                      .OrderBy(u => u.Name)
                      .ToList();
```

**1)**
```sql
SELECT * FROM Users WHERE IsActive = 1 OR Age > 18 ORDER BY Name
```

**2)**
```sql
SELECT * FROM Users ORDER BY Name
```

**3)** ✅
```sql
SELECT * FROM Users WHERE IsActive = 1 AND Age > 18 ORDER BY Name ASC
```

**4)**
```sql
SELECT Name FROM Users WHERE Age > 18
```

✅ **Answer: 3)**
```sql
SELECT * FROM Users WHERE IsActive = 1 AND Age > 18 ORDER BY Name ASC
-- && becomes AND in SQL
-- true becomes 1 in SQL
-- OrderBy(u.Name) becomes ORDER BY Name ASC
```

---

**Q9. Which code correctly chains multi-level sorting using `ThenBy()`?**
```csharp
// Goal: Sort by Department ASC, then by Salary DESC
```

**1)**
```csharp
var sorted = employees
                .OrderBy(e => e.Department)
                .OrderByDescending(e => e.Salary);
```

**2)**
```csharp
var sorted = employees
                .Sort(e => e.Department)
                .ThenByDescending(e => e.Salary);
```

**3)** ✅
```csharp
var sorted = employees
                .OrderBy(e => e.Department)
                .ThenByDescending(e => e.Salary);
```

**4)**
```csharp
var sorted = employees
                .GroupBy(e => e.Department)
                .ThenByDescending(e => e.Salary);
```

✅ **Answer: 3)**
```csharp
var sorted = employees
                .OrderBy(e => e.Department)       // Primary sort: Department A→Z
                .ThenByDescending(e => e.Salary); // Secondary sort: Salary high→low
// Option 1 is WRONG — two OrderBy() calls resets sorting; use ThenBy() to chain
```

---

**Q10. Which option correctly declares an Expression Tree (not a delegate)?**
```csharp
// Goal: Store the condition "x > 5" as an expression tree
// so it can be translated to SQL by Entity Framework
```

**1)**
```csharp
Func<int, bool> condition = x => x > 5;
```

**2)**
```csharp
Action<int> condition = x => x > 5;
```

**3)** ✅
```csharp
Expression<Func<int, bool>> condition = x => x > 5;
```

**4)**
```csharp
Predicate<int> condition = x => x > 5;
```

✅ **Answer: 3)**
```csharp
Expression<Func<int, bool>> condition = x => x > 5;
// Stored as a tree — NOT compiled to IL
// EF can walk this tree and generate SQL: WHERE x > 5
// Func<int,bool> (Option 1) compiles immediately — runs in C# memory only
```

---

## 🔴 Hard Level

**Q11. Which option shows the CORRECT approach vs the WRONG approach when filtering from a large database table?**
```csharp
// Products table has 1 million rows
// Goal: Get only products where Price > 500
```

**1) ❌ Bad — loads all 1M rows into memory first:**
```csharp
var result = dbContext.Products
                .ToList()
                .Where(p => p.Price > 500);
```

**2) ✅ Good — filters on the database server:**
```csharp
var result = dbContext.Products
                .Where(p => p.Price > 500)
                .ToList();
```

**3) ❌ Also bad — same problem as option 1:**
```csharp
var result = dbContext.Products
                .AsEnumerable()
                .Where(p => p.Price > 500);
```

**4) ✅ Also good — deferred server-side filtering:**
```csharp
IQueryable<Product> result = dbContext.Products
                                 .Where(p => p.Price > 500);
```

✅ **Answer: 2) and 4) are correct**
```csharp
// CORRECT — always filter BEFORE calling ToList() or AsEnumerable()
var result = dbContext.Products
                .Where(p => p.Price > 500)  // SQL: WHERE Price > 500 on DB server
                .ToList();                   // Only matching rows loaded into memory
// Options 1 and 3 pull ALL 1,000,000 rows into C# memory before filtering — very slow
```

---

**Q12. Which LINQ code will throw a runtime exception in Entity Framework and why?**
```csharp
public static bool IsEligible(string name) => name.StartsWith("A");
```

**1)**
```csharp
var result = dbContext.Users
                .Where(u => u.Name.StartsWith("A"))
                .ToList();
```

**2)** ✅ (throws exception)
```csharp
var result = dbContext.Users
                .Where(u => IsEligible(u.Name))
                .ToList();
```

**3)**
```csharp
var result = dbContext.Users
                .Where(u => u.Age > 18 && u.IsActive)
                .ToList();
```

**4)**
```csharp
var result = dbContext.Users
                .OrderBy(u => u.Name)
                .Where(u => u.IsActive)
                .ToList();
```

✅ **Answer: 2) throws a runtime exception**
```csharp
// Option 2 FAILS — EF cannot translate a custom C# method to SQL
var result = dbContext.Users
                .Where(u => IsEligible(u.Name))  // ❌ EF has no SQL equivalent for IsEligible()
                .ToList();

// Option 1 WORKS — EF knows how to translate .StartsWith() to SQL LIKE
var result = dbContext.Users
                .Where(u => u.Name.StartsWith("A"))  // ✅ SQL: WHERE Name LIKE 'A%'
                .ToList();
```

---

**Q13. Which code correctly builds a dynamic LINQ filter using an Expression Tree for server-side execution?**
```csharp
// Goal: Filter Products where Price > dynamicValue at runtime
decimal dynamicValue = 100;
```

**1)**
```csharp
string query = "SELECT * FROM Products WHERE Price > " + dynamicValue;
// Raw SQL — no type safety, SQL injection risk
```

**2)**
```csharp
var result = dbContext.Products
                .Where("Price > @0", dynamicValue);
// Dynamic LINQ string — requires an external library
```

**3)** ✅
```csharp
Expression<Func<Product, bool>> filter = p => p.Price > dynamicValue;
var result = dbContext.Products.Where(filter).ToList();
```

**4)**
```csharp
Func<Product, bool> filter = p => p.Price > dynamicValue;
var result = dbContext.Products.Where(filter).ToList();
```

✅ **Answer: 3)**
```csharp
Expression<Func<Product, bool>> filter = p => p.Price > dynamicValue;
var result = dbContext.Products.Where(filter).ToList();
// EF generates parameterized SQL: SELECT * FROM Products WHERE Price > @p0  (@p0 = 100)
// ✅ Type-safe, no SQL injection, server-side execution
// Option 4 uses Func — forces all rows into C# memory before filtering (in-memory, not SQL)
```

---

**Q14. Which code correctly uses `IAsyncEnumerable<T>` for streaming large data without loading everything into memory?**
```csharp
// Goal: Process records from a large file asynchronously
// WITHOUT loading all records into memory at once
```

**1)**
```csharp
public async Task<List<string>> GetAllLinesAsync(string path)
{
    var lines = await File.ReadAllLinesAsync(path);
    return lines.ToList();
}
// ❌ Loads ALL lines into memory at once
```

**2)**
```csharp
public IEnumerable<string> GetLines(string path)
{
    foreach (var line in File.ReadLines(path))
        yield return line;
}
// ❌ Synchronous — blocks the thread during file I/O
```

**3)** ✅
```csharp
public async IAsyncEnumerable<string> StreamLinesAsync(string path)
{
    using var reader = new StreamReader(path);
    string line;
    while ((line = await reader.ReadLineAsync()) != null)
        yield return line;
}

await foreach (var line in StreamLinesAsync("data.txt"))
    Console.WriteLine(line);
```

**4)**
```csharp
public async Task ProcessAsync(string path)
{
    var content = await File.ReadAllTextAsync(path);
    foreach (var line in content.Split('\n'))
        Console.WriteLine(line);
}
// ❌ Still loads entire file content into memory as one string
```

✅ **Answer: 3)**
```csharp
public async IAsyncEnumerable<string> StreamLinesAsync(string path)
{
    using var reader = new StreamReader(path);
    string line;
    while ((line = await reader.ReadLineAsync()) != null)
        yield return line;
}
// ✅ Each line yielded one at a time — never all in memory simultaneously
// ✅ Non-blocking async I/O — thread is free during each ReadLineAsync() call
// ✅ Memory efficient for files with millions of lines
```

---

**Q15. Which code correctly demonstrates the difference between `IEnumerable<T>` (client-side) and `IQueryable<T>` (server-side) filtering?**
```csharp
// Goal: Filter Orders with Total > 1000 and Status == "Completed"
// Using the most efficient server-side approach
```

**1)**
```csharp
IEnumerable<Order> orders = dbContext.Orders;
var result = orders.Where(o => o.Total > 1000 && o.Status == "Completed");
// ⚠️ ALL orders loaded into C# memory first, THEN filtered in memory
```

**2)** ✅
```csharp
IQueryable<Order> orders = dbContext.Orders;
var result = orders
                .Where(o => o.Total > 1000 && o.Status == "Completed")
                .ToList();
```

**3)**
```csharp
List<Order> orders = dbContext.Orders.ToList();
var result = orders.Where(o => o.Total > 1000);
// ⚠️ ALL orders loaded first — same problem as option 1
```

**4)**
```csharp
var result = dbContext.Orders
                .AsEnumerable()
                .Where(o => o.Total > 1000 && o.Status == "Completed");
// ⚠️ AsEnumerable() forces all rows into memory before filtering
```

✅ **Answer: 2)**
```csharp
IQueryable<Order> orders = dbContext.Orders;
var result = orders
                .Where(o => o.Total > 1000 && o.Status == "Completed")
                .ToList();
// Generated SQL:
// SELECT * FROM Orders WHERE Total > 1000 AND Status = 'Completed'
// ✅ Database does the filtering — only matching rows sent to C# memory
// ✅ Best performance for large Order tables
```

---

*Chapter: LINQ Overview | Pages: LINQ Basics · LINQ Architecture · LINQ Interfaces*
*Course: ORM (.NET) | Generated: May 2026*
