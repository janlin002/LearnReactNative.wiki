## Redux
```bash
npm i redux --save
npm i redux-react-hook --save
```
### 基礎資料夾建構
```bash
|-src
   |-Redux
      |-action.js
      |-reducer.js
      |-store.js
```
# 基礎Redux環境建構

### action.js
```javascript
export const CHANGE_NAME = 'CHANGE_NAME';
export function changeName(newName){
   return{
  type: 'CHANGE_NAME',
  payload:{newName:newName}
}
}
```
### reducer.js
```javascript
import 'CHANGE_NAME' from './action'
const initialState = {
  newName = 'jan'
}
export default function reducer(state = initialState, action){
   switch(action.type){
   case CHANGE_NAME:
    return{...state, newName: action.payload.newName}
   default:
    return state
}
}
```
### store.js
```javascript
import reducer from './reducer'
import {createStore} from 'redux'
export default function configureStore(){
  let store = createStore(
    reducer
)
  return store
}
```
### App.js
```javascript
import {StoreContext} from 'redux-react-hook'
import configureStore from './src/redux/store'

const store = configureStore()
const MyApp = () =>(
 return(
    <StoreContext.Provider value={store}>
      <App />
    </StoreContext.Provider>
 )
)
```
# UseMappedState vs UseDispatch
```javascript
import { useMappedState, useDispatch } from 'redux-react-hook';

// 把initialState的state全域使用
const myNewName = useMappedState(state => state.newName)
<Text>{myNewName}</Text>


const dispatch = useDispatch();

//dispatch法一
dispatch({type: 'CHANGE_NAME', payload: {myNewName: name}})

//dispatch法二
dispatch(changeName(name))
```