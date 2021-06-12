```

const requestHTTP = (resource) =>{

return new Promise((resolve, reject) => {
const request = new  XMLHttpRequest();

    request.addEventListener('readystatechange', () =>{
      if(request.readyState === 4 && request.status === 200){
        const data = JSON.parse(request.responseText);
        resolve(data);
      }else if(request.readyState === 4){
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