### The need for updating the protocol

Protocol Buffers has full compatibility on both Forward and Backward changes.
 * Forward changes: write data with new .proto => read data with old .proto
 * Backward changes : write data with old .proto => read data with new .proto

### Rules for Data Evolution

1. Do not change the existing fields’ tags
2. We can add new fields and the old code will just ignore them
3. If the old/new code reads some unknown data, the defaults will take place
4. Fields can be removed and we should do one of the following:
	a. The tag number cannot be used again => make the tag reserved (and the attribute name must be reserved too).
	b. Rename the field adding the prefix ‘OBSOLETE_’
5. Data types changes can be complicated, check out the docs. (The teacher recommends not to do this, and just create a new field).

### Adding Fields

NEW message in OLD code => will be ignored
OLD message in NEW code => new code expects to find a first_name, but there isn’t, so the new code will use the first_name with a default value

### Renaming Fields

Here, nothing happens, as long as we don’t change the tag number.

### Removing Fields

NEW message in OLD code => the old code won’t find the first_name field anymore, so it will use it with the default value.
OLD message in NEW code => the new code does not use the first_name value, so it will just ignore it.

We should always reserve the tag and the name of the deleted field:

```
message MyMessage {
  reserved 2;
  reserved "first_name";
  int32 id = 1;
}
```
This way, we can prevent the tag and the name to be reused.

Instead of remove, we could rename it to obsolete => OBSOLETE_field_name.
The downside is that we may need to populate that field while the client gets upgraded to use the newer field that replaces it (with a new tag)

### Reserved Keyword

```
message MyMessage {
  reserved 2, 15, 9 to 11;
  reserved "foo, bar";
}
```

We could reserve several tag numbers, and several names, in one ‘reserved line’.
But we should never delete those reserved lines.

### Beware of Defaults

A default value could have different meanings:
 * the attribute no longer exists
 * The user completed the first_name with “”

So, we need to make sure that the default value won’t have a meaning for our business. And/Or we should deal with it in if statements.

### Evolving Enum Fields

As any other field type, enums can have additions, removes and reserved fields.
Is very important to handle the default value and set it with the tag number 0. This default value will be used every time the code doesn’t know what the received Enum value corresponds to.

