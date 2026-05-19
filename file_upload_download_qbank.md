# File Upload and Download in Web API – Question Bank
### Chapter: File Upload and Download in Web API | Pages: Uploading Files · Downloading Files

---

# 1. DESCRIPTIVE TYPE (with Answers)

---

## 🟢 Easy Level

**Q1. What is `IFormFile` in ASP.NET Core?**
**Answer:** `IFormFile` is an interface in ASP.NET Core that represents a file sent with an HTTP multipart/form-data request, providing access to properties like `FileName`, `Length`, `ContentType`, and `OpenReadStream()`. It is the standard way to receive uploaded files in controller actions via dependency injection or method parameters.

---

**Q2. What is the purpose of the `wwwroot/uploads` directory in a file upload setup?**
**Answer:** The `wwwroot/uploads` directory is the designated folder inside the web root where uploaded files are physically stored on the server. Since `app.UseStaticFiles()` serves content from `wwwroot`, files placed there are also accessible via a public URL like `/uploads/filename.jpg`.

---

**Q3. What is file streaming in the context of file downloads?**
**Answer:** File streaming is a technique in ASP.NET Core where a file is sent to the client in small chunks rather than loading the entire file into memory at once. It reduces RAM usage significantly for large files and allows the transfer to begin while the file is still being read from disk.

---

**Q4. What is a Content-Type (MIME type) and why is it important in file downloads?**
**Answer:** A Content-Type, also called a MIME type, is an HTTP response header that tells the browser what kind of data is being sent — for example, `application/pdf` for PDFs or `image/jpeg` for JPEG images. Setting the correct Content-Type ensures the browser handles the file appropriately, either displaying it inline or triggering a download prompt.

---

**Q5. What is the difference between `Content-Disposition: attachment` and `Content-Disposition: inline`?**
**Answer:** `Content-Disposition: attachment` forces the browser to download and save the file with a Save-As dialog, regardless of the file type. `Content-Disposition: inline` tells the browser to attempt to display the file directly in the browser window, which works for types like PDFs and images.

---

**Q6. Why is `Guid.NewGuid()` used when generating a filename for uploaded files?**
**Answer:** `Guid.NewGuid()` generates a globally unique identifier that is prepended to the original filename, ensuring no two uploaded files share the same storage path even when different users upload files with identical names. This prevents files from being overwritten and eliminates naming collisions on the server.

---

## 🟡 Medium Level

**Q7. How is file type validation implemented in ASP.NET Core for uploaded files?**
**Answer:** File type validation typically involves three layers. First, the file extension is extracted using `Path.GetExtension()` and checked against an allowed list. Second, the MIME type from `file.ContentType` is cross-checked to ensure it matches the expected type for that extension. Third, and most securely, the file's magic bytes (first few bytes of the content) are read from the stream and compared against known binary signatures — for example, JPEG files always start with `0xFF 0xD8` — preventing attackers from bypassing validation by simply renaming a malicious file.

---

**Q8. Explain the two main ways to configure file upload size limits in ASP.NET Core.**
**Answer:** The first approach is global configuration in `Program.cs` using `builder.WebHost.ConfigureKestrel()` to set `MaxRequestBodySize`, and `builder.Services.Configure<FormOptions>()` to set `MultipartBodyLengthLimit` — these apply to all endpoints in the application. The second approach is per-endpoint configuration using the `[RequestSizeLimit(bytes)]` attribute on a specific action to set a custom limit, or `[DisableRequestSizeLimit]` to remove all limits for that endpoint; this is ideal when different endpoints need different file size constraints, such as an avatar upload vs. a large document upload.

---

**Q9. What is chunked file streaming and when should it be used?**
**Answer:** Chunked file streaming is a download technique where the file is read from disk in fixed-size buffers (typically 64KB) and each chunk is written directly to `Response.Body` followed by a `FlushAsync()` call, rather than reading the entire file at once. It should be used when serving large files (videos, archives, large datasets) where loading the full content into memory would exhaust server RAM, degrade performance, or cause timeouts for clients on slow connections.

---

**Q10. How does Range Request support enable resumable file downloads?**
**Answer:** When a client sends a `Range: bytes=startByte-endByte` HTTP header, the server reads only the requested byte range from the file using `fileStream.Seek(start, SeekOrigin.Begin)` and returns that slice with a `206 Partial Content` status code along with `Content-Range` and `Accept-Ranges: bytes` headers. This allows download managers and browsers to resume interrupted downloads by requesting only the missing bytes from where the download stopped, rather than restarting the entire transfer.

---

**Q11. What is the difference between returning a file using `File.ReadAllBytes()` versus `FileStream` in a download endpoint?**
**Answer:** `File.ReadAllBytes()` loads the complete file content into a byte array in memory before sending it to the client — this is simple but wasteful for large files since the entire file occupies server RAM during the transfer. Using `FileStream` with `FileMode.Open` returns a stream reference that ASP.NET Core reads and sends in chunks automatically, keeping memory usage constant and low regardless of file size. For small files, `ReadAllBytes` is acceptable, but `FileStream` is strongly preferred for any file larger than a few megabytes.

---

**Q12. How is Azure Blob Storage integrated for file uploads in ASP.NET Core?**
**Answer:** Integration starts by installing the `Azure.Storage.Blobs` NuGet package and adding the connection string, container name, and blob URL to `appsettings.json` bound to an `AzureStorageSettings` class via the Options Pattern. A service class `AzureBlobStorageService` is created that uses `BlobServiceClient` to get a `BlobContainerClient`, which in turn provides a `BlobClient` for the target blob name. The file is uploaded by opening a read stream from `IFormFile` and calling `blobClient.UploadAsync(stream, new BlobHttpHeaders { ContentType = file.ContentType })`, and the service is registered in `Program.cs` as a scoped dependency for use in controllers.

---

## 🔴 Hard Level

**Q13. Explain the complete file upload flow with validation in ASP.NET Core from request to storage.**
**Answer:** The flow begins when the client sends a `POST` request with `multipart/form-data` encoding containing the file, and ASP.NET Core binds it to an `IFormFile` parameter in the controller action. The first validation step checks `file == null || file.Length == 0` to reject empty submissions early. Next, the file extension is extracted with `Path.GetExtension()` and checked against an allowed list; the MIME type from `file.ContentType` is also verified to match the expected value for that extension. For maximum security, the first few bytes are read from `file.OpenReadStream()` and compared against known magic byte signatures to confirm the actual file format regardless of the extension. If all validations pass, the `wwwroot/uploads` folder is created with `Directory.CreateDirectory()`, a unique name is generated using `Guid.NewGuid()`, and the file is saved with `file.CopyToAsync(new FileStream(filePath, FileMode.Create))`. Finally, a `FileUploadResult` object containing the unique filename, public URL, size, and content type is returned as the API response.

---

**Q14. Explain how magic byte (file signature) validation works and why it is more secure than extension-only validation.**
**Answer:** Every file format has a unique sequence of bytes at the beginning of its binary content called a magic number or file signature — for example, JPEG files begin with `0xFF 0xD8`, PNG files with `0x89 0x50`, PDF files with `0x25 0x50`, and ZIP files with `0x50 0x4B`. Magic byte validation reads the first few bytes from the file's stream using `stream.ReadAsync(headerBytes, 0, 8)` and compares them to the expected signature for the claimed file type. Extension-only validation is insecure because a malicious user can rename a `.exe` or `.php` script to `image.jpg` and bypass the check entirely. Magic byte validation catches this because the binary content of the file does not change when the filename is renamed, meaning a disguised executable will not have JPEG byte signatures at its header. Combining extension validation, MIME type validation, and magic byte validation provides three independent layers of defense against malicious file uploads.

---

**Q15. Explain the complete implementation of Range Request support for resumable file downloads.**
**Answer:** The endpoint first checks whether the `Range` header exists in the request using `Request.Headers["Range"]`; if absent, the full file is returned normally. When the Range header is present (format: `bytes=start-end`), the header string is parsed by stripping `bytes=` and splitting on `-` to extract `start` and `end` byte positions. A `FileStream` is opened and `fileStream.Seek(start, SeekOrigin.Begin)` positions the read pointer at the requested offset. The response is configured with `StatusCode = 206` (Partial Content), the `Content-Range: bytes start-end/totalLength` header, `Accept-Ranges: bytes` to advertise range support, and `Content-Length` set to the partial segment size. Only the bytes from `start` to `end` are read into a buffer and written to `Response.Body`, so only the requested portion is transferred. This allows download clients to split a large file into parallel chunks or resume a failed download by requesting only the bytes that were not received in previous attempts.

---

**Q16. Explain how temporary token-based download links provide secure, time-limited file access.**
**Answer:** The first endpoint (`/generate-download-token/{fileName}`) creates a cryptographically random token using `Guid.NewGuid().ToString()`, sets an expiration time (e.g., 15 minutes from now), and stores the mapping `"download-token:{token}" → fileName` in a distributed cache using `await _cacheService.SetAsync(key, fileName, expiration)`, then returns the token and expiration time to the client. The second endpoint (`/download-with-token?token=...`) retrieves the filename from the cache using the token; if the cache returns null, the token has either expired or never existed, so a `400 Bad Request` is returned immediately. If valid, the file is streamed to the client and then the token is immediately deleted from the cache using `_cacheService.RemoveAsync()`, making it single-use — a replay of the same token will fail. This pattern protects sensitive files from direct URL guessing while avoiding the need for the download client to be authenticated with a full JWT token.

---

---

# 2. MCQ – OPTIONS HORIZONTAL

---

## 🟢 Easy Level

**Q1. Which interface represents an uploaded file in an ASP.NET Core controller action?**

1) IUploadedFile &nbsp;&nbsp;&nbsp; 2) IFormFile &nbsp;&nbsp;&nbsp; 3) IFileUpload &nbsp;&nbsp;&nbsp; 4) IHttpFile

✅ **Answer: 2) IFormFile**

---

**Q2. Which folder is conventionally used to store uploaded files for public access in ASP.NET Core?**

1) /uploads &nbsp;&nbsp;&nbsp; 2) /files &nbsp;&nbsp;&nbsp; 3) /storage &nbsp;&nbsp;&nbsp; 4) wwwroot/uploads

✅ **Answer: 4) wwwroot/uploads**

---

**Q3. Which HTTP method is typically used when uploading a file to a REST API endpoint?**

1) POST &nbsp;&nbsp;&nbsp; 2) GET &nbsp;&nbsp;&nbsp; 3) PUT &nbsp;&nbsp;&nbsp; 4) PATCH

✅ **Answer: 1) POST**

---

**Q4. Which attribute sets the maximum allowed request body size for a specific controller action?**

1) [MaxBodySize] &nbsp;&nbsp;&nbsp; 2) [FileLimit] &nbsp;&nbsp;&nbsp; 3) [RequestSizeLimit] &nbsp;&nbsp;&nbsp; 4) [UploadLimit]

✅ **Answer: 3) [RequestSizeLimit]**

---

**Q5. Which property of `IFormFile` returns the size of the uploaded file in bytes?**

1) Size &nbsp;&nbsp;&nbsp; 2) Length &nbsp;&nbsp;&nbsp; 3) FileSize &nbsp;&nbsp;&nbsp; 4) ByteCount

✅ **Answer: 2) Length**

---

**Q6. Which `IFormFile` method copies the uploaded file content to a target stream asynchronously?**

1) SaveAsync() &nbsp;&nbsp;&nbsp; 2) WriteAsync() &nbsp;&nbsp;&nbsp; 3) TransferAsync() &nbsp;&nbsp;&nbsp; 4) CopyToAsync()

✅ **Answer: 4) CopyToAsync()**

---

**Q7. Which `Program.cs` call enables serving static files from the `wwwroot` folder?**

1) app.UseStaticFiles() &nbsp;&nbsp;&nbsp; 2) app.UseFiles() &nbsp;&nbsp;&nbsp; 3) app.EnableStaticContent() &nbsp;&nbsp;&nbsp; 4) app.ServeStaticFiles()

✅ **Answer: 1) app.UseStaticFiles()**

---

## 🟡 Medium Level

**Q8. Which HTTP status code does a server return when responding to a Range request with partial file content?**

1) 200 &nbsp;&nbsp;&nbsp; 2) 204 &nbsp;&nbsp;&nbsp; 3) 206 &nbsp;&nbsp;&nbsp; 4) 416

✅ **Answer: 3) 206**

---

**Q9. What does `Content-Disposition: attachment` tell the browser when downloading a file?**

1) Forces the browser to download and save the file rather than display it

2) Compresses the file before sending it to the client &nbsp;&nbsp;&nbsp; 3) Displays the file inline in the browser window &nbsp;&nbsp;&nbsp; 4) Caches the file in the browser's local storage

✅ **Answer: 1) Forces the browser to download and save the file rather than display it**

---

**Q10. Which ASP.NET Core class automatically detects MIME types based on file extensions?**

1) MimeTypeResolver &nbsp;&nbsp;&nbsp; 2) ContentTypeDetector &nbsp;&nbsp;&nbsp; 3) MimeMapping &nbsp;&nbsp;&nbsp; 4) FileExtensionContentTypeProvider

✅ **Answer: 4) FileExtensionContentTypeProvider**

---

**Q11. Which magic byte sequence identifies a JPEG file?**

1) 0x89 0x50 &nbsp;&nbsp;&nbsp; 2) 0xFF 0xD8 &nbsp;&nbsp;&nbsp; 3) 0x25 0x50 &nbsp;&nbsp;&nbsp; 4) 0x50 0x4B

✅ **Answer: 2) 0xFF 0xD8**

---

**Q12. Which Azure SDK class is used to interact with a specific blob container?**

1) BlobFileClient &nbsp;&nbsp;&nbsp; 2) AzureStorageClient &nbsp;&nbsp;&nbsp; 3) BlobContainerClient &nbsp;&nbsp;&nbsp; 4) StorageContainerClient

✅ **Answer: 3) BlobContainerClient**

---

**Q13. What is the recommended chunk buffer size for streaming large file downloads?**

1) 64 KB (65536 bytes) &nbsp;&nbsp;&nbsp; 2) 1 KB (1024 bytes) &nbsp;&nbsp;&nbsp; 3) 1 MB (1048576 bytes) &nbsp;&nbsp;&nbsp; 4) 512 bytes

✅ **Answer: 1) 64 KB (65536 bytes)**

---

**Q14. Which attribute completely disables the request body size limit for a specific endpoint?**

1) [NoSizeLimit] &nbsp;&nbsp;&nbsp; 2) [UnlimitedUpload] &nbsp;&nbsp;&nbsp; 3) [RequestSizeLimit(long.MaxValue)] &nbsp;&nbsp;&nbsp; 4) [DisableRequestSizeLimit]

✅ **Answer: 4) [DisableRequestSizeLimit]**

---

## 🔴 Hard Level

**Q15. Why is magic byte validation more secure than extension-based file type validation?**

1) It checks the server antivirus scan results

2) It verifies the actual binary content signature, which cannot be changed by simply renaming the file extension

3) It validates the file against a cloud database of known file types &nbsp;&nbsp;&nbsp; 4) It checks the file's metadata embedded by the operating system

✅ **Answer: 2) It verifies the actual binary content signature, which cannot be changed by simply renaming the file extension**

---

**Q16. Which Azure Blob access type allows files to be accessed publicly by URL without authentication?**

1) PublicAccessType.None &nbsp;&nbsp;&nbsp; 2) PublicAccessType.Container &nbsp;&nbsp;&nbsp; 3) PublicAccessType.Private &nbsp;&nbsp;&nbsp; 4) PublicAccessType.Blob

✅ **Answer: 4) PublicAccessType.Blob**

---

**Q17. Which HTTP request header does a download client send to request a specific byte range of a file?**

1) Range &nbsp;&nbsp;&nbsp; 2) Content-Range &nbsp;&nbsp;&nbsp; 3) Byte-Request &nbsp;&nbsp;&nbsp; 4) Partial-Content

✅ **Answer: 1) Range**

---

**Q18. Which approach generates a secure, time-limited download link without requiring a full JWT token?**

1) Signing the filename with HMAC &nbsp;&nbsp;&nbsp; 2) Using a publicly guessable URL pattern &nbsp;&nbsp;&nbsp; 3) Temporary token stored in distributed cache with expiration &nbsp;&nbsp;&nbsp; 4) Embedding the JWT token inside the download URL

✅ **Answer: 3) Temporary token stored in distributed cache with expiration**

---

---

# 3. MCQ – OPTIONS VERTICAL

---

## 🟢 Easy Level

**Q1. Which property of `IFormFile` returns the original name of the file as uploaded by the client?**

1) Name

2) FileTitle

3) FilePath

4) FileName

✅ **Answer: 4) FileName**

---

**Q2. What does `app.UseStaticFiles()` enable in an ASP.NET Core application?**

1) Enables endpoint routing for API controllers

2) Enables serving of static files from the `wwwroot` folder via HTTP

3) Registers file upload middleware globally

4) Configures multipart form limits for the application

✅ **Answer: 2) Enables serving of static files from the `wwwroot` folder via HTTP**

---

**Q3. What is the primary purpose of prepending `Guid.NewGuid()` to an uploaded filename?**

1) To encrypt the file contents before saving

2) To validate the MIME type of the file

3) To generate a unique storage name and prevent filename collisions

4) To compress the file during storage

✅ **Answer: 3) To generate a unique storage name and prevent filename collisions**

---

**Q4. Which action result correctly returns a file stream as a downloadable response?**

1) return File(stream, contentType, fileName)

2) return Download(stream, fileName)

3) return SendFile(stream, contentType)

4) return Content(stream, contentType)

✅ **Answer: 1) return File(stream, contentType, fileName)**

---

**Q5. Which custom validation attribute is used to restrict allowed file extensions on a model property?**

1) [FileExtension]

2) [ValidExtension]

3) [PermittedExtension]

4) [AllowedExtensions]

✅ **Answer: 4) [AllowedExtensions]**

---

**Q6. What does `Content-Disposition: inline; filename=report.pdf` tell the browser?**

1) Forces the browser to trigger a download Save-As dialog

2) Tells the browser to display the file inside the browser window rather than downloading it

3) Sets the file as read-only during transmission

4) Compresses the file using the browser's built-in engine

✅ **Answer: 2) Tells the browser to display the file inside the browser window rather than downloading it**

---

## 🟡 Medium Level

**Q7. Which `FormOptions` property controls the maximum total size of a multipart form body?**

1) MultipartBodyLengthLimit

2) RequestBodyLimit

3) MaxFormBodySize

4) FormSizeLimit

✅ **Answer: 1) MultipartBodyLengthLimit**

---

**Q8. What does the `[FromForm]` attribute do when applied to a controller action parameter?**

1) Reads the value from the URL query string

2) Reads the value from the JSON request body

3) Reads the value from a multipart/form-data request, enabling file and field binding

4) Reads the value from the request cookies

✅ **Answer: 3) Reads the value from a multipart/form-data request, enabling file and field binding**

---

**Q9. Which HTTP response header carries the byte range information in a partial content response?**

1) Range-Start

2) Partial-Content

3) Content-Range

4) Accept-Ranges-Response

✅ **Answer: 3) Content-Range**

---

**Q10. What does `BlobContainerClient.CreateIfNotExistsAsync()` do in Azure Blob Storage integration?**

1) Deletes all blobs inside an existing container

2) Lists the blobs currently stored in the container

3) Downloads the most recently uploaded blob

4) Creates the Azure Blob container if it does not already exist, without throwing an error

✅ **Answer: 4) Creates the Azure Blob container if it does not already exist, without throwing an error**

---

**Q11. Which EPPlus method converts the in-memory Excel workbook into a byte array ready for download?**

1) package.GetAsByteArray()

2) package.ExportBytes()

3) package.ToStream()

4) package.Serialize()

✅ **Answer: 1) package.GetAsByteArray()**

---

**Q12. What is the purpose of `BlobHttpHeaders` when uploading a file to Azure Blob Storage?**

1) Adds authentication tokens to the blob request

2) Sets the access tier of the blob

3) Sets metadata like `ContentType` so the blob is served with the correct MIME type

4) Enables versioning for the uploaded blob

✅ **Answer: 3) Sets metadata like `ContentType` so the blob is served with the correct MIME type**

---

## 🔴 Hard Level

**Q13. What does `ZipArchiveMode.Create` do when constructing a `ZipArchive` object?**

1) Opens an existing ZIP file for reading entries

2) Creates a new in-memory ZIP archive where entries can be added and written

3) Updates an existing ZIP file without rebuilding it from scratch

4) Extracts all entries from a ZIP archive to a specified folder

✅ **Answer: 2) Creates a new in-memory ZIP archive where entries can be added and written**

---

**Q14. Why must file path inputs be sanitized before combining them with `WebRootPath`?**

1) To improve file read performance on the server

2) To convert filenames to a consistent lowercase format

3) To ensure the MIME type is resolved correctly

4) To prevent directory traversal attacks where a path like `../../appsettings.json` could expose sensitive files

✅ **Answer: 4) To prevent directory traversal attacks where a path like `../../appsettings.json` could expose sensitive files**

---

**Q15. Why is single-use token invalidation important after a successful file download?**

1) It triggers a cache warm-up for the next download request

2) It frees disk space used by the downloaded file

3) It prevents token replay attacks where the same link could be used multiple times by unauthorized users

4) It logs the download event in the audit database automatically

✅ **Answer: 3) It prevents token replay attacks where the same link could be used multiple times by unauthorized users**

---

**Q16. What does setting `Response.ContentLength` before streaming a file download enable on the client side?**

1) Lets the client calculate and display accurate download progress percentage

2) Instructs the browser to decompress the response body

3) Forces the browser to cache the file after download

4) Enables chunked transfer encoding on the HTTP connection

✅ **Answer: 1) Lets the client calculate and display accurate download progress percentage**

---

---

# 4. CODE-BASED MCQ (Question in Code, Options in Normal Text)

---

## 🟢 Easy Level

**Q1. What does the following guard check validate before processing an upload?**
```csharp
if (file == null || file.Length == 0)
    return BadRequest("No file uploaded");
```

1) That the file has a valid and permitted extension

2) That the file has been scanned for malware

3) That a file was actually received in the request and is not empty

4) That the file does not exceed the server size limit

✅ **Answer: 3) That a file was actually received in the request and is not empty**

---

**Q2. What is the primary purpose of the following filename generation approach?**
```csharp
var uniqueFileName = $"{Guid.NewGuid()}_{file.FileName}";
```

1) Prevents filename collisions when multiple users upload files with the same original name

2) Encrypts the filename for secure storage

3) Validates the file extension is in the allowed list

4) Compresses the filename to reduce directory listing size

✅ **Answer: 1) Prevents filename collisions when multiple users upload files with the same original name**

---

**Q3. What does the `"application/octet-stream"` content type tell the browser in this response?**
```csharp
return File(fileBytes, "application/octet-stream", fileName);
```

1) The file is a PDF document

2) The file is a plain text file

3) The file is structured XML data

4) The file is raw binary data and should be downloaded rather than rendered

✅ **Answer: 4) The file is raw binary data and should be downloaded rather than rendered**

---

**Q4. What browser behavior does the following header produce?**
```csharp
Response.Headers.Add("Content-Disposition", "inline; filename=report.pdf");
```

1) Forces an immediate Save-As download dialog for the file

2) Displays the file inside the browser window if the browser supports the file type

3) Prevents the browser from caching the response

4) Encrypts the response headers during transmission

✅ **Answer: 2) Displays the file inside the browser window if the browser supports the file type**

---

**Q5. What file size limit does the following attribute enforce on this endpoint?**
```csharp
[RequestSizeLimit(10485760)]
[HttpPost("upload")]
public async Task<IActionResult> UploadFile(IFormFile file) { }
```

1) 10 KB limit (10 × 1024 bytes)

2) 100 MB limit (100 × 1024 × 1024 bytes)

3) 10 MB limit (10 × 1024 × 1024 = 10,485,760 bytes)

4) 1 GB limit

✅ **Answer: 3) 10 MB limit (10 × 1024 × 1024 = 10,485,760 bytes)**

---

## 🟡 Medium Level

**Q6. What security limitation does the following extension-only validation have?**
```csharp
var ext = Path.GetExtension(file.FileName).ToLowerInvariant();
if (!allowedExtensions.Contains(ext))
    return BadRequest("Invalid file type");
```

1) It is too slow for production workloads

2) An attacker can bypass it by renaming a malicious file to an allowed extension like `.jpg`

3) It does not work correctly with PDF files

4) It blocks files with uppercase extensions regardless of content

✅ **Answer: 2) An attacker can bypass it by renaming a malicious file to an allowed extension like `.jpg`**

---

**Q7. What does the following global configuration set for the application?**
```csharp
builder.Services.Configure<FormOptions>(options =>
{
    options.MultipartBodyLengthLimit = 52428800;
});
```

1) Sets the maximum number of files allowed per upload request

2) Sets the timeout in milliseconds for file uploads

3) Sets the maximum size of any single uploaded file to 50 MB

4) Sets the total maximum multipart form body size to 50 MB (52,428,800 bytes)

✅ **Answer: 4) Sets the total maximum multipart form body size to 50 MB (52,428,800 bytes)**

---

**Q8. What does the following code verify about an uploaded file?**
```csharp
var header = new byte[2];
using var stream = file.OpenReadStream();
await stream.ReadAsync(header, 0, 2);
return header[0] == 0xFF && header[1] == 0xD8;
```

1) That the file's binary signature matches the JPEG magic bytes, regardless of its filename extension

2) That the file contains fewer than 2 bytes of content

3) That the file uses UTF-8 encoding in its header

4) That the first two bytes of the file are null values

✅ **Answer: 1) That the file's binary signature matches the JPEG magic bytes, regardless of its filename extension**

---

**Q9. What does passing `"images"` as the second argument to `UploadFileAsync` achieve?**
```csharp
var blobName = await _blobService.UploadFileAsync(file, "images");
```

1) Applies automatic image compression before the upload begins

2) Sets the blob access level to public images only

3) Organizes the uploaded blob under an `"images/"` path prefix inside the container

4) Validates that the uploaded file is an image before proceeding

✅ **Answer: 3) Organizes the uploaded blob under an `"images/"` path prefix inside the container**

---

**Q10. What does HTTP status code 206 in the following response indicate to the download client?**
```csharp
Response.StatusCode = 206;
Response.Headers.Add("Content-Range", $"bytes {start}-{end}/{fileInfo.Length}");
```

1) The file was not found on the server

2) The server is returning only a partial portion of the file as requested by the Range header

3) The file upload completed successfully

4) The client must authenticate before the download proceeds

✅ **Answer: 2) The server is returning only a partial portion of the file as requested by the Range header**

---

## 🔴 Hard Level

**Q11. What performance problem does the following chunked streaming pattern solve?**
```csharp
const int bufferSize = 1024 * 64;
var buffer = new byte[bufferSize];
using var fs = new FileStream(filePath, FileMode.Open);
int bytesRead;
while ((bytesRead = await fs.ReadAsync(buffer, 0, buffer.Length)) > 0)
{
    await Response.Body.WriteAsync(buffer, 0, bytesRead);
    await Response.Body.FlushAsync();
}
```

1) It avoids loading the entire file into server RAM, keeping memory usage constant regardless of file size

2) It automatically compresses each chunk before transmission

3) It validates each chunk's checksum before sending it

4) It adds retry logic for each chunk in case of network interruption

✅ **Answer: 1) It avoids loading the entire file into server RAM, keeping memory usage constant regardless of file size**

---

**Q12. What does `PublicAccessType.Blob` enable in the following Azure setup?**
```csharp
await containerClient.CreateIfNotExistsAsync(PublicAccessType.Blob);
```

1) Grants full storage account admin access

2) Allows anonymous public read access to individual blobs by URL without authentication

3) Enables automatic server-side encryption for all blobs

4) Restricts the container to private access only

✅ **Answer: 2) Allows anonymous public read access to individual blobs by URL without authentication**

---

**Q13. Why is the token deleted from cache immediately after a successful download in the following pattern?**
```csharp
var fileName = await _cacheService.GetAsync($"download-token:{token}");
// ... stream file to client ...
await _cacheService.RemoveAsync($"download-token:{token}");
```

1) To reduce cache memory consumption after use

2) To re-trigger a fresh token generation for the same file

3) To make the token single-use and prevent unauthorized replay of the same download link

4) To log the completed download event to the audit trail database

✅ **Answer: 3) To make the token single-use and prevent unauthorized replay of the same download link**

---

**Q14. What design pattern does the following multi-format report export implement?**
```csharp
return format.ToLower() switch
{
    "csv"   => GenerateCsvReport(data),
    "excel" => GenerateExcelReport(data),
    "pdf"   => GeneratePdfReport(data),
    _       => BadRequest("Invalid format")
};
```

1) Strategy pattern — different output generation methods are selected based on the requested format parameter

2) Factory pattern — a new report service instance is created per format type

3) Observer pattern — format listeners are notified when data changes

4) Template Method pattern — a base report class defines the generation structure

✅ **Answer: 1) Strategy pattern — different output generation methods are selected based on the requested format parameter**

---

---

# 5. CODE-BASED MCQ – Question in Code + Options in Code

---

## 🟢 Easy Level

**Q1. Which option correctly declares the controller action parameter to receive a single uploaded file?**

```csharp
[HttpPost("upload")]
public async Task<IActionResult> UploadFile(/* parameter here */)
{
    // upload logic
}
```

**1)**
```csharp
public async Task<IActionResult> UploadFile(IFormFile file)
```

**2)**
```csharp
public async Task<IActionResult> UploadFile([FromBody] byte[] file)
```

**3)**
```csharp
public async Task<IActionResult> UploadFile(string filePath)
```

**4)**
```csharp
public async Task<IActionResult> UploadFile([FromQuery] string fileName)
```

✅ **Answer: 1)**
```csharp
public async Task<IActionResult> UploadFile(IFormFile file)
```

---

**Q2. Which code correctly saves the uploaded file to disk?**

```csharp
var filePath = Path.Combine(uploadsFolder, uniqueFileName);
// Save the file here
```

**1)**
```csharp
File.WriteAllBytes(filePath, Encoding.UTF8.GetBytes(file.FileName));
```

**2)**
```csharp
await file.SaveAsync(filePath);
```

**3)**
```csharp
using var stream = new FileStream(filePath, FileMode.Create);
await file.CopyToAsync(stream);
```

**4)**
```csharp
await File.WriteAllTextAsync(filePath, file.FileName);
```

✅ **Answer: 3)**
```csharp
using var stream = new FileStream(filePath, FileMode.Create);
await file.CopyToAsync(stream);
```

---

**Q3. Which code correctly returns a PDF file as a downloadable response?**

```csharp
// Return pdfBytes as a file download named "report.pdf"
```

**1)**
```csharp
return Content(pdfBytes, "application/pdf");
```

**2)**
```csharp
return File(pdfBytes, "application/pdf", "report.pdf");
```

**3)**
```csharp
return Ok(pdfBytes);
```

**4)**
```csharp
return Download(pdfBytes, "report.pdf");
```

✅ **Answer: 2)**
```csharp
return File(pdfBytes, "application/pdf", "report.pdf");
```

---

**Q4. Which code correctly validates that the uploaded file does not exceed 5 MB?**

```csharp
// Reject files larger than 5 MB
```

**1)**
```csharp
if (file.FileName.Length > 5) return BadRequest("Too large");
```

**2)**
```csharp
if (file.ContentType.Length > 5242880) return BadRequest("Too large");
```

**3)**
```csharp
if (file.Name.Length > 5) return BadRequest("Too large");
```

**4)**
```csharp
if (file.Length > 5 * 1024 * 1024)
    return BadRequest("File size exceeds 5 MB limit");
```

✅ **Answer: 4)**
```csharp
if (file.Length > 5 * 1024 * 1024)
    return BadRequest("File size exceeds 5 MB limit");
```

---

**Q5. Which code correctly validates that the files list is not empty before processing multiple uploads?**

```csharp
[HttpPost("upload-multiple")]
public async Task<IActionResult> UploadMultiple(List<IFormFile> files)
{
    // Validate files were provided
}
```

**1)**
```csharp
if (files == null || files.Count == 0)
    return BadRequest("No files uploaded");
```

**2)**
```csharp
if (files.Length == 0) return BadRequest("No files");
```

**3)**
```csharp
if (files.IsEmpty()) return BadRequest("No files");
```

**4)**
```csharp
if (!files.Any) return BadRequest("No files");
```

✅ **Answer: 1)**
```csharp
if (files == null || files.Count == 0)
    return BadRequest("No files uploaded");
```

---

## 🟡 Medium Level

**Q6. Which code correctly enables static file serving in `Program.cs`?**

```csharp
var app = builder.Build();
// Enable static files serving here
```

**1)**
```csharp
app.UseFiles();
```

**2)**
```csharp
builder.Services.AddStaticFiles();
```

**3)**
```csharp
app.EnableStaticContent();
```

**4)**
```csharp
app.UseStaticFiles();
```

✅ **Answer: 4)**
```csharp
app.UseStaticFiles();
```

---

**Q7. Which code correctly streams a large file in 64 KB chunks to the response?**

```csharp
// Stream file in 64KB chunks to avoid loading the entire file into memory
```

**1)**
```csharp
var bytes = System.IO.File.ReadAllBytes(filePath);
await Response.Body.WriteAsync(bytes);
```

**2)**
```csharp
const int bufferSize = 1024 * 64;
var buffer = new byte[bufferSize];
using var fs = new FileStream(filePath, FileMode.Open);
int bytesRead;
while ((bytesRead = await fs.ReadAsync(buffer, 0, buffer.Length)) > 0)
{
    await Response.Body.WriteAsync(buffer, 0, bytesRead);
    await Response.Body.FlushAsync();
}
```

**3)**
```csharp
var stream = new MemoryStream(System.IO.File.ReadAllBytes(filePath));
return File(stream, "application/octet-stream");
```

**4)**
```csharp
await Response.SendFileAsync(filePath);
```

✅ **Answer: 2)**
```csharp
const int bufferSize = 1024 * 64;
var buffer = new byte[bufferSize];
using var fs = new FileStream(filePath, FileMode.Open);
int bytesRead;
while ((bytesRead = await fs.ReadAsync(buffer, 0, buffer.Length)) > 0)
{
    await Response.Body.WriteAsync(buffer, 0, bytesRead);
    await Response.Body.FlushAsync();
}
```

---

**Q8. Which code correctly exports a product list to CSV and returns it as a file download?**

```csharp
// Generate CSV from products list and return as download
```

**1)**
```csharp
return Ok(products);
```

**2)**
```csharp
var json = JsonSerializer.Serialize(products);
return File(Encoding.UTF8.GetBytes(json), "text/csv", "products.csv");
```

**3)**
```csharp
var csv = new StringBuilder();
csv.AppendLine("Id,Name,Price");
foreach (var p in products)
    csv.AppendLine($"{p.Id},{p.Name},{p.Price}");
var bytes = Encoding.UTF8.GetBytes(csv.ToString());
return File(bytes, "text/csv", "products.csv");
```

**4)**
```csharp
var stream = new MemoryStream();
CsvHelper.Write(stream, products);
return Content(stream.ToString());
```

✅ **Answer: 3)**
```csharp
var csv = new StringBuilder();
csv.AppendLine("Id,Name,Price");
foreach (var p in products)
    csv.AppendLine($"{p.Id},{p.Name},{p.Price}");
var bytes = Encoding.UTF8.GetBytes(csv.ToString());
return File(bytes, "text/csv", "products.csv");
```

---

**Q9. Which code correctly sets the response for inline (browser-display) file viewing?**

```csharp
// Display the file in the browser instead of downloading it
```

**1)**
```csharp
Response.Headers.Add("Content-Disposition", $"inline; filename={fileName}");
return File(stream, contentType);
```

**2)**
```csharp
Response.Headers.Add("Content-Disposition", $"attachment; filename={fileName}");
return File(stream, contentType, fileName);
```

**3)**
```csharp
Response.Headers.Add("X-Display-Mode", "inline");
return File(stream, contentType);
```

**4)**
```csharp
return File(stream, contentType, fileName, enableRangeProcessing: true);
```

✅ **Answer: 1)**
```csharp
Response.Headers.Add("Content-Disposition", $"inline; filename={fileName}");
return File(stream, contentType);
```

---

**Q10. Which code correctly creates a ZIP archive from multiple files and returns it as a download?**

```csharp
// Package multiple files into a ZIP and return as download
```

**1)**
```csharp
var zip = System.IO.Compression.ZipFile.CreateFromDirectory(folder, "files.zip");
return File(zip, "application/zip");
```

**2)**
```csharp
return File(fileNames, "application/zip", "files.zip");
```

**3)**
```csharp
var archive = ZipFile.Open("files.zip", ZipArchiveMode.Create);
return File(archive, "application/zip");
```

**4)**
```csharp
using var ms = new MemoryStream();
using (var zip = new ZipArchive(ms, ZipArchiveMode.Create, true))
{
    foreach (var name in fileNames)
    {
        var entry = zip.CreateEntry(name);
        using var es = entry.Open();
        using var fs = new FileStream(Path.Combine(folder, name), FileMode.Open);
        await fs.CopyToAsync(es);
    }
}
ms.Position = 0;
return File(ms.ToArray(), "application/zip", "files.zip");
```

✅ **Answer: 4)**
```csharp
using var ms = new MemoryStream();
using (var zip = new ZipArchive(ms, ZipArchiveMode.Create, true))
{
    foreach (var name in fileNames)
    {
        var entry = zip.CreateEntry(name);
        using var es = entry.Open();
        using var fs = new FileStream(Path.Combine(folder, name), FileMode.Open);
        await fs.CopyToAsync(es);
    }
}
ms.Position = 0;
return File(ms.ToArray(), "application/zip", "files.zip");
```

---

## 🔴 Hard Level

**Q11. Which code correctly validates a JPEG file by reading its magic bytes?**

```csharp
// Confirm the uploaded file is a genuine JPEG by checking binary signature
```

**1)**
```csharp
return file.ContentType == "image/jpeg";
```

**2)**
```csharp
var ext = Path.GetExtension(file.FileName);
return ext == ".jpg" || ext == ".jpeg";
```

**3)**
```csharp
var header = new byte[2];
using var stream = file.OpenReadStream();
await stream.ReadAsync(header, 0, 2);
return header[0] == 0xFF && header[1] == 0xD8;
```

**4)**
```csharp
return file.Length > 0 && !string.IsNullOrEmpty(file.FileName);
```

✅ **Answer: 3)**
```csharp
var header = new byte[2];
using var stream = file.OpenReadStream();
await stream.ReadAsync(header, 0, 2);
return header[0] == 0xFF && header[1] == 0xD8;
// JPEG magic bytes: 0xFF 0xD8 — cannot be faked by renaming file extension
```

---

**Q12. Which code correctly uploads a file to Azure Blob Storage with the proper content type header?**

```csharp
var blobClient = containerClient.GetBlobClient(blobName);
// Upload file with content type
```

**1)**
```csharp
using var stream = file.OpenReadStream();
await blobClient.UploadAsync(stream, new BlobHttpHeaders
{
    ContentType = file.ContentType
});
```

**2)**
```csharp
await blobClient.UploadAsync(file.FileName);
```

**3)**
```csharp
var bytes = new byte[file.Length];
await file.OpenReadStream().ReadAsync(bytes);
await blobClient.UploadAsync(new BinaryData(bytes));
```

**4)**
```csharp
await blobClient.UploadFromFileAsync(file.FileName, overwrite: true);
```

✅ **Answer: 1)**
```csharp
using var stream = file.OpenReadStream();
await blobClient.UploadAsync(stream, new BlobHttpHeaders
{
    ContentType = file.ContentType
});
```

---

**Q13. Which code correctly parses a Range header and configures the response for partial content?**

```csharp
var rangeHeader = Request.Headers["Range"].ToString();
// Parse and return partial content
```

**1)**
```csharp
Response.StatusCode = 200;
return File(new FileStream(filePath, FileMode.Open), contentType);
```

**2)**
```csharp
Response.StatusCode = 206;
Response.Headers.Add("Accept-Ranges", "bytes");
return File(new FileStream(filePath, FileMode.Open), contentType);
```

**3)**
```csharp
var range = rangeHeader.Split('-');
Response.StatusCode = 200;
return File(new FileStream(filePath, FileMode.Open), contentType, fileName);
```

**4)**
```csharp
var range = rangeHeader.Replace("bytes=", "").Split('-');
var start = long.Parse(range[0]);
var end = long.Parse(range[1]);
Response.StatusCode = 206;
Response.Headers.Add("Content-Range", $"bytes {start}-{end}/{fileInfo.Length}");
Response.ContentLength = end - start + 1;
```

✅ **Answer: 4)**
```csharp
var range = rangeHeader.Replace("bytes=", "").Split('-');
var start = long.Parse(range[0]);
var end = long.Parse(range[1]);
Response.StatusCode = 206;
Response.Headers.Add("Content-Range", $"bytes {start}-{end}/{fileInfo.Length}");
Response.ContentLength = end - start + 1;
// Returns only the requested byte range for resumable download support
```

---

**Q14. Which code correctly generates a temporary download token and stores it with expiration?**

```csharp
// Generate a 15-minute single-use download token for fileName
```

**1)**
```csharp
var token = fileName.GetHashCode().ToString();
return Ok(new { Token = token });
```

**2)**
```csharp
var token = Guid.NewGuid().ToString();
var expiration = DateTime.UtcNow.AddMinutes(15);
await _cacheService.SetAsync($"download-token:{token}", fileName, expiration);
return Ok(new { Token = token, ExpiresAt = expiration });
```

**3)**
```csharp
var token = Convert.ToBase64String(Encoding.UTF8.GetBytes(fileName));
_db.SaveToken(token);
return Ok(new { Token = token });
```

**4)**
```csharp
var token = fileName + "_" + DateTime.UtcNow.Ticks;
return Ok(new { Token = token });
```

✅ **Answer: 2)**
```csharp
var token = Guid.NewGuid().ToString();
var expiration = DateTime.UtcNow.AddMinutes(15);
await _cacheService.SetAsync($"download-token:{token}", fileName, expiration);
return Ok(new { Token = token, ExpiresAt = expiration });
// Guid ensures unpredictable token; cache expiration auto-invalidates after 15 mins
```

---

**Q15. Which code correctly implements the `AllowedExtensions` custom validation attribute?**

```csharp
public class AllowedExtensionsAttribute : ValidationAttribute
{
    private readonly string[] _extensions;
    public AllowedExtensionsAttribute(string[] extensions) { _extensions = extensions; }
    // Implement IsValid here
}
```

**1)**
```csharp
protected override ValidationResult? IsValid(object? value, ValidationContext ctx)
{
    return ValidationResult.Success; // Always passes
}
```

**2)**
```csharp
protected override ValidationResult? IsValid(object? value, ValidationContext ctx)
{
    if (value is IFormFile file)
        return file.Length > 0
            ? ValidationResult.Success
            : new ValidationResult("File is empty");
    return ValidationResult.Success;
}
```

**3)**
```csharp
protected override ValidationResult? IsValid(object? value, ValidationContext ctx)
{
    if (value is IFormFile file)
    {
        var ext = Path.GetExtension(file.FileName).ToLowerInvariant();
        if (!_extensions.Contains(ext))
            return new ValidationResult(
                $"Extension '{ext}' is not allowed");
    }
    return ValidationResult.Success;
}
```

**4)**
```csharp
protected override ValidationResult? IsValid(object? value, ValidationContext ctx)
{
    if (value is IFormFile file)
        return file.ContentType != null
            ? ValidationResult.Success
            : new ValidationResult("No content type");
    return ValidationResult.Success;
}
```

✅ **Answer: 3)**
```csharp
protected override ValidationResult? IsValid(object? value, ValidationContext ctx)
{
    if (value is IFormFile file)
    {
        var ext = Path.GetExtension(file.FileName).ToLowerInvariant();
        if (!_extensions.Contains(ext))
            return new ValidationResult(
                $"Extension '{ext}' is not allowed");
    }
    return ValidationResult.Success;
}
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

*Chapter: File Upload and Download in Web API | Pages: Uploading Files · Downloading Files*
*Course: ORM (.NET) | Generated: May 2026*
