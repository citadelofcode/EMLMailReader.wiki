The custom collections exposed by the `EMLMailReader` library are explained in this section.

| **Name**                   | **Description**                                                                   |
| -------------------------- | --------------------------------------------------------------------------------- |
| `MailAddressCollection`    | A Collection to hold one or more instance(s) of [MailAddress](MailAddress).       |
| `MailAttachmentCollection` | A Collection to hold one or more instance(s) of [MailAttachment](MailAttachment). |

## Instance Methods

The instance methods exposed by these collections are listed below.

| **Name**                          | **Description**                                                 |
| --------------------------------- | --------------------------------------------------------------- |
| [append](#append)                 | Appends a new item to the end of the collection.                |
| [length](#length)                 | Returns the number of items available in the collection.        |
| [export_as_list](#export_as_list) | Exports the items available in the collection as a list object. |

### append

This method appends a new item to the end of the collection instance.

#### Arguments

- **item** - The item to be appended to the collection. The type of this item should match the type of item the collection can hold.

#### Return type

This method does not return a value.

#### Example

```python
coll = MailAddressCollection()
md = MailAddress()
md.parse("Mahesh Kumaar Balaji <mkbalaji@domain.com>")
coll.append(md)
```

### length

This method return the count of items present in the collection.

#### Return type

This method returns the item count which is an `integer`.

#### Example

```python
coll = MailAddressCollection()
print(coll.length())
```

### export_as_list

This method exports all the items present in the collection as a list object.

#### Return type

This method returns a `list`.

#### Example

```python
coll = MailAddressCollection()
md = MailAddress()
md.parse("Mahesh Kumaar Balaji <mkbalaji@domain.com>")
coll.append(md)
print(coll.export_as_list())
```
