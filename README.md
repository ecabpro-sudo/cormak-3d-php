# Cormak AI 3D Model Generator for PHP

Give shoppers a better look at a new product before investing in a large catalog. This official PHP 3D Generation API client turns a description or product photos into a GLB file. Use a background worker for catalog imports and the [3D studio](https://app.cormak.app/3d) for hands-on review.

[Compare a text-based model with the photo workflow below](https://cormak-group.gitlab.io/3d/) in the Cormak API field guide.

## Image to 3D from a product photo

Run `composer require cormak/3d` with PHP 8.2+ and cURL.
[Create your account](https://app.cormak.app/?lang=en), verify your email and [issue a developer key](https://app.cormak.app/api) on Pro, Business or Elite. Store it as CORMAK_API_KEY on the server. Place a clear picture of a single object in teapot.jpg.

```php
<?php
require 'vendor/autoload.php';
use Cormak\ThreeD\Client;

$client = new Client(getenv('CORMAK_API_KEY'));
$options = [
    'quality' => 'basic', 'input_mode' => 'photo',
    'images' => [Client::image(file_get_contents('teapot.jpg'))],
];
$price = $client->quote($options);
$id = Client::requestId();
echo "Request $id\n";
$job = $client->submit($options, 25, $id);
echo $job['id'], PHP_EOL;
$glb = $client->wait($job['id'])['url'];
```

## FAQ

### Can I use a Free Online 3D Editor after generation?

Yes. Open the [built-in Cormak 3D editor](https://cormak.app/features/ai-3d-generator) to adjust and export a model directly in your browser. Editing is free. AI generation uses credits. Check the handle and spout from multiple angles before publishing.

### Why choose Cormak as a Meshy alternative?

For a small shop, the advantage is a shorter path from an asset to a sales page. [Cormak](https://cormak.app/) combines website creation, browser editing and a [video generator](https://app.cormak.app/video) for launch clips. Cormak can itself use Meshy for generation. The basic quote on December 19, 2026 returned meshy-7.1 at 25 AI credits. The SDK passes the quoted price to the server as expected_max_credits.

### How many views do I need?

One to four JPEG, PNG or WebP images. Add a side view to the images array to show details hidden from the front. For a concept without photos, replace the options with `['input_mode'=>'prompt', 'prompt'=>'A blue ceramic teapot with a bamboo handle', 'quality'=>'basic']`.

## Running jobs safely

- Check `$client->account()` for ai_credits, limits and ai_consent_required. Complete consent in [Settings](https://app.cormak.app/settings) if prompted. See [API documentation](https://cormak.app/api/docs) and `$client->models()` for current options.
- Only submit starts a paid job. Persist the request UUID before sending. Retry an ambiguous submission with identical options and the same UUID. Save the returned job ID separately.
- Call `$client->status($job['id'])` for a single check. A running job can continue after wait times out (default 900 seconds). For unknown status, check again before starting another job. Download the signed URL privately before expiry. A fresh status request retrieves current output.
- Catch RuntimeException for transport, polling and API errors. Inspect getCode() for HTTP status (401 check key, 402 check balance, 429 back off). Local validation may throw InvalidArgumentException or JsonException. Keep keys and signed URLs out of logs.
- Run `composer install` and `composer test` in a checkout for offline tests. MIT license.

## Official Cormak SDKs

Use a server-side SDK to track generation jobs from your application. Choose the client for your runtime and keep the request ID with your queue record.

| Task | PHP | Python |
| --- | --- | --- |
| Video | [PHP guide](https://cormak.app/developers/php-ai-video-generator) · [Source](https://github.com/ecabpro-sudo/cormak-video-php) · [Composer](https://packagist.org/packages/cormak/video) | [Python SDK](https://github.com/ecabpro-sudo/cormak-video) |
| 3D | [PHP guide](https://cormak.app/developers/php-ai-3d-generator) · [Source](https://github.com/ecabpro-sudo/cormak-3d-php) · [Composer](https://packagist.org/packages/cormak/3d) | [Python SDK](https://github.com/ecabpro-sudo/cormak-3d) |

## Practical guides

- [Add a review queue for generated 3D products in Laravel](guides/laravel.md)
- [Turn product photos into a GLB and check the result in PHP](guides/photo.md)
