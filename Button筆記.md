方法一
好處：簡單明瞭
壞處：沒有hover效果
```bash
<View
    style={{
    backgroundColor: 'pink',
    width: 150,
    height: 40,
    borderRadius: '50%',
    borderColor: 'red',
    textAlign: 'center',
  }}
>
<Button title="click" color="black" />
</View>
```

方法二
使用TouchableHighlight
效果：有focus效果(反黑)
```bash
import {TouchableHighlight} from 'react-native'

<TouchableOpacity
    style={{
    backgroundColor: '#010023',
    color: 'white',
    width: 150,
    height: 40,
    display: 'flex',
    justifyContent: 'center',
    alignItems: 'center',
    borderRadius: '50%',
}}
   onPress={() => console.log('TouchableOP')}
>
<Text style={{ color: 'white' }}>TouchableOpacity</Text>
</TouchableOpacity>
```

方法三（常見）
使用TouchableOpacity
效果：反白
```bash
<TouchableOpacity
  style={{
  backgroundColor: '#010023',
  color: 'white',
  width: 150,
  height: 40,
  display: 'flex',
  justifyContent: 'center',
  alignItems: 'center',
  borderRadius: '50%',
}}
  onPress={() => console.log('TouchableOP')}
>
<Text style={{ color: 'white' }}>TouchableOpacity</Text>
</TouchableOpacity>
```
