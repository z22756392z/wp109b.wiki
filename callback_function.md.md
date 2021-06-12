```
const requestHTTP = (callback) =>{
    const request = new  XMLHttpRequest();
    
    request.addEventListener('readystatechange', () =>{
      if(request.readyState === 4 && request.status === 200){
        const data = JSON.parse(request.responseText);
        callback(undefined,data);                       //trigger
      }else if(request.readyState === 4){
        callback('could not fetch data', undefined);    //trigger
      }
    });
   
    request.open('GET', 'https://example.com');
    request.send();
};



requestHTTP((err,data) => {//callback function
  console.log(data,err);   //it will fire once the request is finished
})
```