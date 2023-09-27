## Fragments
In React, a component cannot return more than 1 element. So there could be one container / root element but this is unnecessary which can be a `<div>`. A better way is to use a `<Fragment>`. In this way there won't be an additional element in the dom.
You can also use empty angle brackets to use a fragment for wrapping its children.

## Using .map() instead of for loops
Unlike JS there are no for loops, but you can use the `.map()` arrow function to loop over an array. If you want to render a variable (or another value), use curly brackets when your inside the JSX html elements.