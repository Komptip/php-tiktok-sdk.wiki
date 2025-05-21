# User Authorization

User authorization using TikTok is actually very simple. If you ever did a OAuth flow you are already familiar with the process. If you didn't, don't worry. It's really simple.
![](https://github.com/Komptip/php-tiktok-sdk/blob/main/wiki-media/auth-flow-schema.png?raw=true)

**Here is short breakdown of the process:**
1. User goes to your app (For example clicks "Login with TikTok" button)
2. Your app generates authorization URL and returns it to the user
3. User browser is redirected to TikTok, where he/she logs in and authorizes your app
4. TikTok will redirect user back to your app with authorization code as GET parameter
5. With this authorization code you can request access token from TikTok for this user
6. TikTok will return access token to you
7. You can now use access token to make requests to TikTok API on behalf of this user (For example get user name, bio, followers count, etc.)
8. TikTok gives you back data you requested

## Lets break it down step by step

#### Step 1. Generate authorization URL
After user clicks "Login with TikTok" button, you need to generate authorization URL (2nd step on image above).

For proper authorization URL you need to specify three things: scopes, redirect URI and CSRF state. Scopes are permissions you want to request from user. Full list of scopes can be found [here](https://developers.tiktok.com/doc/tiktok-api-v1-user-info).

CSRF state is random string you generate and use to verify that request is coming from your app. You will need to store this state somewhere (For example in session) to verify it later.

```php
use Komptip\PhpTiktokSdk\PhpTiktokSdk;
use Komptip\PhpTiktokSdk\AuthorizationScope;

$clientKey = 'your-client-key';
$clientSecret = 'your-client-secret';

$service = new PhpTiktokSdk(clientKey: $clientKey, clientSecret: $clientSecret);

$scopes = [
    AuthorizationScope::UserInfoBasic,
    AuthorizationScope::UserInfoProfile,
    AuthorizationScope::UserInfoStats,
];

$redirectUri = 'https://your-app.com/tiktok-redirect';

// Cryptographically secure random string, 
// You should store this state somewhere (For example in session or database) to verify it later
$csrfState = $service->createCsrfState();

$authUrl = $service->createAuthUrl(scopes: $scopes, csrfState: $csrfState, redirectUri: $redirectUri);

// Return this URL to the user
```

##### CSRF state is EXPOSED to end user! Dont use it to store sensitive data like access tokens or user IDs!

#### Step 2. Receive authorization code

After user authorizes your app, TikTok will redirect user back to your app with authorization code as GET parameter. You need to verify that request is coming from TikTok and that CSRF state is correct.

```php
$storedCsrfState = // Get stored CSRF state from session or database

if ($_GET['state'] !== $storedCsrfState) {
    die('Invalid CSRF state');
}

$authorizationCode = $_GET['code'];
```

#### Step 3. Get access token

Now when you have authorization code, you can request access token from TikTok for this user.

```php
$accessToken = $service->getAccessToken(authorizationCode: $authorizationCode)['access_token'];
```

#### Step 4. Use access token to make requests to TikTok API

Now when you have access token, you can use it to make requests to TikTok API on behalf of this user.

```php
use Komptip\PhpTiktokSdk\UserField;

$userInfo = $service->getUserInfo(authorizationCode: $accessToken, fields: UserField::cases());
```

**UserField** in example above is enum that contains all available fields you can request from TikTok. You can find full list of fields [here](https://github.com/Komptip/php-tiktok-sdk/blob/main/src/UserField.php). Remember that you can only request fields that you have permission to. For example if you didn't request `user.info.stats` scope, you won't be able to request `follower_count` field.
You can find full list of scopes [here](https://developers.tiktok.com/doc/tiktok-api-v1-user-info).