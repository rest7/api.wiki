Converting MP3 audio files to WAV in PHP using free API:

```php
<?php
$url = 'http://server.com/sound.mp3';
$data = json_decode(file_get_contents('http://api.rest7.com/v1/sound_convert.php?url=' . $url . '&format=wav'));

if (@$data->success !== 1)
{
    die('Failed');
}
$wave = file_get_contents($data->file);
file_put_contents('sound.wav', $wave);
```