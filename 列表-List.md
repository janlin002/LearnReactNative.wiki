[官方文件](https://reactnative.dev/docs/using-a-listview)

[FlatList官網](https://reactnative.dev/docs/0.62/flatlist)
### 基本概念：
```bash
把Stack的效果包在TouchableOpacity裡面，並且透過FlatList渲染出來
```
## 以FlatList為例
### FlatList基本Props:
```bash
data = 數據來源
renderItem = 希望執行的方式
keyExtractor = 給每個元素id
```
### FlatList操作
```javascript
import React, { useState, useEffect } from 'react';
import {
  StyleSheet,
  Text,
  View,
  Button,
  FlatList,
  TouchableOpacity,
} from 'react-native';

//因為沒有api所以先自己寫一個假的
const FAKE_DATA = [
  {
    id: '1',
    note: '1',
    date: 2021 / 4 / 5,
  },
  {
    id: '2',
    note: '2',
    date: 2021 / 4 / 5,
  },
  {
    id: '3',
    note: '3',
    date: 2021 / 4 / 5,
  },
  {
    id: '4',
    note: '4',
    date: 2021 / 4 / 5,
  },

  {
    id: '5',
    note: '5',
    date: 2021 / 4 / 5,
  },
  {
    id: '6',
    note: '6',
    date: 2021 / 4 / 5,
  },
  {
    id: '7',
    note: '7',
    date: 2021 / 4 / 5,
  },
  {
    id: '8',
    note: '8',
    date: 2021 / 4 / 5,
  },
];

export default function Home(props) {
  const [dataItem, setDataItem] = useState('');
  
  //使用UseEffect，讓程式在初始化時可以吃到FAKE_DATA裡面的值
  useEffect(() => {
    const fakeData = FAKE_DATA;
    setDataItem(fakeData);
  });
  const showClickItem = (cases) => {
    props.navigation.push('HomeScreen', { passProps: cases });
  };
  const renderItem = (cases) => {
    return (
      <TouchableOpacity onPress={() => showClickItem(cases)}>
        <View>
          <View style={{ flex: 1 }}>
            <Text
              ellipsizeMode="tail" //換行
              numberOfLines={3} //行數限制
              style={{ marginTop: 10, fontSize: 15 }}
            >
              {cases.note}
            </Text>
            <Text
              ellipsizeMode="tail"
              numberOfLines={3}
              style={{ marginBottom: 10, fontSize: 10 }}
            >
              {cases.date}
            </Text>
          </View>
          <View style={{ height: 1, backgroundColor: '#dddddd' }}></View>
        </View>
      </TouchableOpacity>
    );
  };
  return (
    <View>
      <FlatList
        data={dataItem}
        renderItem={(cases) => renderItem(cases.item)}
        keyExtractor={(cases) => cases.id}
        style={{ backgroundColor: 'white' }}
      />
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