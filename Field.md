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



