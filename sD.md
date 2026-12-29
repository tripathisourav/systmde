What exactly is a system?

A system is a collection of interconnected components that work together to achieve a particular goal.

Let's take example of an ATM machine

ATM machine mein multiple components hain:
- Card Reader — reads your card.
- Keypad — accepts your PIN.
- Display — shows information.
- Bank Server — verifies your account.
- Cash Dispenser — gives you money.


-> System Design is the process of defining the architecture, components, data flow, interfaces and infrastructure of a software system to satisfy its functional and non-functional requirements.

Architecture — application ke components kaise organized honge?

Components — kaun-kaun se services, databases aur servers honge?

Data Flow — data ek component se doosre component tak kaise travel karega?

Interfaces — components ek doosre se kaise communicate karenge?

Requirements — application ko kya functionality aur quality provide karni hai?


System Design perspective

Architecture

- How many users?
- How many requests?
- Database choice?
- Caching strategy?
- Scaling strategy?

- Whenever an engineer designs an application, the first thing they need to understand is its requirements.

Requirements are divided into two categories.

A. Functional Requirements
Functional requirements define WHAT the application should do.

B. Non-Functional Requirements
Non-functional requirements define HOW WELL the application should work.

Functional	        Non-functional
Send a message	    Send with low latency (minimum delay between input and output)
Upload a photo	    Handle large uploads efficiently
Login	            Secure authentication
View products	    Fast response time
Place an order	    Prevent duplicate orders


System Design workflow

1. Understand Requirements  -   What should the system do? What are its quality requirements?

2. Estimate Scale   -   How many users, requests and records are expected?

3. Define APIs -  How will clients communicate with the backend?

4. Design Database   -   What data needs to be stored? Which database is suitable?

5. Design High-Level Architecture   -   Identify servers, databases, caches and other components.

6. Identify Bottlenecks   -   What happens when traffic increases or components fail?

7. Optimize the Architecture   -   Introduce suitable solutions such as caching, load balancing and replication.


Client-Server Architecture?


The fundamental idea is:
- Client: Requests a service or resource.
- Server: Processes the request and provides the service or resource.

![Client Server Architecture](./images/image1.png)

A client and server are roles in a communication relationship. They don't necessarily have to be separate physical machines.

For example:
- Your React application acts as a client.
- Your Express application acts as a server.
- Your Express application can also act as a client when it calls an external payment API.
- MongoDB acts as a database server.
This distinction is important: a computer or application can play different roles depending on the communication.


2. Understand the complete request-response lifecycle

![Browser server journey ](./images/image2.png)

- -  DNS Resolution

example.com

But computers communicate over IP networks. So your browser needs to discover the IP address associated with the domain.

DNS stands for Domain Name System.

For example:  example.com → 93.184.216.34

Why is DNS important in System Design?

Imagine you have multiple servers deployed in different regions.

DNS can help direct users towards suitable infrastructure using mechanisms such as geographic routing and latency-based routing.


- -  Establish a Connection

Once the browser knows the destination IP, it needs to establish a connection.

For a typical HTTPS connection:
1. TCP connection is established.
2. TLS handshake establishes encryption and authenticates the server.
3. HTTP communication happens over the secure connection.

An important distinction:
- TCP provides reliable, ordered byte-stream transport.
- TLS provides encryption, integrity and authentication.
- HTTP defines the application-level request and response semantics.


- -  Send an HTTP Request
Now your browser sends an HTTP request.

Now your browser sends an HTTP request.

For example:
GET /products HTTP/1.1
Host: example.com
Accept: application/json
Authorization: Bearer <token>

Let's understand its components.

Component	Meaning
GET	HTTP method
/products	Requested resource
HTTP/1.1	HTTP version
Host	Target hostname
Accept	Expected response media type
Authorization	Authentication credentials

An HTTP request consists of:
- Request line (in HTTP/1.1)
- Headers
- Optional body


- - Server Processes the Request

Internally, the request passes through several layers.


Incoming HTTP Request

Express Middleware

Logging, authentication, validation

Route Handler / Controller

Identifies the requested operation

Service Layer

Executes business logic

Database

Fetches or modifies data



- - Server Sends an HTTP Response

After retrieving the products, the backend sends a response.
HTTP/1.1 200 OK
Content-Type: application/json


Your frontend receives this response and renders the product information.

That's the complete request-response cycle!


3. HTTP — The communication protocol
We've seen that the browser and server communicate using HTTP.

But what exactly is HTTP?

HTTP (Hypertext Transfer Protocol) is an application-layer protocol that defines how clients and servers exchange requests and responses.

Think of HTTP as a common language.

Your React frontend and Express backend might be written in JavaScript, but they communicate using an agreed protocol.

HTTP Methods

HTTP methods describe the intended operation.
Method	Purpose	                Example
GET	    Retrieve data	        Get all products
POST	Create or submit	    Register user
PUT	    Replace a resource	    Replace user profile
PATCH	Partially update	    Change username
DELETE	Delete resource 	    Delete a product



HTTP Status Codes
Whenever a server responds, it sends a status code.

There are five major categories:
Range	Meaning
1xx	Informational
2xx	Success
3xx	Redirection
4xx	Client-side error
5xx	Server-side error

Some important status codes:
Code	Meaning
200	OK
201	Created
204	No Content
301	Moved Permanently
302	Found
304	Not Modified
400	Bad Request
401	Unauthorized
403	Forbidden
404	Not Found
409	Conflict
429	Too Many Requests
500	Internal Server Error
502	Bad Gateway
503	Service Unavailable
504	Gateway Timeout


4. What is Statelessness in HTTP?

This is one of the most important concepts for understanding scalable backend systems.

HTTP is fundamentally a stateless protocol.

What does that mean?

It means that HTTP itself does not automatically remember previous requests from a client.

Let's understand with an example.

u req profile pic -> server responds login first
u login into server 
u req profile pic -> server responds with profile pic

The server doesn't automatically remember that Request 2 was a successful login when processing Request 3.


Why is statelessness important in System Design?

Imagine your application has three backend servers:

![Statelessness importance](./images/image3.png)

A user sends their first request to Server A.

The next request might go to Server B.

The third request might go to Server C.

If all three servers can independently authenticate and process the request, we can distribute traffic much more easily.



5. Can one server handle multiple users simultaneously?
Now we're getting into backend engineering.

Imagine your Express application is running on:
http://localhost:3000


And 100 users send requests simultaneously.

Does Node.js create 100 separate servers?

No.

Let's understand what happens.

Node.js uses an event-driven, non-blocking I/O architecture.

Its JavaScript execution typically runs on a single main thread per process, while I/O operations are handled asynchronously using the runtime's underlying mechanisms.
Example
app.get('/users', async (req, res) => {
    const users = await User.find();

    res.json(users);
});


Suppose three users request /users at almost the same time.

Conceptually:
1. Request A arrives.
2. Node.js starts the database operation.
3. Node.js does not need to block its JavaScript thread while waiting for the database.
4. Request B arrives and its database operation starts.
5. Request C arrives and its database operation starts.
6. As database operations complete, their corresponding callbacks/promises continue and responses are sent.

![Nodejs event loops](./images/image4.png)


This is called concurrency.

However, concurrency and parallelism are not the same thing.

Concurrency	                                                Parallelism
Multiple tasks make progress over overlapping periods	    Multiple tasks execute at the same instant
Tasks can be interleaved	                                Tasks can run on different CPU cores
Does not require multiple CPU cores	                        Usually involves multiple execution resources


What happens if we perform a CPU-intensive operation?

This is synchronous CPU-intensive work.

It blocks the JavaScript thread.

While this calculation is running, the event loop cannot process other JavaScript callbacks normally.

This can severely affect the responsiveness of your application.



app.get('/heavy', (req, res) => {
    let result = 0;

    for (let i = 0; i < 10_000_000_000; i++) {
        result += i;
    }

    res.send(String(result));
});




Node.js has mechanisms such as:
- Worker Threads.
- Cluster processes.
- Child Processes.
- Worker pools.
We'll explore these when we study concurrency and scaling.

Remember: Node.js being single-threaded does not mean it can handle only one user at a time. But it also doesn't mean it can execute unlimited requests without bottlenecks.



6. What happens when one server is not enough?
Now let's connect everything to actual System Design.

Imagine your application initially has:
- 100 users.
- 1 Express backend.
- 1 MongoDB database.
Your architecture looks like this:
100 Users

Express Server

MongoDB


Everything works fine.

Now imagine your application becomes popular.

You get 100,000 concurrent users.

Suddenly:
- CPU utilization increases.
- Memory consumption increases.
- Requests start taking longer.
- Database connections become a bottleneck.
- Some requests time out.
What should you do?

One option is to upgrade your server.

This is called Vertical Scaling.
Vertical Scaling
Increase the resources of your existing machine.

For example:
Before:
2 CPU cores
4 GB RAM

After:
16 CPU cores
64 GB RAM

![Vertical scaling](./images/image5.png)

Advantages:
- Relatively simple.
- No need to distribute application requests across multiple instances.
- Can be useful for databases and applications with limited scaling needs.

Disadvantages:
- Hardware has practical limits.
- Larger machines can become expensive.
- A single server remains a single point of failure.



Another option is Horizontal Scaling.

Instead of making one server bigger, add more servers.
Before:

          Users
            |
       Express 1
            |
         MongoDB


After:

              Users
                |
          Load Balancer
          /     |     \
         /      |      \
    Server 1 Server 2 Server 3
         \      |      /
          \     |     /
             MongoDB




Advantages:
- Can handle more traffic by adding instances.
- Better fault isolation when properly configured.
- Allows capacity to grow incrementally.

Disadvantages:
- Requires traffic distribution.
- Application state must be handled carefully.
- Database and other shared dependencies can still become bottlenecks.
- Distributed systems introduce additional complexity.


Vertical vs Horizontal Scaling

Parameter	        Vertical	                Horizontal
Approach	        Upgrade existing machine	Add more machines
Capacity	        Limited by machine size	    Can grow by adding instances
Complexity	        Lower	                    Higher
Fault tolerance	    Limited with one machine	Can improve with redundancy
Example	            4 GB to 32 GB RAM	        1 server to 5 servers

Important engineering insight: Adding more application servers does not automatically make the entire application scalable.

For example, if all five servers depend on one overloaded MongoDB instance, your database can become the bottleneck.

We'll study this problem when we reach database scaling.


7. Practical Implementation — React + Node.js

Ab concepts ko practically implement karte hain.

We'll create a tiny client-server application.

Backend (Express):
import express from 'express';

const app = express();

app.use(express.json());

app.get('/api/users', (req, res) => {
    res.status(200).json({
        success: true,
        users: [
            { id: 1, name: 'Rahul' },
            { id: 2, name: 'Aman' }
        ]
    });
});

app.listen(3000, () => {
    console.log('Server running on port 3000');
});


Frontend (React):
import { useEffect, useState } from 'react';
import axios from 'axios';

function App() {
    const [users, setUsers] = useState([]);

    useEffect(() => {
        const fetchUsers = async () => {
            const response = await axios.get(
                'http://localhost:3000/api/users'
            );

            setUsers(response.data.users);
        };

        fetchUsers();
    }, []);

    return (
        <div>
            <h1>Users</h1>

            {users.map(user => (
                <p key={user.id}>{user.name}</p>
            ))}
        </div>
    );
}

export default App;

![Client server react-express](./images/image6.png)


question - answers 

1. If Node.js is single-threaded, how can it handle 1,000 concurrent requests?
Node.js uses Event Loop and asynchronous, non-blocking I/O.
- It doesn't wait for one request to finish before handling another.
- While waiting for I/O operations (database queries, API calls, file reading), it handles other requests.
- When an operation completes, its callback is executed through the Event Loop.
Example: If 1,000 requests are waiting for database responses, Node.js can manage all of them without blocking the main thread.
2. Why does horizontal scaling require a load balancer?
Horizontal scaling means adding more backend servers to handle more traffic.

A Load Balancer distributes incoming requests among these servers.

Without it, requests might reach only one server while others remain underutilized.

Example: If we have 5 servers, the load balancer distributes incoming requests across all 5.
3. If we have five backend servers, why might storing user sessions in local memory cause problems?
Each server has its own memory.

Suppose a user's session is stored on Server 1, but their next request reaches Server 3.

Server 3 won't find that session because it exists only in Server 1's memory.

Solution: Store sessions in a centralized location like Redis so all five servers can access them.
4. If we increase the number of backend servers from 2 to 10, will our application automatically become 5 times faster? Why not?
No. Adding servers doesn't guarantee proportional performance improvement.

Reasons:
- Database might become the bottleneck.
- Network bandwidth may become limited.
- Some operations may be CPU-intensive.
- Load balancer and communication overhead may increase.
Adding servers increases capacity to handle concurrent requests, but doesn't necessarily make individual requests faster.
5. What happens if the backend server is working perfectly but the database becomes unavailable?
The backend cannot perform database-dependent operations.

For example:
- Login may fail because user data cannot be fetched.
- Registration may fail because user data cannot be saved.
- Product information may not load.
The backend should handle database errors gracefully and return an appropriate response, such as 503 Service Unavailable, instead of crashing.

Key takeaway: A backend application depends on its external services, especially the database. A healthy backend alone doesn't guarantee a healthy application.




