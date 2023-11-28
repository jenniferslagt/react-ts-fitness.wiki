## What's redux?

Redux is a state management library which stores states in a central repository. This store is global. In this way, different components can use the same state, without passing in through other components.

So store is actually a JS object. So if you update data for example in the store, this will be done on all the components as well which makes the application is in sync.


### Pros and the cons
+ Caching (a state). When you load a page for the first time, data doesn’t have te to be re-download from the server. This is because the entire state is already available on the client inside a JS object.
+ Debugging. You can easily track the users *actions* and the state of the store by using the Redux dev tools (chrome extension). You can undo actions and see what’s “updates” on the interface. This is called time travel debugging. 
- Redux is based on functional programming, which can be complex.
- You have to write some boilerplate things to get it done. This can be a bit of a struggle.

## Diving into Redux
*Store*
With redux we store our application state inside a JavaScript object: the store. It contains all the data that the application needs to function. This is accessible by all the UI components. We cannot directly changed the store, because Redux is build on functional programming principles. A store can have many slices (objects / parts of the state). For each slice there’s a reducer responsible for updating a specific slice of the store.

*Reducer*
So store is an immutable object. To update it we should take a function with a state parameter and return it with the updated store. This function is called a *reducer*. We also need a second parameter: action. Another JavaScript object that describes what happend. 
The reducer function will look like this:
`const reducer = (store, action) => {}`

*Action*
Action: the events or interactions that a user has with the application. The action object needs a type property. Based on the type of the action, the use will know what properties of the state must be updated. 

*In short*
- Store: an object that includes the application state.
- Action: an object that presents what just happend, like events.
- Reducer: responsible for updating the slice of the store. These are *pure functions*, they don’t touch global state variables or mutate arguments.

## The steps of Redux (How does it work)
So in steps, this is what Redux does:
1. A user performs an action (event).
2. We have an action object and dispatch it to the store object.
3. The store has a dispatch method which takes the action forward to the reducer.
4. The reducer computes the new state and returns it to the store.
5. The stores will set the state internally and notify the UI components about the update.

We can store the state of an application under the type property of the action object. An action can contain properties which will describe the action, this should be minimal. 

The reducer can return a new state based on action.type. We also want to add our business logic. It’s important to end with returning a state in reducer, because if we dispatch an action that doesn’t exist we don’t want our system to crash.
If the store is undefined, we don’t want to return an undefined state. So we want to add an initial state. We can set that in the function, like this:
`const reducer = (state =[], action) => {}`

## How to create a store
As I told you, a con of using Redux is to write the boilerplate things. In order to make a store you have to import and use `createStore`. `createStore(reducer)` is a *higher order function*: takes a function as an argument which is the reducer. Store is an object with properties.

## FYI: Some methods of the store object
* With store.dispatch() you can pass an action. Like this
`store.dispatch({`
	`type: “bugAdded”,`
	`payload: {`
		`description: “Bug1”	`
	`}`
`})`
You can see the state with console.log(store.getStater()) 
* Whenever the store gets changed you want to refresh / re-render the UI. The subscribe() of the store is a function which gets called every time this changed. It works like this: store.subscribe(() => {
	// this gets executed
}) 
