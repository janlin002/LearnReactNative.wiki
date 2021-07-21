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
### 基本觀念
```bash
把資料存到useState中,透過按下Button存到asyncStorage,這樣一來就可以在下次從新渲染時顯示這次更改的內容
```

## 代碼展示

### src/Helper/StorageHelper.js
```javascript
import AsyncStorage from '@react-native-async-storage/async-storage';

export const setUserToken = (key, value) => AsyncStorage.setItem(key, value);
export const getUserToken = (key) => AsyncStorage.getItem(key);
```

### App.js
```javascript
import React, { useState, useEffect } from 'react';
import {
  StyleSheet,
  Text,
  View,
  TextInput,
  TouchableHighlight,
} from 'react-native';
import * as StorageHelper from './src/Helper/StorageHelper';

export default function App() {
  const [name, setName] = useState('');

  useEffect(() => { //初始化時載入上次輸入的內容
    getUserName();
  }, []);

  const getUserName = async () => {
    let nameInfo = await StorageHelper.getUserToken('name');
    if (nameInfo) {
      setName(nameInfo);
    }
  };

  const setUserName = async () => {
    try {
      await StorageHelper.setUserToken('name', name); // 把值加入到asyncStorage中
    } catch (err) {
      console.log(err);
    }
  };

  return (
    <View style={styles.container}>
      <TextInput
        style={{
          width: 200,
          height: 30,
          backgroundColor: 'orange',
          color: 'black',
          textAlign: 'center',
        }}
        onChangeText={(text) => setName(text)} // 更改useState
        value={name}
      />
      <Text>Hello {name}!</Text>
      <TouchableHighlight
        style={{
          width: 100,
          height: 20,
          backgroundColor: 'pink',
          marginTop: 10,
        }}
        onPress={() => setUserName()}
      >
        <Text style={{ textAlign: 'center' }}>Change Name</Text>
      </TouchableHighlight>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#fff',
    alignItems: 'center',
    justifyContent: 'center',
  },
});

```