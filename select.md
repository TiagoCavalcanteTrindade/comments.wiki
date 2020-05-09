The connection `select` method is the follow:
```php
select(string $from, string $what = '*', string $where = null)
```
It receives 1 required parameter and 2 optional parameters.  
The **1<sup>st</sup> parameter** (required) is the name of the table where the select is being do.  
The **2<sup>nd</sup> parameter** is the name of the fields that you want to get.  
The **3<sup>rd</sup> parameter** is the text that follow the `WHERE` of MySQL.

This method do a MySQLi `SELECT`.