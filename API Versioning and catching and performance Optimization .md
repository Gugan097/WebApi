# .NET Core Web API – Question Bank
### Chapter: API Versioning, Caching & Performance Optimization | Pages: API Versioning · Caching and Performance

---

# 1. DESCRIPTIVE TYPE (with Answers)

---

## 🟢 Easy Level

**Q1. What is API Versioning and why is it needed?**
**Answer:** API Versioning is the practice of maintaining multiple versions of an API simultaneously so that existing clients continue to work while new clients can use updated features. It is needed because APIs evolve over time — new fields are added, endpoint behavior changes, or old features are removed. Without versioning, any change to the API would break all existing clients. Versioning allows teams to introduce breaking changes safely by releasing them as a new version, giving current users time to migrate at their own pace while the older version remains functional.

---

**Q2. What is In-Memory Caching and how does it work in ASP.NET Core?**
**Answer:** In-Memory Caching stores frequently accessed data directly in the application server's RAM so that repeated requests can be served from memory instead of hitting the database. In ASP.NET Core, it is enabled by calling `builder.Services.AddMemoryCache()` in `Program.cs` and then injecting `IMemoryCache` into services or controllers. When a request arrives, the code first checks `_cache.TryGetValue(key, out var data)` — if the data is found (cache hit), it is returned immediately. If not (cache miss), the data is fetched from the database, stored in the cache with `_cache.Set(key, data, options)`, and then returned.

---

**Q3. What is the difference between URL Path Versioning and Query String Versioning?**
**Answer:** In URL Path Versioning, the version number is embedded directly in the URL path, such as `/api/v1/products` or `/api/v2/products`. This makes the version clearly visible and easy to test in a browser or Postman. In Query String Versioning, the version is specified as a query parameter, such as `/api/products?api-version=1.0`. URL Path Versioning is recommended for public APIs because it is more discoverable and cache-friendly. Query String Versioning is easier to implement and does not change the URL structure, but it can be overlooked in documentation and may not be cache-friendly.

---

**Q4. What is Output Caching and when was it introduced?**
**Answer:** Output Caching is a caching technique that stores the entire HTTP response of an endpoint and serves the cached response for subsequent identical requests. It was introduced in .NET 7 and requires no additional NuGet packages — it is built into the framework. It is configured using `builder.Services.AddOutputCache()` in `Program.cs` and enabled in the middleware pipeline using `app.UseOutputCache()`. The `[OutputCache(Duration = 60)]` attribute is applied directly to controller actions to cache their responses for a specified number of seconds. It provides the fastest possible response for repeated requests because the entire response is served from cache without executing any controller logic.

---

**Q5. What are the two NuGet packages needed to implement API Versioning in ASP.NET Core?**
**Answer:** The two required NuGet packages are `Asp.Versioning.Mvc` and `Asp.Versioning.Mvc.ApiExplorer`. The first package provides the core versioning functionality including the `[ApiVersion]` attribute, versioning configuration options, and version readers. The second package integrates API versioning with the API explorer and Swagger documentation, allowing Swagger UI to display separate documentation for each version of the API.

---

**Q6. What is Pagination and why is it important in a Web API?**
**Answer:** Pagination is the practice of splitting large collections of data into smaller, manageable chunks called pages and returning one page at a time. Instead of returning all 10,000 products in one response, the API returns a specific page — for example, page 2 with 20 items per page. It is important because returning large datasets in a single response wastes bandwidth, increases response time, and can overwhelm both the server and the client. In ASP.NET Core, pagination is implemented using `.Skip()` and `.Take()` LINQ methods on the query, and the response includes metadata like `TotalCount`, `TotalPages`, `HasPrevious`, and `HasNext` so the client can navigate between pages.

---

## 🟡 Medium Level

**Q7. What are the four main API versioning strategies and which is recommended for public APIs?**
**Answer:** The four main strategies are URL Path Versioning, Query String Versioning, Header Versioning, and Media Type Versioning. URL Path Versioning includes the version in the URL such as `/api/v1/products` and is the most recommended for public APIs because it is clear, visible, easily testable, and cache-friendly. Query String Versioning uses a parameter like `?api-version=1.0` and is easy to implement without changing URLs. Header Versioning passes the version in a custom HTTP header such as `x-api-version: 2.0` and keeps URLs clean but is harder to test manually. Media Type Versioning specifies the version in the `Accept` header and is the most REST-compliant approach but also the most complex to implement.

---

**Q8. What is the difference between Absolute Expiration and Sliding Expiration in caching?**
**Answer:** Absolute Expiration sets a fixed time after which the cached item is always removed, regardless of how frequently it is accessed. For example, setting an absolute expiration of 1 hour means the cache entry expires exactly 1 hour after it was created. Sliding Expiration resets the expiration timer each time the cached item is accessed. For example, with a sliding expiration of 5 minutes, the item remains in cache as long as it is accessed within every 5-minute window — it only expires if no request accesses it for 5 consecutive minutes. In practice, both are often combined: the sliding expiration keeps frequently accessed data fresh, while the absolute expiration ensures the data is eventually refreshed from the source even if it is constantly in use.

---

**Q9. What is Distributed Caching and how does it differ from In-Memory Caching?**
**Answer:** Distributed Caching stores cached data in an external shared store — most commonly Redis — that is accessible by all instances of an application running across multiple servers. In-Memory Caching stores data in the local RAM of a single server, meaning each server in a multi-instance deployment has its own separate cache that may contain different data. Distributed Caching is essential for scalable applications deployed across multiple servers or containers because all instances share the same cache and always see consistent data. The trade-off is that distributed caching requires network calls to the cache store, making it slightly slower than in-memory caching. In ASP.NET Core, distributed caching uses `IDistributedCache` and is configured using `builder.Services.AddStackExchangeRedisCache()`.

---

**Q10. What is the purpose of `AssumeDefaultVersionWhenUnspecified` and `ReportApiVersions` in API versioning configuration?**
**Answer:** `AssumeDefaultVersionWhenUnspecified` is a configuration option that tells the versioning middleware to use the default API version when a client makes a request without specifying any version. This prevents existing clients that were not built with versioning in mind from receiving errors. `ReportApiVersions` configures the API to include version information in response headers, specifically adding `api-supported-versions` and `api-deprecated-versions` headers to every response. This helps API consumers discover which versions are available and which are being phased out, without needing to read documentation.

---

**Q11. What is Cache Invalidation and when should it happen?**
**Answer:** Cache Invalidation is the process of removing or updating stale data from the cache when the underlying data changes. Without cache invalidation, the API would continue returning outdated cached data even after the database has been updated. Cache invalidation should happen whenever a write operation (create, update, or delete) modifies the data that is stored in the cache. For example, when a product is updated, the cache entry for that product should be removed using `_cache.Remove($"product_{id}")` so that the next request fetches the fresh data from the database and re-populates the cache. Cache invalidation is one of the most critical aspects of caching strategy because serving stale data can lead to incorrect business decisions.

---

**Q12. What is Response Caching and how does it differ from Output Caching?**
**Answer:** Response Caching uses HTTP cache headers (`Cache-Control`, `ETag`, `Last-Modified`) to instruct clients and intermediate proxies such as CDNs to cache responses. The caching happens on the client side or at the network level — the server itself does not necessarily store the response. Output Caching, introduced in .NET 7, stores the complete HTTP response on the server side and serves it directly from the server's cache without re-executing any controller or middleware logic. The key difference is where the cache lives: Response Caching relies on client and proxy behavior following HTTP standards, while Output Caching is fully server-controlled. Output Caching is generally faster and more predictable for API responses.

---

## 🔴 Hard Level

**Q13. What is a Cache Stampede and how can it be prevented?**
**Answer:** A Cache Stampede (also called a Thundering Herd) occurs when a cached item expires and many concurrent requests simultaneously find the cache empty (cache miss) and all rush to fetch the data from the database at the same time. This causes a sudden spike in database load that can overwhelm the database and degrade performance significantly. It is most common for frequently requested, expensive-to-compute data. It can be prevented using a locking mechanism with `SemaphoreSlim` — the first request acquires the lock, fetches the data, and populates the cache, while subsequent requests wait. Once the lock is released, a double-check pattern confirms the cache is now populated and serves the cached data to all waiting requests without additional database calls.

---

**Q14. What are the consequences of not implementing API Versioning in a growing production API?**
**Answer:** Without API versioning, any breaking change to the API immediately breaks all existing clients — mobile applications, third-party integrations, and partner systems — with no migration path. Teams face a forced choice between never changing the API (preventing innovation) or breaking clients with every update. Rolling back becomes extremely difficult because removing a change affects all consumers simultaneously. Client developers lose trust in the API as a reliable platform, since they cannot predict when their integration might stop working. Additionally, it becomes impossible to serve different client types simultaneously — for example, an older mobile app version and a newer web app might require different response formats, and without versioning there is no way to serve both. The overall result is poor developer experience, stalled product evolution, and damaged business relationships.

---

**Q15. Explain how `Skip()` and `Take()` implement pagination in Entity Framework and what happens if they are called in the wrong order.**
**Answer:** In Entity Framework, `Skip(n)` instructs the database to skip the first `n` records, and `Take(m)` instructs it to return the next `m` records. Together, they translate to `OFFSET` and `FETCH NEXT` in SQL, ensuring that pagination happens on the database server rather than in application memory. The correct formula is `Skip((pageNumber - 1) * pageSize).Take(pageSize)` — for page 2 with 10 items per page, this skips 10 records and takes the next 10. They must always be called on an `IQueryable` source before calling `ToListAsync()` so that the pagination is applied as part of the SQL query. If `ToListAsync()` is called first and then `Skip()` and `Take()` are applied on the resulting `IEnumerable`, all records are loaded into memory first and pagination happens in C# — this defeats the entire purpose of server-side pagination and is a significant performance problem for large datasets.

---

**Q16. What is the purpose of using `CancellationToken` in async Web API actions, and what happens when a client cancels a request?**
**Answer:** A `CancellationToken` is a mechanism that allows a running operation to be notified and stopped when it is no longer needed. In Web API actions, the framework automatically provides a `CancellationToken` that is triggered when the client disconnects or cancels the request. By passing this token to async operations like database queries (`ToListAsync(cancellationToken)`) and `Task.Delay(delay, cancellationToken)`, the running operation can detect the cancellation signal and stop processing early instead of completing unnecessary work. When the client cancels the request, an `OperationCanceledException` is thrown — the API can catch this and return an appropriate response such as `StatusCode(499)`. Without cancellation tokens, long-running operations would continue consuming server resources even after the client that initiated them has disconnected, wasting CPU, memory, and database connections.

---

---

# 2. MCQ – OPTIONS HORIZONTAL

---

## 🟢 Easy Level

**Q1. Which NuGet package provides core API versioning support in ASP.NET Core?**

1) Microsoft.AspNetCore.Versioning &nbsp;&nbsp;&nbsp; 2) Asp.Versioning.Mvc &nbsp;&nbsp;&nbsp; 3) ApiVersion.Core &nbsp;&nbsp;&nbsp; 4) System.Versioning.Api

✅ **Answer: 2) Asp.Versioning.Mvc**

---

**Q2. Which method registers In-Memory Cache services in `Program.cs`?**

1) builder.Services.AddCache() &nbsp;&nbsp;&nbsp; 2) builder.Services.AddRedis() &nbsp;&nbsp;&nbsp; 3) builder.Services.AddMemoryCache() &nbsp;&nbsp;&nbsp; 4) builder.Services.AddOutputCache()

✅ **Answer: 3) builder.Services.AddMemoryCache()**

---

**Q3. What does `[OutputCache(Duration = 60)]` do on a controller action?**

1) Caches the request body for 60 requests &nbsp;&nbsp;&nbsp; 2) Delays the response by 60 milliseconds &nbsp;&nbsp;&nbsp; 3) Sets a 60-second timeout for the action &nbsp;&nbsp;&nbsp; 4) Caches the entire HTTP response for 60 seconds

✅ **Answer: 4) Caches the entire HTTP response for 60 seconds**

---

**Q4. Which URL pattern represents URL Path Versioning?**

1) /api/products?api-version=1.0 &nbsp;&nbsp;&nbsp; 2) /api/products (version in header) &nbsp;&nbsp;&nbsp; 3) /api/v1/products &nbsp;&nbsp;&nbsp; 4) /api/products/version/1

✅ **Answer: 3) /api/v1/products**

---

**Q5. Which LINQ methods implement pagination in Entity Framework?**

1) First() and Last() &nbsp;&nbsp;&nbsp; 2) Where() and Select() &nbsp;&nbsp;&nbsp; 3) Take() and Drop() &nbsp;&nbsp;&nbsp; 4) Skip() and Take()

✅ **Answer: 4) Skip() and Take()**

---

**Q6. What does `ReportApiVersions = true` add to API responses?**

1) The API version in the response body &nbsp;&nbsp;&nbsp; 2) Version headers showing supported and deprecated versions &nbsp;&nbsp;&nbsp; 3) A Swagger link in the response &nbsp;&nbsp;&nbsp; 4) The latest version redirect URL

✅ **Answer: 2) Version headers showing supported and deprecated versions**

---

**Q7. Which caching type is suitable for applications running across multiple servers?**

1) In-Memory Caching &nbsp;&nbsp;&nbsp; 2) Output Caching &nbsp;&nbsp;&nbsp; 3) Distributed Caching &nbsp;&nbsp;&nbsp; 4) Response Caching

✅ **Answer: 3) Distributed Caching**

---

## 🟡 Medium Level

**Q8. What is the purpose of `AssumeDefaultVersionWhenUnspecified = true` in API versioning?**

1) Forces all requests to use the latest version &nbsp;&nbsp;&nbsp; 2) Disables versioning for anonymous users &nbsp;&nbsp;&nbsp; 3) Allows unversioned requests to use the configured default version &nbsp;&nbsp;&nbsp; 4) Reports an error when no version is provided

✅ **Answer: 3) Allows unversioned requests to use the configured default version**

---

**Q9. What is a Cache Miss in the context of In-Memory Caching?**

1) When the cache returns incorrect data &nbsp;&nbsp;&nbsp; 2) When the cache is full and cannot store more data &nbsp;&nbsp;&nbsp; 3) When the cache returns data successfully &nbsp;&nbsp;&nbsp; 4) When the requested data is not found in the cache and must be fetched from the database

✅ **Answer: 4) When the requested data is not found in the cache and must be fetched from the database**

---

**Q10. Which versioning approach passes the version number in an HTTP request header?**

1) URL Path Versioning &nbsp;&nbsp;&nbsp; 2) Query String Versioning &nbsp;&nbsp;&nbsp; 3) Header Versioning &nbsp;&nbsp;&nbsp; 4) Media Type Versioning

✅ **Answer: 3) Header Versioning**

---

**Q11. What does `SetSlidingExpiration(TimeSpan.FromMinutes(5))` do in cache configuration?**

1) Removes the cache after exactly 5 minutes regardless of access &nbsp;&nbsp;&nbsp; 2) Resets the expiration timer each time the cache entry is accessed, expiring only if unused for 5 minutes &nbsp;&nbsp;&nbsp; 3) Adds 5 minutes to the absolute expiration &nbsp;&nbsp;&nbsp; 4) Delays the first cache write by 5 minutes

✅ **Answer: 2) Resets the expiration timer each time the cache entry is accessed, expiring only if unused for 5 minutes**

---

**Q12. Which middleware must be called to enable Output Caching in the request pipeline?**

1) app.UseResponseCaching() &nbsp;&nbsp;&nbsp; 2) app.UseMemoryCache() &nbsp;&nbsp;&nbsp; 3) app.UseDistributedCache() &nbsp;&nbsp;&nbsp; 4) app.UseOutputCache()

✅ **Answer: 4) app.UseOutputCache()**

---

**Q13. What does calling `.Result` on an async Task inside a synchronous method risk causing?**

1) A compilation error &nbsp;&nbsp;&nbsp; 2) A memory leak &nbsp;&nbsp;&nbsp; 3) A deadlock that freezes the application &nbsp;&nbsp;&nbsp; 4) A 500 Internal Server Error automatically

✅ **Answer: 3) A deadlock that freezes the application**

---

**Q14. In Distributed Caching with Redis, which interface is injected to read and write cached data?**

1) IMemoryCache &nbsp;&nbsp;&nbsp; 2) IOutputCache &nbsp;&nbsp;&nbsp; 3) IResponseCache &nbsp;&nbsp;&nbsp; 4) IDistributedCache

✅ **Answer: 4) IDistributedCache**

---

## 🔴 Hard Level

**Q15. What problem does `SemaphoreSlim` solve in the Cache Stampede protection pattern?**

1) It compresses cached data to save memory &nbsp;&nbsp;&nbsp; 2) It ensures only one thread fetches data from the database when the cache is empty, preventing simultaneous duplicate database calls &nbsp;&nbsp;&nbsp; 3) It distributes cache keys across multiple servers &nbsp;&nbsp;&nbsp; 4) It automatically renews cache entries before they expire

✅ **Answer: 2) It ensures only one thread fetches data from the database when the cache is empty, preventing simultaneous duplicate database calls**

---

**Q16. When using pagination with Entity Framework, why must `Skip()` and `Take()` be called before `ToListAsync()`?**

1) Because `ToListAsync()` does not accept LINQ parameters after it runs &nbsp;&nbsp;&nbsp; 2) Because calling `ToListAsync()` first loads all records into memory and then applies pagination in C# instead of the database &nbsp;&nbsp;&nbsp; 3) Because `Skip()` and `Take()` are not supported on `IEnumerable` &nbsp;&nbsp;&nbsp; 4) Because Entity Framework requires pagination parameters to be set before the DbContext is created

✅ **Answer: 2) Because calling `ToListAsync()` first loads all records into memory and then applies pagination in C# instead of the database**

---

**Q17. What is the purpose of an ETag in Response Caching?**

1) It identifies the API version of the response &nbsp;&nbsp;&nbsp; 2) It encrypts the response body &nbsp;&nbsp;&nbsp; 3) It is a hash of the response content used to check if data has changed, allowing the server to return 304 Not Modified when the data is unchanged &nbsp;&nbsp;&nbsp; 4) It stores the cache key on the client

✅ **Answer: 3) It is a hash of the response content used to check if data has changed, allowing the server to return 304 Not Modified when the data is unchanged**

---

**Q18. Why is it recommended to use constants for cache key naming rather than inline strings?**

1) Constants compile faster than strings &nbsp;&nbsp;&nbsp; 2) Cache keys must be integers, not strings &nbsp;&nbsp;&nbsp; 3) Using constants ensures consistent, typo-free cache keys across the codebase and makes renaming or auditing cache entries easier &nbsp;&nbsp;&nbsp; 4) Inline strings are not supported by IMemoryCache

✅ **Answer: 3) Using constants ensures consistent, typo-free cache keys across the codebase and makes renaming or auditing cache entries easier**

---

---

# 3. MCQ – OPTIONS VERTICAL

---

## 🟢 Easy Level

**Q1. Which attribute is applied to a controller to declare its API version?**

1) [Version("1.0")]

2) [ApiRoute("v1")]

3) [ApiVersion("1.0")]

4) [RouteVersion(1)]

✅ **Answer: 3) [ApiVersion("1.0")]**

---

**Q2. Which method checks if a value exists in the In-Memory Cache?**

1) _cache.Contains(key)

2) _cache.Exists(key)

3) _cache.HasKey(key)

4) _cache.TryGetValue(key, out var value)

✅ **Answer: 4) _cache.TryGetValue(key, out var value)**

---

**Q3. Which .NET version introduced Output Caching as a built-in feature?**

1) .NET 5

2) .NET Core 3.1

3) .NET 7

4) .NET 6

✅ **Answer: 3) .NET 7**

---

**Q4. What does `MaxPageSize = 50` in a `PaginationParams` model prevent?**

1) Pages with fewer than 50 items

2) Requests that do not specify a page number

3) Clients from requesting more than 50 items per page to protect server performance

4) Sorting when the page size exceeds 50

✅ **Answer: 3) Clients from requesting more than 50 items per page to protect server performance**

---

**Q5. Which Redis NuGet package is used for Distributed Caching in ASP.NET Core?**

1) Microsoft.Extensions.Caching.Memory

2) StackExchange.Redis.Core

3) Microsoft.Extensions.Caching.StackExchangeRedis

4) Redis.AspNetCore.Client

✅ **Answer: 3) Microsoft.Extensions.Caching.StackExchangeRedis**

---

**Q6. What should happen to the cache when a product is updated in the database?**

1) The cache should be extended by 10 minutes

2) The cache entry for that product should be removed so the next request fetches fresh data

3) The entire cache should be cleared

4) Nothing — the cache will refresh automatically after the request

✅ **Answer: 2) The cache entry for that product should be removed so the next request fetches fresh data**

---

## 🟡 Medium Level

**Q7. What does `options.GroupNameFormat = "'v'VVV"` configure in API versioning?**

1) It sets the default API version to 1.0

2) It defines the format for version group names in Swagger documentation, such as "v1" or "v2"

3) It restricts version numbers to three digits

4) It maps version numbers to controller names

✅ **Answer: 2) It defines the format for version group names in Swagger documentation, such as "v1" or "v2"**

---

**Q8. What is a Cache Hit?**

1) When the cache throws an error while reading

2) When the cache stores data for the first time

3) When the requested data is found in the cache and returned without querying the database

4) When the cache size limit is exceeded

✅ **Answer: 3) When the requested data is found in the cache and returned without querying the database**

---

**Q9. Which caching strategy is described as "storing the entire HTTP response on the server for repeated requests"?**

1) In-Memory Caching

2) Distributed Caching

3) Response Caching

4) Output Caching

✅ **Answer: 4) Output Caching**

---

**Q10. In the `PagedResult<T>` model, what does `HasNext` represent?**

1) Whether a next page of records is available after the current page

2) Whether the current page is the first page

3) Whether the dataset has been sorted

4) Whether the total count exceeds the page size limit

✅ **Answer: 1) Whether a next page of records is available after the current page**

---

**Q11. What does `[MapToApiVersion("2.0")]` do when applied to an action method?**

1) Redirects version 2.0 requests to version 1.0 automatically

2) Maps the action to be executed only when API version 2.0 is requested

3) Marks the action as deprecated in version 2.0

4) Creates a duplicate route for version 2.0

✅ **Answer: 2) Maps the action to be executed only when API version 2.0 is requested**

---

**Q12. Which HTTP status code is returned when an ETag matches and the resource has not changed?**

1) 200 OK

2) 204 No Content

3) 304 Not Modified

4) 400 Bad Request

✅ **Answer: 3) 304 Not Modified**

---

## 🔴 Hard Level

**Q13. What is the main performance risk of using `IEnumerable` instead of `IQueryable` when applying filters in a large database query?**

1) `IEnumerable` does not support LINQ operators

2) `IEnumerable` executes filtering on the database; `IQueryable` does it in memory

3) `IQueryable` loads all data from the database into memory first, while `IEnumerable` filters on the server

4) `IEnumerable` forces all data to be loaded into C# memory before filtering, causing excessive memory usage and slow database calls for large tables

✅ **Answer: 4) `IEnumerable` forces all data to be loaded into C# memory before filtering, causing excessive memory usage and slow database calls for large tables**

---

**Q14. Why is combining Absolute Expiration and Sliding Expiration recommended for cache entries?**

1) It prevents the cache from storing duplicate keys

2) It reduces the memory used by cached objects

3) Sliding expiration keeps active data fresh while absolute expiration guarantees eventual refresh from the source, preventing permanently stale data

4) It allows the cache to automatically sync with Redis

✅ **Answer: 3) Sliding expiration keeps active data fresh while absolute expiration guarantees eventual refresh from the source, preventing permanently stale data**

---

**Q15. What is the double-check pattern in Cache Stampede prevention and why is it needed?**

1) It validates cache entries by comparing them to the database on every request

2) After acquiring the SemaphoreSlim lock, the cache is checked again because another thread may have already populated it while the current thread was waiting — avoiding a redundant database call

3) It checks both memory cache and distributed cache before querying the database

4) It verifies that the cache key format matches the naming convention before storing

✅ **Answer: 2) After acquiring the SemaphoreSlim lock, the cache is checked again because another thread may have already populated it while the current thread was waiting — avoiding a redundant database call**

---

**Q16. What is the "Version Sunset Policy" in API lifecycle management?**

1) A policy that automatically upgrades clients to the latest API version

2) A policy that hides old API versions from Swagger documentation

3) A formal plan defining the minimum support period, deprecation notice period, and removal timeline for each API version to give consumers adequate time to migrate

4) A caching policy applied to deprecated API version responses

✅ **Answer: 3) A formal plan defining the minimum support period, deprecation notice period, and removal timeline for each API version to give consumers adequate time to migrate**

---

---

# 4. CODE-BASED MCQ (Question in Code, Options in Normal Text)

---

## 🟢 Easy Level

**Q1. What does the following route template mean on a versioned controller?**
```csharp
[Route("api/v{version:apiVersion}/[controller]")]
[ApiVersion("2.0")]
public class ProductsV2Controller : ControllerBase
```

1) The controller handles requests at `/api/v2.0/productsv2`

2) The controller handles version 2.0 requests at `/api/v2/products`

3) The controller requires v2.0 in the request body

4) The controller is deprecated and maps to v1 automatically

✅ **Answer: 2) The controller handles version 2.0 requests at `/api/v2/products`**

---

**Q2. What does the following caching code accomplish?**
```csharp
if (_cache.TryGetValue(cacheKey, out Product cachedProduct))
{
    return cachedProduct;
}
```

1) It adds a new item to the cache

2) It removes the item from the cache if found

3) It checks the cache and returns the stored product immediately if it exists, skipping the database

4) It validates whether the cache key format is correct

✅ **Answer: 3) It checks the cache and returns the stored product immediately if it exists, skipping the database**

---

**Q3. What does the following pagination formula calculate?**
```csharp
.Skip((paginationParams.PageNumber - 1) * paginationParams.PageSize)
.Take(paginationParams.PageSize)
```

1) It retrieves the first page and skips all others

2) It calculates how many total pages exist

3) It skips the correct number of records based on the page number and returns the next batch of records for that page

4) It sorts the results before applying pagination

✅ **Answer: 3) It skips the correct number of records based on the page number and returns the next batch of records for that page**

---

**Q4. What happens when the following line executes after updating a product?**
```csharp
_cache.Remove($"product_{id}");
```

1) The product is deleted from the database

2) The entire memory cache is cleared

3) The cached entry for that specific product is removed so the next request fetches fresh data from the database

4) The cache key is renamed to indicate the product was updated

✅ **Answer: 3) The cached entry for that specific product is removed so the next request fetches fresh data from the database**

---

**Q5. What does the following output cache attribute configure?**
```csharp
[OutputCache(Duration = 120, VaryByQueryKeys = new[] { "id" })]
public IActionResult GetById(int id)
```

1) The response is cached for 120 requests and varies by the controller name

2) The response is cached for 120 seconds and a separate cache entry is maintained for each unique `id` value

3) The cache expires after 120 database calls

4) The endpoint is rate-limited to 120 requests per second

✅ **Answer: 2) The response is cached for 120 seconds and a separate cache entry is maintained for each unique `id` value**

---

## 🟡 Medium Level

**Q6. What is the correct way to read the page number from the following request URL using this controller action?**
```
GET /api/products?pageNumber=2&pageSize=10
```
```csharp
public async Task<ActionResult<PagedResult<Product>>> GetProducts(
    [FromQuery] PaginationParams paginationParams)
```

1) It reads the URL path segments for page number and size

2) It reads the request body JSON for pagination parameters

3) `[FromQuery]` binds `pageNumber=2` and `pageSize=10` from the query string directly into the `PaginationParams` object

4) It reads pagination parameters from the Authorization header

✅ **Answer: 3) `[FromQuery]` binds `pageNumber=2` and `pageSize=10` from the query string directly into the `PaginationParams` object**

---

**Q7. What will the following API versioning configuration use as the default version for unversioned requests?**
```csharp
builder.Services.AddApiVersioning(options =>
{
    options.DefaultApiVersion = new ApiVersion(1, 0);
    options.AssumeDefaultVersionWhenUnspecified = true;
});
```

1) The latest registered version will be used

2) Version 1.0 will be used for any request that does not specify a version

3) The request will be rejected with a 400 error if no version is specified

4) Version 2.0 is used because it is more recent

✅ **Answer: 2) Version 1.0 will be used for any request that does not specify a version**

---

**Q8. What does the following Distributed Cache code do when the key is not found?**
```csharp
var cachedData = await _cache.GetStringAsync(cacheKey);

if (!string.IsNullOrEmpty(cachedData))
    return Ok(JsonSerializer.Deserialize<Product>(cachedData));

var productFromDb = await _productService.GetByIdAsync(id);
var serialized = JsonSerializer.Serialize(productFromDb);
await _cache.SetStringAsync(cacheKey, serialized, options);
```

1) It throws an exception if the key is not in Redis

2) It returns null immediately without querying the database

3) It fetches the data from the database, serializes it to JSON, stores it in Redis, and returns it

4) It deletes the stale key and creates a new one in memory

✅ **Answer: 3) It fetches the data from the database, serializes it to JSON, stores it in Redis, and returns it**

---

**Q9. What is the purpose of the following filtering code in a product query?**
```csharp
if (!string.IsNullOrWhiteSpace(queryParams.SearchTerm))
{
    query = query.Where(p =>
        p.Name.Contains(queryParams.SearchTerm) ||
        p.Description.Contains(queryParams.SearchTerm));
}
```

1) It validates that the product name is not empty before saving

2) It adds a search filter to the database query only when a search term is provided, returning all products if no term is given

3) It removes products that do not have a description

4) It performs an exact case-sensitive match on the product name

✅ **Answer: 2) It adds a search filter to the database query only when a search term is provided, returning all products if no term is given**

---

**Q10. What does the following Postman test scenario verify about API versioning?**
```
Request 1: GET /api/v1/products
Expected: { "version": "1.0", "products": ["Product1", "Product2"] }

Request 2: GET /api/v2/products
Expected: { "version": "2.0", "products": [{"id":1,"name":"Product1","price":100}] }
```

1) That both versions return identical responses

2) That the API always returns the latest version regardless of the URL

3) That URL Path Versioning correctly routes requests to different controller implementations based on the version in the URL

4) That version 1.0 is deprecated and redirects to version 2.0

✅ **Answer: 3) That URL Path Versioning correctly routes requests to different controller implementations based on the version in the URL**

---

## 🔴 Hard Level

**Q11. A developer adds caching but forgets cache invalidation on updates. What is the consequence?**
```csharp
public async Task<Product> UpdateProductAsync(int id, UpdateProductDto dto)
{
    var product = await _context.Products.FindAsync(id);
    product.Name = dto.Name;
    product.Price = dto.Price;
    await _context.SaveChangesAsync();
    // Cache is NOT invalidated here
    return product;
}
```

1) The update will fail because the cache locks the record

2) The next request will return the old cached data even though the database has been updated, causing stale data to be served to clients

3) The cache will automatically detect the database change and refresh

4) The application will throw a CacheInvalidationException

✅ **Answer: 2) The next request will return the old cached data even though the database has been updated, causing stale data to be served to clients**

---

**Q12. A developer uses `IEnumerable` instead of `IQueryable` for a product filter. What is the performance problem?**
```csharp
IEnumerable<Product> products = _dbContext.Products;
var filtered = products.Where(p => p.Price > 100 && p.CategoryId == 5);
```

1) The code will not compile because IEnumerable does not support Where()

2) All products are loaded from the database into C# memory first, then the filter is applied in memory — causing full table scan even if only a few records match

3) The filter runs on the database but returns duplicate records

4) IEnumerable cannot be used with Entity Framework at all

✅ **Answer: 2) All products are loaded from the database into C# memory first, then the filter is applied in memory — causing full table scan even if only a few records match**

---

**Q13. What makes the following CancellationToken usage correct in a long-running API action?**
```csharp
[HttpGet("long-running")]
public async Task<IActionResult> LongRunningAsync(CancellationToken cancellationToken)
{
    try
    {
        var result = await _service.ProcessDataAsync(cancellationToken);
        return Ok(result);
    }
    catch (OperationCanceledException)
    {
        return StatusCode(499, "Request cancelled by client");
    }
}
```

1) It allows the server to ignore client disconnections for better reliability

2) It passes the cancellation signal to the service so processing stops if the client disconnects, freeing server resources instead of completing unnecessary work

3) It automatically retries the operation when cancelled

4) It prevents the action from timing out on the server side

✅ **Answer: 2) It passes the cancellation signal to the service so processing stops if the client disconnects, freeing server resources instead of completing unnecessary work**

---

**Q14. A developer creates a named Output Cache policy. What does the following configuration achieve?**
```csharp
options.AddPolicy("VaryByQuery", builder =>
    builder
        .Expire(TimeSpan.FromMinutes(5))
        .SetVaryByQuery("page", "pageSize", "sort"));
```

1) It caches all queries for 5 minutes using the same cache entry regardless of parameters

2) It caches responses for 5 minutes with a separate cache entry for each unique combination of `page`, `pageSize`, and `sort` query parameters

3) It limits the query string to 5 parameters per request

4) It disables caching for requests that include sort parameters

✅ **Answer: 2) It caches responses for 5 minutes with a separate cache entry for each unique combination of `page`, `pageSize`, and `sort` query parameters**

---

---

# 5. CODE-BASED MCQ – Question in Code + Options in Code

---

## 🟢 Easy Level

---

**Q1. Which command correctly installs the API versioning packages?**

```bash
# Goal: Install both required API versioning packages
```

**1)**
```bash
dotnet add package Microsoft.AspNetCore.Versioning
```

**2)**
```bash
dotnet add package Asp.Versioning.Mvc
dotnet add package Asp.Versioning.Mvc.ApiExplorer
```

**3)**
```bash
dotnet add package ApiVersioning.Core
dotnet add package ApiVersioning.Explorer
```

**4)**
```bash
dotnet install Asp.Versioning.Mvc --version 1.0
```

✅ **Answer: 2)**
```bash
dotnet add package Asp.Versioning.Mvc              // Core versioning ✅
dotnet add package Asp.Versioning.Mvc.ApiExplorer  // Swagger integration ✅
```

---

**Q2. Which code correctly registers and enables In-Memory Caching?**

```csharp
// Goal: Enable IMemoryCache in Program.cs
```

**1)**
```csharp
builder.Services.AddRedisCache();
app.UseMemoryCache();
```

**2)**
```csharp
builder.Services.AddDistributedCache();
app.UseOutputCache();
```

**3)**
```csharp
builder.Services.AddMemoryCache();
// No middleware needed for IMemoryCache
var app = builder.Build();
```

**4)**
```csharp
app.UseMemoryCache();
builder.Services.AddMemoryCache();
```

✅ **Answer: 3)**
```csharp
builder.Services.AddMemoryCache(); // Registers IMemoryCache in DI ✅
// IMemoryCache does NOT require middleware — it is injected directly into services
// Unlike OutputCache, no app.Use...() call is needed
```

---

**Q3. Which route and attribute declaration correctly creates a v1 URL path versioned controller?**

```csharp
// Goal: Respond to GET /api/v1/products
```

**1)**
```csharp
[Route("api/products")]
[ApiVersion("1.0")]
public class ProductsController : ControllerBase { }
```

**2)**
```csharp
[Route("api/v1/products")]
public class ProductsController : ControllerBase { }
```

**3)**
```csharp
[Route("api/v{version:apiVersion}/[controller]")]
[ApiVersion("1.0")]
public class ProductsV1Controller : ControllerBase { }
```

**4)**
```csharp
[Route("api/[controller]/v1")]
public class ProductsV1Controller : ControllerBase { }
```

✅ **Answer: 3)**
```csharp
[Route("api/v{version:apiVersion}/[controller]")] // Dynamic version in URL ✅
[ApiVersion("1.0")]                                // Declares this as v1 ✅
public class ProductsV1Controller : ControllerBase
// Responds to: GET /api/v1/products ✅
```

---

**Q4. Which pagination formula correctly retrieves page 3 with 10 items per page?**

```csharp
// PageNumber = 3, PageSize = 10
// Goal: Skip 20 records, take next 10
```

**1)**
```csharp
query.Skip(3).Take(10)
```

**2)**
```csharp
query.Skip(30).Take(10)
```

**3)**
```csharp
query.Skip(20).Take(10)
```

**4)**
```csharp
query.Skip(10).Take(3)
```

✅ **Answer: 3)**
```csharp
query.Skip((3 - 1) * 10).Take(10)
= query.Skip(20).Take(10)
// Page 1: Skip 0,  Take 10 (records 1-10)
// Page 2: Skip 10, Take 10 (records 11-20)
// Page 3: Skip 20, Take 10 (records 21-30) ✅
```

---

**Q5. Which code correctly stores a product in the In-Memory Cache with a 5-minute expiration?**

```csharp
// Goal: Cache product data for 5 minutes after DB fetch
```

**1)**
```csharp
_cache.Add(cacheKey, product, TimeSpan.FromMinutes(5));
```

**2)**
```csharp
_cache.Store(cacheKey, product, 5);
```

**3)**
```csharp
var options = new MemoryCacheEntryOptions()
    .SetAbsoluteExpiration(TimeSpan.FromMinutes(5));
_cache.Set(cacheKey, product, options);
```

**4)**
```csharp
_cache.TryGetValue(cacheKey, product);
```

✅ **Answer: 3)**
```csharp
var options = new MemoryCacheEntryOptions()
    .SetAbsoluteExpiration(TimeSpan.FromMinutes(5)); // Expires after 5 mins ✅
_cache.Set(cacheKey, product, options);              // Stores in cache ✅
```

---

## 🟡 Medium Level

---

**Q6. Which API versioning configuration correctly sets version 1.0 as default for unversioned requests?**

```csharp
// Goal: Default version = 1.0, report versions in response headers
```

**1)**
```csharp
builder.Services.AddApiVersioning(options =>
{
    options.DefaultApiVersion = new ApiVersion(2, 0);
    options.AssumeDefaultVersionWhenUnspecified = false;
    options.ReportApiVersions = false;
});
```

**2)**
```csharp
builder.Services.AddApiVersioning(options =>
{
    options.DefaultApiVersion = new ApiVersion(1, 0);
    options.AssumeDefaultVersionWhenUnspecified = true;
    options.ReportApiVersions = true;
});
```

**3)**
```csharp
builder.Services.AddControllers();
builder.Services.AddApiVersioning();
// No options configured
```

**4)**
```csharp
builder.Services.AddApiVersioning(options =>
{
    options.DefaultVersion = "1.0";
    options.UseDefault = true;
});
```

✅ **Answer: 2)**
```csharp
options.DefaultApiVersion = new ApiVersion(1, 0);      // v1.0 is default ✅
options.AssumeDefaultVersionWhenUnspecified = true;     // Unversioned → use default ✅
options.ReportApiVersions = true;                       // Headers show versions ✅
```

---

**Q7. Which cache implementation correctly combines Sliding and Absolute Expiration?**

```csharp
// Goal: Refresh every 2 minutes if accessed, but always expire after 1 hour
```

**1)**
```csharp
var options = new MemoryCacheEntryOptions()
    .SetAbsoluteExpiration(TimeSpan.FromMinutes(2));
```

**2)**
```csharp
var options = new MemoryCacheEntryOptions()
    .SetSlidingExpiration(TimeSpan.FromMinutes(2))
    .SetAbsoluteExpiration(TimeSpan.FromHours(1));
```

**3)**
```csharp
var options = new MemoryCacheEntryOptions()
    .SetSlidingExpiration(TimeSpan.FromHours(1))
    .SetAbsoluteExpiration(TimeSpan.FromMinutes(2));
```

**4)**
```csharp
var options = new MemoryCacheEntryOptions();
// No expiration — cached forever
```

✅ **Answer: 2)**
```csharp
.SetSlidingExpiration(TimeSpan.FromMinutes(2))  // Resets on each access ✅
.SetAbsoluteExpiration(TimeSpan.FromHours(1))   // Hard limit — always refresh after 1hr ✅
// Frequently accessed data stays fresh, but is guaranteed to refresh every hour
```

---

**Q8. Which Output Cache policy configuration correctly creates a short cache and a long cache policy?**

```csharp
// Goal: ShortCache = 30 seconds, LongCache = 10 minutes
```

**1)**
```csharp
builder.Services.AddOutputCache(options =>
{
    options.AddPolicy("ShortCache", b => b.Expire(TimeSpan.FromMinutes(30)));
    options.AddPolicy("LongCache",  b => b.Expire(TimeSpan.FromSeconds(10)));
});
```

**2)**
```csharp
builder.Services.AddResponseCaching(options =>
{
    options.AddPolicy("ShortCache", b => b.Expire(TimeSpan.FromSeconds(30)));
    options.AddPolicy("LongCache",  b => b.Expire(TimeSpan.FromMinutes(10)));
});
```

**3)**
```csharp
builder.Services.AddOutputCache(options =>
{
    options.AddPolicy("ShortCache", b => b.Expire(TimeSpan.FromSeconds(30)));
    options.AddPolicy("LongCache",  b => b.Expire(TimeSpan.FromMinutes(10)));
});
```

**4)**
```csharp
builder.Services.AddMemoryCache(options =>
{
    options.AddPolicy("ShortCache", b => b.SetAbsoluteExpiration(30));
    options.AddPolicy("LongCache",  b => b.SetAbsoluteExpiration(600));
});
```

✅ **Answer: 3)**
```csharp
builder.Services.AddOutputCache(options =>     // Correct service ✅
{
    options.AddPolicy("ShortCache", b =>
        b.Expire(TimeSpan.FromSeconds(30)));   // 30 seconds ✅
    options.AddPolicy("LongCache",  b =>
        b.Expire(TimeSpan.FromMinutes(10)));   // 10 minutes ✅
});
```

---

**Q9. Which Redis Distributed Cache registration is correctly configured?**

```csharp
// Goal: Connect to Redis at localhost:6379
```

**1)**
```csharp
builder.Services.AddMemoryCache(options =>
{
    options.Configuration = "localhost:6379";
    options.InstanceName = "MyApp_";
});
```

**2)**
```csharp
builder.Services.AddStackExchangeRedisCache(options =>
{
    options.Configuration = "localhost:6379";
    options.InstanceName = "MyApp_";
});
```

**3)**
```csharp
builder.Services.AddDistributedCache(options =>
{
    options.RedisUrl = "localhost:6379";
});
```

**4)**
```csharp
builder.Services.AddRedis("localhost:6379");
```

✅ **Answer: 2)**
```csharp
builder.Services.AddStackExchangeRedisCache(options =>
{
    options.Configuration = "localhost:6379"; // Redis server address ✅
    options.InstanceName = "MyApp_";          // Prefix for all keys ✅
});
// Registers IDistributedCache backed by Redis ✅
```

---

**Q10. Which async controller action correctly uses parallel execution for a dashboard?**

```csharp
// Goal: Fetch orders, customers, and revenue simultaneously
```

**1)**
```csharp
var orders    = await _orderService.GetRecentOrdersAsync();
var customers = await _customerService.GetTopCustomersAsync();
var revenue   = await _analyticsService.GetRevenueAsync();
// Sequential — each waits for the previous to finish ❌
```

**2)**
```csharp
var ordersTask    = _orderService.GetRecentOrdersAsync();
var customersTask = _customerService.GetTopCustomersAsync();
var revenueTask   = _analyticsService.GetRevenueAsync();

await Task.WhenAll(ordersTask, customersTask, revenueTask);

return Ok(new {
    orders    = ordersTask.Result,
    customers = customersTask.Result,
    revenue   = revenueTask.Result
});
```

**3)**
```csharp
var result = Task.Run(() =>
{
    var orders    = _orderService.GetRecentOrdersAsync().Result;
    var customers = _customerService.GetTopCustomersAsync().Result;
    return new { orders, customers };
});
return Ok(result); // Blocking async — deadlock risk ❌
```

**4)**
```csharp
return Ok(new {
    orders    = _orderService.GetRecentOrdersAsync(),
    customers = _customerService.GetTopCustomersAsync()
}); // Returns Tasks, not results ❌
```

✅ **Answer: 2)**
```csharp
// Start all three tasks simultaneously (no await yet)
var ordersTask    = _orderService.GetRecentOrdersAsync();
var customersTask = _customerService.GetTopCustomersAsync();
var revenueTask   = _analyticsService.GetRevenueAsync();

await Task.WhenAll(...); // Wait for ALL to complete ✅
// Total time ≈ slowest single task (not sum of all three)
```

---

## 🔴 Hard Level

---

**Q11. Which code correctly protects against a Cache Stampede using SemaphoreSlim?**

```csharp
// Goal: Ensure only one thread fetches from DB when cache is empty
```

**1)**
```csharp
public async Task<T> GetOrCreateAsync<T>(string key, Func<Task<T>> factory)
{
    var value = await factory();    // Always fetches from DB ❌
    _cache.Set(key, value);
    return value;
}
```

**2)**
```csharp
public async Task<T> GetOrCreateAsync<T>(string key, Func<Task<T>> factory, TimeSpan expiration)
{
    if (_cache.TryGetValue(key, out T cached)) return cached;

    await _semaphore.WaitAsync();
    try
    {
        if (_cache.TryGetValue(key, out cached)) return cached; // Double-check ✅
        var value = await factory();
        _cache.Set(key, value, expiration);
        return value;
    }
    finally
    {
        _semaphore.Release(); // Always release ✅
    }
}
```

**3)**
```csharp
public T GetOrCreate<T>(string key, Func<T> factory)
{
    lock (_lockObject)
    {
        return _cache.GetOrCreate(key, entry => factory()); // Sync lock — blocks threads ❌
    }
}
```

**4)**
```csharp
public async Task<T> GetOrCreateAsync<T>(string key, Func<Task<T>> factory)
{
    if (_cache.TryGetValue(key, out T cached)) return cached;
    var value = await factory(); // No lock — multiple threads still race ❌
    _cache.Set(key, value);
    return value;
}
```

✅ **Answer: 2)**
```csharp
if (TryGetValue) return cached;          // Fast path — no lock needed ✅
await _semaphore.WaitAsync();            // Only one thread enters ✅
if (TryGetValue) return cached;          // Double-check — another thread may have populated ✅
var value = await factory();             // One DB call ✅
_cache.Set(key, value, expiration);
_semaphore.Release();                    // In finally — always released ✅
```

---

**Q12. Which code correctly invalidates both Memory Cache and Distributed Cache after a product update?**

```csharp
// Goal: Remove stale product data from both caches after update
public async Task InvalidateProductCacheAsync(int productId)
```

**1)**
```csharp
_memoryCache.Remove($"product_{productId}");
// Distributed cache not invalidated ❌
```

**2)**
```csharp
_memoryCache.Clear(); // Clears entire memory cache — too aggressive ❌
await _distributedCache.RemoveAsync($"product_{productId}");
```

**3)**
```csharp
_memoryCache.Remove($"product_{productId}");           // Memory cache ✅
await _distributedCache.RemoveAsync($"product_{productId}"); // Redis cache ✅
_memoryCache.Remove("products_all");                   // Related list cache ✅
```

**4)**
```csharp
await _distributedCache.RemoveAsync("all_products"); // Wrong key format ❌
_memoryCache.Remove("products");                     // Wrong key format ❌
```

✅ **Answer: 3)**
```csharp
_memoryCache.Remove($"product_{productId}");                 // Removes from RAM ✅
await _distributedCache.RemoveAsync($"product_{productId}"); // Removes from Redis ✅
_memoryCache.Remove("products_all");                         // Clears list cache ✅
// All three caches that might contain this product's data are invalidated
```

---

**Q13. Which code correctly implements async streaming using `IAsyncEnumerable`?**

```csharp
// Goal: Stream orders one at a time without loading all into memory
```

**1)**
```csharp
[HttpGet("stream")]
public async Task<IActionResult> StreamOrders()
{
    var orders = await _context.Orders.ToListAsync(); // All in memory ❌
    return Ok(orders);
}
```

**2)**
```csharp
[HttpGet("stream")]
public async IAsyncEnumerable<OrderDto> StreamOrdersAsync(
    [EnumeratorCancellation] CancellationToken cancellationToken)
{
    await foreach (var order in _orderService.GetOrdersStreamAsync(cancellationToken))
    {
        yield return order; // One at a time ✅
    }
}
```

**3)**
```csharp
[HttpGet("stream")]
public IEnumerable<OrderDto> StreamOrders()
{
    foreach (var order in _orderService.GetAllOrders())
        yield return order; // Synchronous — blocks thread ❌
}
```

**4)**
```csharp
[HttpGet("stream")]
public async Task<List<OrderDto>> StreamOrders()
{
    return await _orderService.GetAllAsync(); // Returns all at once ❌
}
```

✅ **Answer: 2)**
```csharp
public async IAsyncEnumerable<OrderDto> StreamOrdersAsync(
    [EnumeratorCancellation] CancellationToken cancellationToken)
{
    await foreach (var order in _orderService.GetOrdersStreamAsync(cancellationToken))
        yield return order; // Streams one record at a time ✅
}
// Non-blocking async iteration — no full dataset in memory ✅
// CancellationToken stops the stream if client disconnects ✅
```

---

**Q14. Which versioning setup correctly supports both URL and Header versioning simultaneously?**

```csharp
// Goal: Accept version from URL path OR x-api-version header
```

**1)**
```csharp
builder.Services.AddApiVersioning(options =>
{
    options.ApiVersionReader = new UrlSegmentApiVersionReader();
    // Only URL versioning — header ignored ❌
});
```

**2)**
```csharp
builder.Services.AddApiVersioning(options =>
{
    options.DefaultApiVersion = new ApiVersion(1, 0);
    options.AssumeDefaultVersionWhenUnspecified = true;
    options.ReportApiVersions = true;
    options.ApiVersionReader = ApiVersionReader.Combine(
        new UrlSegmentApiVersionReader(),
        new HeaderApiVersionReader("x-api-version")
    );
});
```

**3)**
```csharp
builder.Services.AddApiVersioning();
builder.Services.AddHeaderVersioning("x-api-version");
// AddHeaderVersioning does not exist ❌
```

**4)**
```csharp
builder.Services.AddApiVersioning(options =>
{
    options.ApiVersionReader = new QueryStringApiVersionReader("api-version");
    // Query string only — URL and header ignored ❌
});
```

✅ **Answer: 2)**
```csharp
options.ApiVersionReader = ApiVersionReader.Combine(
    new UrlSegmentApiVersionReader(),          // /api/v1/products ✅
    new HeaderApiVersionReader("x-api-version") // Header: x-api-version: 2.0 ✅
);
// Clients can use either strategy — most flexible approach
```

---

**Q15. Which implementation correctly builds a sortable, filterable, paginated product query?**

```csharp
// ProductQueryParams has: SearchTerm, MinPrice, SortBy, PageNumber, PageSize
```

**1)**
```csharp
var products = await _context.Products.ToListAsync();
var filtered = products.Where(p => p.Price >= queryParams.MinPrice ?? 0);
// ToList() before filter — full table in memory ❌
```

**2)**
```csharp
var query = _context.Products.AsQueryable(); // IQueryable — no data loaded yet ✅

if (!string.IsNullOrWhiteSpace(queryParams.SearchTerm))
    query = query.Where(p => p.Name.Contains(queryParams.SearchTerm)); // Server-side ✅

if (queryParams.MinPrice.HasValue)
    query = query.Where(p => p.Price >= queryParams.MinPrice.Value);   // Server-side ✅

query = queryParams.SortBy == "price"
    ? query.OrderBy(p => p.Price)
    : query.OrderBy(p => p.Name);                                       // Server-side ✅

var totalCount = await query.CountAsync();
var items = await query
    .Skip((queryParams.PageNumber - 1) * queryParams.PageSize)
    .Take(queryParams.PageSize)
    .ToListAsync();                                                      // One SQL query ✅
```

**3)**
```csharp
var products = _context.Products.ToList(); // Sync + all in memory ❌
return products.OrderBy(p => p.Name).Take(queryParams.PageSize).ToList();
```

**4)**
```csharp
return await _context.Products
    .Where(p => p.Name == queryParams.SearchTerm) // Exact match only ❌
    .ToListAsync();
```

✅ **Answer: 2)**
```csharp
AsQueryable()       → Builds SQL expression — nothing loaded yet ✅
Where(filter)       → Adds WHERE clause to SQL ✅
OrderBy(sort)       → Adds ORDER BY to SQL ✅
CountAsync()        → Gets total for pagination metadata ✅
Skip().Take()       → Server-side pagination ✅
ToListAsync()       → Single optimized SQL query executed ✅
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

*Chapter: API Versioning, Caching & Performance Optimization | Pages: API Versioning · Caching and Performance*
*Course: .NET Core Web API | Generated: May 2026*
