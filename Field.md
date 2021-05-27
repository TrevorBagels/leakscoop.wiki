For every collection, you'll have to specify fields under the `Fields` field. An example:

```json
"firstname": "FIRST_NAME",
"lastname": "LAST_NAME",
"phone": {"key": "MOBILE_NUMBER", "formatphone": "(xxx) xxx-xxxx"},
```

As you can see, these fields can either be strings, or they can be objects. If only a string is provided, the field will automatically convert from
```json
"fieldtype": "fieldKey"
```
to
```json
"fieldtype": {"key": "fieldKey"}
```

additional formatting options specified in the collections `Options` field will also be applied. For instance, 

```json
{
	"DB": "Leaks",
	"COLL": "ExampleCollection",
	"Description": "This is an example",
	"Options":
	{
		"upper": true,
		"space_to_underscore": true
	},
	"Fields":
	{
		"firstname": "fname",
		"lastname": "lname",
		"phone": {"key": "mobile", "formatphone": "(xxx) xxx-xxxx"}
	}
}
```
would convert itself to

```json
{
	"DB": "Leaks",
	"COLL": "ExampleCollection",
	"Description": "This is an example",
	"Options":
	{
		"upper": true,
		"space_to_underscore": true
	},
	"Fields":
	{
		"firstname": {"key": "fname", "upper": true, "space_to_underscore": true},
		"lastname": {"key": "lname", "upper": true, "space_to_underscore": true},
		"phone": {"key": "mobile", "formatphone": "(xxx) xxx-xxxx", "upper": true, "space_to_underscore": true}
	}
}
```
This will cause the query for *this* particular collection to convert any spaces to underscores, and to set everything to uppercase. So if we we're doing a query with something like
```--firstname "Some John" --lastname "Doe"```
the query would become
```
{fname: "SOME_JOHN", lname: "DOE"}
```

Notice how "Some John" changed to "SOME_JOHN", because we set `upper` and `space_to_underscore` to `true`. 


There are additional filters that let you customize how fields are formatted. More on that [here](/Options)