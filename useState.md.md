```
import {useState} from 'react';

const Home = () => {

    let name = 'Brain';

    const handleClick = () =>{
        name = 'Iris'
    }

    return (
        <div className = "home">
            <h2>Homepage</h2>
            <p>{name}</p>
            <button onClick = {handleClick }>Click me</button>
        </div>
      );
}
 
export default Home;
```



It doesn't update in the template. It is because the variable we create over `let name = 'Iris;'` is not reactive.

By that I mean that react doesn't watch it for changes or react to changing so when the value does change.

It doesn't trigger react to re-render the template with that new value inside it.


---
So in order for this to work, we have to make the value reactive. 

So that when it changes, react detects that and it re-renders the template where we output that value and we would see the new value in the browser. 

And we use something called a hook and that hook is called *useState* 

So hook and react is a special type of function that does a certain job.

The useState hook gives us a way to make a reactive value and also provides us with a way to change that value whenever we want.

```
import {useState} from 'react';  
// need to first import 
//the use of {} is because we want to destructure the usestate hook
// and that is from react library.  so this grab the function from  the react library

const Home = () => {

    const [name, setName] = useState('Brian'); 

    const handleClick = () =>{
        setName('Iris');
    }

    return (
        <div className = "home">
            <h2>Homepage</h2>
            <p>{name}</p>
            <button onClick = {handleClick }>Click me</button>
        </div>
      );
}
 
export default Home;
```