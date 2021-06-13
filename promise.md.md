```

const requestHTTP = (resource) =>{

return new Promise((resolve, reject) => {
const request = new  XMLHttpRequest();

    request.addEventListener('readystatechange', () =>{
      if(request.readyState === 4 && request.status === 200){   // the resolve function will fire once the url request is success.
        const data = JSON.parse(request.responseText);
        resolve(data);
      }else if(request.readyState === 4){                       //the reject function fire when the request failed.
        reject('erro getting resource');
      }
    });
   
    request.open('GET',resource );
    request.send();
};
    

//
//it look a bit messy so the followed are better
//
//requestHTTP('https://example.com').then(data =>{
//    console.log(data);
//},(err) =>{
//    console.log(err);
//});



requestHTTP('https://example.com').then(data =>{
    console.log('promise resolved',data);
}).catch(erro =>{
    console.log('promise rejected',erro);
})


```


Chaining Promise

```
.
.
.
.



requestHTTP('https://example.1.com').then(data =>{
     console.log("Promise 1 resolve",data)
     return requestHTTP("https://example.2.com")
}).then(data => {
     console.log("Promise 2 resolve",data);
     return requestHTTP("https://example.2.com");
}).then....
.
.
.
}).catch(err => {
    console("failed to fetch",err);
})

```