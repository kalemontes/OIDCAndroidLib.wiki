## Import the OIDCAndroidLib module to your proyect

> TODO

## Configure your OP endpoints and your OpenID client
> Note : When using the lib consider it as read only. Once it's stable i wish to deploy it as a aar library.

This configuration can be done on your app module so avoid modifying the default configuration files located in [res/values/oidc_endpoints.xml](https://github.com/kalemontes/OIDCAndroidLib/blob/master/oidclib/src/main/res/values/oidc_endpoints.xml),  [res/values/oidc_clientconfig.xml](https://github.com/kalemontes/OIDCAndroidLib/blob/master/oidclib/src/main/res/values/oidc_clientconf.xml). Instead copy thoses files to your app module values directory and modify them as needed.

## Customize the AccountAuthenticator

<img src="https://github.com/kalemontes/OIDCAndroidLib/wiki/images/UsingLib1.PNG" alt="OIDC AccountAuthenticator"/>

You should provide your own account type identifier. Copy the [res/values/identifiers.xml](https://github.com/kalemontes/OIDCAndroidLib/blob/master/oidclib/src/main/res/values/identifiers.xml) to your app module values directory and modify the `account_authenticator_type`string value. Usually this identifier is a unique name to identify your account type. I encourage you to use your app package name as part of this identifier, for instance `<string name="account_authenticator_type">com.my_company.my_app_package.account</string>`.

You can also provide the label that will be display when user access to the accounts settings. Change the value of `account_authenticator_label` string, for instance `<string name="account_authenticator_label">My Android App</string>`.

Finally you can also change the logo that will be display when user access to the account settings be providing the following drawables : [res/drawable*/ic_account_authenticator.png](https://github.com/kalemontes/OIDCAndroidLib/blob/master/oidclib/src/main/res/drawable-mdpi/ic_account_authenticator.png) and [res/drawable*/ic_small_account_authenticator.png](https://github.com/kalemontes/OIDCAndroidLib/blob/master/oidclib/src/main/res/drawable-mdpi/ic_small_account_authenticator.png) in your app module.

> Note : If the ressources mention above are not provided, the default values will be used.

