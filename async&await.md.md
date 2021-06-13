### This basically allow us to do is chain promises together in the clean much more readable way.

```
fetch(resource).then((response) => {  
    console.log('resolved', response);
    return response.json();
  }).then(data => {
        console.log(data);
  }).catch((err) =>{  // it is going to fire a callback function when there is an error.
        console.log('rejected', err);
});  



```