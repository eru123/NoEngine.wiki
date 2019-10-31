
```php
use NoEngine\FrecBase;

$db->new FrecBase;

//Default Account
//Username: root
//Password: root

//Create Account
$db->add_user('username','password'); //returns true if account is created

//Login Account
$db->con('username','password'); //returns true if username and password is correct

//NOTE: By Default Root Account is Automatically Login.

//Create database
$db->create('db','yourdatabase') // returns true if created

//Selecting Database
$db->db('yourdatabase'); 

//Delete Database
$db->delete('db'); //deletes the selected database

//Create Table
$db->create('tb','yourtable','column_1,column_2','primary_key','foreign_key_1,foreign_key_2'); //returns true if created

//Create Table without Foreign Keys
$db->create('tb','yourtable','column_1,column_2','primary_key'); //returns true if created

//NOTE: Columns and Foreign Keys Must be seperated by Comma ","

//select Table
$db->tb('yourtable');


//Rename Table
$db->update('tb','newtablename'); //rename the selected table returns true if new table name is not already exists
//NOTE: After renaming the selected table it will automatically selected

//Delete Table
$db->delete('tb'); //deletes the selected table

//NOTE: In naming Database,Tables,Columns,Foreign Keys and Primary Keys Must be a Word case, Only AlphaNumeric Characters is Allowed, No Spacing,tabs or new lines

//Updating Column
$db->update('col','newCol1,newCol2,newCol3,newCol4'); //updates columns of selected table

//Create Rows
$db->create('data',['col1'=>'data here','col2'=>'data here']); //returns true if created

//Read All Rows
$db->read('row'); //returns an array of all rows
/**
* array(
*    [1] => array(
*      [id] => 1
*      [col1] = "data here"
*      [col2] = "data here"
*   )
*    [2] => array(
*      [id] => 2
*      [col1] = "data here"
*      [col2] = "data here"
*    )
*  )
**/

//Read Specific row
$db->read('row','where',['id'=>1]); //returns an array of row with an id of 1
/**
*  array(
*    [id] => 1
*    [col1] = "data here"
*    [col2] = "data here"
*  )
**/

//Delete Row
$db->delete('data',['id'=>1]); //deletes a row with an id of 1

//Delete Entire Row
$db->delete('row'); //deletes all rows in selected table

//Database Disk Size
$db->size(); //returns the current disk size of the database

//Optimize Database
$db->optimize(); //optimize database, decrease disk size. 

//NOTE: Optimize() must run periodically not regularly because it may cause slowdown your application

//Destroy Database
$db->destroy(); //Deletes the entire database including users account
```