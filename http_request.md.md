# HTTP request

-Make HTTP requests to get data from another server

-We make these requests to API endpoints

---
## API Endpoint

From our code which run in the browser we would make a request to a server endpoint now that server would look at this requset.

And it say okay you want this data so I'll send to back to you as a **response**.

And then we get that data in our code and we can do something with it like rendering it to the browser.

![image](https://docs.apigee.com/api-platform/images/ApigeeProxyRoute_v2.png)

Now there's many different APIs that we can use to get data twitter, youtube, instagram... and each API is going to have it own set of endpoints that we make request to for data.   We could even make our own API using a server-side language such as python ruby or even javascript if you using node.js.

But anyways, once we make a request to an endpoint from the browser we typically get back a selection of data in a format called **Json**.

**Json** is a format which looks very much like javascript objects.