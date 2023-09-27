## What is React?
React is a JavaScript library for building dynamic and interactive user interfaces.
With React we no longer need to worry about querying and updating DOM elements, because React will take care of this by updating these elements for each reusable component which is of course more organise.

## Using [Vite](https://vitejs.dev/)
I created the react app by using tool Vite, which is kind of fast and has small bundler sizes. This is actually a frontend development environment to build fast and optimized web applications. 
In short, this can be done by: `npm create vite@4.1.0` (or the latest version), create the app and click on React and TypeScript.
Then install the dependencies (`npm install`) and run the webserver by `npm run dev`.

## Using TypeScript
In this project I used React with TS which are the files with `tsx`. Mostly its `.ts` for plain TypeScript files, but we use `.tsx` for React components.

## Writing components
Writing components can be done on two ways:
1. Using a JavaScript class components
2. Using a function based components (which are more concise and easier)
So I did the second option, because this is getting more popular.

In the src folder, you can see the components written in TS. For using them, they need to be exported and imported. For example, see `Message.tsx`. Hereby you see the syntax of JSX, which describes the component UI with JavaScript and HTML. These functions will ofcourse be converted to JS.
Note: the `App.tsx` is the root component and the `Message.tsx` is the child.

## Rendering web applications with react-dom
My application is actually depending on two libraries: React and React-dom which can be seen in `package.json` under the dependencies. 
In `main.tsx` you can see that the `App.tsx` is getting rendered inside the `<div id="root"></div>` (see `index.html`) by using `ReactDom.createRoot()`. This is used to render ***web applications*** inside the browsers. There's also react-native which is used for apps.

## Using Bootstrap
Bootstrap is a popular CSS library that gives some CSS classes for styling.