Obscure Data Behaviours.

The cluster can hold 3 types of user data.

1. Integer (64-bit signed)
2. String (32-bit signed length, so max of 2gb)
3. List of Strings.

## Type is not fixed.

If a value is stored as a string, and then a subsequent PUT is for an Integer the item will become an Integer.  This will result in GET_INT succeeding, but a GET_STR would fail.

## Atomic Mathematical operations.

Incr and Decr will only be valid for Integer values.  If it is attempted to do this on a string, it will return a fail.

## Identifying items in Lists

Lists contain only strings.  However, identifying a particular string in that list can be done in several ways.

### By position

If you request the string at position 3 of a list, it will return the 4th item in the list (list positions start at 0).

### By Hash

If you know the valuehash of the value you are looking for, you can search by the value hash.  However, note that it will only return the first one.  If the same value is stored in the string multiple times, it would only return the first one.
Deleting by Hash is different though.  If you delete by hash, it will remove all entries that have that hash.

## Deleting Items in Lists.

If an item in a list is deleted, the remaining items will have updated position numbers.   This means that if you are deleting items from the list, and using the position number, you need to be careful about the behaviour. 

If the List has four items ("apple", "orange", "pear", "grape"), and you delete the item at position '1', then "orange" will be removed, and "pear" and "grape" will be moved up.  If you then deleted item 2, then "grape" would be deleted.

If you need to make multiple deletions in a list, and you know the valuehash's, then you can delete them by hash instead and not be concerned about the position in the list.



