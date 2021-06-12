# Asynchronous JavaScript

-Governs how we perform task which take some time to complete 

(e.g.Getting data from a database)

## Start something now and finish it later

this is the pattern we generally want to follow when running tasks that take some time to do.

Like network requests for data to a database or an api.

We pass the asynchronous function or the statement some kind of callback function as a parameter  

And then that callback function is the thing that runs and finishes later on once the request is complete and the data comes back.

---

# Synchronous JavaScript

## JavaScript can run **one** statement at a time

---
![image](https://kinsta.com/fr/wp-content/uploads/sites/4/2019/08/javascript-async-defer.png)