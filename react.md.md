* [What is React](What_is_React.md)

# What is React?

It is a declarative, efficient, and flexible **JavaScript library** for building user interfaces

It lets you compose complex UIs from small and isolated pieces of code called **\#1.components**.

Allow us to easily create **\#2.Single Page Apps** -SPA's for short.

**\#1.components:**

a components contain

template: it is like a place we contain html but it is jss (not javascript).
           
&
           
logic: something like javascript.

put it more simply components is just the function that return jss(template) with some js in it.

**\#2. how it work is:**
  
the server only ever need to send a single html page to a browser for the website to run fully and then react takes over and manages the whole website in the browser including any kind of website data or user interactivity such as click events and even 
routing from page to so users can still navigate from page to page by clicking links in the website

But those new pages are not sent to the browsers from the server instead react changes all the content in the browser depending on the route of the url of the link that the user clicks for example:  if a user clicks on the contact link then react will look at the url forward slash contact and then maybe inject a contact form onto the page so this process of react doing all of the work in the browser.

Means that the new page are loaded in really quickly and it results in very speedy users experience.   Now this process is in contrast to traditional websites whereby every link a users clicks sends a request to the server for a new html page so if you click on a contact link traditionally without react it would send a request to the server. The server would look at this url and then would send it back an html page to the browser and it will be the same for every page.    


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