## Security Module

Baasic AngularJS Security services and their functions can be found bellow. For further details please check the [API documentation](../../../baasic-rest-api/wiki)

### SDK Documentation
* [Baasic App. Settings SDK Documentation](../../../baasic-sdk-angularjs-app-settings/wiki)
* [Baasic Articles SDK Documentation](../../../baasic-sdk-angularjs-articles/wiki)
* [Baasic Core SDK Documentation](../../../baasic-sdk-angularjs-core/wiki)
* [Baasic Dynamic Resource SDK Documentation](../../../baasic-sdk-angularjs-dynamic-resource/wiki)
* [Baasic Key Value SDK Documentation](../../../baasic-sdk-angularjs-key-value/wiki)
* [Baasic Membership SDK Documentation](../../../baasic-sdk-angularjs-membership/wiki)
* [Baasic Value Set SDK Documentation](../../../baasic-sdk-angularjs-value-set/wiki)

#### baasicAuthorizationService

Baasic Authorization Service provides an easy way to consume Baasic application authoriation features.

* `getUser` - Gets user the currently logged in user
* `setUser` - Sets current user information
* `updateUser` - Updates current user information with new data
* `getAccessToken` - Gets access token
* `updateAccessToken` - Updates access token
* `resetPermissions` - Resets all permissions
* `hasPermission` - Checks if current user has permissions to perform a certain action

Here is an example on how to use the `baasicAuthorizationService`:

```javascript
baasicAuthorizationService.getUser()
    .success(function(data) {
        // data variable contains a current user object
    });
```

#### baasicPermissionsService

Baasic Permissions Service provides an easy way to consume Baasic application permissions features.

* `getActions` - Returns a list of access policies that match the specified search paramteres
* `create` - Creates a new permission resource
* `remove` - Removes a permission resource
* `find` - Returns a list of access policies that match the specified search paramteres
* `createPermission` - Creates a new in-memory permission object
* `createPermission` - Finds a permission in a given permission collection
* `createPermission` - Checks if a permission object exists in a given permission collection
* `createPermission` - Creates a new in-memory permission object
* `togglePermission` - Depending on the conditions this action either creates or removes a permission resource

`baasicPermissionsService` is used in the same way as the `baasicAuthorizationService`.

#### baasicRecaptchaService

Baasic Recaptcha Service provides an easy way to consume Baasic application recaptcha features.

* `create` - Creates a new reCaptcha instance
* `challenge` - Returns a new reCaptcha challenge
* `response` - Returns a user response
* `reload` - Reloads reCaptcha challenge
* `destroy` - Destroys reCaptcha instance

`baasicRecaptchaService` is used in the same way as the `baasicAuthorizationService`.

#### baasicPermissionsRouteService

Baasic Permissions Route Service provides Baasic route templates which can then be expanded to Baasic REST URI's through the [URI Template](../../../uritemplate-js) by providing it with an object that contains URI parameters. `baasiccPermissionsService` uses `baasicPermissionsRouteService` to obtain a part of needed routes while the other part is obtained through HAL. `baasicPermissionsRouteService` by convention uses the same function names as `baasicPermissionsService`.

Here is a list of all the `baasicPermissionsRouteService` functions:

* `getActions`, `getRoles`, `getUsers`, `create`, `find`
* `parse` - Provides direct access to the `uriTemplateService`

URI templates can be expanded manually like this:

```javascript
var params = { searchQuery: "myQuery", page: 4, rpp: 3 };
var uri = baasicPermissionsRouteService.getRoles.expand(params);
// uri will yield "/roles/?searchQuery=<search-phrase>&page=4&rpp=3"
```