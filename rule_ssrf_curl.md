### regex_location
```
curl_setopt\s?\(.*,\s?CURLOPT_URL\s?,(.*)\)
```

### regex_repair
```
curl_setopt\s?\(.*,\s?CURLOPT_PROTOCOLS\s?,(.*)\)
```

### block_repair
```
1
```

### location_test_text
```php
curl_setopt($ch,CURLOPT_URL,$url);
curl_setopt   (  $ch  ,  CURLOPT_URL  ,  $url  );
```

### repair_test_text
```php
curl_setopt($ch,CURLOPT_PROTOCOLS,CURLOPT_HTTP|CURLOPT_HTTPS);
curl_setopt   (  $ch  ,  CURLOPT_PROTOCOLS  ,  CURLOPT_HTTP|CURLOPT_HTTPS  );
```