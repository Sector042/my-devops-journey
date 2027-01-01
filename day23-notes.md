# Day 23: Ports and HTTP

## What I learned
- A port is a number (0–65535) that identifies a particular service or application on a machine. The IP address identifies the network destination; the port identifies the service.
- Common ports: 22 = SSH, 53 = DNS, 80 = HTTP, 443 = HTTPS, 3306 = MySQL, 5432 = PostgreSQL.
- HTTP (Hypertext Transfer Protocol) defines how clients and servers exchange information through requests and responses.
- An HTTP request is sent by a client, and the server returns an HTTP response.
- HTTPS is HTTP secured using TLS encryption. It protects communication and helps verify the server's identity through a certificate.
- HTTP status codes indicate the result of a request.
- 200 = OK (successful request).
- 301 = Moved Permanently (the resource has moved; check the Location header).
- 404 = Not Found.
- 500 = Internal Server Error.
- 502 = Bad Gateway.
- 503 = Service Unavailable.

## Commands I learned
- `curl https://example.com` — retrieve webpage content.
- `curl -I <url>` — fetch response headers without downloading the response body.
- `curl -IL <url>` — display response headers and follow redirects.
- `curl -L <url>` — follow redirects.
- `curl -v <url>` — display detailed connection and communication information.
- ss -tuln: list ports my machine is listening on
## What I saw
- `example.com` returned HTTP/2 200, meaning the request was successful.
- `google.com` returned HTTP/2 301 and provided `https://www.google.com/` in its Location header.
- My St. Charles Borromeo website returned HTTP/2 200.
- Its response headers revealed information about its hosting infrastructure, including Hostinger and LiteSpeed cache.
- My first St. Charles website command failed because I accidentally repeated `https://` in the address. Curl couldn't resolve the hostname `https`.
- Correcting the URL fixed the problem.

## What I learned the hard way
- A 200 response doesn't guarantee that every feature of a website works correctly. It only confirms that the particular HTTP request was successfully handled.
- A 301 redirect is permanent, while a 302 redirect is temporary.
- Not every curl error means the website is down. Incorrect command syntax can also cause errors.
- `-I` requests headers, while `-L` follows redirects. They perform different jobs.
- The `Location` header tells the client where a redirected resource can be found.

## Safety
- Be careful when sharing complete HTTP headers publicly. They can sometimes contain sensitive information, such as session cookies or authentication details.
- Full header output can contain cookies. I don't paste it into a public repo.
