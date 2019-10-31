
```php
use NoEngine\RChive;

//Archive file and directory

//assuming you have a file named 'file.txt'
//'file.txt' can be a file or a directory
RChive::C('file.txt'); //creates an archive file in current directory named file.txt.ne
RChive::C('file.txt','archives/'); //creates an archive file in the archives directory named file.txt.ne



//Unarchive file and directory

//unarchiving the archive file
//*.ne is NoEngine Archive File Extension
RChive::D('archives/file.txt.ne') // unarchive file in current directory
RChive::D('archives/file.txt.ne','text files') // unarchive file in 'text files' directory

```