# baasicAuthorizationService

Baasic Authorization Service provides an easy way to consume Baasic application authorization features.



* * *

### baasicAuthorizationService.getUser() 

Returns the currently logged in user.


**Example**:
```js
baasicAuthorizationService.getUser();
```


### baasicAuthorizationService.setUser() 

Sets the current user information. If no user information is provided, the user information is cleared from the storage and rootScope.


**Example**:
```js
baasicAuthorizationService.setUser(null);
```


### baasicAuthorizationService.updateUser() 

Updates current user information with new data.


**Example**:
```js
baasicLoginService.loadUserData()
.success(function (data) {
  // Update user information with refreshed data
  baasicAuthorizationService.updateUser(data);
})
.error(function (data) {})
.finally (function () {});				
```


### baasicAuthorizationService.getAccessToken() 

Retrives current user's access token.


**Example**:
```js
baasicAuthorizationService.getAccessToken();
```


### baasicAuthorizationService.updateAccessToken() 

Stores access token information.


**Example**:
```js
baasicLoginService.login({
  userName : "<username>"
  password : "<password>"
  options : ['session', 'sliding']
})
.success(function (data) {
  // Store token information
  baasicAuthorizationService.updateAccessToken(data);
})
.error(function (data, status) {})
.finally (function () {});				
```


### baasicAuthorizationService.resetPermissions() 

Retrives user permission hash. This action should be performed when user information is updated.


**Example**:
```js
baasicLoginService.loadUserData()
.success(function (data) {
  baasicAuthorizationService.resetPermissions();
  baasicAuthorizationService.updateUser(data);
})
.error(function (data) {})
.finally (function () {});				
```


### baasicAuthorizationService.hasPermission() 

Checks if current user has permissions to perform a certain action. To optimize performance this information is cached and can be reset using the resetPermissions action. Permissions cache should be reset when updated user information is set.


**Example**:
```js
baasicLoginService.loadUserData()
.success(function (data) {
  baasicAuthorizationService.resetPermissions();
  baasicAuthorizationService.updateUser(data);
})
.error(function (data) {})
.finally (function () {});				
```



* * *

*(c) 2015 Mono-Software*

**Author:** Mono-Software

**License:** MIT 

