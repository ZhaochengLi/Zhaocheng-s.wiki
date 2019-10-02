React: A JavaScript Library for Building User Interface
===
![ReactJS](https://github.com/ZhaochengLi/Zhaocheng-s/blob/master/source/images/reactjs-card.png)

- [Get Started](#get-started)
- [Main Concepts](#main-concepts)
<hr>

## Get Started
- [How to use it?](#how-to-use-it)
- [Create A New React App](#create-a-new-react-app)
### How to use it?
1. **Add a DOM container to the HTML**; Open the HTML page you want to edit, and add an enpty `<div>` tag to mark the spot where you want to display something with React. Setting up an unique `id` for the `<div>` will allow us to find it from the JS code later and display a React component inside of it. Be aware the `<div>` can be placed **anywhere but inside the `<body>` tag**. You can have as many independent DOM containers on one page as you need. They are usually empty, React will replace any existing content inside DOM containers.
 
        <div id="like_botton_container"></div>
2. **Add the script tags**; Add three `<script>` tags to the HTML page **right before the closing `</body>` tag,**
        
        // first two tags load React.
        <script src="https://unpkg.com/react@16/umd/react.development.js" crossorigin></script>
        <script src="https://unpkg.com/react-dom@16/react-dom.development.js" crossorigin></script>
        // the last tag loads you component code
        <script src="like_button.js"></script>
3. **Create a React Component**; Create a file called like_button.js next to your HTML page, and after all the codes you wrote, add two lines to the bottom of it (as below), these two lines of code find the `<div>` we added before to our HTML in the first step, and then display out "Like" button React component inside of it.

        const domContainer=document.querySelector('#like_button_container');
        ReactDOM.render(e(LikeButton), domContainer);
THAT'S IT!
##### (???)Notice: Reuse a component, it is a case that you wanto to display React components in multiple places on the HTML page.
##### (???)Notice: Minify Javascript for production;
##### (???)Try JSX.

### Create A New React App
We are going to use some popular React **toolchains** which help with tasks like:
- Scaling to many files and components;
- Using third-party libraries from npm;
- Detecting common mistakes early;
- Live-editing CSS and JS in development;
- Optimizing the output for production;

**You might not need a toolchain**. If you do not experience the problems desvribed above or do not feel feel comfortable using JavaScript yet, consider adding React as a plain `<script>` tag on an HTML page, optionally with **JSX**. **This is also the easiest way to integrate React into an existing website**. You can always add a large toolchain if you find it helpful.

#### Recommended Toolchains
the React team primarily recommends these solutions:
- If you are **learning React** or **creating a new single-page app**, use [`Create React App`](#create-react-app);
- If you are building a **server-rendered website with Node.js**, try [`Next.js`](#next.js);
- If you are building a **static content-oriented website**, get [`Gatsby`](#gatsby);
- If you are building a **component library** or **integrating with an existing codebase**, try [`More Flexible Toolchains`](#more-flexible-toolchains)

##### Create React App
##### Next.js
##### Gatsby
##### More Flexible Toolchains
<hr>

## Main Concepts
- [Hello World](#hello-world)
- [Introducing JSX](#introducing-jsx)
- [Rendering Elements](#rendering-elements)
- [Components and Props](#components-and-props)
- [State and Lifecycle](#state-and-lifecycle)
- [Handling Events](#handling-events)
- [Conditional Rendering](#conditional-rendering)
- [Lists and Keys](#lists-and-keys)
- [Forms](#forms)
- [Lifting State Up](#lifting-state-up)
- [Composition vs Inheritance](#composition-vs-inheritance)
- [Thinking in React](#thinking-in-react)

### Hello World
This is the smallest React example,

        ReactDOM.render(
            <h1>Hello World</h1>,
            document.getElementById("root")
        );

### Introducing JSX
- [Why JSX?](#why-jsx)
- [Embedding Expressions in JSX](#embedding-expressions-in-jsx)
- [JSX is an expression too](#jsx-is-an-expression-too)
- [Specifying Attribtues with JSX](#specifying-attributes-with-jsx)
- [Specifying Children with JSX](#specifying-children-with-jsx)
- [JSX Prevents Injection Attacks](#jsx-prevents-injection-attacks)
- [JSX Represents Objects](#jsx-represents-objects)

Consider this variable declaration:

        const element = <h1>Hello, world!</h1>;
This tag is neither a string nor HTML, it is called JSX, a syntax extension to JavaScript. And it is recommended using with React to describe what the UI should look like.

JSX produces React with "elements", we will explore rendering them to the DOM later. Now we are going to learn some basics about it.

#### Why JSX?
React doesn't require using JSX, but most poeple find it helpful as a visual aid when working with UI inside the JavaScript code, it also allows React to show more useful error and warning messages.

#### Embedding Expressions in JSX
- we declare a variable named `name` and use it inside JSX by **wrapping it in curly braces**:

        const name = 'John Park';
        const element = <h1>Hello, {name}</h1>;

        ReactDOM.render(
            element,
            document.getElementById('root')
        );
- You can put **any JavaScript expression** inside the curly braces in JSX, such as `2+2`, `user.firstName`, or `formatName(user)` and so on.
- For example, we can embed the result of calling a JavaScript function, `formatName(user)`, into an `<h1>` element.

        function formatName(user){
            return user.firstName + ' ' + user.lastName;
        }

        const user={
            firstName: 'Harper',
            lastName: 'Peres'
        };

        const element = {
            <h1>Hello, {formatName(user)}!</h1>
        };

        ReactDOM.render(
            element,
            document.getElementById('root')
        );
Notice that we split JSX over multiple lines for readability. While it isn't required, when doing this, we also recommend wrapping it in parentheses to avoid the pitfall of automatic semicolon insertion.

#### JSX is an expression too
JSX expressions become regular JavaScript function calls and evaluate to JavaScript objects. **This means that you can use JSX inside of `if` statements and `for` loops, assign it to variables, accept it as arguments, and return it from functions**:

        function getGreeting(user){
            if(user){
                return <h1>Hello, {formatName(user)}!</h1>;
            }
            return <h1>Hello, Stranger.</h1>;
        }

#### Specifying Attribtues with JSX
You may use quotes to specify string literals as attributes:

        const element = <div tabIndex="0"></div>;
You may also use curly braces to embed a JavaScript expression in an attribute:

        const element = <img src={user.avatarUrl}></img>;
Do not put quotes around curly braces when embedding a JavaScript expression in an attribute. You should either use quotes(for string values) or curly braces(for expression), but not both in the same attribute.

Notice that since JSX is closer to JS than HTML, React DOM uses `camelCase` property naming convention instead of HTML attributes names. For example, `class` become `className` in JSX, and `tabindex` becomes `tabIndex`.

#### Specifying Children with JSX
If a tag is empty, you may close it immediately with `/>`, for example,

        const element = <img src={user.avatarUrl} />;
JSX tags may also contain children,

        const element = (
            <div>
                <h1>Hello!</h1>
                <h2>Good to see you here.</h2>
            </div>
        );

#### JSX Prevents Injection Attacks
It is safe to embed user input in JSX, as below. By default, **React DOM escapes any values embedded in JSX before rendering them, thus it ensures you can never inject anything that's not explicitly written in your application. Everything is converted to a string bebore being rendered. This helps prevent `XSS(cross-site-scripting)` attacks.**
   
        const title = response.potentiallyMaliciousInput;
        // it is ok
        const element = <h1>{title}</h1>;

#### JSX Represents Objects
The following two examples are identical:

        const element (
            <h1 className="greeting">
                Hello, world!
            </h1>
        );

        const element = React.createElement (
            'h1',
            {className: 'greeting'},
            'Hello, world!'
        );
`React.createElement()` call performs a few checks to help you write bug-free code but essantially it creates an object like this,

        // this structure is simplified
        const element = {
            type: 'h1',
            props: {
                className: 'greeting',
                children: 'Hello, world!'
            }
        };
These objects are called **React elements**. **You can think of them as descriptions of what you want to see on the screen**. React read these objects and uses them to construct the DOM and keep it up to date.

## Rendering Elements: Elements are the smallest building blocks of React apps
An element describes what you want to see on the screen:

        const element = <h1>Hello, world</h1>



