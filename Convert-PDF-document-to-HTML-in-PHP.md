Converting PDF to HTML in PHP using free API:

```php
<?php
$url = 'http://server.com/document.pdf';
$data = json_decode(file_get_contents('http://api.rest7.com/v1/pdf_to_html.php?url=' . $url));

if (@$data->success !== 1)
{
    die('Failed');
}
$doc = file_get_contents($data->file);
file_put_contents('rendered_html.htm', $doc);
```