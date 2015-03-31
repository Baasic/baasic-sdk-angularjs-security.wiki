# baasicPermissionsService

Baasic Permissions Service provides an easy way to consume Baasic application permissions features.



* * *

### baasicPermissionsService.routeService() 

Provides direct access to `baasicPermissionsRouteService`.


**Example**:
```js
baasicPermissionsService.routeService.get.expand(expandObject);
```


### baasicPermissionsService.find() 

Returns a promise that is resolved once the find action has been performed. Success response returns a list of access policies that match the specified search paramteres.


**Example**:
```js
baasicPermissionsService.find("<section-name>", {
  search : "<search-phrase>"
})
.success(function (collection) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});    
```


### baasicPermissionsService.getActions() 

Returns a promise that is resolved once the getActions action has been performed. Success response returns a list of access policies that match the specified search paramteres.


**Example**:
```js
baasicPermissionsService.find({
  pageNumber : 1,
  pageSize : 10,
  orderBy : "<publishDate>",
  orderDirection : "<desc>",
  search : "<search-phrase>"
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
  orderDirection : '<asc>',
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

Returns a promise that is resolved once the create action has been performed, this action creates a new permission resource.


**Example**:
```js
// readAction and updateActions are resources previously fetched using getActions.
baasicPermissionsService.create({
  actions : [readAction, updateAction],
  section : "<section-name>",
  userName : "<userName>"
})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicPermissionsService.remove() 

Returns a promise that is resolved once the remove action has been performed. If the action is successfully completed an access policy assigned to the specified role and section will be removed. This function doesn't use `baasicPermissionsRouteService` for obtaining route templates, however `remove` route can be obtained from permission resource (HAL enabled) objects like this:
```
var params = baasicApiService.removeParams(permissionObject);
var uri = params["model"].links('delete').href;
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicPermissionsService.remove(existingResource)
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
baasicPermissionsService.createPermission("<section-Name>", actionCollection, subjectItem);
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
baasicPermissionsService.getModulePermissions("<section-name>");
```



* * *

*(c) 2015 Mono*

**Author:** Mono

**License:** MIT 

