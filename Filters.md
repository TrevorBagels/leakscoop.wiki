Filters can be used to optimize searches. Suppose you have a bunch of collections of leaks that are state-specific. For instance, leaked voter data. If you know that your target lives in, say, California, you don't want to search through all the other state-specific voter databases. This is where filters come in. In a collection, you can use the `Filter` field to add filters. Each filter is a key-value pair, where the key represents an argument or parameter you supplied when running the program, and the value contains the logic for the filtering based on this value.

Example:
```json
"Filter":
	{
		"state": {
			"values": ["OR", "Oregon", null],
			"casesensitive": false,
			"logic": true}
	},
```
This filter makes it so that when we run the program, and `--state` is either not provided, or it is equal to "OR" or "Oregon", then the filter will let the search pass. If we were to set `logic` to `false`, it would have the opposite effect. 

If we were to remove `null` from `values`, then the filter would also block this collection from being queried if we didn't supply the `--state` argument, since not supplying the argument automatically sets the argument to `null` or `None`.

I'll be making filters more advanced in the future. 