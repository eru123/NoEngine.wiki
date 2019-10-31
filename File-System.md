```php
use NoEngine\NoEngine;

//Scanning Directories
NoEngine::_scandir('dir'); //returns an array of files and folders (excluded '.' and '..')
NoEngine::_scandir3('dir'); //returns an array of files and folders and its sub sub directory recursively

//Create diretory
NoEngine::_mkdir('dirname'); //creates directory if not existed, handle error if exists

//Writing files
NoEngine::_fwrite("file.txt","Hello World!\n","w"); //Creates a file, Overrides the file if already exists
NoEngine::_fwrite("file.txt","Hello Another World!\n","a"); //Appends a file

//Deletes a file or diretory
NoEngine::_del('file.txt'); //deletes a file
NoEngine::_del('dirname'); //deletes a directory and its content recursively

//Get Extension of a file
NoEngine::get_ext('file.txt') //returns 'txt'

//Get filename of a file
NoEngine::get_ext('path/to/file.txt'); //returns 'file.txt';

//Get filename of a file without extension
NoEngine::get_ext('path/to/file.txt',NoEngine::get_ext('path/to/file.txt')); //returns 'file';

//File Search
NoEngine::index('txt','dir'); //returns an array of path of all text file in the directory
```