Under the folder, `./collections`, there should be at least one JSON file, where the contents of that file is an array of *collection* objects.

Each collection will have a few basic fields:

 - `DB` - The name of the database that this collection can be found in.
 - `COLL` - The name of the collection containing the data.
 - `Description` - A description of the database, so you can keep track of what it is, where it came from, etc.

There are a few more complex fields, such as `Options`, `Filter`, and `Fields`. Yes, I know, having a field named `Fields` might get confusing. 

The `Fields` field consists of key-value pairs, where the key is the name of a [`fieldtype`](fieldtypes), and the value is either the key in correlation to the database collection or an object with more advanced properties.  

Read more on fields [here](fields)