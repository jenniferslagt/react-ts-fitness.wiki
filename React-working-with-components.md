## Fragments
In React, a component cannot return more than 1 element. So there could be one container / root element but this is unnecessary which can be a `<div>`. A better way is to use a `<Fragment>`. In this way there won't be an additional element in the dom.
You can also use empty angle brackets to use a fragment for wrapping its children.

## Using .map() instead of for loops
Unlike JS there are no for loops, but you can use the `.map()` arrow function to loop over an array. If you want to render a variable (or another value), use curly brackets when your inside the JSX html elements.

## Key props
Each key property can be used to uniquely identify an element, for example each item inside an array. React needs this to keep track of the items. When you add, remove or edit item dynamically, React knows what part of the page should be updated. Mostly, this is an id. So a key is actually a string attribute on an element, for example:
`<li key={item.id}>{item}</li>`

## Handling events
So in React each element has a "prop" called `onClick` where you can add a function when the element is clicked. You can add the function `handleClick` to an element like this:
`<button onClick={handleClick}></button>`

Note that you don't have to call the function by using parentheses, because that will be done later.

## Managing state
Every element of component can have a state. That means that it can change over time. To do that you have to import a built-in function from React which is called `useState`. We call these imported functions hooks. This allows us to tap into built-in features in react.
So with the state hook we can update the DOM. 
