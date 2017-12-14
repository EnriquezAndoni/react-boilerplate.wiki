# Comparation

## Table of contents

* [Introduction](#introduction)
* [Normal Redux](#normal-redux)
* [Redux + Reduxsauce + Immutable](#redux-+-reduxsauce-+-immutable)


## Introduction

This react-boilerplate project uses a combination of many packages to create a clean redux syntax.
The purpose of this wiki is to explain the differences between the normal redux syntax and the new syntax.

## Normal Redux

This is a full example of a normal Redux application

**Actions file**

```javascript
export const ADD_NAME = 'ADD_NAME'

export function addName ({ name }) {
  return {
    type: ADD_RECIPE,
    name
  }
}
```

**Reducers file** 

```javascript
import { combineReducers } from 'redux'

import {
  ADD_NAME
} from '../actions'

function user (state = {}, action) {
  switch (action.type) {
    case ADD_NAME :
      const { name } = action

      return {
        ...state,
        [user.name]: name,
      }
    default :
      return state
  }
}

export default combineReducers({
  user
})
```

**Index file**

```javascript
import reducer from './reducers'
import { createStore } from 'redux'
import { Provider } from 'react-redux'

const store = createStore(reducer)

ReactDOM.render(
  <Provider store={store}>
    <Component />
  </Provider>,
  document.getElementById('root')
)
```

**Component file**

```javascript
import { user } from '../actions'

this.props.addUsername({ name: 'My Name' })

function mapDispatchToProps (dispatch) {
  return {
    addUserName: (data) => dispatch(user(data))
  }
}

export default connect(mapDispatchToProps)(Component)
```


## Redux + Reduxsauce + Immutable


**Redux file** 

Contains Actions + Reducers with reduxsauce and seamless-immutable

```javascript
import { createReducer, createActions } from 'reduxsauce'
import Immutable from 'seamless-immutable'

/* ------------- Types and Action Creators ------------- */
const {Types, Creators} = createActions({
  setConfiguration: ['init']
})

export const SettingsTypes = Types
export default Creators

/* ------------- Initial State ------------- */
export const INITIAL_STATE = Immutable({
  init: null
})

/* ------------- Reducers ------------- */
export const setConfiguration = (state, {init}) => state.merge({
  init
})

/* ------------- Hookup Reducers To Types ------------- */
export const reducer = createReducer(INITIAL_STATE, {
  [Types.SET_CONFIGURATION]: setConfiguration
})
```

**Create Store file**

```javascript
import { combineReducers } from 'redux'
import configureStore from './CreateStore'
import { createStore } from 'redux'

export default () => {
  /* ------------- Assemble The Reducers ------------- */
  const rootReducer = combineReducers({
    settings: require('./SettingsRedux').reducer
  })

  return createStore(rootReducer)
}
```

**Index file**

```javascript
import reducer from './reducers'
import { Provider } from 'react-redux'
import createStore from './Redux'

const store = createStore()

ReactDOM.render(
  <Provider store={store}>
    <Component />
  </Provider>,
  document.getElementById('root')
)
```

