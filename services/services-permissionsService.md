# baasicPermissionsService

Baasic Permissions Service provides an easy way to consume Baasic application permissions features. In order to obtain a needed routes `baasicPermissionsService` uses `baasicPermissionsRouteService`.



* * *

### baasicPermissionsService.routeService() 

Provides direct access to `baasicPermissionsRouteService`.


**Example**:
```js
baasicPermissionsService.routeService.get.expand(expandObject);
```


### baasicPermissionsService.find() 

Returns a promise that is resolved once the find action has been performed. Success response returns a list of access policies that match the specified search parameters.


**Example**:
```js
baasicPermissionsService.find('<section-name>', {
  search : '<search-phrase>'
})
.success(function (collection) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});    
```


### baasicPermissionsService.getActions() 

Returns a promise that is resolved once the getActions action has been performed. Success response returns a list of access policies that match the specified search parameters.


**Example**:
```js
baasicPermissionsService.find({
  pageNumber : 1,
  pageSize : 10,
  orderBy : '<publishDate>',
  orderDirection : '<asc|desc>',
  search : '<search-phrase>'
})
.success(function (collection) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});    
```


### baasicPermissionsService.getPermissionSubjects() 

Returns a promise that is resolved once the getPermissionSubjects action has been performed. Success response returns a list of matching user and role resources.


**Example**:
```js
baasicPermissionsService.getPermissionSubjects({
  orderBy : '<name>',
  orderDirection : '<asc|desc>',
  search : '<search-phrase>'
})
.success(function (collection) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
}); 
```


### baasicPermissionsService.create() 

Returns a promise that is resolved once the create action has been performed; this action creates a new permission resource.


**Example**:
```js
// readAction and updateActions are resources previously fetched using getActions.
baasicPermissionsService.create({
  actions : [readAction, updateAction],
  section : '<section-name>',
  username : '<username>'
})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicPermissionsService.remove() 

Returns a promise that is resolved once the remove action has been performed. If the action is successfully complete, an access policy assigned to the specified role and section will be removed. This route uses HAL enabled objects to obtain routes and therefore it doesn't apply `baasicPermissionsService` route template. Here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(permission);
var uri = params['model'].links('delete').href;
```


**Example**:
```js
// permission is a resource previously fetched using get action.				 
baasicPermissionsService.remove(permission)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicPermissionsService.createPermission() 

Creates a new in-memory permission object.


**Example**:
```js
// action collection are lookup items fetched using baasicLookupService.get action.
var actionCollection;
return baasicLookupService.get()
.success(function (data) {
  actionCollection = data;
})
.error(function (data, status, headers, config) {});
// subjectItem is an item fetched using baasicPermissionsService.getPermissionSubjects action.
baasicPermissionsService.createPermission('<section-Name>', actionCollection, subjectItem);
```


### baasicPermissionsService.findPermission() 

Finds a permission in a given permission collection.


**Example**:
```js
baasicPermissionsService.findPermission(permissionObj, permissionCollection);
```


### baasicPermissionsService.exists() 

Checks if a permission object exists in a given permission collection.


**Example**:
```js
baasicPermissionsService.exists(permissionObj, permissionCollection);
```


### baasicPermissionsService.togglePermission() 

Returns a promise that is resolved once the togglePermission action has been completed. The action will internally either call a `remove` or `create` action based on given criteria.


**Example**:
```js
baasicPermissionsService.togglePermission(permissionObj, action);
```


### baasicPermissionsService.getModulePermissions() 

Fetches and returns and object containing all existing module permissions.


**Example**:
```js
baasicPermissionsService.getModulePermissions('<section-name>');
```



* * *

**Notes:**
 - Refer to the [REST API documentation](https:&#x2F;&#x2F;github.com&#x2F;Baasic&#x2F;baasic-rest-api&#x2F;wiki) for detailed information about available Baasic REST API end-points.
 - All end-point objects are transformed by the associated route service.

*(c) 2015 Mono*

**Author:** Mono

**License:** MIT 

