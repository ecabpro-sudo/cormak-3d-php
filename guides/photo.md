# Turn product photos into a GLB and check the result in PHP

A teapot makes a good test object. From the front you can see the spout, but the handle may merge into the body. Photograph the side as well. Keep the lid, lighting and background consistent. Remove unrelated props from the frame.

## Prepare the input

Install `cormak/3d` with Composer. Use the [PHP image-to-3D example](https://cormak.app/developers/php-ai-3d-generator) with one to four views. To add the second angle, append it before you quote and submit.

```php
$options['images'][] = Client::image(file_get_contents('side.jpg'));
```

Keep files in trusted local storage. For customer uploads, enforce size and dimension limits before decoding. The SDK encodes the image bytes for transport, so reserve extra memory in the worker. Retrieve the finished file from the signed output URL and save it privately as model.glb.

## Catch truncated downloads

An HTTP success alone cannot tell you whether a downloaded file is a model. A GLB 2 header contains the magic bytes, a version and a little-endian file length. Save this check as verify.php and run it in the download directory.

```php
<?php
$file = 'model.glb';
$header = file_get_contents($file, false, null, 0, 12);
if ($header === false || strlen($header) !== 12) {
    throw new RuntimeException('Incomplete header');
}
$fields = unpack('a4magic/Vversion/Vlength', $header);
if ($fields['magic'] !== 'glTF' || $fields['version'] !== 2 ||
    $fields['length'] !== filesize($file)) {
    throw new RuntimeException('Unexpected format or length');
}
echo "Header and file length match", PHP_EOL;
```

A matching header is only a first check. Use the [Khronos validator](https://github.com/KhronosGroup/glTF-Validator) to check the structure and then open the model on a phone.

## Review before publication

Rotate beneath the spout and through the handle. Compare the silhouette with both source views. If orientation or presentation is the problem, try the [browser editor](https://cormak.app/features/ai-3d-generator) before paying for another generation. If geometry is missing, capture the hidden surface and submit a separate revision. Keep verified dimensions in the written product specification.
