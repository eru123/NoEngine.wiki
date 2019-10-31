
Base64
```php
use NoEngine\NoEngine;

/**
* NoEngine::se(text,level);
* NoEngine::sd(text,level);
* 
* text - plain text/encrypted text
* level - non zero integer, any positive integer, default value is 1, this will be used in decrypting
**/

$text = 'Plain text';
$level = 5; //Optional, Default value is 1

//Encryting
$encrypt = NoEngine::se($text,$level); //returns "Vm14V2EwNUhSa2hTYkdoUFVqSlNjbFZxUmxwTlJuQkdVbFJzVVZWVU1Eaz0="

//Decrypting
$decrypt = NoEngine::sd($encrypt,$level); //returns "Plain text"

```
Binary
```php

use NoEngine\BloCrypt;

$key = 'private key';
$text = 'plain text';

//Encrypt
$encrypt = BloCrypt::A($text,$key); //returns a string in binary format

//Decrypt
$decrypt = BloCrypt::A($encrypt,$key); //returns a 'plain text' string
```
NoEngine Encryption
```php
use NoEngine\BloCrypt;

$key = 'private key';
$text = 'Plain text';

//Encrypt
$encrypted = BloCrypt::E($text,$key); //returns "IB4IHw9UEUUTEQ=="

//Decrypt
$decrypt = BloCrypt::D($encrypted,$key); //returns "Plain text"
```
Password Hashing
```php
use NoEngine\NoEngine;

//Encrypt Password
$key = "private key";
$password = "Your Password";

$encrypted = NoEngine::pass('password',$key); //returns encrypted password
//NOTE: key parameter is optional

```
