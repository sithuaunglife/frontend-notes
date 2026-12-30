# Server Concepts

## Facts
- Client request to Server.
- Server respond to Client.
- Vertical scaling (Scale Up ⬆, more CPU / RAM) increase power, 1 strong machine, Limited growth, single Point of Failure, simple architecture and risky if crash.
- Horizontal scaling (Scale Out ➡, Server A | Server B | Server C) increase instances, many machines, scalable, fault tolerant (if designed correctly), needs load balancer and safer.
- Horizontal scaling reduces workload by sharing traffic across multiple servers.
- Load Balancing: Acts as a traffic coordinator, distributing incoming network traffic across multiple servers to prevent one server from handling all the requests. The system that performs this task is called a Load Balancer.
- Load Balancer has a health check system. If a server becomes unhealthy, it stops sending traffic to that server and forwards incoming requests to healthy servers instead.
- Round Robin: A load-balancing method that distributes incoming requests across multiple healthy servers in a rotating order.
- Weighted Round Robin: A load-balancing method that distributes incoming requests across multiple servers based on their assigned weights. Servers with higher weights receive more requests.
- VPC (Virtual Private Cloud) is your private network in the cloud.
- A VPC is a private network that isolates resources from the public internet and allows them to communicate securely with each other.
- VPC provides network isolation, while horizontal scaling handles increased traffic. They are not directly related.
- A Droplet (Digital Ocean) is a compute server, while networking (like VPC) defines how Droplets and other resources communicate.
- In Cloudflare ```@``` represents the root domain, ```*``` represents a wildcard subdomain, and a custom name like ```cloud``` can point to a specific service such as Coolify.
- The part directly before ```.com``` (ygnsh.com) is the root domain (also called the second-level domain).
- To identify the root domain and subdomains, read the domain from right to left. Example: ```"https://test.apple.ygnsh.com"``` ygnsh is root domain, apple is subdomain, test is sub-subdomain.
- Proxy is traffic router.
- When one server wants to connect to another server using SSH, the connecting server must have a private key, and the destination server must have the corresponding public key.
- You can use a terminal command to generate your own RSA SSH key.
- App server is the server that actually runs the application. You can have multiple app servers. Builder server is used to build the application, not to run it. Usually only one builder is needed. Coolify server is the control panel or orchestrator that manages deployments.
- SSH key files are renameable. You can also set password or no password.
- In this case ``` next  next.pub``` next is private key while next.pub is private key.
- You can create multiple SSH keys and use them for different servers.
- It is recommended not to access the server directly using the server IP in the browser. Instead, use the domain name because browsers can cache the IP and the server is usually meant to be accessed through a domain.
- Set in VS Code settings: ```"remote.SSH.path": "C:\Windows\System32\OpenSSH\ssh.exe"``` to make SSH works correctly.
- Space in username → can break some SSH clients.
- Normal Version (Server-Dependent) The app requires the full project environment to run. Needs things like node_modules, package.json, and installed dependencies on the server.
- Standalone Version (Self-Contained Build) The build packages the required runtime files together. Only a minimal set of dependencies is included. You don’t need to install the whole project on the server.
- PM2 is a production process manager for Node.js applications.
- Leaving the SSL configuration added by Certbot in the default Nginx config still works if the server_name matches the domain.
- It is recommended to run Certbot on the correct Nginx site configuration file (in `sites-available`) instead of the default site, so the SSL settings are added to the correct domain configuration.
- Understand HTTP `405`. `405` Method Not Allowed Meaning: Route exists but that HTTP method is not allowed. Example: `GET /banners/3` but backend route only supports: `PUT /banners/3` and DELETE /banners/3. Then `GET` returns: 405 Method Not Allowed.
- `404` means route does not exist.
- `405` means route exists but method not allowed.
- Backend controllers are kept at `app/Http/Controllers` while their routes are kept inside `routes` folder. When you see `except()` in routes, it means that CRUD route is excluded and can return `405 Method Not Allowed`. You can inspect their CRUD methods inside the controller.
- To check which image formats Laravel accepts, look inside `app/Http/Requests` and find the image validation rule, e.g. `"image" => "required|file|mimes:jpg,png"`.
- If an image URL works in one browser but fails in another with `ERR_QUIC_PROTOCOL_ERROR` or `QUIC_NETWORK_IDLE_TIMEOUT` the issue may be network-related (Wi-Fi, ISP, firewall, VPN, or HTTP/3/QUIC routing) rather than a problem with Next.js, MinIO, or the application code.
- Production server is faster than the development server. Development mode prioritizes the developer experience, not performance. Production mode prioritizes speed, optimization, and user experience.
- When backend infrastructure changes, check project configuration before changing application code: API base URL → `.env`, Image storage domain → `next.config.ts`, Authentication → Tokens/Cookies/Headers, API response changes → Update frontend types and logic. Many frontend issues are caused by configuration mismatches, not bugs in the application code.
- Even API users (frontend) must follow REST standards.
- In an API, the URL becomes an endpoint. Example 1: ("https://fakestoreapi.com") This is the base URL, not an endpoint. Example 2: ("https://fakestoreapi.com/products/1") This is an endpoint because it points to a specific resource.
- Response `200` means the request was successful.
- Every usable API has documentation.
- Fake Store API is a mock REST API made for frontend practice.
- In API there is response time.
- In the terminal, endpoints are links.
- Backend APIs may return boolean values as `0` and `1` instead of `false` and `true`. Zod's `z.boolean()` expects an actual boolean, so convert the value before passing it to the form or schema.
- 301 Redirect Debugging. If a 301 Moved Permanently redirect occurs, open DevTools → Network first, then enter the URL and load the page. → If you enter the URL first and then open DevTools or reload the page, the redirect may not appear clearly because the browser can serve the response from its cache. → Look for 301 Moved Permanently (from disk cache) to identify a cached redirect. → Use Disable cache in the Network tab and reload to test the request again.
- For Chrome on Android, test the link in Incognito first. If Incognito works but normal Chrome doesn't, clearing cached images and files can fix the issue.
- Cloudflare Workers = a serverless platform for running backend code without managing servers.
- SSH (Secure Shell) supports SSH key authentication. It allows you to securely connect to a remote server without entering your account password every time.
- When connecting to a remote server through VS Code Remote SSH, VS Code uses the local SSH configuration and authentication system. I don't need to manually run chmod if my SSH key already has the correct permissions.
- You can use the browser's Network tab in Developer Tools to inspect network requests, API calls, and fetched responses.
- SSR (Server-Side Rendering) and CSR (Client-Side Rendering) have different performance trade-offs. SSR can improve initial content visibility, while CSR can reduce server rendering overhead. Performance depends on the application, server, network, and rendering strategy.
- Monolithic architecture organizes an application as a single, tightly integrated deployable unit, while microservices architecture divides an application into smaller, independently deployable services that communicate with each other.
- Scaling means expanding a system to support more features, handle more users, or accommodate increased workloads.
- Reliability refers to a system's ability to operate consistently without frequent failures or unexpected downtime.
- Cron job — A time-based task scheduler commonly used in Unix/Linux systems to execute commands or scripts at scheduled intervals.
- Laravel Task Scheduling — Laravel's built-in scheduling feature that lets you define scheduled tasks in your application.
- MD5 converts a string into a fixed-length hexadecimal hash containing numbers and letters (`0–9`, `a–f`).
- You can use PHP to generate random strings like `2#a5Nsd` for passwords.

## Syntax
**Parts of the link**
```js
"https://www.google.com/search?q=hello&filter=fruit"
```
- https is protocol
- www.google.com is host (domain)
- /search is path
- ?q=hello&filter=fruit is query string
- q is query parameter key
- hello is query parameter value
- & is separator between query parameters
- If backend decide q as filter word the word behind ? for example in this case q become a filter.


**HTTP Request Structure (Frontend → Backend)**
```js 
 method: "PUT",
    headers: {
      "Content-Type": "application/json",
      Accept: "application/json",
      Authorization: `Bearer ${getCookie("token")}`,
    },
    body: JSON.stringify(payload)
```
- Method is action. Example: GET,POST,PUT,DELETE
- Headers are Metadata / Extra Info. Headers describe the request like Format, Identity, Permissions
- ```Content-Type``` is what I'm sending
- ```Authorization``` is authorizing who the person is
- ```Accept``` is login accept
- Body is Payload (Real Data), the actual values sent to backend
- ```Bearer``` is whoever holds token
- ```Token``` comes from cookie or storage
- Backend verifies token
- ```getCookie``` reads a cookie from browser storage
- ```Content-Type``` tells the server: “The body I’m sending is JSON.”, without it it still work but it is better to give it always, since in some case without ```Content-Type``` it will fail
- ```Accept``` tells backend: “I expect JSON back.”, even without ```Accept``` it still works but it is better to use it always
- ```Accept``` is more about negotiation than requirement


**SSH Config (Windows Path With Spaces)**
```config
Host 178.128.126.239
  HostName 178.128.126.239
  User root
  IdentityFile "C:/Users/HP 14s/.ssh/next"
```
- Quotes ```" "``` ensure the SSH client treats the entire path as one string.

## Terminal Commands
### SSH

**Chmod**
```bash
chmod 700
```
- It is permission setting.
- It means the owner has full access, and everyone else has no access.


- ```ssh-keygen``` generates a key pair on your own computer.
- ```.ssh``` is a directory in Ubuntu that stores SSH-related files (such as SSH keys) in the user's home directory.
- ```cat next.pub``` read the public key.
- ```ssh -i ~/.ssh/next root@178.128.126.239``` This command connects to a remote server using a specific SSH private key.
- ```chmod 600``` is private key permission.
- ```chmod 644``` is public key permission.

### PM2

- ```npm install -g pm2``` install PM2.
- ```pm2 start pnpm --name "next-app" -- start``` start PM2.
- ```pm2 save``` save PM2.
- ```pm2 startup``` start PM2.
- ```pm2 start next-app``` start PM2. 
- ```pm2 stop next-app``` stop PM2.
- ```pm2 restart next-app``` Restart PM2. 


### Certbot

- ```sudo apt install certbot python3-certbot-nginx -y``` This command install Certbot.
- ```sudo certbot --nginx -d next.kohtet.store``` This command run certbot in Nginx.
- ```sudo certbot renew --dry-run``` This command auto renew SSL.

## Tools
- Notes

## My Confusion & Understanding

-Confusion:Example note

Understanding:Example note

-Confusion:Example note

Understanding:Example note




