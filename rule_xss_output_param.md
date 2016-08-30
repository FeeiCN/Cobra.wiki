### regex_location
```
(echo|print|print_r|exit|die|printf|vprintf).[^?>]*?\s*(\$_(?:POST|GET|REQUEST)\[.*?\]|SERVER\[.?(?:REQUEST_URI|QUERY_STRING))
```

### regex_repair
```
```

### block_repair
```
```

### location_test_text
```php
echo $_GET['test'];
---
print_r($_GET['test']);
---
echo $_REQUEST['test'];
---
print true ? $_GET['a'] : $_GET['b'];
```