# Configuration and Basic Usage

## Setting Up Your TikTok Developer Account

To use this package, you'll need to obtain TikTok Client Key and Client Secret credentials by setting up a TikTok developer account.

### Step 1: Create Your Developer Account
Visit the [TikTok for Developers](https://developers.tiktok.com/) portal and create a new account.

### Step 2: Create a New App
Navigate to your dashboard and create a new application.

### Step 3: Enable Sandbox Mode (Recommended for Development)
Switch to sandbox mode in your app settings (located in the top left corner). This provides a safe testing environment during development.

### Step 4: Retrieve Your Credentials
In the **App Details** section of your app dashboard, you'll find your Client Key and Client Secret.

![TikTok App Dashboard](https://github.com/Komptip/php-tiktok-sdk/blob/main/wiki-media/tiktok-app-dashboard.png?raw=true)

### Step 5: Configure Redirect URLs
In the **Products** section, add your valid redirect URLs. These are the endpoints where TikTok will redirect users after authorization. You can add multiple URLs, but only registered URLs will be accepted by TikTok's API.

![TikTok App Dashboard Products](https://github.com/Komptip/php-tiktok-sdk/blob/main/wiki-media/tiktok-app-dashboard-products.png?raw=true)

### Step 6: Enable Authorization Scopes
Configure the **Authorization scopes** in the Scopes section to define what permissions your app will request from users. Learn more about available scopes in the [TikTok API documentation](https://developers.tiktok.com/doc/tiktok-api-v1-user-info).

![TikTok App Dashboard Scopes](https://github.com/Komptip/php-tiktok-sdk/blob/main/wiki-media/tiktok-app-dashboard-scopes.png?raw=true)

### Step 7: Add Test Users (Sandbox Mode Only)
When using sandbox mode, add test users in the **Sandbox settings** section. Only these users will be able to authorize your app while in sandbox mode.

![TikTok App Dashboard Users](https://github.com/Komptip/php-tiktok-sdk/blob/main/wiki-media/tiktok-app-dashboard-users.png?raw=true)

## Using the Package

### Basic Initialization

After installing the package, create an instance of the `PhpTiktokSdk` class:

```php
use Komptip\PhpTiktokSdk\PhpTiktokSdk;

$clientKey = 'your-client-key';
$clientSecret = 'your-client-secret';

$service = new PhpTiktokSdk(
    clientKey: $clientKey, 
    clientSecret: $clientSecret
);
```

### Configuring Redirect URI

Some methods require a redirect URI (such as `createAuthUrl` or `getAccessToken`). You can configure this in several ways:

**Option 1: Set in constructor**
```php
$service = new PhpTiktokSdk(
    clientKey: $clientKey, 
    clientSecret: $clientSecret, 
    redirectUri: 'https://example.com/callback'
);
```

**Option 2: Set using method**
```php
$service = new PhpTiktokSdk(
    clientKey: $clientKey, 
    clientSecret: $clientSecret
);
$service->setRedirectUri('https://example.com/callback');
```

**Option 3: Pass directly to method**
```php
$service->createAuthUrl(
    scopes: [AuthorizationScope::UserInfoBasic], 
    csrfState: 'csrf_state', 
    redirectUri: 'https://example.com/callback'
);
```

### Using custom HTTP client

If you want to use a custom HTTP client, you can extend the `PhpTiktokSdk` class and override the `createHttpClient`, `makeGetRequest` and `makePostRequest` methods. All HTTP-related logic is encapsulated in these methods. Example of custom HTTP client can be found in [`src/MockablePhpTiktokSdk.php`](https://github.com/Komptip/php-tiktok-sdk/blob/main/src/MockablePhpTiktokSdk.php).