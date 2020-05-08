The connection `count` method is the follow:
```php
count(string $from, string $what = '*', string $where = null)
```
It receives 2 required parameters and 1 optional parameter.  
The **1<sup>st</sup> parameter** (required) is the name of the table where the select is being do.  
The **2<sup>nd</sup> parameter** (required) is the name of the fields that you want to count.  
The **3<sup>rd</sup> parameter** is the text that follow the WHERE of MySQL.

This method do a MySQL `SELECT COUNT()`.