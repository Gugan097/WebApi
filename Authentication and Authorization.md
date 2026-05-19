# .NET Core Web API – Question Bank
### Chapter: Authentication & Authorization (JWT, Role/Policy-Based) | Pages: Introduction to Auth · Implementing JWT · Role & Policy Based Authorization

---

# 1. DESCRIPTIVE TYPE (with Answers)

---

## 🟢 Easy Level

**Q1. What is the difference between Authentication and Authorization?**
**Answer:** Authentication is the process of verifying who a user is — it confirms identity by validating credentials such as a username and password. Authorization is the process of determining what an authenticated user is allowed to do — it checks permissions and decides whether a user can access a specific resource or perform a specific action. Authentication always happens first, and authorization follows. For example, logging into an application is authentication, while checking whether the logged-in user can delete a product is authorization.

---

**Q2. What is JWT and why is it used in Web APIs?**
**Answer:** JWT stands for JSON Web Token. It is a compact, self-contained way to securely transmit information between a client and a server as a digitally signed token. JWT is used in Web APIs because it enables stateless authentication — the server does not need to store session data because all the necessary user information, such as user ID, role, and expiration time, is embedded directly in the token itself. This makes JWT ideal for scalable APIs and microservices where maintaining server-side sessions would be impractical.

---

**Q3. What are Claims in JWT authentication?**
**Answer:** Claims are pieces of information about the user that are embedded inside the JWT token. Each claim is a key-value pair that describes a property of the authenticated user. Common claims include the user's ID (`ClaimTypes.NameIdentifier`), username (`ClaimTypes.Name`), email (`ClaimTypes.Email`), and role (`ClaimTypes.Role`). Claims are used during authorization to make decisions about what the user can access without needing to query the database on every request.

---

**Q4. What does the `[Authorize]` attribute do on a controller or action?**
**Answer:** The `[Authorize]` attribute restricts access to a controller or action method so that only authenticated users can call it. When placed on a controller class, it applies to all action methods within that controller. When placed on a specific action method, it applies only to that method. If an unauthenticated request reaches a protected endpoint, the API returns a **401 Unauthorized** response. If the user is authenticated but lacks the required role or permission, the API returns a **403 Forbidden** response.

---

**Q5. What is the purpose of `[AllowAnonymous]` in a Web API controller?**
**Answer:** The `[AllowAnonymous]` attribute allows unauthenticated users to access a specific endpoint even when the controller has `[Authorize]` applied at the class level. It overrides the controller-level authorization for the specific action it is placed on. For example, a `ProductsController` might have `[Authorize]` on the class but use `[AllowAnonymous]` on the `GetAll()` action so that anyone can browse products without logging in, while create, update, and delete operations still require authentication.

---

**Q6. What are the three NuGet packages required to implement JWT authentication in a .NET Web API?**
**Answer:** The three required NuGet packages are `Microsoft.AspNetCore.Authentication.JwtBearer`, which provides the JWT bearer authentication middleware for validating tokens; `System.IdentityModel.Tokens.Jwt`, which provides classes for creating and reading JWT tokens; and `BCrypt.Net-Next`, which is used for securely hashing and verifying user passwords before storing them or comparing them during login.

---

## 🟡 Medium Level

**Q7. Explain the complete JWT authentication flow from login to accessing a protected endpoint.**
**Answer:** The JWT authentication flow involves five steps. First, the user sends their credentials (username and password) to the login endpoint. Second, the server validates the credentials against the database — it verifies the password hash using BCrypt and checks that the account is active. Third, if validation succeeds, the server generates a signed JWT token containing the user's ID, username, role, and expiration time, and returns it to the client. Fourth, the client stores the token and sends it in the `Authorization` header as `Bearer <token>` with every subsequent request. Fifth, the server validates the token on each request by checking the signature, issuer, audience, and expiration — if valid, it processes the request; if invalid or expired, it returns 401 Unauthorized.

---

**Q8. What is Role-Based Authorization and how is it applied in ASP.NET Core Web API?**
**Answer:** Role-Based Authorization is a security mechanism that restricts access to endpoints based on the roles assigned to a user. Roles are embedded in the JWT token as claims when the token is generated. In ASP.NET Core, roles are applied using the `[Authorize(Roles = "RoleName")]` attribute. You can restrict an endpoint to a single role (`[Authorize(Roles = "Admin")]`), allow multiple roles by comma-separating them (`[Authorize(Roles = "Admin,Manager")]`), or define role requirements through named policies in `Program.cs`. Common roles in a Web API include Admin, Manager, and User, each with different levels of access.

---

**Q9. What is the purpose of BCrypt in the authentication process?**
**Answer:** BCrypt is a password hashing algorithm used to securely store user passwords. When a user registers, BCrypt hashes the plain-text password using `BCrypt.Net.BCrypt.HashPassword(password)` and the resulting hash is stored in the database — the plain-text password is never stored. When a user logs in, the provided password is compared to the stored hash using `BCrypt.Net.BCrypt.Verify(inputPassword, storedHash)` — this comparison is done without reversing the hash. BCrypt is preferred over simple encryption because each hash includes a random salt, making it highly resistant to rainbow table and brute-force attacks.

---

**Q10. What is Policy-Based Authorization and how does it differ from Role-Based Authorization?**
**Answer:** Policy-Based Authorization is a more flexible and fine-grained authorization mechanism compared to Role-Based Authorization. While Role-Based Authorization simply checks if the user belongs to a named role, Policy-Based Authorization allows you to define complex rules using requirements and handlers. A policy can combine multiple conditions — for example, requiring a specific role AND a specific claim, or checking a custom business rule like minimum age. Policies are defined in `Program.cs` using `builder.Services.AddAuthorization(options => options.AddPolicy("PolicyName", policy => ...))` and applied to endpoints using `[Authorize(Policy = "PolicyName")]`.

---

**Q11. What is CORS and why is it important in a Web API?**
**Answer:** CORS stands for Cross-Origin Resource Sharing. It is a browser security mechanism that controls whether a web application running at one origin (domain) is allowed to make requests to a Web API running at a different origin. By default, browsers block such cross-origin requests for security reasons. In a Web API, CORS must be explicitly configured to allow front-end applications running on different domains to call the API. In .NET Core, CORS is configured in `Program.cs` using `builder.Services.AddCors()` and enabled in the middleware pipeline using `app.UseCors()`. For development, you can allow all origins, but in production you should restrict to specific trusted domains.

---

**Q12. What is the purpose of the `Issuer`, `Audience`, and `Secret` fields in JWT configuration?**
**Answer:** These three fields are part of the JWT token's validation parameters. The `Issuer` identifies who created and signed the token — it is usually the API application name. The `Audience` identifies the intended recipients of the token — it is usually the client application or user base. The `Secret` is a private key used to cryptographically sign the token, ensuring that it has not been tampered with. When a token arrives at the server, the server validates that the `Issuer` and `Audience` match the expected values and that the signature was created with the correct secret key. If any of these fail validation, the token is rejected.

---

## 🔴 Hard Level

**Q13. What is the difference between `401 Unauthorized` and `403 Forbidden` HTTP status codes in the context of authentication and authorization?**
**Answer:** These two status codes represent different failure scenarios in security. A `401 Unauthorized` response means the request was made without valid authentication credentials — either no token was provided, the token is expired, or the token signature is invalid. In essence, the server cannot identify who is making the request. A `403 Forbidden` response means the user is authenticated (the server knows who they are) but they do not have sufficient permissions to access the requested resource. For example, a regular user trying to access an admin-only endpoint would receive a 403. The key distinction is: 401 means "I don't know who you are," while 403 means "I know who you are, but you are not allowed here."

---

**Q14. What is a Refresh Token and why is it needed alongside an Access Token?**
**Answer:** A Refresh Token is a long-lived token used to obtain a new Access Token when the current Access Token expires, without requiring the user to log in again. Access Tokens are intentionally short-lived (typically 15 to 60 minutes) to limit the damage if they are stolen, because they cannot be revoked once issued. However, short-lived tokens create a poor user experience if users are forced to re-authenticate frequently. The Refresh Token solves this by being stored securely (typically in an HTTP-only cookie to prevent JavaScript access) and sent to a dedicated `/refresh-token` endpoint. The server validates the Refresh Token, revokes it, and issues a new Access Token and a new Refresh Token. Refresh Tokens can be revoked by the server, giving control over active sessions.

---

**Q15. Why should JWT secrets never be committed to source control, and what are the recommended alternatives?**
**Answer:** JWT secrets are cryptographic keys used to sign tokens. If a secret is committed to a public or shared source repository, any person who gains access to the repository can use that secret to forge valid JWT tokens, effectively impersonating any user in the system including administrators. This is a critical security vulnerability. The recommended alternatives are using environment variables, which keep secrets outside the codebase entirely; using Azure Key Vault or AWS Secrets Manager for cloud-hosted APIs, which provide secure, access-controlled secret storage with auditing; or using .NET User Secrets during local development, which stores secrets in a file outside the project directory. The `appsettings.json` should only contain placeholder values, and the real secrets should be injected at runtime through the hosting environment.

---

**Q16. What is the Principle of Least Privilege and how does it apply to Role-Based Authorization in a Web API?**
**Answer:** The Principle of Least Privilege states that a user, system, or component should be granted only the minimum level of access required to perform their legitimate function — nothing more. In Web API Role-Based Authorization, this means assigning users the most restrictive role that still allows them to do their job. For example, a user who only reads product data should be assigned a "User" role with read-only access and should not have access to create, update, or delete endpoints. An employee who manages products should be a "Manager" with write access, but not an "Admin" who can delete users or access system configuration. Applying this principle limits the damage caused by compromised accounts — if a regular user's token is stolen, the attacker can only do what a regular user can do, not what an admin can do.

---

---

# 2. MCQ – OPTIONS HORIZONTAL

---

## 🟢 Easy Level

**Q1. What does JWT stand for?**

1) Java Web Token &nbsp;&nbsp;&nbsp; 2) JSON Web Token &nbsp;&nbsp;&nbsp; 3) JavaScript Web Transfer &nbsp;&nbsp;&nbsp; 4) JSON Web Transfer

✅ **Answer: 2) JSON Web Token**

---

**Q2. Which HTTP header is used to send a JWT token with an API request?**

1) Content-Type &nbsp;&nbsp;&nbsp; 2) Accept &nbsp;&nbsp;&nbsp; 3) Authorization &nbsp;&nbsp;&nbsp; 4) X-Api-Key

✅ **Answer: 3) Authorization**

---

**Q3. What HTTP status code is returned when an unauthenticated user tries to access a protected endpoint?**

1) 403 Forbidden &nbsp;&nbsp;&nbsp; 2) 404 Not Found &nbsp;&nbsp;&nbsp; 3) 400 Bad Request &nbsp;&nbsp;&nbsp; 4) 401 Unauthorized

✅ **Answer: 4) 401 Unauthorized**

---

**Q4. Which attribute allows unauthenticated access to a specific action in an otherwise protected controller?**

1) [Anonymous] &nbsp;&nbsp;&nbsp; 2) [SkipAuthorize] &nbsp;&nbsp;&nbsp; 3) [AllowAnonymous] &nbsp;&nbsp;&nbsp; 4) [PublicAccess]

✅ **Answer: 3) [AllowAnonymous]**

---

**Q5. Which BCrypt method is used to hash a password before storing it?**

1) BCrypt.Encrypt() &nbsp;&nbsp;&nbsp; 2) BCrypt.HashPassword() &nbsp;&nbsp;&nbsp; 3) BCrypt.Encode() &nbsp;&nbsp;&nbsp; 4) BCrypt.Protect()

✅ **Answer: 2) BCrypt.HashPassword()**

---

**Q6. What does the `[Authorize]` attribute return when an authenticated user lacks the required role?**

1) 401 Unauthorized &nbsp;&nbsp;&nbsp; 2) 404 Not Found &nbsp;&nbsp;&nbsp; 3) 500 Internal Server Error &nbsp;&nbsp;&nbsp; 4) 403 Forbidden

✅ **Answer: 4) 403 Forbidden**

---

**Q7. What does CORS stand for?**

1) Cross-Origin Resource Sharing &nbsp;&nbsp;&nbsp; 2) Client-Origin Request System &nbsp;&nbsp;&nbsp; 3) Cross-Object Resource Service &nbsp;&nbsp;&nbsp; 4) Central Origin Routing System

✅ **Answer: 1) Cross-Origin Resource Sharing**

---

## 🟡 Medium Level

**Q8. Where in `Program.cs` must `app.UseAuthentication()` be placed relative to `app.UseAuthorization()`?**

1) After UseAuthorization() &nbsp;&nbsp;&nbsp; 2) The order does not matter &nbsp;&nbsp;&nbsp; 3) Before UseAuthorization() &nbsp;&nbsp;&nbsp; 4) After MapControllers()

✅ **Answer: 3) Before UseAuthorization()**

---

**Q9. Which JWT configuration field acts as the cryptographic key for signing and validating tokens?**

1) Issuer &nbsp;&nbsp;&nbsp; 2) Audience &nbsp;&nbsp;&nbsp; 3) ExpirationInMinutes &nbsp;&nbsp;&nbsp; 4) Secret

✅ **Answer: 4) Secret**

---

**Q10. Which attribute restricts an endpoint to users with the "Admin" role only?**

1) [Authorize(Policy = "Admin")] &nbsp;&nbsp;&nbsp; 2) [Authorize(Role = "Admin")] &nbsp;&nbsp;&nbsp; 3) [Authorize(Roles = "Admin")] &nbsp;&nbsp;&nbsp; 4) [RequireRole("Admin")]

✅ **Answer: 3) [Authorize(Roles = "Admin")]**

---

**Q11. In the `appsettings.json` JWT configuration, what does `Issuer` represent?**

1) The client application consuming the API &nbsp;&nbsp;&nbsp; 2) The database server &nbsp;&nbsp;&nbsp; 3) The token expiration time &nbsp;&nbsp;&nbsp; 4) The application that created and signed the token

✅ **Answer: 4) The application that created and signed the token**

---

**Q12. Which method in `Program.cs` is used to define a named authorization policy?**

1) builder.Services.AddAuthentication() &nbsp;&nbsp;&nbsp; 2) builder.Services.AddAuthorization() &nbsp;&nbsp;&nbsp; 3) app.UseAuthorization() &nbsp;&nbsp;&nbsp; 4) app.MapControllers()

✅ **Answer: 2) builder.Services.AddAuthorization()**

---

**Q13. What is the purpose of `ClaimTypes.NameIdentifier` in a JWT token?**

1) It stores the user's display name &nbsp;&nbsp;&nbsp; 2) It stores the user's unique ID &nbsp;&nbsp;&nbsp; 3) It stores the token expiration &nbsp;&nbsp;&nbsp; 4) It stores the user's email address

✅ **Answer: 2) It stores the user's unique ID**

---

**Q14. Which CORS policy option should be used in production instead of `AllowAnyOrigin()`?**

1) AllowAllOrigins() &nbsp;&nbsp;&nbsp; 2) DisableCors() &nbsp;&nbsp;&nbsp; 3) WithOrigins("https://myapp.com") &nbsp;&nbsp;&nbsp; 4) AllowCredentials()

✅ **Answer: 3) WithOrigins("https://myapp.com")**

---

## 🔴 Hard Level

**Q15. Why is the `ClockSkew` set to `TimeSpan.Zero` in JWT token validation parameters?**

1) It disables token expiration entirely &nbsp;&nbsp;&nbsp; 2) It removes the default 5-minute tolerance so tokens expire exactly when they should &nbsp;&nbsp;&nbsp; 3) It speeds up token validation &nbsp;&nbsp;&nbsp; 4) It sets the token lifetime to zero minutes

✅ **Answer: 2) It removes the default 5-minute tolerance so tokens expire exactly when they should**

---

**Q16. What is the security advantage of storing a Refresh Token in an HTTP-only cookie over storing it in browser localStorage?**

1) HTTP-only cookies are larger and can store more data &nbsp;&nbsp;&nbsp; 2) HTTP-only cookies are faster to send &nbsp;&nbsp;&nbsp; 3) HTTP-only cookies cannot be accessed by JavaScript, protecting against XSS attacks &nbsp;&nbsp;&nbsp; 4) HTTP-only cookies bypass CORS checks

✅ **Answer: 3) HTTP-only cookies cannot be accessed by JavaScript, protecting against XSS attacks**

---

**Q17. What happens to a user's refresh tokens when `ChangePasswordAsync` is called in the authentication service?**

1) They remain active so the user stays logged in &nbsp;&nbsp;&nbsp; 2) Only the current device's token is revoked &nbsp;&nbsp;&nbsp; 3) They are extended by 7 days for security &nbsp;&nbsp;&nbsp; 4) All refresh tokens are revoked, forcing the user to log in again on all devices

✅ **Answer: 4) All refresh tokens are revoked, forcing the user to log in again on all devices**

---

**Q18. What type of authorization handler is used to implement custom requirements like `MinimumAgeRequirement`?**

1) IAuthorizationPolicy &nbsp;&nbsp;&nbsp; 2) IAuthorizationFilter &nbsp;&nbsp;&nbsp; 3) IAuthorizationHandler &nbsp;&nbsp;&nbsp; 4) IClaimsHandler

✅ **Answer: 3) IAuthorizationHandler**

---

---

# 3. MCQ – OPTIONS VERTICAL

---

## 🟢 Easy Level

**Q1. What is the correct format for sending a JWT token in the Authorization header?**

1) Token eyJhbGci...

2) JWT eyJhbGci...

3) Bearer eyJhbGci...

4) Basic eyJhbGci...

✅ **Answer: 3) Bearer eyJhbGci...**

---

**Q2. Which command installs the JWT Bearer authentication package?**

1) dotnet add package Microsoft.AspNetCore.Jwt

2) dotnet add package JwtBearer.AspNetCore

3) dotnet add package System.Security.Jwt

4) dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer

✅ **Answer: 4) dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer**

---

**Q3. What is the first step in the JWT authentication flow?**

1) The server generates a token

2) The client stores the token

3) The user sends credentials to the login endpoint

4) The client sends the token with each request

✅ **Answer: 3) The user sends credentials to the login endpoint**

---

**Q4. What does the `Audience` field in JWT configuration represent?**

1) The server that validates the token

2) The database that stores the token

3) The admin user of the application

4) The intended recipients or client applications of the token

✅ **Answer: 4) The intended recipients or client applications of the token**

---

**Q5. Which HTTP status code is returned when an authenticated user is denied access due to insufficient permissions?**

1) 401 Unauthorized

2) 404 Not Found

3) 403 Forbidden

4) 400 Bad Request

✅ **Answer: 3) 403 Forbidden**

---

**Q6. Which method is used to verify a user's password against its BCrypt hash during login?**

1) BCrypt.Compare()

2) BCrypt.Decrypt()

3) BCrypt.Match()

4) BCrypt.Verify()

✅ **Answer: 4) BCrypt.Verify()**

---

## 🟡 Medium Level

**Q7. Where should the JWT secret key be stored in a production environment?**

1) Directly in appsettings.json committed to source control

2) In the database Users table

3) In environment variables or a secrets management service like Azure Key Vault

4) In the JWT token itself

✅ **Answer: 3) In environment variables or a secrets management service like Azure Key Vault**

---

**Q8. Which of the following best describes Policy-Based Authorization?**

1) It only checks if the user belongs to a named role

2) It defines flexible, complex access rules combining roles, claims, and custom requirements

3) It replaces the need for authentication entirely

4) It is used only for public endpoints

✅ **Answer: 2) It defines flexible, complex access rules combining roles, claims, and custom requirements**

---

**Q9. What is the recommended lifetime for an Access Token in a production API?**

1) 7 days to reduce re-authentication frequency

2) 30 days for better user experience

3) Never expire — use long-lived tokens

4) 15 to 60 minutes to limit exposure if the token is stolen

✅ **Answer: 4) 15 to 60 minutes to limit exposure if the token is stolen**

---

**Q10. Which class is used to define a custom authorization policy requirement?**

1) IAuthorizationPolicy

2) IAuthorizationRequirement

3) ClaimRequirement

4) PolicyHandler

✅ **Answer: 2) IAuthorizationRequirement**

---

**Q11. In which file are JWT authentication settings like Issuer, Audience, and Secret typically stored in development?**

1) Program.cs

2) launchSettings.json

3) appsettings.json

4) Controllers/AuthController.cs

✅ **Answer: 3) appsettings.json**

---

**Q12. What does `[Authorize(Roles = "Admin,Manager")]` mean when applied to an action?**

1) The user must have both Admin AND Manager roles simultaneously

2) Only Admin users can access; Manager is ignored

3) Users who have either the Admin role OR the Manager role can access the endpoint

4) The policy named "Admin,Manager" must be satisfied

✅ **Answer: 3) Users who have either the Admin role OR the Manager role can access the endpoint**

---

## 🔴 Hard Level

**Q13. Why is it considered a security risk to store JWT tokens in browser `localStorage`?**

1) localStorage is too small to store JWT tokens

2) localStorage is cleared on every page refresh, causing session loss

3) localStorage data can be read by any JavaScript on the page, making tokens vulnerable to XSS attacks

4) localStorage does not support string values

✅ **Answer: 3) localStorage data can be read by any JavaScript on the page, making tokens vulnerable to XSS attacks**

---

**Q14. What is the role of `IAuthorizationHandler` in a custom authorization policy?**

1) It defines the data annotations for model validation

2) It maps controller routes to action methods

3) It generates the JWT token with user claims

4) It contains the logic that evaluates whether a custom requirement is satisfied for a given user

✅ **Answer: 4) It contains the logic that evaluates whether a custom requirement is satisfied for a given user**

---

**Q15. When `ValidateLifetime = true` is set in JWT token validation parameters, what happens when an expired token is received?**

1) The server automatically issues a new token

2) The server accepts the token but adds an expiry warning header

3) The token is rejected and the request receives a 401 Unauthorized response

4) The server checks the refresh token cookie and renews automatically

✅ **Answer: 3) The token is rejected and the request receives a 401 Unauthorized response**

---

**Q16. What is the security purpose of including the `Jti` (JWT ID) claim in a token?**

1) It stores the user's job title in the token

2) It provides a unique identifier for each token, enabling token revocation and preventing replay attacks

3) It replaces the need for a token secret key

4) It defines the token's signing algorithm

✅ **Answer: 2) It provides a unique identifier for each token, enabling token revocation and preventing replay attacks**

---

---

# 4. CODE-BASED MCQ (Question in Code, Options in Normal Text)

---

## 🟢 Easy Level

**Q1. What does the following attribute on a controller action do?**
```csharp
[HttpDelete("{id}")]
[Authorize(Roles = "Admin")]
public async Task<IActionResult> DeleteProduct(int id)
```

1) It allows any authenticated user to delete a product

2) It restricts deletion to users with the "Admin" role only

3) It allows only unauthenticated users to call this endpoint

4) It requires both "Admin" and "User" roles to delete

✅ **Answer: 2) It restricts deletion to users with the "Admin" role only**

---

**Q2. What does the following controller-level attribute mean?**
```csharp
[ApiController]
[Route("api/[controller]")]
[Authorize]
public class OrdersController : ControllerBase
```

1) Only the first action in the controller requires authentication

2) Authentication is optional for all actions in this controller

3) Every action in this controller requires the user to be authenticated

4) The controller is accessible only in the Development environment

✅ **Answer: 3) Every action in this controller requires the user to be authenticated**

---

**Q3. What HTTP status code will the following endpoint return if called without a valid JWT token?**
```csharp
[HttpGet]
[Authorize]
public IActionResult GetProfile()
{
    return Ok("User profile data");
}
```

1) 200 OK

2) 404 Not Found

3) 403 Forbidden

4) 401 Unauthorized

✅ **Answer: 4) 401 Unauthorized**

---

**Q4. What does the following Postman configuration test?**
```
Method: POST
URL: https://localhost:5053/api/auth/login
Body:
{
  "username": "john",
  "password": "password123"
}
```

1) It registers a new user with the given credentials

2) It deletes the user account for "john"

3) It sends login credentials to authenticate the user and receive a JWT token

4) It changes the password for user "john"

✅ **Answer: 3) It sends login credentials to authenticate the user and receive a JWT token**

---

**Q5. What does the following line retrieve from the JWT token in a controller?**
```csharp
var userId = User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
```

1) The user's display name

2) The user's email address

3) The user's unique ID stored in the token claims

4) The user's role stored in the token

✅ **Answer: 3) The user's unique ID stored in the token claims**

---

## 🟡 Medium Level

**Q6. What is the result of the following CORS configuration in production?**
```csharp
options.AddPolicy("Production", policy =>
{
    policy.WithOrigins("https://myapp.com", "https://www.myapp.com")
          .AllowAnyMethod()
          .AllowAnyHeader()
          .AllowCredentials();
});
```

1) All origins are allowed to call the API in production

2) Only requests from `myapp.com` and `www.myapp.com` are permitted; all others are blocked

3) The API blocks all cross-origin requests including from myapp.com

4) The API allows only GET requests from myapp.com

✅ **Answer: 2) Only requests from `myapp.com` and `www.myapp.com` are permitted; all others are blocked**

---

**Q7. What does the following code in `Program.cs` configure?**
```csharp
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("RequireAdminRole", policy =>
        policy.RequireRole("Admin"));
});
```

1) It creates a new role called "RequireAdminRole" in the database

2) It registers a named authorization policy that requires users to have the "Admin" role

3) It automatically assigns the "Admin" role to all new users

4) It disables authorization for the Admin role

✅ **Answer: 2) It registers a named authorization policy that requires users to have the "Admin" role**

---

**Q8. What is the purpose of the following code in `Program.cs`?**
```csharp
app.UseAuthentication();
app.UseAuthorization();
```

1) These lines register controllers and map routes

2) These lines configure the database connection

3) These lines enable middleware that validates JWT tokens and checks user permissions on each request, in the correct order

4) These lines generate Swagger documentation for authentication endpoints

✅ **Answer: 3) These lines enable middleware that validates JWT tokens and checks user permissions on each request, in the correct order**

---

**Q9. What does the following JWT settings configuration control?**
```json
{
  "JwtSettings": {
    "ExpirationInMinutes": 60
  }
}
```

1) The time in minutes before a user is locked out after failed logins

2) How long the server waits before responding to a token request

3) The lifetime of the JWT access token — it becomes invalid after 60 minutes

4) The maximum number of simultaneous tokens a user can have

✅ **Answer: 3) The lifetime of the JWT access token — it becomes invalid after 60 minutes**

---

**Q10. What does this Postman request demonstrate?**
```
Method: POST
URL: https://localhost:5053/api/products
Headers:
  Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
  Content-Type: application/json
Body:
{
  "name": "New Product",
  "price": 99.99
}
```

1) A public GET request to retrieve a product

2) A login request to authenticate the user

3) An authenticated POST request that sends the JWT token in the header to access a protected create endpoint

4) A request to refresh the JWT token

✅ **Answer: 3) An authenticated POST request that sends the JWT token in the header to access a protected create endpoint**

---

## 🔴 Hard Level

**Q11. A developer sees a 401 error when calling a protected endpoint with a valid token. What is the most likely cause in the middleware pipeline?**
```csharp
app.UseHttpsRedirection();
app.UseAuthorization();      // ← Authorization before Authentication
app.UseAuthentication();
app.MapControllers();
```

1) The token has expired and needs to be refreshed

2) The user does not have the required role for the endpoint

3) `UseAuthorization()` is placed before `UseAuthentication()` — authentication must run first to establish identity before authorization can check permissions

4) `MapControllers()` needs to be placed before `UseAuthentication()`

✅ **Answer: 3) `UseAuthorization()` is placed before `UseAuthentication()` — authentication must run first to establish identity before authorization can check permissions**

---

**Q12. What will happen when the following endpoint is called by an authenticated user with the "User" role?**
```csharp
[HttpPut("{id}")]
[Authorize(Roles = "Admin,Manager")]
public async Task<IActionResult> UpdateProduct(int id, UpdateProductDto dto)
{
    return NoContent();
}
```

1) The user can update because they are authenticated

2) The server returns 401 Unauthorized

3) The server returns 403 Forbidden because "User" is not in the allowed roles "Admin" or "Manager"

4) The server returns 404 Not Found

✅ **Answer: 3) The server returns 403 Forbidden because "User" is not in the allowed roles "Admin" or "Manager"**

---

**Q13. What is the security problem with the following appsettings.json if it is committed to a public GitHub repository?**
```json
{
  "JwtSettings": {
    "Secret": "MyRealProductionSecret@#$Key2026!"
  }
}
```

1) The secret is too short to be valid for JWT signing

2) GitHub does not support JSON files

3) Anyone who reads the repository can use this secret to forge valid JWT tokens and impersonate any user including admins

4) The secret will expire after 30 days when pushed to GitHub

✅ **Answer: 3) Anyone who reads the repository can use this secret to forge valid JWT tokens and impersonate any user including admins**

---

**Q14. A developer is building a policy that requires a user to be in the "Manager" role AND have a specific "department" claim. Which approach is correct?**
```csharp
// Option A
options.AddPolicy("SeniorManager", policy =>
    policy.RequireRole("Manager")
          .RequireClaim("department"));

// Option B
[Authorize(Roles = "Manager")]
[Authorize(Roles = "department")]
public IActionResult GetReports() { }
```

1) Option B is correct — stacking Authorize attributes combines role and claim checks

2) Neither option is valid — claims cannot be used with roles

3) Option A is correct — policy-based authorization correctly combines a role requirement and a claim requirement in one named policy

4) Both options produce identical behavior

✅ **Answer: 3) Option A is correct — policy-based authorization correctly combines a role requirement and a claim requirement in one named policy**

---

---

# 5. CODE-BASED MCQ – Question in Code + Options in Code

---

## 🟢 Easy Level

---

**Q1. Which code correctly applies role-based authorization to restrict an endpoint to Admin users only?**

```csharp
// Goal: Only Admin role can delete a product
```

**1)**
```csharp
[HttpDelete("{id}")]
[AllowAnonymous]
public IActionResult DeleteProduct(int id) => NoContent();
```

**2)**
```csharp
[HttpDelete("{id}")]
[Authorize(Roles = "Admin")]
public IActionResult DeleteProduct(int id) => NoContent();
```

**3)**
```csharp
[HttpDelete("{id}")]
[Authorize(Policy = "AllUsers")]
public IActionResult DeleteProduct(int id) => NoContent();
```

**4)**
```csharp
[HttpDelete("{id}")]
public IActionResult DeleteProduct(int id) => NoContent();
```

✅ **Answer: 2)**
```csharp
[HttpDelete("{id}")]
[Authorize(Roles = "Admin")]  // Only users with the "Admin" role can call this ✅
public IActionResult DeleteProduct(int id) => NoContent();
```

---

**Q2. Which Postman setup correctly sends a JWT token to call a protected endpoint?**

```
# Goal: Call GET /api/orders with authentication
# Token: eyJhbGciOiJIUzI1NiIs...
```

**1)**
```
Method: GET
URL: https://localhost:5053/api/orders
Body: { "token": "eyJhbGciOiJIUzI1NiIs..." }
```

**2)**
```
Method: GET
URL: https://localhost:5053/api/orders?token=eyJhbGciOiJIUzI1NiIs...
```

**3)**
```
Method: GET
URL: https://localhost:5053/api/orders
Headers: Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

**4)**
```
Method: POST
URL: https://localhost:5053/api/orders
Headers: Token: eyJhbGciOiJIUzI1NiIs...
```

✅ **Answer: 3)**
```
Method: GET
URL: https://localhost:5053/api/orders
Headers: Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
// JWT tokens go in the Authorization header with "Bearer " prefix ✅
// NOT in the body or query string
```

---

**Q3. Which code correctly allows public access to `GetAll` while requiring authentication for `Create`?**

```csharp
// Goal: GetAll is public, Create requires login
[ApiController]
[Route("api/[controller]")]
[Authorize]
public class ProductsController : ControllerBase
```

**1)**
```csharp
[HttpGet]
[Authorize]
public IActionResult GetAll() => Ok();

[HttpPost]
public IActionResult Create() => Ok();
```

**2)**
```csharp
[HttpGet]
[AllowAnonymous]
public IActionResult GetAll() => Ok();

[HttpPost]
[Authorize]
public IActionResult Create() => Ok();
```

**3)**
```csharp
[HttpGet]
public IActionResult GetAll() => Ok();

[HttpPost]
[AllowAnonymous]
public IActionResult Create() => Ok();
```

**4)**
```csharp
[HttpGet]
[AllowAnonymous]
public IActionResult GetAll() => Ok();

[HttpPost]
[AllowAnonymous]
public IActionResult Create() => Ok();
```

✅ **Answer: 2)**
```csharp
[HttpGet]
[AllowAnonymous]   // Overrides class-level [Authorize] — anyone can call GetAll ✅
public IActionResult GetAll() => Ok();

[HttpPost]
[Authorize]        // Redundant but explicit — requires authentication ✅
public IActionResult Create() => Ok();
```

---

**Q4. Which code correctly registers a Postman request to log in and receive a JWT token?**

```
# Goal: Send login credentials to POST /api/auth/login
```

**1)**
```
Method: GET
URL: https://localhost:5053/api/auth/login
Body: none
```

**2)**
```
Method: DELETE
URL: https://localhost:5053/api/auth/login
Body: { "username": "john", "password": "pass123" }
```

**3)**
```
Method: POST
URL: https://localhost:5053/api/auth/login
Headers: Content-Type: application/json
Body: { "username": "john", "password": "pass123" }
```

**4)**
```
Method: PUT
URL: https://localhost:5053/api/auth/token
Body: { "user": "john" }
```

✅ **Answer: 3)**
```
Method: POST                               // Login is always POST (sends credentials)
URL: https://localhost:5053/api/auth/login
Headers: Content-Type: application/json   // Body is JSON
Body: { "username": "john", "password": "pass123" }
// Response will contain the JWT token to use in subsequent requests ✅
```

---

**Q5. Which code correctly reads the current user's role from the JWT token inside a controller action?**

```csharp
// Goal: Get the authenticated user's role from token claims
```

**1)**
```csharp
var role = Request.Headers["Role"].ToString();
```

**2)**
```csharp
var role = User.FindFirst(ClaimTypes.Name)?.Value;
```

**3)**
```csharp
var role = HttpContext.Session.GetString("UserRole");
```

**4)**
```csharp
var role = User.FindFirst(ClaimTypes.Role)?.Value;
```

✅ **Answer: 4)**
```csharp
var role = User.FindFirst(ClaimTypes.Role)?.Value;
// ClaimTypes.Role is the correct claim type for user roles ✅
// User.FindFirst() reads claims that were embedded when the JWT was generated
// ClaimTypes.Name would return the username, not the role
```

---

## 🟡 Medium Level

---

**Q6. Which `Program.cs` code correctly configures JWT authentication middleware?**

```csharp
// Goal: Add JWT Bearer authentication to the pipeline
```

**1)**
```csharp
builder.Services.AddAuthentication()
    .AddCookie();
var app = builder.Build();
app.UseAuthentication();
```

**2)**
```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidIssuer = builder.Configuration["JwtSettings:Issuer"],
            ValidAudience = builder.Configuration["JwtSettings:Audience"],
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes(builder.Configuration["JwtSettings:Secret"]))
        };
    });
var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();
```

**3)**
```csharp
builder.Services.AddJwt(builder.Configuration["JwtSettings:Secret"]);
var app = builder.Build();
app.UseJwtAuthentication();
```

**4)**
```csharp
var app = builder.Build();
app.UseAuthentication(JwtBearerDefaults.AuthenticationScheme);
```

✅ **Answer: 2)**
```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options => { ... });  // Correct service registration ✅
app.UseAuthentication();   // Must come before UseAuthorization ✅
app.UseAuthorization();
```

---

**Q7. Which code correctly defines and applies a custom authorization policy?**

```csharp
// Goal: Create a policy that requires "Admin" role AND "email_confirmed" claim
```

**1)**
```csharp
// Program.cs
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("VerifiedAdmin", policy =>
        policy.RequireRole("Admin")
              .RequireClaim("email_confirmed", "true"));
});

// Controller
[Authorize(Policy = "VerifiedAdmin")]
public IActionResult AdminAction() => Ok();
```

**2)**
```csharp
// Program.cs
builder.Services.AddAuthorization();

// Controller
[Authorize(Roles = "Admin")]
[Authorize(Roles = "email_confirmed")]
public IActionResult AdminAction() => Ok();
```

**3)**
```csharp
// Program.cs
builder.Services.AddPolicy("VerifiedAdmin", p => p.RequireRole("Admin"));

// Controller
[RequirePolicy("VerifiedAdmin")]
public IActionResult AdminAction() => Ok();
```

**4)**
```csharp
// No Program.cs setup needed
[Authorize(Policy = "Admin", Claim = "email_confirmed")]
public IActionResult AdminAction() => Ok();
```

✅ **Answer: 1)**
```csharp
options.AddPolicy("VerifiedAdmin", policy =>
    policy.RequireRole("Admin")           // Must have Admin role ✅
          .RequireClaim("email_confirmed", "true")); // AND email must be confirmed ✅

[Authorize(Policy = "VerifiedAdmin")]     // Applied by policy name ✅
```

---

**Q8. Which code correctly registers the BCrypt migration for a seeded admin user in the DbContext?**

```csharp
// Goal: Seed an admin user with a hashed password
```

**1)**
```csharp
entity.HasData(new User
{
    Id = 1,
    Username = "admin",
    PasswordHash = "admin123",  // Plain text — insecure ❌
    Role = "Admin"
});
```

**2)**
```csharp
entity.HasData(new User
{
    Id = 1,
    Username = "admin",
    PasswordHash = BCrypt.Net.BCrypt.HashPassword("admin123"),  // Hashed ✅
    Role = "Admin",
    CreatedAt = DateTime.UtcNow,
    IsActive = true
});
```

**3)**
```csharp
entity.HasData(new User
{
    Id = 1,
    Username = "admin",
    PasswordHash = Convert.ToBase64String(Encoding.UTF8.GetBytes("admin123")), // Base64, not BCrypt ❌
    Role = "Admin"
});
```

**4)**
```csharp
entity.HasData(new User
{
    Id = 1,
    Username = "admin",
    Password = "admin123",  // Wrong property — stores plain text ❌
    Role = "Admin"
});
```

✅ **Answer: 2)**
```csharp
PasswordHash = BCrypt.Net.BCrypt.HashPassword("admin123")
// BCrypt generates a salted hash — even if the database is compromised,
// the plain-text password cannot be recovered ✅
// Plain text (option 1) and Base64 (option 3) are never acceptable for passwords
```

---

**Q9. Which CORS configuration correctly allows development (all origins) and restricts production to specific domains?**

```csharp
// Goal: AllowAll for dev, restrict to myapp.com for production
```

**1)**
```csharp
options.AddPolicy("AllowAll", policy =>
    policy.WithOrigins("https://myapp.com").AllowAnyMethod());

options.AddPolicy("Production", policy =>
    policy.AllowAnyOrigin().AllowAnyMethod().AllowAnyHeader());
```

**2)**
```csharp
options.AddPolicy("AllowAll", policy =>
    policy.AllowAnyOrigin().AllowAnyMethod().AllowAnyHeader());

options.AddPolicy("Production", policy =>
    policy.WithOrigins("https://myapp.com", "https://www.myapp.com")
          .AllowAnyMethod().AllowAnyHeader().AllowCredentials());
```

**3)**
```csharp
options.AddPolicy("AllowAll", policy =>
    policy.AllowAnyOrigin().AllowAnyMethod().AllowAnyHeader());
// No production policy defined
```

**4)**
```csharp
options.AddPolicy("AllowAll", policy =>
    policy.AllowAnyOrigin().AllowCredentials()); // Invalid — can't combine AllowAnyOrigin + AllowCredentials
```

✅ **Answer: 2)**
```csharp
options.AddPolicy("AllowAll", policy =>
    policy.AllowAnyOrigin()...);        // Dev: open for testing ✅

options.AddPolicy("Production", policy =>
    policy.WithOrigins("https://myapp.com", "https://www.myapp.com")
          .AllowAnyMethod().AllowAnyHeader().AllowCredentials()); // Prod: locked down ✅

// app.UseCors("AllowAll") in dev, app.UseCors("Production") in production
```

---

**Q10. Which code structure correctly uses a custom `MinimumAgeRequirement` in a controller?**

```csharp
// Setup in Program.cs and usage in controller
```

**1)**
```csharp
// Program.cs
builder.Services.AddAuthorization(options =>
    options.AddPolicy("Adult", policy =>
        policy.Requirements.Add(new MinimumAgeRequirement(18))));
builder.Services.AddSingleton<IAuthorizationHandler, MinimumAgeHandler>();

// Controller
[Authorize(Policy = "Adult")]
public IActionResult GetAdultContent() => Ok();
```

**2)**
```csharp
// Program.cs — no setup

// Controller
[Authorize(MinimumAge = 18)]
public IActionResult GetAdultContent() => Ok();
```

**3)**
```csharp
// Program.cs
builder.Services.AddPolicy("Adult", new MinimumAgeRequirement(18));

// Controller
[RequireAge(18)]
public IActionResult GetAdultContent() => Ok();
```

**4)**
```csharp
// Program.cs
builder.Services.AddAuthorization(options =>
    options.AddPolicy("Adult", policy => policy.RequireRole("Adult")));

// Controller
[Authorize(Roles = "Adult")]
public IActionResult GetAdultContent() => Ok();
```

✅ **Answer: 1)**
```csharp
// Program.cs
options.AddPolicy("Adult",
    policy => policy.Requirements.Add(new MinimumAgeRequirement(18))); // ✅
builder.Services.AddSingleton<IAuthorizationHandler, MinimumAgeHandler>(); // ✅

// Controller
[Authorize(Policy = "Adult")]  // Applied via policy name ✅
// The handler checks the user's DateOfBirth claim and evaluates the requirement
```

---

## 🔴 Hard Level

---

**Q11. A developer accidentally swaps the middleware order. Which version is broken and why?**

```csharp
// Version A
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();

// Version B
app.UseAuthorization();
app.UseAuthentication();
app.MapControllers();
```

**1)**
```csharp
// Version A is broken — Authentication must come after Authorization
```

**2)**
```csharp
// Version B is broken — UseAuthorization() runs before UseAuthentication()
// so when authorization tries to check permissions,
// no user identity has been established yet — all [Authorize] checks fail
```

**3)**
```csharp
// Both versions work identically — middleware order doesn't matter
```

**4)**
```csharp
// Version A is broken — MapControllers() must always come first
```

✅ **Answer: 2)**
```csharp
// Version B is BROKEN ❌
app.UseAuthorization();    // Runs first — no identity established yet
app.UseAuthentication();   // Too late — authorization already failed

// Version A is CORRECT ✅
app.UseAuthentication();   // Validates JWT → sets HttpContext.User
app.UseAuthorization();    // Checks HttpContext.User permissions
app.MapControllers();
```

---

**Q12. Which Refresh Token cookie configuration correctly follows security best practices?**

```csharp
// Goal: Store refresh token in a secure cookie
```

**1)**
```csharp
var cookieOptions = new CookieOptions
{
    HttpOnly = false,   // JavaScript can access
    Secure = false,     // Works over HTTP
    SameSite = SameSiteMode.None
};
Response.Cookies.Append("refreshToken", token, cookieOptions);
```

**2)**
```csharp
var cookieOptions = new CookieOptions
{
    HttpOnly = true,             // No JavaScript access — XSS protection ✅
    Secure = true,               // HTTPS only ✅
    SameSite = SameSiteMode.Strict,  // CSRF protection ✅
    Expires = DateTime.UtcNow.AddDays(7)
};
Response.Cookies.Append("refreshToken", token, cookieOptions);
```

**3)**
```csharp
Response.Headers["RefreshToken"] = token; // Token in response header — visible to JS
```

**4)**
```csharp
var cookieOptions = new CookieOptions { HttpOnly = true };
Response.Cookies.Append("refreshToken", token, cookieOptions);
// Missing Secure = true — token can be sent over plain HTTP ❌
```

✅ **Answer: 2)**
```csharp
HttpOnly = true         // JavaScript cannot read — protects against XSS ✅
Secure = true           // Sent only over HTTPS — protects against interception ✅
SameSite = Strict       // Not sent in cross-site requests — protects against CSRF ✅
Expires = +7 days       // Matches refresh token lifetime ✅
```

---

**Q13. Which code correctly revokes all tokens after a password change to force re-login on all devices?**

```csharp
// Goal: After password change, invalidate all active sessions
```

**1)**
```csharp
public async Task<bool> ChangePasswordAsync(int userId, ChangePasswordRequest request)
{
    var user = await _unitOfWork.Users.GetByIdAsync(userId);
    user.PasswordHash = BCrypt.Net.BCrypt.HashPassword(request.NewPassword);
    await _unitOfWork.SaveChangesAsync();
    // No token revocation — old tokens still work ❌
    return true;
}
```

**2)**
```csharp
public async Task<bool> ChangePasswordAsync(int userId, ChangePasswordRequest request)
{
    var user = await _unitOfWork.Users.GetByIdAsync(userId);
    if (!BCrypt.Net.BCrypt.Verify(request.CurrentPassword, user.PasswordHash))
        throw new UnauthorizedException("Current password is incorrect");

    user.PasswordHash = BCrypt.Net.BCrypt.HashPassword(request.NewPassword);
    await _unitOfWork.SaveChangesAsync();

    await _jwtService.RevokeAllUserTokensAsync(userId); // All sessions invalidated ✅
    return true;
}
```

**3)**
```csharp
public async Task<bool> ChangePasswordAsync(int userId, ChangePasswordRequest request)
{
    user.PasswordHash = request.NewPassword; // Plain text stored ❌
    await _unitOfWork.SaveChangesAsync();
    return true;
}
```

**4)**
```csharp
public async Task<bool> ChangePasswordAsync(int userId, ChangePasswordRequest request)
{
    await _jwtService.RevokeAllUserTokensAsync(userId);
    // Password never actually changed ❌
    return true;
}
```

✅ **Answer: 2)**
```csharp
// Verify current password first (security check) ✅
// Hash new password with BCrypt before storing ✅
// RevokeAllUserTokensAsync invalidates all active refresh tokens ✅
// Forces re-login on all devices — prevents use of pre-change tokens
```

---

**Q14. Which code correctly handles account lockout after multiple failed login attempts?**

```csharp
// Goal: Increment failed login counter and lock account if threshold exceeded
```

**1)**
```csharp
if (!BCrypt.Net.BCrypt.Verify(request.Password, user.PasswordHash))
    throw new UnauthorizedException("Invalid credentials");
// No lockout tracking ❌
```

**2)**
```csharp
if (!BCrypt.Net.BCrypt.Verify(request.Password, user.PasswordHash))
{
    user.IncrementFailedLogin();   // Tracks failed attempts ✅
    await _unitOfWork.SaveChangesAsync();
    throw new UnauthorizedException("Invalid email or password");
}
// Before this, also check:
if (user.IsLockedOut)
    throw new UnauthorizedException($"Account locked until {user.LockoutEnd}");
```

**3)**
```csharp
if (!BCrypt.Net.BCrypt.Verify(request.Password, user.PasswordHash))
{
    await _unitOfWork.Users.DeleteAsync(user.Id); // Deletes account on wrong password ❌
    throw new UnauthorizedException("Account removed");
}
```

**4)**
```csharp
if (request.Password != user.PasswordHash) // Plain text comparison ❌
    throw new UnauthorizedException("Invalid credentials");
```

✅ **Answer: 2)**
```csharp
// Check IsLockedOut BEFORE password verification ✅
// Increment failed login counter on each failed attempt ✅
// SaveChangesAsync persists the failed attempt to the database ✅
// The IncrementFailedLogin() method handles lockout logic internally
// On successful login: user.ResetFailedLogins() clears the counter
```

---

**Q15. Which code correctly demonstrates role-based access control across different endpoint levels?**

```csharp
// Goal: Public read, authenticated create, Manager/Admin update, Admin-only delete
```

**1)**
```csharp
[Authorize]
public class ProductsController : ControllerBase
{
    [HttpGet]    public IActionResult Get()    => Ok();
    [HttpPost]   public IActionResult Create() => Ok();
    [HttpPut]    public IActionResult Update() => Ok();
    [HttpDelete] public IActionResult Delete() => Ok();
    // All endpoints require login — no public access ❌
}
```

**2)**
```csharp
[ApiController]
[Route("api/[controller]")]
[Authorize]
public class ProductsController : ControllerBase
{
    [HttpGet]
    [AllowAnonymous]
    public IActionResult GetAll() => Ok();            // Public ✅

    [HttpPost]
    [Authorize]
    public IActionResult Create() => Ok();            // Authenticated only ✅

    [HttpPut("{id}")]
    [Authorize(Roles = "Admin,Manager")]
    public IActionResult Update(int id) => Ok();      // Admin or Manager ✅

    [HttpDelete("{id}")]
    [Authorize(Roles = "Admin")]
    public IActionResult Delete(int id) => NoContent(); // Admin only ✅
}
```

**3)**
```csharp
public class ProductsController : ControllerBase
{
    [HttpGet]    [AllowAnonymous]              public IActionResult GetAll()   => Ok();
    [HttpPost]   [AllowAnonymous]              public IActionResult Create()   => Ok();
    [HttpPut]    [AllowAnonymous]              public IActionResult Update()   => Ok();
    [HttpDelete] [AllowAnonymous]              public IActionResult Delete()   => Ok();
    // Everything is public — no authorization at all ❌
}
```

**4)**
```csharp
[Authorize(Roles = "Admin")]
public class ProductsController : ControllerBase
{
    [HttpGet]    public IActionResult GetAll() => Ok();
    [HttpPost]   public IActionResult Create() => Ok();
    [HttpPut]    public IActionResult Update() => Ok();
    [HttpDelete] public IActionResult Delete() => Ok();
    // All endpoints require Admin — even reading is restricted ❌
}
```

✅ **Answer: 2)**
```csharp
[AllowAnonymous]              → GET    — public, no login needed ✅
[Authorize]                   → POST   — must be logged in ✅
[Authorize(Roles="Admin,Manager")] → PUT — elevated roles required ✅
[Authorize(Roles="Admin")]    → DELETE — most restrictive, Admin only ✅
// Layered security: least privilege applied per operation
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

*Chapter: Authentication & Authorization (JWT, Role/Policy-Based) | Pages: Introduction to Auth · Implementing JWT · Role & Policy Based Authorization*
*Course: .NET Core Web API | Generated: May 2026*
