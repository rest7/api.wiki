Encoding JPG images as baseline or progressive and removing metadata in PHP using free API:

```php
<?php
$url = 'http://server.com/image.jpg';
$data = json_decode(file_get_contents('http://api.rest7.com/v1/jpeg_optim.php?url=' . $url . '&encoding=baseline'));
//or:
//$data = json_decode(file_get_contents('http://api.rest7.com/v1/jpeg_optim.php?url=' . $url . '&encoding=progressive'));

if (@$data->success !== 1)
{
    die('Failed');
}
$image = file_get_contents($data->file);
file_put_contents('clean.jpg', $image);
```