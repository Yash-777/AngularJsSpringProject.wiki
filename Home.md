#### Spring References [Documents](http://docs.spring.io/spring/docs/):

* [**`1.1.x`**](http://docs.spring.io/spring/docs/1.1.x/spring-reference.pdf)
* [1.2.x](http://docs.spring.io/spring/docs/1.2.x/reference/introduction.html)
* [2.0.x](http://docs.spring.io/spring/docs/2.0.x/spring-reference.pdf)
* [2.5.x](http://docs.spring.io/spring/docs/2.5.x/spring-reference.pdf)
* [3.1.0.M1](http://docs.spring.io/spring/docs/3.1.0.M1/spring-framework-reference/pdf/spring-framework-reference.pdf)
* [3.1.0.M2](http://docs.spring.io/spring/docs/3.1.0.M2/spring-framework-reference/pdf/spring-framework-reference.pdf)


#### Angular

 * [how-do-i-use-scope-watch-and-scope-apply-in-angularjs](https://stackoverflow.com/q/15112584/5081877)

```javascript
$http({
    method: 'POST',
    url: 'myUri', 
    data: { param1: 'value1', param2: JSON.stringify(objJSON) },
    // data: $httpParamSerializerJQLike(json-form-data),
    headers: { 'Content-Type': 'application/x-www-form-urlencoded' }
}).then(
    function(res) {
        console.log('succes !', res.data);
        deferred.resolve(res.data);
    },
    function(err) {
        console.log('error...', err);
        deferred.resolve(err);
    }
);

/*    }).success(function(data, status, headers, config) {

    }).error(function(data, status, headers, config) {

    });*/

//Angular
this.http.post('/api', urlSearchParams)
.subscribe(
      data => {
        alert('ok');
      },
      error => {
        console.log(JSON.stringify(error.json()));
      }
    )
```
```
Spring IOC Object creation
 * SingleTon
 * prototype
bean.getBean(); // T1 thread, hold object for 1min
bean.getBean(); // T2 thread check object same for single ton & new object for prototype.
```