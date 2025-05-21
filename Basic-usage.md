# Basic usage

After installing the package you can instantiate the `PhpTiktokSdk` class and use it to interact with the TikTok API.

```php
use Komptip\PhpTiktokSdk\PhpTiktokSdk;

$clientKey = 'your-client-key';
$clientSecret = 'your-client-secret';

$service = new PhpTiktokSdk(clientKey: $clientKey, clientSecret: $clientSecret);
```