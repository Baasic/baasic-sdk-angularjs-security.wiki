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

### baasicAuthorizationService

Baasic Authorization Service provides an easy way to consume Baasic application authoriation features.

Here is an example on how to use the `baasicAuthorizationService`:

```javascript
baasicAuthorizationService.getUser()
    .success(function(data) {
        // data variable contains a current user object
    });
```

For more information please visit [authorizationService](services-authorizationService) documentation.

### baasicPermissionsService

Baasic Permissions Service provides an easy way to consume Baasic application permissions features.

`baasicPermissionsService` is used in the same way as the `baasicAuthorizationService`.

For more information please visit [permissionsService](services-permissionsService) documentation.

### baasicRecaptchaService

Baasic Recaptcha Service provides an easy way to consume Baasic application recaptcha features.

`baasicRecaptchaService` is used in the same way as the `baasicAuthorizationService`.

For more information please visit [recaptchaService](services-recaptchaService) documentation.

### baasicPermissionsRouteService

Baasic Permissions Route Service provides Baasic route templates which can then be expanded to Baasic REST URI's through the [URI Template](../../../uritemplate-js) by providing it with an object that contains URI parameters. `baasiccPermissionsService` uses `baasicPermissionsRouteService` to obtain a part of needed routes while the other part is obtained through HAL. `baasicPermissionsRouteService` by convention uses the same function names as `baasicPermissionsService`.

URI templates can be expanded manually like this:

```javascript
var params = { searchQuery: "<search-phrase>", page: 4, rpp: 3 };
var uri = baasicPermissionsRouteService.getRoles.expand(params);
// uri will yield "/roles/?searchQuery=<search-phrase>&page=4&rpp=3"
```

For more information please visit [permissionsRouteService](services-permissionsRouteService) documentation.