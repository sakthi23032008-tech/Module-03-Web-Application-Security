## Practical: HTTP Request and Response

Website Tested: https://example.com/

Observed Details:
- Request URL: https://example.com/
- Request Method: GET
- Status Code: 304 Not Modified

Learning:
- GET is used to request information from a server.
- HTTP status codes communicate the result of a request.
- 304 Not Modified indicates that the cached resource can be reused.

Tool Used: Chrome Developer Tools - Network Tab
## Practical: HTTP Response Headers

Observed Response Headers:
- Age: 13923
- Allow: GET, HEAD
- CF-Cache-Status: HIT
- Server: cloudflare
- Last-Modified: Wed, 25 Nov 2026 23:44:53 GMT
- ETag: "6b0772f5-241"

Learning:
- Response headers provide additional information about the server response.
- Cache headers help browsers and networks manage stored content.
- Server headers may identify the server infrastructure.
- ETag helps identify a particular version of a resource.

Tool Used: Chrome Developer Tools - Network Tab
## Practical: Browser Cookies

Website: https://www.google.com

Observed Cookie:
- Cookie Name: __Secure-1PSIDCC

Learning:
- Cookies are small pieces of data stored by the browser.
- Websites use cookies to manage sessions and remember relevant information.
- Cookie values may contain sensitive session information and should not be shared.

Tool Used: Chrome Developer Tools - Application Tab
## Cookie Security Attributes

Observed Cookie: __Secure-1PSIDCC

- HttpOnly: Enabled
- Secure: Enabled
- SameSite: No value displayed

Learning:
- HttpOnly helps protect cookies from JavaScript access.
- Secure ensures cookies are sent over secure HTTPS connections.
- SameSite helps control cross-site cookie sending.
## Authentication vs Authorization

### Authentication
Authentication verifies the identity of a user.

Example:
Logging into an account using a username and password.

### Authorization
Authorization determines what an authenticated user is allowed to access.

Example:
A student can view marks, while an admin can manage student records.

### Key Difference
- Authentication: Who are you?
- Authorization: What are you allowed to access?
