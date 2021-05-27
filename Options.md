### Basic text transformation

 - `upper` - Sets the field value to uppercase.
 - `lower` - Sets the field value to lowercase.
 - `title` - Sets the field value to titlecase.
 - `space_to_underscore` - Turns spaces into underscores.
 - `exclude_symbols` - Gets rid of symbols from the field.
 - `remove_spaces` - Completely removes spaces.

### Advanced text transformation

 - `formatstr` - Can be used to format a string with variables. Typically used for things like addresses. Example with an address: `{"key": "ADDRESS", "formatstr": "{buildingnumber} {streetdirection} {streetname} {streettypelong} {city} {state} {zipcode}"}`
 - `formatphone` - Used to format a phone number. Every `x` will be replaced with a digit from the phone number. If you wanted the phone number to look like `0001112313`, you'd use `"formatphone": "xxxxxxxxxx"`. If you wanted it to look more like `(000) 111-2313`, you'd use `"formatphone": "(xxx) xxx-xxxx"`

