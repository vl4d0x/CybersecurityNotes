We will skip all the low level layers of the OSI model, about TCP, packets, dns, etc.
We will focus on HTTP and HTTPS, the main application protocol on the web.

### Website flow
We have to basic endpoints: 
- User
- Server

Inside the server, we have two sides, the frontend (or client-side) which sends the data for visualizing and interact with the website (html, css, and javascript stuff).
And the backend, if we need some information to be inside the html, for example (dynamic website), the frontend sends it to the backend, the backend applies business logic and code (using php, python, java, etc), interacts with the database (the raw data) and sends the correct resource to the frontend, so the frontend sends it to the user.
#### Http basics
