To run Leakscoop, simply use `python3 -m dev` followed by some arguments.

Leakscoop automatically detects what kind of lookup you're doing based on the arguments you provide. It currently supports name lookups, phone number lookups, address lookups, plate/VRN lookups, and email lookups. More coming very soon.


For a name lookup, provide the following arguments. (You don't need to provide each argument, but at least two would be ideal):

`--firstname`, `--lastname`, `--middlename`

Example:

```python3 -m dev --firstname john --lastname doe```

For a phone lookup, provide the phone number in the `+xx xxx-xxx-xxxx` format. The argument for this is `--phone`. (just enter the phone number surrounded by quotes to avoid the spaces causing problems)

For a plate lookup, provide the plate number with the `--VRN` argument.

For an address lookup, just provide the address, surrounded by quotes. Zipcode, country, state/province, are not needed, but I would recommend them as they usually speed up searches, depending on how you've structured things. An address parser will automatically parse the details to intelligently format the address for each query.

For an email lookup, just provide the email with the `--email` argument.



## Other arguments
You can provide a `--limit` to set the number of results per query that are returned. (default is `2`)

