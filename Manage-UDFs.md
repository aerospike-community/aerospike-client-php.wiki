# Manage UDFs

Use the following Aerospike PHP client APIs to manage User-Defined Functions (UDFs) on the server:

- [register()](https://github.com/aerospike/aerospike-client-php/blob/master/doc/phpdoc/aerospike.php#L2972)
- [deregister()](https://github.com/aerospike/aerospike-client-php/blob/master/doc/phpdoc/aerospike.php#L2992)
- [listRegistered()](https://github.com/aerospike/aerospike-client-php/blob/master/doc/phpdoc/aerospike.php#L3038)
- [getRegistered()](https://github.com/aerospike/aerospike-client-php/blob/master/doc/phpdoc/aerospike.php#L3085)

```php
$status = $db->register('/path/to/my_udf.lua', 'my_udf');
if ($status == Aerospike::OK) {
    echo "UDF module at $path is registered as my_udf on the Aerospike DB.\n";
    $status = $db->listRegistered($modules);
    if ($status == Aerospike::OK) {
        var_dump($modules);
    }
} else {
    echo "Error[{$db->errorno()}]: ".$db->error();
}
```
