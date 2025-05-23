# Configuration and basic usage

### Getting TikTok Client Key and Client Secret and configuring TikTok developer account

For properly using this package you need to get TikTok Client Key and Client Secret. For that you will need follow this few simple steps:

1. Create a TikTok for Developers account. You can do that [here](https://developers.tiktok.com/).
2. Go to a dashboard and create a new app.
3. For development purposes we recommend to switch to sandbox mode. You can do that in the app settings in top left corner.
4. In **App Details** section of your app you will find your Client Key and Client Secret.

![](https://github.com/Komptip/php-tiktok-sdk/blob/main/wiki-media/tiktok-app-dashboard.png?raw=true)

5. In **Products** section of your app dashboard you also will need to add valid Redirect URL. This is the URL where TikTok will redirect user after they authorize your app. You can add multiple redirect URLs. You will not be able to use redirect URLs that are not added in this section.

![](https://github.com/Komptip/php-tiktok-sdk/blob/main/wiki-media/tiktok-app-dashboard-products.png?raw=true)

6. You also should enabled **Authorization scopes** in Scopes section of your app dashboard. Scopes are permissions that your app will request from user. You can read more about scopes [here](https://developers.tiktok.com/doc/tiktok-api-v1-user-info).

![](https://github.com/Komptip/php-tiktok-sdk/blob/main/wiki-media/tiktok-app-dashboard-scopes.png?raw=true)

7. Last but not least is that while using sandbox mode you will need to add test users in **Sandbox settings** section of your app dashboard. No any real users will be able to authorize your app while you are in sandbox mode except users that you added in sandbox settings.

![](https://github.com/Komptip/php-tiktok-sdk/blob/main/wiki-media/tiktok-app-dashboard-users.png?raw=true)

### Using the package

After installing the package you can instantiate the `PhpTiktokSdk` class and use it to interact with the TikTok API.

```php
use Komptip\PhpTiktokSdk\PhpTiktokSdk;

$clientKey = 'your-client-key';
$clientSecret = 'your-client-secret';

$service = new PhpTiktokSdk(clientKey: $clientKey, clientSecret: $clientSecret);
```

### Configuring redirect URI

For some of methods you will need a redirect URI (Such as `createAuthUrl` or `getAccessToken` for example). You can pass it directly to the method or set it in the constructor.

```php
$service = new PhpTiktokSdk(clientKey: $clientKey, clientSecret: $clientSecret, redirectUri: 'https://example.com/callback');
```

or 

```php
$service = new PhpTiktokSdk(clientKey: $clientKey, clientSecret: $clientSecret);
$service->setRedirectUri('https://example.com/callback');
```

Otherwise you will need to pass it directly to the method.

```php
$service->createAuthUrl(scopes: [AuthorizationScope::UserInfoBasic], csrfState: 'csrf_state', redirectUri: 'https://example.com/callback');
```