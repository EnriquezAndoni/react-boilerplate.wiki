# React Redux 

### Actions 
Actions are JavaScript objects that describe any event that should update the application’s state. These objects must have a **type** property in order to distinguish the specific type of action that occurred.

```
const CHANGE_NAME = 'CHANGE_NAME'
const myAction = {
  type: CHANGE_NAME
}
```

In order to make actions more portable and easier to test, we can wrap these actions in functions. These functions are called **action creators**.

```
export const CHANGE_NAME = 'CHANGE_NAME'
export function myAction ({ name }) {
  return {
    type: CHANGE_NAME,
    name
  }
}
```


### Reducers 
A reducer receives the current state and an action that was dispatched, then decides how to transform the current state into a brand new state based on the action it received.

```
function reducer (state, action) {
  switch (action.type) {
    case 'CHANGE_NAME' :
      return Object.assign({}, state, {
        name: action.name
      })
  }
}
```


### Store 
The store holds the apps state, dispatches actions, calls reducers and receives (Stores) the new state.

```
const store = Redux.createStore(<reducer>)

// Returns current state
store.getState() 

// Takes an action and passes to the reducer 
store.dispatch() 

// Takes a listener function that will be called whenever the state changes
store.subscribe(<listener function>) 
```


### React-Redux

`connect()`  allows you to specify which components should receive which data from the store and **Provider** makes `connect()` work properly. Let’s dive into both of those a bit more.

"In some cases, you want to pass data through the component tree without having to pass the props down manually at every level. You can do this directly in React with the powerful 'context' API"

```
<Provider store={store}>
  <App />
</Provider>
```


### mapStateToProps()
Allows you to specify which data from the store you want to be passed to your React component.

* `mapStateToProps()` optional argument, **ownProps**, gives the access to props passed into a connected component.
```
const mapStateToProps = (state, ownProps) => ({
  occupation: state.occupation,
  userInfo: `${ownProps.firstName}.`
})

export default connect(mapStateToProps)(MyComponent)
```


### Combine Reducers 
Redux’s `createStore()`  method only accepts one reducer! In order to create a valid store, we still need to figure out a way to combine more than one reducer.

```
export default combineReducers({
  reducer,
  anotherReducer,
})
```
