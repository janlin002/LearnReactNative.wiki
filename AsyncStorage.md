## AsyncStorage
[官網](https://reactnative.dev/docs/asyncstorage)
### 類似Cookie，且為官方唯一支援的儲存方法
### 基本操作：
```javascript
AsyncStorage.setItem() // 存入
AsyncStorage.getItem() // 讀取
AsyncStorage.removeItem() // 刪除
```
### 安裝(擇一)
```javascript
expo install @react-native-async-storage/async-storage

npm install @react-native-async-storage/async-storage
```
### 引入
```javascript
import AsyncStorage from '@react-native-async-storage/async-storage';
```