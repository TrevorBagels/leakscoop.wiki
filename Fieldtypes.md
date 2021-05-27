
When doing a `NAME` lookup, the following fields are considered:
 - firstname - The person's first name.
 - middlename - The person's middle name.
 - lastname - The person's last name.

When doing an `ADDRESS` lookup, the following fields are considered:
 - streetdirection - The direction of the street. (NE, NW, SE, SW, etc)
 - streetdirectionlong - The non-abbreviated version of the street direction. (NORTHEAST, NORTHWEST, etc)
 - streetname - The name of the street.
 - buildingnumber - The house/building number for the address.
 - zipcode - The zipcode.
 - city - The city.
 - state - The state. (abbreviated)
 - statelong - the non-abbreviated version of the state.
 - address - The full address for the location.

When doing an `EMAIL` lookup, the following fields are considered:
 - email - the email of this user.

When doing a `PHONE` lookup, the following fields are considered:
 - phone - the phone number. Note: When providing this from the command line utility, make sure to include the area code, in the format `+xx xxx-xxx-xxxx`.

When doing a `VRN`/`PLATE` lookup, the following field is considered:
 - vrn - the vehicle registration number for a vehicle.

More details can be found in the `notes.md` file. I wrote this file in a text editor, not intending to actually be used with markdown, so it's best if viewed from a text editor.


