```bash
import {Image} from 'react-native'

<Image style={{
   width: 100,
   height: 100
}} 
  source={{require(./指定位置)}} //方法一
  source={{uri: 'http.......'}} //方法二
/>
```