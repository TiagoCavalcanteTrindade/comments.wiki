The method `prevent` is the follow:
```php
prevent($value) : string
```
This method receives 1 parameter that is the text that you want to prevent (SQL injection) for the `ìnsert` method.

This method do a `mysqli_escape_string()`.