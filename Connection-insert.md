The connection `isert` method is the follow:
```php
insert(string $table, string $what, string $values)
```
It receives 3 required parameters.  
The **1<sup>st</sup> parameter** is the name of the table where the select is being do.  
The **2<sup>nd</sup> parameter** is the name of the fields that you want to fill.  
The **3<sup>rd</sup> parameter** is the name of the values of the fields that you want to fill.

This method do a MySQL `INSERT`.