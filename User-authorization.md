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

#### Getting user information

For getting user information you can use `getUserInfo` method. It accepts two parameters: `accessToken` and `fields`. `fields` is an array of `UserField` enum values. You can pass all available fields using `UserField::cases()` method, or specify only the fields you need.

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
        UserField::OpenID,
        UserField::DisplayName,
        UserField::AvatarURL
    ]
);
```

#### Getting user videos

TikTok supports two endpoints for getting user videos: `/v2/video/list/` and `/v2/video/query/`

[`/v2/video/list`](https://developers.tiktok.com/doc/tiktok-api-v2-video-list?enter_method=left_navigation) is represented by `getUserVideos` method. It has 4 arguments:
- `accessToken`, 
- `fields` which is an array of `VideoField` enum values, similar to `UserField` in `getUserInfo` method
- `maxCount` which is the maximum number of videos to return per request. Min value is 1, max value is 20. (Optional, default is 10)
- `cursor` which is used for pagination. If you want to get the next page of results, you need to pass the `cursor` value from the previous response to this argument. If you want to get the first page, you can omit this argument or pass `null` to it. (Optional)

```php
use Komptip\PhpTiktokSdk\VideoField;

$basicVideos = $service->getUserVideos(
    accessToken: $accessToken, 
    fields: [
        VideoField::ID,
        VideoField::Title,
        VideoField::LikeCount
    ]
);
```


#### Querying user videos

[`/v2/video/query`](https://developers.tiktok.com/doc/tiktok-api-v2-video-query?enter_method=left_navigation) is represented by `queryUserVideos` method. It has 3 arguments:
- `accessToken`, 
- `fields` which is an array of `VideoField` enum values
- `videoIds` which is an array of video IDs to query

```php
use Komptip\PhpTiktokSdk\VideoField;

$basicVideos = $service->queryUserVideos(
    accessToken: $accessToken, 
    fields: [
        VideoField::ID,
        VideoField::Title,
        VideoField::LikeCount
    ],
    videoIds: ['7077642457847991554', '7080217258529737986']
);
```

## Important Notes

**Scope Permissions**: You can only request user fields that correspond to the scopes you were granted during authorization. For example:
- To access `follower_count`, you need the `user.info.stats` scope
- To access profile information, you need the `user.info.profile` scope

**Available Resources**:
- [Complete list of authorization scopes](https://developers.tiktok.com/doc/tiktok-api-v1-user-info)
- [All available user fields](https://github.com/Komptip/php-tiktok-sdk/blob/main/src/UserField.php)
- [All available video fields](https://github.com/Komptip/php-tiktok-sdk/blob/main/src/VideoField.php)