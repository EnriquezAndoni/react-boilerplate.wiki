# React and Redux 

## Table of contents

* [Introduction](#introduction)
* [Actions](#actions)
* [Reducers](#reducers)
* [Store](#store)
* [React Redux](#react-redux)
    * [ 1. mapStateToProps](#1-mapstatetoprops)
    * [ 2. Combine Reducers](#2-combine-reducers)
    * [ 3. Middleware](#3-middleware)
* [More information](#more-information)


## Introduction


react-boilerplate project uses Redux a predictable state container for JavaScript apps.

It helps you write applications that behave consistently, run in different environments (client, server, and native), and are easy to test. On top of that, it provides a great developer experience, such as live code editing combined with a time traveling debugger.


## Actions 
Actions are JavaScript objects that describe any event that should update the application’s state. These objects must have a **type** property in order to distinguish the specific type of action that occurred.

```javascript
const CHANGE_NAME = 'CHANGE_NAME'
const myAction = {
  type: CHANGE_NAME
}
```

In order to make actions more portable and easier to test, we can wrap these actions in functions. These functions are called **action creators**.

```javascript
export const CHANGE_NAME = 'CHANGE_NAME'
export function myAction ({ name }) {
  return {
    type: CHANGE_NAME,
    name
  }
}
```


## Reducers 
A reducer receives the current state and an action that was dispatched, then decides how to transform the current state into a brand new state based on the action it received.

```javascript
function reducer (state, action) {
  switch (action.type) {
    case 'CHANGE_NAME' :
      return Object.assign({}, state, {
        name: action.name
      })
  }
}
```


## Store 
The store holds the apps state, dispatches actions, calls reducers and receives (Stores) the new state.

```javascript
const store = Redux.createStore(<reducer>)

// Returns current state
store.getState() 

// Takes an action and passes to the reducer 
store.dispatch() 

// Takes a listener function that will be called whenever the state changes
store.subscribe(<listener function>) 
```


## React Redux

`connect()`  allows you to specify which components should receive which data from the store and **Provider** makes `connect()` work properly. Let’s dive into both of those a bit more.

"In some cases, you want to pass data through the component tree without having to pass the props down manually at every level. You can do this directly in React with the powerful 'context' API"

```javascript
<Provider store={store}>
  <App />
</Provider>
```

### 1. mapStateToProps()
Allows you to specify which data from the store you want to be passed to your React component.

* `mapStateToProps()` optional argument, **ownProps**, gives the access to props passed into a connected component.

```javascript
const mapStateToProps = (state, ownProps) => ({
  occupation: state.occupation,
  userInfo: `${ownProps.firstName}.`
})

export default connect(mapStateToProps)(MyComponent)
```

### 2. Combine Reducers 
Redux’s `createStore()`  method only accepts one reducer! In order to create a valid store, we still need to figure out a way to combine more than one reducer.

```javascript
export default combineReducers({
  reducer,
  anotherReducer,
})
```


### 3. Middleware
Between the dispatching of actions and the reducer, it can be introduced a software called middleware to intercept the action before it ever reaches the reducer.

Once middleware receives the action, it can then carry out a number of operations before passing the action along to the reducer, including: 
   * Producing a side effect (e.g., logging state)
   * Processing the action on its own (e.g., making an asynchronous HTTP request)
   * Redirecting the action (e.g., to another piece of middleware)
   * Running some code during the dispatch
   * Dispatching supplementary actions

`createStore(reducer, [enhancer])`

Redux provides us with the `applyMiddleware()`  function that we can use as our enhancer argument. `applyMiddleware()`  can accept multiple arguments, so if needed, we can apply more than one middleware to an app. 


## More information

For more information visit [react](https://redux.js.org/docs/basics/UsageWithReact.html).
