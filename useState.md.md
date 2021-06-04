It doesn't update in the template. It is because the variable we create over `let name = 'Iris;'` is not reactive.

By that I mean that react doesn't watch it for changes or react to changing so when the value does change.

It doesn't trigger react to re-render the template with that new value inside it.


---
So in order for this to work, we have to make the value reactive. 

So that when it changes, react detects that and it re-renders the template where we output that value and we would see the new value in the browser. 

And we use something called a hook and that hook is called *useState* 

```
import {useState} from 'react';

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