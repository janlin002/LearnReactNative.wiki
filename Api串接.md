## 把非同步的部分寫在useEffect裏(fetch)
```javascript
useEffect(()=>{
fetchData();
})
const fetchData = () => {
    const url =
      '網址';
    fetch(url)
      .then((res) => res.json())
      .then((resData) => setData(resData))
      .catch((err) => console.log(err));
  };
```
## Axios
```javascript
axios.get('/user?ID=12345')
  .then(function (response) {
    // handle success
    console.log(response);
  })
  .catch(function (error) {
    // handle error
    console.log(error);
  })
  .then(function () {
    // always executed
  });
```
## fetch
```javascript
fetch('http://example.com/movies.json')
  .then(function(response) {
    return response.json();
  })
  .then(function(myJson) {
    console.log(myJson);
  });
```