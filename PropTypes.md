主要是鑒定傳過來的props的型別是否有符合規定

```javascript
npm i prop-types
import PropTypes from 'prop-types'

MyApp.PropTypes = {
  text: PropTypes.string.isRequired
  onPress: PropTypes.func
}
```