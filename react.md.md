* [What is React](What_is_React.md)

* [Click Event](Click_Event.md)



## Usage

```
return (

      <button className="square">

      {this.props.vaule}    //變數(this.props.vaule)的數值 

      </button>
      )
```

```
return (

      <button className="square">

      this.props.vaule      //只是顯示this.prop.vaule

      </button>
      )
```

{} specify dynamic vaule


## Click Events


```
 const handleClick = () =>{
        console.log("hello" , e);
    }

    const   handleClickagain = (name) => {
        console.log("hello again " + name , e.target);
    }

    return (
        <div className = "home">
            <h2>Homepage</h2>
            <button onClick = {handleClick }>Click me</button>
            <button onClick = {() => handleClickagain('Brian') }>Click me</button>
        </div>
      );

```


the event object or the event parameter that we automatically get access to inside these functions

: ` onClick = function; `

when the event occurs

so ` onClick = {handleClick} ` can directly get ` e  `


but ` <button onClick = {() => handleClickagain('Brian') }>Click me</button> ` how can it get the e parameter?

Because it not being referenced as the function (that one ` onClick = function; `)

A:

this one right here ` onClick = {() => handleClickagain('Brian') } ` the anonymous function gets access to the event object automatically if we want to use it inside our custom function (` handleClickagain('Brian'); `) we can just pass in as an argument and it can be third or be second it doesn't really matter

```
 const handleClick = (e) =>{
        console.log("hello" , e);
    }

    const   handleClickagain = (name,e) => {
        console.log("hello again " + name , e.target);
    }

    return (
        <div className = "home">
            <h2>Homepage</h2>
            <button onClick = {handleClick }>Click me</button>
            <button onClick = {(e) => handleClickagain('Brian',e) }>Click me</button>
        </div>
      );

```

 
### Question 

why it would invoke right away the page start

```
const   handleClick = () => {
        console.log("hello");
    }

    return (
        <div className = "home">
            <h2>Homepage</h2>
            <button onClick = {handleClick()}>Click me</button>
        </div>
      );
```

and why it would only invoke when click the button?

```
const   handleClick = () => {
        console.log("hello");
    }

    return (
        <div className = "home">
            <h2>Homepage</h2>
            <button onClick = {handleClick}>Click me</button>
        </div>
      );
```

and how pass in something ex: handleClick(text)  with the parenthese that  invoke function automatically?

---

we can wrap it in anonymous function which isn't firing to begin with so only now when we click on this button it fires this function and then invokes the other which passes in the name 

```
    const   handleClick = (name) => {
        console.log("hello " + name);
    }

    return (
        <div className = "home">
            <h2>Homepage</h2>
            <button onClick = {() => {
                handleClick('Brian');
            }}>Click me</button>
        </div>
      );
```