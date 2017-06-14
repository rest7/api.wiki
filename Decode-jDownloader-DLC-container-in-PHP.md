Extracting links from jDownloader DLC file in PHP using free API:

```php
<?php
$url = 'http://server.com/container.dlc';
$data = json_decode(file_get_contents('http://api.rest7.com/v1/jdownloader_dlc_decode.php?url=' . $url));

if (@$data->success !== 1)
{
    die('Failed');
}
echo '<pre>';
print_r($data->links);
```