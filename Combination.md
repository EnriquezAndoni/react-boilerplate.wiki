# Combination

## Table of contents

* [Introduction](#introduction)
* [Redux](#redux)
* [Seamless Immutable](#seamless-immutable)
* [Reduxsauce](#reduxsauce)


## Introduction

react-boilerplate project uses a combination of redux, seamless-immutable and reduxsauce.

## Redux 

For Redux information visit [react-redux wiki](https://github.com/EnriquezAndoni/react-boilerplate/wiki/Redux).


## Seamless Immutable

Immutable JS data structures which are backwards-compatible with normal Arrays and Objects.

```javascript
var array = Immutable(["totally", "immutable", {hammer: "Can’t Touch This"}])

array[1] = "I'm going to mutate you!"
array[1] // "immutable"
```

For more information visit [seamless-immutable](https://github.com/rtfeldman/seamless-immutable).

## Reduxsauce

Reduxsauce provides a few tools for working with Redux-based codebases.

### 1. createReducer

Determining the initial state:

````javascript
const INITIAL_STATE = Immutable({ name: null, age: null })
````

**Running**

A reducer is a function. It has 2 inbound parameters and returns the new state:

```javascript
const sayHello = (state = INITIAL_STATE, action) => {
  const { age, name } = action
  return { ...state, age, name }
}
```

**Knowing When To Run**

In Redux, all reducers fire in response to any action. It's up to the reducer to determine if it should run in response. This is usually driven by a switch on action.type.

We can use a simple object registry to map action types to our reducer functions.

```javascript
import Types from './actionTypes'

export const HANDLERS = {
  [Types.SAY_HELLO]: sayHello,
  [Types.SAY_GOODBYE]: sayGoodbye
}
```

**Injecting Into The Global State Tree**

Move that decision upstream. Up to the root reducer where you use Redux's `combineReducers().

So, that brings us back to reduxsauce. Here's how we handle exporting the reducer from our file:

So, that brings us back to reduxsauce. Here's how we handle exporting the reducer from our file:
 
 ```javascript
 export default createReducer(INITIAL_STATE, HANDLERS)
 ```

**Complete Example**

```javascript
// sampleReducer.js
import { createReducer } from 'reduxsauce'
import Types from './actionTypes'

// the initial state of this reducer
export const INITIAL_STATE = { error: false, goodies: null }

export const success = (state = INITIAL_STATE, action) => {
  return { ...state, error: false, goodies: action.goodies }
}

export const failure = (state = INITIAL_STATE, action) => {
  return { ...state, error: true, goodies: null }
}

// map our action types to our reducer functions
export const HANDLERS = {
  [Types.GOODS_SUCCESS]: success,
  [Types.GOODS_FAILURE]: failure
}

export default createReducer(INITIAL_STATE, HANDLERS)
```

### 2. createTypes

Use `createTypes() to create the object representing your action types. It's whitespace friendly.

```javascript
// Types.js
import { createTypes } from 'reduxsauce'

export default createTypes(`
  LOGIN_REQUEST
  LOGIN_SUCCESS
  LOGIN_FAILURE
  
  LOGOUT
`, {}) // options - the 2nd parameter is option
```

### 3. createActions

Use createActions() to build yourself an object which contains Types and Creators.

```javascript
import { createActions } from 'reduxsauce'

const { Types, Creators } = createActions({
  loginRequest: ['username', 'password'],
  loginSuccess: ['username'],
  loginFailure: ['error'],
  logout: null,
  custom: (a, b) => ({ type: 'CUSTOM', total: a + b })
}, {}) // options - the 2nd parameter is optional
```

By passing an array of items, these become the parameters of the creator and are attached to the action.

````javascript
Creators.loginRequest('steve', 'secret') 
// { type: 'LOGIN_REQUEST', username: 'steve', password: 'secret' }
````

For more information visit [reduxsauce](https://github.com/infinitered/reduxsauce).


