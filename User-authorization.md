# User Authorization

User authorization with TikTok follows the standard OAuth 2.0 flow. If you've implemented OAuth before, this process will be familiar. If not, don't worry—it's straightforward to implement.

![OAuth Flow Diagram](https://github.com/Komptip/php-tiktok-sdk/blob/main/wiki-media/auth-flow-schema.png?raw=true)

## Authorization Flow Overview

The authorization process consists of eight steps:

1. **User initiates login** - User clicks "Login with TikTok" in your app
2. **Generate authorization URL** - Your app creates a TikTok authorization URL
3. **User authorizes** - User is redirected to TikTok to log in and grant permissions
4. **Authorization code returned** - TikTok redirects back with an authorization code
5. **Request access token** - Your app exchanges the code for an access token
6. **Access token received** - TikTok returns the access token
7. **Make API requests** - Use the token to request user data from TikTok's API
8. **Receive user data** - TikTok returns the requested information

## Implementation Guide

### Step 1: Generate Authorization URL

When a user clicks "Login with TikTok", generate an authorization URL with three required components:

- **Scopes**: Permissions you're requesting from the user
- **Redirect URI**: Where TikTok should send the user after authorization
- **CSRF State**: A random string to verify the request authenticity

```php
use Komptip\PhpTiktokSdk\PhpTiktokSdk;
use Komptip\PhpTiktokSdk\AuthorizationScope;

$clientKey = 'your-client-key';
$clientSecret = 'your-client-secret';

$service = new PhpTiktokSdk(
    clientKey: $clientKey, 
    clientSecret: $clientSecret
);

// Define the permissions you need
$scopes = [
    AuthorizationScope::UserInfoBasic,
    AuthorizationScope::UserInfoProfile,
    AuthorizationScope::UserInfoStats,
];

$redirectUri = 'https://your-app.com/tiktok-redirect';

// Generate a cryptographically secure random state
// Store this in your session or database for later verification
$csrfState = $service->createCsrfState();

$authUrl = $service->createAuthUrl(
    scopes: $scopes, 
    csrfState: $csrfState, 
    redirectUri: $redirectUri
);

// Redirect the user to this URL
```

> **Security Note**: The CSRF state is visible to end users in the URL. Never store sensitive data like access tokens or user IDs in the state parameter.

### Step 2: Handle the Authorization Response

After the user authorizes your app, TikTok redirects them back to your specified redirect URI with the authorization code and state as URL parameters.

```php
// Retrieve the stored CSRF state from your session or database
$storedCsrfState = $_SESSION['tiktok_csrf_state']; // Example using sessions

// Verify the CSRF state to prevent attacks
if ($_GET['state'] !== $storedCsrfState) {
    throw new Exception('Invalid CSRF state - possible security breach');
}

// Extract the authorization code
$authorizationCode = $_GET['code'];
```

### Step 3: Exchange Code for Access Token

Use the authorization code to request an access token from TikTok:

```php
$tokenResponse = $service->getAccessToken(authorizationCode: $authorizationCode);
$accessToken = $tokenResponse['access_token'];

```

### Step 4: Make API Requests

With the access token, you can now make requests to TikTok's API on behalf of the user:

```php
use Komptip\PhpTiktokSdk\UserField;

// Request user information with all available fields
$userInfo = $service->getUserInfo(
    accessToken: $accessToken, 
    fields: UserField::cases()
);

// Or request specific fields only
$basicInfo = $service->getUserInfo(
    accessToken: $accessToken, 
    fields: [
        UserField::OPEN_ID,
        UserField::DISPLAY_NAME,
        UserField::AVATAR_URL
    ]
);
```

## Important Notes

**Scope Permissions**: You can only request user fields that correspond to the scopes you were granted during authorization. For example:
- To access `follower_count`, you need the `user.info.stats` scope
- To access profile information, you need the `user.info.profile` scope

**Available Resources**:
- [[Complete list of authorization scopes](https://developers.tiktok.com/doc/tiktok-api-v1-user-info)](https://developers.tiktok.com/doc/tiktok-api-v1-user-info)
- [[All available user fields](https://github.com/Komptip/php-tiktok-sdk/blob/main/src/UserField.php)](https://github.com/Komptip/php-tiktok-sdk/blob/main/src/UserField.php)

**Security Best Practices**:
- Always verify the CSRF state to prevent cross-site request forgery attacks
- Store access tokens securely and never expose them in client-side code
- Handle token expiration and refresh tokens appropriately for long-term access